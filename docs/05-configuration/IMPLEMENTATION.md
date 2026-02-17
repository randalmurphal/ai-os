# 05-configuration: Implementation Guide

This document provides implementation-level detail for the configuration
subsystem. It takes the architectural decisions from `ARCHITECTURE.md` and
translates them into concrete Rust module structures, KDL schema definitions
with `knus` derives, source directive expansion, live reload via `notify` and
SIGHUP, generation management, ArcSwap-based broadcasting, and validation
diagnostics via `miette`.

**Crates:** `knus` 3.3.1 (KDL parsing with derive macros), `notify` 7.0
(inotify file watching), `arc-swap` 1.7 (lock-free config broadcasting),
`miette` 7 (source-annotated error diagnostics), `glob` 0.3 (source directive
pattern expansion).

---

## Module Structure

```
crates/ai-os-config/
  Cargo.toml
  src/
    lib.rs           # Public API: ConfigManager struct, re-exports
    schema.rs        # Config struct hierarchy with knus derives (~600 lines)
    parser.rs        # Parse, source expansion, validation (~300 lines)
    watcher.rs       # File watcher, SIGHUP handler, reload logic (~250 lines)
    generations.rs   # Config generation management (~150 lines)
    error.rs         # ConfigError with miette diagnostics (~100 lines)
```

Estimated total: ~1,400-1,800 lines for the `ai-os-config` crate.

---

## Dependencies

```toml
[package]
name = "ai-os-config"
version = "0.1.0"
edition = "2021"

[dependencies]
ai-os-types = { path = "../ai-os-types" }
knus = "3.3"
miette = { version = "7", features = ["fancy"] }
glob = "0.3"
notify = "7"
arc-swap = "1.7"
serde = { version = "1", features = ["derive"] }
tracing = "0.1"
thiserror = "2"
```

The `knus` crate is the maintained fork of `knuffel` (unmaintained since April
2023). It provides `#[derive(knus::Decode)]` for type-safe KDL parsing with
zero boilerplate -- the same approach Niri uses. `miette` with the `fancy`
feature enables colored, source-annotated error output for config validation.

---

## Core Struct: ConfigManager

```rust
// src/lib.rs

use arc_swap::ArcSwap;
use notify::RecommendedWatcher;
use std::path::PathBuf;
use std::sync::Arc;

pub use crate::error::ConfigError;
pub use crate::generations::GenerationInfo;
pub use crate::schema::Config;

mod error;
mod generations;
mod parser;
mod schema;
mod watcher;

pub struct ConfigManager {
    /// Current config, atomically swappable for lock-free reads.
    config_state: Arc<ArcSwap<Config>>,
    /// File system watcher for config files.
    watcher: RecommendedWatcher,
    /// All paths currently being watched (main config + source'd files).
    watch_paths: Vec<PathBuf>,
    /// Directory for numbered config generation snapshots.
    generation_dir: PathBuf,
    /// Maximum number of config generations to retain.
    max_generations: usize,
}
```

---

## Public API

```rust
// src/lib.rs

impl ConfigManager {
    /// Load config and start watching for changes.
    /// Searches: ~/.config/ai-os/config.kdl -> /etc/ai-os/config.kdl -> compiled-in default.
    /// Returns ConfigManager and a calloop channel receiver for reload notifications.
    pub fn new(
        config_state: Arc<ArcSwap<Config>>,
        reload_tx: calloop::channel::Sender<Arc<Config>>,
    ) -> Result<Self, ConfigError>;

    /// Force a reload: re-read, re-parse, validate, swap, notify.
    /// Called on SIGHUP or inotify event.
    pub fn reload(&mut self) -> Result<(), ConfigError>;

    /// Validate a config file without applying it. Used by `ai-os --validate-config`.
    /// Returns Ok(()) on success, or a miette-annotated error on failure.
    pub fn validate(path: &std::path::Path) -> Result<(), ConfigError>;

    /// Get a snapshot of the current config (lock-free read via ArcSwap).
    pub fn current(&self) -> arc_swap::Guard<Arc<Config>>;

    /// Roll back to a specific generation number.
    pub fn rollback(&mut self, generation: usize) -> Result<(), ConfigError>;

    /// List available config generations.
    pub fn list_generations(&self) -> Result<Vec<GenerationInfo>, ConfigError>;

    /// Return the path to the active config file.
    pub fn config_path(&self) -> &std::path::Path;

    /// Return the calloop event source for SIGHUP signals.
    /// The compositor registers this with its event loop.
    pub fn sighup_source() -> Result<calloop::signals::Signals, ConfigError>;
}
```

---

## Config Schema

The full config struct hierarchy, parsed from KDL via `knus::Decode` derives.
Each struct maps directly to a KDL node or section from the architecture spec.

```rust
// src/schema.rs

use std::collections::HashMap;

/// Root config document. All children are optional with sane defaults.
#[derive(Debug, Clone, knus::Decode)]
pub struct Config {
    #[knus(child, default)]
    pub input: InputConfig,
    #[knus(child, default)]
    pub cursor: CursorConfig,
    #[knus(child, default)]
    pub gestures: GestureConfig,
    #[knus(children(name = "output"))]
    pub outputs: Vec<OutputConfig>,
    #[knus(child, default)]
    pub layout: LayoutConfig,
    #[knus(child, default)]
    pub binds: BindsConfig,
    #[knus(children(name = "window-rule"))]
    pub window_rules: Vec<WindowRule>,
    #[knus(child, default)]
    pub agents: AgentConfig,
    #[knus(child, default)]
    pub animations: AnimationConfig,
    #[knus(child, default)]
    pub a11y: AccessibilityConfig,
    #[knus(children(name = "workspace"))]
    pub workspaces: Vec<WorkspaceConfig>,
    #[knus(child, default)]
    pub environment: EnvironmentConfig,
    /// Source directives -- expanded before parsing, not present in final struct.
    /// Handled at the pre-parse stage; included here so knus doesn't reject them.
    #[knus(children(name = "source"))]
    pub sources: Vec<SourceDirective>,
}

/// `source "~/.config/ai-os/conf.d/*.kdl"`
#[derive(Debug, Clone, knus::Decode)]
pub struct SourceDirective {
    #[knus(argument)]
    pub pattern: String,
}
```

### Input Configuration

```rust
// src/schema.rs (continued)

/// `input { keyboard { ... }; touchpad { ... }; mouse { ... }; ... }`
#[derive(Debug, Clone, Default, knus::Decode)]
pub struct InputConfig {
    #[knus(child, default)]
    pub keyboard: KeyboardConfig,
    #[knus(child, default)]
    pub touchpad: TouchpadConfig,
    #[knus(child, default)]
    pub mouse: MouseConfig,
    #[knus(child, default)]
    pub tablet: TabletConfig,
    /// Per-device overrides, keyed by libinput device name.
    /// e.g., `"HHKB-Classic" { xkb { layout "us"; }; }`
    #[knus(children(name = "device"))]
    pub device_overrides: Vec<DeviceOverride>,
}

#[derive(Debug, Clone, knus::Decode)]
pub struct DeviceOverride {
    #[knus(argument)]
    pub name: String,
    #[knus(child, default)]
    pub xkb: Option<XkbConfig>,
    #[knus(property, default)]
    pub accel_speed: Option<f64>,
    #[knus(property, default)]
    pub accel_profile: Option<String>,
    #[knus(property, default)]
    pub scroll_method: Option<String>,
}

#[derive(Debug, Clone, knus::Decode)]
pub struct KeyboardConfig {
    #[knus(child, default)]
    pub xkb: XkbConfig,
    #[knus(property, default = 300)]
    pub repeat_delay: u32,
    #[knus(property, default = 50)]
    pub repeat_rate: u32,
}

impl Default for KeyboardConfig {
    fn default() -> Self {
        Self {
            xkb: XkbConfig::default(),
            repeat_delay: 300,
            repeat_rate: 50,
        }
    }
}

#[derive(Debug, Clone, knus::Decode)]
pub struct XkbConfig {
    #[knus(property, default)]
    pub layout: String,
    #[knus(property, default)]
    pub variant: String,
    #[knus(property, default)]
    pub model: String,
    #[knus(property, default)]
    pub options: String,
}

impl Default for XkbConfig {
    fn default() -> Self {
        Self {
            layout: "us".to_string(),
            variant: String::new(),
            model: String::new(),
            options: String::new(),
        }
    }
}

#[derive(Debug, Clone, Default, knus::Decode)]
pub struct TouchpadConfig {
    #[knus(property, default)]
    pub natural_scroll: bool,
    #[knus(property, default)]
    pub tap: bool,
    #[knus(property, default)]
    pub dwt: bool,
    #[knus(property, default = 0.0)]
    pub accel_speed: f64,
}

#[derive(Debug, Clone, Default, knus::Decode)]
pub struct MouseConfig {
    #[knus(property, default)]
    pub accel_profile: String,
    #[knus(property, default = 0.0)]
    pub accel_speed: f64,
}

#[derive(Debug, Clone, Default, knus::Decode)]
pub struct TabletConfig {
    #[knus(property, default)]
    pub map_to_output: Option<String>,
}
```

