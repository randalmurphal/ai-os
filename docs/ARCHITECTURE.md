# AI-OS Architecture

## Project Identity

| Field            | Value                                                              |
| ---------------- | ------------------------------------------------------------------ |
| **Working Name** | ai-os                                                              |
| **Type**         | AI-native Wayland compositor with filesystem agent interface       |
| **Language**     | Rust (2021 edition)                                                |
| **Target**       | Linux (x86_64, aarch64), daily-driver desktop                      |
| **License**      | GPL-3.0-only (prevents proprietary forks weakening agent security) |

### Mission

A Wayland compositor where AI terminal agents (Claude Code, Codex, etc.) are
first-class citizens. Agents interact with desktop state through a Plan 9-inspired
virtual filesystem. The window manager uses scrolling tiling (Niri model) to
eliminate layout conflicts between human and agent-initiated window placement.

### Scope

**In scope (v1.0):**
- Smithay-based Wayland compositor with scrolling tiling
- FUSE virtual filesystem exposing desktop state
- Capability-based security for agent access control (FUSE + Wayland)
- Declarative configuration with live reload
- Session persistence (window layout, workspace state)
- Terminal integration with shell awareness
- XWayland support via xwayland-satellite
- Integration with existing Wayland ecosystem tools
- NVIDIA GPU compatibility (RTX 3090 as primary test target)
- Accessibility foundations (keyboard navigation, high contrast)

**Out of scope (v1.0):**
- File manager, text editor, settings GUI, app store
- Display manager / login greeter
- Full DE application suite
- Convergence (phone/tablet)
- Custom widget toolkit

### Non-Goals

- Replacing GNOME/KDE for non-technical users
- Backward compatibility with X11 window managers
- Building a new GUI toolkit (use iced/cosmic-iced if needed)
- Automatic context inference (AI suggests, user decides)

### MVP Tiers

Not all subsystems are equally load-bearing. The tiers define what is strictly
required for each level of functionality, allowing incremental delivery.

| Tier | Subsystems                                   | What It Delivers                                 |
| ---- | -------------------------------------------- | ------------------------------------------------ |
| 1a   | 01-compositor, 08-layout                     | Minimal tiling compositor (hard-coded keybinds)  |
| 1b   | + 05-config, 09-ecosystem                    | Usable daily-driver WM (config, ecosystem tools) |
| 2    | + 02-fuse-daemon, 03-security                | Agent interface (FUSE filesystem + security)     |
| 3    | + 06-ai-integration, 04-session, 07-terminal | Full agent support, persistence, shell awareness |

Tier 1a is the earliest compilable compositor (M1a/M1b milestones). Tier 1b
is the minimum for replacing an existing compositor (M2a/M2b milestones).
Tier 2 adds the differentiating AI agent interface. Tier 3 adds convenience layers.

---

## Component Map

Nine subsystems plus a shared types crate, each with a clear responsibility boundary.

```
+------------------------------------------------------------------+
|                         ai-os compositor                         |
|                                                                  |
|  +------------------+  +------------------+  +-----------------+ |
|  |  01-compositor   |  | 08-window-mgmt   |  | 05-config       | |
|  |  (Smithay core)  |  | (scrolling tile) |  | (KDL + reload)  | |
|  |                  |  |                  |  |                 | |
|  |  - DRM/KMS       |  |  - Layout engine |  |  - Declarative  | |
|  |  - Rendering     |  |  - Columns/tiles |  |  - Generations  | |
|  |  - Protocol impl |  |  - Animations    |  |  - Validation   | |
|  |  - Input routing |  |  - Overview      |  |                 | |
|  |  - Output mgmt   |  |  - Window rules  |  |                 | |
|  +--------+---------+  +--------+---------+  +--------+--------+ |
|           |                     |                      |          |
+------------------------------------------------------------------+
            |                     |                      |
   +--------v---------+  +-------v--------+  +----------v---------+
   | 02-fuse-daemon   |  | 03-security    |  | 07-terminal-integ  |
   | (virtual FS)     |  | (capabilities) |  | (shell awareness)  |
   |                  |  |                |  |                    |
   |  - /desktop/*    |  |  - Landlock    |  |  - OSC sequences   |
   |  - Agent access  |  |  - Seccomp     |  |  - CWD detection   |
   |  - Event socket  |  |  - Security    |  |  - Command detect  |
   |  - inode mgmt    |  |    context     |  |                    |
   +--------+---------+  |  - Audit log   |  +--------------------+
            |            +-------+--------+
   +--------v---------+  +-------v--------+
   | 06-ai-integration|  | 04-session     |
   | (MCP + coord)    |  | (persistence)  |
   |                  |  |                |
   |  - MCP server    |  |  - Layout save |
   |  - Agent registry|  |  - Snapshots   |
   |  - Multi-agent   |  |  - Restore     |
   +------------------+  +----------------+

   +----------------------------------------------------------+
   | 09-ecosystem-integration                                 |
   | (external tools: foot, fuzzel, mako, swaylock, grim...)  |
   +----------------------------------------------------------+

   +-----------------------------------------------------------+
   | ai-os-types (Phase 0 shared crate)                        |
   | WindowId, DesktopState, DesktopCommand, DesktopEvent, etc.|
   +-----------------------------------------------------------+
```

### 01-compositor: Wayland Compositor Core

**Owns:** Wayland protocol implementation, DRM/KMS output management,
GPU rendering pipeline, input device handling, surface management,
per-client protocol access enforcement via `wp-security-context-v1`.

**Does not own:** Window layout policy (delegates to 08), configuration
parsing (delegates to 05), agent communication (delegates to 02).

**Key Smithay types used:**
- `CompositorState`, `ShmState`, `XdgShellState`, `SeatState`
- `WlrLayerShellState` (panels, overlays, status bars)
- `DmabufState` (zero-copy GPU buffer import)
- `FractionalScaleManagerState` (init) / `FractionalScaleState` (per-surface)
- `ViewporterState`
- `SessionLockManagerState` (init) / `SessionLockState` (per-lock)
- `DataDeviceState` (clipboard, drag-and-drop)
- `PrimarySelectionState` (primary selection / middle-click paste)
- `ForeignToplevelListState` (window list for external tools)
- `SecurityContext` (wp-security-context-v1 enforcement)

**Rendering pipeline:**
1. VBlank event fires per-output
2. Gather visible `RenderElement`s from layout engine
3. Damage tracking computes dirty regions
4. `GlowRenderer` (OpenGL ES via glow) renders to DRM framebuffer
5. Software fallback renderer for headless/testing
6. `DrmCompositor` assigns elements to hardware planes when possible
7. Frame submitted via atomic modesetting

**Protocol support (initial):**

| Protocol                                  | Version | Priority | Smithay Status |
| ----------------------------------------- | ------- | -------- | -------------- |
| wl_compositor                             | v6      | Required | Done           |
| wl_subcompositor                          | v1      | Required | Done           |
| wl_shm                                    | v2      | Required | Done           |
| wl_seat                                   | v9      | Required | Done           |
| wl_output                                 | v4      | Required | Done           |
| xdg-shell                                 | v7      | Required | Done           |
| wlr-layer-shell                           | v5      | Required | Done           |
| xdg-decoration                            | v1      | Required | Done           |
| wp-viewporter                             | v1      | Required | Done           |
| wp-fractional-scale                       | v1      | Required | Done           |
| linux-dmabuf                              | v5      | Required | Done           |
| ext-session-lock                          | v1      | Required | Done           |
| wp-pointer-constraints                    | v1      | Required | Done           |
| wp-relative-pointer                       | v1      | Required | Done           |
| wp-idle-inhibit                           | v1      | Required | Done           |
| xdg-activation                            | v1      | Required | Done           |
| wp-cursor-shape                           | v1      | Required | Done           |
| wp-text-input                             | v3      | Required | Done           |
| wp-input-method                           | v2      | Required | Done           |
| wp-linux-drm-syncobj                      | v1      | Required | Done           |
| wp-tearing-control                        | v1      | Required | Done           |
| xdg-output                                | v3      | Required | Done           |
| wlr-output-management                     | v4      | Required | Done           |
| wlr-gamma-control                         | v1      | Required | Done           |
| wlr-screencopy                            | v1      | Required | Done           |
| wlr-data-control                          | v2      | High     | Done           |
| wlr-foreign-toplevel                      | v1      | High     | Done           |
| ext-idle-notify                           | v1      | High     | Done           |
| wp-security-context                       | v1      | High     | Done           |
| ext-image-copy-capture                    | v1      | High     | Git master     |
| ext-image-capture-source                  | v1      | High     | Git master     |
| wlr-output-power-management               | v1      | High     | Done           |
| wlr-virtual-pointer                       | v1      | High     | Done           |
| zwp-virtual-keyboard                      | v1      | High     | Done           |
| presentation-time                         | v2      | Medium   | Done           |
| wp-content-type                           | v1      | Medium   | Done           |
| wp-tablet                                 | v2      | Medium   | Partial        |
| ext-workspace                             | v1      | Medium   | Not started    |
| ext-transient-seat                        | v1      | Medium   | Not started    |
| xdg-dialog                                | v1      | Required | Done           |
| wp-alpha-modifier                         | v1      | Required | Done           |
| wp-single-pixel-buffer                    | v1      | Required | Done           |
| wp-keyboard-shortcuts-inhibit             | v1      | Required | Done           |
| ext-data-control                          | v1      | High     | Done           |
| wp-drm-lease                              | v1      | Medium   | Raw bindings   |
| xdg-toplevel-icon                         | v1      | Medium   | Done           |
| ext-foreign-toplevel-image-capture-source | v1      | Medium   | Done           |
| wp-color-management                       | v1      | Low      | WIP            |

`wlr-screencopy` is included as a fallback for tools that do not yet support
`ext-image-copy-capture`. Both are needed during the transition period.
`ext-data-control-v1` is listed alongside `wlr-data-control-v2` for the
same reason -- clipboard managers are migrating to the ext protocol.

Note: The "Version" column shows the Smithay-supported interface version for
stable protocols (e.g., `wl_compositor v6`), or the protocol name suffix for
unstable/ext protocols where the interface version is always 1 (e.g.,
`wp-text-input v3` = `wp_text_input_v3`, interface version 1).

**Smithay Status clarification:** "Done" means Smithay provides a high-level
`*State` type and `*Handler` trait (e.g., `CompositorState`, `ShmState`).
Protocols marked "Done" but without Smithay wrapper types (e.g.,
`wlr-screencopy`, `wlr-gamma-control`, `wlr-output-management`,
`wlr-output-power-management`, `wlr-virtual-pointer`) require custom
implementation using raw `wayland-protocols-wlr` bindings. This is how Niri
and other Smithay-based compositors handle these protocols.
"Git master" means full high-level Smithay types exist on the master branch
but are not yet in a published crates.io release (0.7.0). `ext-image-copy-capture`
and `ext-image-capture-source` were added Feb 2026 and will ship in 0.8.0.
We track Smithay git (like Niri does) so these are available at build time.
"Raw bindings" means protocol types exist in `wayland-protocols` but no
Smithay-level state management is provided.

**Event loop:** calloop with these event sources:
- Wayland client socket (Display)
- DRM device fds (page flip events)
- libinput fd (input events)
- UdevBackend (hotplug)
- Timer sources (animations, timeouts)
- FUSE command response channel (from 02)
- IPC socket (ai-os-ctl commands, JSON-RPC over Unix socket)
- Signal handler (SIGHUP for config reload)
- inotify (config file changes)
- Event broadcast channel (for /desktop/events consumers)

**Multi-output:** UdevBackend discovers GPUs, DRM enumerates connectors/CRTCs.
Each output gets independent render scheduling. Multi-GPU via `MultiRenderer`
with cross-GPU DMA-BUF sharing. `wlr-output-management-v1` allows external
tools (kanshi, wdisplays, wlr-randr) to configure outputs at runtime.

**Output hot-plug behavior:**
- Monitor connect: auto-configure using config output rules, or sane defaults
  (native resolution, scale=1.0, appended to the right)
- Monitor disconnect: workspaces on the removed output migrate to the next
  available output. If no outputs remain, enter `NoOutputs` mode (windows
  preserved in memory, restored when an output reconnects)
- Laptop lid close: configurable action (suspend, lock, disable-output, nothing)
  with per-output lid association
- eGPU disconnect: graceful fallback to integrated GPU, migrate surfaces
- Output mirroring: not supported natively in v1. Users can use `wl-mirror`
  (layer-shell client that captures one output and displays on another via
  `ext-image-copy-capture`). Native mirroring is a v2 consideration.

**Wayland protocol access enforcement:**
The compositor implements `wp-security-context-v1` to restrict which protocols
sandboxed agent clients can bind. When an agent spawns a child Wayland client,
the security context limits it to the same capabilities the agent has via FUSE.
Privileged protocols (`wlr-data-control`, `ext-image-copy-capture`,
`wlr-foreign-toplevel`) are denied to sandboxed clients unless explicitly
granted. This closes the Wayland bypass path where agents could sidestep FUSE
security by speaking Wayland protocols directly.

### 02-fuse-daemon: Virtual Filesystem

**Owns:** Mounting/unmounting the desktop filesystem at a configurable mount
point (default `$XDG_RUNTIME_DIR/ai-os/desktop`), inode management,
translating file operations to compositor queries, event notification
to watching agents via Unix socket.

**Does not own:** Desktop state itself (queries compositor), security
policy enforcement (delegates to 03).

**Crate:** `fuser` 0.17+ (pure Rust, FUSE 2+3). Threading is handled
internally by fuser; the `Filesystem` trait uses `&self` (except `init`
and `destroy`) requiring interior mutability via `ArcSwap` for shared state.

**Filesystem layout:**

