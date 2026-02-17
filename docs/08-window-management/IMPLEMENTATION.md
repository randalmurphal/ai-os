# 08-window-management: Implementation Guide

This document provides implementation-level detail for the scrolling tiling
engine subsystem. It takes the architectural decisions from `ARCHITECTURE.md`
and translates them into concrete Rust module structures, layout hierarchy,
column positioning, scrolling mechanics, spring-based animations, window rules,
overview mode, and MRU focus switching.

**Crate:** `ai-os-layout`. Derived from Niri's scrolling tiling model --
windows arrange in an infinite horizontal strip of columns, each column
containing one or more vertically-stacked tiles.

---

## Module Structure

```
crates/ai-os-layout/
  Cargo.toml
  src/
    lib.rs           # Public API: Layout struct, LayoutElement trait, re-exports
    monitor.rs       # Monitor: workspace management, switching (~400 lines)
    workspace.rs     # Workspace: dual tiling+floating layout (~500 lines)
    scrolling.rs     # ScrollingSpace: the core tiling engine (~2000 lines)
    column.rs        # Column: tile management, width modes (~600 lines)
    tile.rs          # Tile: window wrapper with animations (~400 lines)
    floating.rs      # FloatingSpace: free-form positioning (~300 lines)
    animation.rs     # Spring physics, easing curves (~300 lines)
    overview.rs      # Overview mode: zoom, thumbnails, drag (~300 lines)
    focus_ring.rs    # Focus ring / border rendering (~150 lines)
    window_rule.rs   # Window rule matching and application (~200 lines)
    options.rs       # Layout options from config (~100 lines)
    error.rs         # LayoutError type (~30 lines)
```

Estimated total: ~5,200-5,800 lines for the `ai-os-layout` crate.

---

## Dependencies

```toml
[package]
name = "ai-os-layout"
version = "0.1.0"
edition = "2021"

[dependencies]
ai-os-types = { path = "../ai-os-types" }
ai-os-config = { path = "../ai-os-config" }
arc-swap = "1.7"
ordered-float = "4"
tracing = "0.1"

[dev-dependencies]
proptest = "1"
```

The `arc-swap` dependency enables lock-free reads of `Config` for live reload.
`ordered-float` provides `OrderedFloat<f64>` for deterministic comparisons in
layout math. `proptest` is used in tests for layout invariant verification.

---

## Core Struct: Layout

```rust
// src/lib.rs

use std::rc::Rc;

pub struct Layout<W: LayoutElement> {
    /// Set of monitors (or workspace-only fallback when no outputs connected).
    monitor_set: MonitorSet<W>,
    /// Shared layout options derived from config.
    options: Rc<Options>,
    /// Whether overview mode is active.
    overview_active: bool,
    /// MRU window list. Front = most recently focused.
    mru_list: Vec<W::Id>,
}

enum MonitorSet<W: LayoutElement> {
    /// Normal operation: one or more monitors connected.
    Normal {
        monitors: Vec<Monitor<W>>,
        primary_idx: usize,
        active_monitor_idx: usize,
    },
    /// Fallback: no outputs connected, workspaces stored in limbo.
    NoOutputs {
        workspaces: Vec<Workspace<W>>,
    },
}
```

The `Layout` struct is generic over `W: LayoutElement` so that tests can
substitute a mock window type. The compositor instantiates
`Layout<MappedWindow>`.

---

## Public API

```rust
// src/lib.rs

impl<W: LayoutElement> Layout<W> {
    pub fn new(options: Rc<Options>) -> Self;

    // --- Output management ---

    /// Register a new output. Creates a monitor with one empty workspace.
    pub fn add_output(&mut self, output: Output);

    /// Remove an output. Migrates its workspaces to the primary monitor.
    pub fn remove_output(&mut self, output: &Output);

    /// Update output resolution/scale. Recalculates working area.
    pub fn update_output(&mut self, output: &Output);

    // --- Window lifecycle ---

    /// Add a window to the layout. Applies window rules, places in the
    /// appropriate workspace/column. Returns the computed geometry.
    pub fn add_window(
        &mut self,
        window: W,
        rules: &ResolvedWindowRules,
    ) -> WindowGeometry;

    /// Remove a window. Cleans up column if empty, adjusts focus.
    pub fn remove_window(&mut self, id: &W::Id);

    // --- Focus navigation ---

    pub fn focus_left(&mut self);
    pub fn focus_right(&mut self);
    pub fn focus_up(&mut self);
    pub fn focus_down(&mut self);
    pub fn focus_window_by_id(&mut self, id: &W::Id);
    pub fn focus_window_mru(&mut self);

    /// Returns the currently focused window, if any.
    pub fn focused_window(&self) -> Option<&W>;

    // --- Column/tile movement ---

    pub fn move_column_left(&mut self);
    pub fn move_column_right(&mut self);
    pub fn move_window_up(&mut self);
    pub fn move_window_down(&mut self);

    // --- Layout mutations ---

    pub fn maximize_column(&mut self);
    pub fn set_column_width(&mut self, proportion: f64);
    pub fn set_fullscreen(&mut self, id: &W::Id, fullscreen: bool);
    pub fn set_floating(&mut self, id: &W::Id, floating: bool);
    pub fn resize_window(&mut self, id: &W::Id, width: u32, height: u32);
    pub fn move_floating_window(&mut self, id: &W::Id, x: i32, y: i32);

    // --- Workspace operations ---

    pub fn move_window_to_workspace(&mut self, id: &W::Id, name: &str);
    pub fn activate_workspace(&mut self, name: &str);
    pub fn create_workspace(&mut self, name: &str) -> Result<(), LayoutError>;
    pub fn delete_workspace(&mut self, name: &str) -> Result<(), LayoutError>;

    // --- Overview ---

    pub fn toggle_overview(&mut self);
    pub fn overview_active(&self) -> bool;

    // --- Rendering ---

    /// Produce render elements for the given output. The compositor
    /// passes these to smithay's `OutputDamageTracker`.
    pub fn render_elements<R: Renderer>(
        &self,
        output: &Output,
        renderer: &mut R,
    ) -> Vec<OutputRenderElement<R>>;

    // --- Housekeeping ---

    /// Advance all animations by `dt` seconds. Called every frame.
    pub fn advance_animations(&mut self, dt: f64);

    /// Returns true if any animation is still in progress (requires rerender).
    pub fn has_active_animations(&self) -> bool;

    /// Update options from a reloaded config.
    pub fn update_options(&mut self, options: Rc<Options>);
}
```

---

## LayoutElement Trait

The window abstraction. The compositor implements this on its `MappedWindow`
type. Tests implement it on a lightweight `TestWindow`.

```rust
// src/lib.rs

pub trait LayoutElement: std::fmt::Debug {
    type Id: PartialEq + Eq + std::hash::Hash + std::fmt::Debug + Clone;

    /// Unique window identity, stable across the window's lifetime.
    fn id(&self) -> &Self::Id;

    /// Current buffer size in logical pixels.
    fn size(&self) -> Size<i32, Logical>;

    /// Request the window to resize. The surface may not honor this exactly.
    /// If `animate` is true, the tile wrapping this window will run a resize
    /// animation. `transaction` groups multiple resizes into one atomic commit.
    fn request_size(
        &mut self,
        size: Size<i32, Logical>,
        animate: bool,
        transaction: Option<Transaction>,
    );

    /// Minimum size from xdg_toplevel min_size or wl_surface constraints.
    fn min_size(&self) -> Size<i32, Logical>;

    /// Maximum size. (0,0) means unconstrained.
    fn max_size(&self) -> Size<i32, Logical>;

    /// Tell the window whether it is the active (focused) toplevel.
    fn set_activated(&mut self, active: bool);

    /// Resolved window rules (computed once on map, cached).
    fn rules(&self) -> &ResolvedWindowRules;

    /// Whether this window is a dialog (should float over parent).
    fn is_dialog(&self) -> bool;
}
```

---

## Layout Hierarchy

### Monitor

```rust
// src/monitor.rs

pub struct Monitor<W: LayoutElement> {
    /// The smithay output this monitor represents.
    output: Output,
    /// Workspaces on this monitor. Always at least one.
    workspaces: Vec<Workspace<W>>,
    /// Index of the active (visible) workspace.
    active_workspace_idx: usize,
    /// Workspace switch animation state.
    workspace_switch: WorkspaceSwitch,
    /// Options shared across the layout hierarchy.
    options: Rc<Options>,
}

enum WorkspaceSwitch {
    /// No switch in progress.
    Idle,
    /// Animated switch between two workspace indices.
    Animation {
        from_idx: usize,
        to_idx: usize,
        anim: Animation,
    },
    /// Gesture-driven switch (fractional index with momentum).
    Gesture {
        center_idx: usize,
        /// Current fractional offset from center. -0.5..0.5 range during
        /// gesture, may overshoot during momentum decay.
        current_offset: f64,
        /// Tracker for touchpad gesture velocity and momentum.
        tracker: SwipeTracker,
    },
}
```

The monitor manages workspace switching. During an animated switch, both `from`
and `to` workspaces render, with a vertical slide transition controlled by the
animation progress.

```rust
impl<W: LayoutElement> Monitor<W> {
    pub fn new(output: Output, options: Rc<Options>) -> Self {
        Self {
            output,
            workspaces: vec![Workspace::new(options.clone())],
            active_workspace_idx: 0,
            workspace_switch: WorkspaceSwitch::Idle,
            options,
        }
    }

    /// Switch to workspace at `idx` with a spring animation.
    pub fn switch_workspace(&mut self, idx: usize) {
        if idx == self.active_workspace_idx {
            return;
        }
        let from = self.active_workspace_idx;
        self.active_workspace_idx = idx;
        self.workspace_switch = WorkspaceSwitch::Animation {
            from_idx: from,
            to_idx: idx,
            anim: Animation::spring(
                0.0,
                1.0,
                0.0, // zero initial velocity
                self.options.workspace_switch_spring,
            ),
        };
    }

    /// Begin a gesture-driven workspace switch.
    pub fn gesture_workspace_switch_begin(&mut self) {
        self.workspace_switch = WorkspaceSwitch::Gesture {
            center_idx: self.active_workspace_idx,
            current_offset: 0.0,
            tracker: SwipeTracker::new(),
        };
    }

    /// Update gesture position. Returns the new fractional workspace index.
    pub fn gesture_workspace_switch_update(&mut self, delta: f64) -> f64 {
        if let WorkspaceSwitch::Gesture {
            center_idx,
            current_offset,
            tracker,
        } = &mut self.workspace_switch
        {
            tracker.push(delta);
            *current_offset += delta;
            // Clamp to valid workspace range
            let min = -(*center_idx as f64);
            let max = (self.workspaces.len() - 1 - *center_idx) as f64;
            *current_offset = current_offset.clamp(min, max);
            *center_idx as f64 + *current_offset
        } else {
            self.active_workspace_idx as f64
        }
    }

    /// End the gesture. Snap to nearest workspace with momentum.
    pub fn gesture_workspace_switch_end(&mut self) {
        if let WorkspaceSwitch::Gesture {
            center_idx,
            current_offset,
            tracker,
        } = &self.workspace_switch
        {
            let velocity = tracker.velocity();
            let current = *center_idx as f64 + *current_offset;
            // Predict landing position from velocity
            let predicted = current + velocity * 0.3;
            let target_idx = predicted.round().clamp(
                0.0,
                (self.workspaces.len() - 1) as f64,
            ) as usize;

            let from = self.active_workspace_idx;
            self.active_workspace_idx = target_idx;

            // Animate from current fractional position to target
            let progress = if from == target_idx {
                *current_offset
            } else {
                (current - from as f64) / (target_idx as f64 - from as f64)
            };
            self.workspace_switch = WorkspaceSwitch::Animation {
                from_idx: from,
                to_idx: target_idx,
                anim: Animation::spring(
                    progress,
                    1.0,
                    velocity,
                    self.options.workspace_switch_spring,
                ),
            };
        }
    }

    pub fn active_workspace(&self) -> &Workspace<W> {
        &self.workspaces[self.active_workspace_idx]
    }

    pub fn active_workspace_mut(&mut self) -> &mut Workspace<W> {
        &mut self.workspaces[self.active_workspace_idx]
    }
}
```

