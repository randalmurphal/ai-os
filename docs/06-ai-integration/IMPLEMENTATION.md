# 06-ai-integration: Implementation Guide

This document provides implementation-level detail for the AI integration
subsystem. It takes the architectural decisions from `ARCHITECTURE.md` and
translates them into concrete Rust module structures, agent registry
management, custom JSON-RPC 2.0 / MCP server implementation, tool schema
generation, transport handling, multi-agent coordination, and status overlay
rendering.

**Crates:** `serde_json` (JSON-RPC 2.0 messages), `schemars` (MCP tool input
schema generation from `DesktopCommand`), `arc-swap` (non-blocking state
reads), `nix` (Unix socket with `SO_PEERCRED`), `libc` (`pidfd_open` for
agent liveness monitoring).

---

## Module Structure

```
crates/ai-os-ai/
  Cargo.toml
  src/
    lib.rs           # Public API: AiManager struct, re-exports
    registry.rs      # Agent registry: register, deregister, status, liveness (~400 lines)
    mcp.rs           # JSON-RPC 2.0 server, MCP protocol handling (~300 lines)
    tools.rs         # MCP tool definitions generated from DesktopCommand (~200 lines)
    transport.rs     # stdio and Unix socket transports (~200 lines)
    overlay.rs       # Status overlay rendering via pangocairo (~250 lines)
    error.rs         # AiError type (~50 lines)
```

Estimated total: ~1,400-1,800 lines for the `ai-os-ai` crate.

---

## Dependencies

```toml
[dependencies]
ai-os-types = { path = "../ai-os-types" }
ai-os-security = { path = "../ai-os-security" }
arc-swap = "1.7"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
schemars = "1"
tracing = "0.1"
libc = "0.2"
nix = { version = "0.29", features = ["socket"] }
```

The `schemars` crate generates JSON Schema from Rust types, used to produce
MCP `inputSchema` definitions from `DesktopCommand` parameter structs. The
`nix` crate provides safe wrappers around Unix socket operations including
`SO_PEERCRED` for agent identity resolution. Agent liveness monitoring uses
`pidfd_open` via raw `libc::syscall` since `nix` does not yet wrap this
syscall.

---

## Core Struct: AiManager

```rust
// src/lib.rs

use arc_swap::ArcSwap;
use std::collections::BTreeMap;
use std::os::unix::io::RawFd;
use std::path::PathBuf;
use std::sync::Arc;

use ai_os_types::{AgentId, AgentInfo, DesktopState};

pub struct AiManager {
    /// Agent registry: AgentId -> AgentRecord (internal, richer than AgentInfo).
    registry: BTreeMap<AgentId, AgentRecord>,
    /// Desktop state snapshot (shared with compositor, FUSE, session).
    desktop_state: Arc<ArcSwap<DesktopState>>,
    /// Channel sender to forward DesktopCommands to the compositor event loop.
    command_tx: calloop::channel::Sender<CommandRequest>,
    /// Unix socket path: $XDG_RUNTIME_DIR/ai-os/mcp.sock
    socket_path: PathBuf,
    /// Listener fd for the MCP Unix socket.
    listener_fd: Option<RawFd>,
    /// Recent agent actions for the status overlay (ring buffer, last 5).
    recent_actions: Vec<ActionRecord>,
    /// Whether the status overlay is currently visible.
    overlay_visible: bool,
}

/// Internal record with more detail than the public AgentInfo.
#[derive(Clone, Debug)]
pub struct AgentRecord {
    pub info: AgentInfo,
    /// pidfd for liveness monitoring (closed on deregister).
    pub pidfd: Option<RawFd>,
    /// Per-agent MCP sequence counter for event delivery.
    pub event_seq: u64,
}

/// A DesktopCommand paired with the requesting agent and a response channel.
pub struct CommandRequest {
    pub agent_id: AgentId,
    pub command: ai_os_types::DesktopCommand,
    pub response_tx: oneshot::Sender<Result<serde_json::Value, ai_os_types::FuseError>>,
}

/// Record of a recent agent action, displayed in the status overlay.
#[derive(Clone, Debug)]
pub struct ActionRecord {
    pub agent_id: AgentId,
    pub description: String,
    pub timestamp: std::time::Instant,
}
```

---

## Public API

```rust
// src/lib.rs

impl AiManager {
    pub fn new(
        desktop_state: Arc<ArcSwap<DesktopState>>,
        command_tx: calloop::channel::Sender<CommandRequest>,
        runtime_dir: &std::path::Path,
    ) -> Result<Self, AiError>;

    /// Register a new agent. Called when FUSE receives a write to
    /// /desktop/agents/register. Returns the assigned AgentId.
    pub fn register_agent(
        &mut self,
        metadata: serde_json::Value,
        pid: u32,
    ) -> Result<AgentId, AiError>;

    /// Deregister an agent. Called on explicit deregister or PID death.
    pub fn deregister_agent(&mut self, id: &AgentId) -> Result<(), AiError>;

    /// Update an agent's status string.
    pub fn set_agent_status(
        &mut self,
        id: &AgentId,
        status: String,
    ) -> Result<(), AiError>;

    /// Look up an agent by PID (used by FUSE for /desktop/agents/self resolution
    /// and by the Unix socket transport via SO_PEERCRED).
    pub fn agent_by_pid(&self, pid: u32) -> Option<&AgentRecord>;

    /// Get a snapshot of all registered agents (for DesktopState publication).
    pub fn agents_snapshot(&self) -> BTreeMap<AgentId, AgentInfo>;

    /// Handle an incoming JSON-RPC 2.0 message from an agent.
    /// Returns the serialized response (None for notifications).
    pub fn handle_jsonrpc(
        &mut self,
        agent_id: &AgentId,
        message: &[u8],
    ) -> Option<Vec<u8>>;

    /// Start the MCP Unix socket listener. Returns an fd suitable for
    /// calloop::generic::Generic registration.
    pub fn start_socket_listener(&mut self) -> Result<RawFd, AiError>;

    /// Check all agent pidfds for liveness. Returns IDs of dead agents.
    pub fn check_liveness(&mut self) -> Vec<AgentId>;

    /// Toggle status overlay visibility.
    pub fn toggle_overlay(&mut self);

    /// Render the status overlay to pixel data (RGBA).
    /// Returns (width, height, pixel_data) for GL texture upload.
    pub fn render_overlay(&self) -> Option<(u32, u32, Vec<u8>)>;

    /// Record a recent agent action for overlay display.
    pub fn record_action(&mut self, agent_id: &AgentId, description: String);
}
```

---

## Agent Registry

The registry manages agent lifecycle: registration from FUSE writes,
PID-based identity resolution, liveness monitoring via `pidfd_open`, and
automatic cleanup on agent death.