```
/desktop/                           # Logical API root (default mount: $XDG_RUNTIME_DIR/ai-os/desktop)
  api-version                       # R: filesystem schema version ("1")
  windows/
    {id}/
      title                         # R: UTF-8 window title
      app-id                        # R: Wayland app_id
      geometry                      # R: "x,y,width,height"
      workspace                     # RW: workspace name (write to move)
      focused                       # W: write-trigger focus request ("true"/"1")
      fullscreen                    # RW: "true"/"false"
      floating                      # RW: "true"/"false"
      pid                           # R: owning process PID
      output                        # R: output connector name
      urgent                        # R: "true"/"false"
      close                         # W: write anything to close
      terminal/                     # (if terminal window, opt-in)
        cwd                         # R: current working directory
        command                     # R: currently running command
        shell                       # R: shell type (bash, zsh, fish)
        scrollback                  # R: terminal scrollback (opt-in per window-rule, requires explicit capability)
  workspaces/
    current                         # RW: active workspace on focused output (write to switch)
    list                            # R: newline-separated workspace names
    {name}/
      windows                       # R: newline-separated window IDs
      active                        # RW: "true"/"false"
      output                        # R: output connector name
  outputs/
    {name}/
      resolution                    # R: "WxH"
      scale                         # RW: "1.0", "1.5", "2.0"
      position                      # R: "x,y"
      refresh                       # R: Hz as float
      transform                     # R: DRM transform (0=normal, 1=90, 2=180, 3=270)
  clipboard/
    clipboard                       # RW: clipboard text/plain content
    primary                         # RW: primary selection text/plain
    mime-types                      # R: newline-separated available MIME types
  notifications/
    {id}/
      summary                       # R: notification summary
      body                          # R: notification body
      dismiss                       # W: write to dismiss
  agents/
    self                            # R: symlink to own agent dir (by PID)
    register                        # W: write JSON metadata to register
    {agent-id}/
      capabilities                  # R: granted capability list (JSON)
      status                        # RW: agent status
      revoke                        # W: write capability name to revoke (admin only)
      log                           # R: agent action audit log
  compositor/
    version                         # R: compositor version string
    uptime                          # R: seconds since start
    batch                           # W: write JSON command array for atomic exec
```

**Event socket (outside FUSE mount):**

The desktop event stream is delivered via a Unix domain socket at
`$XDG_RUNTIME_DIR/ai-os/events.sock` -- NOT inside the FUSE mount. A FUSE
file cannot host a Unix socket, and blocking readers on a FUSE file would
exhaust the thread pool. The 02-fuse-daemon crate creates and manages this
socket; the compositor publishes events to it.

**Socket access for sandboxed agents:** Landlock filesystem access rights
(`AccessFs::ReadFile`, `AccessFs::WriteFile`, etc.) control `open()`, NOT
`connect()` to pathname Unix sockets. For full-scope isolation, agents must run
in a private runtime namespace with an allowlisted socket directory (only
`events.sock`, `mcp.sock`, and optional restricted Wayland socket). Landlock V6
`LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET` adds protection for abstract sockets only.

**Security boundary for sockets is namespace + application-level checks:**

| Socket/Path   | Protection                                                                  |
| ------------- | --------------------------------------------------------------------------- |
| `events.sock` | Runtime namespace allowlist + `SO_PEERCRED`; events filtered by capability |
| `mcp.sock`    | Runtime namespace allowlist + `SO_PEERCRED`; same checks as FUSE           |
| `ctl.sock`    | Not present in agent runtime namespace + `SO_PEERCRED` PID rejection       |
| `keys/*`      | Persistent key directory excluded from agent file scope via Landlock        |

Namespace allowlisting is mandatory for full-scope security because pathname
socket `connect()` bypasses Landlock path rules. `SO_PEERCRED` and capability
checks remain required, but are not sufficient by themselves for isolation.

**`stat()` size=0 compatibility note:** Many tools (e.g., `wc -c`, `mmap`,
some language file-read functions) check `stat()` size to allocate buffers.
Since all FUSE files report `size = 0`, these tools may return empty results.
Standard tools like `cat`, `head`, shell `read`, and Python `open().read()`
work correctly because they read until EOF. This is a known FUSE trade-off
and should be documented for agent authors.

**Design rules:**
- One value per file (sysfs convention)
- Text format only (UTF-8, no binary)
- Files are virtual (generated on read, processed on write)
- Directory listings are always complete and consistent (snapshot-based)
- Attribute caching: 0s for rapidly-changing values (focused, geometry),
  1s for stable values (title, app-id)

**Data format contract:**

| Format     | Read                              | Write accepts                                                                      |
| ---------- | --------------------------------- | ---------------------------------------------------------------------------------- |
| Boolean    | `"true"` or `"false"`             | `"true"`, `"false"`, `"1"`, `"0"` (case-insensitive, trailing whitespace stripped) |
| Integer    | Decimal string, no pad            | Decimal string, whitespace stripped                                                |
| Float      | Decimal with `.`                  | Decimal with `.`, whitespace stripped                                              |
| String     | UTF-8, no trailing `\n`           | UTF-8, trailing `\n` and whitespace stripped                                       |
| Geometry   | `"x,y,width,height"` (signed i32) | Same format                                                                        |
| Resolution | `"WxH"` (unsigned u32)            | N/A (read-only)                                                                    |
| List       | Newline-separated values          | N/A (read-only)                                                                    |

File permissions: read-only files `0444`, read-write files `0644`,
write-only files `0200`. `stat()` returns `size = 0` for all virtual
files (see compatibility note above).

Write-trigger files consume trimmed payload for compatibility but do not
interpret full boolean state transitions. `windows/*/focused` and
`windows/*/close` are trigger files.

**Communication with compositor:**

The reference implementation starts with an in-process FUSE daemon for
bootstrap velocity. The full-scope daily-driver profile runs FUSE in a
separate `ai-os-fused` process supervised by the compositor. Both profiles use
`arc_swap::ArcSwap<DesktopState>` snapshots for lock-free reads and a
request-response command channel for writes.

For writes (focus change, close, etc.), the FUSE daemon sends a command
plus a `oneshot::Sender<Result<(), FuseError>>` to the compositor via a
calloop `channel::Channel`. The FUSE thread blocks on the oneshot receiver
until the compositor processes the command and returns success or an error.
Errors are mapped to errno: `ENOENT` (target not found), `EINVAL` (bad
value), `EACCES` (capability denied), `EBUSY` (rate limited). A 500ms
timeout prevents deadlock if the compositor is unresponsive (returns `EIO`).

**Event notification:**

Since FUSE cannot natively generate inotify events, desktop events are
delivered via a **Unix domain socket** at `$XDG_RUNTIME_DIR/ai-os/events.sock`
(outside the FUSE mount to avoid exhausting the thread pool with blocking readers).

Agents connect to the socket. The compositor identifies the connecting agent
via `SO_PEERCRED` (PID from the socket) and maps it to a registered agent ID.
Unregistered PIDs receive only system-level events (`ConfigReloaded`,
`EventsDropped`). Registered agents receive line-delimited JSON events
filtered by their capabilities:

```
{"v":1,"seq":1,"type":"window_opened","id":42,"app_id":"foot","title":"~"}
{"v":1,"seq":2,"type":"window_focused","id":42}
{"v":1,"seq":3,"type":"window_title_changed","id":42,"title":"vim ARCHITECTURE.md"}
{"v":1,"seq":4,"type":"workspace_switched","from":"1","to":"2"}
```

Each event has a schema version (`v`) and per-agent monotonic sequence
number (`seq`). Each agent's sequence starts at 1 and increments only for
events that agent receives (no global sequence, no gap-based information
leak about unauthorized events). The event channel is bounded (10,000
events per agent). When full, oldest events are dropped and a synthetic
`events_dropped` event is inserted. Agents should treat `events_dropped`
as a signal to re-read full state.

Event streams are **filtered per-agent** based on capabilities. An agent that
can only read workspace state receives only workspace events. Window title
events require read access to the corresponding window's title path.

Additionally, `Notifier::inval_inode()` (fuser 0.17 API) is called on
state changes to force re-reads for agents using `stat()` polling. This
runs on a dedicated notification thread to avoid the known deadlock when
invalidation is called while a FUSE operation holds kernel page locks on
the same inode.

**Performance budget:** <1ms per file operation expected. Virtual filesystem
with no disk backing -- bottleneck is 4 context switches per FUSE round-trip
plus `ArcSwap::load()` (lock-free, wait-free). To be validated with benchmarks
at M3 milestone.

### 03-security: Capability-Based Access Control

**Owns:** Agent identity, capability grants/revocation, Landlock filesystem
restrictions, seccomp syscall filtering, FUSE-level permission checks,
Wayland protocol access control (via wp-security-context-v1 integration
with 01), audit logging.

**Does not own:** Authentication (OS-level), agent lifecycle (06 manages).

**Threat model:**

