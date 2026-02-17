# 07-terminal-integration: Implementation Guide

This document provides implementation-level detail for the terminal integration
subsystem. It takes the architectural decisions from `ARCHITECTURE.md` and
translates them into concrete Rust module structures for detecting terminal
state via escape sequences and /proc inspection.

**Approach:** Passive detection only. No PTY interception, no terminal emulation.
The compositor reads standard OSC escape sequences from terminal window titles
and falls back to /proc inspection.

---

## Module Structure

```
crates/ai-os-terminal/
  Cargo.toml
  src/
    lib.rs                # Public API: TerminalDetector struct
    detector.rs           # Terminal window identification (~100 lines)
    osc.rs                # OSC 7 and OSC 133 parsing (~200 lines)
    proc.rs               # /proc/PID/cwd fallback (~100 lines)
    scrollback.rs         # Scrollback access with redaction (~200 lines)
    error.rs              # TerminalError type (~30 lines)
```

Estimated total: ~630-800 lines for the `ai-os-terminal` crate.

---

## Dependencies

```toml
[dependencies]
ai-os-types = { path = "../ai-os-types" }
regex = "1"
tracing = "0.1"
```

No heavy dependencies. The terminal subsystem is a pure detection library
with no async runtime or system service requirements.

---

## Core Struct: TerminalDetector

```rust
// src/lib.rs

use regex::RegexSet;

pub struct TerminalDetector {
    /// Compiled regex set for matching terminal emulator app_ids.
    terminal_app_ids: RegexSet,
    /// Known terminal emulator patterns.
    known_terminals: Vec<String>,
}

impl TerminalDetector {
    pub fn new(extra_terminals: &[String]) -> Self {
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
        }
    }

    /// Check if a window app_id identifies a terminal emulator.
    pub fn is_terminal(&self, app_id: &str) -> bool {
        self.terminal_app_ids.is_match(app_id)
    }

    /// Extract terminal state from a window title update.
    /// Parses OSC 7 (CWD) and OSC 133 (command boundaries) if present.
    pub fn parse_title_update(&self, title: &str) -> TitleInfo {
        let mut info = TitleInfo::default();

        // Try OSC 7 (CWD)
        if let Some(cwd) = crate::osc::parse_osc7(title) {
            info.cwd = Some(cwd);
        }

        // Try to extract command from title (heuristic)
        if let Some(command) = crate::osc::extract_command_from_title(title) {
            info.command = Some(command);
        }

        info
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
}
```

---

## OSC Escape Sequence Parsing

```rust
// src/osc.rs

/// Parse OSC 7 (CWD reporting) from a window title.
/// Format: \e]7;file://hostname/path\a
/// Terminals often pass this through to the window title.
/// Some terminals strip the ESC prefix, leaving just the URL.
pub fn parse_osc7(title: &str) -> Option<String> {
    // Look for file:// URL in the title
    if let Some(idx) = title.find("file://") {
        let url_part = &title[idx..];

        // Extract path: skip "file://hostname" and get the path
        // Format: file://hostname/absolute/path
        let after_scheme = &url_part["file://".len()..];

        // Find the hostname/path boundary (first '/' after hostname)
        if let Some(path_start) = after_scheme.find('/') {
            let path = &after_scheme[path_start..];

            // URL-decode the path
            let decoded = url_decode(path);

            // Strip trailing control characters or BEL
            let clean = decoded.trim_end_matches(|c: char| c.is_control());

            if !clean.is_empty() && clean.starts_with('/') {
                return Some(clean.to_string());
            }
        }
    }

    None
}

/// URL-decode a path string (%XX -> byte).
fn url_decode(input: &str) -> String {
    let mut result = String::with_capacity(input.len());
    let mut chars = input.chars();

    while let Some(c) = chars.next() {
        if c == '%' {
            let hex: String = chars.by_ref().take(2).collect();
            if hex.len() == 2 {
                if let Ok(byte) = u8::from_str_radix(&hex, 16) {
                    result.push(byte as char);
                    continue;
                }
            }
            result.push('%');
            result.push_str(&hex);
        } else {
            result.push(c);
        }
    }

    result
}

/// Try to extract the running command from a terminal title.
/// Many terminals set the title to "command - shell" or "user@host:path".
/// This is best-effort heuristic.
pub fn extract_command_from_title(title: &str) -> Option<String> {
    // Skip if title looks like just a path or user@host prompt
    if title.starts_with('/') || title.contains('@') {
        return None;
    }

    // Common pattern: "command args - terminal_name"
    // or just "command args" for some terminals
    let cleaned = title.trim();
    if cleaned.is_empty() {
        return None;
    }

    // If the title contains " - ", take the part before it
    let command_part = if let Some(idx) = cleaned.find(" - ") {
        &cleaned[..idx]
    } else {
        cleaned
    };

    // Skip if it looks like a shell prompt or path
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
/// Follows the child process chain to find the actual shell.
pub fn detect_shell(pid: u32) -> Option<String> {
    // The terminal emulator's direct child is usually the shell.
    // Read /proc/PID/task/PID/children to find the foreground group,
    // or just read the direct child's exe.

    let children = read_children(pid)?;
    if children.is_empty() {
        return None;
    }

    // Check the first child (usually the shell)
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

The compositor calls the terminal detector on every window title change:

```rust
// In compositor's CompositorHandler::commit() or title change handler