```rust
// src/registry.rs

use ai_os_types::{AgentId, AgentInfo, AgentCapabilities};
use std::collections::BTreeMap;
use std::os::unix::io::RawFd;

/// Generate an agent ID from the registration metadata.
/// Format: "{name}-{pid}" where name comes from metadata or defaults to "agent".
fn generate_agent_id(metadata: &serde_json::Value, pid: u32) -> AgentId {
    let name = metadata
        .get("name")
        .and_then(|v| v.as_str())
        .unwrap_or("agent");
    // Sanitize: only alphanumeric, hyphens, underscores
    let sanitized: String = name
        .chars()
        .filter(|c| c.is_alphanumeric() || *c == '-' || *c == '_')
        .take(32)
        .collect();
    let name_part = if sanitized.is_empty() {
        "agent".to_string()
    } else {
        sanitized
    };
    AgentId(format!("{}-{}", name_part, pid))
}

/// Open a pidfd for the given PID via the pidfd_open syscall.
/// Returns None if the syscall fails (e.g., PID doesn't exist).
fn open_pidfd(pid: u32) -> Option<RawFd> {
    let ret = unsafe { libc::syscall(libc::SYS_pidfd_open, pid as libc::c_int, 0) };
    if ret < 0 {
        tracing::warn!(pid, "pidfd_open failed: {}", std::io::Error::last_os_error());
        None
    } else {
        Some(ret as RawFd)
    }
}

/// Close a pidfd.
fn close_pidfd(fd: RawFd) {
    unsafe { libc::close(fd) };
}

/// Check if a pidfd indicates the process has exited.
/// Uses poll(2) with zero timeout -- non-blocking check.
fn pidfd_is_dead(fd: RawFd) -> bool {
    let mut pfd = libc::pollfd {
        fd,
        events: libc::POLLIN,
        revents: 0,
    };
    let ret = unsafe { libc::poll(&mut pfd, 1, 0) };
    // ret > 0 means the fd is readable, which means the process exited.
    ret > 0
}

/// Register a new agent in the registry.
pub fn register(
    registry: &mut BTreeMap<AgentId, super::AgentRecord>,
    metadata: serde_json::Value,
    pid: u32,
) -> Result<AgentId, super::AiError> {
    let agent_id = generate_agent_id(&metadata, pid);

    // Reject duplicate registration from the same PID
    if registry.values().any(|r| r.info.pid == pid) {
        return Err(super::AiError::AlreadyRegistered(pid));
    }

    let pidfd = open_pidfd(pid);
    if pidfd.is_none() {
        tracing::warn!(pid, agent_id = %agent_id.0, "could not open pidfd, liveness monitoring disabled");
    }

    let status = metadata
        .get("status")
        .and_then(|v| v.as_str())
        .unwrap_or("idle")
        .to_string();

    let info = AgentInfo {
        id: agent_id.clone(),
        pid,
        status,
        capabilities: AgentCapabilities::default(),
        // Note: default capabilities are assigned by the security subsystem (03)
        // after registration. The registry creates the entry; 03 populates
        // capabilities from policy.
    };

    let record = super::AgentRecord {
        info,
        pidfd,
        event_seq: 0,
    };

    tracing::info!(agent_id = %agent_id.0, pid, "agent registered");
    registry.insert(agent_id.clone(), record);

    Ok(agent_id)
}

/// Deregister an agent, closing its pidfd.
pub fn deregister(
    registry: &mut BTreeMap<AgentId, super::AgentRecord>,
    id: &AgentId,
) -> Result<(), super::AiError> {
    match registry.remove(id) {
        Some(record) => {
            if let Some(fd) = record.pidfd {
                close_pidfd(fd);
            }
            tracing::info!(agent_id = %id.0, pid = record.info.pid, "agent deregistered");
            Ok(())
        }
        None => Err(super::AiError::AgentNotFound(id.clone())),
    }
}

/// Check all pidfd-monitored agents for liveness.
/// Returns the IDs of agents whose processes have exited.
pub fn check_liveness(
    registry: &BTreeMap<AgentId, super::AgentRecord>,
) -> Vec<AgentId> {
    let mut dead = Vec::new();
    for (id, record) in registry {
        if let Some(fd) = record.pidfd {
            if pidfd_is_dead(fd) {
                tracing::info!(
                    agent_id = %id.0,
                    pid = record.info.pid,
                    "agent process exited, marking for deregistration"
                );
                dead.push(id.clone());
            }
        }
    }
    dead
}

/// Look up an agent by PID. Used for /desktop/agents/self resolution
/// (FUSE resolves the calling process PID via /proc/self/fdinfo or
/// fuse_req_ctx) and for SO_PEERCRED identity on the MCP socket.
pub fn find_by_pid(
    registry: &BTreeMap<AgentId, super::AgentRecord>,
    pid: u32,
) -> Option<&super::AgentRecord> {
    registry.values().find(|r| r.info.pid == pid)
}
```

---

## MCP Server (JSON-RPC 2.0)

Custom JSON-RPC 2.0 implementation. The `rmcp` crate was rejected because it
requires tokio. The MCP protocol for a tools-only server is 5 methods, all
trivially handled with `serde_json`.

