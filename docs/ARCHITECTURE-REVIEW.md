# ARCHITECTURE.md Adversarial Review

**Date:** 2026-02-17
**Reviewers:** 5 adversarial agents (technical feasibility, interface contracts, security, daily-driver readiness, dependency/scope)
**Raw findings:** 172 issues (44 Critical, 59 High, 48 Medium, 21 Low)
**After deduplication:** 68 unique issues (17 Critical, 22 High, 20 Medium, 9 Low)

---

## How to Read This Document

Issues are grouped by **theme** rather than by reviewer. Each issue has:
- **ID**: `T01`, `T02`, etc. for cross-referencing
- **Severity**: Critical (blocks implementation) / High (causes pain early) / Medium (address before M3) / Low (documentation gap)
- **Section**: Where in ARCHITECTURE.md
- **Fix**: Concrete recommendation

**Assessment: Not ready for implementation until Critical issues are resolved.**
The architecture has strong high-level design instincts but contains factual errors about dependency APIs, an unsound concurrency model, fundamental security bypass paths, missing daily-driver protocols, and no shared types crate. These must be fixed before writing code.

---

## Theme 1: Concurrency Model is Unsound

### T01. `Arc<RwLock<DesktopState>>` must be replaced with `ArcSwap` [CRITICAL]

**Section:** Lines 228-234, 684-716
**Found by:** Technical feasibility, Interface contracts

`std::sync::RwLock` has no writer fairness guarantee on Linux. A steady stream of FUSE reader threads (agents polling files) can starve the compositor's write lock -- stalling the rendering event loop and causing dropped frames. Even `parking_lot::RwLock` introduces latency spikes when the write lock is acquired.

If DesktopState is truly "a read-optimized snapshot," the correct primitive is `arc_swap::ArcSwap<DesktopState>`. The compositor atomically publishes a new `Arc<DesktopState>`; FUSE threads call `load()` for zero-contention reads. No locks, no starvation, true snapshot consistency.

This also fixes the `readdir` consistency problem: a FUSE thread grabs a snapshot at operation start and works against it for the entire operation, avoiding mid-iteration state changes.

**Fix:** Replace `Arc<RwLock<DesktopState>>` with `arc_swap::ArcSwap<DesktopState>`. Document that FUSE threads may serve data one frame behind (acceptable for <16ms frame times).

### T02. `HashMap<WindowId, WindowInfo>` breaks FUSE `readdir` [CRITICAL]

**Section:** Line 689
**Found by:** Interface contracts

`HashMap` has no stable iteration order. FUSE `readdir` must return entries with stable offsets so the kernel can resume after partial reads. If the HashMap rehashes between `readdir` calls (any insert/delete triggering resize), offsets become invalid -- causing skipped or duplicated entries in `ls /desktop/windows/`.

**Fix:** Use `BTreeMap<WindowId, WindowInfo>` or `IndexMap<WindowId, WindowInfo>` for stable iteration order.

### T03. In-process FUSE thread panic kills the compositor [CRITICAL]

**Section:** Lines 228-234
**Found by:** Technical feasibility

If a FUSE thread panics (bad inode lookup, unexpected None), it either poisons the RwLock (cascading failure) or leaves the compositor degraded. With fuser 0.17's multi-threaded model, N threads can independently panic. `std::panic::catch_unwind` is not mentioned.

**Fix:** Use `ArcSwap` (eliminates poisoning). Wrap each FUSE operation handler in `std::panic::catch_unwind`, returning `EIO` on panic. Document the panic isolation strategy.

### T04. Streaming `/desktop/events` deadlocks the FUSE thread pool [CRITICAL]

**Section:** Lines 237-247
**Found by:** Technical feasibility

Each agent doing `tail -f /desktop/events` blocks a FUSE worker thread permanently. With `n_threads=4` and 5 agents streaming events, all threads are consumed -- no threads left for file reads. FUSE operations are blocking; long-running reads consume the finite thread pool.

**Fix:** Either (a) implement events as a Unix domain socket instead of a FUSE file, (b) use FUSE `poll()` with non-blocking reads, or (c) set `n_threads` high and reserve a pool for non-streaming operations. Option (a) is recommended -- it avoids FUSE thread exhaustion entirely.

### T05. `FuseCommand` has no response channel -- errors silently lost [CRITICAL]

**Section:** Lines 234-236, 698-705
**Found by:** Interface contracts

`calloop::channel::Channel` is fire-and-forget. When an agent writes `"true"` to `/desktop/windows/99999/focused` and window 99999 doesn't exist, POSIX `write()` must return an error synchronously. There is no mechanism for the compositor to report errors back to the FUSE thread.

