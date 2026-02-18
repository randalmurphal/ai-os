# 07-terminal-integration: Implementation Guide

This document provides implementation-level detail for the terminal integration
subsystem. It takes the architectural decisions from `ARCHITECTURE.md` and
translates them into concrete Rust module structures for detecting terminal
state via shell integration IPC, optional escape-sequence parsing, and /proc
inspection.

**Approach:** Shell-integration IPC first, `/proc` fallback, title heuristics
for non-authoritative hints. No PTY interception, no terminal emulation.

---

## Module Structure

```
crates/ai-os-terminal/
  Cargo.toml
  src/
    lib.rs                # Public API: TerminalDetector struct
    detector.rs           # Terminal window identification (~100 lines)
    shell_ipc.rs          # Primary shell integration channel (~250 lines)
    osc.rs                # Optional OSC 7 / OSC 133 parsing for owned streams (~150 lines)
    title.rs              # Non-authoritative title heuristics (~100 lines)
    proc.rs               # /proc/PID/cwd fallback (~100 lines)
    scrollback.rs         # Scrollback access with redaction (~200 lines)
    error.rs              # TerminalError type (~30 lines)
```

Estimated total: ~750-950 lines for the `ai-os-terminal` crate.

---

## Dependencies

```toml
[dependencies]
ai-os-types = { path = "../ai-os-types" }
regex = "1"
tracing = "0.1"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
urlencoding = "2"
```

No async runtime is required; shell IPC can be handled with a blocking Unix
socket reader thread feeding calloop channels.

---

## Core Struct: TerminalDetector

```rust
// src/lib.rs

use regex::RegexSet;
use std::sync::Arc;

pub struct TerminalDetector {
    /// Compiled regex set for matching terminal emulator app_ids.
    terminal_app_ids: RegexSet,
    /// Known terminal emulator patterns.
    known_terminals: Vec<String>,
    /// Primary channel for structured shell updates.
    shell_updates: Arc<crate::shell_ipc::ShellIpcReceiver>,
}

impl TerminalDetector {
    pub fn new(
        extra_terminals: &[String],
        shell_updates: Arc<crate::shell_ipc::ShellIpcReceiver>,
    ) -> Self {
        let mut patterns = vec![
            "^foot$".to_string(),
            "^Alacritty$".to_string(),
            "^kitty$".to_string(),
            "^wezterm$".to_string(),
            "^org\\.wezfurlong\\.wezterm$".to_string(),
            "^com\\.mitchellh\\.ghostty$".to_string(),
            "^rio$".to_string(),
            "^st$".to_string(),
            "^xterm".to_string(),
            "^gnome-terminal".to_string(),
            "^konsole$".to_string(),
            "^terminator$".to_string(),
            "^tilix$".to_string(),
        ];

        // User-configured extra terminals
        patterns.extend(extra_terminals.iter().cloned());

        let terminal_app_ids = RegexSet::new(&patterns)
            .expect("terminal app_id patterns are valid regex");

        Self {
            terminal_app_ids,
            known_terminals: patterns,
            shell_updates,
        }
    }

    /// Check if a window app_id identifies a terminal emulator.
    pub fn is_terminal(&self, app_id: &str) -> bool {
        self.terminal_app_ids.is_match(app_id)
    }

    /// Apply structured state from shell integration IPC (primary path).
    pub fn apply_shell_update(&self, update: &crate::shell_ipc::ShellUpdate) -> TitleInfo {
        let mut info = TitleInfo::default();
        info.cwd = update.cwd.clone();
        info.command = update.command.clone();
        info.phase = update.phase.clone();
        info
    }

    /// Parse non-authoritative command hints from the title.
    pub fn parse_title_hint(&self, title: &str) -> TitleInfo {
        let mut info = TitleInfo::default();
        if let Some(command) = crate::title::extract_command_from_title(title) {
            info.command = Some(command);
        }
        info
    }

    /// Drain the latest shell update for a specific terminal window.
    pub fn take_shell_update(&self, window_id: WindowId) -> Option<crate::shell_ipc::ShellUpdate> {
        self.shell_updates.take(window_id)
    }

    /// Read CWD from /proc for a terminal's child process.
    pub fn read_proc_cwd(&self, pid: u32) -> Option<String> {
        crate::proc::read_cwd(pid)
    }

    /// Detect shell type from /proc/PID/exe or /proc/PID/cmdline.
    pub fn detect_shell(&self, pid: u32) -> Option<String> {
        crate::proc::detect_shell(pid)
    }
}

#[derive(Clone, Debug, Default)]
pub struct TitleInfo {
    pub cwd: Option<String>,
    pub command: Option<String>,
    pub phase: Option<String>, // prompt_start, cmd_start, cmd_end, etc.
}
```