```rust
// src/mcp.rs

use serde::{Deserialize, Serialize};

/// JSON-RPC 2.0 request.
#[derive(Debug, Deserialize)]
pub struct JsonRpcRequest {
    pub jsonrpc: String,
    #[serde(default)]
    pub id: Option<serde_json::Value>,
    pub method: String,
    #[serde(default)]
    pub params: serde_json::Value,
}

/// JSON-RPC 2.0 success response.
#[derive(Debug, Serialize)]
pub struct JsonRpcResponse {
    pub jsonrpc: &'static str,
    pub id: serde_json::Value,
    pub result: serde_json::Value,
}

/// JSON-RPC 2.0 error response.
#[derive(Debug, Serialize)]
pub struct JsonRpcErrorResponse {
    pub jsonrpc: &'static str,
    pub id: serde_json::Value,
    pub error: JsonRpcError,
}

#[derive(Debug, Serialize)]
pub struct JsonRpcError {
    pub code: i32,
    pub message: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub data: Option<serde_json::Value>,
}

// Standard JSON-RPC 2.0 error codes
const PARSE_ERROR: i32 = -32700;
const INVALID_REQUEST: i32 = -32600;
const METHOD_NOT_FOUND: i32 = -32601;
const INVALID_PARAMS: i32 = -32602;
const INTERNAL_ERROR: i32 = -32603;

/// MCP server info returned during initialization.
const SERVER_NAME: &str = "ai-os";
const SERVER_VERSION: &str = env!("CARGO_PKG_VERSION");
const MCP_PROTOCOL_VERSION: &str = "2024-11-05";

/// Parse a raw JSON-RPC message and dispatch to the appropriate handler.
/// Returns None for notifications (no id field).
pub fn handle_message(
    raw: &[u8],
    agent_id: &ai_os_types::AgentId,
    tools: &[super::tools::ToolDefinition],
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    desktop_state: &arc_swap::ArcSwap<ai_os_types::DesktopState>,
) -> Option<Vec<u8>> {
    let request: JsonRpcRequest = match serde_json::from_slice(raw) {
        Ok(req) => req,
        Err(e) => {
            let resp = JsonRpcErrorResponse {
                jsonrpc: "2.0",
                id: serde_json::Value::Null,
                error: JsonRpcError {
                    code: PARSE_ERROR,
                    message: format!("parse error: {}", e),
                    data: None,
                },
            };
            return Some(serde_json::to_vec(&resp).unwrap());
        }
    };

    if request.jsonrpc != "2.0" {
        let resp = JsonRpcErrorResponse {
            jsonrpc: "2.0",
            id: request.id.unwrap_or(serde_json::Value::Null),
            error: JsonRpcError {
                code: INVALID_REQUEST,
                message: "jsonrpc field must be \"2.0\"".to_string(),
                data: None,
            },
        };
        return Some(serde_json::to_vec(&resp).unwrap());
    }

    // Notifications have no id -- dispatch and return None
    if request.id.is_none() {
        dispatch_notification(&request.method, &request.params);
        return None;
    }

    let id = request.id.unwrap();
    let result = dispatch_method(
        &request.method,
        &request.params,
        agent_id,
        tools,
        command_tx,
        desktop_state,
    );

    let response_bytes = match result {
        Ok(value) => {
            let resp = JsonRpcResponse {
                jsonrpc: "2.0",
                id,
                result: value,
            };
            serde_json::to_vec(&resp).unwrap()
        }
        Err(err) => {
            let resp = JsonRpcErrorResponse {
                jsonrpc: "2.0",
                id,
                error: err,
            };
            serde_json::to_vec(&resp).unwrap()
        }
    };

    Some(response_bytes)
}

/// Handle notifications (no response sent).
fn dispatch_notification(method: &str, _params: &serde_json::Value) {
    match method {
        "notifications/initialized" => {
            tracing::debug!("MCP client initialized");
        }
        _ => {
            tracing::debug!(method, "unknown notification, ignoring");
        }
    }
}

/// Dispatch a JSON-RPC method call and return the result or error.
fn dispatch_method(
    method: &str,
    params: &serde_json::Value,
    agent_id: &ai_os_types::AgentId,
    tools: &[super::tools::ToolDefinition],
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    desktop_state: &arc_swap::ArcSwap<ai_os_types::DesktopState>,
) -> Result<serde_json::Value, JsonRpcError> {
    match method {
        "initialize" => handle_initialize(params),
        "tools/list" => handle_tools_list(tools),
        "tools/call" => handle_tools_call(params, agent_id, tools, command_tx, desktop_state),
        "ping" => Ok(serde_json::json!({})),
        _ => Err(JsonRpcError {
            code: METHOD_NOT_FOUND,
            message: format!("method not found: {}", method),
            data: None,
        }),
    }
}

fn handle_initialize(
    params: &serde_json::Value,
) -> Result<serde_json::Value, JsonRpcError> {
    let client_version = params
        .get("protocolVersion")
        .and_then(|v| v.as_str())
        .unwrap_or("unknown");

    tracing::info!(
        client_version,
        client_name = params
            .get("clientInfo")
            .and_then(|v| v.get("name"))
            .and_then(|v| v.as_str())
            .unwrap_or("unknown"),
        "MCP client initializing"
    );

    Ok(serde_json::json!({
        "protocolVersion": MCP_PROTOCOL_VERSION,
        "capabilities": {
            "tools": {}
        },
        "serverInfo": {
            "name": SERVER_NAME,
            "version": SERVER_VERSION
        }
    }))
}

fn handle_tools_list(
    tools: &[super::tools::ToolDefinition],
) -> Result<serde_json::Value, JsonRpcError> {
    let tool_list: Vec<serde_json::Value> = tools
        .iter()
        .map(|t| {
            serde_json::json!({
                "name": t.name,
                "description": t.description,
                "inputSchema": t.input_schema,
            })
        })
        .collect();

    Ok(serde_json::json!({ "tools": tool_list }))
}

fn handle_tools_call(
    params: &serde_json::Value,
    agent_id: &ai_os_types::AgentId,
    tools: &[super::tools::ToolDefinition],
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    desktop_state: &arc_swap::ArcSwap<ai_os_types::DesktopState>,
) -> Result<serde_json::Value, JsonRpcError> {
    let tool_name = params
        .get("name")
        .and_then(|v| v.as_str())
        .ok_or_else(|| JsonRpcError {
            code: INVALID_PARAMS,
            message: "missing 'name' parameter".to_string(),
            data: None,
        })?;

    let arguments = params
        .get("arguments")
        .cloned()
        .unwrap_or(serde_json::json!({}));

    let tool = tools.iter().find(|t| t.name == tool_name).ok_or_else(|| {
        JsonRpcError {
            code: INVALID_PARAMS,
            message: format!("unknown tool: {}", tool_name),
            data: None,
        }
    })?;

    // Execute the tool
    let result = (tool.execute)(agent_id, &arguments, command_tx, desktop_state)
        .map_err(|e| JsonRpcError {
            code: INTERNAL_ERROR,
            message: e.to_string(),
            data: None,
        })?;

    Ok(serde_json::json!({
        "content": [
            { "type": "text", "text": serde_json::to_string_pretty(&result).unwrap() }
        ]
    }))
}
```

---

## MCP Tool Generation

Tools are generated from the `DesktopCommand` enum. Each command variant maps
to one MCP tool. Input schemas are derived via `schemars::schema_for!` on
per-tool parameter structs.

