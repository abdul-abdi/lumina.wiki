# Roadmap

> **The canonical roadmap lives in the repo:** [ROADMAP.md](https://github.com/abdul-abdi/lumina/blob/main/ROADMAP.md).
> This page summarises it; the repo file is the source of truth.

Lumina ships two product lines from a single monorepo:

- **Agent runtime** — the CLI (`lumina run`, `lumina session`, `lumina exec --pty`, `--forward`, `lumina ps`). Shipped through v0.6.0.
- **Lumina Desktop** — SwiftUI app for running full OS guests (Linux desktop, Windows 11 ARM, macOS). Shipped as v0.7.0.

## Shipped

- **v0.7.0** (2026-04-20) — "Lumina Desktop." Full-OS guest stack across Linux / Windows 11 ARM / macOS. SwiftUI app with ⌘K launcher, live disk sparklines, FSEvents live library, per-OS branded cards. Rosetta-at-runtime, ARM64 ISO pre-flight, virtio sound, immersive fullscreen. Ad-hoc signed; notarization deferred to v0.7.1.
- **v0.6.0** (2026-04-20) — Interactive agent sessions: PTY, port forwarding, unified JSON envelope, `lumina ps`, typed exec errors.
- **v0.5.0** — Agent-grade VM execution: concurrent exec, stdin piping, pre-warmed pools, pre-unified-envelope NDJSON.
- Earlier — initial runtime, sessions, images, volumes.

## v0.7.0 shipped milestones

- **M1** Monorepo restructure + agent-boot CI regression gate — ✓
- **M2** Graphics + input (VZGraphicsDevice / VZVirtioKeyboard / pointing device) — ✓
- **M3** Linux desktop guests (Ubuntu, Kali, Fedora, Debian from ISO) — ✓
- **M4** Windows 11 on ARM (VZEFIBootLoader + retail ARM64 ISO + virtio sound + scancode table) — ✓
- **M5** macOS guests (VZMacOSVirtualMachine + IPSW restore + catalog scraper) — ✓
- **M6** SwiftUI app: library, wizard, ⌘K launcher, per-OS branding, fullscreen, menu bar — ✓
- **M7** Shared clipboard + drag-and-drop scaffolding (cloud-init seed + vsock port 1025 protocol) — ✓ host-side; guest package repo v0.7.1
- **M8** Rosetta runtime + virtio-usb + polish pass — ✓

**Non-negotiable:** agent cold-boot time must not regress. The [CI regression gate](https://github.com/abdul-abdi/lumina/blob/main/.github/workflows/ci.yml) enforces this — boots a real VM via the v0.6.0 default image and fails if median cold boot exceeds `AGENT_BOOT_P50_MAX_MS` (2000ms). Current measured P50 on M3 Pro: **540ms**.

## v0.7.1 candidates

- **Notarization** — once Apple Developer account is provisioned, `scripts/build-app.sh` takes a Developer ID identity via `LUMINA_SIGN_IDENTITY` env var. Everything else is a `notarytool submit` step.
- **Lumina Guest Additions apt/dnf repo** at `https://guest.lumina.app/` — completes M7 clipboard + drag-drop in Linux guests
- **Real SHA-256 checksums** in `DesktopOSCatalog` — fetched from vendor `SHA256SUMS` at wizard file-pick time
- **Per-VM Settings window** (currently only minimum Preferences)
- **Windows scancode remap** applied at runtime (table already in `WindowsInputQuirks`)
- **Snapshot tree browser** with `VZVirtualMachine.saveMachineStateTo` + revert
- **Menu bar status item** (MenuBarExtra) — persistent running-VM indicator in the system menu bar
- **Windowed resolution auto-resize** — virtio-GPU hotplug negotiation so guest display follows window resize

## Post-v0.7

Not scheduled; depends on what users ask for once v0.7.0 is in their hands. Candidates:

- **Multi-display per VM** — VZ supports it; windowing UX is the gate
- **Wayland-native clipboard** for modern Linux desktops (currently X11/Xwayland assumption)
- **Windows guest additions** — a .msi installer mirroring what the Linux cloud-init seed does (clipboard + resolution + time sync)
- **macOS guest additions** where Apple's framework permits
- **iCloud-sync image library** — share VMs across Macs
- **Fleet management** — remote orchestration of multiple Lumina hosts
- **VM templates / recipe library** — prebuilt bundles (Ubuntu + Docker, Kali + hacking tools, etc.)

## Hard constraints (unchanged)

- No x86 Windows — Virtualization.framework doesn't emulate x86. Only Windows 11 on ARM.
- No x86 Linux as desktop guest — Rosetta only runs x86 user-space *inside* an ARM Linux guest.
- macOS guests require macOS 12+ and Apple Silicon host.
- USB is virtio-only — no arbitrary host-USB passthrough (VZ doesn't expose it).

## Contributing

Runtime bugs, doc gaps, and recipe requests are welcome on `main`. v0.7.1 work lands on short-lived branches; v0.8.0 will likely have its own integration branch. Small PRs welcome — see [`CLAUDE.md`](https://github.com/abdul-abdi/lumina/blob/main/CLAUDE.md) for the architecture invariants.
