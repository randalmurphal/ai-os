# 01-compositor: Implementation Guide

This document provides implementation-level detail for the Smithay-based Wayland
compositor core. It takes the architectural decisions from `ARCHITECTURE.md` and
translates them into concrete Rust module structures, initialization sequences,
trait implementations, and coding patterns.

**Reference implementations studied:** Smithay's Anvil (reference compositor),
Niri (production scrolling-tiling compositor).

---

## Module Structure

```
crates/ai-os-compositor/
  Cargo.toml
  src/
    main.rs               # CLI parsing, logging init, event loop creation, backend selection
    lib.rs                # Re-exports all modules
    state.rs              # State + AiOs structs (the two-level state pattern)
    backend/
      mod.rs              # Backend enum (Tty, Winit, Headless) + dispatch methods
      tty.rs              # DRM/KMS/udev/libinput production backend (~2000-3000 lines)
      winit.rs            # Nested Wayland/X11 development backend (~300 lines)
      headless.rs         # Headless backend for integration tests
    handlers/
      mod.rs              # delegate_*! macros + simple handler impls
      compositor.rs       # CompositorHandler (commit, surface mapping)
      xdg_shell.rs        # XdgShellHandler (new toplevel, configure, popup)
      layer_shell.rs      # WlrLayerShellHandler (panels, overlays)
    input/
      mod.rs              # process_input_event() dispatch + keybind matching
      keybinds.rs         # Keybind table, action dispatch to layout/commands
      gestures.rs         # Gesture -> action mapping (3-finger swipe, etc.)
    render/
      mod.rs              # render_elements! enum, per-output render function
      elements.rs         # Custom render elements (focus ring, border, overlay)
      damage.rs           # Damage tracking helpers
    ipc.rs                # JSON-RPC over Unix socket (ctl.sock, inline ~400 lines)
    cursor.rs             # Cursor theme loading, software cursor fallback
    protocols/
      mod.rs              # Custom protocol implementations
      screencopy.rs       # wlr-screencopy (raw bindings)
      gamma_control.rs    # wlr-gamma-control (raw bindings)
      output_mgmt.rs      # wlr-output-management (raw bindings)
      output_power.rs     # wlr-output-power-management (raw bindings)
      virtual_pointer.rs  # wlr-virtual-pointer (raw bindings)
      ext_workspace.rs    # ext-workspace (custom)
    signals.rs            # SIGHUP handler, SIGTERM cleanup
    systemd.rs            # import-environment, session target, portal conf
```

Estimated total: ~8,000-12,000 lines for the compositor binary crate. The
layout engine, FUSE daemon, security engine, and config parser are separate
crates (see `ai-os-layout`, `ai-os-fuse`, `ai-os-security`, `ai-os-config`).

---

## State Struct Design

Following Niri's two-level pattern. The outer `State` is the calloop event loop
data type. It wraps `Backend` (an enum) and `AiOs` (all compositor state).
This split enables independent borrows of backend and compositor state.

```rust
// src/state.rs

/// Calloop event loop data type.
pub struct State {
    pub backend: Backend,
    pub ai_os: AiOs,
}

/// All compositor state except the backend.
pub struct AiOs {
    // ── Core infrastructure ──────────────────────────────────────────
    pub event_loop: LoopHandle<'static, State>,
    pub stop_signal: LoopSignal,
    pub display_handle: DisplayHandle,
    pub socket_name: OsString,
    pub clock: Clock<Monotonic>,

    // ── Config (live-reloadable via ArcSwap) ─────────────────────────
    pub config: Arc<ArcSwap<Config>>,     // Config from ai-os-config crate

    // ── Layout engine (from ai-os-layout crate) ──────────────────────
    pub layout: Layout,

    // ── Desktop state snapshot (published to FUSE via ArcSwap) ───────
    pub desktop_state: Arc<ArcSwap<DesktopState>>,

    // ── FUSE command channel (receives writes from FUSE threads) ─────
    // Registered as a calloop source; FUSE sends (DesktopCommand, oneshot::Sender)
    pub fuse_command_tx: calloop::channel::Sender<(DesktopCommand, oneshot::Sender<Result<(), FuseError>>)>,

    // ── Smithay protocol states (30+) ────────────────────────────────
    pub compositor_state: CompositorState,
    pub xdg_shell_state: XdgShellState,
    pub xdg_decoration_state: XdgDecorationState,
    pub layer_shell_state: WlrLayerShellState,
    pub session_lock_state: SessionLockManagerState,
    pub shm_state: ShmState,
    pub dmabuf_state: DmabufState,
    pub seat_state: SeatState<State>,
    pub data_device_state: DataDeviceState,
    pub primary_selection_state: PrimarySelectionState,
    pub output_manager_state: OutputManagerState,
    pub fractional_scale_state: FractionalScaleManagerState,
    pub idle_notifier_state: IdleNotifierState<State>,
    pub idle_inhibit_state: IdleInhibitManagerState,
    pub presentation_state: PresentationState,
    pub pointer_constraints_state: PointerConstraintsState,
    pub xdg_activation_state: XdgActivationState,
    pub viewporter_state: ViewporterState,
    pub security_context_state: SecurityContextState,
    pub keyboard_shortcuts_inhibit_state: KeyboardShortcutsInhibitState,
    pub text_input_state: TextInputManagerState,
    pub input_method_state: InputMethodManagerState,
    pub single_pixel_buffer_state: SinglePixelBufferState,
    pub alpha_modifier_state: AlphaModifierState,
    pub xdg_dialog_state: XdgDialogState,
    pub cursor_shape_state: CursorShapeManagerState,
    pub tearing_control_state: TearingControlState,
    pub drm_syncobj_state: DrmSyncobjState,
    pub image_capture_source_state: ImageCaptureSourceState,
    pub output_capture_source_state: OutputCaptureSourceState,
    pub image_copy_capture_state: ImageCopyCaptureState,
    pub foreign_toplevel_state: ForeignToplevelListState,
    pub fifo_state: FifoManagerState,
    pub commit_timing_state: CommitTimingManagerState,
    pub content_type_state: ContentTypeState,
    pub xdg_foreign_state: XdgForeignState,

    // ── Input ────────────────────────────────────────────────────────
    pub seat: Seat<State>,
    pub pointer: PointerHandle<State>,
    pub suppressed_keys: HashSet<u32>,
    pub cursor_manager: CursorManager,

    // ── Output tracking ──────────────────────────────────────────────
    pub outputs: Vec<Output>,
    pub output_state: HashMap<Output, OutputState>,

    // ── Window tracking ──────────────────────────────────────────────
    pub unmapped_windows: HashMap<WlSurface, UnmappedWindow>,
    pub popups: PopupManager,

    // ── Agent registry (from ai-os-ai crate, Phase 5) ────────────────
    // pub agent_registry: AgentRegistry,  // Added at M3

    // ── Session persistence (from ai-os-session crate, Phase 5) ──────
    // pub session: SessionManager,  // Added at M4a

    // ── Event broadcast (for events.sock consumers) ──────────────────
    pub event_broadcast_tx: calloop::channel::Sender<EventEnvelope>,
}
```