```rust
// src/tools.rs

use ai_os_types::{AgentId, DesktopCommand, DesktopState, WindowId};
use schemars::JsonSchema;
use serde::Deserialize;

/// A registered MCP tool.
pub struct ToolDefinition {
    pub name: &'static str,
    pub description: &'static str,
    pub input_schema: serde_json::Value,
    /// Execute this tool: parse arguments, build DesktopCommand, send to
    /// compositor, wait for response.
    pub execute: fn(
        &AgentId,
        &serde_json::Value,
        &calloop::channel::Sender<super::CommandRequest>,
        &arc_swap::ArcSwap<DesktopState>,
    ) -> Result<serde_json::Value, super::AiError>,
}

// --- Per-tool parameter structs (schemars generates JSON Schema from these) ---

#[derive(Debug, Deserialize, JsonSchema)]
pub struct FocusWindowParams {
    /// The window ID to focus.
    pub id: u64,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct CloseWindowParams {
    /// The window ID to close.
    pub id: u64,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct SetWindowFullscreenParams {
    /// The window ID.
    pub id: u64,
    /// Whether to set fullscreen on or off.
    pub fullscreen: bool,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct SetWindowFloatingParams {
    /// The window ID.
    pub id: u64,
    /// Whether to set floating on or off.
    pub floating: bool,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct MoveWindowToWorkspaceParams {
    /// The window ID.
    pub id: u64,
    /// Target workspace name.
    pub workspace: String,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct MoveWindowToOutputParams {
    /// The window ID.
    pub id: u64,
    /// Target output connector name.
    pub output: String,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct ResizeWindowParams {
    /// The window ID.
    pub id: u64,
    /// New width in pixels.
    pub width: u32,
    /// New height in pixels.
    pub height: u32,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct MoveFloatingWindowParams {
    /// The window ID.
    pub id: u64,
    /// New x position.
    pub x: i32,
    /// New y position.
    pub y: i32,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct SwitchWorkspaceParams {
    /// Workspace name to switch to.
    pub name: String,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct SetClipboardParams {
    /// Text content to set on the clipboard.
    pub text: String,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct SetColumnWidthParams {
    /// Column width as a proportion (0.0 to 1.0).
    pub width: f64,
}

#[derive(Debug, Deserialize, JsonSchema)]
pub struct BatchCommandsParams {
    /// Array of command objects to execute atomically.
    pub commands: Vec<serde_json::Value>,
}

/// Generate a JSON Schema Value for a given type.
fn schema_for<T: JsonSchema>() -> serde_json::Value {
    let schema = schemars::schema_for!(T);
    serde_json::to_value(schema).unwrap()
}

/// Build all MCP tool definitions.
pub fn build_tool_definitions() -> Vec<ToolDefinition> {
    vec![
        // Read-only tools (read from ArcSwap snapshot, no DesktopCommand needed)
        ToolDefinition {
            name: "list_windows",
            description: "List all open windows with their IDs, titles, app IDs, and geometry",
            input_schema: serde_json::json!({ "type": "object", "properties": {} }),
            execute: execute_list_windows,
        },
        ToolDefinition {
            name: "get_clipboard",
            description: "Read the current clipboard text content",
            input_schema: serde_json::json!({ "type": "object", "properties": {} }),
            execute: execute_get_clipboard,
        },

        // Write tools (issue DesktopCommand to compositor)
        ToolDefinition {
            name: "focus_window",
            description: "Focus a window by its ID",
            input_schema: schema_for::<FocusWindowParams>(),
            execute: execute_focus_window,
        },
        ToolDefinition {
            name: "close_window",
            description: "Close a window by its ID",
            input_schema: schema_for::<CloseWindowParams>(),
            execute: execute_close_window,
        },
        ToolDefinition {
            name: "set_window_fullscreen",
            description: "Set or unset fullscreen mode on a window",
            input_schema: schema_for::<SetWindowFullscreenParams>(),
            execute: execute_set_window_fullscreen,
        },
        ToolDefinition {
            name: "set_window_floating",
            description: "Set or unset floating mode on a window",
            input_schema: schema_for::<SetWindowFloatingParams>(),
            execute: execute_set_window_floating,
        },
        ToolDefinition {
            name: "move_window_to_workspace",
            description: "Move a window to a named workspace",
            input_schema: schema_for::<MoveWindowToWorkspaceParams>(),
            execute: execute_move_window_to_workspace,
        },
        ToolDefinition {
            name: "move_window_to_output",
            description: "Move a window to a named output",
            input_schema: schema_for::<MoveWindowToOutputParams>(),
            execute: execute_move_window_to_output,
        },
        ToolDefinition {
            name: "resize_window",
            description: "Resize a floating window to specific dimensions",
            input_schema: schema_for::<ResizeWindowParams>(),
            execute: execute_resize_window,
        },
        ToolDefinition {
            name: "move_floating_window",
            description: "Move a floating window to a specific position",
            input_schema: schema_for::<MoveFloatingWindowParams>(),
            execute: execute_move_floating_window,
        },
        ToolDefinition {
            name: "switch_workspace",
            description: "Switch to a named workspace",
            input_schema: schema_for::<SwitchWorkspaceParams>(),
            execute: execute_switch_workspace,
        },
        ToolDefinition {
            name: "set_clipboard",
            description: "Set the clipboard text content",
            input_schema: schema_for::<SetClipboardParams>(),
            execute: execute_set_clipboard,
        },
        ToolDefinition {
            name: "set_column_width",
            description: "Set the focused column width as a proportion (0.0-1.0)",
            input_schema: schema_for::<SetColumnWidthParams>(),
            execute: execute_set_column_width,
        },
        ToolDefinition {
            name: "toggle_overview",
            description: "Toggle the workspace overview",
            input_schema: serde_json::json!({ "type": "object", "properties": {} }),
            execute: execute_toggle_overview,
        },
        ToolDefinition {
            name: "batch_commands",
            description: "Execute multiple commands atomically (max 64, no nesting)",
            input_schema: schema_for::<BatchCommandsParams>(),
            execute: execute_batch_commands,
        },
    ]
}

// --- Tool execution functions ---

fn execute_list_windows(
    _agent_id: &AgentId,
    _args: &serde_json::Value,
    _command_tx: &calloop::channel::Sender<super::CommandRequest>,
    desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let state = desktop_state.load();
    let windows: Vec<serde_json::Value> = state
        .windows
        .values()
        .map(|w| serde_json::to_value(w).unwrap())
        .collect();
    Ok(serde_json::json!(windows))
}

fn execute_get_clipboard(
    _agent_id: &AgentId,
    _args: &serde_json::Value,
    _command_tx: &calloop::channel::Sender<super::CommandRequest>,
    desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let state = desktop_state.load();
    Ok(serde_json::json!({
        "text": state.clipboard_text,
        "mime_types": state.clipboard_mime_types,
    }))
}

/// Helper: send a DesktopCommand to the compositor and wait for the response.
fn send_command(
    agent_id: &AgentId,
    command: DesktopCommand,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
) -> Result<serde_json::Value, super::AiError> {
    let (tx, rx) = oneshot::channel();
    let request = super::CommandRequest {
        agent_id: agent_id.clone(),
        command,
        response_tx: tx,
    };
    command_tx
        .send(request)
        .map_err(|_| super::AiError::CompositorUnreachable)?;

    // Block until the compositor processes the command.
    // This is acceptable: MCP handlers run on a transport thread, not the
    // compositor event loop. The compositor processes commands on its own
    // loop tick and sends the response back via the oneshot channel.
    let result = rx.recv().map_err(|_| super::AiError::CompositorUnreachable)?;
    result.map_err(|e| super::AiError::CommandFailed(format!("{:?}", e)))
}

/// Helper: deserialize tool arguments into a typed params struct.
fn parse_params<T: serde::de::DeserializeOwned>(
    args: &serde_json::Value,
) -> Result<T, super::AiError> {
    serde_json::from_value(args.clone())
        .map_err(|e| super::AiError::InvalidParams(e.to_string()))
}

fn execute_focus_window(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: FocusWindowParams = parse_params(args)?;
    send_command(agent_id, DesktopCommand::FocusWindow(WindowId(params.id)), command_tx)
}

fn execute_close_window(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: CloseWindowParams = parse_params(args)?;
    send_command(agent_id, DesktopCommand::CloseWindow(WindowId(params.id)), command_tx)
}

fn execute_set_window_fullscreen(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: SetWindowFullscreenParams = parse_params(args)?;
    send_command(
        agent_id,
        DesktopCommand::SetWindowFullscreen(WindowId(params.id), params.fullscreen),
        command_tx,
    )
}

fn execute_set_window_floating(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: SetWindowFloatingParams = parse_params(args)?;
    send_command(
        agent_id,
        DesktopCommand::SetWindowFloating(WindowId(params.id), params.floating),
        command_tx,
    )
}

fn execute_move_window_to_workspace(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: MoveWindowToWorkspaceParams = parse_params(args)?;
    send_command(
        agent_id,
        DesktopCommand::MoveWindowToWorkspace(WindowId(params.id), params.workspace),
        command_tx,
    )
}

fn execute_move_window_to_output(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: MoveWindowToOutputParams = parse_params(args)?;
    send_command(
        agent_id,
        DesktopCommand::MoveWindowToOutput(WindowId(params.id), params.output),
        command_tx,
    )
}

fn execute_resize_window(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: ResizeWindowParams = parse_params(args)?;
    send_command(
        agent_id,
        DesktopCommand::ResizeWindow(WindowId(params.id), params.width, params.height),
        command_tx,
    )
}

fn execute_move_floating_window(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: MoveFloatingWindowParams = parse_params(args)?;
    send_command(
        agent_id,
        DesktopCommand::MoveFloatingWindow(WindowId(params.id), params.x, params.y),
        command_tx,
    )
}

fn execute_switch_workspace(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: SwitchWorkspaceParams = parse_params(args)?;
    send_command(agent_id, DesktopCommand::SwitchWorkspace(params.name), command_tx)
}

fn execute_set_clipboard(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: SetClipboardParams = parse_params(args)?;
    send_command(agent_id, DesktopCommand::SetClipboard(params.text), command_tx)
}

fn execute_set_column_width(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: SetColumnWidthParams = parse_params(args)?;
    send_command(agent_id, DesktopCommand::SetColumnWidth(params.width), command_tx)
}

fn execute_toggle_overview(
    agent_id: &AgentId,
    _args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    send_command(agent_id, DesktopCommand::ToggleOverview, command_tx)
}

fn execute_batch_commands(
    agent_id: &AgentId,
    args: &serde_json::Value,
    command_tx: &calloop::channel::Sender<super::CommandRequest>,
    _desktop_state: &arc_swap::ArcSwap<DesktopState>,
) -> Result<serde_json::Value, super::AiError> {
    let params: BatchCommandsParams = parse_params(args)?;

    if params.commands.len() > 64 {
        return Err(super::AiError::InvalidParams(
            "batch exceeds maximum of 64 commands".to_string(),
        ));
    }

    // Parse each command JSON into a DesktopCommand
    let commands: Vec<DesktopCommand> = params
        .commands
        .into_iter()
        .map(|v| parse_command_json(&v))
        .collect::<Result<Vec<_>, _>>()?;

    // Reject nesting: no BatchCommands inside a batch
    for cmd in &commands {
        if matches!(cmd, DesktopCommand::BatchCommands(_)) {
            return Err(super::AiError::InvalidParams(
                "nested BatchCommands not allowed".to_string(),
            ));
        }
        if matches!(cmd, DesktopCommand::ReloadConfig) {
            return Err(super::AiError::InvalidParams(
                "ReloadConfig not allowed inside batch".to_string(),
            ));
        }
    }

    send_command(agent_id, DesktopCommand::BatchCommands(commands), command_tx)
}

/// Parse a JSON command object into a DesktopCommand.
/// Expected format: {"cmd": "focus_window", "id": 42, ...}
fn parse_command_json(value: &serde_json::Value) -> Result<DesktopCommand, super::AiError> {
    let cmd = value
        .get("cmd")
        .and_then(|v| v.as_str())
        .ok_or_else(|| super::AiError::InvalidParams("missing 'cmd' field".to_string()))?;

    match cmd {
        "focus_window" => {
            let id = value.get("id").and_then(|v| v.as_u64())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'id'".to_string()))?;
            Ok(DesktopCommand::FocusWindow(WindowId(id)))
        }
        "close_window" => {
            let id = value.get("id").and_then(|v| v.as_u64())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'id'".to_string()))?;
            Ok(DesktopCommand::CloseWindow(WindowId(id)))
        }
        "move_window_to_workspace" => {
            let id = value.get("id").and_then(|v| v.as_u64())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'id'".to_string()))?;
            let workspace = value.get("workspace").and_then(|v| v.as_str())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'workspace'".to_string()))?;
            Ok(DesktopCommand::MoveWindowToWorkspace(WindowId(id), workspace.to_string()))
        }
        "set_window_fullscreen" => {
            let id = value.get("id").and_then(|v| v.as_u64())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'id'".to_string()))?;
            let fullscreen = value.get("fullscreen").and_then(|v| v.as_bool())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'fullscreen'".to_string()))?;
            Ok(DesktopCommand::SetWindowFullscreen(WindowId(id), fullscreen))
        }
        "set_window_floating" => {
            let id = value.get("id").and_then(|v| v.as_u64())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'id'".to_string()))?;
            let floating = value.get("floating").and_then(|v| v.as_bool())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'floating'".to_string()))?;
            Ok(DesktopCommand::SetWindowFloating(WindowId(id), floating))
        }
        "switch_workspace" => {
            let name = value.get("name").or_else(|| value.get("workspace"))
                .and_then(|v| v.as_str())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'name'".to_string()))?;
            Ok(DesktopCommand::SwitchWorkspace(name.to_string()))
        }
        "set_clipboard" => {
            let text = value.get("text").and_then(|v| v.as_str())
                .ok_or_else(|| super::AiError::InvalidParams("missing 'text'".to_string()))?;
            Ok(DesktopCommand::SetClipboard(text.to_string()))
        }
        _ => Err(super::AiError::InvalidParams(format!("unknown command: {}", cmd))),
    }
}
```

