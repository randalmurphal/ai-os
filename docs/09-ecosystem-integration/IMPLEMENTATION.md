# 09-ecosystem-integration: Implementation Guide

This document provides implementation-level detail for the ecosystem integration
subsystem. It takes the architectural decisions from `ARCHITECTURE.md` and
translates them into concrete Rust module structures, systemd lifecycle
management, portal configuration, D-Bus notification monitoring, and power
management integration. Unlike other subsystems, ecosystem integration is NOT a
separate crate -- it is implemented inline in `ai-os-compositor` as integration
modules under `src/ecosystem/`.

**Key dependencies:** `zbus` 5 (async D-Bus client), `logind-zbus` 5 (logind
D-Bus bindings), `calloop` (event loop integration).

---

## Module Structure

```
crates/ai-os-compositor/
  src/
    ecosystem/
      mod.rs           # Re-exports, startup/shutdown orchestration (~100 lines)
      session.rs       # Systemd session lifecycle (import-env, target start/stop) (~200 lines)
      environment.rs   # Environment variable setup (XDG, theming, IM) (~150 lines)
      notifications.rs # D-Bus notification monitoring via zbus (~300 lines)
      portal.rs        # org.freedesktop.impl.portal.Settings implementation (~200 lines)
      portal_backend.rs # Screenshot/ScreenCast portal backend detection + config write (~150 lines)
      power.rs         # logind inhibitor, lid switch, suspend/resume (~250 lines)
      autostart.rs     # XDG autostart entry processing (~100 lines)
```

Estimated total: ~1,450 lines added to the `ai-os-compositor` crate. These
modules integrate with the compositor's existing calloop event loop and `State`
struct.

---

## Dependencies

Added to `ai-os-compositor`'s `Cargo.toml` alongside existing dependencies:

```toml
[dependencies]
# ... existing deps (smithay, calloop, tracing, etc.)

# D-Bus client for notification monitoring, portal Settings, and logind
zbus = "5"
logind-zbus = "5"
which = "8"
```

`zbus` 5 uses its own internal async executor by default (spawns a thread).
For compositor integration, we use channels to shuttle D-Bus events back to
the calloop event loop rather than fighting async runtimes.

---

## Core Struct: EcosystemManager

```rust
// src/ecosystem/mod.rs

use calloop::channel::Sender;
use std::os::unix::io::OwnedFd;
use std::path::PathBuf;
use zbus::Connection;

/// Orchestrates all ecosystem integration: systemd session lifecycle,
/// environment setup, portal Settings, notification monitoring, and
/// power management.
pub struct EcosystemManager {
    /// D-Bus session connection (shared across submodules).
    dbus_session: Option<Connection>,
    /// D-Bus system connection (for logind).
    dbus_system: Option<Connection>,
    /// logind sleep inhibitor file descriptor. Held open to delay sleep;
    /// dropped to allow it.
    sleep_inhibitor: Option<OwnedFd>,
    /// Whether the systemd session target has been started.
    session_target_started: bool,
    /// Notification state: maps notification ID to metadata.
    notifications: Vec<NotificationRecord>,
    /// Channel sender to push ecosystem events into the calloop event loop.
    event_tx: Sender<EcosystemEvent>,
    /// Path to the before-sleep command (default: "swaylock").
    before_sleep_cmd: String,
    /// Dark mode preference (from config).
    dark_mode: bool,
}

/// Events sent from D-Bus threads to the calloop event loop.
#[derive(Debug)]
pub enum EcosystemEvent {
    /// A new notification appeared on D-Bus.
    NotificationPosted(NotificationRecord),
    /// A notification was closed.
    NotificationClosed { id: u32, reason: u32 },
    /// An action was invoked on a notification.
    NotificationAction { id: u32, action_key: String },
    /// logind PrepareForSleep signal received (going to sleep).
    PrepareForSleep,
    /// logind PrepareForSleep(false) -- resuming from sleep.
    ResumeFromSleep,
}

#[derive(Clone, Debug)]
pub struct NotificationRecord {
    pub id: u32,
    pub app_name: String,
    pub summary: String,
    pub body: String,
    pub timestamp: std::time::SystemTime,
}
```

---

## Public API

```rust
// src/ecosystem/mod.rs

impl EcosystemManager {
    /// Create the manager and its calloop channel. Returns the manager and
    /// the channel receiver (caller inserts into the event loop).
    pub fn new(
        event_tx: Sender<EcosystemEvent>,
        before_sleep_cmd: &str,
        dark_mode: bool,
    ) -> Self {
        Self {
            dbus_session: None,
            dbus_system: None,
            sleep_inhibitor: None,
            session_target_started: false,
            notifications: Vec::new(),
            event_tx,
            before_sleep_cmd: before_sleep_cmd.to_string(),
            dark_mode,
        }
    }

    /// Run the full startup sequence. Called after the Wayland socket is ready.
    /// Steps: set environment -> export to systemd -> connect D-Bus ->
    /// select/write portal backends -> start session target -> take sleep inhibitor ->
    /// start notification monitor.
    pub fn startup(
        &mut self,
        wayland_display: &str,
        config: &EcosystemConfig,
    ) -> Result<(), EcosystemError> {
        crate::ecosystem::environment::setup_environment(wayland_display, config);
        crate::ecosystem::session::export_environment(wayland_display)?;

        self.dbus_session = crate::ecosystem::session::connect_session_bus().ok();
        self.dbus_system = crate::ecosystem::power::connect_system_bus().ok();

        if let Some(ref conn) = self.dbus_session {
            let backend = crate::ecosystem::portal_backend::detect_capture_portal_backend(conn)?;
            crate::ecosystem::portal_backend::write_portal_preferences(backend)?;
        } else {
            // Fallback when session bus is temporarily unavailable: detect from
            // installed backend binaries/service files so preferences are still
            // written before portal activation.
            let backend = crate::ecosystem::portal_backend::detect_capture_portal_backend_fs()?;
            crate::ecosystem::portal_backend::write_portal_preferences(backend)?;
        }

        // Start graphical session AFTER portal preferences are written to avoid
        // racing portal daemon activation with stale backend config.
        crate::ecosystem::session::start_session_target()?;
        self.session_target_started = true;

        if let Some(ref conn) = self.dbus_system {
            self.sleep_inhibitor = crate::ecosystem::power::take_sleep_inhibitor(conn).ok();
        }

        if let Some(ref conn) = self.dbus_session {
            crate::ecosystem::notifications::start_monitor(
                conn.clone(),
                self.event_tx.clone(),
            )?;
            crate::ecosystem::portal::register_settings_portal(
                conn.clone(),
                self.dark_mode,
            )?;
        }

        if let Some(ref conn) = self.dbus_system {
            crate::ecosystem::power::subscribe_prepare_for_sleep(
                conn.clone(),
                self.event_tx.clone(),
            )?;
        }

        crate::ecosystem::autostart::process_autostart_entries()?;

        tracing::info!("ecosystem integration started");
        Ok(())
    }

    /// Handle an ecosystem event received on the calloop channel.
    pub fn handle_event(&mut self, event: EcosystemEvent) {
        match event {
            EcosystemEvent::NotificationPosted(record) => {
                tracing::debug!(id = record.id, summary = %record.summary, "notification posted");
                self.notifications.push(record);
            }
            EcosystemEvent::NotificationClosed { id, reason } => {
                tracing::debug!(id, reason, "notification closed");
                self.notifications.retain(|n| n.id != id);
            }
            EcosystemEvent::NotificationAction { id, action_key } => {
                tracing::debug!(id, action = %action_key, "notification action invoked");
            }
            EcosystemEvent::PrepareForSleep => {
                self.handle_prepare_for_sleep();
            }
            EcosystemEvent::ResumeFromSleep => {
                tracing::info!("resumed from sleep");
                // Compositor re-inits DRM in the backend module; we re-take
                // the inhibitor here.
                if let Some(ref conn) = self.dbus_system {
                    self.sleep_inhibitor =
                        crate::ecosystem::power::take_sleep_inhibitor(conn).ok();
                }
            }
        }
    }

    /// Clean shutdown. Stops session target and drops inhibitor.
    pub fn shutdown(&mut self) {
        if self.session_target_started {
            if let Err(e) = crate::ecosystem::session::stop_session_target() {
                tracing::warn!(error = %e, "failed to stop session target");
            }
            self.session_target_started = false;
        }
        // Drop the inhibitor fd.
        self.sleep_inhibitor = None;
        tracing::info!("ecosystem integration shut down");
    }

    /// Get current notifications (for DesktopState / FUSE exposure).
    pub fn notifications(&self) -> &[NotificationRecord] {
        &self.notifications
    }

    fn handle_prepare_for_sleep(&mut self) {
        tracing::info!("system going to sleep, running before-sleep command");

        // Spawn the before-sleep command (e.g., swaylock).
        let cmd = self.before_sleep_cmd.clone();
        if let Err(e) = std::process::Command::new("sh")
            .args(["-c", &cmd])
            .spawn()
        {
            tracing::warn!(error = %e, cmd = %cmd, "before-sleep command failed to spawn");
        }

        // Release the sleep inhibitor to allow sleep to proceed.
        self.sleep_inhibitor = None;
        tracing::debug!("sleep inhibitor released");
    }
}

impl Drop for EcosystemManager {
    fn drop(&mut self) {
        self.shutdown();
    }
}
```