**Fix:** Use `(FuseCommand, oneshot::Sender<Result<(), FuseError>>)`. The FUSE thread sends the command and blocks on the oneshot receiver. The compositor processes the command and sends back `Ok(())` or an error mapped to errno (`ENOENT`, `EINVAL`, `EACCES`). Add a timeout to prevent deadlock.

---

## Theme 2: Security Model Has Fundamental Bypass Paths

### T06. Agent identity is unresolved -- the entire capability system is unimplementable [CRITICAL]

**Section:** Lines 276-294, Open Questions line 852
**Found by:** Interface contracts, Security

Agent identity is listed as an "open question" but the security model depends on `identify_agent(req.uid(), req.pid())`. PID-based identity is trivially forgeable: PIDs are recycled, forks inherit PID namespace position, and all same-user processes have equal access. Without resolved identity, the capability system cannot function.

**Fix:** Resolve now, in this document. Minimum viable: PID-based identity from `req.pid()` for v1, with the compositor tracking agent PIDs from spawn time. Layer cryptographic tokens for v2. The FUSE request already carries PID -- use it, but document its limitations.

### T07. Wayland protocols bypass the entire capability model [CRITICAL]

**Section:** Lines 94-157, 623-653
**Found by:** Security

The capability model only governs FUSE access. But the compositor implements `wlr-data-control` (clipboard for any Wayland client), `ForeignToplevelListState` (window list), and `wlr-screencopy` (screenshot any output). A malicious agent that spawns a headless Wayland client bypasses all FUSE security by using these protocols directly.

This is the **systemic security flaw**: the architecture assumes agents interact exclusively through FUSE, but exposes at least 5 parallel access channels (FUSE, Wayland, MCP, D-Bus, Unix sockets) with only FUSE being capability-checked.

**Fix:** Implement per-client capability checks at the Wayland protocol level. Consider `wp-security-context-v1` for sandboxed clients. When a client binds `wlr-data-control`, check clipboard capabilities. This is how Wayland security was intended to work -- compositors are the policy enforcement point.

### T08. AF_UNIX allows access to D-Bus, SSH agent, keyring, Wayland socket [CRITICAL]

**Section:** Lines 303-308
**Found by:** Security

Seccomp allows `AF_UNIX` sockets, meaning sandboxed agents can reach: the Wayland socket (see T07), D-Bus session bus (keyring/secrets, notifications), PipeWire/PulseAudio, SSH agent, GPG agent. The seccomp filter blocks network sockets but leaves the entire local service landscape accessible.

**Fix:** Restrict AF_UNIX to specific socket paths via Landlock filesystem restrictions. Strip `$DBUS_SESSION_BUS_ADDRESS`, `$SSH_AUTH_SOCK`, `$WAYLAND_DISPLAY`, `$PULSE_SERVER` from agent environments. The agent's mount namespace should not contain sockets for unauthorized services.

### T09. Config reload is a privilege escalation path [CRITICAL]

**Section:** Lines 216, 374-400, 449-459
**Found by:** Security

The config file at `~/.config/ai-os/config.kdl` is writable by the user. The agent configuration section defines `default-capabilities`. An agent can: (1) modify the config file to grant itself full capabilities, (2) write to `/desktop/compositor/config-reload`, (3) compositor re-reads config and applies elevated capabilities.

**Fix:** (a) Agent capabilities should be stored in a compositor-managed database, not the user-editable config. (b) `/desktop/compositor/config-reload` should not be writable by agents. (c) Capability changes via config reload require interactive user confirmation.

### T10. Mount namespace isolation contradicts in-process FUSE [HIGH]

**Section:** Lines 265-269, 227-232
**Found by:** Interface contracts, Security, Dependency/scope

The doc claims per-agent mount namespaces provide "filtered views" of `/desktop/`. But FUSE runs as a thread pool inside the compositor -- you cannot serve different mount namespace views from a single FUSE mount. These are architecturally incompatible.

**Fix:** Choose one approach. Recommended for v1: single FUSE mount with PID-based filtering in the FUSE daemon. Mount namespaces used only to restrict agent access to the host filesystem, not to filter the FUSE view.

### T11. Event stream leaks all desktop activity to all agents [HIGH]

**Section:** Lines 237-247, 513
**Found by:** Security

If all agents can read `/desktop/events`, every agent sees every window title change, app opened/closed, workspace switch. Window titles contain email subjects, document names, URLs, chat participants. A "weather widget" agent could build a complete behavioral profile.

**Fix:** Event streams must be filtered per-agent based on capabilities. An agent that can only read workspace state should only see workspace events. Add a minimal event stream (`/desktop/events/workspace-only`) for structural notifications.

