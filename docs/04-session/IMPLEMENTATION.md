# 04-session-persistence: Implementation Guide

This document provides implementation-level detail for the session persistence
subsystem. It takes the architectural decisions from `ARCHITECTURE.md` and
translates them into concrete Rust module structures, state serialization,
heuristic window matching, clipboard history encryption, and restore mechanisms.

**Crates:** `serde_json` (state files), `rusqlite` 0.38 with `bundled-sqlcipher`
(encrypted clipboard history), `arc-swap` (non-blocking state reads).

---

## Module Structure

```
crates/ai-os-session/
  Cargo.toml
  src/
    lib.rs                # Public API: SessionManager struct, re-exports
    state.rs              # State file format, serialization (~200 lines)
    save.rs               # State saving: snapshot -> JSON file (~250 lines)
    restore.rs            # State restoring: JSON file -> RestoreHints (~350 lines)
    matching.rs           # Heuristic window matching for restore (~300 lines)
    clipboard.rs          # Encrypted clipboard history via SQLCipher (~300 lines)
    generations.rs        # Config/state generation management (~150 lines)
    error.rs              # SessionError type (~50 lines)
```

Estimated total: ~1,600-2,000 lines for the `ai-os-session` crate.

---

## Dependencies

```toml
[dependencies]
ai-os-types = { path = "../ai-os-types" }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
rusqlite = { version = "0.38", features = ["bundled-sqlcipher"] }
arc-swap = "1.7"
tracing = "0.1"
chrono = { version = "0.4", features = ["serde"] }
keyring = { version = "3", features = ["linux-native-sync-persistent"] }
secret-service = "4"
getrandom = "0.2"
hex = "0.4"
```

The `bundled-sqlcipher` feature statically links SQLCipher into the binary,
providing AES-256 encryption for clipboard history without an external library
dependency. `keyring` is primary key storage for SQLCipher material (kernel
keyring + Secret Service synchronized on Linux). Feature selection is explicit
because `keyring` has no default backend features.

---

## Core Struct: SessionManager

```rust
// src/lib.rs

use arc_swap::ArcSwap;
use std::path::{Path, PathBuf};
use std::sync::Arc;

pub struct SessionManager {
    /// Directory for state files: ~/.local/share/ai-os/sessions/
    state_dir: PathBuf,
    /// Directory for clipboard database: ~/.local/share/ai-os/
    data_dir: PathBuf,
    /// Desktop state snapshot (shared with compositor and FUSE).
    desktop_state: Arc<ArcSwap<DesktopState>>,
    /// Clipboard history database handle.
    clipboard_db: Option<ClipboardDb>,
    /// Maximum number of state file generations to keep.
    max_generations: usize,
    /// Auto-save interval in seconds.
    auto_save_interval_secs: u64,
}
```

---

## Public API

```rust
// src/lib.rs

impl SessionManager {
    pub fn new(
        data_dir: &Path,
        desktop_state: Arc<ArcSwap<DesktopState>>,
        max_generations: usize,
        auto_save_interval_secs: u64,
    ) -> Result<Self, SessionError>;

    /// Save the current desktop state to a new generation file.
    /// Reads from ArcSwap (non-blocking, no lock contention).
    pub fn save(&self) -> Result<PathBuf, SessionError>;

    /// Load restore hints from the latest state file.
    /// Returns hints that the compositor uses to place newly-opened windows.
    pub fn load_hints(&self) -> Result<Vec<RestoreHint>, SessionError>;

    /// Load restore hints from a specific generation.
    pub fn load_hints_from(&self, generation: usize) -> Result<Vec<RestoreHint>, SessionError>;

    /// Attempt to match a newly-opened window against restore hints.
    /// Returns the best match with placement info.
    pub fn match_window(
        &self,
        hints: &[RestoreHint],
        app_id: &str,
        title: &str,
    ) -> Option<WindowPlacement>;

    /// Clipboard history: add an entry.
    pub fn clipboard_push(&self, text: &str, mime_types: &[String]) -> Result<(), SessionError>;

    /// Clipboard history: search entries.
    pub fn clipboard_search(
        &self,
        query: &str,
        limit: usize,
    ) -> Result<Vec<ClipboardEntry>, SessionError>;

    /// Clipboard history: get recent entries.
    pub fn clipboard_recent(&self, limit: usize) -> Result<Vec<ClipboardEntry>, SessionError>;

    /// List available state file generations.
    pub fn list_generations(&self) -> Result<Vec<GenerationInfo>, SessionError>;

    /// Delete state file generations older than the max.
    pub fn prune_generations(&self) -> Result<usize, SessionError>;
}
```

