# 02-fuse-daemon: Implementation Guide

This document provides implementation-level detail for the FUSE virtual filesystem
daemon. It takes the architectural decisions from `ARCHITECTURE.md` and translates
them into concrete Rust module structures, fuser Filesystem trait implementations,
inode management, event broadcasting, and integration patterns.

**Crate:** `fuser` 0.17+ (pure Rust, FUSE 2+3, `&self` threading model).
**Reference:** fuser source code, libfuse `notify_inval_inode.c` example.

---

## Module Structure

```
crates/ai-os-fuse/
  Cargo.toml
  src/
    lib.rs                # Public API: start_fuse(), DesktopFs struct
    fs.rs                 # Filesystem trait implementation (~1500-2000 lines)
    inode.rs              # Inode numbering scheme and path mapping (~300 lines)
    tree.rs               # Virtual directory tree structure from DesktopState (~400 lines)
    read.rs               # Read dispatch: inode -> value string (~400 lines)
    write.rs              # Write dispatch: inode + data -> DesktopCommand (~400 lines)
    format.rs             # Data format parsing/serialization (bool, int, geometry) (~150 lines)
    security.rs           # Capability check integration (delegates to ai-os-security) (~200 lines)
    events.rs             # Event socket server: accept, broadcast, filter (~600 lines)
    notifier.rs           # Inode invalidation thread (~150 lines)
    error.rs              # FuseError -> Errno mapping (~50 lines)
```

Estimated total: ~4,000-5,000 lines for the `ai-os-fuse` crate. The event socket
server is the most complex module due to per-client state, filtering, and
non-blocking I/O.

---

## Dependencies

```toml
[dependencies]
ai-os-types = { path = "../ai-os-types" }
ai-os-security = { path = "../ai-os-security" }
fuser = "0.17"
arc-swap = "1.7"
serde_json = "1"
oneshot = { version = "0.1", features = ["std"] }
tracing = "0.1"
libc = "0.2"
nix = { version = "0.29", features = ["socket"] }
```

The `oneshot` crate (not `tokio::sync::oneshot`) provides `recv_timeout()` on
non-async threads. The `nix` crate is used for `SO_PEERCRED` via the
`PeerCredentials` socket option (more ergonomic than raw `libc::getsockopt`).

---

## Core Struct: DesktopFs

The FUSE filesystem implementation. Shared across fuser's internal thread pool
via `Arc`. All fields are either atomically shared or thread-safe by design.

```rust
// src/lib.rs

use arc_swap::ArcSwap;
use std::sync::Arc;

pub struct DesktopFs {
    // ── Read path (lock-free) ───────────────────────────────────────
    /// Snapshot of all desktop state. Compositor publishes via store().
    /// FUSE threads read via load(). Zero-contention, wait-free.
    pub desktop_state: Arc<ArcSwap<DesktopState>>,

    // ── Write path (command channel) ────────────────────────────────
    /// Send commands + oneshot reply channel to compositor event loop.
    /// calloop::channel::Sender is Clone + Send, safe to share.
    pub command_tx: calloop::channel::Sender<(
        DesktopCommand,
        oneshot::Sender<Result<(), FuseError>>,
    )>,

    // ── Security ────────────────────────────────────────────────────
    /// Capability checker. Reads agent registry from DesktopState snapshot
    /// and policy database (loaded at init, updated via ArcSwap).
    pub security: Arc<SecurityEngine>,

    // ── Inode table ─────────────────────────────────────────────────
    /// Bidirectional inode <-> path mapping. RwLock for infrequent writes
    /// (new windows/workspaces appear), frequent concurrent reads.
    pub inodes: Arc<InodeTable>,

    // ── Notifier (cache invalidation) ───────────────────────────────
    /// Obtained from fuser::Session::notifier() before spawning.
    /// Clone + Send + Sync. Used by the invalidation thread.
    pub notifier: Option<fuser::Notifier>,

    // ── Config ──────────────────────────────────────────────────────
    pub mount_point: std::path::PathBuf,
    pub uid: u32,   // Compositor process UID (for FileAttr)
    pub gid: u32,   // Compositor process GID
}
```

### Initialization (called from `ai-os-fused`, or compositor in bootstrap mode)

```rust
// src/lib.rs

/// Start the FUSE filesystem. Called from the sidecar entrypoint after creating
/// shared state and command channel wiring. Returns the BackgroundSession handle.
pub fn start_fuse(
    desktop_state: Arc<ArcSwap<DesktopState>>,
    command_tx: calloop::channel::Sender<(DesktopCommand, oneshot::Sender<Result<(), FuseError>>)>,
    security: Arc<SecurityEngine>,
    mount_point: &Path,
) -> std::io::Result<fuser::BackgroundSession> {
    let uid = unsafe { libc::getuid() };
    let gid = unsafe { libc::getgid() };

    let fs = DesktopFs {
        desktop_state,
        command_tx,
        security,
        inodes: Arc::new(InodeTable::new()),
        notifier: None,  // Set after Session::new()
        mount_point: mount_point.to_path_buf(),
        uid,
        gid,
    };

    let mut config = fuser::Config::default();
    config.mount_options.push(fuser::MountOption::FSName("ai-os".to_string()));
    config.mount_options.push(fuser::MountOption::Subtype("desktop".to_string()));
    config.mount_options.push(fuser::MountOption::AutoUnmount);
    config.mount_options.push(fuser::MountOption::NoAtime);
    config.mount_options.push(fuser::MountOption::NoExec);
    config.mount_options.push(fuser::MountOption::NoDev);
    config.mount_options.push(fuser::MountOption::NoSuid);
    config.mount_options.push(fuser::MountOption::RW);
    // SessionACL::Owner is default -- only the compositor's UID can access.
    // Agents run as the same user so this is correct.
    config.n_threads = Some(4);   // 4 FUSE worker threads
    config.clone_fd = true;       // Efficient fd-per-thread (Linux 4.5+)

    // Two-step: Session::new() for notifier access, then spawn()
    let session = fuser::Session::new(fs, mount_point, &config)?;
    let notifier = session.notifier();

    // The DesktopFs is now owned by the Session. We cannot set notifier
    // on it directly. Instead, the notifier is passed to a separate
    // invalidation thread (see notifier.rs).

    let bg = session.spawn()?;
    Ok(bg)
}
```

---

## Inode Management

FUSE operates on inodes, not paths. The kernel calls `lookup(parent_ino, name)`
to resolve names and caches the result. We need a stable mapping between our
virtual filesystem paths and inode numbers.

### Design: Deterministic Inode Allocation

Use a counter-based allocator with a bidirectional `HashMap`. Inodes are assigned
on first `lookup()` and reused for the lifetime of the path. When a path
disappears (window closed), the inode is released on `forget()`.

**Lock ordering rule (required):** Always acquire locks in this order:
1) `DesktopState` snapshot (`ArcSwap::load`, no lock held across blocking ops),
2) `InodeTable.ino_to_entry`,
3) `InodeTable.lookup_cache`.
Never hold inode-table write locks while waiting on compositor replies or while
calling into security/policy code. This prevents AB-BA deadlocks between
`lookup()/readdir()` and concurrent inode invalidation/forget paths.