---

## Session Startup Sequence

The startup sequence is called from `ai-os-compositor`'s `main.rs` after the
Wayland display socket has been created. The order matters: environment must be
set before exporting to systemd, and the session target must start before D-Bus
services can rely on the Wayland socket.

```rust
// src/ecosystem/session.rs

use std::process::Command;

/// Export environment variables to the systemd user session and D-Bus
/// activation environment. This makes WAYLAND_DISPLAY and
/// XDG_CURRENT_DESKTOP available to services started by systemd.
pub fn export_environment(wayland_display: &str) -> Result<(), EcosystemError> {
    let vars = [
        "WAYLAND_DISPLAY",
        "XDG_CURRENT_DESKTOP",
        "XDG_SESSION_TYPE",
        "XDG_SESSION_DESKTOP",
        "XCURSOR_THEME",
        "XCURSOR_SIZE",
    ];

    // systemctl --user import-environment VAR1 VAR2 ...
    let status = Command::new("systemctl")
        .arg("--user")
        .arg("import-environment")
        .args(&vars)
        .status()
        .map_err(|e| EcosystemError::SystemdCommand(format!("import-environment: {e}")))?;

    if !status.success() {
        tracing::warn!("systemctl import-environment exited with {status}");
    }

    // dbus-update-activation-environment --systemd VAR1 VAR2 ...
    let status = Command::new("dbus-update-activation-environment")
        .arg("--systemd")
        .args(&vars)
        .status()
        .map_err(|e| EcosystemError::SystemdCommand(format!("dbus-update-activation-environment: {e}")))?;

    if !status.success() {
        tracing::warn!("dbus-update-activation-environment exited with {status}");
    }

    tracing::info!(wayland_display, "environment exported to systemd and D-Bus");
    Ok(())
}

/// Start the ai-os-session.target systemd user unit.
/// This pulls in graphical-session.target, which starts portals,
/// polkit agents, and other graphical-session services.
pub fn start_session_target() -> Result<(), EcosystemError> {
    let status = Command::new("systemctl")
        .args(["--user", "start", "ai-os-session.target"])
        .status()
        .map_err(|e| EcosystemError::SystemdCommand(format!("start session target: {e}")))?;

    if !status.success() {
        return Err(EcosystemError::SystemdCommand(
            format!("ai-os-session.target failed to start: exit {status}"),
        ));
    }

    tracing::info!("ai-os-session.target started");
    Ok(())
}

/// Stop the ai-os-session.target on compositor shutdown.
pub fn stop_session_target() -> Result<(), EcosystemError> {
    let status = Command::new("systemctl")
        .args(["--user", "stop", "ai-os-session.target"])
        .status()
        .map_err(|e| EcosystemError::SystemdCommand(format!("stop session target: {e}")))?;

    if !status.success() {
        tracing::warn!("ai-os-session.target stop exited with {status}");
    }

    tracing::info!("ai-os-session.target stopped");
    Ok(())
}

/// Connect to the D-Bus session bus using zbus with the default
/// internal executor.
pub fn connect_session_bus() -> Result<zbus::Connection, EcosystemError> {
    // zbus::blocking::Connection is used because the compositor's main
    // thread is a calloop event loop, not a tokio runtime. The blocking
    // API still spawns an internal executor thread for D-Bus I/O.
    let conn = zbus::blocking::Connection::session()
        .map_err(|e| EcosystemError::DbusConnect(format!("session bus: {e}")))?;

    tracing::debug!("connected to D-Bus session bus");
    // Convert to the async Connection for signal subscriptions.
    // zbus 5: blocking::Connection can be converted.
    Ok(conn.into())
}
```

---

## Environment Variable Configuration

```rust
// src/ecosystem/environment.rs

/// Configuration values that affect environment setup.
pub struct EcosystemConfig {
    pub cursor_theme: String,
    pub cursor_size: u32,
    pub gtk_theme: Option<String>,
    pub qt_platform_theme: Option<String>,
    pub dark_mode: bool,
    pub before_sleep_cmd: String,
}

impl Default for EcosystemConfig {
    fn default() -> Self {
        Self {
            cursor_theme: "default".to_string(),
            cursor_size: 24,
            gtk_theme: None,
            qt_platform_theme: None,
            dark_mode: false,
            before_sleep_cmd: "swaylock".to_string(),
        }
    }
}

/// Set all environment variables for the session. Called once at startup,
/// before exporting to systemd.
pub fn setup_environment(wayland_display: &str, config: &EcosystemConfig) {
    // Core session variables
    std::env::set_var("WAYLAND_DISPLAY", wayland_display);
    std::env::set_var("XDG_CURRENT_DESKTOP", "ai-os");
    std::env::set_var("XDG_SESSION_TYPE", "wayland");
    std::env::set_var("XDG_SESSION_DESKTOP", "ai-os");

    // Cursor theme
    std::env::set_var("XCURSOR_THEME", &config.cursor_theme);
    std::env::set_var("XCURSOR_SIZE", config.cursor_size.to_string());

    // Electron native Wayland
    std::env::set_var("ELECTRON_OZONE_PLATFORM_HINT", "auto");

    // GTK theme
    if let Some(ref theme) = config.gtk_theme {
        std::env::set_var("GTK_THEME", theme);
    }

    // Qt theme integration
    if let Some(ref qt_theme) = config.qt_platform_theme {
        std::env::set_var("QT_QPA_PLATFORMTHEME", qt_theme);
    }

    // Input method: prefer Wayland-native path
    std::env::set_var("GTK_IM_MODULE", "wayland");
    std::env::set_var("QT_IM_MODULE", "wayland");
    std::env::set_var("XMODIFIERS", "@im=none");

    // Java AWT compatibility (required for XWayland)
    std::env::set_var("_JAVA_AWT_WM_NONREPARENTING", "1");

    tracing::info!(
        wayland_display,
        cursor_theme = %config.cursor_theme,
        cursor_size = config.cursor_size,
        "session environment configured",
    );
}
```