---

## State File Format

```rust
// src/state.rs

use chrono::{DateTime, Utc};

/// On-disk session state. Serialized as JSON.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SessionState {
    pub version: u32,  // Currently 1
    pub timestamp: DateTime<Utc>,
    pub outputs: HashMap<String, OutputState>,
}

/// Per-output saved state.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct OutputState {
    pub workspaces: Vec<WorkspaceState>,
}

/// Per-workspace saved state.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct WorkspaceState {
    pub name: String,
    pub columns: Vec<ColumnState>,
}

/// Per-column saved state.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ColumnState {
    pub width: String,  // "proportion:0.5" or "fixed:800"
    pub tiles: Vec<TileState>,
}

/// Per-tile (window) saved state.
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct TileState {
    pub app_id: String,
    pub title: String,
    pub geometry: Geometry,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub restore_token: Option<String>,
}

/// Build a SessionState from the current DesktopState snapshot.
pub fn snapshot_state(state: &DesktopState) -> SessionState {
    let mut outputs = HashMap::new();

    // Group windows by output -> workspace -> column position
    for ws in &state.workspaces {
        let output_state = outputs
            .entry(ws.output.clone())
            .or_insert_with(|| OutputState { workspaces: Vec::new() });

        let mut tiles: Vec<TileState> = ws.window_ids.iter()
            .filter_map(|wid| state.windows.get(wid))
            .map(|win| TileState {
                app_id: win.app_id.clone(),
                title: win.title.clone(),
                geometry: win.geometry.clone(),
                restore_token: None, // Populated via xx-session-management-v1
            })
            .collect();

        // Single column for now; real implementation groups by column data
        // from the Layout engine (not available in DesktopState -- the
        // compositor passes column info when saving).
        output_state.workspaces.push(WorkspaceState {
            name: ws.name.clone(),
            columns: vec![ColumnState {
                width: "proportion:1.0".to_string(),
                tiles,
            }],
        });
    }

    SessionState {
        version: 1,
        timestamp: Utc::now(),
        outputs,
    }
}
```

---

## Save Logic

```rust
// src/save.rs

/// Save the current state as a numbered generation.
pub fn save_state(
    state_dir: &Path,
    desktop_state: &ArcSwap<DesktopState>,
    max_generations: usize,
) -> Result<PathBuf, SessionError> {
    let state = desktop_state.load();
    let session = crate::state::snapshot_state(&state);

    // Determine next generation number
    let generation = next_generation(state_dir)?;
    let filename = format!("state-{:05}.json", generation);
    let path = state_dir.join(&filename);

    // Atomic write: temp file + rename
    let tmp_path = state_dir.join(format!(".state-{:05}.json.tmp", generation));
    let contents = serde_json::to_string_pretty(&session)
        .map_err(|e| SessionError::SerializeFailed(e.to_string()))?;
    std::fs::write(&tmp_path, &contents)
        .map_err(|e| SessionError::WriteFailed(e.to_string()))?;
    std::fs::rename(&tmp_path, &path)
        .map_err(|e| SessionError::WriteFailed(e.to_string()))?;

    // Prune old generations
    prune_old_generations(state_dir, max_generations)?;

    tracing::info!(generation, path = %path.display(), "session state saved");
    Ok(path)
}

fn next_generation(state_dir: &Path) -> Result<usize, SessionError> {
    let mut max = 0;
    if let Ok(entries) = std::fs::read_dir(state_dir) {
        for entry in entries.flatten() {
            let name = entry.file_name().to_string_lossy().to_string();
            if let Some(num_str) = name.strip_prefix("state-").and_then(|s| s.strip_suffix(".json")) {
                if let Ok(num) = num_str.parse::<usize>() {
                    max = max.max(num);
                }
            }
        }
    }
    Ok(max + 1)
}

fn prune_old_generations(state_dir: &Path, max: usize) -> Result<(), SessionError> {
    let mut generations: Vec<(usize, PathBuf)> = Vec::new();

    if let Ok(entries) = std::fs::read_dir(state_dir) {
        for entry in entries.flatten() {
            let name = entry.file_name().to_string_lossy().to_string();
            if let Some(num_str) = name.strip_prefix("state-").and_then(|s| s.strip_suffix(".json")) {
                if let Ok(num) = num_str.parse::<usize>() {
                    generations.push((num, entry.path()));
                }
            }
        }
    }

    // Sort by generation number (ascending)
    generations.sort_by_key(|(num, _)| *num);

    // Delete oldest if over limit
    while generations.len() > max {
        if let Some((num, path)) = generations.first() {
            tracing::debug!(generation = num, "pruning old state file");
            let _ = std::fs::remove_file(path);
            generations.remove(0);
        }
    }

    Ok(())
}
```