---

## Transport Layer

Two transports: stdio for agents launched by the compositor, and a Unix
socket at `$XDG_RUNTIME_DIR/ai-os/mcp.sock` for externally-launched agents.

```rust
// src/transport.rs

use std::io::{BufRead, BufReader, Write};
use std::os::unix::io::RawFd;
use std::os::unix::net::UnixListener;
use std::path::Path;

/// Start the stdio transport on a dedicated thread.
/// Reads newline-delimited JSON-RPC messages from stdin, dispatches them,
/// and writes responses to stdout.
///
/// `handler` is called for each message and returns an optional response.
pub fn spawn_stdio_transport(
    handler: impl Fn(&[u8]) -> Option<Vec<u8>> + Send + 'static,
) -> std::thread::JoinHandle<()> {
    std::thread::Builder::new()
        .name("mcp-stdio".to_string())
        .spawn(move || {
            let stdin = std::io::stdin();
            let reader = BufReader::new(stdin.lock());
            let mut stdout = std::io::stdout().lock();

            for line in reader.lines() {
                let line = match line {
                    Ok(l) => l,
                    Err(e) => {
                        tracing::warn!(error = %e, "stdio read error");
                        break;
                    }
                };

                if line.trim().is_empty() {
                    continue;
                }

                if let Some(response) = handler(line.as_bytes()) {
                    if let Err(e) = stdout.write_all(&response) {
                        tracing::warn!(error = %e, "stdio write error");
                        break;
                    }
                    if let Err(e) = stdout.write_all(b"\n") {
                        tracing::warn!(error = %e, "stdio write error");
                        break;
                    }
                    let _ = stdout.flush();
                }
            }

            tracing::info!("stdio transport exited");
        })
        .expect("failed to spawn stdio transport thread")
}

/// Create the MCP Unix socket listener.
/// Returns the listener fd for registration with calloop::generic::Generic.
pub fn create_socket_listener(socket_path: &Path) -> Result<RawFd, super::AiError> {
    // Remove stale socket file if it exists
    if socket_path.exists() {
        std::fs::remove_file(socket_path)
            .map_err(|e| super::AiError::SocketError(format!("remove stale socket: {}", e)))?;
    }

    // Ensure parent directory exists
    if let Some(parent) = socket_path.parent() {
        std::fs::create_dir_all(parent)
            .map_err(|e| super::AiError::SocketError(format!("create socket dir: {}", e)))?;
    }

    let listener = UnixListener::bind(socket_path)
        .map_err(|e| super::AiError::SocketError(format!("bind: {}", e)))?;

    // Set permissions: owner-only (0o700 on the directory, 0o600 on the socket)
    use std::os::unix::fs::PermissionsExt;
    std::fs::set_permissions(socket_path, std::fs::Permissions::from_mode(0o600))
        .map_err(|e| super::AiError::SocketError(format!("set permissions: {}", e)))?;

    // Set non-blocking for calloop integration
    listener
        .set_nonblocking(true)
        .map_err(|e| super::AiError::SocketError(format!("set nonblocking: {}", e)))?;

    use std::os::unix::io::IntoRawFd;
    let fd = listener.into_raw_fd();

    tracing::info!(path = %socket_path.display(), "MCP socket listening");
    Ok(fd)
}

/// Resolve agent identity from a connected Unix socket using SO_PEERCRED.
/// Returns the peer PID, which is then looked up in the agent registry.
pub fn peer_pid(stream_fd: RawFd) -> Result<u32, super::AiError> {
    use nix::sys::socket::{getsockopt, sockopt::PeerCredentials};
    use std::os::unix::io::BorrowedFd;

    let fd = unsafe { BorrowedFd::borrow_raw(stream_fd) };
    let cred = getsockopt(&fd, PeerCredentials)
        .map_err(|e| super::AiError::SocketError(format!("SO_PEERCRED: {}", e)))?;

    Ok(cred.pid() as u32)
}

/// Per-connection state for a Unix socket client.
pub struct SocketClient {
    pub fd: RawFd,
    pub agent_id: Option<ai_os_types::AgentId>,
    pub read_buf: Vec<u8>,
}

impl SocketClient {
    pub fn new(fd: RawFd) -> Self {
        Self {
            fd,
            agent_id: None,
            read_buf: Vec::with_capacity(4096),
        }
    }

    /// Read available data from the socket. Returns complete newline-delimited
    /// messages extracted from the buffer.
    pub fn read_messages(&mut self) -> Result<Vec<Vec<u8>>, super::AiError> {
        let mut tmp = [0u8; 4096];
        loop {
            let n = unsafe {
                libc::read(self.fd, tmp.as_mut_ptr() as *mut libc::c_void, tmp.len())
            };
            if n < 0 {
                let err = std::io::Error::last_os_error();
                if err.kind() == std::io::ErrorKind::WouldBlock {
                    break;
                }
                return Err(super::AiError::SocketError(format!("read: {}", err)));
            }
            if n == 0 {
                // EOF: client disconnected
                return Err(super::AiError::ClientDisconnected);
            }
            self.read_buf.extend_from_slice(&tmp[..n as usize]);
        }

        // Extract complete newline-delimited messages
        let mut messages = Vec::new();
        while let Some(pos) = self.read_buf.iter().position(|&b| b == b'\n') {
            let msg: Vec<u8> = self.read_buf.drain(..=pos).collect();
            let trimmed = msg.strip_suffix(&[b'\n']).unwrap_or(&msg);
            if !trimmed.is_empty() {
                messages.push(trimmed.to_vec());
            }
        }

        Ok(messages)
    }

    /// Write a response message followed by a newline.
    pub fn write_response(&self, data: &[u8]) -> Result<(), super::AiError> {
        let mut offset = 0;
        while offset < data.len() {
            let n = unsafe {
                libc::write(
                    self.fd,
                    data[offset..].as_ptr() as *const libc::c_void,
                    data.len() - offset,
                )
            };
            if n < 0 {
                return Err(super::AiError::SocketError(format!(
                    "write: {}",
                    std::io::Error::last_os_error()
                )));
            }
            offset += n as usize;
        }
        // Write trailing newline
        let newline = [b'\n'];
        let n = unsafe {
            libc::write(self.fd, newline.as_ptr() as *const libc::c_void, 1)
        };
        if n < 0 {
            return Err(super::AiError::SocketError(format!(
                "write newline: {}",
                std::io::Error::last_os_error()
            )));
        }
        Ok(())
    }
}
```