### Cursor Configuration

```rust
// src/schema.rs (continued)

/// `cursor { theme "Adwaita"; size 24; hide-after-inactive-ms 5000; }`
#[derive(Debug, Clone, knus::Decode)]
pub struct CursorConfig {
    #[knus(property, default)]
    pub theme: String,
    #[knus(property, default = 24)]
    pub size: u32,
    #[knus(property, default = 5000)]
    pub hide_after_inactive_ms: u64,
}

impl Default for CursorConfig {
    fn default() -> Self {
        Self {
            theme: "default".to_string(),
            size: 24,
            hide_after_inactive_ms: 5000,
        }
    }
}
```

### Gesture Configuration

```rust
// src/schema.rs (continued)

/// `gestures { swipe-3-left { focus-workspace-right; }; ... }`
#[derive(Debug, Clone, Default, knus::Decode)]
pub struct GestureConfig {
    #[knus(child, default)]
    pub swipe_3_left: Option<GestureAction>,
    #[knus(child, default)]
    pub swipe_3_right: Option<GestureAction>,
    #[knus(child, default)]
    pub swipe_3_up: Option<GestureAction>,
    #[knus(child, default)]
    pub swipe_3_down: Option<GestureAction>,
    #[knus(child, default)]
    pub swipe_4_left: Option<GestureAction>,
    #[knus(child, default)]
    pub swipe_4_right: Option<GestureAction>,
    #[knus(child, default)]
    pub swipe_4_up: Option<GestureAction>,
    #[knus(child, default)]
    pub swipe_4_down: Option<GestureAction>,
}

/// A gesture action contains one or more compositor actions.
#[derive(Debug, Clone, knus::Decode)]
pub struct GestureAction {
    #[knus(children)]
    pub actions: Vec<Action>,
}
```

### Output Configuration

```rust
// src/schema.rs (continued)

/// `output "DP-1" { mode "3840x2160@144"; scale 1.5; ... }`
#[derive(Debug, Clone, knus::Decode)]
pub struct OutputConfig {
    #[knus(argument)]
    pub name: String,
    #[knus(property)]
    pub mode: Option<String>,
    #[knus(property, default = 1.0)]
    pub scale: f64,
    #[knus(property, default)]
    pub position_x: Option<i32>,
    #[knus(property, default)]
    pub position_y: Option<i32>,
    #[knus(property, default)]
    pub vrr: Option<VrrMode>,
    #[knus(property, default)]
    pub transform: Option<Transform>,
}

#[derive(Debug, Clone, Default, knus::DecodeScalar)]
pub enum VrrMode {
    #[default]
    Off,
    On,
    Fullscreen,
}

#[derive(Debug, Clone, Default, knus::DecodeScalar)]
pub enum Transform {
    #[default]
    Normal,
    #[knus(rename = "90")]
    Rotate90,
    #[knus(rename = "180")]
    Rotate180,
    #[knus(rename = "270")]
    Rotate270,
    Flipped,
    #[knus(rename = "flipped-90")]
    Flipped90,
    #[knus(rename = "flipped-180")]
    Flipped180,
    #[knus(rename = "flipped-270")]
    Flipped270,
}
```

### Layout Configuration

```rust
// src/schema.rs (continued)

/// `layout { gaps 8; struts { ... }; border { ... }; ... }`
#[derive(Debug, Clone, knus::Decode)]
pub struct LayoutConfig {
    #[knus(property, default = 8)]
    pub gaps: u32,
    #[knus(child, default)]
    pub struts: StrutsConfig,
    #[knus(child, default)]
    pub border: BorderConfig,
    #[knus(child, default)]
    pub focus_ring: FocusRingConfig,
    #[knus(child, default)]
    pub default_column_width: ColumnWidth,
    #[knus(property, default)]
    pub center_focused_column: CenterFocusedColumn,
}

impl Default for LayoutConfig {
    fn default() -> Self {
        Self {
            gaps: 8,
            struts: StrutsConfig::default(),
            border: BorderConfig::default(),
            focus_ring: FocusRingConfig::default(),
            default_column_width: ColumnWidth::default(),
            center_focused_column: CenterFocusedColumn::default(),
        }
    }
}

#[derive(Debug, Clone, Default, knus::Decode)]
pub struct StrutsConfig {
    #[knus(property, default = 0)]
    pub left: u32,
    #[knus(property, default = 0)]
    pub right: u32,
    #[knus(property, default = 0)]
    pub top: u32,
    #[knus(property, default = 0)]
    pub bottom: u32,
}

#[derive(Debug, Clone, knus::Decode)]
pub struct BorderConfig {
    #[knus(property, default = 2)]
    pub width: u32,
    #[knus(property, default)]
    pub active_color: String,
    #[knus(property, default)]
    pub inactive_color: String,
}

impl Default for BorderConfig {
    fn default() -> Self {
        Self {
            width: 2,
            active_color: "#7aa2f7".to_string(),
            inactive_color: "#565f89".to_string(),
        }
    }
}

#[derive(Debug, Clone, Default, knus::Decode)]
pub struct FocusRingConfig {
    #[knus(property, default)]
    pub off: bool,
    #[knus(property, default = 3)]
    pub width: u32,
    #[knus(property, default)]
    pub active_color: Option<String>,
    #[knus(property, default)]
    pub inactive_color: Option<String>,
}

/// `default-column-width { proportion 0.5; }` or `default-column-width { fixed 800; }`
#[derive(Debug, Clone, knus::Decode)]
pub struct ColumnWidth {
    #[knus(property, default)]
    pub proportion: Option<f64>,
    #[knus(property, default)]
    pub fixed: Option<u32>,
}

impl Default for ColumnWidth {
    fn default() -> Self {
        Self {
            proportion: Some(0.5),
            fixed: None,
        }
    }
}

#[derive(Debug, Clone, Default, knus::DecodeScalar)]
pub enum CenterFocusedColumn {
    #[default]
    Never,
    Always,
    OnOverflow,
}
```

### Keybinding Configuration