```rust
// src/inode.rs

use fuser::INodeNo;
use std::collections::HashMap;
use std::ffi::OsString;
use std::sync::RwLock;
use std::sync::atomic::{AtomicU64, Ordering};

/// Bidirectional inode <-> virtual path mapping.
pub struct InodeTable {
    next_ino: AtomicU64,
    /// inode -> (parent_ino, name, node_type)
    ino_to_entry: RwLock<HashMap<u64, InodeEntry>>,
    /// (parent_ino, name) -> inode
    lookup_cache: RwLock<HashMap<(u64, OsString), u64>>,
}

#[derive(Clone, Debug)]
pub struct InodeEntry {
    pub parent: u64,
    pub name: OsString,
    pub node_type: NodeType,
    /// Kernel lookup count. Decremented by forget(). Entry removed at 0.
    pub nlookup: u64,
}

#[derive(Clone, Debug, PartialEq)]
pub enum NodeType {
    /// A directory (e.g., /desktop, /desktop/windows, /desktop/windows/42)
    Directory,
    /// A readable virtual file (e.g., /desktop/windows/42/title)
    ReadFile,
    /// A read-write virtual file (e.g., /desktop/windows/42/workspace)
    ReadWriteFile,
    /// A write-only virtual file (e.g., /desktop/windows/42/close)
    WriteOnlyFile,
    /// A symlink (e.g., /desktop/agents/self -> /desktop/agents/agent-1)
    Symlink,
}

/// Well-known inode numbers for the static directory structure.
pub const INO_ROOT: u64 = 1;           // /desktop/
pub const INO_WINDOWS: u64 = 2;        // /desktop/windows/
pub const INO_WORKSPACES: u64 = 3;     // /desktop/workspaces/
pub const INO_OUTPUTS: u64 = 4;        // /desktop/outputs/
pub const INO_CLIPBOARD: u64 = 5;      // /desktop/clipboard/
pub const INO_NOTIFICATIONS: u64 = 6;  // /desktop/notifications/
pub const INO_AGENTS: u64 = 7;         // /desktop/agents/
pub const INO_COMPOSITOR: u64 = 8;     // /desktop/compositor/
pub const INO_API_VERSION: u64 = 9;    // /desktop/api-version

/// Dynamic inodes start here to avoid collisions with static ones.
const DYNAMIC_INO_START: u64 = 1000;

impl InodeTable {
    pub fn new() -> Self {
        let table = Self {
            next_ino: AtomicU64::new(DYNAMIC_INO_START),
            ino_to_entry: RwLock::new(HashMap::new()),
            lookup_cache: RwLock::new(HashMap::new()),
        };

        // Pre-populate static directories
        let static_entries = [
            (INO_ROOT, 0, "desktop", NodeType::Directory),
            (INO_WINDOWS, INO_ROOT, "windows", NodeType::Directory),
            (INO_WORKSPACES, INO_ROOT, "workspaces", NodeType::Directory),
            (INO_OUTPUTS, INO_ROOT, "outputs", NodeType::Directory),
            (INO_CLIPBOARD, INO_ROOT, "clipboard", NodeType::Directory),
            (INO_NOTIFICATIONS, INO_ROOT, "notifications", NodeType::Directory),
            (INO_AGENTS, INO_ROOT, "agents", NodeType::Directory),
            (INO_COMPOSITOR, INO_ROOT, "compositor", NodeType::Directory),
            (INO_API_VERSION, INO_ROOT, "api-version", NodeType::ReadFile),
        ];

        let mut entries = table.ino_to_entry.write().unwrap();
        let mut cache = table.lookup_cache.write().unwrap();
        for (ino, parent, name, ntype) in static_entries {
            entries.insert(ino, InodeEntry {
                parent,
                name: OsString::from(name),
                node_type: ntype,
                nlookup: u64::MAX, // Static entries never expire
            });
            if parent > 0 {
                cache.insert((parent, OsString::from(name)), ino);
            }
        }
        drop(entries);
        drop(cache);

        table
    }

    /// Look up or allocate an inode for (parent, name).
    /// Returns (inode, was_new).
    pub fn lookup_or_create(
        &self,
        parent: u64,
        name: &std::ffi::OsStr,
        node_type: NodeType,
    ) -> (u64, bool) {
        // Fast path: already cached
        {
            let cache = self.lookup_cache.read().unwrap();
            if let Some(&ino) = cache.get(&(parent, name.to_os_string())) {
                // Increment nlookup
                let mut entries = self.ino_to_entry.write().unwrap();
                if let Some(entry) = entries.get_mut(&ino) {
                    entry.nlookup = entry.nlookup.saturating_add(1);
                }
                return (ino, false);
            }
        }

        // Slow path: allocate new inode
        let ino = self.next_ino.fetch_add(1, Ordering::Relaxed);
        let mut entries = self.ino_to_entry.write().unwrap();
        let mut cache = self.lookup_cache.write().unwrap();

        entries.insert(ino, InodeEntry {
            parent,
            name: name.to_os_string(),
            node_type,
            nlookup: 1,
        });
        cache.insert((parent, name.to_os_string()), ino);

        (ino, true)
    }

    /// Decrement lookup count. Returns true if the inode was fully forgotten.
    pub fn forget(&self, ino: u64, nlookup: u64) -> bool {
        let mut entries = self.ino_to_entry.write().unwrap();
        if let Some(entry) = entries.get_mut(&ino) {
            entry.nlookup = entry.nlookup.saturating_sub(nlookup);
            if entry.nlookup == 0 {
                let key = (entry.parent, entry.name.clone());
                entries.remove(&ino);
                let mut cache = self.lookup_cache.write().unwrap();
                cache.remove(&key);
                return true;
            }
        }
        false
    }

    /// Get inode entry (for getattr, read, etc.).
    pub fn get(&self, ino: u64) -> Option<InodeEntry> {
        self.ino_to_entry.read().unwrap().get(&ino).cloned()
    }

    /// Reconstruct the full virtual path for an inode (for security checks).
    /// Returns e.g. "/desktop/windows/42/title".
    pub fn inode_to_path(&self, ino: u64) -> Option<String> {
        let entries = self.ino_to_entry.read().unwrap();
        let mut components = Vec::new();
        let mut current = ino;

        loop {
            let entry = entries.get(&current)?;
            components.push(entry.name.to_string_lossy().into_owned());
            if entry.parent == 0 || current == INO_ROOT {
                break;
            }
            current = entry.parent;
        }

        components.reverse();
        Some(format!("/{}", components.join("/")))
    }
}
```

### Inode Lifecycle

```
1. Kernel calls lookup(parent_ino, "42")
2. We check InodeTable: if (parent_ino, "42") exists, return cached inode
3. If not, check DesktopState snapshot for validity
4. If valid, allocate new inode, store in InodeTable, return
5. If invalid, return ENOENT
6. Kernel caches the inode for TTL duration
7. When kernel drops the cached entry, it calls forget(ino, nlookup)
8. We decrement nlookup; if 0, remove from InodeTable
```

---

## Virtual Directory Tree

The `tree.rs` module generates directory listings and validates path existence
from the `DesktopState` snapshot.