---

## Restore Logic

```rust
// src/restore.rs

/// Hint for the compositor on how to place a restored window.
#[derive(Clone, Debug)]
pub struct RestoreHint {
    pub app_id: String,
    pub title_pattern: Option<String>,
    pub restore_token: Option<String>,
    pub target_workspace: String,
    pub target_output: String,
    pub target_geometry: Geometry,
    pub column_width: String,
    /// Set to true once this hint has been consumed by a matching window.
    pub consumed: bool,
}

/// Window placement result from matching.
#[derive(Clone, Debug)]
pub struct WindowPlacement {
    pub workspace: String,
    pub output: String,
    pub geometry: Geometry,
    pub column_width: String,
    pub restore_token: Option<String>,
}

/// Load hints from the latest state file.
pub fn load_latest_hints(state_dir: &Path) -> Result<Vec<RestoreHint>, SessionError> {
    let latest = find_latest_state_file(state_dir)?;
    load_hints_from_file(&latest)
}

fn find_latest_state_file(state_dir: &Path) -> Result<PathBuf, SessionError> {
    let mut best: Option<(usize, PathBuf)> = None;

    if let Ok(entries) = std::fs::read_dir(state_dir) {
        for entry in entries.flatten() {
            let name = entry.file_name().to_string_lossy().to_string();
            if let Some(num_str) = name.strip_prefix("state-").and_then(|s| s.strip_suffix(".json")) {
                if let Ok(num) = num_str.parse::<usize>() {
                    if best.as_ref().map_or(true, |(n, _)| num > *n) {
                        best = Some((num, entry.path()));
                    }
                }
            }
        }
    }

    best.map(|(_, path)| path)
        .ok_or(SessionError::NoStateFile)
}

fn load_hints_from_file(path: &Path) -> Result<Vec<RestoreHint>, SessionError> {
    let contents = std::fs::read_to_string(path)
        .map_err(|e| SessionError::ReadFailed(e.to_string()))?;
    let session: SessionState = serde_json::from_str(&contents)
        .map_err(|e| SessionError::DeserializeFailed(e.to_string()))?;

    let mut hints = Vec::new();

    for (output_name, output_state) in &session.outputs {
        for ws in &output_state.workspaces {
            for col in &ws.columns {
                for tile in &col.tiles {
                    hints.push(RestoreHint {
                        app_id: tile.app_id.clone(),
                        title_pattern: Some(tile.title.clone()),
                        restore_token: tile.restore_token.clone(),
                        target_workspace: ws.name.clone(),
                        target_output: output_name.clone(),
                        target_geometry: tile.geometry.clone(),
                        column_width: col.width.clone(),
                        consumed: false,
                    });
                }
            }
        }
    }

    Ok(hints)
}
```

---

## Heuristic Window Matching

Two-tier matching: optional restore token first (experimental), then
heuristic `app_id + title` as the primary cross-application path.