```rust
// src/schema.rs (continued)

/// `binds { "Mod+Return" { spawn "foot"; }; ... }`
#[derive(Debug, Clone, Default, knus::Decode)]
pub struct BindsConfig {
    #[knus(children)]
    pub bindings: Vec<Keybinding>,
}

/// A single keybinding: `"Mod+Return" { spawn "foot"; }`
#[derive(Debug, Clone, knus::Decode)]
pub struct Keybinding {
    /// The key combination string, e.g., "Mod+Return", "Mod+Shift+h".
    #[knus(node_name)]
    pub key: String,
    /// The actions to execute when this binding is triggered.
    #[knus(children)]
    pub actions: Vec<Action>,
}

/// A compositor action. Each variant maps to a KDL child node name.
/// knus derives DecodeScalar for unit variants, but for complex actions
/// with arguments (like `spawn`), we use a custom Decode impl.
#[derive(Debug, Clone, knus::Decode)]
pub enum Action {
    /// `spawn "foot"` or `spawn "sh" "-c" "grim -g \"$(slurp)\""`
    Spawn(SpawnAction),
    CloseWindow,
    FocusColumnLeft,
    FocusColumnRight,
    FocusWindowDown,
    FocusWindowUp,
    MoveColumnLeft,
    MoveColumnRight,
    MoveWindowToWorkspaceDown,
    MoveWindowToWorkspaceUp,
    FocusWorkspace(FocusWorkspaceAction),
    FocusWorkspaceRight,
    FocusWorkspaceLeft,
    MaximizeColumn,
    FullscreenWindow,
    ToggleOverview,
    FocusWindowMru,
    MoveWindowToOutputRight,
    MoveWindowToOutputLeft,
    FocusOutputRight,
    FocusOutputLeft,
    SetColumnWidth(SetColumnWidthAction),
    SetWindowHeight(SetWindowHeightAction),
    ToggleFloating,
    ToggleAgentOverlay,
    RevokeAllAgentCapabilities,
}

#[derive(Debug, Clone, knus::Decode)]
pub struct SpawnAction {
    #[knus(arguments)]
    pub command: Vec<String>,
}

#[derive(Debug, Clone, knus::Decode)]
pub struct FocusWorkspaceAction {
    #[knus(argument)]
    pub index: u32,
}

#[derive(Debug, Clone, knus::Decode)]
pub struct SetColumnWidthAction {
    #[knus(argument)]
    pub value: String,
}

#[derive(Debug, Clone, knus::Decode)]
pub struct SetWindowHeightAction {
    #[knus(argument)]
    pub value: String,
}
```

### Window Rules

```rust
// src/schema.rs (continued)

/// `window-rule { match app-id="^firefox$"; default-column-width { proportion 0.6; }; ... }`
#[derive(Debug, Clone, knus::Decode)]
pub struct WindowRule {
    #[knus(child)]
    pub match_criteria: WindowMatch,
    #[knus(child, default)]
    pub default_column_width: Option<ColumnWidth>,
    #[knus(property, default)]
    pub open_on_workspace: Option<String>,
    #[knus(property, default)]
    pub open_on_output: Option<String>,
    #[knus(property, default)]
    pub open_maximized: Option<bool>,
    #[knus(property, default)]
    pub open_fullscreen: Option<bool>,
    #[knus(property, default)]
    pub open_floating: Option<bool>,
}

/// `match app-id="^firefox$" title=".*"`
#[derive(Debug, Clone, knus::Decode)]
pub struct WindowMatch {
    #[knus(property, default)]
    pub app_id: Option<String>,
    #[knus(property, default)]
    pub title: Option<String>,
    #[knus(property, default)]
    pub is_focused: Option<bool>,
}
```

### Agent Configuration

```rust
// src/schema.rs (continued)

/// `agents { filesystem-mount "/desktop"; default-capabilities { ... }; ... }`
#[derive(Debug, Clone, knus::Decode)]
pub struct AgentConfig {
    #[knus(property, default)]
    pub filesystem_mount: String,
    #[knus(child, default)]
    pub default_capabilities: CapabilityConfig,
    #[knus(child, default)]
    pub status_overlay: StatusOverlayConfig,
}

impl Default for AgentConfig {
    fn default() -> Self {
        Self {
            filesystem_mount: "/desktop".to_string(),
            default_capabilities: CapabilityConfig::default(),
            status_overlay: StatusOverlayConfig::default(),
        }
    }
}

/// `default-capabilities { read "/desktop/windows/*/title"; write "/desktop/windows/*/focused"; }`
#[derive(Debug, Clone, Default, knus::Decode)]
pub struct CapabilityConfig {
    #[knus(children(name = "read"))]
    pub reads: Vec<CapabilityPath>,
    #[knus(children(name = "write"))]
    pub writes: Vec<CapabilityPath>,
}

#[derive(Debug, Clone, knus::Decode)]
pub struct CapabilityPath {
    #[knus(argument)]
    pub path: String,
}

/// `status-overlay { position "top-right"; opacity 0.8; }`
#[derive(Debug, Clone, knus::Decode)]
pub struct StatusOverlayConfig {
    #[knus(property, default)]
    pub position: OverlayPosition,
    #[knus(property, default = 0.8)]
    pub opacity: f64,
}

impl Default for StatusOverlayConfig {
    fn default() -> Self {
        Self {
            position: OverlayPosition::default(),
            opacity: 0.8,
        }
    }
}

#[derive(Debug, Clone, Default, knus::DecodeScalar)]
pub enum OverlayPosition {
    #[default]
    TopRight,
    TopLeft,
    BottomRight,
    BottomLeft,
}
```

### Animation Configuration

```rust
// src/schema.rs (continued)

/// `animations { workspace-switch { spring ...; }; window-open { duration-ms 150; ... }; }`
#[derive(Debug, Clone, knus::Decode)]
pub struct AnimationConfig {
    #[knus(child, default)]
    pub workspace_switch: SpringAnimation,
    #[knus(child, default)]
    pub horizontal_view_movement: SpringAnimation,
    #[knus(child, default)]
    pub window_open: EasingAnimation,
    #[knus(child, default)]
    pub window_close: EasingAnimation,
}

impl Default for AnimationConfig {
    fn default() -> Self {
        Self {
            workspace_switch: SpringAnimation {
                damping_ratio: 1.0,
                stiffness: 1000.0,
                epsilon: 0.001,
            },
            horizontal_view_movement: SpringAnimation {
                damping_ratio: 1.0,
                stiffness: 800.0,
                epsilon: 0.001,
            },
            window_open: EasingAnimation {
                duration_ms: 150,
                curve: EasingCurve::EaseOutExpo,
            },
            window_close: EasingAnimation {
                duration_ms: 150,
                curve: EasingCurve::EaseOutQuad,
            },
        }
    }
}

/// `spring damping-ratio=1.0 stiffness=1000 epsilon=0.001`
#[derive(Debug, Clone, knus::Decode)]
pub struct SpringAnimation {
    #[knus(property, default = 1.0)]
    pub damping_ratio: f64,
    #[knus(property, default = 1000.0)]
    pub stiffness: f64,
    #[knus(property, default = 0.001)]
    pub epsilon: f64,
}

/// `duration-ms 150; curve "ease-out-expo";`
#[derive(Debug, Clone, knus::Decode)]
pub struct EasingAnimation {
    #[knus(property, default = 150)]
    pub duration_ms: u64,
    #[knus(property, default)]
    pub curve: EasingCurve,
}

#[derive(Debug, Clone, Default, knus::DecodeScalar)]
pub enum EasingCurve {
    #[default]
    EaseOutQuad,
    EaseOutCubic,
    EaseOutExpo,
    EaseInOutCubic,
    Linear,
}
```

### Accessibility Configuration