```rust
// src/tree.rs

/// Given a directory inode, return the list of children that should appear.
/// Reads from the ArcSwap<DesktopState> snapshot (lock-free).
pub fn list_children(
    state: &DesktopState,
    parent_ino: u64,
) -> Vec<(String, NodeType)> {
    match parent_ino {
        INO_ROOT => vec![
            ("api-version".into(), NodeType::ReadFile),
            ("windows".into(), NodeType::Directory),
            ("workspaces".into(), NodeType::Directory),
            ("outputs".into(), NodeType::Directory),
            ("clipboard".into(), NodeType::Directory),
            ("notifications".into(), NodeType::Directory),
            ("agents".into(), NodeType::Directory),
            ("compositor".into(), NodeType::Directory),
        ],
        INO_WINDOWS => {
            state.windows.keys()
                .map(|id| (id.0.to_string(), NodeType::Directory))
                .collect()
        }
        INO_WORKSPACES => {
            let mut entries = vec![
                ("current".into(), NodeType::ReadWriteFile),
                ("list".into(), NodeType::ReadFile),
            ];
            for ws in &state.workspaces {
                entries.push((ws.name.clone(), NodeType::Directory));
            }
            entries
        }
        INO_OUTPUTS => {
            state.outputs.iter()
                .map(|o| (o.name.clone(), NodeType::Directory))
                .collect()
        }
        INO_CLIPBOARD => vec![
            ("clipboard".into(), NodeType::ReadWriteFile),
            ("primary".into(), NodeType::ReadWriteFile),
            ("mime-types".into(), NodeType::ReadFile),
        ],
        INO_NOTIFICATIONS => {
            state.notifications.keys()
                .map(|id| (id.to_string(), NodeType::Directory))
                .collect()
        }
        INO_AGENTS => {
            let mut entries = vec![
                ("self".into(), NodeType::Symlink),
                ("register".into(), NodeType::WriteOnlyFile),
            ];
            for agent in state.agents.keys() {
                entries.push((agent.0.clone(), NodeType::Directory));
            }
            entries
        }
        INO_COMPOSITOR => vec![
            ("version".into(), NodeType::ReadFile),
            ("uptime".into(), NodeType::ReadFile),
            ("batch".into(), NodeType::WriteOnlyFile),
        ],
        _ => {
            // Dynamic: resolve parent path to determine children
            // e.g., parent is /desktop/windows/42 -> list window files
            resolve_dynamic_children(state, parent_ino)
        }
    }
}

/// Children of a window directory: /desktop/windows/{id}/
fn window_children(has_terminal: bool) -> Vec<(String, NodeType)> {
    let mut entries = vec![
        ("title".into(), NodeType::ReadFile),
        ("app-id".into(), NodeType::ReadFile),
        ("geometry".into(), NodeType::ReadFile),
        ("workspace".into(), NodeType::ReadWriteFile),
        ("focused".into(), NodeType::WriteOnlyFile),
        ("fullscreen".into(), NodeType::ReadWriteFile),
        ("floating".into(), NodeType::ReadWriteFile),
        ("pid".into(), NodeType::ReadFile),
        ("output".into(), NodeType::ReadFile),
        ("urgent".into(), NodeType::ReadFile),
        ("close".into(), NodeType::WriteOnlyFile),
    ];
    if has_terminal {
        entries.push(("terminal".into(), NodeType::Directory));
    }
    entries
}

/// Children of a terminal directory: /desktop/windows/{id}/terminal/
fn terminal_children() -> Vec<(String, NodeType)> {
    vec![
        ("cwd".into(), NodeType::ReadFile),
        ("command".into(), NodeType::ReadFile),
        ("shell".into(), NodeType::ReadFile),
        ("scrollback".into(), NodeType::ReadFile),
    ]
}

/// Children of a workspace directory: /desktop/workspaces/{name}/
fn workspace_children() -> Vec<(String, NodeType)> {
    vec![
        ("windows".into(), NodeType::ReadFile),
        ("active".into(), NodeType::ReadWriteFile),
        ("output".into(), NodeType::ReadFile),
    ]
}

/// Children of an output directory: /desktop/outputs/{name}/
fn output_children() -> Vec<(String, NodeType)> {
    vec![
        ("resolution".into(), NodeType::ReadFile),
        ("scale".into(), NodeType::ReadWriteFile),
        ("position".into(), NodeType::ReadFile),
        ("refresh".into(), NodeType::ReadFile),
        ("transform".into(), NodeType::ReadFile),
    ]
}
```

---

## Filesystem Trait Implementation

### Key Methods

The `Filesystem` trait uses `&self` for all operational methods (except `init`
and `destroy`). Since fuser shares the filesystem across its thread pool via
`Arc`, all state access must be thread-safe.

```rust
// src/fs.rs

use fuser::{
    Filesystem, Request, ReplyEntry, ReplyAttr, ReplyData, ReplyDirectory,
    ReplyWrite, ReplyOpen, ReplyStatfs, ReplyEmpty,
    FileAttr, FileType, INodeNo, FileHandle, Generation, KernelConfig, InitFlags,
    Errno,
};
use std::ffi::OsStr;
use std::time::{Duration, SystemTime};

/// TTL for rapidly-changing values (focused, geometry): no caching.
const TTL_VOLATILE: Duration = Duration::from_secs(0);
/// TTL for stable values (title, app-id, version): 1 second.
const TTL_STABLE: Duration = Duration::from_secs(1);
/// TTL for directory listings: no caching (windows appear/disappear).
const TTL_DIR: Duration = Duration::from_secs(0);

impl Filesystem for DesktopFs {
    fn init(&mut self, _req: &Request, config: &mut KernelConfig) -> Result<(), Errno> {
        // Enable readdirplus for fewer round-trips
        if config.capabilities().contains(InitFlags::FUSE_DO_READDIRPLUS) {
            let _ = config.add_capabilities(InitFlags::FUSE_DO_READDIRPLUS);
        }
        // Enable parallel directory operations
        if config.capabilities().contains(InitFlags::FUSE_PARALLEL_DIROPS) {
            let _ = config.add_capabilities(InitFlags::FUSE_PARALLEL_DIROPS);
        }
        // No need for open/release tracking (stateless)
        if config.capabilities().contains(InitFlags::FUSE_NO_OPEN_SUPPORT) {
            let _ = config.add_capabilities(InitFlags::FUSE_NO_OPEN_SUPPORT);
        }
        if config.capabilities().contains(InitFlags::FUSE_NO_OPENDIR_SUPPORT) {
            let _ = config.add_capabilities(InitFlags::FUSE_NO_OPENDIR_SUPPORT);
        }
        let _ = config.set_max_write(64 * 1024); // 64KB max write
        Ok(())
    }

    fn destroy(&mut self) {
        tracing::info!("FUSE filesystem unmounted");
    }
```

### lookup

```rust
    fn lookup(&self, req: &Request, parent: INodeNo, name: &OsStr, reply: ReplyEntry) {
        let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
            self.do_lookup(req, parent, name)
        }));

        match result {
            Ok(Ok((attr, ttl, gen))) => reply.entry(&ttl, &attr, gen),
            Ok(Err(e)) => reply.error(e),
            Err(_) => {
                tracing::error!("panic in lookup");
                reply.error(Errno::EIO);
            }
        }
    }
```

```rust
    fn do_lookup(
        &self,
        req: &Request,
        parent: INodeNo,
        name: &OsStr,
    ) -> Result<(FileAttr, Duration, Generation), Errno> {
        let parent_ino = u64::from(parent);
        let state = self.desktop_state.load();

        // Check if this child exists in the virtual tree
        let children = tree::list_children(&state, parent_ino);
        let name_str = name.to_string_lossy();

        let node_type = children.iter()
            .find(|(n, _)| n == name_str.as_ref())
            .map(|(_, t)| t.clone())
            .ok_or(Errno::ENOENT)?;

        // Allocate or reuse inode
        let (ino, _) = self.inodes.lookup_or_create(parent_ino, name, node_type.clone());

        let attr = self.make_attr(ino, &node_type, &state);
        let ttl = match node_type {
            NodeType::Directory => TTL_DIR,
            NodeType::ReadFile => TTL_STABLE,
            _ => TTL_VOLATILE,
        };

        Ok((attr, ttl, Generation(0)))
    }
```

### getattr

```rust
    fn getattr(&self, _req: &Request, ino: INodeNo, _fh: Option<FileHandle>, reply: ReplyAttr) {
        let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
            let ino_val = u64::from(ino);
            let entry = self.inodes.get(ino_val).ok_or(Errno::ENOENT)?;
            let state = self.desktop_state.load();
            let attr = self.make_attr(ino_val, &entry.node_type, &state);
            let ttl = match entry.node_type {
                NodeType::Directory => TTL_DIR,
                NodeType::ReadFile => TTL_STABLE,
                _ => TTL_VOLATILE,
            };
            Ok((attr, ttl))
        }));

        match result {
            Ok(Ok((attr, ttl))) => reply.attr(&ttl, &attr),
            Ok(Err(e)) => reply.error(e),
            Err(_) => reply.error(Errno::EIO),
        }
    }
```

