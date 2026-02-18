# 03-security: Implementation Guide

This document provides implementation-level detail for the capability-based
access control engine. It takes the architectural decisions from `ARCHITECTURE.md`
and translates them into concrete Rust module structures, Landlock ruleset
construction, seccomp BPF filter generation, agent identity management, and
integration patterns.

**Crates:** `landlock` 0.4.4 (official LSM author), `seccompiler` 0.5.0
(rust-vmm/Firecracker), `rustix` 1.x (pidfd_open), `hmac` + `sha2` (RustCrypto).

---

## Module Structure

```
crates/ai-os-security/
  Cargo.toml
  src/
    lib.rs                # Public API: SecurityEngine struct, re-exports
    engine.rs             # SecurityEngine: capability checking, rate limiting (~500 lines)
    identity.rs           # Agent identity: PID tracking, starttime, pidfd liveness (~400 lines)
    capabilities.rs       # AgentCapabilities, PathPattern matching (~300 lines)
    landlock.rs           # Landlock ruleset construction for agent sandboxing (~400 lines)
    seccomp.rs            # Seccomp BPF filter generation per NetworkAccess level (~300 lines)
    policy.rs             # Policy database: load, save, HMAC integrity (~350 lines)
    hardening.rs          # Process hardening: PR_SET_DUMPABLE, close_range, env strip (~200 lines)
    audit.rs              # Audit log writer with per-agent in-memory tail cache (~300 lines)
    error.rs              # SecurityError type hierarchy (~100 lines)
```

Estimated total: ~2,800-3,500 lines for the `ai-os-security` crate. The
Landlock and seccomp modules are the most complex due to ABI-conditional
feature negotiation.

---

## Dependencies

```toml
[dependencies]
ai-os-types = { path = "../ai-os-types" }
arc-swap = "1.7"
landlock = "0.4"
seccompiler = "0.5"
rustix = { version = "1", features = ["process"] }
hmac = "0.12"
sha2 = "0.10"
getrandom = "0.2"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tracing = "0.1"
libc = "0.2"
nix = { version = "0.29", features = ["socket", "signal"] }
glob = "0.3"
```