### Per-Output State

```rust
/// State tracked per output (display/monitor).
pub struct OutputState {
    pub frame_clock: FrameClock,
    pub redraw_state: RedrawState,
    pub damage_tracker: OutputDamageTracker,  // For winit; DrmCompositor has built-in
}

/// Output rendering lifecycle state machine.
pub enum RedrawState {
    /// No render requested.
    Idle,
    /// Render requested, will happen on next opportunity.
    Queued,
    /// Frame submitted, waiting for VBlank before next render.
    WaitingForVBlank { redraw_needed: bool },
    /// Waiting for estimated VBlank time (timer-based).
    WaitingForEstimatedVBlank(RegistrationToken),
}
```

---

## Backend Abstraction

Use an enum, not a trait (following Niri). Each backend variant holds its own
renderer, DRM state, etc.

```rust
// src/backend/mod.rs

pub enum Backend {
    Tty(Tty),
    Winit(Winit),
    Headless(Headless),
}

impl Backend {
    pub fn seat_name(&self) -> String { ... }
    pub fn render(&mut self, ai_os: &mut AiOs, output: &Output) -> RenderResult { ... }
    pub fn with_renderer<T>(&mut self, f: impl FnOnce(&mut GlesRenderer) -> T) -> Option<T> { ... }
    pub fn change_vt(&mut self, vt: i32) { ... }

    // Convenience accessors (panic on wrong variant)
    pub fn tty(&mut self) -> &mut Tty { ... }
    pub fn winit(&mut self) -> &mut Winit { ... }
}
```

### Backend Selection (startup)

```rust
// src/main.rs

let backend = if std::env::var("WAYLAND_DISPLAY").is_ok()
    || std::env::var("DISPLAY").is_ok()
{
    // Nested mode (development)
    Backend::Winit(Winit::new(&event_loop, &config)?)
} else if headless_flag {
    Backend::Headless(Headless::new())
} else {
    // Real TTY session (production)
    Backend::Tty(Tty::new(&event_loop, &config)?)
};
```

### Tty Backend Internals

```rust
// src/backend/tty.rs

pub struct Tty {
    pub session: LibSeatSession,
    pub gpus: GpuManager<GbmGlesBackend<GlesRenderer, DrmDeviceFd>>,
    pub primary_gpu: DrmNode,
    pub devices: HashMap<DrmNode, Device>,
}

pub struct Device {
    pub drm_output_manager: DrmOutputManager<
        GbmAllocator<DrmDeviceFd>,
        GbmFramebufferExporter<DrmDeviceFd>,
        Option<OutputPresentationFeedback>,
        DrmDeviceFd,
    >,
    pub surfaces: HashMap<crtc::Handle, Surface>,
    pub gbm_device: GbmDevice<DrmDeviceFd>,
    pub render_node: DrmNode,
}

pub struct Surface {
    pub drm_output: DrmOutput<
        GbmAllocator<DrmDeviceFd>,
        GbmFramebufferExporter<DrmDeviceFd>,
        Option<OutputPresentationFeedback>,
        DrmDeviceFd,
    >,
    pub output: Output,
}

// Multi-GPU renderer type alias
pub type TtyRenderer<'r> = MultiRenderer<
    'r, 'r,
    GbmGlesBackend<GlesRenderer, DrmDeviceFd>,
    GbmGlesBackend<GlesRenderer, DrmDeviceFd>,
>;
```

---

## Initialization Sequence