---

## Systemd Unit File

Installed to `/usr/lib/systemd/user/ai-os-session.target`:

```ini
[Unit]
Description=ai-os compositor session
BindsTo=graphical-session.target
After=graphical-session-pre.target
```

When the compositor runs `systemctl --user start ai-os-session.target`, systemd
also starts `graphical-session.target` (via `BindsTo`). Any user service with
`WantedBy=graphical-session.target` (portals, polkit agents, notification
daemons) starts automatically. When the compositor runs
`systemctl --user stop ai-os-session.target`, `graphical-session.target` is
stopped too (via `BindsTo`), tearing down portal daemons and session services.

---

## Desktop Entry File

Installed to `/usr/share/wayland-sessions/ai-os.desktop`:

```ini
[Desktop Entry]
Name=ai-os
Comment=AI-native Wayland compositor
Exec=ai-os
Type=Application
DesktopNames=ai-os
```

Display managers (GDM, SDDM, greetd) read this file to offer ai-os as a
session option. The `DesktopNames=ai-os` field is critical -- `xdg-desktop-portal`
uses it to select the correct portal backend via the `UseIn` field in `.portal`
files.

---

## Portal Configuration Files

Ship backend descriptors for both luminous and wlr so runtime can select the
best available implementation without hard failure.

### ai-os-luminous.portal

Installed to `/usr/share/xdg-desktop-portal/portals/ai-os-luminous.portal`:

```ini
[portal]
DBusName=org.freedesktop.impl.portal.desktop.luminous
Interfaces=org.freedesktop.impl.portal.Screenshot;org.freedesktop.impl.portal.ScreenCast;org.freedesktop.impl.portal.RemoteDesktop
UseIn=ai-os
```

### ai-os-wlr.portal

Installed to `/usr/share/xdg-desktop-portal/portals/ai-os-wlr.portal`:

```ini
[portal]
DBusName=org.freedesktop.impl.portal.desktop.wlr
Interfaces=org.freedesktop.impl.portal.Screenshot;org.freedesktop.impl.portal.ScreenCast;org.freedesktop.impl.portal.RemoteDesktop
UseIn=ai-os
```

### ai-os-portals.conf (generated at session start)

Generated to `~/.config/xdg-desktop-portal/ai-os-portals.conf` by startup logic:

```ini
[preferred]
default=gtk
org.freedesktop.impl.portal.Screenshot=<luminous|wlr>
org.freedesktop.impl.portal.ScreenCast=<luminous|wlr>
org.freedesktop.impl.portal.RemoteDesktop=<luminous|unset>
org.freedesktop.impl.portal.Settings=ai-os
```

Runtime selection order:
1. `luminous` if `org.freedesktop.impl.portal.desktop.luminous` is activatable.
2. `wlr` if luminous is unavailable and `org.freedesktop.impl.portal.desktop.wlr` is activatable (Screenshot/ScreenCast only).
3. Leave screenshot/screencast/remotedesktop unset and log a warning if neither exists.

```rust
// src/ecosystem/portal_backend.rs

pub enum CapturePortalBackend {
    Luminous,
    Wlr,
    None,
}

pub fn detect_capture_portal_backend(conn: &zbus::Connection) -> Result<CapturePortalBackend, EcosystemError> {
    // Query activatable names on session bus.
    let names = list_activatable_names(conn)?;
    if names.contains("org.freedesktop.impl.portal.desktop.luminous") {
        return Ok(CapturePortalBackend::Luminous);
    }
    if names.contains("org.freedesktop.impl.portal.desktop.wlr") {
        return Ok(CapturePortalBackend::Wlr);
    }
    Ok(CapturePortalBackend::None)
}

pub fn detect_capture_portal_backend_fs() -> Result<CapturePortalBackend, EcosystemError> {
    // Fallback detection without D-Bus: inspect known binaries/service descriptors.
    if which::which("xdg-desktop-portal-luminous").is_ok()
        || std::path::Path::new("/usr/share/dbus-1/services/org.freedesktop.impl.portal.desktop.luminous.service").exists()
    {
        return Ok(CapturePortalBackend::Luminous);
    }
    if which::which("xdg-desktop-portal-wlr").is_ok()
        || std::path::Path::new("/usr/share/dbus-1/services/org.freedesktop.impl.portal.desktop.wlr.service").exists()
    {
        return Ok(CapturePortalBackend::Wlr);
    }
    Ok(CapturePortalBackend::None)
}

pub fn write_portal_preferences(backend: CapturePortalBackend) -> Result<(), EcosystemError> {
    let mut conf = String::from("[preferred]\ndefault=gtk\norg.freedesktop.impl.portal.Settings=ai-os\n");
    match backend {
        CapturePortalBackend::Luminous => {
            conf.push_str("org.freedesktop.impl.portal.Screenshot=luminous\n");
            conf.push_str("org.freedesktop.impl.portal.ScreenCast=luminous\n");
            conf.push_str("org.freedesktop.impl.portal.RemoteDesktop=luminous\n");
        }
        CapturePortalBackend::Wlr => {
            conf.push_str("org.freedesktop.impl.portal.Screenshot=wlr\n");
            conf.push_str("org.freedesktop.impl.portal.ScreenCast=wlr\n");
            // RemoteDesktop intentionally unset: wlr backend does not provide it.
        }
        CapturePortalBackend::None => {
            // Leave capture portals unset; callers log degraded capability.
        }
    }
    std::fs::write(portal_conf_path()?, conf).map_err(|e| EcosystemError::Io(e.to_string()))
}
```

---

## Settings Portal Implementation

The compositor natively implements `org.freedesktop.impl.portal.Settings` to
serve dark mode preference and accent color to applications via the standard
`org.freedesktop.appearance` namespace.