fn on_title_changed(&mut self, window_id: WindowId, new_title: &str) {
    let win = match self.windows.get_mut(&window_id) {
        Some(w) => w,
        None => return,
    };

    // Only process terminals
    if !self.terminal_detector.is_terminal(&win.app_id) {
        return;
    }

    // Parse title for OSC 7 (CWD) and command info
    let info = self.terminal_detector.parse_title_update(new_title);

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

    if let Some(command) = info.command {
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

    // Detect shell type once (on first terminal detection)
    if win.terminal_info.as_ref().and_then(|t| t.shell.as_ref()).is_none() {
        if let Some(shell) = self.terminal_detector.detect_shell(win.pid) {
            let terminal = win.terminal_info.get_or_insert(TerminalInfo::default());
            terminal.shell = Some(shell);
            changed = true;
        }
    }

    // /proc/PID/cwd fallback if OSC 7 not available
    if win.terminal_info.as_ref().and_then(|t| t.cwd.as_ref()).is_none() {
        if let Some(cwd) = self.terminal_detector.read_proc_cwd(win.pid) {
            let terminal = win.terminal_info.get_or_insert(TerminalInfo::default());
            terminal.cwd = Some(cwd);
            changed = true;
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

    #[test]
    fn test_is_terminal() {
        let detector = TerminalDetector::new(&[]);
        assert!(detector.is_terminal("foot"));
        assert!(detector.is_terminal("Alacritty"));
        assert!(detector.is_terminal("kitty"));
        assert!(detector.is_terminal("org.wezfurlong.wezterm"));
        assert!(!detector.is_terminal("firefox"));
        assert!(!detector.is_terminal("code"));
    }

    #[test]
    fn test_osc7_parsing() {
        assert_eq!(
            parse_osc7("file://hostname/home/user/repos"),
            Some("/home/user/repos".to_string())
        );
        assert_eq!(
            parse_osc7("file://localhost/home/user/path%20with%20spaces"),
            Some("/home/user/path with spaces".to_string())
        );
        assert_eq!(parse_osc7("just a title"), None);
    }

    #[test]
    fn test_command_extraction() {
        assert_eq!(
            extract_command_from_title("nvim src/main.rs - foot"),
            Some("nvim src/main.rs".to_string())
        );
        assert_eq!(extract_command_from_title("bash"), None); // Shell, not a command
        assert_eq!(extract_command_from_title("/home/user"), None); // Path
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

    #[test]
    fn test_url_decode() {
        assert_eq!(url_decode("/home/user/path%20name"), "/home/user/path name");
        assert_eq!(url_decode("/normal/path"), "/normal/path");
    }
}
```

---

## Implementation Milestones

| Milestone          | What's Built                              | What Works                                   |
| ------------------ | ----------------------------------------- | -------------------------------------------- |
| M4c-1: Detection   | TerminalDetector, app_id matching         | Terminal windows identified in DesktopState  |
| M4c-2: OSC parsing | OSC 7 CWD parsing from title updates      | `cat /desktop/windows/{id}/terminal/cwd`     |
| M4c-3: /proc       | /proc/PID/cwd fallback, shell detection   | CWD available even without OSC 7 support     |
| M4c-4: Events      | TerminalCwdChanged, TerminalCommandChanged | Agents notified of terminal state changes    |
| M4c-5: Scrollback  | Credential redaction, gated access        | Authorized agents read filtered scrollback   |