```rust
// src/matching.rs

/// Match a newly-opened window against available restore hints.
/// Returns the best match. Marks the hint as consumed on match.
pub fn find_best_match(
    hints: &mut [RestoreHint],
    app_id: &str,
    title: &str,
    restore_token: Option<&str>,
) -> Option<WindowPlacement> {
    // Tier 1: Exact restore token match (xx-session-management-v1, if present)
    if let Some(token) = restore_token {
        if let Some(hint) = hints.iter_mut()
            .filter(|h| !h.consumed)
            .find(|h| h.restore_token.as_deref() == Some(token))
        {
            hint.consumed = true;
            return Some(WindowPlacement {
                workspace: hint.target_workspace.clone(),
                output: hint.target_output.clone(),
                geometry: hint.target_geometry.clone(),
                column_width: hint.column_width.clone(),
                restore_token: hint.restore_token.clone(),
            });
        }
    }

    // Tier 2: Heuristic app_id + title matching
    let mut candidates: Vec<(usize, f64)> = hints.iter()
        .enumerate()
        .filter(|(_, h)| !h.consumed && h.app_id == app_id)
        .map(|(i, h)| (i, compute_title_similarity(&h.title_pattern, title)))
        .filter(|(_, score)| *score > 0.3) // Minimum similarity threshold
        .collect();

    // Sort by similarity (descending)
    candidates.sort_by(|a, b| b.1.partial_cmp(&a.1).unwrap_or(std::cmp::Ordering::Equal));

    if let Some((idx, _score)) = candidates.first() {
        let hint = &mut hints[*idx];
        hint.consumed = true;
        return Some(WindowPlacement {
            workspace: hint.target_workspace.clone(),
            output: hint.target_output.clone(),
            geometry: hint.target_geometry.clone(),
            column_width: hint.column_width.clone(),
            restore_token: hint.restore_token.clone(),
        });
    }

    None
}

/// Compute similarity between a saved title and a new window title.
/// Returns 0.0 (no match) to 1.0 (exact match).
fn compute_title_similarity(saved: &Option<String>, current: &str) -> f64 {
    let saved = match saved {
        Some(s) => s,
        None => return 0.0,
    };

    if saved == current {
        return 1.0;
    }

    // Substring match (e.g., saved "~/repos/ai-os" matches
    // "~/repos/ai-os - foot" or "nvim ~/repos/ai-os/...")
    if current.contains(saved.as_str()) || saved.contains(current) {
        return 0.8;
    }

    // Word overlap: count shared words / total unique words
    let saved_words: std::collections::HashSet<&str> = saved.split_whitespace().collect();
    let current_words: std::collections::HashSet<&str> = current.split_whitespace().collect();

    if saved_words.is_empty() || current_words.is_empty() {
        return 0.0;
    }

    let intersection = saved_words.intersection(&current_words).count();
    let union = saved_words.union(&current_words).count();

    if union == 0 { 0.0 } else { intersection as f64 / union as f64 }
}
```

---

## Encrypted Clipboard History