Agents are untrusted code with desktop access. A compromised or malicious
agent may attempt to: read sensitive data (clipboard passwords, window titles,
terminal scrollback), manipulate the desktop (close windows, inject input),
exfiltrate data (via network, Unix sockets, or covert channels), escalate
privileges (modify config, access other agents' data), or deny service
(exhaust resources).

The security model must cover ALL access paths, not just FUSE:

| Access Path  | Enforcement Point                  | Mechanism                                                                     |
| ------------ | ---------------------------------- | ----------------------------------------------------------------------------- |
| FUSE files   | FUSE daemon (layer 5)              | Per-file capability checks                                                    |
| Wayland      | Compositor (layer 6)               | wp-security-context-v1                                                        |
| Unix sockets | Agent runtime namespace + servers  | Runtime namespace allowlist + `SO_PEERCRED` + capability checks               |
| D-Bus        | Agent runtime namespace + launcher | Runtime namespace mediation (+ Landlock V6 abstract-socket scope if available) |
| Network      | Seccomp (layer 3)                  | Syscall filtering                                                             |
| IPC socket   | IPC server + runtime namespace     | Namespace exclusion + `SO_PEERCRED` + token auth                              |

**Security layers (defense in depth):**

| Layer | Technology                  | Purpose                                                            |
| ----- | --------------------------- | ------------------------------------------------------------------ |
| 1     | Runtime namespace isolation | Restrict visible `$XDG_RUNTIME_DIR` sockets/files                  |
| 2     | Landlock (`landlock` crate) | Filesystem restriction + abstract-socket/signal scoping (V6)      |
| 3     | Seccomp-BPF (`seccompiler`) | Syscall filtering (network, ptrace)                                |
| 4     | Environment stripping       | Remove ambient discovery hints (Wayland, D-Bus, SSH, etc.)        |
| 5     | FUSE permissions            | Per-file read/write authorization                                  |
| 6     | wp-security-context-v1      | Wayland protocol binding restriction                               |
| 7     | Audit log                   | All agent actions recorded                                         |

**Agent identity (resolved):**

Agents are identified by **PID at registration time**. When an agent registers
(writes to `/desktop/agents/register`), the compositor records `req.pid()`
from the FUSE request and maps it to the assigned agent ID. All subsequent
FUSE operations are attributed by a tracked process set using `(pid, starttime)`
records plus `pidfd` liveness handles. Child processes launched as part of the
registered agent session inherit that agent identity; this is tracked via known
spawn lineage and pidfds, not by unbounded global `/proc/*/status` PPID scans.

PID-based identity limitations (documented, accepted for v1):
- PIDs can be recycled after process exit. Mitigations: (1) compositor
  records `(pid, starttime)` from `/proc/PID/stat` field 22 at registration;
  on any PID lookup, verifies starttime matches (standard technique, used by
  systemd). (2) Compositor monitors liveness via `pidfd_open()` (kernel 5.3+)
  for instant death notification. Fallback: `kill(pid, 0)` on a 100ms timer
  if pidfd is unavailable. Dead PIDs are immediately deregistered.
- Forked children inherit the parent's identity. This is intentional -- an
  agent's child processes should share its capabilities.
- Same-user processes can attempt impersonation. Mitigations: PID+starttime
  validation, pidfd liveness, runtime-namespace isolation for managed agents,
  and default-minimal capabilities on fresh registration.

Token-based identity (v2 enhancement): compositor issues a 256-bit random
bearer token at registration, stored in a file only readable within the
agent's Landlock scope. Token presented via an `x-agent-token` xattr on
FUSE operations.

**Agent capability model:**

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
struct AgentCapabilities {
    agent_id: AgentId,
    // Filesystem scope (path-based authorization is the primary model;
    // named booleans below are convenience aliases for common paths)
    read_paths: Vec<PathPattern>,    // e.g., "/desktop/windows/*/title"
    write_paths: Vec<PathPattern>,   // e.g., "/desktop/windows/*/focused"
    // Wayland scope (for wp-security-context-v1)
    allowed_wayland_protocols: Vec<String>,
    // Network scope (determines seccomp filter)
    network_access: NetworkAccess,   // None | UnixOnly | Full
    // Temporal scope
    #[serde(skip)]
    expires_at: Option<Instant>,     // Runtime-only, not persisted
    expires_after_secs: Option<u64>, // Persisted; converted to Instant on load
    // Rate limiting
    max_read_ops_per_second: u16,    // 0 = unlimited, default 100
    max_write_ops_per_second: u16,   // 0 = unlimited, default 10
}
```

The path-based model (`read_paths`/`write_paths`) is the single authoritative
access control mechanism. There are no separate named booleans
(`can_read_clipboard`, etc.) -- these are expressed as path patterns:
- Clipboard read: `read_paths` includes `/desktop/clipboard/*`
- Window close: `write_paths` includes `/desktop/windows/*/close`
- Notification dismiss: `write_paths` includes `/desktop/notifications/*/dismiss`

This eliminates the dual-model ambiguity where path globs and named booleans
could disagree.

Rate limiting details: an "operation" is one FUSE syscall (open, read, write,
readdir, getattr, lookup). Sliding window (not per-second bucket) to prevent
burst-then-starve. When exceeded, returns `EBUSY`. Read and write limits are
separate because writes are more dangerous.

**Path security:** All FUSE paths are canonicalized before capability matching.
Paths containing `..` are rejected at the FUSE level. Symlink creation is not
supported in the FUSE filesystem. Null bytes in path components are rejected.

**Capability storage:** Agent capabilities are defined in a compositor-managed
policy database at `~/.local/share/ai-os/agent-policies.json`, NOT in the
user-editable config file. The config file defines default capabilities for
new agents; the policy database stores granted capabilities per agent ID.
This prevents privilege escalation via config file modification.

The policy database includes an HMAC integrity tag keyed from a persistent root
key at `~/.local/share/ai-os/keys/policy-root.key` (mode `0600`, compositor-only).
At startup, the compositor derives an in-memory session key from
`(root key + session nonce)` and uses that derived key for runtime HMAC
operations. On load, the compositor verifies the HMAC; if it fails, the
database is treated as corrupt and all agents start with default (minimal)
capabilities.

**Landlock agent filesystem scope:** Agent Landlock rules MUST exclude:
- `~/.config/ai-os/` (config directory -- prevents keybinding injection via
  config file modification + SIGHUP trigger)
- `~/.local/share/ai-os/` (policy database + audit logs + persistent keys)
- Any non-allowlisted runtime socket paths. Note: Landlock filesystem access
  rights do NOT control `connect()` to pathname Unix sockets.

Pathname socket isolation is enforced by runtime namespace allowlisting:
agents only see `events.sock`, `mcp.sock`, and optional restricted Wayland
socket paths. `ctl.sock`, D-Bus session sockets, PipeWire sockets, SSH/GPG
agent sockets, and other ambient endpoints are absent from the namespace.

**Capability revocation:** Capabilities can be revoked immediately via:
- `ai-os-ctl agent revoke <agent-id> <capability>` (IPC)
- Writing capability name to `/desktop/agents/{id}/revoke` (requires admin capability)
- Global kill switch: keybind (default `Mod+Super+Shift+k`) revokes all
  agent capabilities instantly. Revocation takes effect on the next FUSE
  operation (checked on every read/write, not just open).

**Agent registration bootstrapping:** The FUSE mount is accessible to all
same-user processes (standard FUSE `allow_other` is NOT set). Unregistered
processes can `readdir` and `stat` (to discover the filesystem), but reads
and writes to capability-gated files return `EACCES`. Writing to
`/desktop/agents/register` is permitted in bootstrap/reduced mode (it is the
bootstrap entry point). The write handler records the caller's PID, assigns default
capabilities from the config, stores them in the policy database, and
returns the byte count written. The agent then reads its assigned ID and
capabilities from `/desktop/agents/self/capabilities`.

In **full-scope mode**, registration is restricted to compositor-launched
agents (or a compositor-managed launcher/broker) that already run in the
restricted runtime namespace. Direct registration from arbitrary same-user
processes is rejected (`EACCES`). The permissive behavior above applies only
to reduced-security/bootstrap mode.

**Registration limits:** Maximum 64 concurrent agents. Registration from
an already-registered PID returns the existing agent ID (idempotent, not
additive). Registration metadata capped at 4KB. Rate limit: 1 registration
per PID per 5 seconds. These limits prevent resource exhaustion via mass
registration.

**SIGHUP rate limiting:** Any same-user process can send SIGHUP to trigger
config reload. The compositor ignores SIGHUP if one was processed within
the last 5 seconds. On kernels with Landlock V6, signal scoping prevents
agents from sending signals to the compositor entirely.

**Landlock filesystem restriction:**

Minimum: Landlock ABI V1 (kernel 5.13+). Enhanced with higher ABIs when available:

| ABI | Kernel | Feature Used                                 |
| --- | ------ | -------------------------------------------- |
| V1  | 5.13+  | Filesystem access restriction (base)         |
| V2  | 5.19+  | File reparenting control                     |
| V3  | 6.2+   | File truncation control                      |
| V4  | 6.7+   | Network TCP bind/connect restriction         |
| V5  | 6.10+  | Ioctl control on device files                |
| V6  | 6.12+  | IPC scoping (abstract Unix sockets, signals) |

Use the `landlock` crate (by the official Landlock LSM author) with
`CompatLevel::BestEffort` for graceful degradation on older kernels.

Landlock V6 (kernel 6.12+) is required for full abstract-socket and signal
isolation. Without V6, pathname socket isolation still works via runtime
namespace allowlisting, but abstract Unix sockets and signal scoping cannot be
fully enforced.

**Runtime degradation warnings:** On kernels below the recommended minimum
(6.12), the compositor logs a warning at startup listing which security
features are unavailable. On kernels below 5.13 (no Landlock at all),
FUSE agent support is disabled entirely with a clear error message.

**Seccomp network filter (based on Codex implementation):**

Applied **per-agent process**, not to the compositor. Seccomp BPF cannot
dereference pointer arguments (by design -- prevents TOCTOU), so filtering
is based on direct integer syscall arguments:

Seccomp programs are selected per agent capability profile (not one global BPF
for all agents). Profiles at minimum: `read_only`, `workspace_write`,
`tooling_online`, and explicit `admin`.

- `NetworkAccess::None`: Block `socket()` and `socketpair()` for all domains.
  Also block: `ptrace`, `process_vm_readv`, `process_vm_writev`,
  `io_uring_setup`, `io_uring_enter`, `io_uring_register`.
- `NetworkAccess::UnixOnly`: Allow `socket(AF_UNIX, ...)` and
  `socketpair(AF_UNIX, ...)`. Block `socket()` with any other domain value
  (`AF_INET`, `AF_INET6`, `AF_NETLINK`, etc.). Since only AF_UNIX sockets
  can be created, `connect`/`sendto`/etc. are inherently limited to Unix
  sockets. Also block: `ptrace`, `process_vm_readv`, `process_vm_writev`,
  `io_uring_setup`, `io_uring_enter`, `io_uring_register`.
- `NetworkAccess::Full`: No socket domain filtering (agent can reach
  external APIs like api.anthropic.com). Still blocks `ptrace`,
  `process_vm_readv`, `process_vm_writev`, and `io_uring_*`.

**Environment stripping for agents:**

Before launching an agent process, the compositor strips:
- `$WAYLAND_DISPLAY` (prevent direct Wayland protocol access)
- `$DISPLAY`, `$XAUTHORITY` (prevent X11 access via XWayland)
- `$DBUS_SESSION_BUS_ADDRESS` (prevent D-Bus service access)
- `$SSH_AUTH_SOCK` (prevent SSH key use)
- `$GPG_AGENT_INFO`, `$GPG_TTY` (prevent GPG key access)
- `$PULSE_SERVER`, `$PIPEWIRE_REMOTE` (prevent audio access)
- `$XDG_RUNTIME_DIR` (prevent access to session sockets)
- `$LD_PRELOAD`, `$LD_LIBRARY_PATH` (prevent library injection)
- `$DOCKER_HOST`, `$CONTAINERD_ADDRESS` (prevent container runtime access)

If an agent needs Wayland access (e.g., to spawn a GUI window), the compositor
provides a restricted Wayland socket via `wp-security-context-v1` with the
agent's allowed protocol set.

Environment stripping is hygiene and leak reduction, not a primary isolation
boundary. Security does not depend on environment variables being secret.

**File descriptor hygiene for agent children:** Before applying Landlock and
seccomp, agent child processes call `close_range(3, MAX, CLOSE_RANGE_UNSHARE)`
to close all inherited file descriptors above stderr. This prevents fd
leakage of compositor-internal fds (event loop, DRM device, sockets) to
agent processes.

**Process hardening (pre-main, applied to both compositor and agents):**
- `PR_SET_DUMPABLE = 0` (disable ptrace attach)
- `RLIMIT_CORE = 0` (disable core dumps)
- Clear `LD_PRELOAD` and `LD_*` environment variables
- Build with `-Crelocation-model=pie` and stack protector

**Audit log:**

Stored at `~/.local/share/ai-os/audit/` (outside agent-accessible paths).
Logs all FUSE operations, MCP calls, Wayland protocol bindings, and
capability changes. Each entry is JSON with monotonic timestamp.

Agent mount namespaces exclude the audit directory. Log rotation:
10MB per file, 10 files retained, oldest deleted.

**FUSE audit log file (`/desktop/agents/{id}/log`):** Served from an
in-memory tail cache, not from disk. The audit log writer maintains a
per-agent cache of the last 64KB of log entries via
`ArcSwap<HashMap<AgentId, Bytes>>`. FUSE `read()` on the `log` file reads
from this cache (same lock-free pattern as `DesktopState`), avoiding disk
I/O in FUSE handlers. The cache is updated on every audit log append. Agents
needing full audit history use `ai-os-ctl` or direct file access to the
on-disk audit directory.

### 04-session-persistence: State Save/Restore

**Owns:** Saving and restoring compositor state across restarts.
Window layout, workspace configuration, agent sessions.

**Does not own:** Process state (cannot checkpoint GUI apps),
conversation history (lives on remote servers).

**What is persisted:**

| State                       | Storage                                             | Restore Mechanism                   |
| --------------------------- | --------------------------------------------------- | ----------------------------------- |
| Window positions/sizes      | JSON state file                                     | app_id + title matching (heuristic) |
| Workspace names/order       | JSON state file                                     | Compositor rebuilds on start        |
| Active workspace per output | JSON state file                                     | Compositor sets on start            |
| Output configuration        | Config file                                         | Config system handles               |
| Agent registrations         | JSON state file                                     | Agents re-register on start         |
| Clipboard history           | Encrypted SQLite (rusqlite 0.38, bundled-sqlcipher) | Loaded on start                     |

**Session restore strategy (two-tier):**

1. **Primary: Heuristic `app_id` matching.** Match newly-opened windows to
   saved layout entries by `app_id` (exact) + title substring (fuzzy).
   When multiple saved entries match, use workspace affinity and geometry
   proximity as tiebreakers. This works for all applications immediately
   with no protocol support needed.

2. **Secondary: `xx-session-management-v1` protocol.** For apps that
   implement it, provides a `restore_token` for exact state restoration
   (window placement, scroll position, document state). The compositor
   stores these tokens in the state file and sends them back on launch.
   This protocol is currently experimental and compositor-specific in practice;
   support is limited and must be treated as opportunistic.

This is the same approach Niri uses. The heuristic is the primary path;
the protocol is a bonus when available.

**State file format:**

```json
{
  "version": 1,
  "timestamp": "2026-02-17T18:00:00Z",
  "outputs": {
    "DP-1": {
      "workspaces": [
        {
          "name": "main",
          "columns": [
            {
              "width": "proportion:0.5",
              "tiles": [
                {
                  "app_id": "foot",
                  "title": "~/repos/ai-os",
                  "geometry": { "x": 0, "y": 0, "width": 960, "height": 1080 },
                  "restore_token": "abc123"
                }
              ]
            }
          ]
        }
      ]
    }
  }
}
```

**Rollback mechanism:**

The compositor keeps the last N state files as plain copies (default N=10,
configurable via `session.max-generations`). This provides rollback on any
filesystem. Btrfs snapshots of the home directory are deferred to the agent
layer -- the compositor is the wrong abstraction level for filesystem
snapshots (agents can invoke `snapper` or `btrfs subvolume snapshot` via
their own tooling if needed).

**Auto-save:** Every 60 seconds + on clean shutdown + before AI bulk
operations. State is read via the same `ArcSwap<DesktopState>` snapshot
as FUSE (non-blocking, no lock contention).

### 05-config: Declarative Configuration

**Owns:** Configuration file format, parsing, validation, live reload,
generation management.

**Does not own:** What specific settings mean (each subsystem defines its
config types in `ai-os-config`; other crates receive parsed config values
from the compositor at initialization or via `ArcSwap<Config>`).

**Format:** KDL (KDL Document Language).

**Parser:** `knus` 3.3.1 -- the maintained fork of `knuffel` (which is
unmaintained since April 2023). Provides `#[derive(knus::Decode)]` with
`#[knus(argument)]`, `#[knus(property)]`, `#[knus(children(name="..."))]`
attributes for type-safe config parsing with zero boilerplate. KDL v1 only
(v2 tracked upstream; KDL v2 is backward-compatible so config files won't
break). This is the same derive-macro approach Niri uses via knuffel.
`kdl-rs` 6 was rejected: it's document-oriented (like `toml_edit`) with no
derive macros and no serde support -- hundreds of lines of manual extraction
code per config section.

```rust
#[derive(knus::Decode)]
struct Config {
    #[knus(children(name = "input"))]
    inputs: Vec<Input>,
    #[knus(child, default)]
    cursor: Cursor,
}

let config = knus::parse::<Config>("config.kdl", &text)?;
```

**Config includes:** Custom `source` directive with glob support. The
config parser recognizes `source "~/.config/ai-os/conf.d/*.kdl"` at the
top level and expands matching files inline before parsing. Uses the `glob`
crate (0.3) for pattern expansion. All included files are watched via
`notify` (7.0) for live reload.

**Config file location:** `~/.config/ai-os/config.kdl`
**Fallback:** `/etc/ai-os/config.kdl`
**Last resort:** Compiled-in default config (always starts, even with broken config)

**Live reload mechanism:**
1. inotify watches config file and all `source`d files
2. SIGHUP signal also triggers reload (note: any same-user process can
   send SIGHUP; config integrity is validated before applying)
3. Full re-parse and validation against schema
4. On success: atomic swap of config snapshot via `ArcSwap`, notify all
   subsystems via calloop channel
5. On failure: notification displayed, previous config retained
6. Agent capability changes via config reload apply only to the
   `default-capabilities` for NEW agents. Existing agent capabilities
   are stored in the policy database (see 03-security) and are NOT
   affected by config reload.

**Config reload side effects (per-subsystem):**
- Layout: existing windows reflow to new gaps/sizes over an animation
- Keybindings: full atomic replacement; old bindings immediately invalid
- Window rules: affect new windows only (not retroactive)
- Agent defaults: apply to newly registered agents only

**Generation system:**
Each config change creates a numbered generation. The last N generations
are preserved (configurable, default 10). Rolling back to a previous
generation is a single command: `ai-os-ctl config rollback [N]`.

**Config validation:** `ai-os --validate-config` flag checks config syntax
and schema without starting the compositor. Returns exit code 0 on success,
1 on failure with miette-formatted error diagnostics to stderr.

**Config structure (top-level sections):**

```kdl
// Input devices
input {
    keyboard {
        repeat-delay 300
        repeat-rate 50
        xkb {
            layout "us"
            variant ""
            model ""
            options "compose:ralt"
        }
    }
    touchpad {
        natural-scroll
        tap
        dwt
        accel-speed 0.2
    }
    mouse { accel-profile "flat"; accel-speed 0.0; }
    tablet { map-to-output "DP-1"; }
    // Per-device overrides (by libinput device name)
    "HHKB-Classic" { xkb { layout "us"; }; }
    "SynPS/2 Synaptics TouchPad" { scroll-method "two-finger"; }
}

// Cursor
cursor {
    theme "Adwaita"
    size 24
    hide-after-inactive-ms 5000
}

// Touchpad gestures
gestures {
    swipe-3-left { focus-workspace-right; }
    swipe-3-right { focus-workspace-left; }
    swipe-3-up { toggle-overview; }
    swipe-4-down { spawn "fuzzel"; }
}

// Output/display configuration
output "DP-1" { mode "3840x2160@144"; scale 1.5; position 0 0; vrr "on"; transform "normal"; }
output "HDMI-A-1" { mode "2560x1440@60"; scale 1.0; position 3840 0; transform "90"; }

// Layout defaults
layout {
    gaps 8
    struts { left 0; right 0; top 0; bottom 0; }
    border { width 2; active-color "#7aa2f7"; inactive-color "#565f89"; }
    focus-ring { off; }
    default-column-width { proportion 0.5; }
    center-focused-column "on-overflow"
}

// Keybindings
binds {
    "Mod+Return" { spawn "foot"; }
    "Mod+d" { spawn "fuzzel"; }
    "Mod+q" { close-window; }
    "Mod+h" { focus-column-left; }
    "Mod+l" { focus-column-right; }
    "Mod+j" { focus-window-down; }
    "Mod+k" { focus-window-up; }
    "Mod+Shift+h" { move-column-left; }
    "Mod+Shift+l" { move-column-right; }
    "Mod+Shift+j" { move-window-to-workspace-down; }
    "Mod+Shift+k" { move-window-to-workspace-up; }
    "Mod+1" { focus-workspace 1; }
    "Mod+f" { maximize-column; }
    "Mod+Shift+f" { fullscreen-window; }
    "Mod+Super+o" { toggle-overview; }
    "Alt+Tab" { focus-window-mru; }
    "Mod+Shift+period" { move-window-to-output-right; }
    "Mod+Shift+comma" { move-window-to-output-left; }
    "Mod+period" { focus-output-right; }
    "Mod+comma" { focus-output-left; }
    "Mod+minus" { set-column-width "-0.1"; }
    "Mod+equal" { set-column-width "+0.1"; }
    "Mod+Shift+minus" { set-window-height "-0.1"; }
    "Mod+Shift+equal" { set-window-height "+0.1"; }
    "Mod+v" { toggle-floating; }
    "Print" { spawn "grim"; }
    "Shift+Print" { spawn "sh" "-c" "grim -g \"$(slurp)\""; }
    "Mod+Escape" { spawn "swaylock"; }
    "Mod+Super+a" { toggle-agent-overlay; }
    "Mod+Super+Shift+k" { revoke-all-agent-capabilities; }
    // Media keys
    "XF86AudioRaiseVolume" { spawn "wpctl" "set-volume" "@DEFAULT_AUDIO_SINK@" "5%+"; }
    "XF86AudioLowerVolume" { spawn "wpctl" "set-volume" "@DEFAULT_AUDIO_SINK@" "5%-"; }
    "XF86AudioMute" { spawn "wpctl" "set-mute" "@DEFAULT_AUDIO_SINK@" "toggle"; }
    "XF86MonBrightnessUp" { spawn "brightnessctl" "set" "5%+"; }
    "XF86MonBrightnessDown" { spawn "brightnessctl" "set" "5%-"; }
    "XF86PowerOff" { spawn "systemctl" "suspend"; }
}

// Window rules
window-rule {
    match app-id="^firefox$"
    default-column-width { proportion 0.6; }
    open-on-workspace "browser"
}

// AI/agent configuration
agents {
    filesystem-mount "$XDG_RUNTIME_DIR/ai-os/desktop"  // "/desktop" optional compat bind-mount
    default-capabilities {
        read "/desktop/windows/*/title"
        read "/desktop/windows/*/app-id"
        read "/desktop/windows/*/geometry"
        read "/desktop/workspaces/*"
        write "/desktop/windows/*/focused"
    }
    status-overlay { position "top-right"; opacity 0.8; }
}