Step-by-step startup for the TTY backend (production path):

```
1. Parse CLI args (clap)
2. Initialize tracing subscriber (RUST_LOG)
3. Create calloop EventLoop<State>
4. Create Wayland Display<State>
5. Load config (ai-os-config crate, KDL parsing)
   - ~/.config/ai-os/config.kdl -> /etc/ai-os/config.kdl -> compiled default
6. Open libseat session (LibSeatSession::new())
7. Discover primary GPU (udev::primary_gpu() or DRM_DEVICE env)
8. Create GpuManager (multi-GPU aware renderer factory)
9. Create UdevBackend for device hotplug
10. Create Libinput context + LibinputInputBackend
11. Initialize all Smithay protocol states
    - CompositorState::new_v6::<State>(&dh)
    - XdgShellState::new_with_capabilities::<State>(&dh, [Fullscreen, Maximize])
    - ShmState::new::<State>(&dh, extra_formats)
    - ... (30+ protocol states)
12. Create Seat + add keyboard + add pointer
    - XKB config from config file
13. Enumerate initial devices (udev_backend.device_list())
    - For each DRM device: open fd, create DRM device, GBM device, allocator,
      DrmOutputManager, enumerate connectors, initialize outputs
14. Create Wayland listening socket (ListeningSocketSource)
15. Register all calloop event sources (see next section)
16. Set session environment variables
    - systemctl --user import-environment WAYLAND_DISPLAY XDG_CURRENT_DESKTOP
    - dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP
17. Start session target
    - systemctl --user start ai-os-session.target
18. Mount FUSE filesystem (if feature enabled, Phase 4)
19. Start MCP server (if feature enabled, Phase 5)
20. Enter main event loop
```

---

## Event Loop Sources

All sources registered via `event_loop.handle().insert_source()`:

### Source 1: Wayland Display (client dispatch)

```rust
handle.insert_source(
    Generic::new(display, Interest::READ, Mode::Level),
    |_, display, state| {
        unsafe { display.get_mut().dispatch_clients(state).unwrap(); }
        Ok(PostAction::Continue)
    },
)?;
```

### Source 2: Wayland Listening Socket (new clients)

```rust
let listening_socket = ListeningSocketSource::new_auto()?;
let socket_name = listening_socket.socket_name().to_os_string();
handle.insert_source(listening_socket, |client_stream, _, state| {
    state.ai_os.display_handle
        .insert_client(client_stream, Arc::new(ClientState::default()))
        .ok();
})?;
```

### Source 3: Session Notifier (VT switch, suspend/resume)

```rust
handle.insert_source(session_notifier, |event, _, state| match event {
    SessionEvent::PauseSession => {
        // Suspend libinput, pause DRM devices
    }
    SessionEvent::ActivateSession => {
        // Resume libinput, activate DRM devices, re-render all outputs
    }
})?;
```

### Source 4: Libinput (input events)

```rust
handle.insert_source(libinput_backend, |event, _, state| {
    state.process_input_event(event);
})?;
```

### Source 5: UdevBackend (GPU hotplug)

```rust
handle.insert_source(udev_backend, |event, _, state| match event {
    UdevEvent::Added { device_id, path } => state.device_added(device_id, &path),
    UdevEvent::Changed { device_id } => state.device_changed(device_id),
    UdevEvent::Removed { device_id } => state.device_removed(device_id),
})?;
```

### Source 6: DRM VBlank (per-device, registered dynamically)

```rust
// Registered in device_added() for each DRM device
handle.insert_source(drm_notifier, move |event, metadata, state| {
    match event {
        DrmEvent::VBlank(crtc) => state.frame_finish(node, crtc, metadata),
        DrmEvent::Error(error) => tracing::error!("DRM error: {:?}", error),
    }
})?;
```

### Source 7: FUSE Command Channel (Phase 4)

```rust
let (fuse_tx, fuse_rx) = calloop::channel::channel::<(DesktopCommand, oneshot::Sender<Result<(), FuseError>>)>();
handle.insert_source(fuse_rx, |event, _, state| {
    if let calloop::channel::Event::Msg((command, reply)) = event {
        let result = state.ai_os.execute_command(command);
        let _ = reply.send(result);
    }
})?;
```

### Source 8: Config File Watcher

```rust
// Following Niri: watcher thread sends parsed config via calloop channel
let (config_tx, config_rx) = calloop::channel::sync_channel::<Result<Config, ()>>(1);
handle.insert_source(config_rx, |event, _, state| {
    if let calloop::channel::Event::Msg(config_result) = event {
        state.reload_config(config_result);
    }
})?;
```

### Source 9: SIGHUP Signal Handler

```rust
handle.insert_source(
    Signals::new(&[Signal::SIGHUP, Signal::SIGTERM, Signal::SIGINT])?,
    |event, _, state| match event.signal() {
        Signal::SIGHUP => state.trigger_config_reload(),
        Signal::SIGTERM | Signal::SIGINT => state.ai_os.stop_signal.stop(),
        _ => {}
    },
)?;
```

### Source 10: IPC Socket (ctl.sock)