### T12. Terminal scrollback exposes credentials [HIGH]

**Section:** Lines 521-548
**Found by:** Security

Rate-limiting and truncation are insufficient. Scrollback contains API keys, password prompts, SSH session content, `env` dumps. An agent polling every second accumulates everything over a work day.

**Fix:** (a) Scrollback opt-in per-window AND per-agent (double consent). (b) Content redaction for API keys/passwords (regex-based). (c) Provide only structured terminal data (CWD, running command, exit code) by default; raw scrollback requires elevated capability with user interaction to grant.

---

## Theme 3: Interface Contracts Are Incomplete

### T13. `FuseCommand` enum is ~40% complete [CRITICAL]

**Section:** Lines 698-705
**Found by:** Interface contracts

The filesystem layout exposes writable files with no corresponding command: `/desktop/windows/{id}/fullscreen` (no `SetWindowFullscreen`), `/desktop/outputs/{name}/scale` (no `SetOutputScale`), `/desktop/notifications/{id}/dismiss` (no `DismissNotification`). Plus missing operations: move window between workspaces, resize window, set opacity, minimize.

**Fix:** Enumerate every RW and W file in the filesystem layout. Each maps to exactly one `FuseCommand` variant. Create a table: `FUSE path -> FuseCommand -> Layout method called`.

### T14. `DesktopEvent` enum is missing critical events [HIGH]

**Section:** Lines 708-716
**Found by:** Interface contracts

Missing: `WindowMoved`, `WindowResized`, `WindowFullscreened`, `WindowFloatingChanged`, `WorkspaceCreated`/`Deleted`, `OutputResolutionChanged`, `ScaleChanged`, `ClipboardChanged`, `ConfigReloaded`, `AgentRegistered`/`Deregistered`. Without these, agents must poll the filesystem to detect changes, defeating the event stream's purpose.

**Fix:** Rule: "if a file in the FUSE filesystem can change value, there must be an event for that change." Enumerate every state change and add corresponding event variants.

### T15. `clipboard: Option<String>` is fundamentally inadequate [HIGH]

**Section:** Line 693, lines 198-199
**Found by:** Interface contracts

Real clipboards contain images, rich text, URIs, multiple MIME types simultaneously. The Wayland clipboard protocol is inherently multi-MIME. `Option<String>` would break normal copy-paste between GUI apps.

**Fix:** `DesktopState.clipboard` should not contain clipboard data. The real clipboard lives in Wayland's `DataDeviceState`. FUSE exposes only `text/plain` via `/desktop/clipboard/clipboard`. Add `/desktop/clipboard/mime-types` (R) listing available types.

### T16. No data format specification for file contents [HIGH]

**Section:** Lines 176-225
**Found by:** Interface contracts

No spec for: trailing newline on read? (`"true\n"` vs `"true"`). Case sensitivity for booleans? Geometry as int or float? `stat()` return actual size or 0? Write parsing (trim whitespace from `echo`?). Write-only file permissions.

**Fix:** Add "Data Format Contract" section: (a) No trailing newline on read; strip trailing whitespace on write. (b) Booleans: read `"true"`/`"false"` lowercase; accept `"1"`/`"0"` on write. (c) Geometry: signed i32. (d) `stat()` returns 0 for all virtual files. (e) Write-only files mode `0200`, read-only `0444`.

### T17. Agent registration protocol is hand-waved [HIGH]

**Section:** Lines 206-209, 484-489
**Found by:** Interface contracts

"Reads `/desktop/agents/register`" -- what does that mean? How is agent ID assigned? Cleanup on crash? Heartbeat? Is `/desktop/agents/self` a proc-like symlink? MCP registration is an entirely separate flow.

**Fix:** Define the full registration state machine. Recommended: agent writes metadata to `/desktop/agents/register`, read returns assigned ID + default capabilities as JSON. `/desktop/agents/self` symlink resolved by PID. Deregistration on process exit (compositor monitors PID).

### T18. Session <-> Compositor interface contract is missing [HIGH]

**Section:** Lines 315-372, 656-757
**Found by:** Interface contracts

No contract between session persistence and compositor. How does session read state to save? How does restore work when windows don't exist yet at startup? Auto-save locking behavior?

**Fix:** Add "Compositor <-> Session" interface contract. Session reads via same snapshot mechanism as FUSE. Restore produces `Vec<RestoreHint>` matched against newly connecting clients.

### T19. AI Integration <-> FUSE layering is ambiguous [HIGH]

**Section:** Lines 476-519
**Found by:** Interface contracts, Security