```rust
// src/schema.rs (continued)

/// `a11y { high-contrast false; reduce-motion false; ... }`
#[derive(Debug, Clone, knus::Decode)]
pub struct AccessibilityConfig {
    #[knus(property, default)]
    pub high_contrast: bool,
    #[knus(property, default)]
    pub reduce_motion: bool,
    #[knus(property, default)]
    pub dark_mode: bool,
    #[knus(property, default = 1.0)]
    pub font_scale: f64,
    #[knus(child, default)]
    pub focus_indicator: FocusIndicatorConfig,
}

impl Default for AccessibilityConfig {
    fn default() -> Self {
        Self {
            high_contrast: false,
            reduce_motion: false,
            dark_mode: false,
            font_scale: 1.0,
            focus_indicator: FocusIndicatorConfig::default(),
        }
    }
}

/// `focus-indicator { width 3; color "#ff0000"; }`
#[derive(Debug, Clone, knus::Decode)]
pub struct FocusIndicatorConfig {
    #[knus(property, default = 3)]
    pub width: u32,
    #[knus(property, default)]
    pub color: String,
}

impl Default for FocusIndicatorConfig {
    fn default() -> Self {
        Self {
            width: 3,
            color: "#ff0000".to_string(),
        }
    }
}
```

### Workspace and Environment Configuration

```rust
// src/schema.rs (continued)

/// `workspace "main"` or `workspace "browser" { open-on-output "DP-1"; }`
#[derive(Debug, Clone, knus::Decode)]
pub struct WorkspaceConfig {
    #[knus(argument)]
    pub name: String,
    #[knus(property, default)]
    pub open_on_output: Option<String>,
}

/// `environment { "XDG_CURRENT_DESKTOP" "ai-os"; ... }`
#[derive(Debug, Clone, Default, knus::Decode)]
pub struct EnvironmentConfig {
    #[knus(children)]
    pub vars: Vec<EnvVar>,
}

/// `"XDG_CURRENT_DESKTOP" "ai-os"`
#[derive(Debug, Clone, knus::Decode)]
pub struct EnvVar {
    #[knus(node_name)]
    pub key: String,
    #[knus(argument)]
    pub value: String,
}

impl EnvironmentConfig {
    /// Convert to a HashMap for easy lookup.
    pub fn to_map(&self) -> HashMap<String, String> {
        self.vars.iter().map(|v| (v.key.clone(), v.value.clone())).collect()
    }
}
```

---

## Source Directive Expansion

Before parsing the full config, source directives are expanded inline. This
is a pre-parse step that resolves glob patterns and concatenates file contents,
producing a single KDL text blob for `knus::parse`.

```rust
// src/parser.rs

use crate::error::ConfigError;
use crate::schema::Config;
use std::path::{Path, PathBuf};

/// Result of source expansion: the merged KDL text and all file paths involved.
struct ExpandedConfig {
    /// Merged KDL text with source directives replaced by file contents.
    text: String,
    /// All file paths that contributed to this config (for watching).
    paths: Vec<PathBuf>,
}

/// Expand `source "pattern"` directives in a KDL config file.
/// This is a text-level operation, not a parsed-tree operation.
/// Source directives must appear at the top level, one per line.
fn expand_sources(config_path: &Path) -> Result<ExpandedConfig, ConfigError> {
    let base_dir = config_path
        .parent()
        .unwrap_or(Path::new("."));

    let text = std::fs::read_to_string(config_path)
        .map_err(|e| ConfigError::ReadFailed {
            path: config_path.to_path_buf(),
            source: e,
        })?;

    let mut paths = vec![config_path.to_path_buf()];
    let mut merged = String::with_capacity(text.len());

    for line in text.lines() {
        let trimmed = line.trim();
        if let Some(rest) = trimmed.strip_prefix("source ") {
            // Extract the quoted pattern: source "path/glob"
            let pattern = rest.trim().trim_matches('"');
            let resolved = resolve_source_pattern(base_dir, pattern);
            let matched_paths = expand_glob(&resolved)?;

            if matched_paths.is_empty() {
                tracing::warn!(
                    pattern = pattern,
                    "source directive matched no files"
                );
            }

            for source_path in &matched_paths {
                let source_text = std::fs::read_to_string(source_path)
                    .map_err(|e| ConfigError::ReadFailed {
                        path: source_path.clone(),
                        source: e,
                    })?;
                merged.push_str(&source_text);
                merged.push('\n');
                paths.push(source_path.clone());
            }
        } else {
            merged.push_str(line);
            merged.push('\n');
        }
    }

    Ok(ExpandedConfig { text: merged, paths })
}

/// Resolve a source pattern relative to the config file's directory.
/// Handles `~` expansion for home directory.
fn resolve_source_pattern(base_dir: &Path, pattern: &str) -> String {
    if pattern.starts_with('/') {
        pattern.to_string()
    } else if let Some(rest) = pattern.strip_prefix("~/") {
        if let Some(home) = std::env::var_os("HOME") {
            Path::new(&home).join(rest).to_string_lossy().to_string()
        } else {
            pattern.to_string()
        }
    } else {
        base_dir.join(pattern).to_string_lossy().to_string()
    }
}

/// Expand a glob pattern into a sorted list of matching file paths.
fn expand_glob(pattern: &str) -> Result<Vec<PathBuf>, ConfigError> {
    let mut paths: Vec<PathBuf> = glob::glob(pattern)
        .map_err(|e| ConfigError::GlobPattern {
            pattern: pattern.to_string(),
            source: e,
        })?
        .filter_map(|entry| match entry {
            Ok(path) if path.is_file() => Some(path),
            Ok(_) => None,
            Err(e) => {
                tracing::warn!(error = %e, "glob entry error, skipping");
                None
            }
        })
        .collect();

    // Sort for deterministic include order
    paths.sort();
    Ok(paths)
}
```

---

## Config Parsing and Validation

Parsing uses `knus::parse` to convert the expanded KDL text into the typed
`Config` struct. Validation applies semantic checks that cannot be expressed
in the schema derives alone.