```rust
let ipc_listener = std::os::unix::net::UnixListener::bind(ctl_sock_path)?;
ipc_listener.set_nonblocking(true)?;
handle.insert_source(
    Generic::new(ipc_listener, Interest::READ, Mode::Level),
    |_, listener, state| {
        if let Ok((stream, _)) = unsafe { listener.get_ref().accept() } {
            state.handle_ipc_connection(stream);
        }
        Ok(PostAction::Continue)
    },
)?;
```

### Main Loop

```rust
// src/main.rs
event_loop.run(None, &mut state, |state| {
    state.refresh_and_flush();
})?;
```

```rust
// Called after each batch of events
impl State {
    fn refresh_and_flush(&mut self) {
        // 1. Refresh layout (update window geometry, popups, focus)
        self.ai_os.layout.refresh();

        // 2. Advance animations
        self.ai_os.advance_animations();

        // 3. Publish DesktopState snapshot (for FUSE consumers)
        self.ai_os.publish_desktop_state();

        // 4. Render queued outputs
        self.ai_os.redraw_queued_outputs(&mut self.backend);

        // 5. Flush Wayland client messages
        self.ai_os.display_handle.flush_clients().unwrap();
    }
}
```

---

## Smithay Protocol Handler Implementations

Each handler trait is implemented on `State`. Delegate macros wire Smithay's
dispatch system to call the right handler methods.

### Required Handlers (v1.0)

| Handler Trait             | Key Methods                                  | State Field                     |
| ------------------------- | -------------------------------------------- | ------------------------------- |
| `CompositorHandler`       | `commit()`, `client_compositor_state()`      | `compositor_state`              |
| `BufferHandler`           | `buffer_destroyed()`                         | (supertrait of several)         |
| `ShmHandler`              | `shm_state()`                                | `shm_state`                     |
| `SeatHandler`             | `seat_state()`, `cursor_image()`             | `seat_state`                    |
| `XdgShellHandler`         | `new_toplevel()`, `toplevel_destroyed()`     | `xdg_shell_state`               |
| `WlrLayerShellHandler`    | `new_layer_surface()`, `shell_state()`       | `layer_shell_state`             |
| `DataDeviceHandler`       | `data_device_state()`, `action_choice()`     | `data_device_state`             |
| `SelectionHandler`        | `new_selection()`, `send_selection()`         | (supertrait of DataDevice)      |
| `DmabufHandler`           | `dmabuf_state()`, `dmabuf_imported()`        | `dmabuf_state`                  |
| `SessionLockHandler`      | `lock()`, `unlock()`                         | `session_lock_state`            |
| `SecurityContextHandler`  | `context_created()`                          | `security_context_state`        |
| `XdgDecorationHandler`    | `new_decoration()`, `request_mode()`         | `xdg_decoration_state`          |

### Delegate Macros (complete list for v1.0)

```rust
// src/handlers/mod.rs
delegate_compositor!(State);
delegate_shm!(State);
delegate_seat!(State);
delegate_data_device!(State);
delegate_primary_selection!(State);
delegate_output!(State);
delegate_dmabuf!(State);
delegate_xdg_shell!(State);
delegate_xdg_decoration!(State);
delegate_layer_shell!(State);
delegate_presentation!(State);
delegate_fractional_scale!(State);
delegate_viewporter!(State);
delegate_relative_pointer!(State);
delegate_pointer_constraints!(State);
delegate_pointer_gestures!(State);
delegate_xdg_activation!(State);
delegate_idle_notify!(State);
delegate_idle_inhibit!(State);
delegate_session_lock!(State);
delegate_security_context!(State);
delegate_text_input_manager!(State);
delegate_input_method_manager!(State);
delegate_keyboard_shortcuts_inhibit!(State);
delegate_virtual_keyboard_manager!(State);
delegate_single_pixel_buffer!(State);
delegate_alpha_modifier!(State);
delegate_xdg_dialog!(State);
delegate_cursor_shape!(State);
delegate_tearing_control!(State);
delegate_drm_syncobj!(State);
delegate_content_type!(State);
delegate_xdg_foreign!(State);
delegate_image_capture_source!(State);
delegate_output_capture_source!(State);
delegate_image_copy_capture!(State);
delegate_foreign_toplevel!(State);
delegate_fifo!(State);
delegate_commit_timing!(State);
delegate_data_control!(State);
```

### CompositorHandler Implementation (key handler)

```rust
// src/handlers/compositor.rs
impl CompositorHandler for State {
    fn compositor_state(&mut self) -> &mut CompositorState {
        &mut self.ai_os.compositor_state
    }

    fn client_compositor_state<'a>(&self, client: &'a Client) -> &'a CompositorClientState {
        client.get_data::<ClientState>().unwrap().compositor_state()
    }

    fn commit(&mut self, surface: &WlSurface) {
        // 1. Handle xdg-shell surface commits (configure ack, initial map)
        // 2. Handle layer-shell surface commits
        // 3. Handle popup commits
        // 4. Ensure buffer import (early import for DMA-BUF)
        // 5. If surface is newly mapped -> add to layout
        // 6. If surface geometry changed -> notify layout
        // 7. Queue output redraw for affected outputs
    }
}
```

### XdgShellHandler Implementation