Does MCP bypass FUSE? If so, two code paths for every operation, and MCP may skip security checks. Agent registry lives in AI layer but exposed by FUSE -- who is source of truth?

**Fix:** MCP is a thin wrapper that issues the same `FuseCommand`s and reads the same `DesktopState` snapshot. Same security checkpoint for both paths.

---

## Theme 4: Dependency & Project Structure Gaps

### T20. Missing shared types crate (`ai-os-types`) [CRITICAL]

**Section:** Lines 886-903
**Found by:** Dependency/scope

`DesktopState`, `WindowId`, `FuseCommand`, `DesktopEvent`, `AgentCapabilities` are used across all crates but have no declared home. If they live in `ai-os-compositor`, the FUSE crate depends on compositor types. `ai-os-ipc` is listed but gets 8 words of description and isn't in the build phases.

**Fix:** Add `ai-os-types` as Phase 0 crate owning all shared domain types. Mandate `#[derive(Serialize, Deserialize, Clone, Debug)]` from day one (session persistence needs serde on everything).

### T21. No explicit crate dependency graph [CRITICAL]

**Section:** Lines 886-904
**Found by:** Dependency/scope

Nine crates listed but the crate-level dependency DAG is never drawn. Cargo doesn't care about "subsystems" -- it cares about which crate's `Cargo.toml` lists which other crates. Without this, the first person writing `Cargo.toml` files reverse-engineers it from prose.

**Fix:** Add a "Crate Dependency Graph" section with explicit DAG. For each crate, list direct dependencies. This is the single most important structural artifact for a multi-crate workspace.

### T22. M1 milestone requires the hardest subsystem [CRITICAL]

**Section:** Lines 816-818
**Found by:** Dependency/scope

M1 ("basic tiling") requires the scrolling layout engine -- the most complex, highest-risk subsystem. Niri's layout took years. M1 should be achievable in weeks, not months.

**Fix:** Split M1: M1a (compositor launches, single fullscreen window, input works) and M1b (basic tiling: columns, focus left/right, no animations, no scrolling). Earlier smoke test, isolated layout risk.

### T23. Single-developer feasibility not acknowledged [HIGH]

**Section:** Entire document
**Found by:** Dependency/scope

9 subsystems requiring deep Rust/systems expertise. Realistic estimate: 12-20 months full-time. The architecture reads as if a team builds this. No MVP subset identified.

**Fix:** Add "Minimum Viable Product" section. Core: 01-compositor, 08-layout (basic), 05-config, 09-ecosystem (basic). Everything else (FUSE, security, AI, terminal, session) additive. Tier the subsystems: Tier 1 (usable compositor), Tier 2 (agent support), Tier 3 (nice-to-have).

### T24. Layout engine is the critical path risk [HIGH]

**Section:** Lines 550-621
**Found by:** Dependency/scope

The scrolling tiling model is the most novel and complex piece. Core invariants (lines 584-588) sound simple but create cascading complexity. Combined with animations, multi-output, overview mode -- could consume more time than all others combined.

**Fix:** Acknowledge as critical path. Plan a stripped-down initial layout (single column, no scrolling, no animations) as the starting point. Reference specific Niri source files.

### T25. No config schema contract pattern [HIGH]

**Section:** Lines 374-474
**Found by:** Dependency/scope

Each subsystem needs its own config types but where they live creates circular dependency problems. No pattern established for how config schemas are registered and validated.

**Fix:** Define the pattern: each subsystem exports `XxxConfig` type in `ai-os-types`. `ai-os-config` parses KDL into these types. Document before any subsystem doc is written.

### T26. No headless/CI testing strategy [HIGH]

**Section:** Lines 876-882
**Found by:** Dependency/scope

Compositor integration tests need a display server. FUSE tests need `fusermount3` and `/dev/fuse`. Security tests need specific kernel features. Most CI runners provide none of these.

**Fix:** Unit tests for layout/config/security (no system deps). Integration tests via Smithay's headless backend + PixmanRenderer. FUSE tests in privileged containers or via mock layer. Security tests feature-gated.

### T27. No IPC protocol for `ai-os-ctl` [HIGH]

**Section:** Lines 150, 398-399
**Found by:** Dependency/scope

`ai-os-ctl` mentioned once but doesn't appear in the crate list. No IPC protocol defined. Human operators need this for debugging and scripting.

**Fix:** Define IPC protocol (JSON-RPC over Unix socket, like swaymsg). Add `ai-os-ctl` to crate list.

---

## Theme 5: Deprecated/Wrong Dependencies

### T28. `knuffel` crate is deprecated [CRITICAL]

**Section:** Line 835
**Found by:** Technical feasibility