```rust
// src/ecosystem/portal.rs

use std::collections::HashMap;
use std::sync::{Arc, RwLock};
use zbus::interface;
use zbus::zvariant::{OwnedValue, Value};

/// Dark mode values per the freedesktop appearance spec.
const COLOR_SCHEME_NO_PREFERENCE: u32 = 0;
const COLOR_SCHEME_PREFER_DARK: u32 = 1;
#[allow(dead_code)]
const COLOR_SCHEME_PREFER_LIGHT: u32 = 2;

/// Shared state that the compositor can update when config reloads.
#[derive(Debug, Clone)]
pub struct PortalSettingsState {
    pub dark_mode: bool,
}

/// The D-Bus object implementing org.freedesktop.impl.portal.Settings.
pub struct SettingsPortal {
    state: Arc<RwLock<PortalSettingsState>>,
}

impl SettingsPortal {
    pub fn new(dark_mode: bool) -> Self {
        Self {
            state: Arc::new(RwLock::new(PortalSettingsState { dark_mode })),
        }
    }

    /// Called by the compositor on config reload to update dark mode.
    pub fn state(&self) -> Arc<RwLock<PortalSettingsState>> {
        self.state.clone()
    }

    fn color_scheme(&self) -> u32 {
        let state = self.state.read().unwrap();
        if state.dark_mode {
            COLOR_SCHEME_PREFER_DARK
        } else {
            COLOR_SCHEME_NO_PREFERENCE
        }
    }
}

#[interface(name = "org.freedesktop.impl.portal.Settings")]
impl SettingsPortal {
    /// ReadAll returns all settings for the requested namespaces.
    /// Portal spec: ReadAll(namespaces: as) -> a{sa{sv}}
    fn read_all(
        &self,
        namespaces: Vec<String>,
    ) -> zbus::fdo::Result<HashMap<String, HashMap<String, OwnedValue>>> {
        let mut result: HashMap<String, HashMap<String, OwnedValue>> = HashMap::new();

        let wants_all = namespaces.is_empty();
        let wants_appearance = wants_all
            || namespaces.iter().any(|ns| {
                ns == "org.freedesktop.appearance" || ns == "*"
            });

        if wants_appearance {
            let mut appearance = HashMap::new();
            appearance.insert(
                "color-scheme".to_string(),
                Value::from(self.color_scheme()).try_into().unwrap(),
            );
            result.insert("org.freedesktop.appearance".to_string(), appearance);
        }

        Ok(result)
    }

    /// Read returns a single setting value.
    /// Portal spec: Read(namespace: s, key: s) -> v
    fn read(
        &self,
        namespace: &str,
        key: &str,
    ) -> zbus::fdo::Result<OwnedValue> {
        match (namespace, key) {
            ("org.freedesktop.appearance", "color-scheme") => {
                Ok(Value::from(self.color_scheme()).try_into().unwrap())
            }
            _ => Err(zbus::fdo::Error::UnknownProperty(format!(
                "{namespace}.{key}"
            ))),
        }
    }

    /// Signal emitted when a setting changes.
    #[zbus(signal)]
    async fn setting_changed(
        signal_emitter: &zbus::object_server::SignalEmitter<'_>,
        namespace: &str,
        key: &str,
        value: OwnedValue,
    ) -> zbus::Result<()>;
}

/// Register the Settings portal on the session bus.
pub fn register_settings_portal(
    conn: zbus::Connection,
    dark_mode: bool,
) -> Result<(), EcosystemError> {
    let portal = SettingsPortal::new(dark_mode);

    // Register the object on the connection's object server.
    // zbus manages the object server internally.
    let conn_blocking = zbus::blocking::Connection::from(conn);
    conn_blocking
        .object_server()
        .at("/org/freedesktop/portal/desktop", portal)
        .map_err(|e| EcosystemError::DbusRegister(format!("Settings portal: {e}")))?;

    // Request the well-known name so xdg-desktop-portal can find us.
    conn_blocking
        .request_name("org.freedesktop.impl.portal.desktop.ai-os")
        .map_err(|e| EcosystemError::DbusRegister(format!("request name: {e}")))?;

    tracing::info!("Settings portal registered on D-Bus");
    Ok(())
}

/// Notify applications that dark mode has changed. Called by the
/// compositor when config reloads with a new dark-mode value.
pub fn notify_color_scheme_changed(
    conn: &zbus::blocking::Connection,
    dark_mode: bool,
) -> Result<(), EcosystemError> {
    let scheme = if dark_mode {
        COLOR_SCHEME_PREFER_DARK
    } else {
        COLOR_SCHEME_NO_PREFERENCE
    };

    // Emit the SettingChanged signal on the object server.
    // This requires access to the SignalEmitter, which zbus provides
    // through the object server's interface reference.
    let iface_ref = conn
        .object_server()
        .interface::<_, SettingsPortal>("/org/freedesktop/portal/desktop")
        .map_err(|e| EcosystemError::DbusSignal(format!("get interface ref: {e}")))?;

    let value: OwnedValue = Value::from(scheme).try_into().unwrap();

    futures_lite::future::block_on(SettingsPortal::setting_changed(
        iface_ref.signal_emitter(),
        "org.freedesktop.appearance",
        "color-scheme",
        value,
    ))
    .map_err(|e| EcosystemError::DbusSignal(format!("emit SettingChanged: {e}")))?;

    tracing::info!(dark_mode, "color-scheme setting changed, signal emitted");
    Ok(())
}
```

---

## D-Bus Notification Monitoring

The compositor monitors `org.freedesktop.Notifications` as a passive eavesdropper.
It does NOT replace the notification daemon (mako/dunst). It subscribes to the
`Notify` method call and `NotificationClosed`/`ActionInvoked` signals via D-Bus
match rules.

