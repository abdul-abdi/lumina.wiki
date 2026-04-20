# Roadmap

> **The canonical roadmap lives in the repo:** [ROADMAP.md](https://github.com/abdul-abdi/lumina/blob/main/ROADMAP.md).
> This page summarises it; the repo file is the source of truth.

Lumina ships two product lines from a single monorepo:

- **Agent runtime** — the current CLI (`lumina run`, `lumina session`, `lumina exec --pty`, `--forward`, `lumina ps`). Shipped as v0.6.0.
- **Lumina Desktop** — SwiftUI app for running full OS guests (Linux desktop, Windows 11 on ARM, macOS). In flight as v0.7.0.

## Shipped

- **v0.6.0** (2026-04-20) — Interactive agent sessions: PTY, port forwarding, unified JSON envelope, `lumina ps`, typed exec errors. See the [GitHub release](https://github.com/abdul-abdi/lumina/releases/tag/lumina-v0.6.0).
- **v0.5.0** — Agent-grade VM execution: concurrent exec, stdin piping, pre-warmed pools, pre-unified-envelope NDJSON.
- Earlier — initial runtime, sessions, images, volumes.

## In flight — v0.7.0 "Lumina Desktop"

The entire desktop stack in a single release:

- **M1** Monorepo restructure + agent-boot CI regression gate
- **M2** Graphics + input (VZGraphicsDevice / VZVirtioKeyboard / pointing device)
- **M3** Linux desktop guests (Ubuntu, Kali, Fedora, Debian from ISO)
- **M4** Windows 11 on ARM (VZEFIBootLoader + retail ARM64 ISO)
- **M5** macOS guests (VZMacOSVirtualMachine + IPSW restore)
- **M6** SwiftUI app: VM library, wizard, snapshots, notarized distribution
- **M7** Shared clipboard + drag-and-drop (vsock-mediated)
- **M8** Rosetta runtime + virtio-usb + first-run polish

**Non-negotiable:** agent cold-boot time must not regress. The [CI regression gate](https://github.com/abdul-abdi/lumina/blob/main/.github/workflows/ci.yml) enforces this — boots a real VM via the v0.6.0 default image and fails if median cold boot exceeds `AGENT_BOOT_P50_MAX_MS` (2000ms).

**Hard constraints:**

- No x86 Windows — Virtualization.framework doesn't emulate x86. Only Windows 11 on ARM (retail ISO).
- No x86 Linux as desktop guest — Rosetta only runs x86 user-space *inside* an ARM Linux guest.
- macOS guests require macOS 12+ and Apple Silicon host (framework + licensing).
- USB is virtio-only — no arbitrary host-USB passthrough.

## Post-v0.7

Not scheduled; depends on what users ask for once desktop ships. Candidates in [ROADMAP.md](https://github.com/abdul-abdi/lumina/blob/main/ROADMAP.md) include snapshotting, Wayland-native clipboard, fleet management, iCloud-sync image library. Open an [issue](https://github.com/abdul-abdi/lumina/issues) to propose priorities.

## Contributing

Runtime bugs, doc gaps, and recipe requests are welcome on `main`. v0.7.0 work is happening on the [`feat/v070-desktop-stack`](https://github.com/abdul-abdi/lumina/tree/feat/v070-desktop-stack) branch; small PRs targeting it are fine once the M1 scaffolding has landed.