```rust
// src/parser.rs (continued)

/// Config file search order.
const USER_CONFIG: &str = ".config/ai-os/config.kdl";
const SYSTEM_CONFIG: &str = "/etc/ai-os/config.kdl";

/// Locate the config file, searching user dir then system dir.
pub fn find_config_path() -> Option<PathBuf> {
    // 1. User config: ~/.config/ai-os/config.kdl
    if let Some(home) = std::env::var_os("HOME") {
        let user_path = Path::new(&home).join(USER_CONFIG);
        if user_path.exists() {
            return Some(user_path);
        }
    }

    // 2. System config: /etc/ai-os/config.kdl
    let system_path = PathBuf::from(SYSTEM_CONFIG);
    if system_path.exists() {
        return Some(system_path);
    }

    // 3. No config file found -- caller uses compiled-in default
    None
}

/// Parse a config file: expand sources, parse KDL, validate.
/// Returns the parsed Config and all file paths involved (for watching).
pub fn parse_config(config_path: &Path) -> Result<(Config, Vec<PathBuf>), ConfigError> {
    let expanded = expand_sources(config_path)?;
    let filename = config_path.to_string_lossy().to_string();

    let config: Config = knus::parse(&filename, &expanded.text)
        .map_err(|e| ConfigError::ParseFailed {
            path: config_path.to_path_buf(),
            message: format!("{e}"),
            source_text: expanded.text.clone(),
            filename: filename.clone(),
        })?;

    validate_config(&config)?;

    Ok((config, expanded.paths))
}

/// Parse from text directly (used for compiled-in default and testing).
pub fn parse_config_text(filename: &str, text: &str) -> Result<Config, ConfigError> {
    let config: Config = knus::parse(filename, text)
        .map_err(|e| ConfigError::ParseFailed {
            path: PathBuf::from(filename),
            message: format!("{e}"),
            source_text: text.to_string(),
            filename: filename.to_string(),
        })?;

    validate_config(&config)?;
    Ok(config)
}

/// Semantic validation that goes beyond schema parsing.
fn validate_config(config: &Config) -> Result<(), ConfigError> {
    let mut errors: Vec<String> = Vec::new();

    // Validate keybinding key strings are parseable
    for binding in &config.binds.bindings {
        if let Err(e) = validate_key_string(&binding.key) {
            errors.push(format!("invalid keybinding \"{}\": {}", binding.key, e));
        }
    }

    // Validate window rule regexes compile
    for (i, rule) in config.window_rules.iter().enumerate() {
        if let Some(ref pattern) = rule.match_criteria.app_id {
            if regex_lite::Regex::new(pattern).is_err() {
                errors.push(format!(
                    "window-rule[{}]: invalid app-id regex \"{}\"",
                    i, pattern
                ));
            }
        }
        if let Some(ref pattern) = rule.match_criteria.title {
            if regex_lite::Regex::new(pattern).is_err() {
                errors.push(format!(
                    "window-rule[{}]: invalid title regex \"{}\"",
                    i, pattern
                ));
            }
        }
    }

    // Validate output scale is positive
    for output in &config.outputs {
        if output.scale <= 0.0 {
            errors.push(format!(
                "output \"{}\": scale must be positive, got {}",
                output.name, output.scale
            ));
        }
    }

    // Validate animation parameters
    if config.animations.workspace_switch.stiffness <= 0.0 {
        errors.push("animations.workspace-switch: stiffness must be positive".to_string());
    }
    if config.animations.workspace_switch.damping_ratio <= 0.0 {
        errors.push("animations.workspace-switch: damping-ratio must be positive".to_string());
    }

    // Validate accessibility font scale
    if config.a11y.font_scale <= 0.0 || config.a11y.font_scale > 10.0 {
        errors.push(format!(
            "a11y.font-scale must be between 0.0 (exclusive) and 10.0, got {}",
            config.a11y.font_scale
        ));
    }

    // Validate column width: exactly one of proportion or fixed
    if let Some(p) = config.layout.default_column_width.proportion {
        if !(0.0..=1.0).contains(&p) {
            errors.push(format!(
                "layout.default-column-width: proportion must be 0.0..=1.0, got {}",
                p
            ));
        }
    }

    if !errors.is_empty() {
        return Err(ConfigError::ValidationFailed { errors });
    }

    Ok(())
}

/// Validate a key combination string. Returns Ok if parseable.
/// Format: "Mod+Shift+key" where modifiers are Mod, Shift, Ctrl, Alt, Super.
fn validate_key_string(key: &str) -> Result<(), String> {
    let parts: Vec<&str> = key.split('+').collect();
    if parts.is_empty() {
        return Err("empty key string".to_string());
    }

    let known_modifiers = ["Mod", "Shift", "Ctrl", "Alt", "Super"];

    // Last part should be the key itself (not a modifier), unless it's
    // a modifier-only binding (unusual but valid).
    for part in &parts[..parts.len().saturating_sub(1)] {
        if !known_modifiers.contains(part) {
            return Err(format!("unknown modifier \"{}\"", part));
        }
    }

    // The final part is the key name -- accept anything non-empty
    if parts.last().map_or(true, |p| p.is_empty()) {
        return Err("key string ends with '+'".to_string());
    }

    Ok(())
}
```

---

## Live Reload

The watcher module manages inotify watches on all config files and handles
SIGHUP as an alternative reload trigger. On any change, the full config is
re-parsed and validated. Success triggers an atomic swap; failure logs the
error and retains the previous config.

```rust
// src/watcher.rs

use crate::error::ConfigError;
use crate::generations;
use crate::parser;
use crate::schema::Config;
use arc_swap::ArcSwap;
use notify::{RecommendedWatcher, RecursiveMode, Watcher};
use std::path::{Path, PathBuf};
use std::sync::Arc;
use std::time::Duration;

/// Debounce interval for inotify events. Multiple rapid writes (e.g., from
/// editors doing write-rename) are collapsed into a single reload.
const DEBOUNCE_MS: u64 = 100;

/// Create the file watcher and register initial watch paths.
/// Returns the watcher and a calloop channel source for reload events.
pub fn create_watcher(
    config_path: PathBuf,
    watch_paths: &[PathBuf],
    config_state: Arc<ArcSwap<Config>>,
    reload_tx: calloop::channel::Sender<Arc<Config>>,
    generation_dir: PathBuf,
    max_generations: usize,
) -> Result<RecommendedWatcher, ConfigError> {
    // Channel for watcher -> reload logic communication
    let (fs_tx, fs_rx) = std::sync::mpsc::channel();

    let mut watcher = RecommendedWatcher::new(
        move |event: Result<notify::Event, notify::Error>| {
            if let Ok(event) = event {
                match event.kind {
                    notify::EventKind::Modify(_)
                    | notify::EventKind::Create(_)
                    | notify::EventKind::Remove(_) => {
                        let _ = fs_tx.send(event);
                    }
                    _ => {}
                }
            }
        },
        notify::Config::default(),
    )
    .map_err(|e| ConfigError::WatcherInit(e.to_string()))?;

    // Watch all paths (main config + sourced files)
    for path in watch_paths {
        if let Err(e) = watcher.watch(path, RecursiveMode::NonRecursive) {
            tracing::warn!(
                path = %path.display(),
                error = %e,
                "failed to watch config file"
            );
        }
    }

    // Spawn the debounce + reload thread
    std::thread::Builder::new()
        .name("config-watcher".to_string())
        .spawn(move || {
            reload_loop(fs_rx, config_path, config_state, reload_tx, generation_dir, max_generations);
        })
        .map_err(|e| ConfigError::WatcherInit(e.to_string()))?;

    Ok(watcher)
}

/// Reload loop: debounce inotify events, re-parse, validate, swap.
fn reload_loop(
    rx: std::sync::mpsc::Receiver<notify::Event>,
    config_path: PathBuf,
    config_state: Arc<ArcSwap<Config>>,
    reload_tx: calloop::channel::Sender<Arc<Config>>,
    generation_dir: PathBuf,
    max_generations: usize,
) {
    loop {
        // Block until first event
        let Ok(_event) = rx.recv() else {
            tracing::debug!("config watcher channel closed, exiting");
            return;
        };

        // Debounce: drain any additional events within the window
        std::thread::sleep(Duration::from_millis(DEBOUNCE_MS));
        while rx.try_recv().is_ok() {}

        tracing::info!("config file changed, reloading");

        match parser::parse_config(&config_path) {
            Ok((new_config, _paths)) => {
                let new_config = Arc::new(new_config);

                // Save generation before swapping
                if let Err(e) = generations::save_generation(
                    &generation_dir,
                    &config_path,
                    max_generations,
                ) {
                    tracing::warn!(error = %e, "failed to save config generation");
                }

                // Atomic swap -- all readers see the new config immediately
                config_state.store(Arc::clone(&new_config));

                // Notify compositor via calloop channel
                if let Err(e) = reload_tx.send(new_config) {
                    tracing::error!(error = %e, "failed to send config reload notification");
                }

                tracing::info!("config reloaded successfully");
            }
            Err(e) => {
                tracing::error!(error = %e, "config reload failed, keeping previous config");
                // TODO(future): send notification to status overlay
            }
        }
    }
}

/// Update watch paths after a reload (source directives may have changed).
pub fn update_watches(
    watcher: &mut RecommendedWatcher,
    old_paths: &[PathBuf],
    new_paths: &[PathBuf],
) {
    // Unwatch paths that are no longer referenced
    for path in old_paths {
        if !new_paths.contains(path) {
            let _ = watcher.unwatch(path);
        }
    }

    // Watch new paths
    for path in new_paths {
        if !old_paths.contains(path) {
            if let Err(e) = watcher.watch(path, RecursiveMode::NonRecursive) {
                tracing::warn!(
                    path = %path.display(),
                    error = %e,
                    "failed to watch new config file"
                );
            }
        }
    }
}

/// Create a calloop event source for SIGHUP signals.
/// The compositor registers this with its event loop to trigger config reload.
pub fn sighup_source() -> Result<calloop::signals::Signals, ConfigError> {
    calloop::signals::Signals::new([libc::SIGHUP])
        .map_err(|e| ConfigError::WatcherInit(format!("SIGHUP handler: {e}")))
}
```