```rust
// src/ecosystem/notifications.rs

use calloop::channel::Sender;
use zbus::Connection;

/// Start monitoring D-Bus notifications on a background thread.
/// Events are sent to the calloop event loop via the channel.
pub fn start_monitor(
    conn: Connection,
    event_tx: Sender<EcosystemEvent>,
) -> Result<(), EcosystemError> {
    std::thread::Builder::new()
        .name("dbus-notify-monitor".into())
        .spawn(move || {
            if let Err(e) = run_notification_monitor(conn, event_tx) {
                tracing::error!(error = %e, "notification monitor thread exited with error");
            }
        })
        .map_err(|e| EcosystemError::ThreadSpawn(format!("notification monitor: {e}")))?;

    tracing::debug!("notification monitor thread started");
    Ok(())
}

fn run_notification_monitor(
    conn: Connection,
    event_tx: Sender<EcosystemEvent>,
) -> Result<(), EcosystemError> {
    let conn = zbus::blocking::Connection::from(conn);

    // Add match rules to eavesdrop on notification traffic.
    // We match on the Notify method call (to capture new notifications)
    // and the NotificationClosed/ActionInvoked signals.
    add_notify_match_rule(&conn)?;
    add_closed_match_rule(&conn)?;
    add_action_match_rule(&conn)?;

    // Process incoming messages in a loop.
    loop {
        // blocking iterator over D-Bus messages matching our rules.
        let msg = match conn.receive_message() {
            Ok(msg) => msg,
            Err(e) => {
                tracing::warn!(error = %e, "D-Bus receive error, retrying");
                std::thread::sleep(std::time::Duration::from_secs(1));
                continue;
            }
        };

        let header = msg.header();
        let member = header.member().map(|m| m.as_str().to_string());
        let interface = header.interface().map(|i| i.as_str().to_string());

        match (interface.as_deref(), member.as_deref()) {
            (Some("org.freedesktop.Notifications"), Some("Notify")) => {
                if let Some(record) = parse_notify_message(&msg) {
                    let _ = event_tx.send(EcosystemEvent::NotificationPosted(record));
                }
            }
            (Some("org.freedesktop.Notifications"), Some("NotificationClosed")) => {
                if let Some((id, reason)) = parse_closed_message(&msg) {
                    let _ = event_tx.send(EcosystemEvent::NotificationClosed { id, reason });
                }
            }
            (Some("org.freedesktop.Notifications"), Some("ActionInvoked")) => {
                if let Some((id, action_key)) = parse_action_message(&msg) {
                    let _ = event_tx.send(EcosystemEvent::NotificationAction { id, action_key });
                }
            }
            _ => {}
        }
    }
}

fn add_notify_match_rule(conn: &zbus::blocking::Connection) -> Result<(), EcosystemError> {
    // Eavesdrop on method calls to the Notify method.
    // This captures new notifications sent by applications to the daemon.
    let rule = "type='method_call',\
                interface='org.freedesktop.Notifications',\
                member='Notify',\
                eavesdrop='true'";
    conn.call_method(
        Some("org.freedesktop.DBus"),
        "/org/freedesktop/DBus",
        Some("org.freedesktop.DBus"),
        "AddMatch",
        &rule,
    )
    .map_err(|e| EcosystemError::DbusMatchRule(format!("Notify: {e}")))?;
    Ok(())
}

fn add_closed_match_rule(conn: &zbus::blocking::Connection) -> Result<(), EcosystemError> {
    let rule = "type='signal',\
                interface='org.freedesktop.Notifications',\
                member='NotificationClosed'";
    conn.call_method(
        Some("org.freedesktop.DBus"),
        "/org/freedesktop/DBus",
        Some("org.freedesktop.DBus"),
        "AddMatch",
        &rule,
    )
    .map_err(|e| EcosystemError::DbusMatchRule(format!("NotificationClosed: {e}")))?;
    Ok(())
}

fn add_action_match_rule(conn: &zbus::blocking::Connection) -> Result<(), EcosystemError> {
    let rule = "type='signal',\
                interface='org.freedesktop.Notifications',\
                member='ActionInvoked'";
    conn.call_method(
        Some("org.freedesktop.DBus"),
        "/org/freedesktop/DBus",
        Some("org.freedesktop.DBus"),
        "AddMatch",
        &rule,
    )
    .map_err(|e| EcosystemError::DbusMatchRule(format!("ActionInvoked: {e}")))?;
    Ok(())
}

/// Parse a Notify method call message into a NotificationRecord.
/// Notify signature: (susssasa{sv}i) -> app_name, replaces_id, icon, summary, body, actions, hints, timeout
fn parse_notify_message(msg: &zbus::Message) -> Option<NotificationRecord> {
    let body = msg.body();
    // Deserialize the Notify arguments.
    let (app_name, _replaces_id, _icon, summary, body_text, _actions, _hints, _timeout): (
        String, u32, String, String, String, Vec<String>, HashMap<String, zbus::zvariant::OwnedValue>, i32,
    ) = body.deserialize().ok()?;

    // The notification ID is assigned by the daemon in the reply, not in
    // the request. For monitoring, we use replaces_id or 0.
    Some(NotificationRecord {
        id: _replaces_id,
        app_name,
        summary,
        body: body_text,
        timestamp: std::time::SystemTime::now(),
    })
}

/// Parse a NotificationClosed signal: (uu) -> id, reason
fn parse_closed_message(msg: &zbus::Message) -> Option<(u32, u32)> {
    let body = msg.body();
    let (id, reason): (u32, u32) = body.deserialize().ok()?;
    Some((id, reason))
}

/// Parse an ActionInvoked signal: (us) -> id, action_key
fn parse_action_message(msg: &zbus::Message) -> Option<(u32, String)> {
    let body = msg.body();
    let (id, action_key): (u32, String) = body.deserialize().ok()?;
    Some((id, action_key))
}
```

---

## Power Management

### logind Sleep Inhibitor

```rust
// src/ecosystem/power.rs

use calloop::channel::Sender;
use std::os::unix::io::OwnedFd;
use zbus::Connection;

/// Connect to the D-Bus system bus for logind communication.
pub fn connect_system_bus() -> Result<Connection, EcosystemError> {
    let conn = zbus::blocking::Connection::system()
        .map_err(|e| EcosystemError::DbusConnect(format!("system bus: {e}")))?;
    tracing::debug!("connected to D-Bus system bus");
    Ok(conn.into())
}

/// Take a Delay sleep inhibitor from logind. This gives the compositor
/// time to run the before-sleep command and save state before the system
/// actually suspends.
///
/// logind's Inhibit method signature:
///   Inhibit(what: s, who: s, why: s, mode: s) -> fd
pub fn take_sleep_inhibitor(conn: &Connection) -> Result<OwnedFd, EcosystemError> {
    let conn = zbus::blocking::Connection::from(conn.clone());
    let reply = conn
        .call_method(
            Some("org.freedesktop.login1"),
            "/org/freedesktop/login1",
            Some("org.freedesktop.login1.Manager"),
            "Inhibit",
            &("sleep", "ai-os", "Save session state and lock screen", "delay"),
        )
        .map_err(|e| EcosystemError::LogindInhibit(format!("Inhibit call: {e}")))?;

    let body = reply.body();
    let fd: OwnedFd = body
        .deserialize()
        .map_err(|e| EcosystemError::LogindInhibit(format!("fd deserialize: {e}")))?;

    tracing::info!("logind sleep inhibitor acquired (Delay mode)");
    Ok(fd)
}

/// Subscribe to the PrepareForSleep signal from logind. When the system
/// is about to sleep, logind emits PrepareForSleep(true). On resume,
/// it emits PrepareForSleep(false).
pub fn subscribe_prepare_for_sleep(
    conn: Connection,
    event_tx: Sender<EcosystemEvent>,
) -> Result<(), EcosystemError> {
    std::thread::Builder::new()
        .name("logind-sleep-monitor".into())
        .spawn(move || {
            if let Err(e) = run_sleep_monitor(conn, event_tx) {
                tracing::error!(error = %e, "logind sleep monitor thread exited with error");
            }
        })
        .map_err(|e| EcosystemError::ThreadSpawn(format!("sleep monitor: {e}")))?;

    tracing::debug!("logind sleep monitor thread started");
    Ok(())
}

fn run_sleep_monitor(
    conn: Connection,
    event_tx: Sender<EcosystemEvent>,
) -> Result<(), EcosystemError> {
    let conn = zbus::blocking::Connection::from(conn);

    // Add match rule for PrepareForSleep signal.
    let rule = "type='signal',\
                sender='org.freedesktop.login1',\
                interface='org.freedesktop.login1.Manager',\
                member='PrepareForSleep',\
                path='/org/freedesktop/login1'";
    conn.call_method(
        Some("org.freedesktop.DBus"),
        "/org/freedesktop/DBus",
        Some("org.freedesktop.DBus"),
        "AddMatch",
        &rule,
    )
    .map_err(|e| EcosystemError::DbusMatchRule(format!("PrepareForSleep: {e}")))?;

    loop {
        let msg = match conn.receive_message() {
            Ok(msg) => msg,
            Err(e) => {
                tracing::warn!(error = %e, "logind D-Bus receive error, retrying");
                std::thread::sleep(std::time::Duration::from_secs(1));
                continue;
            }
        };

        let header = msg.header();
        let member = header.member().map(|m| m.as_str().to_string());

        if member.as_deref() == Some("PrepareForSleep") {
            let body = msg.body();
            if let Ok(going_to_sleep) = body.deserialize::<bool>() {
                if going_to_sleep {
                    let _ = event_tx.send(EcosystemEvent::PrepareForSleep);
                } else {
                    let _ = event_tx.send(EcosystemEvent::ResumeFromSleep);
                }
            }
        }
    }
}
```