### readdir

```rust
    fn readdir(
        &self,
        _req: &Request,
        ino: INodeNo,
        _fh: FileHandle,
        offset: u64,
        mut reply: ReplyDirectory,
    ) {
        let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
            let ino_val = u64::from(ino);
            let state = self.desktop_state.load();
            let children = tree::list_children(&state, ino_val);

            // Standard "." and ".." entries
            let mut entries: Vec<(u64, FileType, String)> = vec![
                (ino_val, FileType::Directory, ".".into()),
            ];
            if let Some(entry) = self.inodes.get(ino_val) {
                entries.push((entry.parent.max(INO_ROOT), FileType::Directory, "..".into()));
            }

            for (name, node_type) in children {
                let (child_ino, _) = self.inodes.lookup_or_create(
                    ino_val,
                    OsStr::new(&name),
                    node_type.clone(),
                );
                let kind = match node_type {
                    NodeType::Directory => FileType::Directory,
                    NodeType::Symlink => FileType::Symlink,
                    _ => FileType::RegularFile,
                };
                entries.push((child_ino, kind, name));
            }

            // Apply offset (skip entries already returned)
            for (i, (child_ino, kind, name)) in entries.iter().enumerate().skip(offset as usize) {
                // offset is i+1 because 0 means "start from beginning"
                let full = reply.add(
                    INodeNo(*child_ino),
                    (i + 1) as u64,
                    *kind,
                    OsStr::new(name),
                );
                if full {
                    break;
                }
            }

            Ok(())
        }));

        match result {
            Ok(Ok(())) => reply.ok(),
            Ok(Err(e)) => reply.error(e),
            Err(_) => reply.error(Errno::EIO),
        }
    }
```

### read

```rust
    fn read(
        &self,
        req: &Request,
        ino: INodeNo,
        _fh: FileHandle,
        offset: u64,
        size: u32,
        _flags: fuser::OpenFlags,
        _lock_owner: Option<fuser::LockOwner>,
        reply: ReplyData,
    ) {
        let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
            let ino_val = u64::from(ino);

            // Capability check
            let path = self.inodes.inode_to_path(ino_val).ok_or(Errno::ENOENT)?;
            let agent = self.security.identify_agent(req.pid());
            if !self.security.check_read(&agent, &path) {
                return Err(Errno::EACCES);
            }

            // Rate limit check
            if !self.security.check_rate_limit_read(&agent) {
                return Err(Errno::from_i32(libc::EBUSY));
            }

            // Generate file content from snapshot
            let state = self.desktop_state.load();
            let content = read::read_value(&state, &path)?;

            // Apply offset and size
            let bytes = content.as_bytes();
            if offset as usize >= bytes.len() {
                return Ok(Vec::new());
            }
            let end = std::cmp::min(offset as usize + size as usize, bytes.len());
            Ok(bytes[offset as usize..end].to_vec())
        }));

        match result {
            Ok(Ok(data)) => reply.data(&data),
            Ok(Err(e)) => reply.error(e),
            Err(_) => reply.error(Errno::EIO),
        }
    }
```

### write

```rust
    fn write(
        &self,
        req: &Request,
        ino: INodeNo,
        _fh: FileHandle,
        _offset: u64,
        data: &[u8],
        _write_flags: fuser::WriteFlags,
        _flags: fuser::OpenFlags,
        _lock_owner: Option<fuser::LockOwner>,
        reply: ReplyWrite,
    ) {
        let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
            let ino_val = u64::from(ino);
            let data_len = data.len() as u32;

            // Capability check
            let path = self.inodes.inode_to_path(ino_val).ok_or(Errno::ENOENT)?;
            let agent = self.security.identify_agent(req.pid());
            if !self.security.check_write(&agent, &path) {
                return Err(Errno::EACCES);
            }

            // Rate limit check
            if !self.security.check_rate_limit_write(&agent) {
                return Err(Errno::from_i32(libc::EBUSY));
            }

            // Parse the written data and produce a DesktopCommand
            let text = std::str::from_utf8(data)
                .map_err(|_| Errno::EINVAL)?
                .trim();

            let command = write::parse_write(&path, text, req.pid())?;

            // Send command to compositor and wait for response
            let (tx, rx) = oneshot::channel();
            self.command_tx.send((command, tx))
                .map_err(|_| Errno::EIO)?;

            // Block this FUSE thread until compositor responds (max 500ms)
            match rx.recv_timeout(Duration::from_millis(500)) {
                Ok(Ok(())) => Ok(data_len),
                Ok(Err(fuse_err)) => Err(fuse_err.into()),
                Err(oneshot::RecvTimeoutError::Timeout) => Err(Errno::EIO),
                Err(oneshot::RecvTimeoutError::Disconnected) => Err(Errno::EIO),
            }
        }));

        match result {
            Ok(Ok(size)) => reply.written(size),
            Ok(Err(e)) => reply.error(e),
            Err(_) => reply.error(Errno::EIO),
        }
    }
```

### statfs

```rust
    fn statfs(&self, _req: &Request, _ino: INodeNo, reply: ReplyStatfs) {
        // Virtual filesystem: report minimal stats
        reply.statfs(
            0,     // blocks
            0,     // bfree
            0,     // bavail
            0,     // files (unknown dynamic count)
            0,     // ffree
            4096,  // bsize
            255,   // namelen
            4096,  // frsize
        );
    }
```

### forget

```rust
    fn forget(&self, _req: &Request, ino: INodeNo, nlookup: u64) {
        self.inodes.forget(u64::from(ino), nlookup);
    }
```

### access

```rust
    fn access(&self, req: &Request, ino: INodeNo, mask: fuser::AccessFlags, reply: ReplyEmpty) {
        // Allow stat/readdir for discovery in bootstrap mode.
        // Full-scope mode typically prevents unregistered processes from even
        // reaching the mount via runtime namespace isolation. Reads/writes are
        // always checked in read()/write() handlers.
        let _ = (req, ino, mask);
        reply.ok();
    }
```

### readlink (for /desktop/agents/self)

```rust
    fn readlink(&self, req: &Request, ino: INodeNo, reply: ReplyData) {
        let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
            let path = self.inodes.inode_to_path(u64::from(ino))
                .ok_or(Errno::ENOENT)?;

            if path == "/desktop/agents/self" {
                let state = self.desktop_state.load();
                // Find agent by PID
                let pid = req.pid();
                let agent_id = state.agents.values()
                    .find(|a| a.pid == pid)
                    .map(|a| a.id.0.clone())
                    .ok_or(Errno::ENOENT)?;
                Ok(format!("/desktop/agents/{}", agent_id).into_bytes())
            } else {
                Err(Errno::EINVAL)
            }
        }));

        match result {
            Ok(Ok(target)) => reply.data(&target),
            Ok(Err(e)) => reply.error(e),
            Err(_) => reply.error(Errno::EIO),
        }
    }
```

### FileAttr Construction

```rust
    fn make_attr(&self, ino: u64, node_type: &NodeType, _state: &DesktopState) -> FileAttr {
        let now = SystemTime::now();
        let (kind, perm) = match node_type {
            NodeType::Directory => (FileType::Directory, 0o755),
            NodeType::ReadFile => (FileType::RegularFile, 0o444),
            NodeType::ReadWriteFile => (FileType::RegularFile, 0o644),
            NodeType::WriteOnlyFile => (FileType::RegularFile, 0o200),
            NodeType::Symlink => (FileType::Symlink, 0o777),
        };

        FileAttr {
            ino: INodeNo(ino),
            size: 0,        // Virtual files report size=0 (ARCHITECTURE.md)
            blocks: 0,
            atime: now,
            mtime: now,
            ctime: now,
            crtime: now,
            kind,
            perm,
            nlink: if kind == FileType::Directory { 2 } else { 1 },
            uid: self.uid,
            gid: self.gid,
            rdev: 0,
            blksize: 4096,
            flags: 0,
        }
    }
}
```