---

## Generation Management

Each config reload creates a numbered generation -- a timestamped copy of the
config file. This enables rollback via `ai-os-ctl config rollback [N]`.

```rust
// src/generations.rs

use crate::error::ConfigError;
use std::path::{Path, PathBuf};

#[derive(Clone, Debug)]
pub struct GenerationInfo {
    pub number: usize,
    pub path: PathBuf,
    pub timestamp: std::time::SystemTime,
    pub size_bytes: u64,
}

/// Save a numbered generation of the current config file.
pub fn save_generation(
    generation_dir: &Path,
    config_path: &Path,
    max_generations: usize,
) -> Result<PathBuf, ConfigError> {
    std::fs::create_dir_all(generation_dir)
        .map_err(|e| ConfigError::GenerationFailed(format!("create dir: {e}")))?;

    let number = next_generation_number(generation_dir)?;
    let gen_filename = format!("config-{:05}.kdl", number);
    let gen_path = generation_dir.join(&gen_filename);

    // Copy current config to generation file
    std::fs::copy(config_path, &gen_path)
        .map_err(|e| ConfigError::GenerationFailed(format!("copy: {e}")))?;

    tracing::info!(
        generation = number,
        path = %gen_path.display(),
        "config generation saved"
    );

    // Prune old generations
    prune_generations(generation_dir, max_generations)?;

    Ok(gen_path)
}

/// Load a specific generation's config text.
pub fn load_generation(
    generation_dir: &Path,
    number: usize,
) -> Result<PathBuf, ConfigError> {
    let gen_filename = format!("config-{:05}.kdl", number);
    let gen_path = generation_dir.join(&gen_filename);

    if !gen_path.exists() {
        return Err(ConfigError::GenerationNotFound(number));
    }

    Ok(gen_path)
}

/// List all available generations, sorted newest first.
pub fn list_generations(generation_dir: &Path) -> Result<Vec<GenerationInfo>, ConfigError> {
    let mut gens = Vec::new();

    let entries = std::fs::read_dir(generation_dir)
        .map_err(|e| ConfigError::GenerationFailed(format!("read dir: {e}")))?;

    for entry in entries.flatten() {
        let name = entry.file_name().to_string_lossy().to_string();
        if let Some(num_str) = name
            .strip_prefix("config-")
            .and_then(|s| s.strip_suffix(".kdl"))
        {
            if let Ok(number) = num_str.parse::<usize>() {
                let metadata = entry.metadata().ok();
                let size = metadata.as_ref().map(|m| m.len()).unwrap_or(0);
                let timestamp = metadata
                    .as_ref()
                    .and_then(|m| m.modified().ok())
                    .unwrap_or(std::time::UNIX_EPOCH);

                gens.push(GenerationInfo {
                    number,
                    path: entry.path(),
                    timestamp,
                    size_bytes: size,
                });
            }
        }
    }

    gens.sort_by(|a, b| b.number.cmp(&a.number));
    Ok(gens)
}

fn next_generation_number(generation_dir: &Path) -> Result<usize, ConfigError> {
    let mut max = 0;

    if let Ok(entries) = std::fs::read_dir(generation_dir) {
        for entry in entries.flatten() {
            let name = entry.file_name().to_string_lossy().to_string();
            if let Some(num_str) = name
                .strip_prefix("config-")
                .and_then(|s| s.strip_suffix(".kdl"))
            {
                if let Ok(num) = num_str.parse::<usize>() {
                    max = max.max(num);
                }
            }
        }
    }

    Ok(max + 1)
}

fn prune_generations(generation_dir: &Path, max: usize) -> Result<(), ConfigError> {
    let mut gens: Vec<(usize, PathBuf)> = Vec::new();

    if let Ok(entries) = std::fs::read_dir(generation_dir) {
        for entry in entries.flatten() {
            let name = entry.file_name().to_string_lossy().to_string();
            if let Some(num_str) = name
                .strip_prefix("config-")
                .and_then(|s| s.strip_suffix(".kdl"))
            {
                if let Ok(num) = num_str.parse::<usize>() {
                    gens.push((num, entry.path()));
                }
            }
        }
    }

    // Sort ascending by generation number
    gens.sort_by_key(|(num, _)| *num);

    // Delete oldest until within limit
    while gens.len() > max {
        if let Some((num, path)) = gens.first() {
            tracing::debug!(generation = num, "pruning old config generation");
            let _ = std::fs::remove_file(path);
            gens.remove(0);
        }
    }

    Ok(())
}
```

---

## ArcSwap Broadcasting

The config is published via `ArcSwap` for lock-free reads from any thread.
The calloop channel provides event-driven notification to the compositor's
main loop so subsystems can react to changes.

```rust
// src/lib.rs (ConfigManager implementation)

use calloop::channel;
use std::sync::Arc;

impl ConfigManager {
    pub fn new(
        config_state: Arc<ArcSwap<Config>>,
        reload_tx: channel::Sender<Arc<Config>>,
    ) -> Result<Self, ConfigError> {
        let generation_dir = generation_dir_path();
        let max_generations = 10;

        // Find and parse config
        let (config, watch_paths, config_path) = match parser::find_config_path() {
            Some(path) => {
                let (config, paths) = parser::parse_config(&path)?;
                (config, paths, path)
            }
            None => {
                tracing::info!("no config file found, using compiled-in default");
                let config = default_config();
                (config, Vec::new(), PathBuf::from("<default>"))
            }
        };

        // Publish initial config via ArcSwap
        config_state.store(Arc::new(config));

        // Save initial generation
        if config_path.exists() {
            let _ = generations::save_generation(
                &generation_dir,
                &config_path,
                max_generations,
            );
        }

        // Start file watcher (only if we have files to watch)
        let watcher = watcher::create_watcher(
            config_path.clone(),
            &watch_paths,
            Arc::clone(&config_state),
            reload_tx,
            generation_dir.clone(),
            max_generations,
        )?;

        Ok(Self {
            config_state,
            watcher,
            watch_paths,
            generation_dir,
            max_generations,
        })
    }

    pub fn reload(&mut self) -> Result<(), ConfigError> {
        let config_path = parser::find_config_path()
            .ok_or(ConfigError::NoConfigFile)?;

        let (new_config, new_paths) = parser::parse_config(&config_path)?;

        // Save generation
        let _ = generations::save_generation(
            &self.generation_dir,
            &config_path,
            self.max_generations,
        );

        // Update watches for changed source paths
        watcher::update_watches(&mut self.watcher, &self.watch_paths, &new_paths);
        self.watch_paths = new_paths;

        // Atomic swap
        self.config_state.store(Arc::new(new_config));

        Ok(())
    }

    pub fn validate(path: &Path) -> Result<(), ConfigError> {
        let (_config, _paths) = parser::parse_config(path)?;
        Ok(())
    }

    pub fn current(&self) -> arc_swap::Guard<Arc<Config>> {
        self.config_state.load()
    }

    pub fn rollback(&mut self, generation: usize) -> Result<(), ConfigError> {
        let gen_path = generations::load_generation(&self.generation_dir, generation)?;
        let (new_config, new_paths) = parser::parse_config(&gen_path)?;

        watcher::update_watches(&mut self.watcher, &self.watch_paths, &new_paths);
        self.watch_paths = new_paths;

        self.config_state.store(Arc::new(new_config));

        tracing::info!(generation, "rolled back to config generation");
        Ok(())
    }

    pub fn list_generations(&self) -> Result<Vec<GenerationInfo>, ConfigError> {
        generations::list_generations(&self.generation_dir)
    }

    pub fn config_path(&self) -> &Path {
        self.watch_paths
            .first()
            .map(|p| p.as_path())
            .unwrap_or(Path::new("<default>"))
    }

    pub fn sighup_source() -> Result<calloop::signals::Signals, ConfigError> {
        watcher::sighup_source()
    }
}

/// Standard generation directory path.
fn generation_dir_path() -> PathBuf {
    if let Some(data_home) = std::env::var_os("XDG_DATA_HOME") {
        PathBuf::from(data_home).join("ai-os/config-generations")
    } else if let Some(home) = std::env::var_os("HOME") {
        PathBuf::from(home).join(".local/share/ai-os/config-generations")
    } else {
        PathBuf::from("/tmp/ai-os/config-generations")
    }
}
```