### Workspace

```rust
// src/workspace.rs

pub struct Workspace<W: LayoutElement> {
    /// Tiling layout: the scrolling column strip.
    tiling: ScrollingSpace<W>,
    /// Floating layout: free-form window positions.
    floating: FloatingSpace<W>,
    /// Which sub-layout is active (receives focus/input).
    floating_is_active: FloatingActive,
    /// Workspace name (None for unnamed/default workspaces).
    name: Option<String>,
    /// Output this workspace was originally created on.
    original_output: Option<String>,
    /// Options.
    options: Rc<Options>,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum FloatingActive {
    /// Tiling space has focus.
    Tiling,
    /// Floating space has focus.
    Floating,
}
```

The workspace routes operations to either the tiling or floating sub-layout
depending on `floating_is_active` and the target window type.

```rust
impl<W: LayoutElement> Workspace<W> {
    pub fn new(options: Rc<Options>) -> Self {
        Self {
            tiling: ScrollingSpace::new(options.clone()),
            floating: FloatingSpace::new(options.clone()),
            floating_is_active: FloatingActive::Tiling,
            name: None,
            original_output: None,
            options,
        }
    }

    /// Add a tile. Routes to floating or tiling based on window rules.
    pub fn add_tile(&mut self, window: W, rules: &ResolvedWindowRules) {
        if rules.open_floating.unwrap_or(false) || window.is_dialog() {
            self.floating.add_window(window);
            self.floating_is_active = FloatingActive::Floating;
        } else {
            self.tiling.add_tile(Tile::new(window, self.options.clone()));
        }
    }

    /// Remove a window by ID from whichever sub-layout contains it.
    pub fn remove_window(&mut self, id: &W::Id) -> Option<W> {
        if let Some(w) = self.tiling.remove_tile(id) {
            return Some(w);
        }
        self.floating.remove_window(id)
    }

    /// Focus navigation delegates to the active sub-layout.
    pub fn focus_left(&mut self) -> bool {
        match self.floating_is_active {
            FloatingActive::Tiling => self.tiling.focus_left(),
            FloatingActive::Floating => false,
        }
    }

    pub fn focus_right(&mut self) -> bool {
        match self.floating_is_active {
            FloatingActive::Tiling => self.tiling.focus_right(),
            FloatingActive::Floating => false,
        }
    }

    pub fn focus_up(&mut self) -> bool {
        match self.floating_is_active {
            FloatingActive::Tiling => self.tiling.focus_up(),
            FloatingActive::Floating => false,
        }
    }

    pub fn focus_down(&mut self) -> bool {
        match self.floating_is_active {
            FloatingActive::Tiling => self.tiling.focus_down(),
            FloatingActive::Floating => false,
        }
    }

    /// Toggle between tiling and floating focus.
    pub fn toggle_floating_focus(&mut self) {
        self.floating_is_active = match self.floating_is_active {
            FloatingActive::Tiling if !self.floating.is_empty() => {
                FloatingActive::Floating
            }
            FloatingActive::Floating if !self.tiling.is_empty() => {
                FloatingActive::Tiling
            }
            other => other,
        };
    }

    pub fn focused_window(&self) -> Option<&W> {
        match self.floating_is_active {
            FloatingActive::Tiling => self.tiling.focused_window(),
            FloatingActive::Floating => self.floating.focused_window(),
        }
    }

    /// Set the view size (output dimensions minus panel/gaps).
    pub fn set_view_size(&mut self, size: Size<f64, Logical>) {
        self.tiling.set_view_size(size);
        self.floating.set_view_size(size);
    }

    /// Returns true if no windows exist in either sub-layout.
    pub fn is_empty(&self) -> bool {
        self.tiling.is_empty() && self.floating.is_empty()
    }
}
```

---

## ScrollingSpace: The Core Tiling Engine

This is the heart of the window manager. It maintains a horizontal strip of
columns, each column containing vertically-stacked tiles. A view offset
controls which portion of the strip is visible on the output.

```rust
// src/scrolling.rs

pub struct ScrollingSpace<W: LayoutElement> {
    /// Ordered list of columns in the strip.
    columns: Vec<Column<W>>,
    /// Per-column auxiliary data (cached X positions, animation offsets).
    data: Vec<ColumnData>,
    /// Index of the focused column.
    active_column_idx: usize,
    /// Horizontal scroll position: the X offset of the left edge of the view.
    view_offset: ViewOffset,
    /// Size of the visible area (output minus gaps/panels).
    view_size: Size<f64, Logical>,
    /// Usable area after subtracting exclusive zones (panels, bars).
    working_area: Rectangle<f64, Logical>,
    /// Shared options.
    options: Rc<Options>,
}

/// Per-column cached data, stored parallel to `columns`.
struct ColumnData {
    /// Accumulated X position (sum of preceding widths + gaps).
    cached_x: f64,
    /// Animation offset applied during column move operations.
    move_x_offset: f64,
}

/// Horizontal scroll state.
pub enum ViewOffset {
    /// Static scroll position (no animation in progress).
    Static(f64),
    /// Animating from current position toward a target.
    Animation(ViewOffsetAnimation),
    /// Gesture-driven scroll (touchpad/touch).
    Gesture(ViewOffsetGesture),
}

struct ViewOffsetAnimation {
    /// Current value (updated each frame by the animation).
    current: f64,
    /// Target value.
    target: f64,
    /// The animation driver (spring or easing).
    anim: Animation,
}

struct ViewOffsetGesture {
    /// Position at gesture start.
    start: f64,
    /// Current accumulated delta.
    delta: f64,
    /// Swipe tracker for velocity/momentum.
    tracker: SwipeTracker,
}
```

### Column Positioning and Visibility

Column X positions are computed incrementally. Each column's X =
sum of preceding column widths + count * gap\_size.

```rust
// src/scrolling.rs

impl<W: LayoutElement> ScrollingSpace<W> {
    /// Recompute cached X positions for all columns.
    fn update_column_positions(&mut self) {
        let gap = self.options.gaps.column;
        let mut x = 0.0;
        for (col, data) in self.columns.iter().zip(self.data.iter_mut()) {
            data.cached_x = x;
            x += col.width_px(self.view_size.w) + gap;
        }
    }

    /// Returns the range of column indices currently visible in the viewport.
    fn visible_columns(&self) -> std::ops::Range<usize> {
        let offset = self.view_offset_value();
        let view_right = offset + self.view_size.w;

        let start = self.columns.iter()
            .zip(self.data.iter())
            .position(|(col, data)| {
                data.cached_x + col.width_px(self.view_size.w) > offset
            })
            .unwrap_or(self.columns.len());

        let end = self.columns.iter()
            .zip(self.data.iter())
            .rposition(|(_, data)| data.cached_x < view_right)
            .map(|i| i + 1)
            .unwrap_or(0);

        start..end
    }

    /// Current scroll position as a plain f64.
    fn view_offset_value(&self) -> f64 {
        match &self.view_offset {
            ViewOffset::Static(v) => *v,
            ViewOffset::Animation(a) => a.current,
            ViewOffset::Gesture(g) => g.start + g.delta,
        }
    }

    /// Column X position for a given column index.
    fn column_x(&self, idx: usize) -> f64 {
        self.data[idx].cached_x + self.data[idx].move_x_offset
    }
}
```

### Scrolling and View Offset Management

When focus changes, the view offset must update to keep the focused column
visible. The `center-focused-column` option controls how.

```rust
// src/scrolling.rs

impl<W: LayoutElement> ScrollingSpace<W> {
    /// Compute the target view offset for the focused column, respecting
    /// the center-focused-column setting.
    fn target_view_offset_for_column(&self, idx: usize) -> f64 {
        let col_x = self.data[idx].cached_x;
        let col_w = self.columns[idx].width_px(self.view_size.w);
        let view_w = self.view_size.w;
        let current = self.view_offset_value();

        match self.options.center_focused_column {
            CenterFocusedColumn::Never => {
                // Scroll minimum amount to bring column fully into view.
                if col_x < current {
                    // Column is to the left of viewport -- align left edge.
                    col_x
                } else if col_x + col_w > current + view_w {
                    // Column is to the right -- align right edge.
                    col_x + col_w - view_w
                } else {
                    // Already in view, don't scroll.
                    current
                }
            }
            CenterFocusedColumn::Always => {
                // Center the column in the viewport.
                col_x + col_w / 2.0 - view_w / 2.0
            }
            CenterFocusedColumn::OnOverflow => {
                // Center only if the column doesn't fit alongside the
                // previous column within the viewport.
                let fits_with_previous = if idx > 0 {
                    let prev_x = self.data[idx - 1].cached_x;
                    (col_x + col_w) - prev_x <= view_w
                } else {
                    col_x + col_w <= view_w
                };

                if fits_with_previous {
                    // Fit to edge (same as Never).
                    if col_x < current {
                        col_x
                    } else if col_x + col_w > current + view_w {
                        col_x + col_w - view_w
                    } else {
                        current
                    }
                } else {
                    // Center.
                    col_x + col_w / 2.0 - view_w / 2.0
                }
            }
        }
    }

    /// Animate the view offset to bring the focused column into view.
    fn animate_view_to_focused(&mut self) {
        let target = self.target_view_offset_for_column(self.active_column_idx);
        let current = self.view_offset_value();

        if (target - current).abs() < 0.5 {
            self.view_offset = ViewOffset::Static(target);
            return;
        }

        self.view_offset = ViewOffset::Animation(ViewOffsetAnimation {
            current,
            target,
            anim: Animation::spring(
                current,
                target,
                0.0,
                self.options.scroll_spring,
            ),
        });
    }
}
```

---

## Column

A column holds one or more vertically-stacked tiles. Tiles within a column
share the column's width and divide its height.