---

## Shell IPC and Optional OSC Parsing

```rust
// src/shell_ipc.rs

#[derive(Clone, Debug, Deserialize)]
pub struct ShellUpdate {
    pub terminal_token: String,
    pub cwd: Option<String>,
    pub command: Option<String>,
    pub phase: Option<String>, // prompt_start, cmd_start, cmd_end
}

/// Receive JSON lines on a compositor-owned Unix socket.
/// Example shell-side payload:
/// {"terminal_token":"tok_abc...","cwd":"/home/user/repos/ai-os","command":"cargo test","phase":"cmd_start"}
pub fn start_shell_ipc_listener(
    socket_path: &Path,
    tx: calloop::channel::Sender<ShellUpdate>,
) -> Result<(), TerminalError> {
    // Listener thread accepts clients and forwards parsed updates over calloop channel.
    // Socket is runtime-dir scoped and only reachable inside the compositor-managed namespace.
    // terminal_token is minted by compositor and exported to the shell as
    // AI_OS_TERMINAL_TOKEN for unambiguous window/session binding.
    // Implementation omitted for brevity.
    Ok(())
}

// src/osc.rs

/// Optional parser for raw OSC 7 payload (ONLY when we own the terminal stream).
/// Input example: "file://host/home/user/path".
pub fn parse_osc7_payload(payload: &str) -> Option<String> {
    let after_scheme = payload.strip_prefix("file://")?;
    let path_start = after_scheme.find('/')?;
    let path = &after_scheme[path_start..];
    let decoded = urlencoding::decode(path).ok()?.to_string();
    if decoded.starts_with('/') { Some(decoded) } else { None }
}

/// Parse OSC 133 payload into phase tokens if present.
pub fn parse_osc133_phase(payload: &str) -> Option<String> {
    match payload {
        "A" => Some("prompt_start".into()),
        "B" => Some("cmd_start".into()),
        "C" => Some("cmd_executed".into()),
        "D" => Some("cmd_end".into()),
        _ => None,
    }
}

// src/title.rs

/// Non-authoritative title heuristic for command hints only.
pub fn extract_command_from_title(title: &str) -> Option<String> {
    let cleaned = title.trim();
    if cleaned.is_empty() || cleaned.starts_with('/') || cleaned.contains('@') {
        return None;
    }

    let command_part = cleaned.split(" - ").next().unwrap_or(cleaned);
    let first_word = command_part.split_whitespace().next()?;
    let skip = ["bash", "zsh", "fish", "sh", "dash", "tcsh", "csh"];
    if skip.contains(&first_word) {
        return None;
    }
    Some(command_part.to_string())
}
```

---

## /proc Inspection Fallback

```rust
// src/proc.rs

/// Read the current working directory of a process via /proc/PID/cwd.
pub fn read_cwd(pid: u32) -> Option<String> {
    std::fs::read_link(format!("/proc/{}/cwd", pid))
        .ok()
        .and_then(|p| p.to_str().map(String::from))
}

/// Detect the shell type by reading /proc/PID/exe.
/// Best-effort heuristic: may be wrong with tmux/screen, wrappers, or shell launchers.
pub fn detect_shell(pid: u32) -> Option<String> {
    // The terminal emulator's direct child is often (but not always) the shell.
    // This fallback must never overwrite fresher shell-IPC state.

    let children = read_children(pid)?;
    if children.is_empty() {
        return None;
    }

    // Check the first child (heuristic only)
    let child_pid = children[0];
    let exe = std::fs::read_link(format!("/proc/{}/exe", child_pid))
        .ok()?
        .file_name()?
        .to_string_lossy()
        .to_string();

    match exe.as_str() {
        "bash" | "zsh" | "fish" | "sh" | "dash" | "tcsh" | "csh" | "nu" | "elvish" => {
            Some(exe)
        }
        _ => None,
    }
}

/// Read child PIDs from /proc/PID/task/PID/children.
fn read_children(pid: u32) -> Option<Vec<u32>> {
    let path = format!("/proc/{}/task/{}/children", pid, pid);
    let contents = std::fs::read_to_string(&path).ok()?;
    let children: Vec<u32> = contents
        .split_whitespace()
        .filter_map(|s| s.parse().ok())
        .collect();
    Some(children)
}
```