---

## Config Validation CLI

The `ai-os --validate-config` flag checks config syntax and schema without
starting the compositor. Returns exit code 0 on success, 1 on failure with
miette-formatted diagnostics to stderr.

```rust
// In ai-os-compositor/src/main.rs (argument handling)

fn main() {
    let args: Vec<String> = std::env::args().collect();

    if args.contains(&"--validate-config".to_string()) {
        let path = args.iter()
            .position(|a| a == "--config")
            .and_then(|i| args.get(i + 1))
            .map(PathBuf::from)
            .or_else(|| ai_os_config::parser::find_config_path());

        match path {
            Some(path) => {
                match ai_os_config::ConfigManager::validate(&path) {
                    Ok(()) => {
                        eprintln!("config OK: {}", path.display());
                        std::process::exit(0);
                    }
                    Err(e) => {
                        // miette renders source-annotated errors automatically
                        eprintln!("{:?}", miette::Report::new(e));
                        std::process::exit(1);
                    }
                }
            }
            None => {
                eprintln!("no config file found");
                std::process::exit(1);
            }
        }
    }

    // ... normal compositor startup
}
```

---

## Default Config

A compiled-in fallback that ensures the compositor always starts, even with a
broken or missing config file. This is parsed from a static KDL string at
startup, not hardcoded struct construction, so it exercises the same code path
as file-based config.

```rust
// src/lib.rs

/// Compiled-in default config, parsed from KDL.
/// Ensures the compositor starts even with no config file.
pub fn default_config() -> Config {
    const DEFAULT_KDL: &str = r#"
input {
    keyboard {
        repeat-delay 300
        repeat-rate 50
        xkb {
            layout "us"
        }
    }
    touchpad {
        natural-scroll true
        tap true
        dwt true
    }
}

cursor {
    size 24
    hide-after-inactive-ms 5000
}

layout {
    gaps 8
    border {
        width 2
        active-color "#7aa2f7"
        inactive-color "#565f89"
    }
    default-column-width {
        proportion 0.5
    }
}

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
    "Mod+1" { focus-workspace 1; }
    "Mod+2" { focus-workspace 2; }
    "Mod+3" { focus-workspace 3; }
    "Mod+4" { focus-workspace 4; }
    "Mod+5" { focus-workspace 5; }
    "Mod+f" { maximize-column; }
    "Mod+Shift+f" { fullscreen-window; }
}

agents {
    filesystem-mount "/desktop"
    default-capabilities {
        read "/desktop/windows/*/title"
        read "/desktop/windows/*/app-id"
        read "/desktop/windows/*/geometry"
        read "/desktop/workspaces/*"
    }
}

animations {
    workspace-switch { spring damping-ratio=1.0 stiffness=1000 epsilon=0.001; }
    horizontal-view-movement { spring damping-ratio=1.0 stiffness=800 epsilon=0.001; }
    window-open { duration-ms 150; curve "ease-out-expo"; }
    window-close { duration-ms 150; curve "ease-out-quad"; }
}

environment {
    "XDG_CURRENT_DESKTOP" "ai-os"
    "XDG_SESSION_TYPE" "wayland"
}
"#;

    parser::parse_config_text("<compiled-in default>", DEFAULT_KDL)
        .expect("compiled-in default config must parse without error")
}
```

---

## Integration with Compositor

### Initialization

```rust
// In ai-os-compositor/src/main.rs

use ai_os_config::{Config, ConfigManager};
use arc_swap::ArcSwap;
use calloop::channel;
use std::sync::Arc;

fn setup_config(
    handle: &calloop::LoopHandle<'static, CompositorState>,
) -> Result<(ConfigManager, Arc<ArcSwap<Config>>), Box<dyn std::error::Error>> {
    let config_state: Arc<ArcSwap<Config>> = Arc::new(ArcSwap::from_pointee(
        ai_os_config::default_config(),
    ));

    let (reload_tx, reload_rx) = channel::channel::<Arc<Config>>();

    let config_manager = ConfigManager::new(
        Arc::clone(&config_state),
        reload_tx,
    )?;

    // Register config reload channel with calloop event loop
    handle.insert_source(reload_rx, |event, _metadata, state: &mut CompositorState| {
        if let channel::Event::Msg(new_config) = event {
            state.apply_config(&new_config);
        }
    })?;

    // Register SIGHUP handler for manual reload trigger
    let sighup = ConfigManager::sighup_source()?;
    handle.insert_source(sighup, |_signal, _metadata, state: &mut CompositorState| {
        tracing::info!("SIGHUP received, reloading config");
        if let Err(e) = state.config_manager.reload() {
            tracing::error!(error = %e, "SIGHUP config reload failed");
        }
    })?;

    Ok((config_manager, config_state))
}
```

### Applying Config Changes

```rust
// In ai-os-compositor/src/state.rs

impl CompositorState {
    /// Apply a new config to all subsystems. Called on reload.
    fn apply_config(&mut self, config: &Config) {
        // Layout: existing windows reflow to new gaps/sizes over an animation
        self.layout.update_config(
            config.layout.gaps,
            &config.layout.struts,
            &config.layout.border,
            &config.layout.default_column_width,
        );

        // Keybindings: full atomic replacement
        self.keybindings = config.binds.bindings.clone();

        // Cursor: update theme and size
        self.cursor.update_theme(&config.cursor.theme, config.cursor.size);

        // Animations: update parameters (in-flight animations keep their progress)
        self.animations.update_params(&config.animations);

        // Input: reapply keyboard repeat, touchpad settings
        self.input.update_config(&config.input);

        // Outputs: reconfigure resolution, scale, transform
        for output_config in &config.outputs {
            if let Some(output) = self.outputs.get_mut(&output_config.name) {
                output.apply_config(output_config);
            }
        }

        // Environment: set new vars (additive, does not unset removed vars)
        for var in &config.environment.vars {
            std::env::set_var(&var.key, &var.value);
        }

        tracing::info!("config applied to all subsystems");
    }
}
```

### Lock-Free Config Reads

```rust
// Any subsystem can read the current config without blocking:

fn handle_new_window(
    surface: ToplevelSurface,
    config_state: &Arc<ArcSwap<Config>>,
) {
    // ArcSwap::load returns a Guard that derefs to Arc<Config>.
    // No locks, no contention, wait-free on x86-64.
    let config = config_state.load();

    let gaps = config.layout.gaps;
    let default_width = &config.layout.default_column_width;

    // Use config values for window placement...
}
```

---

## Error Types