---

## Read Dispatch

The `read.rs` module maps a virtual path to its value string by reading from
the `DesktopState` snapshot.

```rust
// src/read.rs

/// Given a canonical path, return the file content as a string.
/// Reads from the DesktopState snapshot (already loaded by caller).
pub fn read_value(state: &DesktopState, path: &str) -> Result<String, Errno> {
    // Parse the path into segments
    let segments: Vec<&str> = path.trim_start_matches('/').split('/').collect();

    // /desktop/api-version
    if segments == ["desktop", "api-version"] {
        return Ok(state.api_version.to_string());
    }

    match segments.get(1).copied() {
        Some("windows") => read_window(state, &segments[2..]),
        Some("workspaces") => read_workspace(state, &segments[2..]),
        Some("outputs") => read_output(state, &segments[2..]),
        Some("clipboard") => read_clipboard(state, &segments[2..]),
        Some("notifications") => read_notification(state, &segments[2..]),
        Some("agents") => read_agent(state, &segments[2..]),
        Some("compositor") => read_compositor(state, &segments[2..]),
        _ => Err(Errno::ENOENT),
    }
}

fn read_window(state: &DesktopState, segs: &[&str]) -> Result<String, Errno> {
    let id: u64 = segs.first().ok_or(Errno::ENOENT)?
        .parse().map_err(|_| Errno::ENOENT)?;
    let win = state.windows.get(&WindowId(id)).ok_or(Errno::ENOENT)?;

    match segs.get(1).copied() {
        Some("title") => Ok(win.title.clone()),
        Some("app-id") => Ok(win.app_id.clone()),
        Some("geometry") => Ok(format!(
            "{},{},{},{}", win.geometry.x, win.geometry.y,
            win.geometry.width, win.geometry.height
        )),
        Some("workspace") => Ok(win.workspace.clone()),
        Some("fullscreen") => Ok(win.fullscreen.to_string()),
        Some("floating") => Ok(win.floating.to_string()),
        Some("pid") => Ok(win.pid.to_string()),
        Some("output") => Ok(win.output.clone()),
        Some("urgent") => Ok(win.urgent.to_string()),
        Some("terminal") => read_terminal(win, segs.get(2).copied()),
        _ => Err(Errno::ENOENT),
    }
}

fn read_terminal(win: &WindowInfo, field: Option<&str>) -> Result<String, Errno> {
    let term = win.terminal.as_ref().ok_or(Errno::ENOENT)?;
    match field {
        Some("cwd") => term.cwd.clone().ok_or(Errno::ENOENT),
        Some("command") => term.command.clone().ok_or(Errno::ENOENT),
        Some("shell") => term.shell.clone().ok_or(Errno::ENOENT),
        Some("scrollback") => {
            // Scrollback is NOT in DesktopState (too large). Served on-demand
            // via a separate channel to the terminal subsystem.
            Err(Errno::ENOENT) // TODO: M4c
        }
        _ => Err(Errno::ENOENT),
    }
}

fn read_workspace(state: &DesktopState, segs: &[&str]) -> Result<String, Errno> {
    match segs.first().copied() {
        Some("current") => {
            state.workspaces.iter()
                .find(|ws| ws.active && state.focused_output.as_deref() == Some(&ws.output))
                .map(|ws| ws.name.clone())
                .ok_or(Errno::ENOENT)
        }
        Some("list") => {
            Ok(state.workspaces.iter()
                .map(|ws| ws.name.as_str())
                .collect::<Vec<_>>()
                .join("\n"))
        }
        Some(name) => {
            let ws = state.workspaces.iter()
                .find(|ws| ws.name == name)
                .ok_or(Errno::ENOENT)?;
            match segs.get(1).copied() {
                Some("windows") => Ok(ws.window_ids.iter()
                    .map(|id| id.0.to_string())
                    .collect::<Vec<_>>()
                    .join("\n")),
                Some("active") => Ok(ws.active.to_string()),
                Some("output") => Ok(ws.output.clone()),
                _ => Err(Errno::ENOENT),
            }
        }
        _ => Err(Errno::ENOENT),
    }
}

fn read_output(state: &DesktopState, segs: &[&str]) -> Result<String, Errno> {
    let name = segs.first().ok_or(Errno::ENOENT)?;
    let out = state.outputs.iter()
        .find(|o| o.name == *name)
        .ok_or(Errno::ENOENT)?;

    match segs.get(1).copied() {
        Some("resolution") => Ok(format!("{}x{}", out.resolution.0, out.resolution.1)),
        Some("scale") => Ok(format!("{:.1}", out.scale)),
        Some("position") => Ok(format!("{},{}", out.position.0, out.position.1)),
        Some("refresh") => Ok(format!("{:.3}", out.refresh)),
        Some("transform") => Ok(out.transform.to_string()),
        _ => Err(Errno::ENOENT),
    }
}

fn read_clipboard(state: &DesktopState, segs: &[&str]) -> Result<String, Errno> {
    match segs.first().copied() {
        Some("clipboard") => state.clipboard_text.clone().ok_or(Errno::ENOENT),
        Some("primary") => state.primary_text.clone().ok_or(Errno::ENOENT),
        Some("mime-types") => Ok(state.clipboard_mime_types.join("\n")),
        _ => Err(Errno::ENOENT),
    }
}

fn read_notification(state: &DesktopState, segs: &[&str]) -> Result<String, Errno> {
    let id: u64 = segs.first().ok_or(Errno::ENOENT)?
        .parse().map_err(|_| Errno::ENOENT)?;
    let notif = state.notifications.get(&id).ok_or(Errno::ENOENT)?;

    match segs.get(1).copied() {
        Some("summary") => Ok(notif.summary.clone()),
        Some("body") => Ok(notif.body.clone()),
        _ => Err(Errno::ENOENT),
    }
}

fn read_agent(state: &DesktopState, segs: &[&str]) -> Result<String, Errno> {
    let id = segs.first().ok_or(Errno::ENOENT)?;
    let agent = state.agents.get(&AgentId(id.to_string())).ok_or(Errno::ENOENT)?;

    match segs.get(1).copied() {
        Some("capabilities") => serde_json::to_string(&agent.capabilities)
            .map_err(|_| Errno::EIO),
        Some("status") => Ok(agent.status.clone()),
        Some("log") => {
            // Served from in-memory tail cache (not from disk).
            // The audit log writer maintains a per-agent cache of the last
            // 64KB via ArcSwap<HashMap<AgentId, Bytes>>.
            Err(Errno::ENOENT) // TODO: M3
        }
        _ => Err(Errno::ENOENT),
    }
}

fn read_compositor(state: &DesktopState, segs: &[&str]) -> Result<String, Errno> {
    match segs.first().copied() {
        Some("version") => Ok(state.compositor_version.clone()),
        Some("uptime") => Ok(state.uptime_secs.to_string()),
        _ => Err(Errno::ENOENT),
    }
}
```

---

## Write Dispatch

The `write.rs` module parses written data and produces `DesktopCommand` values.

