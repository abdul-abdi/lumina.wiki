# Lumina Wiki

Deep documentation for [Lumina](https://github.com/abdul-abdi/lumina) — the README is the elevator pitch, this wiki is the rest.

## Start here

- **[CLI Reference](CLI-Reference)** — every command, every flag
- **[Roadmap](Roadmap)** — what's shipped, what's in flight (v0.7.0 desktop stack)
- **[Migration 0.5 → 0.6](Migration-0.5-to-0.6)** — breaking changes in the current release

## Architecture & protocol

- **[Architecture](Architecture)** — VM actor, executor pinning, dispatcher maps, session IPC, PTY + port-forward lifecycle
- **[Protocol Reference](Protocol-Reference)** — full vsock and session IPC wire formats
- **[Swift Library](Swift-Library)** — library API patterns for driving Lumina from code

## Usage guides

- **[Custom Images](Custom-Images)** — bake packages into a reusable image
- **[Volumes](Volumes)** — named persistent storage
- **[Multi-VM Networking](Multi-VM-Networking)** — shared private network between VMs

## Recipes

- **[Recipe — Claude Code in a VM](Recipe-Claude-Code-in-VM)**
- **[Recipe — Pre-warmed CI pool](Recipe-CI-Pool)**
- **[Recipe — Web dev with --forward](Recipe-Web-Dev-Forward)**

## Operations

- **[Performance Methodology](Performance-Methodology)** — how to reproduce the numbers in the README
- **[Debugging](Debugging)** — serial console, crash diagnosis, `LuminaError` states
- **[Building from Source](Building-from-Source)** — guest agent, custom kernel, baked image

## Agent authors

See **[AGENTS.md](https://github.com/abdul-abdi/lumina/blob/main/AGENTS.md)** in the repo for the compact agent-facing reference — it follows the [agents.md](https://agents.md) open standard stewarded by the Agentic AI Foundation. The wiki adds depth; `AGENTS.md` is what you hand to an agent as a system-prompt fragment.

---

Lumina is Copyright © 2026 Abdullahi Abdi · MIT licensed.