```rust
// src/handlers/xdg_shell.rs
impl XdgShellHandler for State {
    fn xdg_shell_state(&mut self) -> &mut XdgShellState {
        &mut self.ai_os.xdg_shell_state
    }

    fn new_toplevel(&mut self, surface: ToplevelSurface) {
        // 1. Apply window rules (from config) -> column width, workspace, etc.
        // 2. Send initial configure (size from layout engine)
        // 3. Store in unmapped_windows until first commit with buffer
    }

    fn toplevel_destroyed(&mut self, surface: ToplevelSurface) {
        // 1. Remove from layout
        // 2. Emit WindowClosed event
        // 3. Queue redraw for affected output
    }

    fn new_popup(&mut self, surface: PopupSurface, positioner: PositionerState) {
        // 1. Apply xdg_positioner constraints (flip, slide, resize)
        // 2. Auto-scroll if parent is partially off-screen
    }

    fn grab(&mut self, surface: PopupSurface, seat: WlSeat, serial: Serial) {
        // Popup grab handling
    }
}
```

---

## Rendering Pipeline

### Render Element Enum

```rust
// src/render/mod.rs
use smithay::backend::renderer::element::render_elements;

render_elements! {
    OutputRenderElements<R> where R: ImportAll + ImportMem;
    // Window surfaces (from xdg-shell toplevel + subsurfaces)
    Window = WaylandSurfaceRenderElement<R>,
    // Layer-shell surfaces (panels, overlays, backgrounds)
    LayerSurface = WaylandSurfaceRenderElement<R>,
    // Focus ring / border
    FocusRing = SolidColorRenderElement,
    // Cursor
    Cursor = MemoryRenderBufferRenderElement<R>,
    // Status overlay (Pangocairo rendered texture)
    Overlay = TextureRenderElement<R::TextureId>,
    // Solid color background
    Background = SolidColorRenderElement,
}
```

### Per-Output Rendering

```rust
impl AiOs {
    /// Collect render elements for one output in z-order (front-to-back).
    pub fn render_elements<R: ImportAll + ImportMem>(
        &self,
        renderer: &mut R,
        output: &Output,
    ) -> Vec<OutputRenderElements<R>> {
        let mut elements = Vec::new();

        // 1. Cursor (topmost)
        if let Some(cursor_elem) = self.render_cursor(renderer, output) {
            elements.push(cursor_elem);
        }

        // 2. Session lock surface (if locked, skip everything below)
        if self.is_locked() {
            elements.extend(self.render_lock_surface(renderer, output));
            return elements;
        }

        // 3. Status overlay (if visible, toggle via Mod+Super+a)
        if self.overlay_visible {
            elements.extend(self.render_overlay(renderer, output));
        }

        // 4. Layer shell: Overlay layer
        elements.extend(self.render_layer(renderer, output, Layer::Overlay));

        // 5. Layer shell: Top layer (waybar, etc.)
        elements.extend(self.render_layer(renderer, output, Layer::Top));

        // 6. Tiling windows from layout engine (with focus rings)
        elements.extend(self.layout.render_elements(renderer, output));

        // 7. Layer shell: Bottom layer
        elements.extend(self.render_layer(renderer, output, Layer::Bottom));

        // 8. Layer shell: Background layer (swaybg)
        elements.extend(self.render_layer(renderer, output, Layer::Background));

        // 9. Fallback solid color background
        elements.push(OutputRenderElements::Background(
            SolidColorRenderElement::new(
                /* id, geometry, color, kind */
            ),
        ));

        elements
    }
}
```

### Frame Submission (TTY backend)

```rust
impl State {
    fn render_output(&mut self, node: DrmNode, crtc: crtc::Handle) {
        let device = self.backend.tty().devices.get_mut(&node).unwrap();
        let surface = device.surfaces.get_mut(&crtc).unwrap();

        // Get multi-GPU renderer
        let mut renderer = self.backend.tty().gpus.single_renderer(&node).unwrap();

        // Collect render elements
        let elements = self.ai_os.render_elements(&mut renderer, &surface.output);

        // DrmOutput handles damage tracking + hardware plane assignment
        let result = surface.drm_output.render_frame(
            &mut renderer,
            &elements,
            [0.1, 0.1, 0.1, 1.0],  // clear color
            FrameFlags::empty(),
        );

        match result {
            Ok(render_result) => {
                if !render_result.is_empty {
                    let feedback = take_presentation_feedback(
                        &surface.output, &render_result.states,
                    );
                    surface.drm_output.queue_frame(Some(feedback)).ok();
                }
            }
            Err(e) => tracing::error!("Render error: {:?}", e),
        }
    }

    fn frame_finish(&mut self, node: DrmNode, crtc: crtc::Handle) {
        let device = self.backend.tty().devices.get_mut(&node).unwrap();
        let surface = device.surfaces.get_mut(&crtc).unwrap();

        // Mark frame as submitted, get presentation feedback
        if let Ok(Some(feedback)) = surface.drm_output.frame_submitted() {
            feedback.presented(/* clock, refresh, seq, flags */);
        }

        // Schedule next frame after repaint delay (60% of frame duration)
        let refresh_rate = /* from output mode */;
        let frame_duration = Duration::from_secs_f64(1.0 / refresh_rate);
        let repaint_delay = frame_duration.mul_f64(0.6);

        self.ai_os.event_loop.insert_source(
            Timer::from_duration(repaint_delay),
            move |_, _, state| {
                state.render_output(node, crtc);
                TimeoutAction::Drop
            },
        ).ok();
    }
}
```

---

## Input Handling