```rust
// src/write.rs

/// Parse a write to a virtual file path and produce a DesktopCommand.
pub fn parse_write(path: &str, text: &str, pid: u32) -> Result<DesktopCommand, Errno> {
    let segments: Vec<&str> = path.trim_start_matches('/').split('/').collect();

    match (segments.get(1).copied(), segments.get(2).copied()) {
        (Some("windows"), Some(id_str)) => parse_window_write(id_str, &segments[3..], text),
        (Some("workspaces"), Some("current")) => {
            Ok(DesktopCommand::SwitchWorkspace(text.to_string()))
        }
        (Some("workspaces"), Some(name)) => parse_workspace_write(name, &segments[3..], text),
        (Some("outputs"), Some(name)) => parse_output_write(name, &segments[3..], text),
        (Some("clipboard"), Some(file)) => parse_clipboard_write(file, text),
        (Some("notifications"), Some(id_str)) => parse_notification_write(id_str, &segments[3..]),
        (Some("agents"), Some("register")) => parse_agent_register(text, pid),
        (Some("agents"), Some(id)) => parse_agent_write(id, &segments[3..], text),
        (Some("compositor"), Some("batch")) => parse_batch(text),
        _ => Err(Errno::EINVAL),
    }
}

fn parse_window_write(id_str: &str, segs: &[&str], text: &str) -> Result<DesktopCommand, Errno> {
    let id = WindowId(id_str.parse().map_err(|_| Errno::ENOENT)?);

    match segs.first().copied() {
        Some("focused") => {
            let val = format::parse_bool(text)?;
            if val { Ok(DesktopCommand::FocusWindow(id)) }
            else { Err(Errno::EINVAL) } // Write-trigger file: "false" is invalid
        }
        Some("workspace") => Ok(DesktopCommand::MoveWindowToWorkspace(id, text.to_string())),
        Some("fullscreen") => Ok(DesktopCommand::SetWindowFullscreen(id, format::parse_bool(text)?)),
        Some("floating") => Ok(DesktopCommand::SetWindowFloating(id, format::parse_bool(text)?)),
        Some("close") => Ok(DesktopCommand::CloseWindow(id)),
        _ => Err(Errno::EINVAL),
    }
}

fn parse_workspace_write(name: &str, segs: &[&str], text: &str) -> Result<DesktopCommand, Errno> {
    match segs.first().copied() {
        Some("active") => {
            let val = format::parse_bool(text)?;
            Ok(DesktopCommand::ActivateWorkspace(name.to_string(), val))
        }
        _ => Err(Errno::EINVAL),
    }
}

fn parse_output_write(name: &str, segs: &[&str], text: &str) -> Result<DesktopCommand, Errno> {
    match segs.first().copied() {
        Some("scale") => {
            let scale: f64 = text.parse().map_err(|_| Errno::EINVAL)?;
            Ok(DesktopCommand::SetOutputScale(name.to_string(), scale))
        }
        _ => Err(Errno::EINVAL),
    }
}

fn parse_clipboard_write(file: &str, text: &str) -> Result<DesktopCommand, Errno> {
    match file {
        "clipboard" => Ok(DesktopCommand::SetClipboard(text.to_string())),
        "primary" => Ok(DesktopCommand::SetPrimarySelection(text.to_string())),
        _ => Err(Errno::EINVAL),
    }
}

fn parse_notification_write(id_str: &str, segs: &[&str]) -> Result<DesktopCommand, Errno> {
    let id: u64 = id_str.parse().map_err(|_| Errno::ENOENT)?;
    match segs.first().copied() {
        Some("dismiss") => Ok(DesktopCommand::DismissNotification(id)),
        _ => Err(Errno::EINVAL),
    }
}

fn parse_agent_register(text: &str, pid: u32) -> Result<DesktopCommand, Errno> {
    let metadata: serde_json::Value = serde_json::from_str(text)
        .map_err(|_| Errno::EINVAL)?;
    Ok(DesktopCommand::RegisterAgent { metadata, pid })
}

fn parse_agent_write(id: &str, segs: &[&str], text: &str) -> Result<DesktopCommand, Errno> {
    let agent_id = AgentId(id.to_string());
    match segs.first().copied() {
        Some("status") => Ok(DesktopCommand::SetAgentStatus(agent_id, text.to_string())),
        Some("revoke") => Ok(DesktopCommand::RevokeAgentCapability(agent_id, text.to_string())),
        _ => Err(Errno::EINVAL),
    }
}

fn parse_batch(text: &str) -> Result<DesktopCommand, Errno> {
    let commands: Vec<serde_json::Value> = serde_json::from_str(text)
        .map_err(|_| Errno::EINVAL)?;

    if commands.len() > 64 {
        return Err(Errno::EINVAL);
    }

    let mut batch = Vec::with_capacity(commands.len());
    for cmd_json in commands {
        let cmd = parse_batch_command(&cmd_json)?;
        // Reject nested batches and admin-only commands
        if matches!(cmd, DesktopCommand::BatchCommands(_) | DesktopCommand::ReloadConfig) {
            return Err(Errno::EINVAL);
        }
        batch.push(cmd);
    }

    Ok(DesktopCommand::BatchCommands(batch))
}
```

---

## Data Format Parsing

```rust
// src/format.rs

/// Parse a boolean from user input. Accepts "true", "false", "1", "0"
/// (case-insensitive, whitespace stripped per ARCHITECTURE.md contract).
pub fn parse_bool(text: &str) -> Result<bool, fuser::Errno> {
    match text.trim().to_ascii_lowercase().as_str() {
        "true" | "1" => Ok(true),
        "false" | "0" => Ok(false),
        _ => Err(fuser::Errno::EINVAL),
    }
}

/// Parse a geometry string "x,y,width,height".
pub fn parse_geometry(text: &str) -> Result<Geometry, fuser::Errno> {
    let parts: Vec<&str> = text.split(',').collect();
    if parts.len() != 4 {
        return Err(fuser::Errno::EINVAL);
    }
    Ok(Geometry {
        x: parts[0].trim().parse().map_err(|_| fuser::Errno::EINVAL)?,
        y: parts[1].trim().parse().map_err(|_| fuser::Errno::EINVAL)?,
        width: parts[2].trim().parse().map_err(|_| fuser::Errno::EINVAL)?,
        height: parts[3].trim().parse().map_err(|_| fuser::Errno::EINVAL)?,
    })
}
```

---

## Error Mapping

```rust
// src/error.rs

impl From<FuseError> for fuser::Errno {
    fn from(e: FuseError) -> fuser::Errno {
        match e {
            FuseError::NotFound => fuser::Errno::ENOENT,
            FuseError::InvalidValue => fuser::Errno::EINVAL,
            FuseError::AccessDenied => fuser::Errno::EACCES,
            FuseError::RateLimited => fuser::Errno::from_i32(libc::EBUSY),
            FuseError::Timeout => fuser::Errno::EIO,
        }
    }
}
```

---

## Event Socket Server

The event socket (`$XDG_RUNTIME_DIR/ai-os/events.sock`) broadcasts desktop events
to connected agents. It runs on a dedicated thread with its own event loop to
avoid blocking the compositor or the FUSE thread pool.