```rust
// src/column.rs

pub struct Column<W: LayoutElement> {
    /// Tiles in this column, top to bottom.
    tiles: Vec<Tile<W>>,
    /// Per-tile auxiliary data (cached Y offsets).
    data: Vec<TileData>,
    /// Index of the focused tile within this column.
    active_tile_idx: usize,
    /// Column width specification.
    width: ColumnWidth,
    /// If true, column fills the entire view width.
    is_full_width: bool,
    /// Display mode: normal stacking or tabbed.
    display_mode: ColumnDisplay,
    /// Shared options.
    options: Rc<Options>,
}

/// Per-tile cached data, stored parallel to `tiles`.
struct TileData {
    /// Cached Y position within the column.
    cached_y: f64,
}

/// How a column's width is determined.
#[derive(Clone, Debug)]
pub enum ColumnWidth {
    /// Fraction of the view width (0.0 to 1.0 typical, can exceed 1.0).
    Proportion(f64),
    /// Fixed pixel width.
    Fixed(f64),
}

/// Column display mode.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum ColumnDisplay {
    /// Normal: all tiles visible, stacked vertically.
    Normal,
    /// Tabbed: only the active tile visible, tab bar at top.
    Tabbed,
}

impl<W: LayoutElement> Column<W> {
    pub fn new(tile: Tile<W>, width: ColumnWidth, options: Rc<Options>) -> Self {
        let data = vec![TileData { cached_y: 0.0 }];
        Self {
            tiles: vec![tile],
            data,
            active_tile_idx: 0,
            width,
            is_full_width: false,
            display_mode: ColumnDisplay::Normal,
            options,
        }
    }

    /// Resolve the column width to pixels given the view width.
    pub fn width_px(&self, view_width: f64) -> f64 {
        if self.is_full_width {
            return view_width;
        }
        match self.width {
            ColumnWidth::Proportion(p) => (view_width * p).round(),
            ColumnWidth::Fixed(px) => px,
        }
    }

    /// Distribute available height among tiles. Each tile gets an equal share
    /// minus inter-tile gaps.
    pub fn update_tile_sizes(&mut self, available_height: f64) {
        let gap = self.options.gaps.tile;
        let n = self.tiles.len() as f64;
        let total_gaps = (n - 1.0).max(0.0) * gap;
        let tile_height = ((available_height - total_gaps) / n).round();
        let col_width = self.width_px(0.0); // Caller sets this after resolve

        let mut y = 0.0;
        for (tile, data) in self.tiles.iter_mut().zip(self.data.iter_mut()) {
            data.cached_y = y;
            let size = Size::from((col_width as i32, tile_height as i32));
            tile.request_size(size);
            y += tile_height + gap;
        }
    }

    /// Add a tile at the end of this column.
    pub fn add_tile(&mut self, tile: Tile<W>) {
        self.tiles.push(tile);
        self.data.push(TileData { cached_y: 0.0 });
    }

    /// Remove a tile by ID. Returns the underlying window if found.
    pub fn remove_tile(&mut self, id: &W::Id) -> Option<W> {
        let idx = self.tiles.iter().position(|t| t.window().id() == id)?;
        let tile = self.tiles.remove(idx);
        self.data.remove(idx);

        // Adjust active index
        if self.active_tile_idx >= self.tiles.len() && !self.tiles.is_empty() {
            self.active_tile_idx = self.tiles.len() - 1;
        }

        Some(tile.into_window())
    }

    /// Focus the tile above the current one. Returns false at boundary.
    pub fn focus_up(&mut self) -> bool {
        if self.active_tile_idx > 0 {
            self.active_tile_idx -= 1;
            true
        } else {
            false
        }
    }

    /// Focus the tile below the current one. Returns false at boundary.
    pub fn focus_down(&mut self) -> bool {
        if self.active_tile_idx + 1 < self.tiles.len() {
            self.active_tile_idx += 1;
            true
        } else {
            false
        }
    }

    /// Swap the active tile with the one above it.
    pub fn move_tile_up(&mut self) {
        if self.active_tile_idx > 0 {
            self.tiles.swap(self.active_tile_idx, self.active_tile_idx - 1);
            self.data.swap(self.active_tile_idx, self.active_tile_idx - 1);
            self.active_tile_idx -= 1;
        }
    }

    /// Swap the active tile with the one below it.
    pub fn move_tile_down(&mut self) {
        if self.active_tile_idx + 1 < self.tiles.len() {
            self.tiles.swap(self.active_tile_idx, self.active_tile_idx + 1);
            self.data.swap(self.active_tile_idx, self.active_tile_idx + 1);
            self.active_tile_idx += 1;
        }
    }

    pub fn is_empty(&self) -> bool {
        self.tiles.is_empty()
    }

    pub fn active_tile(&self) -> Option<&Tile<W>> {
        self.tiles.get(self.active_tile_idx)
    }

    pub fn tiles(&self) -> &[Tile<W>] {
        &self.tiles
    }
}
```

---

## Tile

The tile wraps a single window with rendering decorations and animations.

```rust
// src/tile.rs

pub struct Tile<W: LayoutElement> {
    /// The underlying window surface.
    window: W,
    /// Focus ring drawn around focused tiles.
    focus_ring: FocusRing,
    /// Border drawn around all tiles.
    border: FocusRing,
    /// Drop shadow.
    shadow: Shadow,
    /// Open animation (scale/fade in).
    open_animation: Option<Animation>,
    /// Resize animation (interpolate between old and new size).
    resize_animation: Option<ResizeAnimation>,
    /// Horizontal move animation (column swap).
    move_x_animation: Option<Animation>,
    /// Vertical move animation (tile reorder within column).
    move_y_animation: Option<Animation>,
    /// Shared options.
    options: Rc<Options>,
}

struct ResizeAnimation {
    from_size: Size<f64, Logical>,
    to_size: Size<f64, Logical>,
    anim: Animation,
}

impl<W: LayoutElement> Tile<W> {
    pub fn new(window: W, options: Rc<Options>) -> Self {
        let border = FocusRing::new(options.border.clone());
        let focus_ring = FocusRing::new(options.focus_ring.clone());
        let shadow = Shadow::new(&options.shadow);

        let open_anim = if options.animations.window_open.enabled {
            Some(Animation::easing(
                0.0,
                1.0,
                options.animations.window_open.duration_ms,
                options.animations.window_open.curve,
            ))
        } else {
            None
        };

        Self {
            window,
            focus_ring,
            border,
            shadow,
            open_animation: open_anim,
            resize_animation: None,
            move_x_animation: None,
            move_y_animation: None,
            options,
        }
    }

    pub fn window(&self) -> &W {
        &self.window
    }

    pub fn window_mut(&mut self) -> &mut W {
        &mut self.window
    }

    pub fn into_window(self) -> W {
        self.window
    }

    /// Request the window to resize to the given size.
    pub fn request_size(&mut self, size: Size<i32, Logical>) {
        let old_size = self.window.size();
        self.window.request_size(size, true, None);

        // Start resize animation if size actually changed
        if old_size != size && self.options.animations.window_resize.enabled {
            self.resize_animation = Some(ResizeAnimation {
                from_size: Size::from((old_size.w as f64, old_size.h as f64)),
                to_size: Size::from((size.w as f64, size.h as f64)),
                anim: Animation::spring(
                    0.0,
                    1.0,
                    0.0,
                    self.options.animations.window_resize.spring,
                ),
            });
        }
    }

    /// Current visual size (accounting for resize animation).
    pub fn visual_size(&self) -> Size<f64, Logical> {
        if let Some(resize) = &self.resize_animation {
            let t = resize.anim.value();
            Size::from((
                resize.from_size.w + (resize.to_size.w - resize.from_size.w) * t,
                resize.from_size.h + (resize.to_size.h - resize.from_size.h) * t,
            ))
        } else {
            let s = self.window.size();
            Size::from((s.w as f64, s.h as f64))
        }
    }

    /// Current visual opacity (accounting for open animation).
    pub fn visual_opacity(&self) -> f64 {
        if let Some(open) = &self.open_animation {
            open.value()
        } else {
            1.0
        }
    }

    /// Advance all tile animations by dt. Returns true if any are active.
    pub fn advance_animations(&mut self, dt: f64) -> bool {
        let mut active = false;

        if let Some(anim) = &mut self.open_animation {
            anim.advance(dt);
            if anim.is_done() {
                self.open_animation = None;
            } else {
                active = true;
            }
        }

        if let Some(resize) = &mut self.resize_animation {
            resize.anim.advance(dt);
            if resize.anim.is_done() {
                self.resize_animation = None;
            } else {
                active = true;
            }
        }

        if let Some(anim) = &mut self.move_x_animation {
            anim.advance(dt);
            if anim.is_done() {
                self.move_x_animation = None;
            } else {
                active = true;
            }
        }

        if let Some(anim) = &mut self.move_y_animation {
            anim.advance(dt);
            if anim.is_done() {
                self.move_y_animation = None;
            } else {
                active = true;
            }
        }

        active
    }
}
```

---

## Window Operations

### Add Window

```rust
// src/scrolling.rs

impl<W: LayoutElement> ScrollingSpace<W> {
    /// Add a tile. Creates a new column after the active column.
    pub fn add_tile(&mut self, tile: Tile<W>) {
        let width = tile.window().rules().default_column_width
            .clone()
            .unwrap_or(ColumnWidth::Proportion(
                self.options.default_column_width,
            ));

        let column = Column::new(tile, width, self.options.clone());
        let insert_idx = if self.columns.is_empty() {
            0
        } else {
            self.active_column_idx + 1
        };

        self.columns.insert(insert_idx, column);
        self.data.insert(insert_idx, ColumnData {
            cached_x: 0.0,
            move_x_offset: 0.0,
        });

        self.active_column_idx = insert_idx;
        self.update_column_positions();
        self.animate_view_to_focused();
    }

    /// Add a tile into the target column (for stacking multiple tiles).
    pub fn add_tile_to_column(&mut self, tile: Tile<W>, column_idx: usize) {
        if column_idx < self.columns.len() {
            self.columns[column_idx].add_tile(tile);
        }
    }
}
```

### Remove Window

```rust
// src/scrolling.rs

impl<W: LayoutElement> ScrollingSpace<W> {
    /// Remove a tile by window ID. Returns the window if found.
    pub fn remove_tile(&mut self, id: &W::Id) -> Option<W> {
        let col_idx = self.columns.iter()
            .position(|col| col.tiles().iter().any(|t| t.window().id() == id))?;

        let window = self.columns[col_idx].remove_tile(id)?;

        // If column is now empty, remove it
        if self.columns[col_idx].is_empty() {
            self.columns.remove(col_idx);
            self.data.remove(col_idx);

            // Adjust active column index: prefer moving to previous column
            if self.columns.is_empty() {
                self.active_column_idx = 0;
            } else if self.active_column_idx >= self.columns.len() {
                self.active_column_idx = self.columns.len() - 1;
            } else if col_idx <= self.active_column_idx
                && self.active_column_idx > 0
            {
                self.active_column_idx -= 1;
            }

            self.update_column_positions();
        }

        self.animate_view_to_focused();
        Some(window)
    }
}
```

### Focus Navigation

```rust
// src/scrolling.rs

impl<W: LayoutElement> ScrollingSpace<W> {
    /// Focus the column to the left. Returns false at left boundary.
    pub fn focus_left(&mut self) -> bool {
        if self.active_column_idx > 0 {
            self.active_column_idx -= 1;
            self.animate_view_to_focused();
            true
        } else {
            false
        }
    }

    /// Focus the column to the right. Returns false at right boundary.
    pub fn focus_right(&mut self) -> bool {
        if self.active_column_idx + 1 < self.columns.len() {
            self.active_column_idx += 1;
            self.animate_view_to_focused();
            true
        } else {
            false
        }
    }

    /// Focus the tile above within the active column.
    pub fn focus_up(&mut self) -> bool {
        if let Some(col) = self.columns.get_mut(self.active_column_idx) {
            col.focus_up()
        } else {
            false
        }
    }

    /// Focus the tile below within the active column.
    pub fn focus_down(&mut self) -> bool {
        if let Some(col) = self.columns.get_mut(self.active_column_idx) {
            col.focus_down()
        } else {
            false
        }
    }

    pub fn focused_window(&self) -> Option<&W> {
        self.columns.get(self.active_column_idx)
            .and_then(|col| col.active_tile())
            .map(|tile| tile.window())
    }

    pub fn is_empty(&self) -> bool {
        self.columns.is_empty()
    }
}
```

