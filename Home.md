# Lumina Wiki

Deep documentation for [Lumina](https://github.com/abdul-abdi/lumina) — the README is the elevator pitch, this wiki is the rest.

## Start here

- **[Lumina Desktop App Guide](Desktop-App-Guide)** — the SwiftUI app shipped in v0.7.0: library, wizard, ⌘K launcher, fullscreen, keyboard shortcuts
- **[CLI Reference](CLI-Reference)** — every command, every flag (agent + desktop)
- **[Roadmap](Roadmap)** — what's shipped, what's in flight
- **[Migration 0.6 → 0.7](Migration-0.6-to-0.7)** — additions (no breaking changes)
- **[Lumina Desktop Troubleshooting](Lumina-Desktop-Troubleshooting)** — first-launch, ⌘K focus, sparklines, fullscreen, ISO hash mismatch

## Install a full-OS guest (v0.7.0)

Three recipes for the new Lumina Desktop stack:

- **[Install Ubuntu desktop](Recipe-Install-Ubuntu-Desktop)** — the easy path
- **[Install Windows 11 on ARM](Recipe-Install-Windows-11-ARM)** — retail ISO
- **[macOS in a VM](Recipe-macOS-in-a-VM)** — IPSW restore (Apple Silicon host only)

## Architecture & protocol

- **[Architecture](Architecture)** — VM actor, executor pinning, dispatcher maps, session IPC, PTY + port-forward lifecycle; EFI + macOS boot pipelines
- **[Protocol Reference](Protocol-Reference)** — full vsock and session IPC wire formats, including clipboard port 1025
- **[Swift Library](Swift-Library)** — library API patterns including `BootableProfile`, `VMBundle`, `MacOSVM`
- **[LuminaVM Bundle Format](LuminaVM-Bundle-Format)** — what's inside `~/.lumina/desktop-vms/<uuid>/`, schema, portability

## Usage guides

- **[Custom Images](Custom-Images)** — bake packages into a reusable image
- **[Volumes](Volumes)** — named persistent storage
- **[Multi-VM Networking](Multi-VM-Networking)** — shared private network between VMs

## Agent recipes

- **[Recipe — Claude Code in a VM](Recipe-Claude-Code-in-VM)**
- **[Recipe — Pre-warmed CI pool](Recipe-CI-Pool)**
- **[Recipe — Web dev with --forward](Recipe-Web-Dev-Forward)**

## Operations

- **[Performance Methodology](Performance-Methodology)** — how to reproduce the numbers in the README
- **[Security & Signing](Security-and-Signing)** — ad-hoc vs notarization, entitlements, ISO integrity scope, host-guest boundary
- **[ISO Integrity](ISO-Integrity)** — what verifies, what doesn't, how catalog digests stay current
- **[Debugging](Debugging)** — serial console, crash diagnosis, `LuminaError` states
- **[Building from Source](Building-from-Source)** — guest agent, custom kernel, baked image, `.app` bundle

## Agent authors

See **[AGENTS.md](https://github.com/abdul-abdi/lumina/blob/main/AGENTS.md)** in the repo for the compact agent-facing reference — it follows the [agents.md](https://agents.md) open standard stewarded by the Agentic AI Foundation. The wiki adds depth; `AGENTS.md` is what you hand to an agent as a system-prompt fragment.

---

Lumina is Copyright © 2026 Abdullahi Abdi · MIT licensed.