---

## Scrollback Access (Gated)

Scrollback is intentionally separate from the main DesktopState due to
size concerns. Served on-demand when an authorized agent reads the FUSE
file `/desktop/windows/{id}/terminal/scrollback`.

```rust
// src/scrollback.rs

/// Credential patterns to redact from scrollback content.
const REDACT_PATTERNS: &[&str] = &[
    "KEY=",
    "SECRET=",
    "TOKEN=",
    "PASSWORD=",
    "PASSWD=",
    "API_KEY=",
    "AWS_ACCESS_KEY",
    "AWS_SECRET_ACCESS",
    "GITHUB_TOKEN",
    "NPM_TOKEN",
    "ANTHROPIC_API_KEY",
    "OPENAI_API_KEY",
];

/// Redact common credential patterns from scrollback text.
/// This is best-effort, not a security guarantee.
pub fn redact_credentials(text: &str) -> String {
    let mut result = String::with_capacity(text.len());

    for line in text.lines() {
        let mut redacted = false;
        for pattern in REDACT_PATTERNS {
            if line.to_uppercase().contains(pattern) {
                // Redact everything after the '=' on this line
                if let Some(eq_pos) = line.find('=') {
                    result.push_str(&line[..eq_pos + 1]);
                    result.push_str("[REDACTED]");
                } else {
                    result.push_str("[REDACTED LINE]");
                }
                redacted = true;
                break;
            }
        }
        if !redacted {
            result.push_str(line);
        }
        result.push('\n');
    }

    result
}
```

---

## Integration with Compositor

### Terminal State Updates

The compositor consumes shell IPC updates continuously and uses title changes
only as heuristic metadata:

```rust
// In compositor event loop:
// 1) On ShellUpdate event, apply authoritative terminal metadata.
// 2) On title change, apply heuristic command hints only.

fn on_shell_update(&mut self, update: ShellUpdate) {
    let window_id = match self.terminal_token_map.get(&update.terminal_token) {
        Some(id) => *id,
        None => {
            tracing::debug!("ignoring shell update with unknown terminal token");
            return;
        }
    };
    let win = match self.windows.get_mut(&window_id) {
        Some(w) => w,
        None => return,
    };

    // Only process terminals
    if !self.terminal_detector.is_terminal(&win.app_id) {
        return;
    }

    let info = self.terminal_detector.apply_shell_update(&update);

    let mut changed = false;

    if let Some(cwd) = info.cwd {
        if win.terminal_info.as_ref().and_then(|t| t.cwd.as_deref()) != Some(&cwd) {
            let terminal = win.terminal_info.get_or_insert(TerminalInfo::default());
            terminal.cwd = Some(cwd.clone());
            changed = true;

            // Emit event
            self.pending_events.push(DesktopEvent::TerminalCwdChanged {
                id: window_id,
                cwd,
            });
        }
    }

    if let Some(command) = info.command.clone() {
        if win.terminal_info.as_ref().and_then(|t| t.command.as_deref()) != Some(&command) {
            let terminal = win.terminal_info.get_or_insert(TerminalInfo::default());
            terminal.command = Some(command.clone());
            changed = true;

            self.pending_events.push(DesktopEvent::TerminalCommandChanged {
                id: window_id,
                command,
            });
        }
    }

    if let Some(phase) = info.phase {
        let terminal = win.terminal_info.get_or_insert(TerminalInfo::default());
        terminal.phase = Some(phase);
        changed = true;
    }

    // Detect shell type once (on first terminal detection)
    if win.terminal_info.as_ref().and_then(|t| t.shell.as_ref()).is_none() {
        if let Some(shell) = self.terminal_detector.detect_shell(win.pid) {
            let terminal = win.terminal_info.get_or_insert(TerminalInfo::default());
            terminal.shell = Some(shell);
            changed = true;
        }
    }

    // /proc/PID/cwd fallback if shell integration has not provided CWD
    // (best-effort only; do not override a recent IPC-provided cwd)
    if win.terminal_info.as_ref().and_then(|t| t.cwd.as_ref()).is_none() {
        if let Some(cwd) = self.terminal_detector.read_proc_cwd(win.pid) {
            let terminal = win.terminal_info.get_or_insert(TerminalInfo::default());
            terminal.cwd = Some(cwd);
            changed = true;
        }
    }

    if changed {
        self.publish_desktop_state();
    }
}

fn on_title_changed(&mut self, window_id: WindowId, new_title: &str) {
    let win = match self.windows.get_mut(&window_id) {
        Some(w) => w,
        None => return,
    };
    if !self.terminal_detector.is_terminal(&win.app_id) {
        return;
    }

    // Heuristic-only command hint from title (no OSC parsing here)
    let hint = self.terminal_detector.parse_title_hint(new_title);
    if let Some(command) = hint.command {
        let terminal = win.terminal_info.get_or_insert(TerminalInfo::default());
        if terminal.command.as_deref() != Some(&command) {
            terminal.command = Some(command.clone());
            self.pending_events.push(DesktopEvent::TerminalCommandChanged {
                id: window_id,
                command,
            });
        }
    }
}
```