### Event Dispatch

```rust
// src/input/mod.rs
impl State {
    pub fn process_input_event<B: InputBackend>(&mut self, event: InputEvent<B>) {
        match event {
            InputEvent::DeviceAdded { device } => self.device_added(device),
            InputEvent::DeviceRemoved { device } => self.device_removed(device),
            InputEvent::Keyboard { event } => self.on_keyboard(event),
            InputEvent::PointerMotion { event } => self.on_pointer_motion(event),
            InputEvent::PointerMotionAbsolute { event } => self.on_pointer_motion_absolute(event),
            InputEvent::PointerButton { event } => self.on_pointer_button(event),
            InputEvent::PointerAxis { event } => self.on_pointer_axis(event),
            InputEvent::GestureSwipeBegin { event } => self.on_gesture_swipe_begin(event),
            InputEvent::GestureSwipeUpdate { event } => self.on_gesture_swipe_update(event),
            InputEvent::GestureSwipeEnd { event } => self.on_gesture_swipe_end(event),
            InputEvent::GesturePinchBegin { event } => self.on_gesture_pinch_begin(event),
            InputEvent::GesturePinchUpdate { event } => self.on_gesture_pinch_update(event),
            InputEvent::GesturePinchEnd { event } => self.on_gesture_pinch_end(event),
            InputEvent::TouchDown { event } => self.on_touch_down(event),
            InputEvent::TouchMotion { event } => self.on_touch_motion(event),
            InputEvent::TouchUp { event } => self.on_touch_up(event),
            InputEvent::TabletToolAxis { event } => self.on_tablet_axis(event),
            InputEvent::TabletToolTip { event } => self.on_tablet_tip(event),
            InputEvent::SwitchToggle { event } => self.on_switch_toggle(event),
            _ => {}
        }
    }
}
```

### Keyboard Processing with Keybind Interception

```rust
fn on_keyboard<B: InputBackend>(&mut self, event: B::KeyboardKeyEvent) {
    let serial = SERIAL_COUNTER.next_serial();
    let time = event.time_msec();
    let keycode = event.key_code();
    let key_state = event.state();

    let keyboard = self.ai_os.seat.get_keyboard().unwrap();

    // input() processes XKB state and calls the filter closure
    let action = keyboard.input::<KeyAction, _>(
        self,
        keycode.into(),
        key_state,
        serial,
        time,
        |state, modifiers, keysym| {
            // Check against keybind table from config
            let config = state.ai_os.config.load();
            if let Some(action) = config.binds.match_key(modifiers, keysym) {
                FilterResult::Intercept(action)
            } else {
                FilterResult::Forward  // Send to focused client
            }
        },
    );

    // Execute intercepted action
    if let Some(action) = action {
        self.execute_keybind_action(action);
    }
}
```

### Keybind Action Dispatch

```rust
// src/input/keybinds.rs
impl State {
    fn execute_keybind_action(&mut self, action: KeyAction) {
        match action {
            KeyAction::Spawn(cmd, args) => self.spawn(cmd, args),
            KeyAction::CloseWindow => self.ai_os.layout.close_focused(),
            KeyAction::FocusColumnLeft => self.ai_os.layout.focus_left(),
            KeyAction::FocusColumnRight => self.ai_os.layout.focus_right(),
            KeyAction::FocusWindowUp => self.ai_os.layout.focus_up(),
            KeyAction::FocusWindowDown => self.ai_os.layout.focus_down(),
            KeyAction::MoveColumnLeft => self.ai_os.layout.move_column_left(),
            KeyAction::MoveColumnRight => self.ai_os.layout.move_column_right(),
            KeyAction::FocusWorkspace(name) => self.ai_os.layout.focus_workspace(&name),
            KeyAction::MoveWindowToWorkspace(name) => {
                self.ai_os.layout.move_focused_to_workspace(&name);
            }
            KeyAction::MaximizeColumn => self.ai_os.layout.maximize_column(),
            KeyAction::FullscreenWindow => self.ai_os.layout.toggle_fullscreen(),
            KeyAction::ToggleOverview => self.ai_os.layout.toggle_overview(),
            KeyAction::ToggleFloating => self.ai_os.layout.toggle_floating(),
            KeyAction::FocusWindowMru => self.ai_os.layout.focus_mru(),
            KeyAction::FocusOutputLeft => self.ai_os.focus_output_left(),
            KeyAction::FocusOutputRight => self.ai_os.focus_output_right(),
            KeyAction::MoveWindowToOutputLeft => self.ai_os.move_to_output_left(),
            KeyAction::MoveWindowToOutputRight => self.ai_os.move_to_output_right(),
            KeyAction::SetColumnWidth(delta) => self.ai_os.layout.set_column_width(delta),
            KeyAction::ToggleAgentOverlay => self.ai_os.toggle_overlay(),
            KeyAction::RevokeAllAgentCapabilities => self.ai_os.revoke_all_capabilities(),
            KeyAction::ReloadConfig => self.trigger_config_reload(),
            KeyAction::VtSwitch(vt) => self.backend.change_vt(vt),
        }
    }
}
```

---

## Output Management

### Connector Discovery (on device_added)