### Move Column

```rust
// src/scrolling.rs

impl<W: LayoutElement> ScrollingSpace<W> {
    /// Swap the active column with the one to its left.
    pub fn move_column_left(&mut self) {
        if self.active_column_idx == 0 {
            return;
        }

        let idx = self.active_column_idx;
        let prev_idx = idx - 1;

        // Record the old X positions for animation
        let old_active_x = self.data[idx].cached_x;
        let old_neighbor_x = self.data[prev_idx].cached_x;

        self.columns.swap(idx, prev_idx);
        self.data.swap(idx, prev_idx);
        self.active_column_idx = prev_idx;

        self.update_column_positions();

        // Animate the swapped columns from their old positions.
        // The active column (now at prev_idx) needs an offset that decays
        // from (old position - new position) to 0.
        let new_active_x = self.data[prev_idx].cached_x;
        let new_neighbor_x = self.data[idx].cached_x;

        self.data[prev_idx].move_x_offset = old_active_x - new_active_x;
        self.data[idx].move_x_offset = old_neighbor_x - new_neighbor_x;

        // Adjust view offset so the focused column doesn't visually jump.
        // The view offset shifts by the same amount as the column swap.
        let view_delta = new_active_x - old_active_x;
        self.shift_view_offset(view_delta);
        self.animate_view_to_focused();
    }

    /// Swap the active column with the one to its right.
    pub fn move_column_right(&mut self) {
        if self.active_column_idx + 1 >= self.columns.len() {
            return;
        }

        let idx = self.active_column_idx;
        let next_idx = idx + 1;

        let old_active_x = self.data[idx].cached_x;
        let old_neighbor_x = self.data[next_idx].cached_x;

        self.columns.swap(idx, next_idx);
        self.data.swap(idx, next_idx);
        self.active_column_idx = next_idx;

        self.update_column_positions();

        let new_active_x = self.data[next_idx].cached_x;
        let new_neighbor_x = self.data[idx].cached_x;

        self.data[next_idx].move_x_offset = old_active_x - new_active_x;
        self.data[idx].move_x_offset = old_neighbor_x - new_neighbor_x;

        let view_delta = new_active_x - old_active_x;
        self.shift_view_offset(view_delta);
        self.animate_view_to_focused();
    }

    /// Shift the current view offset by a delta, preserving animation state.
    fn shift_view_offset(&mut self, delta: f64) {
        match &mut self.view_offset {
            ViewOffset::Static(v) => *v += delta,
            ViewOffset::Animation(a) => {
                a.current += delta;
                a.target += delta;
            }
            ViewOffset::Gesture(g) => g.start += delta,
        }
    }

    /// Maximize the active column to fill the full view width.
    pub fn maximize_column(&mut self) {
        if let Some(col) = self.columns.get_mut(self.active_column_idx) {
            col.is_full_width = !col.is_full_width;
            self.update_column_positions();
            self.animate_view_to_focused();
        }
    }

    /// Set the active column width as a proportion.
    pub fn set_column_width(&mut self, proportion: f64) {
        let proportion = proportion.clamp(0.1, 3.0);
        if let Some(col) = self.columns.get_mut(self.active_column_idx) {
            col.width = ColumnWidth::Proportion(proportion);
            col.is_full_width = false;
            self.update_column_positions();
            self.animate_view_to_focused();
        }
    }
}
```

### Gesture Scrolling

```rust
// src/scrolling.rs

impl<W: LayoutElement> ScrollingSpace<W> {
    /// Begin a horizontal scroll gesture (e.g., touchpad two-finger swipe).
    pub fn gesture_scroll_begin(&mut self) {
        let current = self.view_offset_value();
        self.view_offset = ViewOffset::Gesture(ViewOffsetGesture {
            start: current,
            delta: 0.0,
            tracker: SwipeTracker::new(),
        });
    }

    /// Update the scroll gesture position.
    pub fn gesture_scroll_update(&mut self, dx: f64) {
        if let ViewOffset::Gesture(g) = &mut self.view_offset {
            g.tracker.push(dx);
            g.delta += dx;
        }
    }

    /// End the scroll gesture. Animate to final position with momentum.
    pub fn gesture_scroll_end(&mut self) {
        if let ViewOffset::Gesture(g) = &self.view_offset {
            let current = g.start + g.delta;
            let velocity = g.tracker.velocity();

            // Find the nearest column to snap to
            let target = self.target_view_offset_for_column(
                self.nearest_column_to_offset(current + velocity * 0.2),
            );

            self.view_offset = ViewOffset::Animation(ViewOffsetAnimation {
                current,
                target,
                anim: Animation::spring(
                    current,
                    target,
                    velocity,
                    self.options.scroll_spring,
                ),
            });
        }
    }

    /// Find the column index nearest to a given X offset.
    fn nearest_column_to_offset(&self, offset: f64) -> usize {
        let center = offset + self.view_size.w / 2.0;
        self.data.iter()
            .zip(self.columns.iter())
            .enumerate()
            .min_by_key(|(_, (data, col))| {
                let col_center = data.cached_x + col.width_px(self.view_size.w) / 2.0;
                OrderedFloat((col_center - center).abs())
            })
            .map(|(i, _)| i)
            .unwrap_or(0)
    }

    /// Advance all scrolling animations by dt seconds.
    pub fn advance_animations(&mut self, dt: f64) -> bool {
        let mut active = false;

        // View offset animation
        match &mut self.view_offset {
            ViewOffset::Animation(a) => {
                a.anim.advance(dt);
                a.current = a.anim.value();
                if a.anim.is_done() {
                    let target = a.target;
                    self.view_offset = ViewOffset::Static(target);
                } else {
                    active = true;
                }
            }
            ViewOffset::Gesture(_) => active = true,
            ViewOffset::Static(_) => {}
        }

        // Column move offsets (decay toward 0)
        for data in &mut self.data {
            if data.move_x_offset.abs() > 0.5 {
                data.move_x_offset *= 0.85_f64.powf(dt * 60.0);
                active = true;
            } else {
                data.move_x_offset = 0.0;
            }
        }

        // Tile animations
        for col in &mut self.columns {
            for tile in col.tiles_mut() {
                if tile.advance_animations(dt) {
                    active = true;
                }
            }
        }

        active
    }

    /// Set the view size (called when output changes or panels resize).
    pub fn set_view_size(&mut self, size: Size<f64, Logical>) {
        self.view_size = size;
        self.update_column_positions();
    }
}
```

---

## Spring Animation System

Damped harmonic oscillator with closed-form solution. The equation is
`m*x'' + c*x' + k*x = 0` where `m = 1.0`, `k = stiffness`,
`damping_ratio = c / (2 * sqrt(k))`.

Three regimes are supported: underdamped (oscillates), critically damped,
and overdamped (converges without oscillation).