// Animations
animations {
    workspace-switch { spring damping-ratio=1.0 stiffness=1000 epsilon=0.001; }
    horizontal-view-movement { spring damping-ratio=1.0 stiffness=800 epsilon=0.001; }
    window-open { duration-ms 150; curve "ease-out-expo"; }
    window-close { duration-ms 150; curve "ease-out-quad"; }
}

// Accessibility
a11y {
    high-contrast false
    reduce-motion false
    dark-mode false
    font-scale 1.0
    focus-indicator { width 3; color "#ff0000"; }
}

// Workspaces
workspace "main"
workspace "browser" { open-on-output "DP-1"; }
workspace "chat" { open-on-output "HDMI-A-1"; }

// Environment variables to set for the session
environment {
    "XDG_CURRENT_DESKTOP" "ai-os"
    "XDG_SESSION_TYPE" "wayland"
    "ELECTRON_OZONE_PLATFORM_HINT" "auto"
    "GTK_IM_MODULE" "wayland"
    "QT_IM_MODULE" "wayland"
    "XMODIFIERS" "@im=none"
    // Theming (optional, user-configured)
    // "GTK_THEME" "Adwaita:dark"
    // "QT_QPA_PLATFORMTHEME" "gnome"
    // "XCURSOR_THEME" "Adwaita"
    // "XCURSOR_SIZE" "24"
}
```

### 06-ai-integration: Agent Coordination Layer

**Owns:** Agent registry (lifecycle: register, deregister, status tracking),
MCP server, multi-agent coordination, status overlay rendering.

**Does not own:** Filesystem interface (02), capability/policy store (03
owns the policy database and capability grants/revocation), terminal shell
awareness (07). Registration flow: FUSE receives write -> 06 creates
registry entry -> 03 assigns default capabilities from policy.

**Agent lifecycle:**
1. Agent process starts (e.g., Claude Code in a terminal)
2. Agent writes JSON metadata to `/desktop/agents/register`
   (write returns byte count on success, errno on failure)
3. Agent reads `/desktop/agents/self/capabilities` to discover assigned
   agent ID, granted capabilities, and socket paths (JSON includes
   `events_sock` and `mcp_sock` absolute paths so agents don't need
   `$XDG_RUNTIME_DIR` which is stripped from their environment)
4. `/desktop/agents/self` is a proc-like symlink resolved by PID
5. Agent operates within granted capabilities
6. On exit: compositor detects PID death via liveness monitor,
   removes agent entry from `/desktop/agents/`

**MCP server (thin wrapper over FUSE commands):**

An MCP server runs as a thread in the compositor, exposing desktop
operations as MCP tools. **MCP operations go through the same capability
checker as FUSE** -- they issue `DesktopCommand`s and read from the same
`ArcSwap<DesktopState>` snapshot. This ensures one code path, one security
checkpoint, one audit log.

```json
{
  "tools": [
    { "name": "list_windows", "description": "List all open windows" },
    { "name": "focus_window", "inputSchema": { "id": "integer" } },
    { "name": "get_clipboard", "description": "Read clipboard text content" },
    { "name": "switch_workspace", "inputSchema": { "name": "string" } },
    { "name": "batch_commands", "inputSchema": { "commands": "array" } }
  ]
}

// One MCP tool per DesktopCommand variant (above is an illustrative subset).
// Full list generated from DesktopCommand enum at compile time via schemars.

```

**Transport:** stdio (for agents launched by compositor) + Unix socket at
`$XDG_RUNTIME_DIR/ai-os/mcp.sock` (reduced mode or compositor-managed broker).
In full-scope mode, direct external same-user access to `mcp.sock` is not
allowed; agents must be launched through the compositor/launcher so namespace
and capability policy are applied first. MCP Unix socket uses the same
PID-based agent identity as FUSE (`SO_PEERCRED`).

**Implementation:** Custom JSON-RPC 2.0 server (~200-300 lines). The `rmcp`
crate (official Rust MCP SDK) was rejected because it requires tokio -- an
unnecessary runtime alongside calloop. The MCP protocol for a tools-only
server is 5 methods (`initialize`, `notifications/initialized`, `tools/list`,
`tools/call`, `ping`), all trivially handled with `serde_json`. The stdio
transport uses `BufReader` on a dedicated thread; the Unix socket transport
uses a `calloop::generic::Generic` source on the compositor event loop (or a
dedicated thread with a calloop channel for commands). Input schemas are
generated from tool parameter structs via `schemars`.

**Multi-agent coordination:**

The compositor serializes writes -- concurrent commands are queued and
processed in FIFO order via the calloop channel. When two agents write to
the same file in rapid succession, both writes succeed, the last one wins,
and both agents receive success responses. No event tells the first agent
that its write was immediately overridden -- this is by design (same as
any shared mutable state). The event stream includes agent attribution:
`{"type":"window_focused","id":42,"by":"agent-1"}`.

For atomic multi-step operations, agents write a JSON command array to
`/desktop/compositor/batch`. The compositor validates all commands in the
array **before executing any** (pre-flight validation). If all pass, they
execute atomically (no intermediate states visible to other agents). If any
command fails validation, none execute and the `write()` returns the errno
of the first failing command.

Batch constraints:
- Maximum 64 commands per batch (prevents compositor starvation)
- No nesting (`BatchCommands` inside a batch is rejected)
- No `ReloadConfig` inside a batch (admin-only commands are rejected)
- Each command in the batch is individually capability-checked
- Capability checks are performed once atomically (snapshot the agent's
  capabilities, validate all commands, execute all). No TOCTOU gap between
  validation and execution because both happen on the compositor thread
  within a single event loop tick.
- On failure, the specific errno of the first failing command is returned
  (e.g., `ENOENT` if a window doesn't exist, `EACCES` if denied)

Example:

```json
[
  {"cmd": "move_window_to_workspace", "id": 42, "workspace": "dev"},
  {"cmd": "focus_window", "id": 42},
  {"cmd": "set_window_floating", "id": 42, "floating": false}
]
```

**Status overlay:**
Rendered as a layer-shell surface (overlay layer) using **Pangocairo +
raw OpenGL** (the same approach Niri uses for its screenshot UI). The
`pangocairo` crate (0.20.x) provides text layout and rendering to a Cairo
surface, which is then uploaded as an OpenGL texture. This avoids pulling
in a full GUI toolkit (iced/egui) as a dependency -- the overlay is simple
enough that direct rendering is appropriate.

Shows:
- Active agents (name, status)
- Recent agent actions (last 5)
- Toggle-able via keybind (default: Mod+Super+a)
Follows the gaming overlay model: minimal, non-intrusive, toggle-able.

### 07-terminal-integration: Shell Awareness

**Owns:** Detecting terminal state (CWD, running command, shell type)
via standard escape sequences and /proc inspection. Providing shell
context to agents.

**Does not own:** Terminal emulation itself (use foot, alacritty, etc.),
agent conversation state, PTY management.

**Mechanism (no PTY interception):**

Rather than intercepting the PTY (which is fragile and incompatible with
how terminal emulators work), shell awareness uses passive detection:

1. **Shell integration IPC (primary):** A shell hook publishes structured
   state (cwd, current command, command phase) to a compositor-owned endpoint
   (runtime socket or file) keyed by a compositor-issued per-terminal token
   (not by guessed window ID).
2. **Escape-sequence parsing (optional):** If the compositor owns the terminal
   stream (custom terminal integration), parse OSC 7/OSC 133 directly from that
   stream. Do not assume these appear in Wayland window titles.
3. **`/proc/PID/cwd`** (fallback): For terminals without integration hooks,
   read the working directory of the terminal's foreground child process.
   This is best-effort and may be inaccurate under multiplexers/wrappers.
4. **Window-title heuristics (last resort):** Parse human-readable command hints
   from titles when present; treat as non-authoritative metadata only.

**Terminal state exposed via FUSE:**

```
/desktop/windows/{id}/terminal/
  cwd                               # R: current working directory
  command                            # R: currently running command (if detected)
  shell                              # R: shell type (bash, zsh, fish)