```rust
impl State {
    fn device_added(&mut self, device_id: dev_t, path: &Path) {
        let node = DrmNode::from_dev_id(device_id).unwrap();
        let tty = self.backend.tty();

        // 1. Open DRM device via libseat session
        let fd = tty.session.open(path).unwrap();
        let device_fd = DrmDeviceFd::new(DeviceFd::from(fd));

        // 2. Create DRM device + GBM device + allocator
        let (drm_device, drm_notifier) = DrmDevice::new(device_fd.clone(), true).unwrap();
        let gbm_device = GbmDevice::new(device_fd).unwrap();
        let allocator = GbmAllocator::new(
            gbm_device.clone(),
            GbmBufferFlags::RENDERING | GbmBufferFlags::SCANOUT,
        );

        // 3. Create DrmOutputManager
        let drm_output_manager = DrmOutputManager::new(
            drm_device, allocator, framebuffer_exporter,
            Some(gbm_device.clone()), color_formats, render_formats,
        );

        // 4. Register DRM VBlank source with calloop
        self.ai_os.event_loop.insert_source(drm_notifier, /* ... */).unwrap();

        // 5. Enumerate connectors
        let resources = drm_output_manager.device().resource_handles().unwrap();
        for connector_handle in resources.connectors() {
            let info = drm_output_manager.device()
                .get_connector(*connector_handle, false).unwrap();
            if info.state() == ConnectorState::Connected {
                self.connector_connected(node, &info, &mut drm_output_manager);
            }
        }

        // 6. Store device state
        tty.devices.insert(node, Device { drm_output_manager, surfaces, gbm_device, render_node });
    }
}
```

### Output Hot-Plug (UdevEvent::Changed)

```rust
fn device_changed(&mut self, device_id: dev_t) {
    let node = DrmNode::from_dev_id(device_id).unwrap();
    let device = self.backend.tty().devices.get_mut(&node).unwrap();

    // Re-scan connectors for changes
    let resources = device.drm_output_manager.device().resource_handles().unwrap();

    for connector_handle in resources.connectors() {
        let info = device.drm_output_manager.device()
            .get_connector(*connector_handle, true).unwrap();

        match info.state() {
            ConnectorState::Connected => {
                if !already_has_surface_for(connector_handle) {
                    // New monitor plugged in
                    self.connector_connected(node, &info, /* ... */);
                    // Apply config output rules or sane defaults
                    // Emit OutputConnected event
                }
            }
            ConnectorState::Disconnected => {
                if let Some(surface) = find_surface_for(connector_handle) {
                    // Monitor unplugged
                    // Migrate workspaces to next available output
                    // If no outputs remain -> enter NoOutputs mode
                    // Emit OutputDisconnected event
                    self.connector_disconnected(node, connector_handle);
                }
            }
            _ => {}
        }
    }
}
```

### NVIDIA Detection and Workarounds

```rust
fn connector_connected(&mut self, node: DrmNode, info: &ConnectorInfo, /* ... */) {
    // Detect NVIDIA GPU
    let is_nvidia = udev::driver(node.dev_id())
        .map(|d| d == "nvidia")
        .unwrap_or(false);

    if is_nvidia {
        tracing::info!("NVIDIA GPU detected, enabling workarounds");
        // 1. Force software cursor (hardware cursor corruption on NVIDIA)
        self.ai_os.use_software_cursor = true;
        // 2. Disable direct scanout by default (config toggle to re-enable)
        surface_config.direct_scanout = false;
        // 3. Log driver version for diagnostics
        if let Ok(version) = std::fs::read_to_string("/sys/module/nvidia/version") {
            tracing::info!("NVIDIA driver version: {}", version.trim());
        }
    }
}
```

---

## Integration Points

### Publishing DesktopState for FUSE (01 -> 02)

```rust
impl AiOs {
    /// Build a new DesktopState snapshot and publish it atomically.
    /// Called in refresh_and_flush() after layout refresh.
    pub fn publish_desktop_state(&self) {
        let state = DesktopState {
            windows: self.build_window_map(),
            workspaces: self.build_workspace_list(),
            outputs: self.build_output_list(),
            focused_output: self.focused_output_name(),
            clipboard_text: self.clipboard_text.clone(),
            clipboard_mime_types: self.clipboard_mime_types.clone(),
            primary_text: self.primary_text.clone(),
            notifications: self.notifications.clone(),
            agents: self.agent_registry.snapshot(), // Phase 5
            compositor_version: env!("CARGO_PKG_VERSION").to_string(),
            uptime_secs: self.clock.now().as_secs(),
            api_version: 1,
        };
        self.desktop_state.store(Arc::new(state));
    }
}
```

### Executing DesktopCommands from FUSE/MCP (02/06 -> 01)

```rust
impl AiOs {
    /// Execute a command from FUSE or MCP. Called on the compositor thread.
    pub fn execute_command(&mut self, cmd: DesktopCommand) -> Result<(), FuseError> {
        match cmd {
            DesktopCommand::FocusWindow(id) => {
                self.layout.focus_window_by_id(id)
                    .ok_or(FuseError::NotFound)
            }
            DesktopCommand::CloseWindow(id) => {
                self.layout.close_window_by_id(id)
                    .ok_or(FuseError::NotFound)
            }
            DesktopCommand::SwitchWorkspace(name) => {
                self.layout.focus_workspace(&name);
                Ok(())
            }
            DesktopCommand::SetClipboard(text) => {
                self.set_clipboard_text(text);
                Ok(())
            }
            DesktopCommand::BatchCommands(cmds) => {
                // Pre-validate all commands, then execute atomically
                for cmd in &cmds {
                    self.validate_command(cmd)?;
                }
                for cmd in cmds {
                    self.execute_command(cmd)?;
                }
                Ok(())
            }
            // ... all other DesktopCommand variants
        }
    }
}
```