### Lid Switch Handling

Lid switch events come from libinput, not D-Bus. The compositor already
processes libinput events in its input handler. Lid switch is handled as
a special input event.

```rust
// In src/input/mod.rs (existing input handler), add lid switch handling:

use smithay::backend::input::{Event, SwitchEvent, SwitchState, SwitchToggleEvent};

/// Handle lid switch events from libinput.
/// Called from process_input_event() when a switch event is received.
pub fn handle_lid_switch(state: &mut State, event: &impl SwitchToggleEvent) {
    if event.switch() != Some(smithay::backend::input::Switch::Lid) {
        return;
    }

    let closed = event.state() == SwitchState::On;
    let has_external_output = state.ai_os.output_state.outputs.len() > 1;
    let action = &state.ai_os.config.load().ecosystem.lid_switch_action;

    tracing::info!(
        closed,
        has_external_output,
        action = %action,
        "lid switch event",
    );

    match (closed, has_external_output) {
        // Lid closed, external monitor connected: disable laptop output.
        (true, true) => {
            if let Some(laptop_output) = find_laptop_output(&state.ai_os) {
                tracing::info!(output = %laptop_output, "lid closed with external monitor, disabling laptop output");
                state.ai_os.disable_output(&laptop_output);
            }
        }
        // Lid closed, no external monitor: perform configured action.
        (true, false) => match action.as_str() {
            "suspend" => {
                tracing::info!("lid closed, no external monitor, suspending");
                let _ = std::process::Command::new("systemctl")
                    .arg("suspend")
                    .status();
            }
            "lock" => {
                tracing::info!("lid closed, locking screen");
                let lock_cmd = &state.ai_os.config.load().ecosystem.before_sleep_cmd;
                let _ = std::process::Command::new("sh")
                    .args(["-c", lock_cmd])
                    .spawn();
            }
            "nothing" => {
                tracing::debug!("lid closed, action=nothing");
            }
            _ => {
                tracing::warn!(action = %action, "unknown lid switch action, defaulting to suspend");
                let _ = std::process::Command::new("systemctl")
                    .arg("suspend")
                    .status();
            }
        },
        // Lid opened: re-enable laptop output.
        (false, _) => {
            if let Some(laptop_output) = find_laptop_output(&state.ai_os) {
                tracing::info!(output = %laptop_output, "lid opened, re-enabling laptop output");
                state.ai_os.enable_output(&laptop_output);
            }
        }
    }
}

/// Heuristic to find the laptop's built-in output.
/// Built-in panels typically use eDP connectors.
fn find_laptop_output(ai_os: &AiOs) -> Option<String> {
    ai_os
        .output_state
        .outputs
        .keys()
        .find(|name| name.starts_with("eDP"))
        .cloned()
}
```

---

## NVIDIA Suspend/Resume

NVIDIA GPUs require special handling on suspend/resume because the GPU device
may be lost during suspend. The compositor handles this in the backend's DRM
re-initialization path.

```rust
// In src/backend/tty.rs, within the resume-from-sleep path:

/// Called when the compositor receives ResumeFromSleep from the ecosystem
/// manager. Re-initializes DRM and refreshes outputs.
pub fn handle_resume(&mut self, ai_os: &mut AiOs) {
    tracing::info!("resuming from sleep, re-initializing DRM");

    // Re-open the DRM device if needed (NVIDIA may have dropped it).
    if let Err(e) = self.reinit_drm() {
        tracing::error!(error = %e, "DRM re-initialization failed after resume");
        return;
    }

    // Refresh all outputs (re-scan connectors, re-apply modes).
    self.refresh_outputs(ai_os);

    // On NVIDIA, direct scanout is disabled by default to avoid
    // flickering. The config toggle `output.direct-scanout` can
    // override this, but it's opt-in.
    if self.is_nvidia {
        tracing::debug!("NVIDIA GPU detected, direct scanout remains disabled");
    }

    // Schedule a full redraw on all outputs.
    for output in ai_os.output_state.outputs.keys() {
        ai_os.queue_redraw(output);
    }

    tracing::info!("DRM re-initialized, outputs refreshed after resume");
}
```

---

## XDG Autostart Processing

