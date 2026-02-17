# ai-os

AI-native Wayland compositor with a Plan 9-inspired virtual filesystem for agent interaction.

## Architecture

Read `docs/ARCHITECTURE.md` for the full blueprint. Key components:

1. **Compositor** (Smithay-based) - Wayland protocol implementation, rendering, input
2. **FUSE Daemon** - Virtual filesystem at /desktop/ exposing compositor state
3. **Security** - Capability-based access control for AI agents
4. **Session Persistence** - State save/restore with Btrfs snapshot integration
5. **Configuration** - KDL format with live reload and generation management
6. **AI Integration** - MCP server, agent registry, multi-agent coordination
7. **Terminal Integration** - PTY monitoring for shell awareness
8. **Window Management** - Scrolling tiling (Niri-inspired) layout engine
9. **Ecosystem Integration** - External Wayland tools (foot, fuzzel, mako, etc.)

## Project Structure

```
crates/                     # Rust workspace members
docs/                       # Architecture + subsystem design docs
  ARCHITECTURE.md           # Master blueprint (read this first)
  01-compositor/            # Compositor research, design, implementation
  02-fuse-daemon/           # FUSE daemon docs
  03-security/              # Security model docs
  ...
config/                     # Default configuration files
```

## Tech Stack

- **Language:** Rust 2021
- **Compositor:** Smithay 0.7+
- **FUSE:** fuser 0.17+
- **Config:** KDL via knuffel
- **Event loop:** calloop
- **Rendering:** GlowRenderer (OpenGL ES) + PixmanRenderer (CPU fallback)

## Build

```bash
cargo build                 # Debug build
cargo build --release       # Release build
cargo test                  # Run tests
```

## Documentation Workflow

Each subsystem has three docs in `docs/NN-name/`:
- `RESEARCH.md` - Deep technical research with code-level details
- `DESIGN.md` - Design decisions, tradeoffs, chosen approaches
- `IMPLEMENTATION.md` - Phased build plan with milestones