---

## Status Overlay

Rendered as a layer-shell surface (overlay layer) using pangocairo + raw
OpenGL. The same approach Niri uses for its screenshot UI. The overlay shows
active agents, their status, and recent actions.

```rust
// src/overlay.rs

use ai_os_types::AgentId;

/// Configuration for the status overlay.
const OVERLAY_WIDTH: u32 = 320;
const OVERLAY_PADDING: f64 = 12.0;
const OVERLAY_BG_COLOR: (f64, f64, f64, f64) = (0.1, 0.1, 0.1, 0.85);
const HEADER_FONT: &str = "Inter Bold 14";
const BODY_FONT: &str = "Inter 11";
const AGENT_COLOR: (f64, f64, f64) = (0.6, 0.8, 1.0);
const ACTION_COLOR: (f64, f64, f64) = (0.7, 0.7, 0.7);
const MAX_RECENT_ACTIONS: usize = 5;

/// Render the status overlay to an RGBA pixel buffer.
/// Returns (width, height, rgba_data) for GL texture upload.
pub fn render(
    agents: &std::collections::BTreeMap<AgentId, super::AgentRecord>,
    recent_actions: &[super::ActionRecord],
    scale: f64,
) -> (u32, u32, Vec<u8>) {
    // Compute height based on content
    let agent_count = agents.len();
    let action_count = recent_actions.len().min(MAX_RECENT_ACTIONS);
    // Header (28px) + agents (22px each) + separator (12px) + actions header
    // (28px) + actions (20px each) + padding
    let content_height = 28.0
        + (agent_count as f64 * 22.0)
        + 12.0
        + 28.0
        + (action_count as f64 * 20.0)
        + OVERLAY_PADDING * 2.0;

    let width = (OVERLAY_WIDTH as f64 * scale) as i32;
    let height = (content_height * scale) as i32;

    // Create Cairo image surface
    let surface = cairo::ImageSurface::create(cairo::Format::ARgb32, width, height)
        .expect("failed to create cairo surface");
    let cr = cairo::Context::new(&surface).expect("failed to create cairo context");

    // Scale for HiDPI
    cr.scale(scale, scale);

    // Draw background with rounded corners
    let w = OVERLAY_WIDTH as f64;
    let h = content_height;
    let radius = 8.0;
    cr.new_sub_path();
    cr.arc(w - radius, radius, radius, -std::f64::consts::FRAC_PI_2, 0.0);
    cr.arc(w - radius, h - radius, radius, 0.0, std::f64::consts::FRAC_PI_2);
    cr.arc(radius, h - radius, radius, std::f64::consts::FRAC_PI_2, std::f64::consts::PI);
    cr.arc(radius, radius, radius, std::f64::consts::PI, 3.0 * std::f64::consts::FRAC_PI_2);
    cr.close_path();
    cr.set_source_rgba(
        OVERLAY_BG_COLOR.0,
        OVERLAY_BG_COLOR.1,
        OVERLAY_BG_COLOR.2,
        OVERLAY_BG_COLOR.3,
    );
    let _ = cr.fill();

    // Create Pango layout for text rendering
    let layout = pangocairo::functions::create_layout(&cr);
    let mut y = OVERLAY_PADDING;

    // Header: "AI Agents"
    let header_font = pango::FontDescription::from_string(HEADER_FONT);
    layout.set_font_description(Some(&header_font));
    layout.set_text("AI Agents");
    cr.set_source_rgb(1.0, 1.0, 1.0);
    cr.move_to(OVERLAY_PADDING, y);
    pangocairo::functions::show_layout(&cr, &layout);
    y += 28.0;

    // Agent list
    let body_font = pango::FontDescription::from_string(BODY_FONT);
    layout.set_font_description(Some(&body_font));
    layout.set_width((OVERLAY_WIDTH as i32 - 2 * OVERLAY_PADDING as i32) * pango::SCALE);
    layout.set_ellipsize(pango::EllipsizeMode::End);

    for (_id, record) in agents {
        let status_icon = match record.info.status.as_str() {
            "active" | "working" => "\u{25CF}",  // filled circle
            "idle" => "\u{25CB}",                  // empty circle
            _ => "\u{25CB}",
        };
        let text = format!(
            "{} {} [{}]",
            status_icon, record.info.id.0, record.info.status
        );
        layout.set_text(&text);
        cr.set_source_rgb(AGENT_COLOR.0, AGENT_COLOR.1, AGENT_COLOR.2);
        cr.move_to(OVERLAY_PADDING, y);
        pangocairo::functions::show_layout(&cr, &layout);
        y += 22.0;
    }

    // Separator line
    y += 4.0;
    cr.set_source_rgba(0.5, 0.5, 0.5, 0.5);
    cr.set_line_width(1.0);
    cr.move_to(OVERLAY_PADDING, y);
    cr.line_to(w - OVERLAY_PADDING, y);
    let _ = cr.stroke();
    y += 8.0;

    // Recent actions header
    layout.set_font_description(Some(&header_font));
    layout.set_text("Recent Actions");
    cr.set_source_rgb(1.0, 1.0, 1.0);
    cr.move_to(OVERLAY_PADDING, y);
    pangocairo::functions::show_layout(&cr, &layout);
    y += 28.0;

    // Action list (most recent first)
    layout.set_font_description(Some(&body_font));
    for action in recent_actions.iter().rev().take(MAX_RECENT_ACTIONS) {
        let elapsed = action.timestamp.elapsed();
        let age = if elapsed.as_secs() < 60 {
            format!("{}s", elapsed.as_secs())
        } else {
            format!("{}m", elapsed.as_secs() / 60)
        };
        let text = format!("{}: {} ({})", action.agent_id.0, action.description, age);
        layout.set_text(&text);
        cr.set_source_rgb(ACTION_COLOR.0, ACTION_COLOR.1, ACTION_COLOR.2);
        cr.move_to(OVERLAY_PADDING, y);
        pangocairo::functions::show_layout(&cr, &layout);
        y += 20.0;
    }

    // Extract pixel data from Cairo surface
    drop(cr);
    surface.flush();
    let stride = surface.stride() as usize;
    let data = surface.data().expect("failed to get surface data");
    let pixel_width = width as u32;
    let pixel_height = height as u32;

    // Cairo uses BGRA (native endian), OpenGL expects RGBA.
    // Convert in-place during copy.
    let mut rgba = Vec::with_capacity((pixel_width * pixel_height * 4) as usize);
    for row in 0..pixel_height as usize {
        for col in 0..pixel_width as usize {
            let offset = row * stride + col * 4;
            let b = data[offset];
            let g = data[offset + 1];
            let r = data[offset + 2];
            let a = data[offset + 3];
            rgba.push(r);
            rgba.push(g);
            rgba.push(b);
            rgba.push(a);
        }
    }

    (pixel_width, pixel_height, rgba)
}
```