```rust
// src/events.rs

use std::collections::HashMap;
use std::io::{BufWriter, Write};
use std::os::unix::net::{UnixListener, UnixStream};

/// Per-client connection state.
struct ClientState {
    stream: BufWriter<UnixStream>,
    agent_id: Option<AgentId>,
    pid: u32,
    seq: u64,
    /// Bounded event buffer for slow clients.
    pending: std::collections::VecDeque<String>,
    /// Max pending events before dropping oldest.
    max_pending: usize,
    dropped_count: u64,
}

/// Event socket server. Runs on its own thread.
pub struct EventServer {
    listener: UnixListener,
    clients: HashMap<u64, ClientState>,
    next_client_id: u64,
    desktop_state: Arc<ArcSwap<DesktopState>>,
}

impl EventServer {
    pub fn new(
        socket_path: &Path,
        desktop_state: Arc<ArcSwap<DesktopState>>,
    ) -> std::io::Result<Self> {
        // Remove stale socket
        let _ = std::fs::remove_file(socket_path);
        let listener = UnixListener::bind(socket_path)?;
        listener.set_nonblocking(true)?;

        // Set permissions: 0700 (only compositor user)
        use std::os::unix::fs::PermissionsExt;
        std::fs::set_permissions(socket_path,
            std::fs::Permissions::from_mode(0o700))?;

        Ok(Self {
            listener,
            clients: HashMap::new(),
            next_client_id: 0,
            desktop_state,
        })
    }

    /// Accept new connections. Called when listener is readable.
    pub fn accept_connections(&mut self) {
        loop {
            match self.listener.accept() {
                Ok((stream, _addr)) => {
                    // Get peer PID via SO_PEERCRED
                    let pid = get_peer_pid(&stream);
                    stream.set_nonblocking(true).ok();

                    let id = self.next_client_id;
                    self.next_client_id += 1;

                    self.clients.insert(id, ClientState {
                        stream: BufWriter::new(stream),
                        agent_id: None, // Resolved on first event
                        pid,
                        seq: 0,
                        pending: std::collections::VecDeque::new(),
                        max_pending: 10_000,
                        dropped_count: 0,
                    });

                    tracing::debug!(client_id = id, pid, "event socket: client connected");
                }
                Err(ref e) if e.kind() == std::io::ErrorKind::WouldBlock => break,
                Err(e) => {
                    tracing::warn!("event socket accept error: {}", e);
                    break;
                }
            }
        }
    }

    /// Broadcast an event to all connected clients, filtered by capabilities.
    pub fn broadcast(&mut self, event: &DesktopEvent, by: Option<&AgentId>) {
        let state = self.desktop_state.load();
        let required_path = event_required_path(event);
        let mut disconnected = Vec::new();

        for (&client_id, client) in self.clients.iter_mut() {
            // Resolve agent_id lazily
            if client.agent_id.is_none() {
                client.agent_id = state.agents.values()
                    .find(|a| a.pid == client.pid)
                    .map(|a| a.id.clone());
            }

            // Filter: check if this agent has read access to the required path
            let authorized = match (&client.agent_id, &required_path) {
                (Some(aid), Some(path)) => {
                    state.agents.get(aid)
                        .map(|a| has_read_capability(&a.capabilities, path))
                        .unwrap_or(false)
                }
                (None, _) => {
                    // Unregistered PID: only system events
                    matches!(event,
                        DesktopEvent::ConfigReloaded |
                        DesktopEvent::EventsDropped { .. }
                    )
                }
                (_, None) => true, // System events go to all registered agents
            };

            if !authorized {
                continue;
            }

            // Increment per-agent sequence number
            client.seq += 1;

            let envelope = EventEnvelope {
                v: 1,
                seq: client.seq,
                event: event.clone(),
                by: by.cloned(),
            };

            let line = match serde_json::to_string(&envelope) {
                Ok(mut s) => { s.push('\n'); s }
                Err(_) => continue,
            };

            // Try to write directly
            match client.stream.write_all(line.as_bytes())
                .and_then(|_| client.stream.flush())
            {
                Ok(()) => {}
                Err(ref e) if e.kind() == std::io::ErrorKind::WouldBlock => {
                    // Client is slow: buffer the event
                    if client.pending.len() >= client.max_pending {
                        // Drop oldest events
                        client.pending.pop_front();
                        client.dropped_count += 1;
                    }
                    client.pending.push_back(line);
                }
                Err(_) => {
                    // Client disconnected
                    disconnected.push(client_id);
                }
            }
        }

        // Clean up disconnected clients
        for id in disconnected {
            tracing::debug!(client_id = id, "event socket: client disconnected");
            self.clients.remove(&id);
        }
    }

    /// Drain pending events for clients that are now writable.
    pub fn drain_pending(&mut self) {
        let mut disconnected = Vec::new();

        for (&client_id, client) in self.clients.iter_mut() {
            while let Some(line) = client.pending.front() {
                match client.stream.write_all(line.as_bytes())
                    .and_then(|_| client.stream.flush())
                {
                    Ok(()) => { client.pending.pop_front(); }
                    Err(ref e) if e.kind() == std::io::ErrorKind::WouldBlock => break,
                    Err(_) => {
                        disconnected.push(client_id);
                        break;
                    }
                }
            }

            // Send events_dropped notification if needed
            if client.dropped_count > 0 && client.pending.is_empty() {
                let drop_event = DesktopEvent::EventsDropped { count: client.dropped_count };
                client.seq += 1;
                let envelope = EventEnvelope {
                    v: 1,
                    seq: client.seq,
                    event: drop_event,
                    by: None,
                };
                if let Ok(mut line) = serde_json::to_string(&envelope) {
                    line.push('\n');
                    let _ = client.stream.write_all(line.as_bytes())
                        .and_then(|_| client.stream.flush());
                }
                client.dropped_count = 0;
            }
        }

        for id in disconnected {
            self.clients.remove(&id);
        }
    }
}

/// Get peer PID from a Unix stream via SO_PEERCRED.
fn get_peer_pid(stream: &UnixStream) -> u32 {
    use std::os::fd::AsFd;
    use nix::sys::socket::sockopt::PeerCredentials;
    use nix::sys::socket::getsockopt;

    getsockopt(&stream.as_fd(), PeerCredentials)
        .map(|cred| cred.pid() as u32)
        .unwrap_or(0)
}

/// Determine the FUSE path required to receive this event.
/// Returns None for system events (delivered to all registered agents).
fn event_required_path(event: &DesktopEvent) -> Option<String> {
    match event {
        DesktopEvent::WindowOpened { id, .. } |
        DesktopEvent::WindowClosed { id } |
        DesktopEvent::WindowFocused { id } |
        DesktopEvent::WindowGeometryChanged { id, .. } |
        DesktopEvent::WindowUrgent { id, .. } |
        DesktopEvent::WindowOutputChanged { id, .. } => {
            Some(format!("/desktop/windows/{}", id.0))
        }
        DesktopEvent::WindowTitleChanged { id, .. } => {
            Some(format!("/desktop/windows/{}/title", id.0))
        }
        DesktopEvent::WindowWorkspaceChanged { id, .. } |
        DesktopEvent::WindowFullscreenChanged { id, .. } |
        DesktopEvent::WindowFloatingChanged { id, .. } => {
            Some(format!("/desktop/windows/{}", id.0))
        }
        DesktopEvent::TerminalCwdChanged { id, .. } |
        DesktopEvent::TerminalCommandChanged { id, .. } => {
            Some(format!("/desktop/windows/{}/terminal", id.0))
        }
        DesktopEvent::WorkspaceSwitched { .. } |
        DesktopEvent::WorkspaceCreated { .. } |
        DesktopEvent::WorkspaceDeleted { .. } => {
            Some("/desktop/workspaces".to_string())
        }
        DesktopEvent::OutputConnected { .. } |
        DesktopEvent::OutputDisconnected { .. } |
        DesktopEvent::OutputScaleChanged { .. } |
        DesktopEvent::OutputResolutionChanged { .. } |
        DesktopEvent::OutputPositionChanged { .. } |
        DesktopEvent::FocusedOutputChanged { .. } => {
            Some("/desktop/outputs".to_string())
        }
        DesktopEvent::ClipboardChanged |
        DesktopEvent::PrimarySelectionChanged => {
            Some("/desktop/clipboard".to_string())
        }
        DesktopEvent::NotificationReceived { .. } |
        DesktopEvent::NotificationDismissed { .. } => {
            Some("/desktop/notifications".to_string())
        }
        DesktopEvent::AgentRegistered { .. } |
        DesktopEvent::AgentDeregistered { .. } |
        DesktopEvent::AgentStatusChanged { .. } |
        DesktopEvent::AgentCapabilityGranted { .. } |
        DesktopEvent::AgentCapabilityRevoked { .. } |
        DesktopEvent::AllAgentCapabilitiesRevoked => {
            Some("/desktop/agents".to_string())
        }
        // System events go to all registered agents
        DesktopEvent::ConfigReloaded |
        DesktopEvent::EventsDropped { .. } => None,
    }
}
```