---

## Testing Strategy

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use std::sync::Arc;

    #[test]
    fn test_is_terminal() {
        let shell_rx = Arc::new(crate::shell_ipc::ShellIpcReceiver::default());
        let detector = TerminalDetector::new(&[], shell_rx);
        assert!(detector.is_terminal("foot"));
        assert!(detector.is_terminal("Alacritty"));
        assert!(detector.is_terminal("kitty"));
        assert!(detector.is_terminal("org.wezfurlong.wezterm"));
        assert!(!detector.is_terminal("firefox"));
        assert!(!detector.is_terminal("code"));
    }

    #[test]
    fn test_osc7_payload_parsing() {
        assert_eq!(
            crate::osc::parse_osc7_payload("file://hostname/home/user/repos"),
            Some("/home/user/repos".to_string())
        );
        assert_eq!(
            crate::osc::parse_osc7_payload("file://localhost/home/user/path%20with%20spaces"),
            Some("/home/user/path with spaces".to_string())
        );
        assert_eq!(crate::osc::parse_osc7_payload("not-a-file-url"), None);
    }

    #[test]
    fn test_command_extraction() {
        assert_eq!(
            crate::title::extract_command_from_title("nvim src/main.rs - foot"),
            Some("nvim src/main.rs".to_string())
        );
        assert_eq!(crate::title::extract_command_from_title("bash"), None); // Shell, not a command
        assert_eq!(crate::title::extract_command_from_title("/home/user"), None); // Path
    }

    #[test]
    fn test_credential_redaction() {
        let input = "export API_KEY=sk-abc123\necho hello\nexport SECRET=hunter2\n";
        let redacted = redact_credentials(input);
        assert!(redacted.contains("[REDACTED]"));
        assert!(!redacted.contains("sk-abc123"));
        assert!(!redacted.contains("hunter2"));
        assert!(redacted.contains("echo hello"));
    }

}
```

---

## Implementation Milestones

| Milestone              | What's Built                                            | What Works                                        |
| ---------------------- | ------------------------------------------------------- | ------------------------------------------------- |
| M4c-1: Detection       | TerminalDetector, app_id matching                       | Terminal windows identified in DesktopState       |
| M4c-2: Shell IPC       | Structured shell update channel (`cwd`, command, phase) | `cat /desktop/windows/{id}/terminal/cwd` reliable |
| M4c-3: /proc fallback  | /proc/PID/cwd fallback, shell detection                 | CWD available even without shell integration      |
| M4c-4: Heuristic titles| Title command hints (non-authoritative)                | Command hints available when IPC missing          |
| M4c-5: Events          | TerminalCwdChanged, TerminalCommandChanged              | Agents notified of terminal state changes         |
| M4c-6: Scrollback      | Credential redaction, gated access                      | Authorized agents read filtered scrollback        |