```rust
// src/ecosystem/autostart.rs

use std::path::PathBuf;

/// Process XDG autostart entries from $XDG_CONFIG_HOME/autostart/ and
/// /etc/xdg/autostart/. Only starts entries that have
/// OnlyShowIn=ai-os or no OnlyShowIn/NotShowIn restriction.
pub fn process_autostart_entries() -> Result<(), EcosystemError> {
    let dirs = autostart_dirs();
    let mut started = 0u32;

    for dir in &dirs {
        let entries = match std::fs::read_dir(dir) {
            Ok(entries) => entries,
            Err(_) => continue, // Directory doesn't exist, skip
        };

        for entry in entries.flatten() {
            let path = entry.path();
            if path.extension().map_or(true, |ext| ext != "desktop") {
                continue;
            }

            match parse_and_launch_desktop_entry(&path) {
                Ok(true) => started += 1,
                Ok(false) => {} // Skipped (not applicable to ai-os)
                Err(e) => {
                    tracing::warn!(
                        path = %path.display(),
                        error = %e,
                        "failed to process autostart entry",
                    );
                }
            }
        }
    }

    tracing::info!(count = started, "autostart entries processed");
    Ok(())
}

/// Return the list of XDG autostart directories, user first.
fn autostart_dirs() -> Vec<PathBuf> {
    let mut dirs = Vec::new();

    // User autostart directory
    if let Ok(config_home) = std::env::var("XDG_CONFIG_HOME") {
        dirs.push(PathBuf::from(config_home).join("autostart"));
    } else if let Ok(home) = std::env::var("HOME") {
        dirs.push(PathBuf::from(home).join(".config/autostart"));
    }

    // System autostart directories
    let xdg_config_dirs = std::env::var("XDG_CONFIG_DIRS")
        .unwrap_or_else(|_| "/etc/xdg".to_string());
    for dir in xdg_config_dirs.split(':') {
        dirs.push(PathBuf::from(dir).join("autostart"));
    }

    dirs
}

/// Parse a .desktop file and launch it if applicable to ai-os.
/// Returns Ok(true) if launched, Ok(false) if skipped.
fn parse_and_launch_desktop_entry(path: &std::path::Path) -> Result<bool, EcosystemError> {
    let contents = std::fs::read_to_string(path)
        .map_err(|e| EcosystemError::AutostartParse(format!("{}: {e}", path.display())))?;

    let mut exec = None;
    let mut hidden = false;
    let mut only_show_in: Option<Vec<String>> = None;
    let mut not_show_in: Option<Vec<String>> = None;

    for line in contents.lines() {
        let line = line.trim();
        if let Some(value) = line.strip_prefix("Exec=") {
            exec = Some(value.to_string());
        } else if let Some(value) = line.strip_prefix("Hidden=") {
            hidden = value.eq_ignore_ascii_case("true");
        } else if let Some(value) = line.strip_prefix("OnlyShowIn=") {
            only_show_in = Some(value.split(';').map(|s| s.trim().to_string()).collect());
        } else if let Some(value) = line.strip_prefix("NotShowIn=") {
            not_show_in = Some(value.split(';').map(|s| s.trim().to_string()).collect());
        }
    }

    // Skip if hidden
    if hidden {
        return Ok(false);
    }

    // Check OnlyShowIn/NotShowIn
    if let Some(ref only) = only_show_in {
        if !only.iter().any(|s| s == "ai-os") {
            return Ok(false);
        }
    }
    if let Some(ref not) = not_show_in {
        if not.iter().any(|s| s == "ai-os") {
            return Ok(false);
        }
    }

    let exec = match exec {
        Some(e) => e,
        None => return Ok(false),
    };

    // Strip desktop entry field codes (%f, %F, %u, %U, etc.)
    let exec_clean = strip_field_codes(&exec);

    tracing::debug!(path = %path.display(), exec = %exec_clean, "launching autostart entry");

    std::process::Command::new("sh")
        .args(["-c", &exec_clean])
        .stdin(std::process::Stdio::null())
        .stdout(std::process::Stdio::null())
        .stderr(std::process::Stdio::null())
        .spawn()
        .map_err(|e| EcosystemError::AutostartLaunch(format!("{exec_clean}: {e}")))?;

    Ok(true)
}

/// Remove desktop entry field codes (%f, %F, %u, %U, %d, %D, %n, %N,
/// %i, %c, %k, %v, %m) from an Exec value.
fn strip_field_codes(exec: &str) -> String {
    let mut result = String::with_capacity(exec.len());
    let mut chars = exec.chars().peekable();

    while let Some(ch) = chars.next() {
        if ch == '%' {
            if let Some(&next) = chars.peek() {
                if "fFuUdDnNickvm".contains(next) {
                    chars.next(); // consume the field code character
                    continue;
                }
            }
        }
        result.push(ch);
    }

    result.trim().to_string()
}
```

---

## Ecosystem Tool Compatibility Matrix

The compositor interacts with ecosystem tools solely through standard Wayland
protocols and D-Bus. No custom IPC is needed.

| Tool                        | Protocol                       | Integration Point                          |
| --------------------------- | ------------------------------ | ------------------------------------------ |
| foot / alacritty            | Wayland client                 | xdg_wm_base                                |
| fuzzel / wofi               | Layer-shell                    | wlr-layer-shell-unstable-v1                |
| mako / dunst                | Layer-shell + D-Bus            | wlr-layer-shell + Notifications            |
| swaylock                    | ext-session-lock-v1            | Session lock protocol                      |
| grim + slurp                | ext-image-copy-capture         | Screenshot capture                         |
| wl-screenrec                | ext-image-copy-capture         | Screen recording                           |
| swaybg                      | Layer-shell (background)       | wlr-layer-shell                            |
| waybar                      | Layer-shell (top) + D-Bus      | wlr-layer-shell + SNI                      |
| cliphist + wl-clipboard     | wlr-data-control               | Clipboard access                           |
| wlsunset / gammastep        | wlr-gamma-control-v1           | Color temperature                          |
| swayidle / hypridle         | ext-idle-notify-v1             | Idle detection                             |
| xwayland-satellite          | xdg_wm_base + viewporter       | X11 compatibility                          |
| xdg-desktop-portal-luminous / xdg-desktop-portal-wlr | D-Bus + ext-image-copy-capture / wlr-screencopy | Screenshot/ScreenCast portals with runtime fallback |
| polkit-gnome-agent          | D-Bus                          | Privilege escalation UI                    |
| Electron apps               | Wayland client (Ozone)         | xdg_wm_base (ELECTRON_OZONE_PLATFORM_HINT) |
| Gamescope                   | Nested Wayland compositor      | Standard protocols                         |

---

## Integration with Compositor

### Startup Hook

```rust
// In ai-os-compositor/src/main.rs, after Wayland socket creation:

use calloop::channel::channel;

// Create ecosystem event channel.
let (eco_tx, eco_rx) = channel::<EcosystemEvent>();

// Insert the channel receiver into the calloop event loop.
event_loop
    .handle()
    .insert_source(eco_rx, |event, _metadata, state| {
        if let calloop::channel::Event::Msg(eco_event) = event {
            state.ai_os.ecosystem.handle_event(eco_event);

            // Sync notification state to DesktopState for FUSE.
            let notifications: Vec<_> = state
                .ai_os
                .ecosystem
                .notifications()
                .iter()
                .map(|n| crate::types::NotificationInfo {
                    id: n.id,
                    app_name: n.app_name.clone(),
                    summary: n.summary.clone(),
                    body: n.body.clone(),
                })
                .collect();
            state.ai_os.update_desktop_notifications(notifications);
        }
    })
    .expect("failed to insert ecosystem channel into event loop");

// Create the ecosystem manager.
let config = state.ai_os.config.load();
let mut ecosystem = EcosystemManager::new(
    eco_tx,
    &config.ecosystem.before_sleep_cmd,
    config.a11y.dark_mode,
);

// Run the startup sequence.
let wayland_display = std::env::var("WAYLAND_DISPLAY")
    .expect("WAYLAND_DISPLAY not set after socket creation");
ecosystem
    .startup(&wayland_display, &config.ecosystem)
    .expect("ecosystem startup failed");

state.ai_os.ecosystem = ecosystem;
```

### Shutdown Hook

```rust
// In ai-os-compositor/src/signals.rs, in the SIGTERM/clean shutdown handler:

fn handle_shutdown(state: &mut State) {
    tracing::info!("shutting down compositor");

    // Save session state.
    if let Err(e) = state.ai_os.session.save() {
        tracing::warn!(error = %e, "session save on shutdown failed");
    }

    // Shut down ecosystem integration (stops session target, drops inhibitor).
    state.ai_os.ecosystem.shutdown();

    // Stop the event loop.
    state.ai_os.stop_signal.stop();
}
```

### Config Reload Hook

```rust
// In the config reload handler (SIGHUP or ai-os-ctl reload):

fn handle_config_reload(state: &mut State) {
    let config = state.ai_os.config.load();

    // If dark mode changed, notify applications via the Settings portal.
    let new_dark_mode = config.a11y.dark_mode;
    if state.ai_os.ecosystem.dark_mode != new_dark_mode {
        state.ai_os.ecosystem.dark_mode = new_dark_mode;

        if let Some(ref conn) = state.ai_os.ecosystem.dbus_session {
            let conn_blocking = zbus::blocking::Connection::from(conn.clone());
            if let Err(e) = crate::ecosystem::portal::notify_color_scheme_changed(
                &conn_blocking,
                new_dark_mode,
            ) {
                tracing::warn!(error = %e, "failed to emit color-scheme change");
            }
        }
    }
}
```