```

Terminal state is only populated for windows whose `app-id` matches known
terminal emulators. Scrollback access is intentionally NOT provided by default
due to credential exposure risk. An agent wanting scrollback must have an
explicit `read_paths` entry including `/desktop/windows/*/terminal/scrollback`
(a dangerous path). Requirements for scrollback access:

1. **Opt-in per-window:** Only surfaces explicitly marked in config
   (`terminal.expose-scrollback = true` per window-rule) have the
   `scrollback` file present in their FUSE subtree.
2. **User confirmation:** First-time grant of the scrollback path triggers
   a desktop notification requiring explicit user approval (approve/deny
   dialog via the status overlay). Approval is stored in the policy database.
3. **Content redaction:** The scrollback content is filtered to strip
   common credential patterns (env var assignments matching `*KEY*`,
   `*SECRET*`, `*TOKEN*`, `*PASSWORD*`) before serving. This is best-effort,
   not a security guarantee -- the user confirmation exists precisely because
   redaction is imperfect.

### 08-window-management: Scrolling Tiling Engine

**Owns:** Window layout computation, column/tile management, scroll
position, animations, overview mode, window rules, MRU window list.

**Does not own:** Surface rendering (01), input event handling (01 routes
to 08), output management (01).

**Layout hierarchy (Niri-derived):**

```
Layout
  MonitorSet (Normal | NoOutputs)
    Monitor
      - output: Output
      - workspaces: Vec<Workspace>
      - active_workspace_idx: usize
      - workspace_switch: Animation
      Workspace
        - columns: Vec<Column>
        - active_column_idx: usize
        - view_offset: f64  (horizontal scroll position)
        - name: Option<String>
        - original_output: Option<String>
        Column
          - tiles: Vec<Tile>
          - active_tile_idx: usize
          - width: ColumnWidth (Fixed | Proportion | Preset)
          Tile
            - window: MappedWindow
            - is_fullscreen: bool
            - border_config: BorderConfig
```

**Core invariants:**
1. Opening a window never resizes existing windows
2. The focused window must not move visually when changes occur to its left
3. Each monitor's strip is fully independent -- no cross-monitor overflow
4. Windows never span multiple monitors

**Column positioning:** Each column's X position = sum of preceding column
widths + (count * gap_size). Visible columns = those intersecting
[view_offset, view_offset + monitor_width].

**Scrolling behavior (`center-focused-column`):**
- `never`: Off-screen columns scroll to nearest edge
- `always`: Focused column always centered
- `on-overflow`: Center only if focused column doesn't fit alongside previous

**Animation system:**

| Type   | Parameters                        | Use                         |
| ------ | --------------------------------- | --------------------------- |
| Spring | damping_ratio, stiffness, epsilon | Gestures, scrolling, resize |
| Easing | duration_ms, curve                | Window open/close           |

Spring physics: damped harmonic oscillator `m*x'' + c*x' + k*x = 0` where
`m=1.0`, `k=stiffness`, `damping_ratio = c / (2*sqrt(k))`. Accounts for
gesture release velocity for natural deceleration. All three regimes are
supported: underdamped (`< 1.0`, oscillates), critically damped (`= 1.0`),
and overdamped (`> 1.0`, converges without oscillation). Clamp to
`[0.1, 5.0]` range for config validation.
Easing curves: ease-out-quad, ease-out-cubic, ease-out-expo, linear, cubic-bezier.

Integration method: closed-form solution for all three damping regimes
(constant-time per evaluation, no iterative solver needed).

**MRU window switcher (Alt-Tab):**

Maintains a most-recently-used window list updated on every focus change.
Alt-Tab opens a layer-shell overlay showing window thumbnails in MRU order.
Supports cross-workspace switching. Triggered by keybind (default: Alt+Tab).

**Overview mode:**
- Trigger: keybind, hot corner, 3-finger swipe up
- Each workspace gets a backdrop surface
- Layer-shell: background/bottom zoom with workspaces; top/overlay stay above
- Interaction: drag windows between workspaces, scroll to navigate
- Configurable zoom level (default 0.25 = 4x smaller)

**Dialog and popup positioning:**
Modal dialogs float over their parent tile. If the parent is partially
off-screen, the compositor auto-scrolls to bring both parent and dialog
into view. `xdg_popup` uses `xdg_positioner` for constraint adjustment
(flip, slide, resize) when popups would go off-screen.

**Drag and drop in scrolling layout:**
During a drag operation, moving the cursor to the left/right edge of the
output auto-scrolls the tile strip. Dragging to the top triggers overview
mode for inter-workspace drag.

**Window rules:**
Match criteria: `app-id` (regex), `title` (regex), `is-floating`,
`is-fullscreen`, `at-startup`. Properties: `default-column-width`,
`open-on-output`, `open-on-workspace`, `open-maximized`, `open-fullscreen`,
`open-floating`, `opacity`, `block-out-from-screencast`. Rules evaluated
in config order, later overrides earlier.

### 09-ecosystem-integration: External Tools & Desktop Infrastructure

**Owns:** Integration points with existing Wayland ecosystem tools,
XDG compliance, desktop session environment, portal configuration.

**Does not own:** The tools themselves.

**Session environment (set by compositor on startup):**
- `XDG_CURRENT_DESKTOP=ai-os` (portal selection, app behavior)
- `XDG_SESSION_TYPE=wayland`
- `XDG_SESSION_DESKTOP=ai-os` (display manager session identifier)
- `XCURSOR_THEME`, `XCURSOR_SIZE` (cursor theme)
- `ELECTRON_OZONE_PLATFORM_HINT=auto` (Electron native Wayland)
- Process XDG autostart entries from `$XDG_CONFIG_HOME/autostart/`

**Systemd session lifecycle (critical for D-Bus, portals, autostart):**
1. Compositor starts, creates Wayland socket
2. Export environment to systemd user session:
   `systemctl --user import-environment WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`
   (also `dbus-update-activation-environment --systemd WAYLAND_DISPLAY
   XDG_CURRENT_DESKTOP` for D-Bus-activated services)
3. Start session target: `systemctl --user start ai-os-session.target`
   This target pulls in `graphical-session.target` (standard systemd target
   for graphical sessions). Portal daemons, polkit agents, and user services
   that `WantedBy=graphical-session.target` start automatically.
4. On shutdown: `systemctl --user stop ai-os-session.target`
5. Ship `ai-os-session.target` as a systemd unit file:
   `[Unit] Description=ai-os compositor session / BindsTo=graphical-session.target`

**Portal configuration:** Ship compositor-specific portal descriptors
(`ai-os-luminous.portal` and `ai-os-wlr.portal`) to
`/usr/share/xdg-desktop-portal/portals/`, plus `ai-os-portals.conf` for
`~/.config/xdg-desktop-portal/`. Runtime startup
detects available screenshot/screencast backend in order: luminous first, wlr
fallback, then disables those portal features with a warning if neither exists.
RemoteDesktop is enabled only when luminous is available.

**Required ecosystem tools (v1.0):**

| Function      | Tool                                              | Protocol                                                        |
| ------------- | ------------------------------------------------- | --------------------------------------------------------------- |
| Terminal      | foot / alacritty                    | Wayland client                                                  |
| Launcher      | fuzzel / wofi                       | Layer-shell                                                     |
| Notifications | mako / dunst                        | Layer-shell + org.freedesktop.Notifications                     |
| Screen lock   | swaylock                            | ext-session-lock                                                |
| Screenshot    | grim + slurp                        | ext-image-copy-capture (preferred) or wlr-screencopy (fallback) |
| Screen record | wl-screenrec                        | ext-image-copy-capture                                          |
| Wallpaper     | swaybg                              | Layer-shell (background)                                        |
| Status bar    | waybar                              | Layer-shell (top) + StatusNotifierItem                          |
| Clipboard mgr | cliphist + wl-clipboard             | wlr-data-control                                                |
| Night light   | wlsunset / gammastep                | wlr-gamma-control                                               |
| Idle daemon   | swayidle / hypridle                 | ext-idle-notify                                                 |
| XWayland      | xwayland-satellite                  | xdg_wm_base + viewporter                                        |
| Portal        | xdg-desktop-portal-luminous + wlr fallback | D-Bus + ext-image-copy-capture / wlr-screencopy          |
| Polkit agent  | polkit-gnome-agent / lxqt-policykit | D-Bus (org.freedesktop.PolicyKit1)                              |

**xdg-desktop-portal support:**

| Portal          | Priority | Backend                                                            |
| --------------- | -------- | ------------------------------------------------------------------ |
| Screenshot      | Required | luminous preferred, fallback to wlr at runtime                     |
| ScreenCast      | Required | PipeWire + luminous preferred, fallback to wlr at runtime          |
| FileChooser     | Required | xdg-desktop-portal-gtk                                             |
| Settings        | Required | Native (dark mode, accent)                                         |
| OpenURI         | Required | xdg-desktop-portal-gtk                                             |
| Notification    | Required | xdg-desktop-portal-gtk                                             |
| Inhibit         | Required | Native (idle/shutdown)                                             |
| Background      | High     | xdg-desktop-portal-gtk                                             |
| AppChooser      | Medium   | xdg-desktop-portal-gtk                                             |
| Print           | Medium   | xdg-desktop-portal-gtk                                             |
| Secret          | Medium   | xdg-desktop-portal-gtk                                             |
| GlobalShortcuts | High     | Native (compositor implements)                                     |
| RemoteDesktop   | Low      | luminous only (disabled with warning if luminous unavailable)      |
| DynamicLauncher | Low      | xdg-desktop-portal-gtk                                             |

**Notification integration:**
The compositor does NOT implement a notification daemon. Notifications are
handled by mako/dunst via layer-shell. To expose notifications in the FUSE
filesystem, the compositor listens on the `org.freedesktop.Notifications`
D-Bus interface as a passive monitor (not replacing the daemon). Notification
lifecycle: appears on D-Bus -> compositor records in DesktopState ->
FUSE exposes `/desktop/notifications/{id}/` -> mako displays visually ->
on dismiss (via mako or FUSE write) -> entry removed. If no notification
daemon is running, `/desktop/notifications/` is empty (soft dependency).

**System tray / StatusNotifierItem:**
Waybar implements the StatusNotifierItem/Host D-Bus protocol, providing
system tray functionality for apps like nm-applet, blueman, Dropbox, etc.
The compositor ensures the D-Bus session bus is available to status bar
processes. No compositor-level implementation needed -- waybar handles it.

**Power management:**
- Idle: swayidle/hypridle using `ext-idle-notify-v1` protocol
- Idle inhibit: `wp-idle-inhibit-v1` prevents lock during video/presentations
- DPMS: compositor controls output power via DRM properties
- Lid switch: libinput provides events; configurable action (suspend/lock/nothing)
  with external-monitor awareness (if external connected: disable laptop output;
  if no external: suspend)
- systemd-logind integration for suspend/hibernate and session switching
- logind sleep inhibitor: compositor takes a `Delay` inhibitor lock on startup.
  Before suspend, compositor runs the configured before-sleep command (default:
  `swaylock`), saves session state, then releases the inhibitor to allow sleep.
  On resume: re-initialize DRM, refresh outputs, emit ConfigReloaded event.
- NVIDIA suspend/resume: handle GPU device loss on suspend and DRM re-init on
  resume. Direct scanout disabled by default on NVIDIA (config toggle
  `output.direct-scanout` for opt-in; can cause flickering with NVIDIA).

**Audio/media keys:**
Media keys (`XF86Audio*`, `XF86MonBrightness*`) are handled via keybindings
that spawn external commands (wpctl for PipeWire, brightnessctl for backlight).
OSD (on-screen display) for volume/brightness: rendered as a layer-shell
surface by a lightweight helper or waybar notification.

**XWayland (xwayland-satellite) known limitations:**
- Window positioning: X11 apps cannot position at screen coordinates
- Java applications: require `_JAVA_AWT_WM_NONREPARENTING=1`
- Fractional scaling: X11 windows become blurry (XWayland limitation)
- Clipboard sync: limited/broken between X11 and Wayland in some cases
- Drag-and-drop: cross-protocol (X11<->Wayland) not supported
- No per-client X servers (single shared instance)

**Electron app compatibility:**
Electron apps (VS Code, Discord, Slack, Spotify, Obsidian) should run
natively on Wayland with `ELECTRON_OZONE_PLATFORM_HINT=auto`. Set this
in the session environment. Window rules may be needed for specific apps.
XWayland fallback available for apps that don't support Wayland natively.

**Theming / appearance:**
The compositor does not implement a settings daemon but sets the environment
variables that GTK, Qt, and cursor themes need:
- `XCURSOR_THEME`, `XCURSOR_SIZE` (cursor theme, from config)
- `GTK_THEME` (GTK3/4 theme name, if configured)
- `QT_QPA_PLATFORMTHEME=gnome` or `qt5ct`/`qt6ct` (Qt theme integration)
- Dark mode: implemented via the `org.freedesktop.appearance` portal
  Settings interface (color-scheme key). The compositor reads `a11y { dark-mode }`
  from config and serves it via the Settings portal.
- Icon theme: set via `gsettings` by the autostart mechanism or user config.

**Input method (IBus/Fcitx5):**
The compositor supports `wp-text-input-v3` and `wp-input-method-v2` for
native Wayland IME. For CJK and other complex input methods:
- Environment variables set at session start: `GTK_IM_MODULE=wayland`,
  `QT_IM_MODULE=wayland`, `XMODIFIERS=@im=none` (Wayland-native path)
- IBus/Fcitx5 must be launched in the user's autostart
- XWayland IM forwarding: known to be unreliable -- document as a known
  limitation. Users needing IM in X11 apps should prefer native Wayland ports.

**Gaming:**
- VRR: Configurable per-output via config (`vrr "on"`)
- `wp-tearing-control-v1`: Lets games opt into tearing for lower input latency
- Gamescope: runs as a nested Wayland compositor (Wayland client of ai-os).
  No special integration needed beyond standard protocol support.
- Gamemode (feral): daemon-based, works via D-Bus without compositor changes
- MangoHUD/Mangoapp: works as Vulkan overlay, no compositor changes needed

**Night light / color temperature:**
`wlr-gamma-control-v1` allows wlsunset, gammastep, and wl-gammactl to adjust
display color temperature. This is separate from `wp-color-management` (which
is for HDR/ICC profiles and is low priority).

**Rich clipboard (FUSE limitation):**
The FUSE filesystem only exposes `text/plain` clipboard content via
`/desktop/clipboard/clipboard`. Richer content (images, HTML) is available
to Wayland clients via standard `wl_data_device` and `wlr-data-control`
protocols but is NOT exposed through FUSE (binary data does not fit the
text-only FUSE contract). The `mime-types` file lists all available types
so agents can detect non-text content. A future `v2` FUSE schema may add
base64-encoded binary clipboard access.

**Capture portal backends (luminous + wlr):**
`xdg-desktop-portal-luminous` is a third-party backend that supports both
`wlr-screencopy` and `ext-image-copy-capture-v1`, covering Screenshot,
ScreenCast, and RemoteDesktop portals. `xdg-desktop-portal-wlr` is the
fallback backend for Screenshot/ScreenCast when luminous is unavailable
(RemoteDesktop remains disabled). Neither backend is our code;
both are external runtime dependencies, like waybar or mako.

---

## Core Types

All shared types live in the `ai-os-types` crate (Phase 0). All types
derive `Serialize, Deserialize, Clone, Debug`.

```rust
/// Unique window identifier. Monotonically increasing, never recycled
/// during a compositor session. FUSE paths use decimal string representation.
#[derive(Copy, Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash,
         Serialize, Deserialize)]
pub struct WindowId(pub u64);

/// Unique agent identifier.
#[derive(Clone, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct AgentId(pub String);

/// Window information exposed to FUSE and agents.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct WindowInfo {
    pub id: WindowId,
    pub app_id: String,
    pub title: String,
    pub geometry: Geometry,
    pub workspace: String,
    pub output: String,
    pub focused: bool,
    pub fullscreen: bool,
    pub floating: bool,
    pub pid: u32,
    pub urgent: bool,
    pub terminal: Option<TerminalInfo>,
}

/// Terminal state for windows identified as terminal emulators.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct TerminalInfo {
    pub cwd: Option<String>,
    pub command: Option<String>,
    pub shell: Option<String>,
    // Scrollback is NOT in DesktopState -- it is served on-demand via a
    // separate channel (too large for ArcSwap snapshots). The FUSE daemon
    // requests scrollback directly from the terminal subsystem when an
    // authorized agent reads /desktop/windows/{id}/terminal/scrollback.
}

/// Rectangle geometry.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Geometry {
    pub x: i32,
    pub y: i32,
    pub width: i32,
    pub height: i32,
}

/// Workspace information.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct WorkspaceInfo {
    pub name: String,
    pub output: String,
    pub window_ids: Vec<WindowId>,
    pub active: bool,
}

/// Output information.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct OutputInfo {
    pub name: String,
    pub resolution: (u32, u32),
    pub scale: f64,
    pub position: (i32, i32),
    pub refresh: f64,
    pub transform: u32,  // DRM transform: 0=normal, 1=90, 2=180, 3=270, 4-7=flipped
}

/// Read-only snapshot of desktop state. Published atomically via ArcSwap.
/// Uses BTreeMap for stable iteration order (required for FUSE readdir).
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct DesktopState {
    pub windows: BTreeMap<WindowId, WindowInfo>,
    pub workspaces: Vec<WorkspaceInfo>,
    pub outputs: Vec<OutputInfo>,
    pub focused_output: Option<String>,  // Connector name of the focused output
    pub clipboard_text: Option<String>,
    pub clipboard_mime_types: Vec<String>,
    pub primary_text: Option<String>,
    pub notifications: BTreeMap<u64, NotificationInfo>,
    pub agents: BTreeMap<AgentId, AgentInfo>,
    pub compositor_version: String,
    pub uptime_secs: u64,
    pub api_version: u32,
}

/// Notification information.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct NotificationInfo {
    pub summary: String,
    pub body: String,
}

/// Registered agent information.
/// Note: AgentCapabilities contains a `#[serde(skip)]` Instant field;
/// the persisted form uses `expires_after_secs` instead.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct AgentInfo {
    pub id: AgentId,
    pub pid: u32,
    pub status: String,
    pub capabilities: AgentCapabilities,
}

/// MappedWindow is a compositor-internal type wrapping a Smithay
/// `ToplevelSurface` with additional metadata. Not part of ai-os-types
/// (it depends on Smithay types). Defined in ai-os-compositor.

/// Network access level for agents.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum NetworkAccess {
    None,
    UnixOnly,
    Full,
}

/// FUSE path matching pattern (simplified glob).
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct PathPattern(pub String);
```

### Commands (FUSE/MCP writes -> compositor)

```rust
/// Commands sent from FUSE daemon to compositor.
/// Each command is paired with a oneshot::Sender for the response.
pub enum DesktopCommand {
    // Window operations
    FocusWindow(WindowId),
    CloseWindow(WindowId),
    SetWindowFullscreen(WindowId, bool),
    SetWindowFloating(WindowId, bool),
    MoveWindowToWorkspace(WindowId, String),
    MoveWindowToOutput(WindowId, String),  // Move window to named output
    ResizeWindow(WindowId, u32, u32),      // Set width, height (floating only)
    MoveFloatingWindow(WindowId, i32, i32),// Set x, y position (floating only)

    // Column/layout operations (scrolling tiling)
    MoveColumnLeft,
    MoveColumnRight,
    MoveWindowUp,   // Reorder within column
    MoveWindowDown,
    MaximizeColumn,
    SetColumnWidth(f64),  // Proportion 0.0-1.0
    ToggleOverview,

    // Workspace operations
    SwitchWorkspace(String),   // Write to /desktop/workspaces/current
    ActivateWorkspace(String, bool),  // Write to /desktop/workspaces/{name}/active
    // ActivateWorkspace("dev", true) = switch to "dev" workspace on its output
    // ActivateWorkspace("dev", false) = switch AWAY from "dev" to previous
    //   workspace on the same output (MRU). Returns EINVAL if "dev" is the
    //   only workspace on that output or is already inactive.
    //   Aligns with ext-workspace-v1 activate/deactivate semantics.
    CreateWorkspace(String),   // Create named workspace (returns EEXIST if taken)
    DeleteWorkspace(String),   // Delete empty workspace (returns EBUSY if non-empty)

    // Output operations
    SetOutputScale(String, f64),
    SetOutputTransform(String, u32),  // DRM transform: 0=normal, 1=90, 2=180, 3=270
    FocusOutput(String),              // Focus named output

    // Clipboard
    SetClipboard(String),
    SetPrimarySelection(String),

    // Notifications
    DismissNotification(u64),

    // Agent management
    RegisterAgent { metadata: serde_json::Value, pid: u32 },
    SetAgentStatus(AgentId, String),
    RevokeAgentCapability(AgentId, String),  // Revoke a named capability
    GrantAgentCapability(AgentId, String),   // Admin-only (IPC socket)

    // Compositor control (admin-only: IPC socket only, NOT writable via FUSE)
    ReloadConfig,

    // Batch execution (atomic, max 64 commands, no nesting)
    BatchCommands(Vec<DesktopCommand>),
}

/// Error type for FUSE command responses, maps to errno.
pub enum FuseError {
    NotFound,     // ENOENT - window/workspace/output doesn't exist
    InvalidValue, // EINVAL - bad format or out-of-range value
    AccessDenied, // EACCES - capability check failed
    RateLimited,  // EBUSY  - rate limit exceeded
    Timeout,      // EIO    - compositor didn't respond in time
}
```

### Events (compositor -> agents)

```rust
/// Events broadcast to agents via $XDG_RUNTIME_DIR/ai-os/events.sock.
/// Filtered per-agent based on capabilities before delivery.
/// JSON serialization uses snake_case: WindowOpened -> "window_opened".
#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum DesktopEvent {
    // Window events
    WindowOpened { id: WindowId, app_id: String, title: String },
    WindowClosed { id: WindowId },
    WindowFocused { id: WindowId },
    WindowTitleChanged { id: WindowId, title: String },
    WindowWorkspaceChanged { id: WindowId, from: String, to: String },
    WindowFullscreenChanged { id: WindowId, fullscreen: bool },
    WindowFloatingChanged { id: WindowId, floating: bool },
    WindowGeometryChanged { id: WindowId, geometry: Geometry },
    WindowUrgent { id: WindowId, urgent: bool },
    WindowOutputChanged { id: WindowId, from: String, to: String },

    // Terminal events (require terminal read capability)
    TerminalCwdChanged { id: WindowId, cwd: String },
    TerminalCommandChanged { id: WindowId, command: String },

    // Workspace events
    WorkspaceSwitched { from: String, to: String },
    WorkspaceCreated { name: String },
    WorkspaceDeleted { name: String },

    // Output events
    OutputConnected { name: String },
    OutputDisconnected { name: String },
    OutputScaleChanged { name: String, scale: f64 },
    OutputResolutionChanged { name: String, width: u32, height: u32 },
    OutputPositionChanged { name: String, x: i32, y: i32 },
    FocusedOutputChanged { from: Option<String>, to: String },

    // Clipboard events (require clipboard read capability to receive)
    ClipboardChanged,
    PrimarySelectionChanged,

    // Notification events
    NotificationReceived { id: u64, summary: String },
    NotificationDismissed { id: u64 },

    // Agent events
    AgentRegistered { id: AgentId },
    AgentDeregistered { id: AgentId },
    AgentStatusChanged { id: AgentId, status: String },
    AgentCapabilityGranted { id: AgentId, path: String },
    AgentCapabilityRevoked { id: AgentId, path: String },
    AllAgentCapabilitiesRevoked,  // Global kill switch activated

    // System events
    ConfigReloaded,
    EventsDropped { count: u64 },
}

/// Wire format envelope. Each event on the socket is serialized as:
/// `{"v":1,"seq":42,"type":"window_focused","id":42,"by":"agent-1"}`
/// The `DesktopEvent` is flattened into the envelope via `#[serde(flatten)]`.
/// `by` is present only for agent-initiated actions (FUSE writes / MCP calls).
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct EventEnvelope {
    pub v: u32,                     // Schema version (currently 1)
    pub seq: u64,                   // Per-agent monotonic sequence number
    #[serde(flatten)]
    pub event: DesktopEvent,        // Uses #[serde(tag = "type")] for flat representation
    #[serde(skip_serializing_if = "Option::is_none")]
    pub by: Option<AgentId>,        // Agent that triggered the action (if any)
}
```

Note: `seq` is per-agent, not global. Each agent receives its own monotonic
sequence starting at 1. This eliminates the information leak where gap
sizes between global sequence numbers could reveal how many unauthorized
events occurred (desktop activity patterns).

---

## Interface Contracts

How components communicate with each other.

### Compositor <-> Window Management (01 <-> 08)

In-process. The compositor owns a `Layout` struct. On Wayland events
(new toplevel, surface commit, configure ack), the compositor calls
Layout methods. On render, the compositor asks Layout for
`Vec<RenderElement>`.

```rust
// Compositor -> Layout (illustrative subset; one method per DesktopCommand
// variant and keybind action -- see DesktopCommand enum and binds config
// for the complete set of operations)
layout.add_window(window, rules);
layout.remove_window(window);
layout.focus_left();
layout.focus_right();
layout.focus_up();
layout.focus_down();
layout.focus_window_by_id(id);
layout.move_column_left();
layout.move_column_right();
layout.move_window_to_workspace(name);
layout.activate_workspace(name);
layout.maximize_column();
layout.set_fullscreen(window, bool);
layout.set_floating(window, bool);
layout.toggle_overview();
layout.focus_window_mru();  // Alt-Tab

// Layout -> Compositor (via return values)
let elements: Vec<OutputRenderElement> = layout.render_elements(output, renderer);
let focus: Option<&Window> = layout.focused_window();
```

### Compositor <-> FUSE Daemon (01 <-> 02)

In-process, `ArcSwap` + request-response channel.

```rust
// Shared state (compositor publishes, FUSE reads)
let desktop_state: Arc<ArcSwap<DesktopState>> = Arc::new(ArcSwap::new(Arc::new(state)));

// Compositor publishes updates:
desktop_state.store(Arc::new(new_state));

// FUSE reads (lock-free):
let snapshot: Guard<Arc<DesktopState>> = desktop_state.load();

// Commands with responses (FUSE sends, compositor processes):
// Uses the `oneshot` crate (0.1.13) -- purpose-built single-message channel.
// FUSE thread calls rx.recv_timeout(). No async runtime needed.
type CommandChannel = calloop::channel::Channel<(DesktopCommand, oneshot::Sender<Result<(), FuseError>>)>;
```

### FUSE Daemon <-> Security (02 <-> 03)

In-process. FUSE operations check capabilities before executing.

```rust
impl Filesystem for DesktopFs {
    fn read(&self, req: &Request, ino: INodeNo, ...) {
        let path = self.inode_to_path(ino);
        let agent = self.security.identify_agent(req.pid());
        if !self.security.check_read(&agent, &path) {
            reply.error(libc::EACCES);
            return;
        }
        // Capability is valid and not expired (checked on every operation)
        // ... serve the read from ArcSwap snapshot
    }
}
```

### Compositor <-> Config (01 <-> 05)

In-process. Config system provides a typed config struct. On reload,
a new struct is produced and broadcast to all subsystems.

```rust
// Config struct -- sub-schemas defined in ai-os-types
struct Config {
    input: InputConfig,
    outputs: Vec<OutputConfig>,
    layout: LayoutConfig,
    binds: Vec<Keybinding>,
    window_rules: Vec<WindowRule>,
    agents: AgentConfig,
    animations: AnimationConfig,
    workspaces: Vec<WorkspaceConfig>,
    a11y: AccessibilityConfig,
    gestures: GestureConfig,
    environment: HashMap<String, String>,
}

// Reload broadcast
let config_tx: calloop::channel::Sender<Arc<Config>>;
// Config is published via ArcSwap for non-blocking reads too
let config_state: Arc<ArcSwap<Config>> = ...;
```

### Compositor <-> Session (01 <-> 04)

In-process. Session reads state via `ArcSwap<DesktopState>` (same as FUSE,
non-blocking). Session restore produces hints for window matching.

```rust
// Save: read from ArcSwap, serialize to JSON
let state = desktop_state.load();
serde_json::to_writer(file, &*state)?;

// Restore: produce hints for the compositor to match
struct RestoreHint {
    app_id: String,
    title_pattern: Option<String>,
    restore_token: Option<String>,
    target_workspace: String,
    target_geometry: Geometry,
}
let hints: Vec<RestoreHint> = session::load_hints(state_file)?;
```

### AI Integration <-> FUSE (06 <-> 02)

MCP server is a thin wrapper that issues the same `DesktopCommand`s and reads
the same `ArcSwap<DesktopState>` snapshot. Agent registry is owned by 06
but exposed by 02 as part of `DesktopState`. Source of truth: the registry
in 06, with 02 reading it via the snapshot.

### External Tools <-> Compositor (09 <-> 01)

Via Wayland protocols. No custom IPC needed for ecosystem tools --
they use standard protocols (layer-shell, session-lock, data-control,
ext-image-copy-capture, etc.).

### IPC Control (ai-os-ctl <-> 01)

JSON-RPC over Unix socket at `$XDG_RUNTIME_DIR/ai-os/ctl.sock`. The IPC
server is implemented in the `ai-os-compositor` binary (inline, not a
separate crate). It is an event source on the compositor's calloop.

**Security:** The IPC socket is restricted via filesystem permissions
(mode `0600`) and runtime namespace exclusion (`ctl.sock` is not visible in
agent namespaces). Landlock path exclusions are defense-in-depth only.
Additionally, the compositor verifies `SO_PEERCRED`
on each connection and rejects PIDs belonging to registered agents (agents
must use FUSE, not IPC). This prevents agents from bypassing FUSE capability
checks via the unrestricted IPC socket.

```json
{"jsonrpc": "2.0", "method": "config.reload", "id": 1}
{"jsonrpc": "2.0", "method": "config.rollback", "params": {"generations": 1}, "id": 2}
{"jsonrpc": "2.0", "method": "config.validate", "id": 3}
{"jsonrpc": "2.0", "method": "agent.list", "id": 4}
{"jsonrpc": "2.0", "method": "agent.revoke", "params": {"agent_id": "a-1", "path": "/desktop/clipboard/*"}, "id": 5}
{"jsonrpc": "2.0", "method": "agent.grant", "params": {"agent_id": "a-1", "path": "/desktop/clipboard/*", "mode": "read"}, "id": 6}
{"jsonrpc": "2.0", "method": "agent.kill", "params": {"agent_id": "a-1"}, "id": 7}
{"jsonrpc": "2.0", "method": "layout.dump", "id": 8}
{"jsonrpc": "2.0", "method": "session.save", "id": 9}
{"jsonrpc": "2.0", "method": "session.restore", "params": {"file": "path"}, "id": 10}
```

### Agent <-> Filesystem (external <-> 02)

POSIX file I/O. The only interface agents need.

```bash
# List windows
ls /desktop/windows/

# Read window titles
cat /desktop/windows/*/title