### Config Reload (05 -> 01)

```rust
impl State {
    fn reload_config(&mut self, result: Result<Config, ()>) {
        let config = match result {
            Ok(c) => c,
            Err(()) => {
                // Show error notification, keep previous config
                self.ai_os.show_config_error();
                return;
            }
        };

        let old = self.ai_os.config.load();

        // Apply selective updates:
        if old.input != config.input {
            self.apply_input_config(&config.input);
        }
        if old.layout != config.layout {
            self.ai_os.layout.update_config(&config.layout);
        }
        if old.binds != config.binds {
            // Full atomic keybind replacement
        }

        // Atomically swap config
        self.ai_os.config.store(Arc::new(config));

        // Emit ConfigReloaded event
        self.ai_os.broadcast_event(DesktopEvent::ConfigReloaded);
    }
}
```

---

## Testing Strategy

### Unit Tests

```
crates/ai-os-compositor/tests/
  input_tests.rs       # Keybind matching, action dispatch
  ipc_tests.rs         # JSON-RPC parsing, command execution
  nvidia_tests.rs      # GPU detection logic
```

Unit tests for the compositor crate are limited since most logic depends on
Smithay types that need a display. The layout engine, config parser, and
security engine have extensive standalone unit tests in their own crates.

### Integration Tests (Headless Backend)

```
crates/ai-os-compositor/tests/
  integration/
    basic_startup.rs     # Compositor starts in headless mode
    window_lifecycle.rs  # Open, focus, close window
    workspace_switch.rs  # Switch workspaces, verify state
    fuse_roundtrip.rs    # FUSE read/write -> compositor -> response
    config_reload.rs     # Hot reload, verify changes applied
```

Use Smithay's headless backend (`PixmanRenderer`) for CI. No GPU or display
server needed.

```rust
#[test]
fn test_headless_startup() {
    let mut event_loop = EventLoop::<State>::try_new().unwrap();
    let display = Display::<State>::new().unwrap();
    let backend = Backend::Headless(Headless::new());
    let state = State::new(backend, &event_loop, display, Config::default());
    // Verify all protocol states initialized
    assert!(state.ai_os.compositor_state.is_some());
}
```

---

## Implementation Milestones

### M1a: Window Appears (days)

Files to write:
- `src/main.rs` (~100 lines) -- CLI, logging, event loop, backend selection
- `src/state.rs` (~200 lines) -- State + AiOs with minimal fields
- `src/backend/tty.rs` (~500 lines) -- Session, single GPU, single output
- `src/backend/winit.rs` (~200 lines) -- Winit backend for development
- `src/handlers/mod.rs` (~100 lines) -- delegate macros
- `src/handlers/compositor.rs` (~100 lines) -- commit handling
- `src/handlers/xdg_shell.rs` (~100 lines) -- new_toplevel, fullscreen
- `src/render/mod.rs` (~100 lines) -- render_elements!, basic render

**Goal:** Launch compositor, open `foot`, see a fullscreen window.
**Hard-coded:** Mod+Return spawns foot. Mod+q closes window.

### M1b: Basic Tiling (days)

Additional files:
- Integration with `ai-os-layout` crate (columns, focus left/right)
- `src/input/mod.rs` (~300 lines) -- keyboard dispatch
- `src/input/keybinds.rs` (~200 lines) -- hard-coded binds -> layout actions

**Goal:** Multiple windows in columns, focus navigation, no animations.

### M2a: Functional WM (week)

Additional files:
- Integration with `ai-os-config` crate (KDL parsing, keybind config)
- `src/input/gestures.rs` (~200 lines)
- Config reload via calloop channel
- Workspace support in layout
- Animation engine integration

**Goal:** User-configurable keybinds, workspaces, animations.

### M2b: Daily-Usable WM (weeks)

Additional files:
- `src/handlers/layer_shell.rs` (~200 lines) -- waybar, mako, swaybg
- `src/protocols/` -- screencopy, gamma-control, output-mgmt, etc.
- `src/cursor.rs` (~200 lines) -- XCursor theme, software fallback
- `src/ipc.rs` (~400 lines) -- ctl.sock JSON-RPC
- `src/systemd.rs` (~100 lines) -- session lifecycle
- `src/signals.rs` (~50 lines)
- Multi-output support
- XWayland (xwayland-satellite spawn + configure)
- Clipboard (wlr-data-control)
- Idle (ext-idle-notify)
- Session lock (ext-session-lock)
- NVIDIA workarounds

**Goal:** Replace Sway/Hyprland/Niri for daily use. No agent/FUSE support yet.

### M3: Agent-Aware (weeks)

- FUSE filesystem mount (ai-os-fuse crate integration)
- Security engine (ai-os-security crate integration)
- FUSE command channel on calloop
- DesktopState publishing via ArcSwap
- Event broadcast to events.sock

**Goal:** Agents can read/write desktop state via `/desktop/` filesystem.