`knuffel` only supports KDL 1.x and will not be updated for KDL 2.0. Listed as deprecated by its own maintainer.

**Fix:** Replace with `kdl-rs` (the `kdl` crate, version 6.x, maintained by KDL spec authors, supports v1 and v2). Note: different API design than knuffel's derive macros.

### T29. `wlr-screencopy` is deprecated [CRITICAL]

**Section:** Lines 638-639, 648-650
**Found by:** Technical feasibility

Being replaced by `ext-image-copy-capture-v1` + `ext-image-capture-source-v1`. Tools are already migrating. Building a new compositor on the deprecated protocol is wrong.

**Fix:** Replace with `ext-image-copy-capture-v1` + `ext-image-capture-source-v1` in both protocol table and ecosystem tools.

### T30. `SelectionState` type name is wrong [MEDIUM]

**Section:** Line 108
**Found by:** Technical feasibility

Smithay uses `DataDeviceState` and `PrimarySelectionState`, not `SelectionState`.

**Fix:** Replace with correct Smithay type names.

### T31. `fuse_lowlevel_notify_inval_inode()` is misnamed and has deadlock risk [HIGH]

**Section:** Lines 249-250
**Found by:** Technical feasibility

The function name is the C API. In fuser 0.17, the Rust API is `Session::notifier()` returning a `Notifier` with `inval_inode()`. More critically, `inval_inode` has a well-documented deadlock when called while a FUSE operation holds kernel page locks on the same inode.

**Fix:** Use correct Rust API name. Document the deadlock risk. Design invalidation on a dedicated thread. Consider whether invalidation is even necessary given `/desktop/events` exists.

### T32. Smithay "0.7+" doesn't exist as stable semver [HIGH]

**Section:** Line 832
**Found by:** Technical feasibility, Dependency/scope

Smithay doesn't make stable releases. Both Niri and COSMIC pin to specific git commits. "0.7+" implies you can `cargo add smithay@0.7` -- you cannot.

**Fix:** Document that Smithay will be pinned to a specific git revision. Add strategy for tracking upstream. Note that Niri uses a vendored dependencies archive.

### T33. `fuser` 0.17 is brand-new (3 days old at doc time) [HIGH]

**Section:** Line 834
**Found by:** Technical feasibility

The `Config::n_threads` API has zero production track record. The `&self` change in the Filesystem trait is a breaking change from 0.16's `&mut self`.

**Fix:** Acknowledge that fuser 0.17 is bleeding-edge. Add fallback plan for multi-threaded API bugs.

### T34. io_uring for FUSE -- fuser doesn't support it [MEDIUM]

**Section:** Referenced in technology choices
**Found by:** Technical feasibility

Linux 6.14+ has FUSE-over-io_uring but `fuser` doesn't support it. Notifications and interrupts still require `/dev/fuse`. No Rust crate with io_uring FUSE support matches the architecture.

**Fix:** If mentioned as future optimization, clearly state fuser doesn't support it. Remove from near-term planning.

---

## Theme 6: Missing Wayland Protocols (Daily-Driver Blockers)

### T35. No pointer constraints -- games are broken [CRITICAL]

**Section:** Protocol table (missing)
**Found by:** Daily-driver

`wp-pointer-constraints-v1` and `wp-relative-pointer-v1` are absent. Without them, FPS games, Wine/Proton, and any app needing cursor lock has broken mouse input.

**Fix:** Add both to protocol table as Required priority. Non-negotiable for daily-driver.

### T36. No text-input/IME -- CJK languages broken [HIGH]

**Section:** Missing entirely
**Found by:** Daily-driver

No `wp-text-input-v3` or `wp-input-method-v2`. Users typing Chinese, Japanese, Korean cannot use this compositor.

**Fix:** Add both to protocol table. Integration with IBus/Fcitx5.

### T37. No idle-inhibit -- screen locks during video [HIGH]

**Section:** Missing
**Found by:** Daily-driver

`wp-idle-inhibit-v1` not listed. Video players, presentations, and video calls cause screen lock.

**Fix:** Add to protocol table as Required.

### T38. No xdg-activation -- focus transfer broken [HIGH]

**Section:** Missing
**Found by:** Daily-driver

`xdg-activation-v1` not listed. Clicking a link in terminal won't focus browser. Apps launching other apps can't transfer focus.

**Fix:** Add to protocol table as Required.

### T39. Screencopy/screenshot protocol missing from table [HIGH]

**Section:** Protocol table
**Found by:** Daily-driver

Screenshots, recording, and screen sharing need a capture protocol. Neither `wlr-screencopy` nor `ext-image-copy-capture-v1` appears in the protocol table itself.