```rust
// src/error.rs

use std::path::PathBuf;

#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum ConfigError {
    #[error("config file not found")]
    #[diagnostic(code(ai_os::config::not_found), help("create ~/.config/ai-os/config.kdl"))]
    NoConfigFile,

    #[error("failed to read {path}")]
    #[diagnostic(code(ai_os::config::read_failed))]
    ReadFailed {
        path: PathBuf,
        #[source]
        source: std::io::Error,
    },

    #[error("config parse error in {path}: {message}")]
    #[diagnostic(code(ai_os::config::parse_failed))]
    ParseFailed {
        path: PathBuf,
        message: String,
        /// The raw KDL source text for error span rendering.
        #[source_code]
        source_text: String,
        /// The filename for display in diagnostics.
        filename: String,
    },

    #[error("config validation failed")]
    #[diagnostic(code(ai_os::config::validation_failed))]
    ValidationFailed {
        #[help]
        errors: Vec<String>,
    },

    #[error("glob pattern error for \"{pattern}\"")]
    #[diagnostic(code(ai_os::config::glob_error))]
    GlobPattern {
        pattern: String,
        #[source]
        source: glob::PatternError,
    },

    #[error("file watcher initialization failed: {0}")]
    #[diagnostic(code(ai_os::config::watcher_init))]
    WatcherInit(String),

    #[error("config generation failed: {0}")]
    #[diagnostic(code(ai_os::config::generation_failed))]
    GenerationFailed(String),

    #[error("config generation {0} not found")]
    #[diagnostic(
        code(ai_os::config::generation_not_found),
        help("use `ai-os-ctl config list-generations` to see available generations")
    )]
    GenerationNotFound(usize),
}
```

The `miette::Diagnostic` derive enables source-annotated error output. When
`knus` returns a parse error with span information, the `source_text` field
allows miette to render the error with a highlighted source snippet:

```
  x config parse error in ~/.config/ai-os/config.kdl: unexpected node "layou"
   ,-[~/.config/ai-os/config.kdl:42:1]
42 | layou {
   : ^^^^^ did you mean "layout"?
   `----
  help: check the configuration reference for valid section names
```

---

## Testing Strategy

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use crate::parser::parse_config_text;

    #[test]
    fn test_minimal_config_parses() {
        let config = parse_config_text("<test>", "").unwrap();
        assert_eq!(config.layout.gaps, 8); // default
        assert!(config.binds.bindings.is_empty());
        assert!(config.outputs.is_empty());
    }

    #[test]
    fn test_full_config_roundtrip() {
        let kdl = r#"
            input {
                keyboard {
                    repeat-delay 250
                    repeat-rate 60
                    xkb { layout "us"; options "compose:ralt"; }
                }
            }
            cursor { theme "Adwaita"; size 32; }
            layout { gaps 12; border { width 3; active-color "#ff0000"; }; }
            binds {
                "Mod+Return" { spawn "foot"; }
                "Mod+q" { close-window; }
            }
            output "DP-1" { mode "3840x2160@144"; scale 1.5; }
            workspace "main"
            workspace "browser" { open-on-output "DP-1"; }
            environment { "FOO" "bar"; }
        "#;
        let config = parse_config_text("<test>", kdl).unwrap();
        assert_eq!(config.input.keyboard.repeat_delay, 250);
        assert_eq!(config.cursor.size, 32);
        assert_eq!(config.layout.gaps, 12);
        assert_eq!(config.binds.bindings.len(), 2);
        assert_eq!(config.outputs.len(), 1);
        assert_eq!(config.outputs[0].name, "DP-1");
        assert_eq!(config.workspaces.len(), 2);
        assert_eq!(config.environment.to_map()["FOO"], "bar");
    }

    #[test]
    fn test_default_config_parses() {
        let config = crate::default_config();
        assert!(!config.binds.bindings.is_empty());
        assert_eq!(config.layout.gaps, 8);
    }

    #[test]
    fn test_invalid_config_rejected() {
        let kdl = r#"
            layout { gaps -5; }
        "#;
        // Negative gaps: knus parses the u32 field, but -5 would fail knus
        // parsing since u32 cannot be negative. This tests the knus layer.
        assert!(parse_config_text("<test>", kdl).is_err());
    }

    #[test]
    fn test_window_rule_invalid_regex() {
        let kdl = r#"
            window-rule {
                match app-id="[invalid"
            }
        "#;
        let result = parse_config_text("<test>", kdl);
        assert!(result.is_err());
    }

    #[test]
    fn test_source_expansion() {
        let dir = tempfile::tempdir().unwrap();

        // Write a main config with a source directive
        let main_config = dir.path().join("config.kdl");
        std::fs::write(&main_config, r#"
            source "conf.d/*.kdl"
            layout { gaps 16; }
        "#).unwrap();

        // Write a sourced file
        let conf_d = dir.path().join("conf.d");
        std::fs::create_dir(&conf_d).unwrap();
        std::fs::write(conf_d.join("binds.kdl"), r#"
            binds { "Mod+Return" { spawn "foot"; }; }
        "#).unwrap();

        let (config, paths) = crate::parser::parse_config(&main_config).unwrap();
        assert_eq!(config.layout.gaps, 16);
        assert_eq!(config.binds.bindings.len(), 1);
        assert_eq!(paths.len(), 2); // main + sourced file
    }

    #[test]
    fn test_source_expansion_no_matches() {
        let dir = tempfile::tempdir().unwrap();
        let main_config = dir.path().join("config.kdl");
        std::fs::write(&main_config, r#"
            source "nonexistent/*.kdl"
        "#).unwrap();

        // Should succeed with empty config (no files matched, just a warning)
        let (config, paths) = crate::parser::parse_config(&main_config).unwrap();
        assert!(config.binds.bindings.is_empty());
        assert_eq!(paths.len(), 1); // only main config
    }

    #[test]
    fn test_key_string_validation() {
        assert!(validate_key_string("Mod+Return").is_ok());
        assert!(validate_key_string("Mod+Shift+h").is_ok());
        assert!(validate_key_string("XF86AudioRaiseVolume").is_ok());
        assert!(validate_key_string("Mod+1").is_ok());
        assert!(validate_key_string("").is_err());
    }

    #[test]
    fn test_generation_management() {
        let dir = tempfile::tempdir().unwrap();
        let gen_dir = dir.path().join("generations");
        std::fs::create_dir(&gen_dir).unwrap();

        // Create a fake config to save as generations
        let config_path = dir.path().join("config.kdl");
        std::fs::write(&config_path, "layout { gaps 8; }").unwrap();

        // Save 15 generations
        for _ in 0..15 {
            generations::save_generation(&gen_dir, &config_path, 10).unwrap();
        }

        let gens = generations::list_generations(&gen_dir).unwrap();
        assert_eq!(gens.len(), 10);
        assert_eq!(gens[0].number, 15); // most recent first
        assert_eq!(gens[9].number, 6);  // oldest retained
    }

    #[test]
    fn test_arcswap_broadcast() {
        let config_state = Arc::new(ArcSwap::from_pointee(crate::default_config()));

        // Read from multiple threads simultaneously
        let handles: Vec<_> = (0..4).map(|_| {
            let state = Arc::clone(&config_state);
            std::thread::spawn(move || {
                let config = state.load();
                config.layout.gaps
            })
        }).collect();

        for handle in handles {
            assert_eq!(handle.join().unwrap(), 8);
        }
    }
}
```

---

## Implementation Milestones

| Milestone          | What's Built                                       | What Works                                                |
| ------------------ | -------------------------------------------------- | --------------------------------------------------------- |
| M2a-1: Schema      | Config struct hierarchy with knus derives          | KDL config file parsed into typed structs                 |
| M2a-2: Parser      | Source expansion, knus parsing, validation         | `source` directives expand globs, full config loads       |
| M2a-3: Defaults    | Compiled-in default config, file search order      | Compositor starts with no config file present             |
| M2a-4: Watcher     | notify inotify watches, SIGHUP handler, debounce   | Config changes detected and reloaded within 100ms         |
| M2a-5: ArcSwap     | Lock-free config broadcast, calloop channel notify | All subsystems read new config without blocking           |
| M2a-6: Generations | Numbered snapshots, pruning, rollback              | `ai-os-ctl config rollback 3` restores a previous config  |
| M2a-7: Validation  | `ai-os --validate-config` CLI flag                 | Config checked without starting compositor, miette output |
| M2a-8: Integration | Compositor wiring, per-subsystem apply_config      | Keybindings, layout, cursor update live on config change  |