```rust
// src/animation.rs

use std::f64::consts::E;

/// Parameterizes a spring animation.
#[derive(Clone, Copy, Debug)]
pub struct SpringParams {
    pub damping_ratio: f64,
    pub stiffness: f64,
    pub epsilon: f64,
}

impl SpringParams {
    pub fn new(damping_ratio: f64, stiffness: f64, epsilon: f64) -> Self {
        Self {
            damping_ratio: damping_ratio.clamp(0.1, 5.0),
            stiffness: stiffness.max(1.0),
            epsilon: epsilon.max(0.001),
        }
    }
}

/// Parameterizes an easing animation.
#[derive(Clone, Copy, Debug)]
pub struct EasingParams {
    pub duration_ms: f64,
    pub curve: EasingCurve,
}

/// Supported easing curves.
#[derive(Clone, Copy, Debug)]
pub enum EasingCurve {
    Linear,
    EaseOutQuad,
    EaseOutCubic,
    EaseOutExpo,
    CubicBezier(f64, f64, f64, f64),
}

/// A running animation (spring or easing).
pub struct Animation {
    kind: AnimationKind,
}

enum AnimationKind {
    Spring(SpringState),
    Easing(EasingState),
}

struct SpringState {
    params: SpringParams,
    /// Initial displacement from target (from - to).
    initial_x: f64,
    /// Initial velocity.
    initial_v: f64,
    /// Target value.
    target: f64,
    /// Elapsed time in seconds.
    elapsed: f64,
    /// Precomputed: natural frequency omega_n = sqrt(k).
    omega_n: f64,
    /// Current value (cached from last advance).
    current: f64,
    done: bool,
}

struct EasingState {
    from: f64,
    to: f64,
    duration_secs: f64,
    curve: EasingCurve,
    elapsed: f64,
    done: bool,
}

impl Animation {
    /// Create a spring animation from `from` to `to` with initial velocity.
    pub fn spring(
        from: f64,
        to: f64,
        initial_velocity: f64,
        params: SpringParams,
    ) -> Self {
        let omega_n = params.stiffness.sqrt();
        Self {
            kind: AnimationKind::Spring(SpringState {
                params,
                initial_x: from - to,
                initial_v: initial_velocity,
                target: to,
                elapsed: 0.0,
                omega_n,
                current: from,
                done: false,
            }),
        }
    }

    /// Create an easing animation from `from` to `to`.
    pub fn easing(
        from: f64,
        to: f64,
        duration_ms: f64,
        curve: EasingCurve,
    ) -> Self {
        Self {
            kind: AnimationKind::Easing(EasingState {
                from,
                to,
                duration_secs: duration_ms / 1000.0,
                curve,
                elapsed: 0.0,
                done: false,
            }),
        }
    }

    /// Advance the animation by `dt` seconds.
    pub fn advance(&mut self, dt: f64) {
        match &mut self.kind {
            AnimationKind::Spring(s) => spring_advance(s, dt),
            AnimationKind::Easing(e) => easing_advance(e, dt),
        }
    }

    /// Current animation value.
    pub fn value(&self) -> f64 {
        match &self.kind {
            AnimationKind::Spring(s) => s.current,
            AnimationKind::Easing(e) => {
                if e.done {
                    return e.to;
                }
                let t = (e.elapsed / e.duration_secs).clamp(0.0, 1.0);
                let curved = apply_easing(e.curve, t);
                e.from + (e.to - e.from) * curved
            }
        }
    }

    pub fn is_done(&self) -> bool {
        match &self.kind {
            AnimationKind::Spring(s) => s.done,
            AnimationKind::Easing(e) => e.done,
        }
    }
}

/// Closed-form spring solution. Constant-time per evaluation.
fn spring_advance(s: &mut SpringState, dt: f64) {
    if s.done {
        return;
    }

    s.elapsed += dt;
    let t = s.elapsed;
    let zeta = s.params.damping_ratio;
    let omega_n = s.omega_n;
    let x0 = s.initial_x;
    let v0 = s.initial_v;

    let displacement = if (zeta - 1.0).abs() < 1e-6 {
        // Critically damped: x(t) = (C1 + C2*t) * e^(-omega_n * t)
        let c1 = x0;
        let c2 = v0 + omega_n * x0;
        (c1 + c2 * t) * E.powf(-omega_n * t)
    } else if zeta < 1.0 {
        // Underdamped: oscillates
        // omega_d = omega_n * sqrt(1 - zeta^2)
        // x(t) = e^(-zeta*omega_n*t) * (A*cos(omega_d*t) + B*sin(omega_d*t))
        let omega_d = omega_n * (1.0 - zeta * zeta).sqrt();
        let decay = E.powf(-zeta * omega_n * t);
        let a = x0;
        let b = (v0 + zeta * omega_n * x0) / omega_d;
        decay * (a * (omega_d * t).cos() + b * (omega_d * t).sin())
    } else {
        // Overdamped: two real roots
        // r1,r2 = -zeta*omega_n +/- omega_n*sqrt(zeta^2 - 1)
        let sqrt_term = omega_n * (zeta * zeta - 1.0).sqrt();
        let r1 = -zeta * omega_n + sqrt_term;
        let r2 = -zeta * omega_n - sqrt_term;
        let c2 = (v0 - r1 * x0) / (r2 - r1);
        let c1 = x0 - c2;
        c1 * E.powf(r1 * t) + c2 * E.powf(r2 * t)
    };

    s.current = s.target + displacement;

    // Check convergence: both displacement and velocity are below epsilon
    let velocity = if t > dt {
        // Approximate velocity via finite difference of the closed-form
        let prev_t = t - dt;
        let prev_disp = spring_displacement(s, prev_t);
        (displacement - prev_disp) / dt
    } else {
        v0
    };

    if displacement.abs() < s.params.epsilon
        && velocity.abs() < s.params.epsilon
    {
        s.current = s.target;
        s.done = true;
    }
}

/// Evaluate the spring displacement at arbitrary time (for velocity calc).
fn spring_displacement(s: &SpringState, t: f64) -> f64 {
    let zeta = s.params.damping_ratio;
    let omega_n = s.omega_n;
    let x0 = s.initial_x;
    let v0 = s.initial_v;

    if (zeta - 1.0).abs() < 1e-6 {
        let c1 = x0;
        let c2 = v0 + omega_n * x0;
        (c1 + c2 * t) * E.powf(-omega_n * t)
    } else if zeta < 1.0 {
        let omega_d = omega_n * (1.0 - zeta * zeta).sqrt();
        let decay = E.powf(-zeta * omega_n * t);
        let a = x0;
        let b = (v0 + zeta * omega_n * x0) / omega_d;
        decay * (a * (omega_d * t).cos() + b * (omega_d * t).sin())
    } else {
        let sqrt_term = omega_n * (zeta * zeta - 1.0).sqrt();
        let r1 = -zeta * omega_n + sqrt_term;
        let r2 = -zeta * omega_n - sqrt_term;
        let c2 = (v0 - r1 * x0) / (r2 - r1);
        let c1 = x0 - c2;
        c1 * E.powf(r1 * t) + c2 * E.powf(r2 * t)
    }
}

fn easing_advance(e: &mut EasingState, dt: f64) {
    if e.done {
        return;
    }
    e.elapsed += dt;
    if e.elapsed >= e.duration_secs {
        e.done = true;
    }
}

/// Apply an easing curve to a normalized time value [0, 1].
fn apply_easing(curve: EasingCurve, t: f64) -> f64 {
    match curve {
        EasingCurve::Linear => t,
        EasingCurve::EaseOutQuad => {
            // 1 - (1 - t)^2
            let inv = 1.0 - t;
            1.0 - inv * inv
        }
        EasingCurve::EaseOutCubic => {
            // 1 - (1 - t)^3
            let inv = 1.0 - t;
            1.0 - inv * inv * inv
        }
        EasingCurve::EaseOutExpo => {
            // 1 - 2^(-10t)  (approximately)
            if t >= 1.0 {
                1.0
            } else {
                1.0 - 2.0_f64.powf(-10.0 * t)
            }
        }
        EasingCurve::CubicBezier(x1, y1, x2, y2) => {
            cubic_bezier_y_for_x(t, x1, y1, x2, y2)
        }
    }
}

/// Solve a cubic bezier for y given x, using Newton's method.
/// Control points: P0=(0,0), P1=(x1,y1), P2=(x2,y2), P3=(1,1).
fn cubic_bezier_y_for_x(x: f64, x1: f64, y1: f64, x2: f64, y2: f64) -> f64 {
    // Find t such that bezier_x(t) = x, then return bezier_y(t).
    let mut t = x; // Initial guess
    for _ in 0..8 {
        let bx = bezier_component(t, x1, x2);
        let dx = bezier_component_derivative(t, x1, x2);
        if dx.abs() < 1e-12 {
            break;
        }
        t -= (bx - x) / dx;
        t = t.clamp(0.0, 1.0);
    }
    bezier_component(t, y1, y2)
}

/// Evaluate one component of a cubic bezier at parameter t.
/// B(t) = 3(1-t)^2*t*p1 + 3(1-t)*t^2*p2 + t^3
fn bezier_component(t: f64, p1: f64, p2: f64) -> f64 {
    let inv = 1.0 - t;
    3.0 * inv * inv * t * p1 + 3.0 * inv * t * t * p2 + t * t * t
}

/// Derivative of one component of a cubic bezier.
fn bezier_component_derivative(t: f64, p1: f64, p2: f64) -> f64 {
    let inv = 1.0 - t;
    3.0 * inv * inv * p1 + 6.0 * inv * t * (p2 - p1) + 3.0 * t * t * (1.0 - p2)
}
```

### SwipeTracker

Tracks gesture velocity for momentum-based animations.

```rust
// src/animation.rs

pub struct SwipeTracker {
    /// Recent (timestamp, delta) samples.
    samples: Vec<(f64, f64)>,
    /// Monotonic clock at construction.
    start_time: f64,
    /// Accumulated elapsed time.
    elapsed: f64,
}

impl SwipeTracker {
    pub fn new() -> Self {
        Self {
            samples: Vec::with_capacity(16),
            start_time: 0.0,
            elapsed: 0.0,
        }
    }

    /// Record a gesture delta at the current time.
    pub fn push(&mut self, delta: f64) {
        self.elapsed += 1.0 / 60.0; // Approximate frame time
        self.samples.push((self.elapsed, delta));
        // Keep only the last 100ms of samples
        let cutoff = self.elapsed - 0.1;
        self.samples.retain(|(t, _)| *t >= cutoff);
    }

    /// Compute the current velocity (pixels per second) from recent samples.
    pub fn velocity(&self) -> f64 {
        if self.samples.len() < 2 {
            return 0.0;
        }

        let first = self.samples.first().unwrap();
        let last = self.samples.last().unwrap();
        let dt = last.0 - first.0;

        if dt < 1e-6 {
            return 0.0;
        }

        let total_delta: f64 = self.samples.iter().map(|(_, d)| d).sum();
        total_delta / dt
    }
}
```

---

## FloatingSpace

Free-form window positioning for floating windows and dialogs.

```rust
// src/floating.rs

pub struct FloatingSpace<W: LayoutElement> {
    /// Floating windows with their positions.
    windows: Vec<FloatingWindow<W>>,
    /// Index of the focused floating window.
    active_idx: Option<usize>,
    /// View size for centering new windows.
    view_size: Size<f64, Logical>,
    /// Shared options.
    options: Rc<Options>,
}

struct FloatingWindow<W: LayoutElement> {
    window: W,
    /// Position of the window's top-left corner in logical coordinates.
    position: Point<f64, Logical>,
}

impl<W: LayoutElement> FloatingSpace<W> {
    pub fn new(options: Rc<Options>) -> Self {
        Self {
            windows: Vec::new(),
            active_idx: None,
            view_size: Size::from((0.0, 0.0)),
            options,
        }
    }

    /// Add a floating window, centered in the view.
    pub fn add_window(&mut self, window: W) {
        let size = window.size();
        let x = (self.view_size.w - size.w as f64) / 2.0;
        let y = (self.view_size.h - size.h as f64) / 2.0;

        self.windows.push(FloatingWindow {
            window,
            position: Point::from((x.max(0.0), y.max(0.0))),
        });
        self.active_idx = Some(self.windows.len() - 1);
    }

    /// Remove a floating window by ID. Returns the window if found.
    pub fn remove_window(&mut self, id: &W::Id) -> Option<W> {
        let idx = self.windows.iter()
            .position(|fw| fw.window.id() == id)?;
        let fw = self.windows.remove(idx);

        // Adjust active index
        self.active_idx = if self.windows.is_empty() {
            None
        } else if let Some(active) = self.active_idx {
            Some(active.min(self.windows.len() - 1))
        } else {
            None
        };

        Some(fw.window)
    }

    /// Move a floating window to an absolute position.
    pub fn move_window(&mut self, id: &W::Id, x: i32, y: i32) {
        if let Some(fw) = self.windows.iter_mut()
            .find(|fw| fw.window.id() == id)
        {
            fw.position = Point::from((x as f64, y as f64));
        }
    }

    /// Resize a floating window.
    pub fn resize_window(&mut self, id: &W::Id, width: u32, height: u32) {
        if let Some(fw) = self.windows.iter_mut()
            .find(|fw| fw.window.id() == id)
        {
            fw.window.request_size(
                Size::from((width as i32, height as i32)),
                true,
                None,
            );
        }
    }

    pub fn focused_window(&self) -> Option<&W> {
        self.active_idx.map(|i| &self.windows[i].window)
    }

    pub fn is_empty(&self) -> bool {
        self.windows.is_empty()
    }

    pub fn set_view_size(&mut self, size: Size<f64, Logical>) {
        self.view_size = size;
    }
}
```

---

## MRU Window List

The most-recently-used window list supports Alt-Tab switching across all
workspaces and monitors.