---

## Error Types

```rust
// src/ecosystem/mod.rs (alongside EcosystemManager)

#[derive(Debug, thiserror::Error)]
pub enum EcosystemError {
    #[error("systemd command failed: {0}")]
    SystemdCommand(String),
    #[error("D-Bus connection failed: {0}")]
    DbusConnect(String),
    #[error("D-Bus object registration failed: {0}")]
    DbusRegister(String),
    #[error("D-Bus match rule failed: {0}")]
    DbusMatchRule(String),
    #[error("D-Bus signal emission failed: {0}")]
    DbusSignal(String),
    #[error("logind inhibitor failed: {0}")]
    LogindInhibit(String),
    #[error("thread spawn failed: {0}")]
    ThreadSpawn(String),
    #[error("autostart entry parse failed: {0}")]
    AutostartParse(String),
    #[error("autostart entry launch failed: {0}")]
    AutostartLaunch(String),
}
```

---

## Testing Strategy

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_strip_field_codes() {
        assert_eq!(
            strip_field_codes("firefox %u"),
            "firefox"
        );
        assert_eq!(
            strip_field_codes("code %F --new-window"),
            "code --new-window"
        );
        assert_eq!(
            strip_field_codes("nautilus %U"),
            "nautilus"
        );
        // Percent literal (not a field code)
        assert_eq!(
            strip_field_codes("echo 100%"),
            "echo 100%"
        );
        assert_eq!(
            strip_field_codes("no-codes-here"),
            "no-codes-here"
        );
    }

    #[test]
    fn test_autostart_dirs_always_nonempty() {
        // Even without XDG_CONFIG_HOME, we should get /etc/xdg/autostart.
        let dirs = autostart_dirs();
        assert!(!dirs.is_empty());
    }

    #[test]
    fn test_ecosystem_config_defaults() {
        let config = EcosystemConfig::default();
        assert_eq!(config.cursor_size, 24);
        assert_eq!(config.before_sleep_cmd, "swaylock");
        assert!(!config.dark_mode);
    }

    #[test]
    fn test_portal_color_scheme_values() {
        let portal = SettingsPortal::new(false);
        assert_eq!(portal.color_scheme(), COLOR_SCHEME_NO_PREFERENCE);

        let portal = SettingsPortal::new(true);
        assert_eq!(portal.color_scheme(), COLOR_SCHEME_PREFER_DARK);
    }

    #[test]
    fn test_portal_read_all_empty_namespaces() {
        // Empty namespaces = return everything.
        let portal = SettingsPortal::new(true);
        let result = portal.read_all(vec![]).unwrap();
        assert!(result.contains_key("org.freedesktop.appearance"));
        let appearance = &result["org.freedesktop.appearance"];
        assert!(appearance.contains_key("color-scheme"));
    }

    #[test]
    fn test_portal_read_all_filtered() {
        let portal = SettingsPortal::new(false);
        // Request only a namespace that doesn't match.
        let result = portal.read_all(vec!["org.gnome.desktop.interface".into()]).unwrap();
        assert!(!result.contains_key("org.freedesktop.appearance"));
    }

    #[test]
    fn test_portal_read_specific_key() {
        let portal = SettingsPortal::new(true);
        let value = portal.read("org.freedesktop.appearance", "color-scheme").unwrap();
        // Should be COLOR_SCHEME_PREFER_DARK (1).
        let scheme: u32 = value.try_into().unwrap();
        assert_eq!(scheme, 1);
    }

    #[test]
    fn test_portal_read_unknown_key() {
        let portal = SettingsPortal::new(false);
        let result = portal.read("org.freedesktop.appearance", "nonexistent");
        assert!(result.is_err());
    }

    #[test]
    fn test_notification_record_creation() {
        let record = NotificationRecord {
            id: 42,
            app_name: "firefox".into(),
            summary: "Download complete".into(),
            body: "file.zip has finished downloading".into(),
            timestamp: std::time::SystemTime::now(),
        };
        assert_eq!(record.id, 42);
        assert_eq!(record.app_name, "firefox");
    }

    #[test]
    fn test_ecosystem_manager_event_handling() {
        let (tx, _rx) = calloop::channel::channel();
        let mut mgr = EcosystemManager::new(tx, "swaylock", false);

        // Post a notification.
        mgr.handle_event(EcosystemEvent::NotificationPosted(NotificationRecord {
            id: 1,
            app_name: "test".into(),
            summary: "Test".into(),
            body: "body".into(),
            timestamp: std::time::SystemTime::now(),
        }));
        assert_eq!(mgr.notifications().len(), 1);

        // Post another.
        mgr.handle_event(EcosystemEvent::NotificationPosted(NotificationRecord {
            id: 2,
            app_name: "test2".into(),
            summary: "Test2".into(),
            body: "body2".into(),
            timestamp: std::time::SystemTime::now(),
        }));
        assert_eq!(mgr.notifications().len(), 2);

        // Close the first.
        mgr.handle_event(EcosystemEvent::NotificationClosed { id: 1, reason: 2 });
        assert_eq!(mgr.notifications().len(), 1);
        assert_eq!(mgr.notifications()[0].id, 2);
    }

    // Integration tests requiring D-Bus are in tests/ecosystem_integration.rs
    // and use the `dbus-test-harness` pattern:
    //
    // #[test]
    // #[ignore] // Requires running D-Bus session
    // fn test_settings_portal_on_dbus() { ... }
    //
    // #[test]
    // #[ignore] // Requires running logind
    // fn test_sleep_inhibitor() { ... }
}
```

---

## Implementation Milestones

| Milestone            | What's Built                                              | What Works                                                  |
| -------------------- | --------------------------------------------------------- | ----------------------------------------------------------- |
| M2b-1: Environment   | `environment.rs`, `EcosystemConfig`                       | Session env vars set on startup (XDG, cursor, IM, Electron) |
| M2b-2: Systemd       | `session.rs`, systemd unit file, desktop entry            | `ai-os-session.target` starts/stops, portals activate       |
| M2b-3: Portal config | `ai-os-luminous.portal`, `ai-os-wlr.portal`, generated `ai-os-portals.conf` | Portal backend selected at runtime (luminous -> wlr fallback) |
| M2b-4: Settings      | `portal.rs`, `SettingsPortal`                             | Apps read dark mode via `org.freedesktop.appearance`        |
| M2b-5: Notifications | `notifications.rs`, D-Bus monitor thread                  | Notifications captured in DesktopState, visible in FUSE     |
| M2b-6: Power         | `power.rs`, sleep inhibitor, PrepareForSleep              | Screen locks before sleep, session saved, clean resume      |
| M2b-7: Lid switch    | Lid switch handler in input module                        | Lid close suspends or disables output based on config       |
| M2b-8: Autostart     | `autostart.rs`, XDG autostart processing                  | User autostart entries launch at session start              |
| M2b-9: Integration   | `mod.rs` orchestration, calloop channel, compositor hooks | Full startup/shutdown lifecycle, config reload propagation  |