```rust
// src/clipboard.rs

use rusqlite::{Connection, params};

pub struct ClipboardDb {
    conn: Connection,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ClipboardEntry {
    pub id: i64,
    pub text: String,
    pub mime_types: Vec<String>,
    pub timestamp: String,
}

impl ClipboardDb {
    /// Open or create the encrypted clipboard database.
    pub fn open(data_dir: &Path) -> Result<Self, SessionError> {
        let db_path = data_dir.join("clipboard.db");
        let conn = Connection::open(&db_path)
            .map_err(|e| SessionError::ClipboardDbOpen(e.to_string()))?;

        // Enable SQLCipher encryption.
        // Key material is loaded from system secret storage:
        // 1) kernel keyring (preferred), 2) libsecret fallback.
        // Generated once and persisted; never derived from UID.
        let key = load_or_create_clipboard_key(
            data_dir,
            /* allow_insecure_file_fallback = */ false, // full-scope default
        )?;
        conn.execute_batch(&format!("PRAGMA key = '{}';", key))
            .map_err(|e| SessionError::ClipboardDbInit(e.to_string()))?;

        // Create tables if they don't exist
        conn.execute_batch(
            "CREATE TABLE IF NOT EXISTS clipboard (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                text TEXT NOT NULL,
                mime_types TEXT NOT NULL,
                timestamp TEXT NOT NULL DEFAULT (datetime('now'))
            );
            CREATE INDEX IF NOT EXISTS idx_clipboard_ts ON clipboard(timestamp DESC);"
        ).map_err(|e| SessionError::ClipboardDbInit(e.to_string()))?;

        Ok(Self { conn })
    }

    /// Add a clipboard entry. Deduplicates consecutive identical entries.
    pub fn push(&self, text: &str, mime_types: &[String]) -> Result<(), SessionError> {
        // Skip if identical to most recent entry
        let last: Option<String> = self.conn
            .query_row(
                "SELECT text FROM clipboard ORDER BY id DESC LIMIT 1",
                [],
                |row| row.get(0),
            )
            .ok();

        if last.as_deref() == Some(text) {
            return Ok(());
        }

        let mime_json = serde_json::to_string(mime_types).unwrap_or_default();
        self.conn.execute(
            "INSERT INTO clipboard (text, mime_types) VALUES (?1, ?2)",
            params![text, mime_json],
        ).map_err(|e| SessionError::ClipboardDbWrite(e.to_string()))?;

        // Trim to max entries (default 1000)
        self.conn.execute(
            "DELETE FROM clipboard WHERE id NOT IN (
                SELECT id FROM clipboard ORDER BY id DESC LIMIT 1000
            )",
            [],
        ).map_err(|e| SessionError::ClipboardDbWrite(e.to_string()))?;

        Ok(())
    }

    /// Search clipboard entries by substring.
    pub fn search(&self, query: &str, limit: usize) -> Result<Vec<ClipboardEntry>, SessionError> {
        let mut stmt = self.conn.prepare(
            "SELECT id, text, mime_types, timestamp FROM clipboard
             WHERE text LIKE ?1
             ORDER BY id DESC LIMIT ?2"
        ).map_err(|e| SessionError::ClipboardDbRead(e.to_string()))?;

        let pattern = format!("%{}%", query);
        let entries = stmt.query_map(params![pattern, limit as i64], |row| {
            let mime_json: String = row.get(2)?;
            let mime_types: Vec<String> = serde_json::from_str(&mime_json).unwrap_or_default();
            Ok(ClipboardEntry {
                id: row.get(0)?,
                text: row.get(1)?,
                mime_types,
                timestamp: row.get(3)?,
            })
        }).map_err(|e| SessionError::ClipboardDbRead(e.to_string()))?
          .collect::<Result<Vec<_>, _>>()
          .map_err(|e| SessionError::ClipboardDbRead(e.to_string()))?;

        Ok(entries)
    }

    /// Get the N most recent clipboard entries.
    pub fn recent(&self, limit: usize) -> Result<Vec<ClipboardEntry>, SessionError> {
        let mut stmt = self.conn.prepare(
            "SELECT id, text, mime_types, timestamp FROM clipboard
             ORDER BY id DESC LIMIT ?1"
        ).map_err(|e| SessionError::ClipboardDbRead(e.to_string()))?;

        let entries = stmt.query_map(params![limit as i64], |row| {
            let mime_json: String = row.get(2)?;
            let mime_types: Vec<String> = serde_json::from_str(&mime_json).unwrap_or_default();
            Ok(ClipboardEntry {
                id: row.get(0)?,
                text: row.get(1)?,
                mime_types,
                timestamp: row.get(3)?,
            })
        }).map_err(|e| SessionError::ClipboardDbRead(e.to_string()))?
          .collect::<Result<Vec<_>, _>>()
          .map_err(|e| SessionError::ClipboardDbRead(e.to_string()))?;

        Ok(entries)
    }
}

fn load_or_create_clipboard_key(
    data_dir: &Path,
    allow_insecure_file_fallback: bool,
) -> Result<String, SessionError> {
    const KEY_NAME: &str = "ai-os/clipboard-sqlcipher-v1";

    // 1) Preferred: kernel keyring via keyutils
    if let Ok(existing) = keyring_get(KEY_NAME) {
        return Ok(existing);
    }

    // 2) Fallback: Secret Service (libsecret-compatible providers)
    if let Ok(existing) = secret_service_get(KEY_NAME) {
        return Ok(existing);
    }

    // 3) Create fresh random key and persist to first available backend
    let mut raw = [0u8; 32];
    getrandom::getrandom(&mut raw)
        .map_err(|e| SessionError::ClipboardDbInit(format!("key generation failed: {e}")))?;
    let generated = hex::encode(raw);

    if keyring_set(KEY_NAME, &generated).is_ok() {
        return Ok(generated);
    }
    if secret_service_set(KEY_NAME, &generated).is_ok() {
        return Ok(generated);
    }

    // 4) Last resort (reduced mode only): file fallback under data dir.
    if allow_insecure_file_fallback {
        let fallback = data_dir.join("clipboard.key");
        std::fs::write(&fallback, generated.as_bytes())
            .map_err(|e| SessionError::ClipboardDbInit(format!("key store failed: {e}")))?;
        use std::os::unix::fs::PermissionsExt;
        let _ = std::fs::set_permissions(&fallback, std::fs::Permissions::from_mode(0o600));
        return Ok(generated);
    }

    Err(SessionError::ClipboardDbInit(
        "no secure key backend available; refusing insecure key fallback in full-scope mode".into(),
    ))
}
```