```rust
// src/lib.rs

impl<W: LayoutElement> Layout<W> {
    /// Update the MRU list when focus changes. Moves the focused window
    /// to the front of the list.
    pub fn update_mru(&mut self, id: &W::Id) {
        self.mru_list.retain(|existing| existing != id);
        self.mru_list.insert(0, id.clone());
    }

    /// Remove a window from the MRU list (on window close).
    pub fn remove_from_mru(&mut self, id: &W::Id) {
        self.mru_list.retain(|existing| existing != id);
    }

    /// Focus the next window in MRU order (Alt-Tab).
    /// Cycles through the list starting from index 1 (the previously
    /// focused window).
    pub fn focus_window_mru(&mut self) {
        if self.mru_list.len() < 2 {
            return;
        }

        // The window at index 0 is currently focused.
        // Switch to index 1 (the previous window).
        let target_id = self.mru_list[1].clone();
        self.focus_window_by_id(&target_id);
        // focus_window_by_id calls update_mru internally,
        // which moves target_id to the front.
    }

    /// Focus a specific window by ID across all monitors and workspaces.
    pub fn focus_window_by_id(&mut self, id: &W::Id) {
        if let MonitorSet::Normal {
            monitors,
            active_monitor_idx,
            ..
        } = &mut self.monitor_set
        {
            for (mon_idx, monitor) in monitors.iter_mut().enumerate() {
                for (ws_idx, workspace) in
                    monitor.workspaces.iter().enumerate()
                {
                    if workspace_contains_window(workspace, id) {
                        // Switch to this monitor and workspace
                        *active_monitor_idx = mon_idx;
                        monitor.switch_workspace(ws_idx);
                        // Focus the window within the workspace
                        focus_window_in_workspace(
                            &mut monitor.workspaces[ws_idx],
                            id,
                        );
                        self.update_mru(id);
                        return;
                    }
                }
            }
        }
    }
}

/// Check if a workspace contains a window with the given ID.
fn workspace_contains_window<W: LayoutElement>(
    workspace: &Workspace<W>,
    id: &W::Id,
) -> bool {
    workspace.tiling.columns.iter()
        .any(|col| col.tiles().iter().any(|t| t.window().id() == id))
        || workspace.floating.windows.iter()
            .any(|fw| fw.window.id() == id)
}

/// Focus a specific window within a workspace (adjusts active column/tile).
fn focus_window_in_workspace<W: LayoutElement>(
    workspace: &mut Workspace<W>,
    id: &W::Id,
) {
    // Check tiling
    for (col_idx, col) in workspace.tiling.columns.iter().enumerate() {
        for (tile_idx, tile) in col.tiles().iter().enumerate() {
            if tile.window().id() == id {
                workspace.tiling.active_column_idx = col_idx;
                workspace.tiling.columns[col_idx].active_tile_idx = tile_idx;
                workspace.floating_is_active = FloatingActive::Tiling;
                workspace.tiling.animate_view_to_focused();
                return;
            }
        }
    }

    // Check floating
    for (idx, fw) in workspace.floating.windows.iter().enumerate() {
        if fw.window.id() == id {
            workspace.floating.active_idx = Some(idx);
            workspace.floating_is_active = FloatingActive::Floating;
            return;
        }
    }
}
```

---

## Overview Mode

Overview mode zooms out all workspaces for drag-and-drop reordering and
cross-workspace window movement.

```rust
// src/overview.rs

pub struct OverviewState {
    /// Zoom animation progress (0.0 = normal, 1.0 = fully zoomed out).
    zoom: Animation,
    /// Zoom level when fully in overview (default 0.25 = 4x smaller).
    target_zoom: f64,
    /// Whether the user is currently dragging a window.
    drag: Option<OverviewDrag>,
}

struct OverviewDrag {
    /// ID of the window being dragged.
    window_id: Box<dyn std::any::Any>,
    /// Current drag position in screen coordinates.
    position: Point<f64, Logical>,
    /// Workspace the window was dragged from.
    source_workspace: usize,
}

impl OverviewState {
    pub fn new(target_zoom: f64) -> Self {
        Self {
            zoom: Animation::easing(0.0, 0.0, 0.0, EasingCurve::Linear),
            target_zoom,
            drag: None,
        }
    }

    /// Begin entering overview mode.
    pub fn enter(&mut self) {
        self.zoom = Animation::easing(
            0.0,
            self.target_zoom,
            300.0,
            EasingCurve::EaseOutCubic,
        );
    }

    /// Begin leaving overview mode.
    pub fn exit(&mut self) {
        let current = self.zoom.value();
        self.zoom = Animation::easing(
            current,
            0.0,
            300.0,
            EasingCurve::EaseOutCubic,
        );
    }

    /// Current zoom factor (0.0 = normal, target_zoom = fully zoomed).
    pub fn zoom_factor(&self) -> f64 {
        self.zoom.value()
    }

    /// Whether overview is fully active (animation complete, zoomed out).
    pub fn is_active(&self) -> bool {
        self.zoom.is_done() && self.zoom.value() > 0.01
    }

    pub fn advance_animations(&mut self, dt: f64) -> bool {
        self.zoom.advance(dt);
        !self.zoom.is_done()
    }
}
```

The `Layout::toggle_overview` method creates/destroys the overview state:

```rust
// src/lib.rs

impl<W: LayoutElement> Layout<W> {
    pub fn toggle_overview(&mut self) {
        if self.overview_active {
            // Already in overview -- exit
            self.overview_active = false;
            // The overview state's exit animation runs in advance_animations
        } else {
            self.overview_active = true;
        }
    }
}
```

During overview, the compositor applies a scale transform to each workspace's
render output. Layer-shell surfaces on the `top` and `overlay` layers remain
at full scale above the zoomed workspaces. The `background` and `bottom`
layers zoom with the workspaces.

---

## Window Rules

Match windows by app-id and title regexes, apply layout properties.

```rust
// src/window_rule.rs

use regex::Regex;

/// A single window rule from the config.
pub struct WindowRule {
    /// Conditions that must match (OR within a Match, AND across matches).
    pub matches: Vec<Match>,
    /// Conditions that exclude (if any exclude matches, rule is skipped).
    pub excludes: Vec<Match>,
    /// Properties to apply if the rule matches.
    pub properties: WindowRuleProperties,
}

/// A match condition.
pub struct Match {
    pub app_id: Option<Regex>,
    pub title: Option<Regex>,
    pub is_floating: Option<bool>,
    pub is_fullscreen: Option<bool>,
    pub at_startup: Option<bool>,
}

/// Properties that a window rule can set.
#[derive(Clone, Debug, Default)]
pub struct WindowRuleProperties {
    pub default_column_width: Option<ColumnWidth>,
    pub open_on_output: Option<String>,
    pub open_on_workspace: Option<String>,
    pub open_maximized: Option<bool>,
    pub open_fullscreen: Option<bool>,
    pub open_floating: Option<bool>,
    pub opacity: Option<f64>,
    pub block_out_from_screencast: Option<bool>,
}

/// Resolved (flattened) rules for a specific window. Computed once on map.
#[derive(Clone, Debug, Default)]
pub struct ResolvedWindowRules {
    pub default_column_width: Option<ColumnWidth>,
    pub open_on_output: Option<String>,
    pub open_on_workspace: Option<String>,
    pub open_maximized: Option<bool>,
    pub open_fullscreen: Option<bool>,
    pub open_floating: Option<bool>,
    pub opacity: Option<f64>,
    pub block_out_from_screencast: Option<bool>,
}

impl Match {
    /// Test if this match condition applies to the given window properties.
    pub fn matches(
        &self,
        app_id: &str,
        title: &str,
        is_floating: bool,
        is_fullscreen: bool,
        at_startup: bool,
    ) -> bool {
        if let Some(ref re) = self.app_id {
            if !re.is_match(app_id) {
                return false;
            }
        }
        if let Some(ref re) = self.title {
            if !re.is_match(title) {
                return false;
            }
        }
        if let Some(expected) = self.is_floating {
            if is_floating != expected {
                return false;
            }
        }
        if let Some(expected) = self.is_fullscreen {
            if is_fullscreen != expected {
                return false;
            }
        }
        if let Some(expected) = self.at_startup {
            if at_startup != expected {
                return false;
            }
        }
        true
    }
}

/// Resolve all window rules for a window. Rules are evaluated in config
/// order; later rules override earlier ones (last-write-wins per property).
pub fn resolve_window_rules(
    rules: &[WindowRule],
    app_id: &str,
    title: &str,
    is_floating: bool,
    is_fullscreen: bool,
    at_startup: bool,
) -> ResolvedWindowRules {
    let mut resolved = ResolvedWindowRules::default();

    for rule in rules {
        // Check excludes first: if any exclude matches, skip this rule
        let excluded = rule.excludes.iter().any(|m| {
            m.matches(app_id, title, is_floating, is_fullscreen, at_startup)
        });
        if excluded {
            continue;
        }

        // Check matches: at least one must match (OR semantics within matches)
        let matched = rule.matches.is_empty()
            || rule.matches.iter().any(|m| {
                m.matches(
                    app_id,
                    title,
                    is_floating,
                    is_fullscreen,
                    at_startup,
                )
            });

        if !matched {
            continue;
        }

        // Apply properties (later overrides earlier)
        let props = &rule.properties;
        if let Some(ref w) = props.default_column_width {
            resolved.default_column_width = Some(w.clone());
        }
        if let Some(ref s) = props.open_on_output {
            resolved.open_on_output = Some(s.clone());
        }
        if let Some(ref s) = props.open_on_workspace {
            resolved.open_on_workspace = Some(s.clone());
        }
        if props.open_maximized.is_some() {
            resolved.open_maximized = props.open_maximized;
        }
        if props.open_fullscreen.is_some() {
            resolved.open_fullscreen = props.open_fullscreen;
        }
        if props.open_floating.is_some() {
            resolved.open_floating = props.open_floating;
        }
        if props.opacity.is_some() {
            resolved.opacity = props.opacity;
        }
        if props.block_out_from_screencast.is_some() {
            resolved.block_out_from_screencast = props.block_out_from_screencast;
        }
    }

    resolved
}
```

---

## Render Elements

The layout produces render elements that the compositor feeds to smithay's
damage tracking system.

```rust
// src/lib.rs

impl<W: LayoutElement> Layout<W> {
    /// Produce render elements for a specific output.
    pub fn render_elements<R: Renderer>(
        &self,
        output: &Output,
        renderer: &mut R,
    ) -> Vec<OutputRenderElement<R>> {
        let MonitorSet::Normal {
            monitors,
            ..
        } = &self.monitor_set
        else {
            return Vec::new();
        };

        let monitor = match monitors.iter().find(|m| m.output == *output) {
            Some(m) => m,
            None => return Vec::new(),
        };

        let mut elements = Vec::new();
        let workspace = monitor.active_workspace();
        let overview_zoom = if self.overview_active { 0.25 } else { 1.0 };

        // Render tiling columns (only visible ones)
        let view_offset = workspace.tiling.view_offset_value();
        for idx in workspace.tiling.visible_columns() {
            let col = &workspace.tiling.columns[idx];
            let col_x = workspace.tiling.column_x(idx) - view_offset;

            for (tile_idx, tile) in col.tiles().iter().enumerate() {
                let tile_y = col.data[tile_idx].cached_y;
                let opacity = tile.visual_opacity();

                // Shadow (rendered behind the window)
                elements.push(tile.shadow.render_element(
                    renderer,
                    Point::from((col_x, tile_y)),
                    tile.visual_size(),
                    overview_zoom,
                ));

                // Border
                elements.push(tile.border.render_element(
                    renderer,
                    Point::from((col_x, tile_y)),
                    tile.visual_size(),
                    overview_zoom,
                ));

                // Window surface
                elements.push(OutputRenderElement::Window {
                    window: tile.window(),
                    position: Point::from((col_x, tile_y)),
                    size: tile.visual_size(),
                    opacity,
                    scale: overview_zoom,
                });

                // Focus ring (only on focused tile)
                let is_focused =
                    idx == workspace.tiling.active_column_idx
                        && tile_idx == col.active_tile_idx;
                if is_focused {
                    elements.push(tile.focus_ring.render_element(
                        renderer,
                        Point::from((col_x, tile_y)),
                        tile.visual_size(),
                        overview_zoom,
                    ));
                }
            }
        }

        // Render floating windows (always on top of tiling)
        for fw in &workspace.floating.windows {
            elements.push(OutputRenderElement::Window {
                window: &fw.window,
                position: fw.position,
                size: Size::from((
                    fw.window.size().w as f64,
                    fw.window.size().h as f64,
                )),
                opacity: 1.0,
                scale: overview_zoom,
            });
        }

        elements
    }
}
```

