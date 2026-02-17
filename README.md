# ai-os

AI-native Wayland compositor with a Plan 9-inspired virtual filesystem for agent interaction.

## What is this?

A Wayland compositor where AI terminal agents (Claude Code, Codex, etc.) are first-class citizens. Agents read and write desktop state through a virtual filesystem mounted at `/desktop/`, using standard Unix tools — `cat`, `echo`, `ls` — instead of custom APIs.

The window manager uses scrolling tiling (inspired by [Niri](https://github.com/YaLTeR/niri)) to eliminate layout conflicts between human and agent-initiated window placement.

## Key Ideas

- **Filesystem as API** — Desktop state exposed as files: `cat /desktop/windows/3/title`, `echo "0.5" > /desktop/windows/3/opacity`. Agents need no SDK, just Unix.
- **Capability-based security** — Agents get fine-grained, revocable permissions. An agent that can read window titles can't necessarily resize them.
- **Scrolling tiling** — Windows arrange in an infinite horizontal strip. No predefined grid to fight over. New windows push existing ones aside.
- **Built for daily driving** — NVIDIA GPU support (RTX 3090 tested), XWayland via xwayland-satellite, integration with existing Wayland tools (foot, fuzzel, mako, waybar).

## Architecture

The system is composed of 9 subsystems:

| # | Subsystem | Purpose |
|---|-----------|---------|
| 01 | Compositor | Smithay-based Wayland protocol, rendering, input |
| 02 | FUSE Daemon | Virtual filesystem exposing desktop state |
| 03 | Security | Capability-based access control, Landlock, seccomp |
| 04 | Session | State persistence and restore across restarts |
| 05 | Configuration | KDL config with live reload and generation management |
| 06 | AI Integration | MCP server, agent registry, multi-agent coordination |
| 07 | Terminal | PTY monitoring for shell awareness (passive detection) |
| 08 | Window Management | Scrolling tiling layout engine |
| 09 | Ecosystem | Integration with external Wayland tools |

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full blueprint (~2,300 lines), and `docs/NN-subsystem/IMPLEMENTATION.md` for each subsystem's implementation guide.

## Tech Stack

- **Language:** Rust (2021 edition)
- **Compositor:** [Smithay](https://github.com/Smithay/smithay) 0.7+
- **FUSE:** [fuser](https://github.com/cberner/fuser) 0.17+
- **Config format:** [KDL](https://kdl.dev/) via knuffel
- **Event loop:** calloop
- **Rendering:** OpenGL ES (GlowRenderer) + CPU fallback (PixmanRenderer)

## Status

**Pre-implementation.** Architecture and subsystem implementation guides are complete. Code hasn't started yet.

## License

GPL-3.0-only
