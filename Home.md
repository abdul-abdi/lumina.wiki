# Lumina Wiki

Deep documentation for [Lumina](https://github.com/abdul-abdi/lumina) — the README is the elevator pitch, this wiki is the rest.

## What's new in v0.7.1 (reliability release)

- **Stable MAC per `.luminaVM` bundle** — kills the vmnet DHCP-churn class of "Network autoconfiguration failed" installer failures. See [Migration 0.7.0 → 0.7.1](Migration-0.7.0-to-0.7.1).
- **Cancel-during-boot → clean retry** — `withTaskCancellationHandler` releases `flock()` on disk, next boot starts cold (no more `VZErrorDomain Code 2`)
- **Pre-start delegate install** — guest crashes in the 300-500 ms kernel window now surface as `.crashed(reason:)` instead of hanging UI at `.running`
- **Serial tail in Desktop running-VM window** — framebuffer no longer goes blind during EFI→kernel handoff or silent panics
- **Agent Images library surface** — custom `lumina images create` builds appear under Desktop's new "Agent Images" sidebar section with "Copy run" + "Open in Terminal" actions
- **Windows 11 ARM installer reliability** — USB mass-storage CDROM + `.fsync` install-phase disk sync (~2× faster partman)
- **Guest-agent refactor** — `main.go` 1362 → 48 lines, per-responsibility Manager structs, PTY leak on connection drop fixed
- **Idle-TTL sessions** — `lumina session start --ttl 30m` auto-shuts-down after idle threshold
- **CLI ISO SHA-256 parity** — `lumina desktop create --iso` now verifies catalog ISOs (skip with `--no-verify-iso`)
- Notarization moved to v0.7.2 — ad-hoc signing remains; right-click → Open on first launch

## Start here

- **[Lumina Desktop App Guide](Desktop-App-Guide)** — the SwiftUI app (v0.7.0 foundation + v0.7.1 polish): library, wizard, ⌘K launcher, Agent Images sidebar, serial tail
- **[CLI Reference](CLI-Reference)** — every command, every flag (agent + desktop)
- **[Roadmap](Roadmap)** — what's shipped, what's in flight
- **[Migration 0.6 → 0.7](Migration-0.6-to-0.7)** — additions (no breaking changes)
- **[Migration 0.7.0 → 0.7.1](Migration-0.7.0-to-0.7.1)** — new bundle fields, CLI flags, Desktop surfaces
- **[Lumina Desktop Troubleshooting](Lumina-Desktop-Troubleshooting)** — first-launch, boot reliability, Kali netcfg, cancel-retry, serial tail, ⌘K focus, ISO hash mismatch

## Install a full-OS guest (v0.7.0+)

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