---

## Focus Ring

Visual indicator around the focused window.

```rust
// src/focus_ring.rs

/// Configuration for focus ring / border rendering.
#[derive(Clone, Debug)]
pub struct FocusRingConfig {
    pub width: f64,
    pub active_color: [f32; 4],
    pub inactive_color: [f32; 4],
    pub enabled: bool,
}

pub struct FocusRing {
    config: FocusRingConfig,
}

pub struct Shadow {
    pub blur_radius: f64,
    pub color: [f32; 4],
    pub offset: Point<f64, Logical>,
    pub enabled: bool,
}

impl FocusRing {
    pub fn new(config: FocusRingConfig) -> Self {
        Self { config }
    }

    /// Produce a render element for this focus ring at the given position/size.
    pub fn render_element<R: Renderer>(
        &self,
        renderer: &mut R,
        position: Point<f64, Logical>,
        window_size: Size<f64, Logical>,
        scale: f64,
    ) -> OutputRenderElement<R> {
        let width = self.config.width;
        OutputRenderElement::SolidRect {
            position: Point::from((
                position.x - width,
                position.y - width,
            )),
            size: Size::from((
                window_size.w + width * 2.0,
                window_size.h + width * 2.0,
            )),
            color: self.config.active_color,
            corner_radius: width,
            scale,
        }
    }
}

impl Shadow {
    pub fn new(config: &ShadowConfig) -> Self {
        Self {
            blur_radius: config.blur_radius,
            color: config.color,
            offset: config.offset,
            enabled: config.enabled,
        }
    }

    pub fn render_element<R: Renderer>(
        &self,
        renderer: &mut R,
        position: Point<f64, Logical>,
        window_size: Size<f64, Logical>,
        scale: f64,
    ) -> OutputRenderElement<R> {
        if !self.enabled {
            return OutputRenderElement::Empty;
        }
        OutputRenderElement::Shadow {
            position: Point::from((
                position.x + self.offset.x,
                position.y + self.offset.y,
            )),
            size: window_size,
            blur_radius: self.blur_radius,
            color: self.color,
            scale,
        }
    }
}
```

---

## Options

Layout options derived from the config. Shared via `Rc<Options>` across the
layout hierarchy for zero-copy reads.

```rust
// src/options.rs

use std::rc::Rc;

/// Layout options derived from the parsed config.
pub struct Options {
    /// Default column width as a proportion of view width.
    pub default_column_width: f64,
    /// Gap sizes.
    pub gaps: GapConfig,
    /// Center-focused-column behavior.
    pub center_focused_column: CenterFocusedColumn,
    /// Spring parameters for horizontal scrolling.
    pub scroll_spring: SpringParams,
    /// Spring parameters for workspace switching.
    pub workspace_switch_spring: SpringParams,
    /// Animation settings.
    pub animations: AnimationOptions,
    /// Border config.
    pub border: FocusRingConfig,
    /// Focus ring config.
    pub focus_ring: FocusRingConfig,
    /// Shadow config.
    pub shadow: ShadowConfig,
    /// Overview zoom level.
    pub overview_zoom: f64,
}

#[derive(Clone, Copy, Debug)]
pub struct GapConfig {
    /// Gap between columns in pixels.
    pub column: f64,
    /// Gap between tiles within a column in pixels.
    pub tile: f64,
    /// Gap between the outermost windows and the screen edge.
    pub outer: f64,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum CenterFocusedColumn {
    Never,
    Always,
    OnOverflow,
}

#[derive(Clone, Debug)]
pub struct AnimationOptions {
    pub window_open: EasingAnimConfig,
    pub window_resize: SpringAnimConfig,
}

#[derive(Clone, Debug)]
pub struct EasingAnimConfig {
    pub enabled: bool,
    pub duration_ms: f64,
    pub curve: EasingCurve,
}

#[derive(Clone, Debug)]
pub struct SpringAnimConfig {
    pub enabled: bool,
    pub spring: SpringParams,
}

#[derive(Clone, Debug)]
pub struct ShadowConfig {
    pub enabled: bool,
    pub blur_radius: f64,
    pub color: [f32; 4],
    pub offset: Point<f64, Logical>,
}

impl Options {
    /// Build layout options from the parsed config.
    pub fn from_config(config: &ai_os_config::Config) -> Rc<Self> {
        let layout = &config.layout;
        Rc::new(Self {
            default_column_width: layout.default_column_width.unwrap_or(0.5),
            gaps: GapConfig {
                column: layout.gaps.column.unwrap_or(16.0),
                tile: layout.gaps.tile.unwrap_or(16.0),
                outer: layout.gaps.outer.unwrap_or(16.0),
            },
            center_focused_column: match layout.center_focused_column.as_deref()
            {
                Some("always") => CenterFocusedColumn::Always,
                Some("on-overflow") => CenterFocusedColumn::OnOverflow,
                _ => CenterFocusedColumn::Never,
            },
            scroll_spring: SpringParams::new(
                layout.scroll_spring.damping_ratio.unwrap_or(1.0),
                layout.scroll_spring.stiffness.unwrap_or(800.0),
                layout.scroll_spring.epsilon.unwrap_or(0.5),
            ),
            workspace_switch_spring: SpringParams::new(
                layout.workspace_switch_spring.damping_ratio.unwrap_or(1.0),
                layout.workspace_switch_spring.stiffness.unwrap_or(600.0),
                layout.workspace_switch_spring.epsilon.unwrap_or(0.5),
            ),
            animations: AnimationOptions {
                window_open: EasingAnimConfig {
                    enabled: layout.animations.window_open.enabled.unwrap_or(true),
                    duration_ms: layout.animations.window_open.duration_ms.unwrap_or(200.0),
                    curve: EasingCurve::EaseOutCubic,
                },
                window_resize: SpringAnimConfig {
                    enabled: layout.animations.window_resize.enabled.unwrap_or(true),
                    spring: SpringParams::new(1.0, 800.0, 0.5),
                },
            },
            border: FocusRingConfig {
                width: layout.border.width.unwrap_or(2.0),
                active_color: layout.border.active_color.unwrap_or([0.5, 0.5, 1.0, 1.0]),
                inactive_color: layout.border.inactive_color.unwrap_or([0.3, 0.3, 0.3, 1.0]),
                enabled: layout.border.enabled.unwrap_or(true),
            },
            focus_ring: FocusRingConfig {
                width: layout.focus_ring.width.unwrap_or(4.0),
                active_color: layout.focus_ring.active_color.unwrap_or([0.4, 0.6, 1.0, 1.0]),
                inactive_color: layout.focus_ring.inactive_color.unwrap_or([0.3, 0.3, 0.3, 0.0]),
                enabled: layout.focus_ring.enabled.unwrap_or(true),
            },
            shadow: ShadowConfig {
                enabled: layout.shadow.enabled.unwrap_or(true),
                blur_radius: layout.shadow.blur_radius.unwrap_or(16.0),
                color: layout.shadow.color.unwrap_or([0.0, 0.0, 0.0, 0.4]),
                offset: Point::from((0.0, 4.0)),
            },
            overview_zoom: layout.overview_zoom.unwrap_or(0.25),
        })
    }
}
```

---

## Integration with Compositor

### DesktopCommand Dispatch

The compositor maps `DesktopCommand` variants to `Layout` method calls:

```rust
// In ai-os-compositor/src/commands.rs

fn handle_desktop_command(
    state: &mut CompositorState,
    command: DesktopCommand,
) -> Result<(), CommandError> {
    match command {
        DesktopCommand::FocusWindow(id) => {
            state.layout.focus_window_by_id(&id);
        }
        DesktopCommand::CloseWindow(id) => {
            if let Some(window) = state.layout.remove_window(&id) {
                window.send_close();
            }
        }
        DesktopCommand::MoveColumnLeft => state.layout.move_column_left(),
        DesktopCommand::MoveColumnRight => state.layout.move_column_right(),
        DesktopCommand::MoveWindowUp => state.layout.move_window_up(),
        DesktopCommand::MoveWindowDown => state.layout.move_window_down(),
        DesktopCommand::MaximizeColumn => state.layout.maximize_column(),
        DesktopCommand::SetColumnWidth(proportion) => {
            state.layout.set_column_width(proportion);
        }
        DesktopCommand::ToggleOverview => state.layout.toggle_overview(),
        DesktopCommand::SetWindowFullscreen(id, fs) => {
            state.layout.set_fullscreen(&id, fs);
        }
        DesktopCommand::SetWindowFloating(id, floating) => {
            state.layout.set_floating(&id, floating);
        }
        DesktopCommand::MoveWindowToWorkspace(id, name) => {
            state.layout.move_window_to_workspace(&id, &name);
        }
        DesktopCommand::SwitchWorkspace(name) => {
            state.layout.activate_workspace(&name);
        }
        DesktopCommand::ResizeWindow(id, w, h) => {
            state.layout.resize_window(&id, w, h);
        }
        DesktopCommand::MoveFloatingWindow(id, x, y) => {
            state.layout.move_floating_window(&id, x, y);
        }
        _ => {} // Non-layout commands handled elsewhere
    }
    Ok(())
}
```

### New Toplevel Handler

```rust
// In ai-os-compositor XdgShellHandler

fn new_toplevel(&mut self, surface: ToplevelSurface) {
    let app_id = surface.current_state().app_id.clone().unwrap_or_default();
    let title = surface.current_state().title.clone().unwrap_or_default();

    // Resolve window rules from config
    let config = self.config.load();
    let rules = ai_os_layout::resolve_window_rules(
        &config.window_rules,
        &app_id,
        &title,
        false, // not floating yet
        false, // not fullscreen yet
        self.startup_phase,
    );

    let window = MappedWindow::new(surface, rules.clone());
    let geometry = self.layout.add_window(window, &rules);

    // The layout computed where this window goes; the configure event
    // will carry the geometry to the client.
}
```

### Render Loop

```rust
// In ai-os-compositor render loop

fn render_output(&mut self, output: &Output, renderer: &mut GlesRenderer) {
    let elements = self.layout.render_elements(output, renderer);

    // Feed to smithay damage tracker
    self.damage_tracker.render_output(
        renderer,
        output,
        &elements,
        [0.1, 0.1, 0.1, 1.0], // background color
    );
}
```

### Animation Tick

```rust
// In compositor's frame callback (every ~16ms at 60fps)

fn on_frame(&mut self) {
    let dt = self.last_frame_time.elapsed().as_secs_f64();
    self.last_frame_time = Instant::now();

    self.layout.advance_animations(dt);

    if self.layout.has_active_animations() {
        // Schedule another frame even if no surface damage
        self.schedule_render();
    }
}
```

---

## Error Types

```rust
// src/error.rs

#[derive(Debug, thiserror::Error)]
pub enum LayoutError {
    #[error("workspace already exists: {0}")]
    WorkspaceExists(String),
    #[error("workspace not found: {0}")]
    WorkspaceNotFound(String),
    #[error("workspace not empty: {0}")]
    WorkspaceNotEmpty(String),
    #[error("window not found")]
    WindowNotFound,
    #[error("no outputs available")]
    NoOutputs,
}
```