**Key rotation:** Store `key_version` in a small metadata table. Rotation writes
new entries with the new key, then re-encrypts historical rows in batches before
retiring the old key reference. If re-encryption is interrupted, both key
versions remain readable until migration completes.

---

## Generation Management

```rust
// src/generations.rs

#[derive(Clone, Debug)]
pub struct GenerationInfo {
    pub number: usize,
    pub path: PathBuf,
    pub timestamp: Option<DateTime<Utc>>,
    pub size_bytes: u64,
}

/// List all available state file generations, sorted newest first.
pub fn list_generations(state_dir: &Path) -> Result<Vec<GenerationInfo>, SessionError> {
    let mut gens = Vec::new();

    if let Ok(entries) = std::fs::read_dir(state_dir) {
        for entry in entries.flatten() {
            let name = entry.file_name().to_string_lossy().to_string();
            if let Some(num_str) = name.strip_prefix("state-").and_then(|s| s.strip_suffix(".json")) {
                if let Ok(num) = num_str.parse::<usize>() {
                    let metadata = entry.metadata().ok();
                    let size = metadata.as_ref().map(|m| m.len()).unwrap_or(0);

                    // Try to read timestamp from file content (first pass)
                    let timestamp = std::fs::read_to_string(entry.path())
                        .ok()
                        .and_then(|s| serde_json::from_str::<SessionState>(&s).ok())
                        .map(|s| s.timestamp);

                    gens.push(GenerationInfo {
                        number: num,
                        path: entry.path(),
                        timestamp,
                        size_bytes: size,
                    });
                }
            }
        }
    }

    gens.sort_by(|a, b| b.number.cmp(&a.number));
    Ok(gens)
}
```

---

## Integration with Compositor

### Auto-Save Timer

```rust
// In ai-os-compositor/src/main.rs

use calloop::timer::{Timer, TimeoutAction};

// Register auto-save timer (every 60 seconds)
let save_timer = Timer::from_duration(Duration::from_secs(60));
handle.insert_source(save_timer, |_deadline, _metadata, state| {
    if let Err(e) = state.ai_os.session.save() {
        tracing::warn!(error = %e, "auto-save failed");
    }
    TimeoutAction::ToDuration(Duration::from_secs(60))
})?;
```

### Restore on Startup

```rust
// In compositor startup sequence

let hints = session_manager.load_hints().unwrap_or_default();

// Store hints in compositor state for matching against new windows
state.ai_os.restore_hints = hints;

// In XdgShellHandler::new_toplevel():
fn new_toplevel(&mut self, surface: ToplevelSurface) {
    let app_id = surface.current_state().app_id.unwrap_or_default();
    let title = surface.current_state().title.unwrap_or_default();

    // Try to match against restore hints
    if let Some(placement) = crate::matching::find_best_match(
        &mut self.ai_os.restore_hints,
        &app_id,
        &title,
        None, // restore_token from xx-session-management-v1
    ) {
        // Place window according to saved state
        self.ai_os.layout.add_window_with_placement(surface, &placement);
    } else {
        // Default placement
        self.ai_os.layout.add_window(surface, &self.ai_os.config.load());
    }
}
```

### Clipboard Integration