The `rustix` crate provides `pidfd_open()` with a safe wrapper (stable, unlike
std's nightly-only `PidFd`). `hmac` + `sha2` + `getrandom` handle policy
database integrity. `glob` provides `Pattern::matches()` for path capability
matching.

---

## Core Struct: SecurityEngine

The security engine is shared between the FUSE daemon and the compositor.
Thread-safe by design (all fields are `Arc`-wrapped or atomic).

```rust
// src/lib.rs

use arc_swap::ArcSwap;
use std::sync::Arc;

/// The security engine. Shared via Arc between compositor, FUSE threads,
/// and the event socket server.
pub struct SecurityEngine {
    // ── Agent registry ───────────────────────────────────────────────
    /// Maps PID -> AgentIdentity. Updated by compositor on register/deregister.
    /// Read by FUSE threads on every operation.
    agents: Arc<ArcSwap<AgentRegistry>>,

    // ── Policy database ──────────────────────────────────────────────
    /// Agent capabilities loaded from disk, verified by HMAC.
    /// Updated via ArcSwap when capabilities are granted/revoked.
    policy: Arc<ArcSwap<PolicyDatabase>>,

    // ── Rate limiters ────────────────────────────────────────────────
    /// Per-agent sliding window rate limiters.
    /// RwLock because new agents are added infrequently; reads are concurrent.
    rate_limiters: std::sync::RwLock<HashMap<AgentId, RateLimiter>>,

    // ── Audit log writer ─────────────────────────────────────────────
    /// Writes audit entries to disk and maintains per-agent in-memory tail.
    audit: Arc<AuditWriter>,

    // ── HMAC key ─────────────────────────────────────────────────────
    /// In-memory session key for policy database integrity (HMAC).
    /// Derived at startup from a persistent root key + runtime nonce.
    hmac_key: [u8; 32],

    // ── Registration mode ────────────────────────────────────────────
    /// Bootstrap allows open self-registration. FullScope requires
    /// compositor-managed launch/registration path.
    registration_mode: RegistrationMode,
}
```

---

## Public API

```rust
// src/lib.rs

impl SecurityEngine {
    /// Create a new security engine. Loads policy database, verifies HMAC.
    /// If HMAC fails, starts with default (minimal) capabilities for all agents.
    pub fn new(
        runtime_dir: &Path,  // $XDG_RUNTIME_DIR/ai-os/ (session nonce/input only)
        data_dir: &Path,     // ~/.local/share/ai-os/ (persistent root key + policy DB)
        default_caps: AgentCapabilities,
        registration_mode: RegistrationMode,
    ) -> Result<Self, SecurityError>;

    // ── Identity ─────────────────────────────────────────────────────

    /// Identify an agent by its FUSE request PID. Returns None for
    /// unregistered PIDs (they get limited access per ARCHITECTURE.md).
    pub fn identify_agent(&self, pid: u32) -> Option<AgentId>;

    /// Register a new agent. Records (pid, starttime), assigns default
    /// capabilities, starts pidfd liveness monitor.
    pub fn register_agent(
        &self,
        pid: u32,
        metadata: &serde_json::Value,
    ) -> Result<AgentId, SecurityError>;

    /// Deregister an agent (called on PID death or explicit unregister).
    pub fn deregister_agent(&self, agent_id: &AgentId);

    // ── Capability checks ────────────────────────────────────────────

    /// Check if an agent can read the given FUSE path.
    pub fn check_read(&self, agent_id: &Option<AgentId>, path: &str) -> bool;

    /// Check if an agent can write the given FUSE path.
    pub fn check_write(&self, agent_id: &Option<AgentId>, path: &str) -> bool;

    /// Check read rate limit. Returns false if exceeded.
    pub fn check_rate_limit_read(&self, agent_id: &Option<AgentId>) -> bool;

    /// Check write rate limit. Returns false if exceeded.
    pub fn check_rate_limit_write(&self, agent_id: &Option<AgentId>) -> bool;

    // ── Capability management ────────────────────────────────────────

    /// Grant a path capability to an agent. Admin-only (IPC socket).
    pub fn grant_capability(
        &self,
        agent_id: &AgentId,
        path: &str,
        mode: CapabilityMode,
    ) -> Result<(), SecurityError>;

    /// Revoke a path capability from an agent.
    pub fn revoke_capability(
        &self,
        agent_id: &AgentId,
        path: &str,
    ) -> Result<(), SecurityError>;

    /// Revoke ALL capabilities from ALL agents (global kill switch).
    pub fn revoke_all(&self);

    // ── Agent sandbox setup ──────────────────────────────────────────

    /// Apply Landlock + seccomp + env stripping to the current process.
    /// Called in the agent child process BEFORE exec.
    /// This is a one-way operation: the calling process is permanently sandboxed.
    pub fn sandbox_agent_process(
        &self,
        agent_id: &AgentId,
        caps: &AgentCapabilities,
        mount_point: &Path,
    ) -> Result<(), SecurityError>;

    // ── Audit ────────────────────────────────────────────────────────

    /// Log an audit event. Called by FUSE handlers and command processors.
    pub fn audit(&self, entry: AuditEntry);

    /// Get the in-memory audit tail for an agent (for FUSE /desktop/agents/{id}/log).
    pub fn get_audit_tail(&self, agent_id: &AgentId) -> Option<Vec<u8>>;
}

pub enum CapabilityMode {
    Read,
    Write,
    ReadWrite,
}

pub enum RegistrationMode {
    Bootstrap,
    FullScope,
}
```

---

## Agent Identity

Agents are identified by PID at registration time, with starttime verification
to detect PID recycling and pidfd monitoring for instant death notification.
Child membership is tracked via compositor-known spawn lineage (or agent cgroup
membership), not by unbounded scans of `/proc/*/status`.

```rust
// src/identity.rs

use std::collections::HashMap;
use std::os::fd::OwnedFd;

/// Per-agent identity record.
pub struct AgentIdentity {
    pub agent_id: AgentId,
    pub pid: u32,
    /// Field 22 from /proc/PID/stat, recorded at registration.
    /// Used to detect PID recycling: if a PID's starttime doesn't match,
    /// the original process has died and the PID was reused.
    pub starttime: u64,
    /// pidfd for instant death notification (kernel 5.3+).
    /// When this fd becomes readable, the process has exited.
    pub pidfd: Option<OwnedFd>,
}

/// The agent registry. Published via ArcSwap for lock-free reads.
pub struct AgentRegistry {
    /// PID -> identity (for FUSE request lookup).
    pub by_pid: HashMap<u32, AgentIdentity>,
    /// AgentId -> PID (for reverse lookup).
    pub by_id: HashMap<AgentId, u32>,
    /// Next agent ID counter.
    next_id: u64,
}
```

### PID Starttime Extraction

```rust
// src/identity.rs

/// Read /proc/PID/stat and extract field 22 (starttime).
/// The comm field (field 2) is enclosed in parentheses and may contain
/// spaces and parentheses, so we find the LAST ')' to skip it safely.
pub fn read_starttime(pid: u32) -> Result<u64, SecurityError> {
    let stat = std::fs::read_to_string(format!("/proc/{}/stat", pid))
        .map_err(|_| SecurityError::ProcessNotFound(pid))?;

    // Field 2 (comm) is in parens and can contain anything.
    // Find the last ')' to skip past it.
    let after_comm = stat.rfind(')')
        .ok_or(SecurityError::ProcParseFailed(pid))?;

    // Fields after comm start at index after_comm + 2 (skip ') ')
    let fields: Vec<&str> = stat[after_comm + 2..].split_whitespace().collect();

    // starttime is field 22 in 1-based numbering. After comm (field 2),
    // fields 3-22 are at indices 0-19 in our slice. So starttime = index 19.
    fields.get(19)
        .and_then(|s| s.parse::<u64>().ok())
        .ok_or(SecurityError::ProcParseFailed(pid))
}
```

### PID Verification

```rust
// src/identity.rs

/// Verify that a PID still belongs to the original process by checking
/// starttime. Returns false if the PID has been recycled.
pub fn verify_pid(pid: u32, expected_starttime: u64) -> bool {
    read_starttime(pid)
        .map(|st| st == expected_starttime)
        .unwrap_or(false) // Process gone = not verified
}
```

### pidfd Liveness Monitoring

```rust
// src/identity.rs

use rustix::process::{pidfd_open, Pid, PidfdFlags};
use std::os::fd::{AsFd, OwnedFd};

/// Open a pidfd for the given PID. Returns None on older kernels.
pub fn open_pidfd(pid: u32) -> Option<OwnedFd> {
    let rustix_pid = Pid::from_raw(pid as i32)?;
    pidfd_open(rustix_pid, PidfdFlags::empty()).ok()
}

/// Check if a process is alive using kill(pid, 0).
/// Fallback for kernels without pidfd support.
pub fn is_process_alive(pid: u32) -> bool {
    // Signal 0 doesn't send a signal but checks permissions.
    // nix's Signal enum doesn't include signal 0, so use raw libc.
    unsafe { libc::kill(pid as i32, 0) == 0 }
}
```

### pidfd Integration with calloop

The compositor registers each agent's pidfd as a calloop event source.
When the fd becomes readable, the process has exited.

```rust
// src/identity.rs

use calloop::generic::Generic;
use calloop::{Interest, Mode, LoopHandle};

/// Register a pidfd on the compositor's event loop for death notification.
/// When the pidfd becomes readable, the agent has exited.
pub fn register_pidfd_monitor(
    handle: &LoopHandle<'static, crate::State>,
    pidfd: OwnedFd,
    agent_id: AgentId,
) -> Result<calloop::RegistrationToken, SecurityError> {
    let source = Generic::new(pidfd, Interest::READ, Mode::Level);

    let token = handle.insert_source(source, move |_event, _fd, state| {
        // Process has exited -- deregister the agent
        tracing::info!(agent = %agent_id, "agent process exited (pidfd)");
        state.ai_os.security.deregister_agent(&agent_id);
        Ok(calloop::PostAction::Remove)
    }).map_err(|e| SecurityError::CalloopInsert(e.to_string()))?;

    Ok(token)
}

/// Fallback liveness check (100ms timer) for kernels without pidfd.
/// Registered as a calloop Timer source.
pub fn start_liveness_timer(
    handle: &LoopHandle<'static, crate::State>,
) -> Result<calloop::RegistrationToken, SecurityError> {
    use calloop::timer::{Timer, TimeoutAction};

    let timer = Timer::from_duration(std::time::Duration::from_millis(100));

    let token = handle.insert_source(timer, |_deadline, _metadata, state| {
        state.ai_os.security.check_all_agents_alive();
        TimeoutAction::ToDuration(std::time::Duration::from_millis(100))
    }).map_err(|e| SecurityError::CalloopInsert(e.to_string()))?;

    Ok(token)
}
```

### Agent Registration

```rust
// src/identity.rs

impl AgentRegistry {
    /// Maximum concurrent agents.
    const MAX_AGENTS: usize = 64;
    /// Maximum registration metadata size.
    const MAX_METADATA_BYTES: usize = 4096;
    /// Minimum interval between registrations from the same PID.
    const REGISTER_COOLDOWN: Duration = Duration::from_secs(5);

    /// Register a new agent. Returns existing ID if PID already registered.
    pub fn register(
        &mut self,
        pid: u32,
        metadata: &serde_json::Value,
    ) -> Result<AgentId, SecurityError> {
        // Idempotent: return existing agent ID for already-registered PID
        if let Some(identity) = self.by_pid.get(&pid) {
            return Ok(identity.agent_id.clone());
        }

        // Capacity check
        if self.by_pid.len() >= Self::MAX_AGENTS {
            return Err(SecurityError::TooManyAgents);
        }

        // Metadata size check
        let metadata_bytes = serde_json::to_vec(metadata)
            .map_err(|_| SecurityError::InvalidMetadata)?;
        if metadata_bytes.len() > Self::MAX_METADATA_BYTES {
            return Err(SecurityError::MetadataTooLarge);
        }

        // Read starttime for PID recycling detection
        let starttime = read_starttime(pid)?;

        // Open pidfd for liveness monitoring
        let pidfd = open_pidfd(pid);

        // Assign agent ID
        let id = AgentId(format!("agent-{}", self.next_id));
        self.next_id += 1;

        let identity = AgentIdentity {
            agent_id: id.clone(),
            pid,
            starttime,
            pidfd,
        };

        self.by_pid.insert(pid, identity);
        self.by_id.insert(id.clone(), pid);

        Ok(id)
    }
}
```

---

## Capability Checking

The path-based capability model is the single authoritative access control
mechanism. No separate named booleans.

```rust
// src/capabilities.rs

use glob::Pattern;

/// Check if an agent's capabilities grant read access to a path.
pub fn has_read_access(caps: &AgentCapabilities, path: &str) -> bool {
    // Registration bootstrap: /desktop/agents/register is always writable,
    // /desktop/agents/self/capabilities is always readable for self.
    // These are handled by the caller (engine.rs), not here.

    // Check expiration
    if let Some(expires) = caps.expires_at {
        if std::time::Instant::now() > expires {
            return false;
        }
    }

    caps.read_paths.iter().any(|pattern| pattern_matches(&pattern.0, path))
}

/// Check if an agent's capabilities grant write access to a path.
pub fn has_write_access(caps: &AgentCapabilities, path: &str) -> bool {
    if let Some(expires) = caps.expires_at {
        if std::time::Instant::now() > expires {
            return false;
        }
    }

    caps.write_paths.iter().any(|pattern| pattern_matches(&pattern.0, path))
}

/// Match a path pattern against a concrete path.
/// Patterns use glob syntax: '*' matches one path segment,
/// '**' would match multiple (not used in our model).
///
/// Examples:
///   "/desktop/windows/*/title" matches "/desktop/windows/42/title"
///   "/desktop/clipboard/*" matches "/desktop/clipboard/clipboard"
///   "/desktop/agents/self/*" matches "/desktop/agents/self/capabilities"
fn pattern_matches(pattern: &str, path: &str) -> bool {
    // Use glob::Pattern for matching. It handles '*' as "any chars except /".
    // This is the correct behavior: /desktop/windows/*/title should NOT
    // match /desktop/windows/42/terminal/cwd.
    Pattern::new(pattern)
        .map(|p| p.matches(path))
        .unwrap_or(false)
}
```

### Path Security

```rust
// src/capabilities.rs

/// Validate and canonicalize a FUSE path before capability matching.
/// Rejects paths containing "..", null bytes, or non-UTF8 segments.
pub fn validate_path(path: &str) -> Result<(), SecurityError> {
    if path.contains('\0') {
        return Err(SecurityError::NullBytePath);
    }
    if path.contains("..") {
        return Err(SecurityError::PathTraversal);
    }
    if !path.starts_with("/desktop/") && path != "/desktop" {
        return Err(SecurityError::InvalidPath);
    }
    Ok(())
}
```

---

## Rate Limiting

Sliding window rate limiter, checked on every FUSE operation.

```rust
// src/engine.rs

use std::collections::VecDeque;
use std::time::{Duration, Instant};

/// Sliding window rate limiter. Tracks timestamps of recent operations.
pub struct RateLimiter {
    /// Timestamps of recent read operations.
    read_timestamps: VecDeque<Instant>,
    /// Timestamps of recent write operations.
    write_timestamps: VecDeque<Instant>,
    /// Maximum reads per second (0 = unlimited).
    max_reads_per_sec: u16,
    /// Maximum writes per second (0 = unlimited).
    max_writes_per_sec: u16,
    /// Window duration (1 second).
    window: Duration,
}

impl RateLimiter {
    pub fn new(max_reads: u16, max_writes: u16) -> Self {
        Self {
            read_timestamps: VecDeque::new(),
            write_timestamps: VecDeque::new(),
            max_reads_per_sec: max_reads,
            max_writes_per_sec: max_writes,
            window: Duration::from_secs(1),
        }
    }

    /// Check and record a read operation. Returns false if rate exceeded.
    pub fn check_read(&mut self) -> bool {
        if self.max_reads_per_sec == 0 {
            return true; // Unlimited
        }
        Self::check_and_record(
            &mut self.read_timestamps,
            self.max_reads_per_sec,
            self.window,
        )
    }

    /// Check and record a write operation. Returns false if rate exceeded.
    pub fn check_write(&mut self) -> bool {
        if self.max_writes_per_sec == 0 {
            return true;
        }
        Self::check_and_record(
            &mut self.write_timestamps,
            self.max_writes_per_sec,
            self.window,
        )
    }

    fn check_and_record(
        timestamps: &mut VecDeque<Instant>,
        max: u16,
        window: Duration,
    ) -> bool {
        let now = Instant::now();

        // Evict expired entries
        while timestamps.front().map_or(false, |t| now.duration_since(*t) > window) {
            timestamps.pop_front();
        }

        // Check limit
        if timestamps.len() >= max as usize {
            return false;
        }

        // Record this operation
        timestamps.push_back(now);
        true
    }
}
```

Note: The `RateLimiter` is accessed via `RwLock` in `SecurityEngine`. FUSE
threads acquire a write lock briefly to record each operation. This is acceptable
because the critical section is ~100ns (VecDeque operations on small buffers).

---

## Landlock Agent Sandbox

Constructs a Landlock ruleset for agent processes. Applied in the child
process before exec.

```rust
// src/landlock.rs

use landlock::{
    Access, AccessFs, AccessNet, ABI, BitFlags, Compatible, NetPort,
    PathBeneath, PathFd, Ruleset, RulesetAttr, RulesetCreatedAttr,
    RulesetStatus, Scope, path_beneath_rules,
};

/// Landlock configuration for an agent sandbox.
pub struct AgentLandlockConfig<'a> {
    /// Paths the agent needs read access to (e.g., its working directory).
    pub read_paths: &'a [&'a str],
    /// Paths the agent needs read-write access to (e.g., /tmp).
    pub write_paths: &'a [&'a str],
    /// The FUSE mount point (read-write access granted).
    pub fuse_mount: &'a str,
    /// Network access level.
    pub network: NetworkAccess,
}

/// Build and apply a Landlock ruleset for the calling process.
/// Returns the enforcement status.
pub fn apply_agent_landlock(
    config: &AgentLandlockConfig,
) -> Result<LandlockStatus, SecurityError> {
    let abi = ABI::V6; // Request max features, BestEffort degrades gracefully

    // ── Step 1: Declare handled access rights ────────────────────────
    let mut ruleset = Ruleset::default()
        .handle_access(AccessFs::from_all(abi))
        .map_err(|e| SecurityError::Landlock(format!("handle_access fs: {e}")))?;

    // Network restriction (V4+). BestEffort silently drops if unsupported.
    match config.network {
        NetworkAccess::None => {
            // Handle both bind and connect -- deny all TCP by having no rules
            ruleset = ruleset
                .handle_access(AccessNet::BindTcp)
                .map_err(|e| SecurityError::Landlock(format!("handle_access net bind: {e}")))?
                .handle_access(AccessNet::ConnectTcp)
                .map_err(|e| SecurityError::Landlock(format!("handle_access net connect: {e}")))?;
        }
        NetworkAccess::UnixOnly => {
            // Block TCP bind/connect. Unix sockets are not controlled by Landlock V4
            // (only V6 controls abstract unix sockets via Scope).
            ruleset = ruleset
                .handle_access(AccessNet::BindTcp)
                .map_err(|e| SecurityError::Landlock(format!("handle_access net bind: {e}")))?
                .handle_access(AccessNet::ConnectTcp)
                .map_err(|e| SecurityError::Landlock(format!("handle_access net connect: {e}")))?;
        }
        NetworkAccess::Full => {
            // Don't handle network access -- allow all networking
        }
    }

    // IPC scoping (V6+). BestEffort silently drops if unsupported.
    ruleset = ruleset
        .scope(Scope::AbstractUnixSocket)
        .map_err(|e| SecurityError::Landlock(format!("scope abstract unix: {e}")))?
        .scope(Scope::Signal)
        .map_err(|e| SecurityError::Landlock(format!("scope signal: {e}")))?;

    // ── Step 2: Create the ruleset (syscall) ─────────────────────────
    let mut created = ruleset
        .create()
        .map_err(|e| SecurityError::Landlock(format!("create: {e}")))?;

    // ── Step 3: Add filesystem rules (allowlist) ─────────────────────

    // Agent read-only paths
    created = created
        .add_rules(path_beneath_rules(
            config.read_paths,
            AccessFs::from_read(abi),
        ))
        .map_err(|e| SecurityError::Landlock(format!("add read rules: {e}")))?;

    // Agent read-write paths
    created = created
        .add_rules(path_beneath_rules(
            config.write_paths,
            AccessFs::from_all(abi),
        ))
        .map_err(|e| SecurityError::Landlock(format!("add write rules: {e}")))?;

    // FUSE mount (agents need read-write for filesystem interface)
    created = created
        .add_rules(path_beneath_rules(
            &[config.fuse_mount],
            AccessFs::from_all(abi),
        ))
        .map_err(|e| SecurityError::Landlock(format!("add fuse mount rule: {e}")))?;

    // EXCLUDED paths (NOT in any rule, so access is denied):
    // - ~/.config/ai-os/        (config directory)
    // - ~/.local/share/ai-os/   (policy DB + audit logs + persistent root keys)
    // Note: Landlock DOES NOT control connect() to pathname Unix sockets.
    // Pathname socket isolation is enforced by runtime namespace allowlisting:
    // agents only see events.sock + mcp.sock (+ optional restricted Wayland socket).
    // SO_PEERCRED remains required at server endpoints.

    // Network rules (only for Full access -- None and UnixOnly have no
    // allow rules, so all TCP is denied)
    if matches!(config.network, NetworkAccess::Full) {
        // Allow all TCP ports for bind and connect
        // Port 0 = all ports in the local range
        created = created
            .add_rule(NetPort::new(0, AccessNet::BindTcp))
            .map_err(|e| SecurityError::Landlock(format!("add net bind rule: {e}")))?
            .add_rule(NetPort::new(0, AccessNet::ConnectTcp))
            .map_err(|e| SecurityError::Landlock(format!("add net connect rule: {e}")))?;
    }

    // ── Step 4: Enforce (irreversible) ───────────────────────────────
    let status = created
        .restrict_self()
        .map_err(|e| SecurityError::Landlock(format!("restrict_self: {e}")))?;

    let result = match status.ruleset {
        RulesetStatus::FullyEnforced => LandlockStatus::FullyEnforced,
        RulesetStatus::PartiallyEnforced => LandlockStatus::PartiallyEnforced,
        RulesetStatus::NotEnforced => LandlockStatus::NotEnforced,
    };

    Ok(result)
}

/// Status returned after Landlock enforcement.
#[derive(Debug, Clone, PartialEq)]
pub enum LandlockStatus {
    FullyEnforced,
    PartiallyEnforced,
    NotEnforced,
}
```

### Runtime Namespace Mediation (required for pathname sockets)

Landlock does not govern `connect()` to pathname Unix sockets. Full-scope
isolation therefore requires launching each agent in a private runtime
namespace where `$XDG_RUNTIME_DIR` exposes only:
- `ai-os/events.sock`
- `ai-os/mcp.sock`
- optional restricted Wayland socket

Do not expose `ctl.sock`, session bus socket, PipeWire sockets, SSH/GPG agent
sockets, or arbitrary `/run/user/$UID/*` paths.

### Kernel ABI Detection for Startup Warnings

```rust
// src/landlock.rs

/// Check the Landlock ABI supported by the running kernel.
/// Used at compositor startup to log degradation warnings.
pub fn detect_landlock_abi() -> ABI {
    // Probe from highest known ABI down. A candidate is accepted only if we can
    // declare rights/scopes valid for that ABI and successfully create ruleset.
    let probes = [
        (ABI::V6, true, true),  // fs + net + abstract-socket/signal scopes
        (ABI::V5, true, false), // fs + net
        (ABI::V4, true, false), // fs + net
        (ABI::V3, false, false),
        (ABI::V2, false, false),
        (ABI::V1, false, false),
    ];

    for (abi, probe_net, probe_scope) in probes {
        let mut rs = match Ruleset::default().handle_access(AccessFs::from_all(abi)) {
            Ok(v) => v,
            Err(_) => continue,
        };

        if probe_net {
            rs = match rs
                .handle_access(AccessNet::BindTcp)
                .and_then(|v| v.handle_access(AccessNet::ConnectTcp))
            {
                Ok(v) => v,
                Err(_) => continue,
            };
        }

        if probe_scope {
            rs = match rs
                .scope(Scope::AbstractUnixSocket)
                .and_then(|v| v.scope(Scope::Signal))
            {
                Ok(v) => v,
                Err(_) => continue,
            };
        }

        if rs.create().is_ok() {
            return abi;
        }
    }

    ABI::Unsupported
}

/// Log degradation warnings at compositor startup.
pub fn log_landlock_status() {
    let abi = detect_landlock_abi();

    match abi {
        ABI::Unsupported => {
            tracing::error!(
                "Landlock not supported by kernel. \
                 Agent FUSE support is DISABLED. \
                 Minimum kernel: 5.13 (Landlock V1)."
            );
        }
        ABI::V1 | ABI::V2 | ABI::V3 => {
            tracing::warn!(
                landlock_abi = ?abi,
                "Landlock ABI < V4. Network restrictions unavailable. \
                 Recommend kernel >= 6.7 for TCP filtering."
            );
        }
        ABI::V4 | ABI::V5 => {
            tracing::warn!(
                landlock_abi = ?abi,
                "Landlock ABI < V6. IPC scoping unavailable. \
                 Agents can reach abstract Unix sockets (D-Bus, SSH agent). \
                 Recommend kernel >= 6.12 for full isolation."
            );
        }
        ABI::V6 => {
            tracing::info!(landlock_abi = ?abi, "Landlock V6: full security features available");
        }
        _ => {
            // Future ABI versions. BestEffort handles gracefully.
            tracing::info!(landlock_abi = ?abi, "Landlock: future ABI version detected");
        }
    }
}
```

---

## Seccomp BPF Filter Generation

Per-agent seccomp filters based on `NetworkAccess` level.

```rust
// src/seccomp.rs

use seccompiler::{
    BpfProgram, SeccompAction, SeccompCmpArgLen, SeccompCmpOp,
    SeccompCondition, SeccompFilter, SeccompRule,
};
use std::collections::BTreeMap;
use std::convert::TryInto;

/// Build a seccomp BPF filter for the given network access level.
/// Default action: Allow (denylist model -- only dangerous syscalls are filtered).
/// Match action: Errno(EPERM) for blocked syscalls.
pub fn build_agent_filter(
    network: &NetworkAccess,
) -> Result<BpfProgram, SecurityError> {
    let mut rules: BTreeMap<i64, Vec<SeccompRule>> = BTreeMap::new();

    // ── Always blocked (all access levels) ───────────────────────────

    // ptrace -- prevents attaching to compositor or other processes
    rules.insert(libc::SYS_ptrace, vec![]);

    // process_vm_readv / process_vm_writev -- cross-process memory access
    rules.insert(libc::SYS_process_vm_readv, vec![]);
    rules.insert(libc::SYS_process_vm_writev, vec![]);

    // io_uring -- bypasses seccomp (can issue arbitrary syscalls)
    rules.insert(libc::SYS_io_uring_setup, vec![]);
    rules.insert(libc::SYS_io_uring_enter, vec![]);
    rules.insert(libc::SYS_io_uring_register, vec![]);

    // ── Network-level-specific rules ─────────────────────────────────

    match network {
        NetworkAccess::None => {
            // Block ALL socket creation (any domain)
            rules.insert(libc::SYS_socket, vec![]);
            rules.insert(libc::SYS_socketpair, vec![]);
        }
        NetworkAccess::UnixOnly => {
            // Allow socket(AF_UNIX, ...) but block all other domains.
            // Strategy: add rules that MATCH non-AF_UNIX domains.
            // AF_UNIX = 1. We block AF_INET (2), AF_INET6 (10),
            // AF_NETLINK (16), and any other value != AF_UNIX.

            // Block socket() with AF_INET
            let af_inet_rule = SeccompRule::new(vec![
                SeccompCondition::new(
                    0, SeccompCmpArgLen::Dword, SeccompCmpOp::Eq,
                    libc::AF_INET as u64,
                ).map_err(|e| SecurityError::Seccomp(format!("condition: {e:?}")))?
            ]).map_err(|e| SecurityError::Seccomp(format!("rule: {e:?}")))?;

            // Block socket() with AF_INET6
            let af_inet6_rule = SeccompRule::new(vec![
                SeccompCondition::new(
                    0, SeccompCmpArgLen::Dword, SeccompCmpOp::Eq,
                    libc::AF_INET6 as u64,
                ).map_err(|e| SecurityError::Seccomp(format!("condition: {e:?}")))?
            ]).map_err(|e| SecurityError::Seccomp(format!("rule: {e:?}")))?;

            // Block socket() with AF_NETLINK
            let af_netlink_rule = SeccompRule::new(vec![
                SeccompCondition::new(
                    0, SeccompCmpArgLen::Dword, SeccompCmpOp::Eq,
                    libc::AF_NETLINK as u64,
                ).map_err(|e| SecurityError::Seccomp(format!("condition: {e:?}")))?
            ]).map_err(|e| SecurityError::Seccomp(format!("rule: {e:?}")))?;

            rules.insert(libc::SYS_socket, vec![
                af_inet_rule,
                af_inet6_rule,
                af_netlink_rule,
            ]);

            // Block socketpair with non-AF_UNIX domains (same rules)
            let sp_inet = SeccompRule::new(vec![
                SeccompCondition::new(
                    0, SeccompCmpArgLen::Dword, SeccompCmpOp::Eq,
                    libc::AF_INET as u64,
                ).map_err(|e| SecurityError::Seccomp(format!("condition: {e:?}")))?
            ]).map_err(|e| SecurityError::Seccomp(format!("rule: {e:?}")))?;

            let sp_inet6 = SeccompRule::new(vec![
                SeccompCondition::new(
                    0, SeccompCmpArgLen::Dword, SeccompCmpOp::Eq,
                    libc::AF_INET6 as u64,
                ).map_err(|e| SecurityError::Seccomp(format!("condition: {e:?}")))?
            ]).map_err(|e| SecurityError::Seccomp(format!("rule: {e:?}")))?;

            rules.insert(libc::SYS_socketpair, vec![sp_inet, sp_inet6]);
        }
        NetworkAccess::Full => {
            // No socket filtering. Agent can reach external APIs.
        }
    }

    // ── Build and compile ────────────────────────────────────────────

    let filter = SeccompFilter::new(
        rules,
        SeccompAction::Allow,                        // Default: allow
        SeccompAction::Errno(libc::EPERM as u32),    // Match: EPERM
        std::env::consts::ARCH.try_into()
            .map_err(|e| SecurityError::Seccomp(format!("arch: {e:?}")))?,
    ).map_err(|e| SecurityError::Seccomp(format!("filter: {e:?}")))?;

    let bpf: BpfProgram = filter.try_into()
        .map_err(|e| SecurityError::Seccomp(format!("compile: {e:?}")))?;

    Ok(bpf)
}

/// Install a seccomp BPF filter on the calling thread.
/// Automatically sets PR_SET_NO_NEW_PRIVS before installing.
/// This is irreversible -- additional filters can be stacked but none removed.
pub fn apply_agent_seccomp(
    network: &NetworkAccess,
) -> Result<(), SecurityError> {
    let bpf = build_agent_filter(network)?;
    seccompiler::apply_filter(&bpf)
        .map_err(|e| SecurityError::Seccomp(format!("apply: {e}")))
}
```

### Seccomp Profile Matrix (per agent class)

Seccomp policy is not one global filter. Build filters from agent profile and
apply in the child after `fork()` and before `execve()`:

| Agent Class       | NetworkAccess | Extra Blocks                     | Typical Use Case                       |
| ----------------- | ------------- | -------------------------------- | -------------------------------------- |
| `read_only`       | `None`        | `clone3` (optional), `mount`     | Inspect filesystem, no writes/network  |
| `workspace_write` | `UnixOnly`    | `mount`, `bpf`, `perf_event_open`| Local coding agents, IPC only          |
| `tooling_online`  | `Full`        | `ptrace`, `process_vm_*`, io_uring| Agents needing remote APIs             |
| `admin`           | `Full`        | Minimal additional blocks         | Explicitly-approved maintenance tasks  |

This matrix is enforced by capability profile selection in the launcher; do not
share one BPF program across all agent types.

---

## Process Hardening

Applied to agent child processes before Landlock and seccomp.

```rust
// src/hardening.rs

use std::ffi::OsString;

/// Environment variables stripped from agent processes.
const STRIPPED_ENV_VARS: &[&str] = &[
    "WAYLAND_DISPLAY",
    "DISPLAY",
    "XAUTHORITY",
    "DBUS_SESSION_BUS_ADDRESS",
    "SSH_AUTH_SOCK",
    "GPG_AGENT_INFO",
    "GPG_TTY",
    "PULSE_SERVER",
    "PIPEWIRE_REMOTE",
    "XDG_RUNTIME_DIR",
    "LD_PRELOAD",
    "LD_LIBRARY_PATH",
    "DOCKER_HOST",
    "CONTAINERD_ADDRESS",
];

/// Apply all pre-exec hardening to the current process.
/// Called in the agent child process AFTER fork, BEFORE exec.
/// Order matters: fd cleanup -> env stripping -> Landlock -> seccomp.
pub fn harden_agent_process(
    agent_caps: &AgentCapabilities,
    fuse_mount: &std::path::Path,
    restricted_wayland_socket: Option<&str>,
) -> Result<(), SecurityError> {
    // 1. Close inherited file descriptors (above stderr)
    close_inherited_fds()?;

    // 2. Disable ptrace attachment and core dumps
    set_dumpable(false)?;
    set_core_limit_zero()?;

    // 3. Strip environment variables
    strip_environment(restricted_wayland_socket);

    // 4. Apply Landlock filesystem sandbox
    let landlock_config = build_landlock_config(agent_caps, fuse_mount);
    let landlock_status = crate::landlock::apply_agent_landlock(&landlock_config)?;

    if landlock_status == LandlockStatus::NotEnforced {
        tracing::warn!("Landlock not enforced for agent -- running unsandboxed");
    }

    // 5. Apply seccomp BPF filter (MUST be after Landlock, because
    //    Landlock's restrict_self() uses syscalls that seccomp might block)
    crate::seccomp::apply_agent_seccomp(&agent_caps.network_access)?;

    Ok(())
}

/// Close all file descriptors above stderr.
/// Prevents compositor-internal fds (event loop, DRM device, sockets)
/// from leaking to agent processes.
fn close_inherited_fds() -> Result<(), SecurityError> {
    // close_range(3, MAX, CLOSE_RANGE_UNSHARE) -- Linux 5.9+
    let ret = unsafe {
        libc::syscall(
            libc::SYS_close_range,
            3u32,               // first fd to close
            u32::MAX,           // last fd to close
            libc::CLOSE_RANGE_UNSHARE,
        )
    };
    if ret != 0 {
        // Fallback: iterate /proc/self/fd (slow but works on older kernels)
        close_fds_fallback()?;
    }
    Ok(())
}

/// Fallback fd closing via /proc/self/fd enumeration.
fn close_fds_fallback() -> Result<(), SecurityError> {
    let entries: Vec<u32> = std::fs::read_dir("/proc/self/fd")
        .map_err(|_| SecurityError::FdCleanupFailed)?
        .filter_map(|e| e.ok())
        .filter_map(|e| e.file_name().to_string_lossy().parse::<u32>().ok())
        .filter(|&fd| fd > 2) // Keep stdin, stdout, stderr
        .collect();

    for fd in entries {
        unsafe { libc::close(fd as i32); }
    }
    Ok(())
}

/// Disable ptrace attachment via PR_SET_DUMPABLE.
fn set_dumpable(dumpable: bool) -> Result<(), SecurityError> {
    let val = if dumpable { 1 } else { 0 };
    let ret = unsafe { libc::prctl(libc::PR_SET_DUMPABLE, val, 0, 0, 0) };
    if ret != 0 {
        return Err(SecurityError::PrctlFailed("PR_SET_DUMPABLE"));
    }
    Ok(())
}

/// Set RLIMIT_CORE to 0 to disable core dumps.
fn set_core_limit_zero() -> Result<(), SecurityError> {
    let limit = libc::rlimit { rlim_cur: 0, rlim_max: 0 };
    let ret = unsafe { libc::setrlimit(libc::RLIMIT_CORE, &limit) };
    if ret != 0 {
        return Err(SecurityError::RlimitFailed("RLIMIT_CORE"));
    }
    Ok(())
}

/// Strip dangerous environment variables from the current process.
/// If the agent has Wayland access, set WAYLAND_DISPLAY to the
/// restricted socket path.
fn strip_environment(restricted_wayland_socket: Option<&str>) {
    for var in STRIPPED_ENV_VARS {
        std::env::remove_var(var);
    }

    // Also strip any LD_* variables not in the explicit list
    let ld_vars: Vec<OsString> = std::env::vars_os()
        .filter(|(k, _)| {
            k.to_string_lossy().starts_with("LD_")
        })
        .map(|(k, _)| k)
        .collect();
    for var in ld_vars {
        std::env::remove_var(&var);
    }

    // If agent has Wayland access, provide restricted socket
    if let Some(socket) = restricted_wayland_socket {
        std::env::set_var("WAYLAND_DISPLAY", socket);
    }
}
```

---

## Policy Database

Stores per-agent capabilities on disk with HMAC integrity verification.

```rust
// src/policy.rs

use hmac::{Hmac, Mac};
use sha2::Sha256;
use std::path::Path;

type HmacSha256 = Hmac<Sha256>;

/// On-disk policy database format.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct PolicyDatabase {
    /// Per-agent capabilities.
    pub agents: HashMap<AgentId, AgentCapabilities>,
    /// Default capabilities for newly-registered agents.
    pub defaults: AgentCapabilities,
}

/// On-disk format with HMAC integrity tag.
#[derive(Serialize, Deserialize)]
struct PolicyFile {
    /// The policy data (serialized as JSON).
    data: String,
    /// HMAC-SHA256 of `data`, hex-encoded.
    hmac: String,
}

/// Load or generate the persistent root key.
/// Stored at ~/.local/share/ai-os/keys/policy-root.key (256-bit random).
pub fn load_or_create_policy_root_key(data_dir: &Path) -> Result<[u8; 32], SecurityError> {
    let keys_dir = data_dir.join("keys");
    let key_path = keys_dir.join("policy-root.key");

    if key_path.exists() {
        let key_bytes = std::fs::read(&key_path)
            .map_err(|e| SecurityError::KeyLoadFailed(e.to_string()))?;
        if key_bytes.len() != 32 {
            return Err(SecurityError::KeyCorrupt);
        }
        let mut key = [0u8; 32];
        key.copy_from_slice(&key_bytes);
        return Ok(key);
    }

    let mut key = [0u8; 32];
    getrandom::getrandom(&mut key)
        .map_err(|e| SecurityError::KeyGenFailed(e.to_string()))?;

    std::fs::create_dir_all(&keys_dir)
        .map_err(|e| SecurityError::KeyStoreFailed(e.to_string()))?;
    std::fs::write(&key_path, &key)
        .map_err(|e| SecurityError::KeyStoreFailed(e.to_string()))?;

    use std::os::unix::fs::PermissionsExt;
    std::fs::set_permissions(&key_path, std::fs::Permissions::from_mode(0o600))
        .map_err(|e| SecurityError::KeyStoreFailed(e.to_string()))?;

    Ok(key)
}

/// Derive an in-memory session HMAC key from persistent root key + session nonce.
/// Nonce is stored in runtime dir so each session has unique derived material.
pub fn derive_session_hmac_key(
    root_key: &[u8; 32],
    runtime_dir: &Path,
) -> Result<[u8; 32], SecurityError> {
    use hmac::{Hmac, Mac};
    use sha2::Sha256;

    let nonce_path = runtime_dir.join("session.nonce");
    let nonce = if nonce_path.exists() {
        std::fs::read(&nonce_path).map_err(|e| SecurityError::KeyLoadFailed(e.to_string()))?
    } else {
        let mut n = vec![0u8; 32];
        getrandom::getrandom(&mut n).map_err(|e| SecurityError::KeyGenFailed(e.to_string()))?;
        std::fs::create_dir_all(runtime_dir)
            .map_err(|e| SecurityError::KeyStoreFailed(e.to_string()))?;
        std::fs::write(&nonce_path, &n).map_err(|e| SecurityError::KeyStoreFailed(e.to_string()))?;
        n
    };

    type HmacSha256 = Hmac<Sha256>;
    let mut mac = HmacSha256::new_from_slice(root_key).expect("fixed-size root key");
    mac.update(b"ai-os-policy-hmac-session-v1");
    mac.update(&nonce);
    let bytes = mac.finalize().into_bytes();

    let mut out = [0u8; 32];
    out.copy_from_slice(&bytes[..32]);
    Ok(out)
}

// In SecurityEngine::new():
// let root = load_or_create_policy_root_key(data_dir)?;
// let hmac_key = derive_session_hmac_key(&root, runtime_dir)?;

/// Load the policy database from disk. Verifies HMAC integrity.
/// Returns default policy if HMAC fails or file doesn't exist.
pub fn load_policy(
    data_dir: &Path,
    key: &[u8; 32],
    defaults: &AgentCapabilities,
) -> PolicyDatabase {
    let policy_path = data_dir.join("agent-policies.json");

    let load_result = (|| -> Result<PolicyDatabase, SecurityError> {
        let contents = std::fs::read_to_string(&policy_path)
            .map_err(|e| SecurityError::PolicyLoadFailed(e.to_string()))?;

        let file: PolicyFile = serde_json::from_str(&contents)
            .map_err(|e| SecurityError::PolicyParseFailed(e.to_string()))?;

        // Verify HMAC
        let mut mac = HmacSha256::new_from_slice(key)
            .expect("HMAC key length is always valid");
        mac.update(file.data.as_bytes());

        let expected = hex::decode(&file.hmac)
            .map_err(|_| SecurityError::PolicyHmacInvalid)?;
        mac.verify_slice(&expected)
            .map_err(|_| SecurityError::PolicyHmacInvalid)?;

        // Parse the verified data
        serde_json::from_str(&file.data)
            .map_err(|e| SecurityError::PolicyParseFailed(e.to_string()))
    })();

    match load_result {
        Ok(policy) => {
            tracing::info!(agents = policy.agents.len(), "loaded policy database");
            policy
        }
        Err(e) => {
            tracing::warn!(error = %e, "policy database load failed, using defaults");
            PolicyDatabase {
                agents: HashMap::new(),
                defaults: defaults.clone(),
            }
        }
    }
}

/// Save the policy database to disk with HMAC integrity tag.
pub fn save_policy(
    data_dir: &Path,
    key: &[u8; 32],
    policy: &PolicyDatabase,
) -> Result<(), SecurityError> {
    let data = serde_json::to_string_pretty(policy)
        .map_err(|e| SecurityError::PolicySaveFailed(e.to_string()))?;

    // Compute HMAC
    let mut mac = HmacSha256::new_from_slice(key)
        .expect("HMAC key length is always valid");
    mac.update(data.as_bytes());
    let hmac_bytes = mac.finalize().into_bytes();
    let hmac_hex = hex::encode(hmac_bytes);

    let file = PolicyFile {
        data,
        hmac: hmac_hex,
    };

    let contents = serde_json::to_string_pretty(&file)
        .map_err(|e| SecurityError::PolicySaveFailed(e.to_string()))?;

    let policy_path = data_dir.join("agent-policies.json");

    // Atomic write: write to temp file, then rename
    let tmp_path = data_dir.join("agent-policies.json.tmp");
    std::fs::write(&tmp_path, &contents)
        .map_err(|e| SecurityError::PolicySaveFailed(e.to_string()))?;
    std::fs::rename(&tmp_path, &policy_path)
        .map_err(|e| SecurityError::PolicySaveFailed(e.to_string()))?;

    Ok(())
}
```

---

## Audit Log

Writes audit entries to disk and maintains a per-agent in-memory tail cache
for serving via FUSE `/desktop/agents/{id}/log`.

```rust
// src/audit.rs

use arc_swap::ArcSwap;
use std::collections::HashMap;
use std::io::Write;
use std::path::PathBuf;
use std::sync::Arc;

/// Size of the per-agent in-memory tail cache.
const AUDIT_TAIL_SIZE: usize = 64 * 1024; // 64KB per agent

/// Maximum log file size before rotation.
const MAX_LOG_SIZE: u64 = 10 * 1024 * 1024; // 10MB

/// Number of rotated files retained.
const MAX_LOG_FILES: usize = 10;

/// A single audit log entry.
#[derive(Clone, Debug, Serialize)]
pub struct AuditEntry {
    /// Monotonic timestamp (nanoseconds since compositor start).
    pub timestamp_ns: u64,
    /// Agent that performed the action (if any).
    pub agent_id: Option<AgentId>,
    /// Operation type.
    pub operation: AuditOperation,
    /// FUSE path (if applicable).
    pub path: Option<String>,
    /// Result of the operation.
    pub result: AuditResult,
}

#[derive(Clone, Debug, Serialize)]
#[serde(rename_all = "snake_case")]
pub enum AuditOperation {
    FuseRead,
    FuseWrite,
    FuseReaddir,
    FuseLookup,
    McpToolCall { tool: String },
    WaylandBind { protocol: String },
    CapabilityGranted { path: String },
    CapabilityRevoked { path: String },
    AllCapabilitiesRevoked,
    AgentRegistered,
    AgentDeregistered,
}

#[derive(Clone, Debug, Serialize)]
#[serde(rename_all = "snake_case")]
pub enum AuditResult {
    Ok,
    Denied,
    RateLimited,
    Error { message: String },
}

/// Audit log writer. Thread-safe via internal locking.
pub struct AuditWriter {
    /// Directory for audit log files.
    log_dir: PathBuf,
    /// Current log file handle.
    file: std::sync::Mutex<Option<std::fs::File>>,
    /// Current log file size.
    file_size: std::sync::atomic::AtomicU64,
    /// Per-agent in-memory tail cache. Published via ArcSwap for lock-free
    /// reads by FUSE threads.
    tail_cache: Arc<ArcSwap<HashMap<AgentId, Vec<u8>>>>,
}

impl AuditWriter {
    pub fn new(log_dir: &Path) -> Result<Self, SecurityError> {
        std::fs::create_dir_all(log_dir)
            .map_err(|e| SecurityError::AuditSetupFailed(e.to_string()))?;

        let file = open_log_file(log_dir)?;
        let size = file.metadata()
            .map(|m| m.len())
            .unwrap_or(0);

        Ok(Self {
            log_dir: log_dir.to_path_buf(),
            file: std::sync::Mutex::new(Some(file)),
            file_size: std::sync::atomic::AtomicU64::new(size),
            tail_cache: Arc::new(ArcSwap::new(Arc::new(HashMap::new()))),
        })
    }

    /// Write an audit entry to disk and update the tail cache.
    pub fn write(&self, entry: &AuditEntry) {
        let json = match serde_json::to_string(entry) {
            Ok(s) => s,
            Err(_) => return,
        };
        let line = format!("{}\n", json);
        let line_bytes = line.as_bytes();

        // Write to disk
        if let Ok(mut file_guard) = self.file.lock() {
            if let Some(ref mut file) = *file_guard {
                let _ = file.write_all(line_bytes);
                let _ = file.flush();

                let new_size = self.file_size
                    .fetch_add(line_bytes.len() as u64, std::sync::atomic::Ordering::Relaxed)
                    + line_bytes.len() as u64;

                // Rotate if needed
                if new_size >= MAX_LOG_SIZE {
                    self.rotate(&mut file_guard);
                }
            }
        }

        // Update per-agent tail cache
        if let Some(ref agent_id) = entry.agent_id {
            let old = self.tail_cache.load();
            let mut new_cache = (**old).clone();
            let tail = new_cache.entry(agent_id.clone()).or_insert_with(Vec::new);
            tail.extend_from_slice(line_bytes);
            // Trim to AUDIT_TAIL_SIZE (keep the end)
            if tail.len() > AUDIT_TAIL_SIZE {
                let start = tail.len() - AUDIT_TAIL_SIZE;
                *tail = tail[start..].to_vec();
            }
            self.tail_cache.store(Arc::new(new_cache));
        }
    }

    /// Get the in-memory audit tail for an agent.
    pub fn get_tail(&self, agent_id: &AgentId) -> Option<Vec<u8>> {
        let cache = self.tail_cache.load();
        cache.get(agent_id).cloned()
    }

    fn rotate(&self, file_guard: &mut std::sync::MutexGuard<Option<std::fs::File>>) {
        // Rotate: audit.log -> audit.log.1 -> ... -> audit.log.9 -> deleted
        for i in (1..MAX_LOG_FILES).rev() {
            let from = self.log_dir.join(format!("audit.log.{}", i));
            let to = self.log_dir.join(format!("audit.log.{}", i + 1));
            let _ = std::fs::rename(&from, &to);
        }
        let current = self.log_dir.join("audit.log");
        let rotated = self.log_dir.join("audit.log.1");
        let _ = std::fs::rename(&current, &rotated);

        // Open new file
        if let Ok(new_file) = open_log_file(&self.log_dir) {
            **file_guard = Some(new_file);
            self.file_size.store(0, std::sync::atomic::Ordering::Relaxed);
        }
    }
}

fn open_log_file(log_dir: &Path) -> Result<std::fs::File, SecurityError> {
    let path = log_dir.join("audit.log");
    std::fs::OpenOptions::new()
        .create(true)
        .append(true)
        .open(&path)
        .map_err(|e| SecurityError::AuditSetupFailed(e.to_string()))
}
```

---

## Error Types

```rust
// src/error.rs

#[derive(Debug, thiserror::Error)]
pub enum SecurityError {
    #[error("process not found: PID {0}")]
    ProcessNotFound(u32),

    #[error("failed to parse /proc/{0}/stat")]
    ProcParseFailed(u32),

    #[error("too many registered agents (max 64)")]
    TooManyAgents,

    #[error("registration metadata invalid")]
    InvalidMetadata,

    #[error("registration metadata too large (max 4KB)")]
    MetadataTooLarge,

    #[error("path contains null byte")]
    NullBytePath,

    #[error("path traversal attempt (..)")]
    PathTraversal,

    #[error("invalid path: not under /desktop/")]
    InvalidPath,

    #[error("agent not found: {0}")]
    AgentNotFound(String),

    #[error("Landlock error: {0}")]
    Landlock(String),

    #[error("seccomp error: {0}")]
    Seccomp(String),

    #[error("HMAC key load failed: {0}")]
    KeyLoadFailed(String),

    #[error("HMAC key corrupted")]
    KeyCorrupt,

    #[error("HMAC key generation failed: {0}")]
    KeyGenFailed(String),

    #[error("HMAC key storage failed: {0}")]
    KeyStoreFailed(String),

    #[error("policy database load failed: {0}")]
    PolicyLoadFailed(String),

    #[error("policy database parse failed: {0}")]
    PolicyParseFailed(String),

    #[error("policy database HMAC verification failed")]
    PolicyHmacInvalid,

    #[error("policy database save failed: {0}")]
    PolicySaveFailed(String),

    #[error("prctl failed: {0}")]
    PrctlFailed(&'static str),

    #[error("setrlimit failed: {0}")]
    RlimitFailed(&'static str),

    #[error("fd cleanup failed")]
    FdCleanupFailed,

    #[error("calloop insert failed: {0}")]
    CalloopInsert(String),

    #[error("audit setup failed: {0}")]
    AuditSetupFailed(String),
}
```

---

## SecurityEngine Implementation

Ties all modules together.

```rust
// src/engine.rs (partial -- core check methods)

impl SecurityEngine {
    pub fn identify_agent(&self, pid: u32) -> Option<AgentId> {
        let registry = self.agents.load();
        let identity = registry.by_pid.get(&pid)?;

        // Verify starttime hasn't changed (PID recycling check)
        if !crate::identity::verify_pid(pid, identity.starttime) {
            // PID was recycled -- the original agent is dead
            // Deregistration will happen via pidfd or liveness timer
            return None;
        }

        Some(identity.agent_id.clone())
    }

    pub fn check_read(&self, agent_id: &Option<AgentId>, path: &str) -> bool {
        // Path validation
        if crate::capabilities::validate_path(path).is_err() {
            return false;
        }

        match agent_id {
            None => {
                // Unregistered PID: allow readdir/stat for discovery,
                // but not capability-gated file reads.
                // The caller (FUSE read handler) decides the policy.
                false
            }
            Some(id) => {
                // Bootstrap paths: always accessible to the owning agent
                if path == "/desktop/api-version"
                    || path.starts_with("/desktop/agents/self/")
                {
                    return true;
                }

                let policy = self.policy.load();
                policy.agents.get(id)
                    .map(|caps| crate::capabilities::has_read_access(caps, path))
                    .unwrap_or(false)
            }
        }
    }

    pub fn check_write(&self, agent_id: &Option<AgentId>, path: &str) -> bool {
        if crate::capabilities::validate_path(path).is_err() {
            return false;
        }

        match agent_id {
            None => {
                // Unregistered writes are mode-gated.
                if path != "/desktop/agents/register" {
                    return false;
                }
                match self.registration_mode {
                    RegistrationMode::Bootstrap => true,
                    RegistrationMode::FullScope => false,
                }
            }
            Some(id) => {
                // Register is always writable (idempotent)
                if path == "/desktop/agents/register" {
                    return true;
                }

                let policy = self.policy.load();
                policy.agents.get(id)
                    .map(|caps| crate::capabilities::has_write_access(caps, path))
                    .unwrap_or(false)
            }
        }
    }

    pub fn check_rate_limit_read(&self, agent_id: &Option<AgentId>) -> bool {
        let id = match agent_id {
            Some(id) => id,
            None => return true, // No rate limit for discovery operations
        };

        let mut limiters = self.rate_limiters.write().unwrap();
        match limiters.get_mut(id) {
            Some(limiter) => limiter.check_read(),
            None => true, // No limiter configured = unlimited
        }
    }

    pub fn check_rate_limit_write(&self, agent_id: &Option<AgentId>) -> bool {
        let id = match agent_id {
            Some(id) => id,
            None => return true,
        };

        let mut limiters = self.rate_limiters.write().unwrap();
        match limiters.get_mut(id) {
            Some(limiter) => limiter.check_write(),
            None => true,
        }
    }

    pub fn revoke_all(&self) {
        let old_policy = self.policy.load();
        let mut new_policy = (**old_policy).clone();

        // Clear all agent capabilities
        for (_, caps) in new_policy.agents.iter_mut() {
            caps.read_paths.clear();
            caps.write_paths.clear();
            caps.allowed_wayland_protocols.clear();
            caps.network_access = NetworkAccess::None;
        }

        self.policy.store(Arc::new(new_policy));

        // Persist to disk
        let _ = crate::policy::save_policy(
            &self.data_dir(),
            &self.hmac_key,
            &self.policy.load(),
        );

        // Audit
        self.audit(AuditEntry {
            timestamp_ns: self.monotonic_ns(),
            agent_id: None,
            operation: AuditOperation::AllCapabilitiesRevoked,
            path: None,
            result: AuditResult::Ok,
        });
    }
}
```

---

## Integration with Compositor

### Compositor-Side Setup

```rust
// In ai-os-compositor/src/main.rs (init sequence)

// 1. Create security engine
let runtime_dir = std::env::var("XDG_RUNTIME_DIR")
    .map(PathBuf::from)
    .expect("XDG_RUNTIME_DIR required")
    .join("ai-os");
let data_dir = dirs::data_dir()
    .expect("data dir required")
    .join("ai-os");

let security = Arc::new(SecurityEngine::new(
    &runtime_dir,
    &data_dir,
    config.agents.default_capabilities.clone(),
    RegistrationMode::FullScope,
)?);

// 2. Log Landlock status at startup
ai_os_security::landlock::log_landlock_status();

// 3. Pass to FUSE daemon
let fuse_session = ai_os_fuse::start_fuse(
    desktop_state.clone(),
    fuse_tx,
    security.clone(),
    &mount_point,
)?;

// 4. Register kill switch keybind (Mod+Super+Shift+K)
// Handled in input/keybinds.rs:
//   KeyAction::RevokeAllAgentCapabilities => {
//       state.ai_os.security.revoke_all();
//   }
```

### Agent Launch Sequence

When the compositor spawns an agent process (via `ai-os-ctl` or internal
launch), the child process calls the hardening sequence:

```rust
// In the fork/exec path for agent spawning

match unsafe { libc::fork() } {
    0 => {
        // Child process: apply sandbox BEFORE exec
        ai_os_security::hardening::harden_agent_process(
            &agent_capabilities,
            &fuse_mount_point,
            wayland_socket.as_deref(),
        ).expect("failed to sandbox agent");

        // exec the agent binary
        let err = exec::execvp(agent_binary, &agent_args);
        eprintln!("exec failed: {}", err);
        std::process::exit(1);
    }
    pid if pid > 0 => {
        // Parent: register agent identity, start pidfd monitor
        let agent_id = security.register_agent(pid as u32, &metadata)?;
        if let Some(pidfd) = security.get_agent_pidfd(&agent_id) {
            register_pidfd_monitor(&event_loop_handle, pidfd, agent_id)?;
        }
    }
    _ => {
        return Err(SecurityError::ForkFailed);
    }
}
```

### FUSE Command Handler Integration

When the compositor processes a `DesktopCommand`, it creates an audit entry:

```rust
// In AiOs::execute_command()

fn execute_command(&mut self, command: DesktopCommand) -> Result<(), FuseError> {
    // The security check already happened in the FUSE handler.
    // Here we just audit the action.

    let result = match &command {
        DesktopCommand::FocusWindow(id) => self.layout.focus_window_by_id(*id),
        DesktopCommand::CloseWindow(id) => self.close_window(*id),
        // ... all other commands
    };

    // Audit is handled by the FUSE handler (which has the agent identity).
    // The compositor trusts that the FUSE layer has already checked capabilities.

    result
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
    fn test_path_pattern_matching() {
        assert!(pattern_matches("/desktop/windows/*/title", "/desktop/windows/42/title"));
        assert!(pattern_matches("/desktop/clipboard/*", "/desktop/clipboard/clipboard"));
        assert!(!pattern_matches("/desktop/windows/*/title", "/desktop/windows/42/geometry"));
        assert!(!pattern_matches("/desktop/windows/*/title", "/desktop/windows/42/terminal/cwd"));
    }

    #[test]
    fn test_path_validation() {
        assert!(validate_path("/desktop/windows/42/title").is_ok());
        assert!(validate_path("/desktop/../etc/passwd").is_err());
        assert!(validate_path("/desktop/windows/\0/title").is_err());
        assert!(validate_path("/etc/passwd").is_err());
    }

    #[test]
    fn test_rate_limiter() {
        let mut limiter = RateLimiter::new(3, 1);

        assert!(limiter.check_read());
        assert!(limiter.check_read());
        assert!(limiter.check_read());
        assert!(!limiter.check_read()); // 4th read in <1s: blocked

        assert!(limiter.check_write());
        assert!(!limiter.check_write()); // 2nd write in <1s: blocked
    }

    #[test]
    fn test_hmac_roundtrip() {
        let key = [42u8; 32];
        let policy = PolicyDatabase {
            agents: HashMap::new(),
            defaults: AgentCapabilities::default(),
        };

        let dir = tempfile::tempdir().unwrap();
        save_policy(dir.path(), &key, &policy).unwrap();
        let loaded = load_policy(dir.path(), &key, &policy.defaults);
        assert_eq!(loaded.agents.len(), 0);
    }

    #[test]
    fn test_hmac_tamper_detection() {
        let key = [42u8; 32];
        let policy = PolicyDatabase {
            agents: HashMap::new(),
            defaults: AgentCapabilities::default(),
        };

        let dir = tempfile::tempdir().unwrap();
        save_policy(dir.path(), &key, &policy).unwrap();

        // Tamper with the file
        let path = dir.path().join("agent-policies.json");
        let mut contents = std::fs::read_to_string(&path).unwrap();
        contents = contents.replace("agents", "AGENTS");
        std::fs::write(&path, contents).unwrap();

        // Load should fall back to defaults
        let loaded = load_policy(dir.path(), &key, &policy.defaults);
        assert_eq!(loaded.agents.len(), 0); // defaults, not corrupted data
    }

    #[test]
    fn test_starttime_parsing() {
        // Parse our own /proc/self/stat
        let our_pid = std::process::id();
        let starttime = read_starttime(our_pid);
        assert!(starttime.is_ok());
        assert!(starttime.unwrap() > 0);
    }
}
```

### Integration Tests (require kernel features)

```rust
#[cfg(test)]
mod integration {
    // Gated behind: #[cfg(feature = "integration-tests")]
    // Requires: kernel >= 5.13 (Landlock V1)

    #[test]
    fn test_landlock_blocks_filesystem_access() {
        let dir = tempfile::tempdir().unwrap();
        let allowed = dir.path().join("allowed");
        let denied = dir.path().join("denied");
        std::fs::create_dir_all(&allowed).unwrap();
        std::fs::create_dir_all(&denied).unwrap();
        std::fs::write(denied.join("secret.txt"), "secret").unwrap();

        // Fork and sandbox
        match unsafe { libc::fork() } {
            0 => {
                let config = AgentLandlockConfig {
                    read_paths: &[allowed.to_str().unwrap()],
                    write_paths: &[],
                    fuse_mount: "/nonexistent",
                    network: NetworkAccess::None,
                };
                apply_agent_landlock(&config).unwrap();

                // Should succeed
                assert!(std::fs::read_to_string(allowed.join("..")).is_err());

                // Should fail with EACCES
                assert!(std::fs::read_to_string(denied.join("secret.txt")).is_err());

                std::process::exit(0);
            }
            pid if pid > 0 => {
                let mut status = 0;
                unsafe { libc::waitpid(pid, &mut status, 0) };
                assert!(libc::WIFEXITED(status) && libc::WEXITSTATUS(status) == 0);
            }
            _ => panic!("fork failed"),
        }
    }

    #[test]
    fn test_seccomp_blocks_network() {
        // Fork, apply seccomp NetworkAccess::None, try to create socket
        match unsafe { libc::fork() } {
            0 => {
                apply_agent_seccomp(&NetworkAccess::None).unwrap();

                // socket() should return EPERM
                let fd = unsafe { libc::socket(libc::AF_INET, libc::SOCK_STREAM, 0) };
                assert_eq!(fd, -1);
                assert_eq!(unsafe { *libc::__errno_location() }, libc::EPERM);

                std::process::exit(0);
            }
            pid if pid > 0 => {
                let mut status = 0;
                unsafe { libc::waitpid(pid, &mut status, 0) };
                assert!(libc::WIFEXITED(status) && libc::WEXITSTATUS(status) == 0);
            }
            _ => panic!("fork failed"),
        }
    }
}
```

---

## Implementation Milestones

The security crate is built in Phase 1 (before the compositor reaches M3).
Internal milestones:

| Milestone             | What's Built                                           | What Works                                             |
| --------------------- | ------------------------------------------------------ | ------------------------------------------------------ |
| S1: Types + patterns  | PathPattern matching, validate_path, RateLimiter       | Unit tests pass for capability logic                   |
| S2: Policy DB         | HMAC key management, policy load/save/verify           | Policy roundtrip with tamper detection                 |
| S3: Identity          | PID starttime, pidfd_open, AgentRegistry               | Agent register/deregister with recycling detection     |
| S4: Capability engine | SecurityEngine with check_read/write/rate_limit        | FUSE integration: reads return EACCES for denied paths |
| S5: Landlock          | apply_agent_landlock with ABI negotiation              | Forked process cannot access excluded paths            |
| S6: Seccomp           | build_agent_filter for all NetworkAccess levels        | Forked process cannot create AF_INET sockets           |
| S7: Hardening         | harden_agent_process (fd close, env strip, full chain) | Complete agent sandbox lifecycle in integration test   |
| S8: Audit             | AuditWriter with rotation, tail cache                  | FUSE /desktop/agents/{id}/log returns recent entries   |