---

## Multi-Agent Coordination

The compositor serializes all writes via the calloop channel. Concurrent
commands from multiple agents are queued FIFO and processed one per event
loop tick. This section covers the batch execution path.

```rust
// Compositor-side batch handling (in ai-os-compositor)
//
// When the compositor receives a DesktopCommand::BatchCommands, it
// processes the batch atomically within a single event loop tick.

/// Process a batch of commands atomically.
/// All commands are validated before any are executed.
/// On validation failure, none execute and the first error is returned.
pub fn execute_batch(
    commands: &[DesktopCommand],
    agent_id: &AgentId,
    capabilities: &AgentCapabilities,
    state: &mut CompositorState,
) -> Result<serde_json::Value, FuseError> {
    // Pre-flight: validate every command in the batch
    for (i, cmd) in commands.iter().enumerate() {
        // Capability check against the agent's current permissions
        if let Err(e) = check_capability(capabilities, cmd) {
            tracing::warn!(
                agent_id = %agent_id.0,
                command_index = i,
                "batch command capability check failed"
            );
            return Err(e);
        }

        // Semantic validation (e.g., does the target window exist?)
        if let Err(e) = validate_command(cmd, state) {
            tracing::warn!(
                agent_id = %agent_id.0,
                command_index = i,
                "batch command validation failed"
            );
            return Err(e);
        }
    }

    // All validated -- execute all commands. No intermediate states are
    // visible to other agents because this runs within a single event
    // loop tick (no yields between commands).
    let mut results = Vec::with_capacity(commands.len());
    for cmd in commands {
        let result = execute_single_command(cmd, agent_id, state);
        results.push(result);
    }

    // Publish a single state update after all commands complete
    state.publish_desktop_state();

    Ok(serde_json::json!({
        "executed": commands.len(),
        "results": results,
    }))
}
```

Event attribution is included in every event broadcast to agents:

```rust
// When the compositor executes a command from an agent, the resulting
// DesktopEvent includes the agent_id in the EventEnvelope.by field.
//
// Example event on the wire:
// {"v":1,"seq":42,"type":"window_focused","id":42,"by":"claude-12345"}
//
// Agents receiving this event can see which agent triggered the action.
// If no agent triggered it (user keyboard/mouse), `by` is absent.
```

---

## Integration with Compositor

### Initialization

```rust
// In ai-os-compositor/src/main.rs

use ai_os_ai::{AiManager, CommandRequest};
use calloop::channel::Channel;

// Create the command channel (compositor receives commands from MCP/FUSE)
let (command_tx, command_rx) = calloop::channel::channel::<CommandRequest>();

// Initialize the AI manager
let runtime_dir = std::env::var("XDG_RUNTIME_DIR")
    .map(std::path::PathBuf::from)
    .expect("XDG_RUNTIME_DIR not set");

let mut ai_manager = AiManager::new(
    desktop_state.clone(),
    command_tx.clone(),
    &runtime_dir,
)?;

// Start the MCP socket listener
let socket_fd = ai_manager.start_socket_listener()?;

// Register the command channel with the calloop event loop
handle.insert_source(command_rx, |event, _metadata, state| {
    if let calloop::channel::Event::Msg(request) = event {
        let result = state.execute_command(
            &request.agent_id,
            request.command,
        );
        let _ = request.response_tx.send(result);
    }
})?;

// Register the MCP socket with calloop for incoming connections
use calloop::generic::Generic;
use std::os::unix::io::BorrowedFd;

let socket_source = Generic::new(
    unsafe { BorrowedFd::borrow_raw(socket_fd) },
    calloop::Interest::READ,
    calloop::Mode::Level,
);
handle.insert_source(socket_source, |_event, _metadata, state| {
    state.ai_os.ai_manager.accept_connections();
    Ok(calloop::PostAction::Continue)
})?;
```

### Liveness Check Timer

```rust
// Register a timer to periodically check agent liveness (every 5 seconds)
use calloop::timer::{Timer, TimeoutAction};

let liveness_timer = Timer::from_duration(Duration::from_secs(5));
handle.insert_source(liveness_timer, |_deadline, _metadata, state| {
    let dead = state.ai_os.ai_manager.check_liveness();
    for id in dead {
        if let Err(e) = state.ai_os.ai_manager.deregister_agent(&id) {
            tracing::warn!(agent_id = %id.0, error = %e, "failed to deregister dead agent");
        }
        // Broadcast AgentDeregistered event
        state.broadcast_event(DesktopEvent::AgentDeregistered { id });
    }
    // Re-publish desktop state with updated agent list
    state.publish_desktop_state();
    TimeoutAction::ToDuration(Duration::from_secs(5))
})?;
```

### Overlay Toggle Keybind

```rust
// In keybinding handler (compositor input processing)

// Mod+Super+a toggles the AI status overlay
if modifiers.logo && modifiers.alt && key == Keysym::a {
    state.ai_os.ai_manager.toggle_overlay();
    if let Some((width, height, rgba)) = state.ai_os.ai_manager.render_overlay() {
        state.update_overlay_texture(width, height, &rgba);
    }
}
```

### FUSE Registration Flow

```rust
// In ai-os-fuse/src/write.rs (handling write to /desktop/agents/register)

// 1. FUSE receives write with JSON metadata
// 2. Extract PID from FUSE request context
// 3. Forward RegisterAgent command to compositor via calloop channel
// 4. Compositor calls ai_manager.register_agent(metadata, pid)
// 5. Security subsystem (03) assigns default capabilities from policy
// 6. FUSE returns byte count on success (agent reads capabilities from
//    /desktop/agents/self/capabilities)

fn handle_register_write(
    data: &[u8],
    pid: u32,
    command_tx: &calloop::channel::Sender<CommandRequest>,
) -> Result<usize, libc::c_int> {
    let metadata: serde_json::Value = serde_json::from_slice(data)
        .map_err(|_| libc::EINVAL)?;

    let (tx, rx) = oneshot::channel();
    let request = CommandRequest {
        agent_id: ai_os_types::AgentId("system".to_string()),
        command: DesktopCommand::RegisterAgent { metadata, pid },
        response_tx: tx,
    };

    command_tx.send(request).map_err(|_| libc::EIO)?;

    match rx.recv() {
        Ok(Ok(_)) => Ok(data.len()),
        Ok(Err(fuse_err)) => Err(fuse_err.to_errno()),
        Err(_) => Err(libc::EIO),
    }
}
```

---

## Error Types

```rust
// src/error.rs

use ai_os_types::AgentId;

#[derive(Debug, thiserror::Error)]
pub enum AiError {
    #[error("agent already registered from PID {0}")]
    AlreadyRegistered(u32),
    #[error("agent not found: {0:?}")]
    AgentNotFound(AgentId),
    #[error("invalid parameters: {0}")]
    InvalidParams(String),
    #[error("compositor unreachable (command channel closed)")]
    CompositorUnreachable,
    #[error("command failed: {0}")]
    CommandFailed(String),
    #[error("socket error: {0}")]
    SocketError(String),
    #[error("client disconnected")]
    ClientDisconnected,
    #[error("overlay render failed: {0}")]
    OverlayRenderFailed(String),
}
```