**Fix:** Add `ext-image-copy-capture-v1` to protocol table as Required (see T29).

### T40. Missing XKB full configuration [MEDIUM]

**Section:** Lines 403-474 (config)
**Found by:** Daily-driver

Config only shows `layout "us"` but not `variant`, `options`, `model`, or compose key. International keyboard users can't type accented characters.

**Fix:** Full XKB configuration: layout, variant, model, options (e.g., `compose:ralt`).

---

## Theme 7: Daily-Driver Infrastructure Gaps

### T41. No accessibility architecture [CRITICAL]

**Section:** Missing entirely
**Found by:** Daily-driver

Zero mention of screen readers, high contrast, keyboard-only navigation, font scaling, or assistive technology. The word "accessibility" does not appear.

**Fix:** Add a11y section. Plan for AT-SPI2 integration, keyboard-only navigation in overview mode, high contrast/reduced motion config options. The FUSE layer is a unique a11y opportunity.

### T42. No NVIDIA-specific handling [CRITICAL]

**Section:** Lines 113-117
**Found by:** Daily-driver

The target machine has an RTX 3090. NVIDIA + Wayland requires: GBM (driver 495+), `nvidia-drm.modeset=1`, explicit sync via `wp-linux-drm-syncobj-v1`, software cursor fallback, specific env vars. None addressed.

**Fix:** Add NVIDIA compatibility section. Minimum driver version. `wp-linux-drm-syncobj-v1` in protocol table. Hardware cursor fallback. GPU testing matrix (AMD, Intel, NVIDIA).

### T43. Compositor crash recovery undefined [HIGH]

**Section:** Lines 859-864
**Found by:** Daily-driver

"Panics caught at top level and logged before clean shutdown" = crash loses all windows. No restart-and-reattach. No watchdog process.

**Fix:** Define crash behavior. At minimum: auto-save state every N seconds (already in session at 60s) + auto-restore on next launch. Consider a watchdog.

### T44. No audio/media architecture [HIGH]

**Section:** Missing entirely
**Found by:** Daily-driver

No mention of PipeWire, media key handling (play/pause/volume), per-window volume, or OSD for volume/brightness changes.

**Fix:** Media key handling in keybind system. OSD for volume/brightness. Acknowledge PipeWire integration path.

### T45. No polkit agent [HIGH]

**Section:** Missing entirely
**Found by:** Daily-driver

Without a polkit authentication agent, no privileged GUI operations work (software updates, disk management, network config requiring root).

**Fix:** Document that a polkit agent must be started (e.g., `polkit-gnome-authentication-agent-1`). Add to autostart requirements.

### T46. No system tray / StatusNotifierItem [HIGH]

**Section:** Missing from protocol table
**Found by:** Daily-driver

Many apps require system tray: nm-applet, blueman, Dropbox, Nextcloud, Steam, 1Password, Slack. Without it, background app status is invisible.

**Fix:** Either built-in StatusNotifierItem/Host support or explicit delegation to waybar. Ensure D-Bus interfaces available.

### T47. Flatpak portal list incomplete [HIGH]

**Section:** Lines 623-653
**Found by:** Daily-driver

Only Screenshot, ScreenCast, FileChooser, Settings listed. Missing: OpenURI, Notification, Background, Inhibit, Secret, RemoteDesktop, DynamicLauncher. Flatpak apps have degraded functionality.

**Fix:** Complete portal inventory. Most handled by `xdg-desktop-portal-gtk` running alongside the compositor-specific portal.

### T48. No Alt-Tab / MRU window switcher [HIGH]

**Section:** Lines 550-621
**Found by:** Daily-driver

Spatial navigation (Mod+h/l/j/k) exists but no MRU-ordered window switcher. Alt-Tab is the most used shortcut across every DE.

**Fix:** Add MRU-ordered window switcher (layer-shell based). Alt-Tab keybind in default config.

### T49. XDG environment variables not set [HIGH]

**Section:** Missing
**Found by:** Daily-driver

No mention of `XDG_CURRENT_DESKTOP`, `XDG_SESSION_TYPE=wayland`, autostart directory processing. Portal selection and app behavior depends on these.

**Fix:** Set `XDG_CURRENT_DESKTOP=ai-os` (or compatible value), `XDG_SESSION_TYPE=wayland`. Process autostart dirs.

### T50. Power management absent [HIGH]

**Section:** Missing (swayidle mentioned in ecosystem)
**Found by:** Daily-driver

No lid close behavior, DPMS, idle inhibit integration, suspend/hibernate, systemd-logind.

**Fix:** Add `ext-idle-notify-v1` to protocol table. Idle inhibit via `wp-idle-inhibit-v1` (T37). Lid switch handling. systemd-logind integration.