# Focus a window
echo "true" > /desktop/windows/42/focused

# Move window to workspace
echo "dev" > /desktop/windows/42/workspace

# Stream events (Unix socket, outside FUSE mount)
socat - UNIX-CONNECT:$XDG_RUNTIME_DIR/ai-os/events.sock

# Check capabilities
cat /desktop/agents/self/capabilities

# Batch operation (atomic)
echo '[{"cmd":"focus_window","id":42}]' > /desktop/compositor/batch
```

---

## Accessibility

Accessibility is a first-class architectural concern, not an afterthought.

**Keyboard-only navigation:**
- All compositor features accessible via keybindings (no mouse-only actions)
- Overview mode navigable with arrow keys + Enter
- Window switcher (Alt-Tab) is keyboard-native
- Focus indicators visible on all focused elements

**Configuration options (in `a11y` config section):**
- `high-contrast`: boolean, increases border widths and color contrast
- `reduce-motion`: disables spring animations, uses instant transitions
- `dark-mode`: boolean, served via `org.freedesktop.appearance` portal
  Settings interface (color-scheme key)
- `font-scale`: multiplier for any compositor-rendered text (overlays, OSD)
- `focus-indicator`: configurable width and color for keyboard focus ring

**AT-SPI2 integration (v1.x):**
Plan for integration with the Linux accessibility bus so screen readers
(Orca) can query desktop state. The FUSE filesystem provides a unique
advantage: `/desktop/windows/*/title` is already machine-readable. Future
work: expose accessibility tree information per-window.

**Wayland a11y protocol:**
Monitor `ext-accessibility` protocol development. When available in Smithay,
implement support.

---

## NVIDIA & GPU Compatibility

The primary test target is an NVIDIA RTX 3090 with proprietary drivers.

**Minimum requirements:**
- NVIDIA driver >= 535 (GBM support, explicit sync)
- Kernel parameter: `nvidia-drm.modeset=1` (will be default in driver R575+)
- `wp-linux-drm-syncobj-v1` protocol: Required for tear-free rendering on
  NVIDIA. Eliminates flickering in Steam, Spotify, and games.

**Known issues and workarounds:**

| Issue                      | Workaround                                           |
| -------------------------- | ---------------------------------------------------- |
| Hardware cursor corruption | Software cursor fallback (auto-detected on NVIDIA)   |
| High VRAM usage            | NVIDIA application profile: `GLVidHeapReuseRatio=0`  |
| Flickering/frame pacing    | Explicit sync via drm-syncobj (requires driver 555+) |
| Multi-GPU (hybrid)         | Don't force `GBM_BACKEND`; let auto-detection work   |

**Compositor-side handling:**
- Detect NVIDIA GPU at startup via DRM device properties
- Auto-enable software cursor on NVIDIA (disable hardware cursor)
- Create NVIDIA application profile on first run (GLVidHeapReuseRatio fix)
- Log NVIDIA driver version at startup for diagnostics

**GPU testing matrix:**

| GPU      | Driver | Status           |
| -------- | ------ | ---------------- |
| NVIDIA   | 535+   | Primary target   |
| AMD      | Mesa   | Expected to work |
| Intel    | Mesa   | Expected to work |
| Software | None   | Headless/CI only |

---

## Dependency Graph and Build Order

### Crate Dependency Graph

```
ai-os-types          (Phase 0: shared types, deps: serde, serde_json)
  ^   ^   ^   ^
  |   |   |   |
ai-os-config     ai-os-security
  ^                   ^   ^
  |                   |   |
  ai-os-layout        |   +-- ai-os-ai
  (+ arc-swap)        |       (+ arc-swap, schemars)
                      |
  ai-os-fuse ---------+
  (+ fuser, arc-swap)

  ai-os-terminal     ai-os-session
                     (+ serde_json, rusqlite)

ai-os-compositor   (binary: depends on all above + smithay, calloop,
                    tracing, zbus. IPC server is inline.)
ai-os-ctl          (binary: depends on ai-os-types + serde_json)
```

Explicit crate dependencies:

| Crate            | Depends On                                                        |
| ---------------- | ----------------------------------------------------------------- |
| ai-os-types      | serde, serde_json                                                 |
| ai-os-config     | ai-os-types, knus, miette, glob, notify                           |
| ai-os-security   | ai-os-types, landlock, seccompiler                                |
| ai-os-layout     | ai-os-types, ai-os-config, arc-swap                               |
| ai-os-fuse       | ai-os-types, ai-os-security, fuser, arc-swap, serde_json, oneshot |
| ai-os-terminal   | ai-os-types                                                       |
| ai-os-ai         | ai-os-types, ai-os-security, arc-swap, serde_json, schemars       |
| ai-os-session    | ai-os-types, serde_json, rusqlite                                 |
| ai-os-compositor | all above + smithay, calloop, tracing, zbus, libc                 |
| ai-os-ctl        | ai-os-types, serde_json                                           |

Note: `ai-os-fuse` and `ai-os-ai` receive the mount path and other config
values from the compositor at initialization (passed in, not via a direct
`ai-os-config` dependency). `ai-os-layout` reads config via `ArcSwap<Config>`
for live reload (hence `arc-swap` dependency). The MCP protocol
implementation is custom JSON-RPC 2.0 (~200-300 lines using serde_json, no
external MCP crate). Input schemas generated via `schemars`. D-Bus monitoring
for notifications and StatusNotifierItem is via `zbus`, owned by
`ai-os-compositor`.

### Build Order

```
Phase 0: Shared Foundation
  ai-os-types         # All shared types, deps: serde + serde_json

Phase 1: Independent Libraries (parallel)
  ai-os-config        # KDL parsing, validation (no compositor dep)
  ai-os-security      # Capability checking, policy engine (no compositor dep)

Phase 2: Layout Engine
  ai-os-layout        # Scrolling tiling engine (library crate)

Phase 3: Minimal Compositor (M1a/M1b)
  ai-os-compositor    # Main binary, Smithay integration
                      # Initially only uses ai-os-types + ai-os-layout
                      # Other crates integrated incrementally per milestone

Phase 4: Agent Interface (M3)
  ai-os-fuse          # FUSE daemon (needs types + security)
  ai-os-terminal      # Shell awareness (needs types only)

Phase 5: AI Layer + Persistence (M4)
  ai-os-ai            # MCP server, agent registry
  ai-os-session       # State save/restore
  ai-os-ctl           # CLI control tool
```

Note: `ai-os-compositor` is the final binary and depends on all library
crates, but early milestones (M1a/M1b) only compile against Phase 0-2
crates. Phase 3-5 crates are integrated incrementally as milestones progress.
This is managed via Cargo feature flags (`fuse`, `mcp`, `terminal-integration`)
so the binary compiles at every phase.

### Milestone Targets

| Milestone                | Components                         | What Works                                                                                  |
| ------------------------ | ---------------------------------- | ------------------------------------------------------------------------------------------- |
| M1a: Window appears      | 01 (minimal), 08 (fullscreen only) | Compositor launches, single fullscreen window, hard-coded keybinds                          |
| M1b: Basic tiling        | 01, 08 (columns, no scroll)        | Columns, focus left/right, no animations                                                    |
| M2a: Functional WM       | 01, 05, 08                         | Keybindings, workspaces, config, animations                                                 |
| M2b: Daily-usable WM     | 01, 05, 08, 09                     | Layer-shell, XWayland, clipboard, screenshots, idle, NVIDIA working (no agent/FUSE support) |
| M3: Agent-aware          | 01, 02, 03, 05, 08, 09             | FUSE filesystem, agents can read/write state                                                |
| M4a: Session persistence | 04                                 | Save/restore layout across restarts                                                         |
| M4b: MCP server          | 06                                 | Structured agent interaction via MCP                                                        |
| M4c: Terminal awareness  | 07                                 | CWD, command detection for terminal windows                                                 |

M1a uses hard-coded keybinds (no config system yet) -- this is the earliest
smoke test, achievable in days. M2b is the Tier 1 MVP: a compositor that
can replace Sway/Hyprland/Niri. M3 is Tier 2: the differentiating AI agent
interface.

---

## Technology Stack

### Locked Decisions

| Choice             | Technology                        | Rationale                                                                                                                     |
| ------------------ | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Language           | Rust 2021                         | Memory safety, Smithay ecosystem, performance                                                                                 |
| Compositor library | Smithay 0.7.0 (crates.io)         | Pure Rust, production-proven (COSMIC, Niri). Pin to specific version; track upstream for updates.                             |
| Event loop         | calloop                           | Smithay's native event loop, composable                                                                                       |
| FUSE library       | fuser 0.17+                       | Pure Rust, FUSE 2+3. Note: 0.17 is recent (Feb 2026); monitor for stability. Filesystem trait uses `&self` (not `&mut self`). |
| State sharing      | arc-swap 1.7+                     | Lock-free single-writer-multiple-reader snapshots. Replaces `Arc<RwLock<T>>`.                                                 |
| Error reporting    | miette                            | Source-annotated diagnostics                                                                                                  |
| Rendering (GPU)    | GlowRenderer (OpenGL ES via glow) | Smithay-native, widely compatible                                                                                             |
| XWayland           | xwayland-satellite                | No X11 code in compositor                                                                                                     |
| IPC serialization  | serde + serde_json                | State files, events, MCP, IPC                                                                                                 |
| Security (fs)      | landlock crate                    | Official author, ABI auto-negotiation                                                                                         |
| Security (syscall) | seccompiler                       | Per-agent seccomp-BPF filters                                                                                                 |
| Logging            | tracing                           | Structured logging with RUST_LOG control, Tracy behind feature flag                                                           |
| D-Bus client       | zbus                              | Notification monitoring, StatusNotifierItem, portal integration                                                               |
| KDL parser         | knus 3.3.1                        | Maintained fork of knuffel. Derive macros for type-safe config parsing. KDL v1 (v2 backward-compat when upstream adds it).    |
| Oneshot channel    | oneshot 0.1.13                    | Purpose-built SPSC, no runtime needed. `recv_timeout()` for FUSE threads. Type-safe (sender consumed on send).                |
| MCP server         | Custom JSON-RPC 2.0               | 5 methods, ~200-300 lines. Avoids tokio dependency (rmcp requires it). serde_json + schemars for schemas.                     |
| GUI overlays       | pangocairo 0.21.x + raw OpenGL    | Niri's approach. Text layout via Pango, render to Cairo surface, upload as GL texture. No full GUI toolkit needed.            |
| Clipboard storage  | rusqlite 0.38 (bundled-sqlcipher) | Encrypted SQLite for clipboard history persistence. wl-clipboard-rs 0.9 for Wayland data-control protocol integration.        |
| Config includes    | glob 0.3 + notify 7.0             | Custom `source` directive with glob expansion. All included files watched via notify for live reload.                         |

### Resolved Decisions (formerly open questions)

All technology decisions are now finalized. See "Locked Decisions" table
above for the complete list with rationale. Key resolutions:

| Question                  | Decision                                               | Rationale                                                                     |
| ------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------- |
| KDL parser crate          | `knus` 3.3.1                                           | Maintained knuffel fork; derive macros; kdl-rs has no serde                   |
| GUI toolkit for overlays  | Pangocairo + raw OpenGL                                | Niri's approach; no full toolkit needed for simple overlay                    |
| MCP transport             | stdio + Unix socket (`mcp.sock`)                       | stdio primary; socket for reduced-mode external or compositor-managed broker   |
| MCP Rust crate            | Custom JSON-RPC (~200 lines)                           | rmcp requires tokio; MCP tools-only server is trivial                         |
| Clipboard history storage | rusqlite 0.38 (bundled-sqlcipher)                      | Encrypted at rest; wl-clipboard-rs for protocol integration                   |
| Session restore           | Heuristic app_id matching + optional xx-session-management-v1 | Heuristic primary (works for all apps); secondary path is experimental/bonus |
| Btrfs snapshots           | Deferred to agent layer                                | Compositor is wrong abstraction level for filesystem snapshots                |
| Config include mechanism  | Custom `source` directive with glob                    | `glob` 0.3 for expansion; `notify` 7.0 for watching includes                  |
| Oneshot channel           | `oneshot` 0.1.13 crate                                 | Purpose-built; no runtime; type-safe; recv_timeout for FUSE                   |
| Event socket access       | Runtime namespace allowlist + SO_PEERCRED              | Pathname sockets bypass Landlock path checks; namespace is the primary boundary |
| Audit log FUSE serving    | In-memory tail cache (last 64KB via ArcSwap)           | No disk I/O in FUSE handlers; preserves "everything is a file"                |
| Workspace deactivation    | Switch to previous workspace (MRU); EINVAL if only ws  | Matches ext-workspace-v1 semantics; consistent with Sway/Niri                 |

---

## Cross-Cutting Concerns

### Error Handling

| Boundary        | Policy                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| In-process      | `anyhow::Result` for application errors, `thiserror` for library types                                                                                                                                                                                                                                                                                                                                                        |
| FUSE errors     | Map to errno (ENOENT, EACCES, EINVAL, EBUSY, EIO). Never crash compositor. Each FUSE op wrapped in `catch_unwind`, returning `EIO` on panic. `catch_unwind` wraps the ENTIRE operation including capability checks, so a panic during security validation never results in an unchecked operation executing. Requires `panic = "unwind"` in `[profile.release]` (the default); `panic = "abort"` would bypass `catch_unwind`. |
| Config errors   | Initial load: fatal if no config found and no compiled-in default. Reload: fail gracefully, retain previous config, display notification.                                                                                                                                                                                                                                                                                     |
| GPU errors      | Attempt recovery (DRM device re-init). Fall back to software renderer if GPU reset fails. Log and continue if possible.                                                                                                                                                                                                                                                                                                       |
| FUSE mount fail | Non-fatal. Compositor logs warning and continues without agent filesystem. `agents.enable-fuse` config flag (default true) for environments where FUSE is unavailable.                                                                                                                                                                                                                                                        |

### Logging and Observability

Use the `tracing` crate with:
- `RUST_LOG` environment variable for level control
- Structured fields for machine-parseable logs
- Tracy integration behind feature flag for profiling
- Agent action audit log (separate from debug logging, stored outside agent paths)

### Testing Strategy

| Level       | Tools                                     | Coverage Target                                      |
| ----------- | ----------------------------------------- | ---------------------------------------------------- |
| Unit        | cargo test, proptest                      | Layout engine, config parsing, security policy       |
| Integration | Smithay headless backend + PixmanRenderer | Compositor + FUSE + security working together        |
| Visual      | Mock windows (Niri pattern)               | Animations, layout edge cases                        |
| Property    | proptest                                  | Layout invariants (randomized sequences)             |
| Fuzz        | cargo-fuzz                                | Config parsing, FUSE path handling (hard gate on M3) |
| CI          | Headless (no GPU needed for unit+layout)  | Unit + layout tests run on every commit              |

CI strategy: Unit tests and layout engine tests require no system dependencies.
Integration tests use Smithay's headless backend (no display server needed).
FUSE tests run in privileged containers or use a FUSE mock layer. Security
tests (Landlock, seccomp) are feature-gated and skipped when kernel features
are unavailable.

### Crate Structure

Single workspace, multiple crates:

```
ai-os/
  Cargo.toml                    # Workspace root
  crates/
    ai-os-types/                # Phase 0: shared types (WindowId, DesktopState, etc.)
    ai-os-compositor/           # Main binary + compositor core
    ai-os-layout/               # Window management engine
    ai-os-fuse/                 # FUSE daemon
    ai-os-security/             # Security policy engine
    ai-os-config/               # Configuration parsing
    ai-os-session/              # Session persistence
    ai-os-ai/                   # AI integration (MCP, agent registry)
    ai-os-terminal/             # Terminal integration
    ai-os-ctl/                  # CLI control tool (ai-os-ctl binary)
  config/
    default.kdl                 # Default configuration (compiled in as fallback)
  docs/                         # Architecture documentation
```

### Packaging & Distribution

**Binary layout:**
- `ai-os` -- main compositor binary
- `ai-os-fused` -- FUSE daemon sidecar process (default in full-scope profile)
- `ai-os-ctl` -- CLI control tool

**Desktop entry:** `ai-os.desktop` installed to `/usr/share/wayland-sessions/`
for display manager integration.

**Minimum system requirements:**
- Linux kernel >= 6.12 for full-scope security profile (Landlock V6 abstract
  socket + signal scoping). Kernels 5.13-6.11 run in reduced-security mode with
  explicit warnings. `FUSE` kernel module loaded.
- NVIDIA: driver >= 535, `nvidia-drm.modeset=1`
- AMD/Intel: Mesa (any recent version)

**Runtime dependencies:** libinput, libseat, mesa (or nvidia), fusermount3,
libgbm, libdrm, libEGL, xwayland-satellite (optional)

**Build dependencies:** Smithay system deps (libudev, libgbm, libdrm, libEGL,
libxkbcommon)

**Cargo features:**
- `xwayland` (default on) -- xwayland-satellite integration
- `mcp` (default on) -- MCP server for structured agent interaction
- `terminal-integration` (default on) -- shell awareness
- `fuse` (default on) -- FUSE agent filesystem (disable for FUSE-less environments)
- `tracy` (default off) -- Tracy profiling integration

**Supply chain security:**
- `cargo-audit` in CI (mandatory, blocks on known vulnerabilities)
- `cargo-deny` for license and duplicate crate checks
- Pin `fuser` and `seccompiler` versions; manually audit security-critical deps

---

## FUSE Filesystem Schema Versioning

The FUSE filesystem layout IS the API for agents. Versioning contract:

- `/desktop/api-version` returns the schema version (currently `"1"`)
- **Non-breaking changes** (new files, new event types): minor version bump
- **Breaking changes** (file removal, format changes): major version bump
- Files will never be removed in the same major version
- Agents should check `api-version` on startup

---

## Revision History

| Date       | Change                                                               |
| ---------- | -------------------------------------------------------------------- |
| 2026-02-17 | Initial architecture document                                        |
| 2026-02-17 | v2: Address 68 adversarial review findings. Major changes: ArcSwap   |
|            | concurrency model, wp-security-context-v1 for Wayland security,      |
|            | Unix socket event delivery, request-response DesktopCommand channel, |
|            | complete DesktopCommand/DesktopEvent enums, ai-os-types Phase 0      |
|            | crate, 13 missing Wayland protocols, NVIDIA compatibility,           |
|            | accessibility foundations, data format contract, MVP tiers,          |
|            | split milestones, crate dependency graph, daily-driver infra.        |
| 2026-02-17 | v3: Address ~65 issues from second adversarial review. Fixes:        |
|            | Landlock ABI versions (V4=6.7, V5=6.10, V6=6.12), seccomp            |
|            | mechanism (socket domain filtering not pointer deref), Smithay       |
|            | protocol status corrections (security-context/image-copy-capture     |
|            | ARE in Smithay), 11 missing Wayland protocols added (tearing,        |
|            | gamma, output-mgmt, screencopy, virtual input, etc.), unified        |
|            | path-based capability model, IPC socket security, batch              |
|            | constraints, event socket auth via SO_PEERCRED, pidfd agent          |
|            | monitoring, registration bootstrapping, HMAC policy integrity,       |
|            | Landlock filesystem exclusions, output hot-plug behavior,            |
|            | theming/IM/gaming ecosystem additions, overdamped spring fix,        |
|            | TerminalInfo type, event socket moved to XDG_RUNTIME_DIR.            |
| 2026-02-17 | v4: Resolve all open questions. KDL parser: knus 3.3.1 (not          |
|            | knuffel/kdl-rs). MCP: custom JSON-RPC (rmcp requires tokio).         |
|            | Oneshot: oneshot crate 0.1.13. Event socket: Landlock carve-out      |
|            | with PathBeneath code example. GUI overlays: Pangocairo + raw        |
|            | OpenGL. Clipboard: rusqlite 0.38 bundled-sqlcipher. Config: custom   |
|            | source directive with glob. Session: two-tier heuristic +            |
|            | xx-session-management-v1. Btrfs: deferred to agent layer. Audit      |
|            | log: in-memory 64KB tail cache via ArcSwap. ActivateWorkspace:       |
|            | false = switch to previous (MRU). Scrollback: inline requirements    |
|            | (opt-in, user confirmation, content redaction). License: GPL-3.0.    |
|            | All "Open Questions" replaced with "Resolved Decisions" table.       |
| 2026-02-17 | v5: Address ~45 issues from Round 4 adversarial review (5 agents).   |
|            | CRITICAL: Landlock events.sock model rewritten -- AccessFs::ReadFile |
|            | does NOT control connect() to pathname Unix sockets; replaced        |
|            | PathBeneath carve-out with application-level SO_PEERCRED security.   |
|            | Added EventEnvelope wrapper (v, seq, by fields). Per-agent seq       |
|            | numbers (eliminates activity leak). Renamed FuseCommand to           |
|            | DesktopCommand. 8 protocols added (xdg-dialog, alpha-modifier,       |
|            | single-pixel-buffer, keyboard-shortcuts-inhibit, ext-data-control,   |
|            | drm-lease, toplevel-icon, foreign-toplevel-image-capture-source).    |
|            | ext-transient-seat status: Done -> Not started. Smithay status       |
|            | clarification for wlr-* protocols (raw bindings, not high-level).    |
|            | Terminal events added. Output/window migration events added.         |
|            | Scrollback in FUSE layout. Workspace output FUSE file. Resolution    |
|            | data format. Registration limits (64 agents, 4KB metadata, rate).    |
|            | SIGHUP rate limiting. Agent lifecycle ownership clarified (06/03).   |
|            | Layout API expanded. Dependency graph fixed (ai-os-ai edge). Batch   |
|            | error semantics unified. Config type location fixed. Dark-mode       |
|            | config key added. Output mirroring documented. Milestone M2b         |
|            | clarified (no agent support). Night light in ecosystem tools.        |
|            | Notification D-Bus soft dependency noted. source/include fix.        |
| 2026-02-17 | v5b: ext-image-copy-capture/ext-image-capture-source status          |
|            | corrected to "Git master" (added Feb 2026, not in 0.7.0 release).    |
|            | wl_seat v9 confirmed correct. Cursor config section added. Tablet    |
|            | map-to-output added. Power key binding added. panic=unwind           |
|            | requirement noted for catch_unwind safety. close_range() fd          |
|            | hygiene for agent children. Batch TOCTOU eliminated (single          |
|            | event loop tick).                                                    |
| 2026-02-17 | v6: Address Round 5 adversarial review. Fixed: serde(tag="type")     |
|            | on DesktopEvent, fuser INodeNo type, pangocairo 0.21.x. Added:       |
|            | ResizeWindow, MoveFloatingWindow, MoveWindowToOutput, FocusOutput,   |
|            | MoveColumn*, MaximizeColumn, MoveWindowUp/Down, ToggleOverview,      |
|            | CreateWorkspace, DeleteWorkspace, SetOutputTransform,                |
|            | GrantAgentCapability, SetColumnWidth, FocusedOutputChanged event.    |
|            | Systemd session lifecycle (import-environment, ai-os-session.target, |
|            | graphical-session.target binding). Portal conf (ai-os.portal file).  |
|            | GlobalShortcuts portal added. Output transform in config/FUSE/types. |
|            | PID starttime verification for recycling mitigation. Scrollback      |
|            | serving mechanism documented (on-demand, not in DesktopState).       |
|            | ai-os-types dep corrected: serde + serde_json. Default keybinds:     |
|            | screenshot, lock, resize, move-to-output, focus-output, floating.    |
|            | Per-device input config. Logind sleep inhibitor with before-sleep    |
|            | command. NVIDIA suspend/resume and direct-scanout toggle. Socket     |
|            | paths in agent capabilities response (XDG_RUNTIME_DIR stripped).     |
|            | Lid switch external-monitor awareness.                               |
| 2026-02-17 | v7: Full-scope hardening alignment. Replaced contradictory socket     |
|            | isolation claims with runtime-namespace allowlisting as primary.      |
|            | Clarified Landlock V6 as required for full abstract-socket/signal     |
|            | isolation. Updated policy HMAC model to persistent root key +         |
|            | derived in-memory session key. Removed OSC-via-title assumption from  |
|            | terminal model; shell IPC primary, /proc fallback, title heuristic    |
|            | only. Reworded xx-session-management-v1 as experimental secondary.    |
|            | Added portal backend runtime fallback (luminous -> wlr). Updated      |
|            | packaging to split `ai-os-fused` sidecar for full-scope reliability.  |