```rust
// In compositor's wlr-data-control handler

// When clipboard content changes (new selection):
fn on_clipboard_changed(&mut self, text: String, mime_types: Vec<String>) {
    // Update DesktopState
    let mut state = self.build_desktop_state();
    state.clipboard_text = Some(text.clone());
    state.clipboard_mime_types = mime_types.clone();
    self.desktop_state.store(Arc::new(state));

    // Persist to clipboard history
    if let Err(e) = self.session.clipboard_push(&text, &mime_types) {
        tracing::warn!(error = %e, "clipboard history push failed");
    }
}
```

---

## Error Types

```rust
// src/error.rs

#[derive(Debug, thiserror::Error)]
pub enum SessionError {
    #[error("no state file found")]
    NoStateFile,
    #[error("state file read failed: {0}")]
    ReadFailed(String),
    #[error("state file write failed: {0}")]
    WriteFailed(String),
    #[error("serialize failed: {0}")]
    SerializeFailed(String),
    #[error("deserialize failed: {0}")]
    DeserializeFailed(String),
    #[error("clipboard database open failed: {0}")]
    ClipboardDbOpen(String),
    #[error("clipboard database init failed: {0}")]
    ClipboardDbInit(String),
    #[error("clipboard database write failed: {0}")]
    ClipboardDbWrite(String),
    #[error("clipboard database read failed: {0}")]
    ClipboardDbRead(String),
}
```

---

## Testing Strategy

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_title_similarity() {
        assert_eq!(compute_title_similarity(&Some("test".into()), "test"), 1.0);
        assert!(compute_title_similarity(&Some("~/repos/ai-os".into()), "~/repos/ai-os - foot") > 0.5);
        assert!(compute_title_similarity(&Some("foo".into()), "completely different") < 0.3);
        assert_eq!(compute_title_similarity(&None, "anything"), 0.0);
    }

    #[test]
    fn test_state_roundtrip() {
        let state = DesktopState::default();
        let session = snapshot_state(&state);
        let json = serde_json::to_string(&session).unwrap();
        let loaded: SessionState = serde_json::from_str(&json).unwrap();
        assert_eq!(loaded.version, 1);
    }

    #[test]
    fn test_generation_management() {
        let dir = tempfile::tempdir().unwrap();
        // Create 15 generations
        for i in 1..=15 {
            let path = dir.path().join(format!("state-{:05}.json", i));
            std::fs::write(&path, "{}").unwrap();
        }
        prune_old_generations(dir.path(), 10).unwrap();

        let gens = list_generations(dir.path()).unwrap();
        assert_eq!(gens.len(), 10);
        assert_eq!(gens[0].number, 15); // Most recent first
    }

    #[test]
    fn test_heuristic_matching() {
        let mut hints = vec![
            RestoreHint {
                app_id: "foot".into(),
                title_pattern: Some("~/repos/ai-os".into()),
                restore_token: None,
                target_workspace: "main".into(),
                target_output: "DP-1".into(),
                target_geometry: Geometry { x: 0, y: 0, width: 960, height: 1080 },
                column_width: "proportion:0.5".into(),
                consumed: false,
            },
        ];

        let result = find_best_match(&mut hints, "foot", "~/repos/ai-os - foot", None);
        assert!(result.is_some());
        assert_eq!(result.unwrap().workspace, "main");
        assert!(hints[0].consumed);

        // Second match should fail (hint consumed)
        let result2 = find_best_match(&mut hints, "foot", "~/repos/ai-os - foot", None);
        assert!(result2.is_none());
    }
}
```

---

## Implementation Milestones

| Milestone       | What's Built                               | What Works                                     |
| --------------- | ------------------------------------------ | ---------------------------------------------- |
| M4a-1: State    | SessionState struct, snapshot, save/load    | State file written on clean shutdown            |
| M4a-2: Restore  | RestoreHint, heuristic matching            | Windows placed at saved positions on restart    |
| M4a-3: Gens     | Generation management, pruning             | `ai-os-ctl session list/rollback` works         |
| M4a-4: Clip     | ClipboardDb with SQLCipher encryption      | Clipboard history persists across restarts      |
| M4a-5: Auto     | Auto-save timer, shutdown hook             | State saved every 60s + on SIGTERM              |