### T51. Touchpad gestures underspecified [HIGH]

**Section:** Lines 403-474
**Found by:** Daily-driver

Config shows touchpad settings but no gesture configuration. No 3-finger swipe for workspace switching, no pinch to zoom.

**Fix:** Gesture configuration section. Gesture-to-action mapping.

### T52. Electron app compatibility not addressed [HIGH]

**Section:** Missing
**Found by:** Daily-driver

VS Code, Discord, Slack, Spotify, Obsidian are all Electron. They require `--ozone-platform=wayland` and have specific CSD, clipboard, IME quirks.

**Fix:** Testing plan against major Electron apps. Window rules for common quirks. Document `ELECTRON_OZONE_PLATFORM_HINT`.

### T53. Fractional scaling implementation details missing [MEDIUM]

**Section:** Protocol table (wp-fractional-scale listed)
**Found by:** Daily-driver

Protocol listed but no discussion of rendering strategy. Mixed-DPI multi-monitor not addressed. XWayland scaling unclear.

**Fix:** Document rendering strategy: `wp-fractional-scale` negotiation, ceiling integer render + downsample vs. viewporter.

### T54. Dialog/popup positioning in scrolling layout [MEDIUM]

**Section:** Lines 550-621
**Found by:** Daily-driver

If parent window is partially off-screen in scroll strip, where does its modal dialog appear? File choosers, context menus, tooltips?

**Fix:** Define popup positioning rules. `xdg_positioner` handles basics but edge cases need compositor logic.

### T55. Notification system integration unclear [MEDIUM]

**Section:** Lines 200-205
**Found by:** Interface contracts, Daily-driver

FUSE exposes `/desktop/notifications/` but compositor doesn't implement a notification daemon. If mako handles it, how do notifications reach FUSE? No bridge described.

**Fix:** Either compositor implements `org.freedesktop.Notifications` D-Bus interface, or define the bridge between mako and FUSE. Include lifecycle (appear, timeout, dismiss, replace).

### T56. Drag-and-drop in scrolling layout [MEDIUM]

**Section:** Not discussed
**Found by:** Daily-driver

How does a user drag a file from a file manager to a window that's off-screen in the scroll strip? Does dragging to the edge auto-scroll?

**Fix:** Define drag-and-drop behavior including edge scrolling during drag.

---

## Theme 8: Remaining Gaps

### T57. Batch operations have no atomicity [HIGH]

**Section:** Lines 509-512
**Found by:** Interface contracts

An agent rearranging a workspace performs multiple sequential writes. Other agents observe intermediate states. "Advisory file locks" are mentioned but advisory = cooperative = no security value for untrusted agents. "Compositor serializes writes" -- globally? Severe bottleneck.

**Fix:** Define batch/transaction mechanism: write JSON command list to `/desktop/compositor/batch` for atomic execution. Remove advisory lock claims. Clarify serialization scope.

### T58. Config reload side effects unspecified [HIGH]

**Section:** Lines 389-399, 738-757
**Found by:** Interface contracts

What happens to existing windows on layout config change? Do they reflow? Are keybindings replaced atomically? Are window rules retroactive? Who diffs old vs. new config?

**Fix:** Document per-subsystem reload behavior. Each subsystem implements `fn apply_config_diff(old: &Config, new: &Config)`.

### T59. `WindowId` type undefined [MEDIUM]

**Section:** Lines 689, 699-716
**Found by:** Interface contracts, Dependency/scope

Is it `u32`? `u64`? Can it be recycled? The FUSE filesystem uses `{id}` in paths -- decimal representation?

**Fix:** Define `struct WindowId(u64)`, monotonically increasing, never recycled during session. FUSE uses decimal string.

### T60. `WindowInfo`, `WorkspaceInfo`, `OutputInfo` undefined [MEDIUM]

**Section:** Lines 689-695
**Found by:** Dependency/scope

Used in `DesktopState` but fields never listed. These are the core data model. AI agent value proposition depends on rich enough data.

**Fix:** Define all three structs with fields in the architecture doc.

### T61. Rate limiting underspecified [MEDIUM]

**Section:** Line 293
**Found by:** Interface contracts, Security

What counts as an "op"? Per-operation-type or aggregate? `readdir` = 1 op or N? What happens when hit (EAGAIN? block?)? `u32` max is ~4 billion.

**Fix:** Define precisely: (a) "operation" = one FUSE syscall, (b) sliding window not per-second bucket, (c) return `EBUSY` when exceeded, (d) separate read vs. write limits.

### T62. Seccomp vs. agent network access contradiction [MEDIUM]