---

## Testing Strategy

The `LayoutElement` trait enables headless testing with a mock window type.
Layout invariants are verified with `proptest` for randomized operation
sequences.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    /// Lightweight test window implementing LayoutElement.
    #[derive(Debug, Clone)]
    struct TestWindow {
        id: u64,
        size: Size<i32, Logical>,
        min_size: Size<i32, Logical>,
        max_size: Size<i32, Logical>,
        rules: ResolvedWindowRules,
    }

    impl LayoutElement for TestWindow {
        type Id = u64;

        fn id(&self) -> &u64 { &self.id }
        fn size(&self) -> Size<i32, Logical> { self.size }
        fn request_size(&mut self, size: Size<i32, Logical>, _: bool, _: Option<Transaction>) {
            self.size = size;
        }
        fn min_size(&self) -> Size<i32, Logical> { self.min_size }
        fn max_size(&self) -> Size<i32, Logical> { self.max_size }
        fn set_activated(&mut self, _: bool) {}
        fn rules(&self) -> &ResolvedWindowRules { &self.rules }
        fn is_dialog(&self) -> bool { false }
    }

    fn test_window(id: u64) -> TestWindow {
        TestWindow {
            id,
            size: Size::from((800, 600)),
            min_size: Size::from((100, 100)),
            max_size: Size::from((0, 0)),
            rules: ResolvedWindowRules::default(),
        }
    }

    fn test_options() -> Rc<Options> {
        // Minimal options for testing
        Rc::new(Options { /* ... defaults ... */ })
    }

    #[test]
    fn adding_window_creates_column_after_active() {
        let mut space = ScrollingSpace::new(test_options());
        space.set_view_size(Size::from((1920.0, 1080.0)));

        let w1 = Tile::new(test_window(1), test_options());
        let w2 = Tile::new(test_window(2), test_options());
        let w3 = Tile::new(test_window(3), test_options());

        space.add_tile(w1);
        assert_eq!(space.active_column_idx, 0);

        space.add_tile(w2);
        assert_eq!(space.active_column_idx, 1);
        assert_eq!(space.columns.len(), 2);

        // Focus back to first column, then add
        space.focus_left();
        assert_eq!(space.active_column_idx, 0);

        space.add_tile(w3);
        assert_eq!(space.active_column_idx, 1);
        assert_eq!(space.columns.len(), 3);
        // w3 is between w1 and w2
        assert_eq!(space.columns[1].active_tile().unwrap().window().id(), &3);
    }

    #[test]
    fn removing_only_tile_removes_column() {
        let mut space = ScrollingSpace::new(test_options());
        space.set_view_size(Size::from((1920.0, 1080.0)));

        let w1 = Tile::new(test_window(1), test_options());
        let w2 = Tile::new(test_window(2), test_options());

        space.add_tile(w1);
        space.add_tile(w2);
        assert_eq!(space.columns.len(), 2);

        space.remove_tile(&2);
        assert_eq!(space.columns.len(), 1);
        assert_eq!(space.active_column_idx, 0);
    }

    #[test]
    fn focus_does_not_wrap() {
        let mut space = ScrollingSpace::new(test_options());
        space.set_view_size(Size::from((1920.0, 1080.0)));

        let w1 = Tile::new(test_window(1), test_options());
        space.add_tile(w1);

        assert!(!space.focus_left());  // At left boundary
        assert!(!space.focus_right()); // At right boundary (only one column)
    }

    #[test]
    fn move_column_swaps_and_preserves_focus() {
        let mut space = ScrollingSpace::new(test_options());
        space.set_view_size(Size::from((1920.0, 1080.0)));

        let w1 = Tile::new(test_window(1), test_options());
        let w2 = Tile::new(test_window(2), test_options());
        let w3 = Tile::new(test_window(3), test_options());

        space.add_tile(w1);
        space.add_tile(w2);
        space.add_tile(w3);

        // Focus is on w3 (column 2). Move it left.
        space.move_column_left();

        // w3 should now be at index 1, still focused
        assert_eq!(space.active_column_idx, 1);
        assert_eq!(
            space.columns[1].active_tile().unwrap().window().id(),
            &3
        );
        // w2 should have moved to index 2
        assert_eq!(
            space.columns[2].active_tile().unwrap().window().id(),
            &2
        );
    }

    #[test]
    fn mru_list_tracks_focus_order() {
        let mut layout = Layout::<TestWindow>::new(test_options());
        layout.update_mru(&1);
        layout.update_mru(&2);
        layout.update_mru(&3);

        assert_eq!(layout.mru_list, vec![3, 2, 1]);

        // Refocus window 1 -- moves to front
        layout.update_mru(&1);
        assert_eq!(layout.mru_list, vec![1, 3, 2]);
    }

    #[test]
    fn center_focused_column_never() {
        let mut space = ScrollingSpace::new(test_options());
        space.set_view_size(Size::from((1920.0, 1080.0)));
        space.options = Rc::new(Options {
            center_focused_column: CenterFocusedColumn::Never,
            ..(*space.options).clone()
        });

        // With a narrow column well within view, offset should not change
        let target = space.target_view_offset_for_column(0);
        assert_eq!(target, 0.0); // First column, already at origin
    }

    #[test]
    fn spring_critically_damped_converges() {
        let params = SpringParams::new(1.0, 400.0, 0.5);
        let mut anim = Animation::spring(0.0, 100.0, 0.0, params);

        // Advance in 16ms steps
        for _ in 0..200 {
            anim.advance(0.016);
            if anim.is_done() {
                break;
            }
        }

        assert!(anim.is_done());
        assert!((anim.value() - 100.0).abs() < 1.0);
    }

    #[test]
    fn spring_underdamped_oscillates_then_converges() {
        let params = SpringParams::new(0.3, 400.0, 0.5);
        let mut anim = Animation::spring(0.0, 100.0, 0.0, params);

        let mut crossed_target = false;
        let mut prev = 0.0;

        for _ in 0..500 {
            anim.advance(0.016);
            let v = anim.value();
            // Detect overshoot past target
            if v > 100.0 && !crossed_target {
                crossed_target = true;
            }
            prev = v;
            if anim.is_done() {
                break;
            }
        }

        assert!(crossed_target, "underdamped spring should overshoot");
        assert!(anim.is_done());
    }

    #[test]
    fn window_rules_later_overrides_earlier() {
        let rules = vec![
            WindowRule {
                matches: vec![Match {
                    app_id: Some(regex::Regex::new("firefox").unwrap()),
                    title: None,
                    is_floating: None,
                    is_fullscreen: None,
                    at_startup: None,
                }],
                excludes: vec![],
                properties: WindowRuleProperties {
                    open_floating: Some(true),
                    ..Default::default()
                },
            },
            WindowRule {
                matches: vec![Match {
                    app_id: Some(regex::Regex::new("firefox").unwrap()),
                    title: None,
                    is_floating: None,
                    is_fullscreen: None,
                    at_startup: None,
                }],
                excludes: vec![],
                properties: WindowRuleProperties {
                    open_floating: Some(false),
                    ..Default::default()
                },
            },
        ];

        let resolved = resolve_window_rules(
            &rules, "firefox", "", false, false, false,
        );
        assert_eq!(resolved.open_floating, Some(false)); // Later wins
    }
}

/// Property-based tests using proptest for layout invariant verification.
#[cfg(test)]
mod proptests {
    use super::*;
    use proptest::prelude::*;

    /// Generate a random layout operation.
    #[derive(Clone, Debug)]
    enum Op {
        AddWindow(u64),
        RemoveWindow(u64),
        FocusLeft,
        FocusRight,
        FocusUp,
        FocusDown,
        MoveColumnLeft,
        MoveColumnRight,
    }

    fn arb_op() -> impl Strategy<Value = Op> {
        prop_oneof![
            (1..100u64).prop_map(Op::AddWindow),
            (1..100u64).prop_map(Op::RemoveWindow),
            Just(Op::FocusLeft),
            Just(Op::FocusRight),
            Just(Op::FocusUp),
            Just(Op::FocusDown),
            Just(Op::MoveColumnLeft),
            Just(Op::MoveColumnRight),
        ]
    }

    proptest! {
        #[test]
        fn layout_invariants_hold(ops in proptest::collection::vec(arb_op(), 1..200)) {
            let mut space = ScrollingSpace::<TestWindow>::new(test_options());
            space.set_view_size(Size::from((1920.0, 1080.0)));

            for op in ops {
                match op {
                    Op::AddWindow(id) => {
                        let tile = Tile::new(test_window(id), test_options());
                        space.add_tile(tile);
                    }
                    Op::RemoveWindow(id) => { space.remove_tile(&id); }
                    Op::FocusLeft => { space.focus_left(); }
                    Op::FocusRight => { space.focus_right(); }
                    Op::FocusUp => { space.focus_up(); }
                    Op::FocusDown => { space.focus_down(); }
                    Op::MoveColumnLeft => { space.move_column_left(); }
                    Op::MoveColumnRight => { space.move_column_right(); }
                }

                // Invariant 1: active_column_idx is always valid
                if !space.columns.is_empty() {
                    prop_assert!(space.active_column_idx < space.columns.len());
                }

                // Invariant 2: no empty columns exist
                for col in &space.columns {
                    prop_assert!(!col.is_empty());
                }

                // Invariant 3: active_tile_idx within each column is valid
                for col in &space.columns {
                    prop_assert!(col.active_tile_idx < col.tiles().len());
                }

                // Invariant 4: column count equals data count
                prop_assert_eq!(space.columns.len(), space.data.len());
            }
        }
    }
}
```

---

## Implementation Milestones

| Milestone           | What's Built                                                           | What Works                                                           |
| ------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------- |
| M1a-1: Columns      | ScrollingSpace, Column, Tile, ColumnWidth, column positioning          | Windows tile in columns, new windows open after active               |
| M1a-2: Scrolling    | ViewOffset, center-focused-column, visible column calculation          | Horizontal scrolling to bring focused column into view               |
| M1a-3: Focus/Move   | focus_left/right/up/down, move_column_left/right, move_tile_up/down    | Keyboard navigation and column reordering                            |
| M1a-4: Animation    | Spring physics (all 3 regimes), easing curves, SwipeTracker            | Smooth scroll, resize, and workspace switch animations               |
| M1b-1: Workspaces   | Monitor, Workspace, MonitorSet, workspace switch with spring animation | Multiple workspaces per output, animated switching                   |
| M1b-2: Floating     | FloatingSpace, dialog positioning, toggle tiling/floating              | Floating windows, dialogs centered over parent                       |
| M1b-3: Window Rules | WindowRule, Match, resolve_window_rules                                | Per-app rules: default width, open-on-workspace, open-floating       |
| M1b-4: Rendering    | render_elements, FocusRing, Shadow, visual_size/opacity                | Compositor can render layout with borders, shadows, focus ring       |
| M2a-1: MRU          | MRU window list, focus_window_mru, cross-workspace focus               | Alt-Tab window switching across all workspaces                       |
| M2a-2: Overview     | OverviewState, zoom animation, drag-and-drop scaffolding               | Overview mode with zoomed workspaces, window drag between workspaces |
| M2a-3: Gestures     | Gesture scrolling (horizontal), gesture workspace switch (vertical)    | Touchpad two-finger scroll and three-finger workspace switch         |