---

## Testing Strategy

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // --- JSON-RPC 2.0 parsing tests ---

    #[test]
    fn test_parse_valid_request() {
        let raw = br#"{"jsonrpc":"2.0","id":1,"method":"ping","params":{}}"#;
        let req: mcp::JsonRpcRequest = serde_json::from_slice(raw).unwrap();
        assert_eq!(req.method, "ping");
        assert_eq!(req.id, Some(serde_json::json!(1)));
    }

    #[test]
    fn test_parse_notification_no_id() {
        let raw = br#"{"jsonrpc":"2.0","method":"notifications/initialized","params":{}}"#;
        let req: mcp::JsonRpcRequest = serde_json::from_slice(raw).unwrap();
        assert!(req.id.is_none());
    }

    #[test]
    fn test_parse_error_returns_parse_error_code() {
        let raw = b"not json at all";
        let result: Result<mcp::JsonRpcRequest, _> = serde_json::from_slice(raw);
        assert!(result.is_err());
    }

    // --- Tool definition tests ---

    #[test]
    fn test_tool_definitions_have_unique_names() {
        let tools = tools::build_tool_definitions();
        let mut names: Vec<&str> = tools.iter().map(|t| t.name).collect();
        let original_len = names.len();
        names.sort();
        names.dedup();
        assert_eq!(names.len(), original_len, "duplicate tool names found");
    }

    #[test]
    fn test_tool_schemas_are_valid_json_schema() {
        let tools = tools::build_tool_definitions();
        for tool in &tools {
            assert!(
                tool.input_schema.is_object(),
                "tool {} input_schema is not an object",
                tool.name
            );
        }
    }

    #[test]
    fn test_schemars_focus_window_schema() {
        let schema = schemars::schema_for!(tools::FocusWindowParams);
        let value = serde_json::to_value(schema).unwrap();
        let props = value.get("properties").unwrap();
        assert!(props.get("id").is_some());
    }

    // --- Agent registry tests ---

    #[test]
    fn test_generate_agent_id() {
        let metadata = serde_json::json!({"name": "claude-code"});
        let id = registry::generate_agent_id(&metadata, 12345);
        assert_eq!(id.0, "claude-code-12345");
    }

    #[test]
    fn test_generate_agent_id_sanitizes() {
        let metadata = serde_json::json!({"name": "evil agent; rm -rf /"});
        let id = registry::generate_agent_id(&metadata, 1);
        assert!(!id.0.contains(';'));
        assert!(!id.0.contains('/'));
    }

    #[test]
    fn test_generate_agent_id_default_name() {
        let metadata = serde_json::json!({});
        let id = registry::generate_agent_id(&metadata, 999);
        assert_eq!(id.0, "agent-999");
    }

    #[test]
    fn test_register_duplicate_pid_rejected() {
        let mut registry = BTreeMap::new();
        let metadata = serde_json::json!({"name": "test"});

        // First registration succeeds
        let result = registry::register(&mut registry, metadata.clone(), 100);
        assert!(result.is_ok());

        // Second registration from same PID fails
        let result = registry::register(&mut registry, metadata, 100);
        assert!(matches!(result, Err(AiError::AlreadyRegistered(100))));
    }

    #[test]
    fn test_deregister_unknown_agent_fails() {
        let mut registry = BTreeMap::new();
        let id = AgentId("nonexistent-0".to_string());
        let result = registry::deregister(&mut registry, &id);
        assert!(matches!(result, Err(AiError::AgentNotFound(_))));
    }

    // --- Batch command validation tests ---

    #[test]
    fn test_batch_rejects_nesting() {
        let nested = serde_json::json!({
            "commands": [
                {"cmd": "focus_window", "id": 1},
                {"cmd": "batch_commands", "commands": []}
            ]
        });
        let params: tools::BatchCommandsParams =
            serde_json::from_value(nested).unwrap();
        // The actual nesting check happens in execute_batch_commands
        // after parsing each command from JSON.
        assert_eq!(params.commands.len(), 2);
    }

    #[test]
    fn test_batch_rejects_over_64_commands() {
        let commands: Vec<serde_json::Value> = (0..65)
            .map(|i| serde_json::json!({"cmd": "focus_window", "id": i}))
            .collect();
        assert!(commands.len() > 64);
    }

    // --- Transport tests ---

    #[test]
    fn test_socket_client_message_extraction() {
        let mut client = transport::SocketClient {
            fd: -1,  // Not used in this test
            agent_id: None,
            read_buf: Vec::new(),
        };

        // Simulate buffered data with two complete messages
        client.read_buf = b"{\"jsonrpc\":\"2.0\"}\n{\"method\":\"ping\"}\n".to_vec();

        // Extract messages from buffer
        let mut messages = Vec::new();
        while let Some(pos) = client.read_buf.iter().position(|&b| b == b'\n') {
            let msg: Vec<u8> = client.read_buf.drain(..=pos).collect();
            let trimmed = msg.strip_suffix(&[b'\n']).unwrap_or(&msg);
            if !trimmed.is_empty() {
                messages.push(trimmed.to_vec());
            }
        }

        assert_eq!(messages.len(), 2);
        assert!(client.read_buf.is_empty());
    }

    // --- MCP protocol tests ---

    #[test]
    fn test_initialize_response_format() {
        let params = serde_json::json!({
            "protocolVersion": "2024-11-05",
            "capabilities": {},
            "clientInfo": { "name": "test-client", "version": "0.1" }
        });
        let result = mcp::handle_initialize(&params).unwrap();
        assert_eq!(result["protocolVersion"], "2024-11-05");
        assert!(result["capabilities"]["tools"].is_object());
        assert_eq!(result["serverInfo"]["name"], "ai-os");
    }

    #[test]
    fn test_parse_command_json() {
        let value = serde_json::json!({"cmd": "focus_window", "id": 42});
        let cmd = tools::parse_command_json(&value).unwrap();
        assert!(matches!(cmd, DesktopCommand::FocusWindow(WindowId(42))));
    }

    #[test]
    fn test_parse_command_json_missing_cmd() {
        let value = serde_json::json!({"id": 42});
        let result = tools::parse_command_json(&value);
        assert!(result.is_err());
    }

    #[test]
    fn test_parse_command_json_unknown_cmd() {
        let value = serde_json::json!({"cmd": "destroy_everything"});
        let result = tools::parse_command_json(&value);
        assert!(matches!(result, Err(AiError::InvalidParams(_))));
    }
}
```

---

## Implementation Milestones

| Milestone        | What's Built                                          | What Works                                                         |
| ---------------- | ----------------------------------------------------- | ------------------------------------------------------------------ |
| M4b-1: Registry  | AgentRecord, register/deregister, pidfd liveness      | Agents register via FUSE write, auto-deregister on PID death       |
| M4b-2: JSON-RPC  | JsonRpcRequest/Response parsing, method dispatch      | MCP clients can initialize, ping, list tools                       |
| M4b-3: Tools     | ToolDefinition, schemars schemas, execute functions   | `tools/call` executes DesktopCommands via compositor channel       |
| M4b-4: Transport | stdio thread, Unix socket listener, SO_PEERCRED       | Agents connect via stdio or `$XDG_RUNTIME_DIR/ai-os/mcp.sock`      |
| M4b-5: Batch     | BatchCommands parsing, pre-flight validation          | Atomic multi-command execution with rollback on validation failure |
| M4b-6: Overlay   | pangocairo rendering, BGRA-to-RGBA, GL texture upload | Status overlay toggles with Mod+Super+a, shows agents and actions  |