**Section:** Lines 289, 303-308
**Found by:** Daily-driver, Interface contracts

`NetworkAccess::Full` exists as a capability variant but seccomp blocks ALL network syscalls. No explanation of how `Full` interacts with seccomp rules.

**Fix:** Document: seccomp applied per-agent process. `None` = full network block. `UnixOnly` = AF_UNIX only. `Full` = no network seccomp filters.

### T63. Btrfs snapshot dependency is fragile [MEDIUM]

**Section:** Lines 365-369
**Found by:** Interface contracts, Technical feasibility, Security

Hard dependency on Btrfs for a feature described as integral. Most desktops use ext4. No fallback specified.

**Fix:** Separate "state save/restore" (any filesystem) from "Btrfs snapshot rollback" (optional enhancement behind feature flag).

### T64. xwayland-satellite has significant limitations [MEDIUM]

**Section:** Lines 644, 839
**Found by:** Technical feasibility

Known issues: drag-and-drop between Wayland/X11 broken, clipboard sync issues, fractional scaling rounded up, popup handling broken for many apps, Java app workarounds needed.

**Fix:** Add "Known Limitations" subsection. List what does/doesn't work. Document which X11 apps are problematic.

### T65. FUSE filesystem schema versioning absent [LOW]

**Section:** Lines 170-216
**Found by:** Interface contracts, Dependency/scope

The FUSE layout IS the API. No version number, no compatibility promise, no `/desktop/api-version`.

**Fix:** Add `/desktop/api-version` (R). Document compatibility contract: files may be added (non-breaking), never removed in same major version.

### T66. calloop event source priority undiscussed [LOW]

**Section:** Lines 143-152
**Found by:** Interface contracts

Nine event sources registered but processing priority affects responsiveness.

**Fix:** Document priority: DRM > input > Wayland clients > timers > FUSE commands > IPC > signals.

### T67. Audit log is tamper-able [LOW]

**Section:** Lines 272, 867-871
**Found by:** Security

"Append-only" but it's a regular file writable by the same user. Agent can truncate it. No tamper detection.

**Fix:** Store audit log outside agent-accessible paths. Consider cryptographic log chaining.

### T68. First-run experience undefined [LOW]

**Section:** Missing
**Found by:** Daily-driver

New user launches compositor, sees empty screen, knows zero keybindings for a novel paradigm.

**Fix:** Default config with sane keybindings. Keybinding help overlay or `ai-os-ctl binds` command.

---

## Summary: Priority Action Items

### Before Writing Any Code (resolve in ARCHITECTURE.md v2)

1. **T01** Replace `Arc<RwLock>` with `ArcSwap` in the design
2. **T20** Define `ai-os-types` crate as Phase 0 with all shared types
3. **T21** Draw the explicit crate dependency graph
4. **T06** Resolve agent identity (PID-based for v1, tokens for v2)
5. **T07** Address Wayland protocol bypass (per-client capability checks)
6. **T05** Add request-response channel for FuseCommand
7. **T13** Complete the FuseCommand enum to match filesystem layout
8. **T22** Split M1 milestone (fullscreen first, tiling second)
9. **T28** Replace `knuffel` with `kdl-rs`
10. **T29** Replace `wlr-screencopy` with `ext-image-copy-capture-v1`
11. **T35** Add missing Required protocols (pointer-constraints, relative-pointer, idle-inhibit, xdg-activation, text-input)

### Before M1 Milestone

12. **T42** NVIDIA-specific handling (target machine has RTX 3090)
13. **T23** Define MVP tiers (what's strictly needed for a usable compositor)
14. **T32** Pin Smithay to a specific git revision
15. **T04** Redesign event stream (Unix socket instead of FUSE file)
16. **T02** Use `BTreeMap` or `IndexMap` instead of `HashMap`
17. **T25** Establish config schema pattern

### Before M3 Milestone (Agent-Aware)

18. **T08** Restrict AF_UNIX socket access for sandboxed agents
19. **T09** Separate agent capabilities from user-editable config
20. **T10** Clarify mount namespace vs. PID-based filtering
21. **T11** Implement per-agent event filtering
22. **T12** Design safe terminal scrollback access

### Good Patterns Worth Keeping

- "One value per file" sysfs convention for FUSE (lines 218-225)
- Four core layout invariants (lines 584-588) -- directly testable via property tests
- Defense-in-depth security layers (lines 264-272) -- sound strategy despite per-layer gaps
- Typed interface contracts with Rust code (lines 656-784)
- Phased build order with explicit dependency chains (lines 791-812)
- Clipboard history in encrypted SQLite (line 332)
- Config generation with rollback (lines 396-399)