---

## Inode Invalidation Thread

Runs on a dedicated thread to avoid the known deadlock when `notify_inval_inode`
is called while a FUSE operation holds kernel page locks on the same inode.

```rust
// src/notifier.rs

use fuser::{INodeNo, Notifier};
use std::ffi::OsStr;

/// Messages sent to the invalidation thread.
pub enum InvalidationMsg {
    /// Invalidate all cached data for an inode (content changed).
    InvalInode(u64),
    /// Invalidate a directory entry (child added/removed).
    InvalEntry { parent: u64, name: String },
    /// Shutdown.
    Shutdown,
}

/// Start the invalidation thread. Returns a sender for posting invalidations.
pub fn start_invalidation_thread(
    notifier: Notifier,
) -> std::sync::mpsc::Sender<InvalidationMsg> {
    let (tx, rx) = std::sync::mpsc::channel();

    std::thread::Builder::new()
        .name("fuse-invalidator".to_string())
        .spawn(move || {
            for msg in rx {
                match msg {
                    InvalidationMsg::InvalInode(ino) => {
                        // Invalidate all cached data. offset=0, len=-1.
                        let _ = notifier.inval_inode(INodeNo(ino), 0, -1);
                    }
                    InvalidationMsg::InvalEntry { parent, name } => {
                        let _ = notifier.inval_entry(
                            INodeNo(parent),
                            OsStr::new(&name),
                        );
                    }
                    InvalidationMsg::Shutdown => break,
                }
            }
        })
        .expect("failed to spawn invalidation thread");

    tx
}
```

The compositor calls `invalidation_tx.send()` whenever it publishes a new
`DesktopState` snapshot, invalidating inodes for changed files. This forces
any `stat()` polling agents to re-read the content.

---

## Integration with Compositor

### Full-Scope Setup (sidecar `ai-os-fused`)

```rust
// In ai-os-compositor/src/main.rs (init sequence step 18+)

// 1. Create shared state
let desktop_state = Arc::new(ArcSwap::new(Arc::new(DesktopState::default())));

// 2. Create compositor command endpoint for fused sidecar
let cmd_sock_path = xdg_runtime_dir.join("ai-os/fused-cmd.sock");
let cmd_server = start_fused_command_server(&cmd_sock_path, handle.clone())?;

// 3. Export state snapshot channel (memfd + generation counter)
let shared_state = SharedStatePublisher::new(desktop_state.clone())?;

// 4. Spawn ai-os-fused sidecar
let mount_point = xdg_runtime_dir.join("ai-os/desktop");
let fused = spawn_ai_os_fused(SidecarConfig {
    mount_point: mount_point.clone(),
    events_sock: xdg_runtime_dir.join("ai-os/events.sock"),
    cmd_sock: cmd_sock_path.clone(),
    shared_state_fd: shared_state.memfd(),
})?;

// 5. Monitor sidecar process and restart/fail-safe on exit
register_sidecar_supervision(fused.pid())?;
```

Bootstrap/developer mode may still run FUSE in-process, but full-scope default
uses the sidecar to isolate compositor stability from FUSE faults.

### Publishing State Updates

```rust
// In State::refresh_and_flush() (called after each event loop tick)

fn publish_desktop_state(&mut self) {
    let new_state = self.build_desktop_state();
    let old_state = self.desktop_state.load();

    // Publish atomically (local + shared memfd for ai-os-fused)
    self.desktop_state.store(Arc::new(new_state.clone()));
    self.shared_state.publish(&new_state);

    // Diff old vs new and notify sidecar to invalidate changed inodes
    let changed_paths = self.diff_paths(&old_state, &new_state);
    let _ = self.fused_notifier.send(FusedMsg::Invalidate(changed_paths));

    // Broadcast events
    for event in self.pending_events.drain(..) {
        let _ = self.event_broadcast_tx.send(event);
    }
}
```

---

## Testing Strategy

### Unit Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_inode_table_lookup_and_forget() {
        let table = InodeTable::new();
        let (ino, new) = table.lookup_or_create(INO_WINDOWS, OsStr::new("42"), NodeType::Directory);
        assert!(new);
        assert!(ino >= DYNAMIC_INO_START);

        let (ino2, new2) = table.lookup_or_create(INO_WINDOWS, OsStr::new("42"), NodeType::Directory);
        assert!(!new2);
        assert_eq!(ino, ino2);

        // Path reconstruction
        let path = table.inode_to_path(ino).unwrap();
        assert_eq!(path, "/desktop/windows/42");

        // Forget
        assert!(!table.forget(ino, 1)); // nlookup was 2 (two lookups)
        assert!(table.forget(ino, 1));  // Now 0, removed
        assert!(table.get(ino).is_none());
    }

    #[test]
    fn test_read_dispatch() {
        let state = DesktopState {
            windows: BTreeMap::from([(WindowId(42), WindowInfo {
                title: "test".into(),
                app_id: "foot".into(),
                ..Default::default()
            })]),
            ..Default::default()
        };

        assert_eq!(read_value(&state, "/desktop/windows/42/title").unwrap(), "test");
        assert_eq!(read_value(&state, "/desktop/windows/42/app-id").unwrap(), "foot");
        assert!(read_value(&state, "/desktop/windows/99/title").is_err());
    }

    #[test]
    fn test_format_parsing() {
        assert_eq!(format::parse_bool("true").unwrap(), true);
        assert_eq!(format::parse_bool("FALSE").unwrap(), false);
        assert_eq!(format::parse_bool("1").unwrap(), true);
        assert_eq!(format::parse_bool("0").unwrap(), false);
        assert_eq!(format::parse_bool("true\n").unwrap(), true);
        assert!(format::parse_bool("maybe").is_err());
    }
}
```

### Integration Tests (with Headless Backend)

Integration tests mount the real FUSE filesystem (requires FUSE kernel module)
and exercise the full path: file operation -> FUSE handler -> command channel
-> mock compositor -> response.

```rust
#[cfg(test)]
mod integration {
    // Requires: running as root or `user_allow_other` in /etc/fuse.conf
    // Gated behind: #[cfg(feature = "integration-tests")]

    #[test]
    fn test_read_window_title() {
        let mount = setup_test_mount();  // Creates DesktopFs with mock state
        let title = std::fs::read_to_string(
            mount.path().join("windows/42/title")
        ).unwrap();
        assert_eq!(title, "test window");
    }

    #[test]
    fn test_write_focus() {
        let mount = setup_test_mount();
        std::fs::write(
            mount.path().join("windows/42/focused"),
            "true"
        ).unwrap();
        // Verify command was received by mock compositor
        let cmd = mount.recv_command();
        assert!(matches!(cmd, DesktopCommand::FocusWindow(WindowId(42))));
    }
}
```

---

## Implementation Milestones

| Milestone | What's Built | What Works |
|-----------|-------------|------------|
| M3-a: Skeleton | DesktopFs struct, inode table, mount/unmount | `ls /desktop/` shows directories |
| M3-b: Read path | read.rs dispatch, all read files | `cat /desktop/windows/*/title` works |
| M3-c: Write path | write.rs dispatch, command channel | `echo true > /desktop/windows/42/focused` works |
| M3-d: Security | Capability checks on read/write | Unauthorized reads return EACCES |
| M3-e: Events | Event socket server, broadcasting | `socat` receives filtered JSON events |
| M3-f: Invalidation | Notifier thread, inode invalidation | `stat()` polling detects changes |
| M3-g: Agent lifecycle | Register, self symlink, forget | Full agent bootstrap works |
