# Lumina Desktop App

v0.7.0 shipped the macOS SwiftUI app on top of the headless runtime; v0.7.1 is a reliability + polish pass (stable MAC, cancel-safe retry, serial tail in the running-VM window, Agent Images sidebar). This page is the user guide.

## Install

```bash
# From a repo checkout
bash scripts/build-app.sh --install
```

The script builds the SPM `LuminaDesktopApp` target, wraps it in a `.app` bundle with `codesign --sign -` (ad-hoc) + Hardened Runtime + entitlements, copies to `/Applications/Lumina.app`, and launches.

**Gatekeeper first-run:** macOS will warn about an unidentified developer. Right-click `Lumina.app` → Open → confirm. Notarization moved from v0.7.1 to v0.7.2 — the `build-app.sh` scaffolding already selects the right entitlements per cert class (`Developer ID Application` flips to the bridged-networking entitlements file; `Apple Distribution` likewise), so enabling it is enrollment + CI secrets, not code.

Prebuilt `.dmg` downloads start with v0.7.0 releases on [GitHub](https://github.com/abdul-abdi/lumina/releases).

## First run

The library opens empty with a hero welcome: four action cards — **Try Ubuntu**, **Install Windows 11**, **Install macOS**, **Use my own ISO/IPSW…**. Clicking any card opens the New VM wizard pre-selected to that tile.

## Main window

```
┌──────────────────────────────────────────────────────┐
│ 🔴 🟡 🟢  [⌘ search VMs]      [⊞ ☰] [☀/☾] [+ New VM] │
├────────────┬─────────────────────────────────────────┤
│ LIBRARY    │ HOST M3 Pro · RAM 18 GB · CORES 11 ···  │
│  All VMs   ├─────────────────────────────────────────┤
│  Running   │                                         │
│            │   [VM card grid / list]                 │
│ BY OS      │                                         │
│  Linux (3) │                                         │
│  Windows   │                                         │
│  macOS     │                                         │
│            │                                         │
│ ACTIVITY   │                                         │
│  Downloads │                                         │
│  Snapshots │                                         │
└────────────┴─────────────────────────────────────────┘
```

**Sidebar** — NavigationSplitView with `.sidebar` material. Four sections:
- LIBRARY · All VMs / Running (with live count)
- BY OS · Linux / Windows / macOS (with per-family counts)
- AGENT · Agent Images (v0.7.1) — surfaces `~/.lumina/images/*`
- ACTIVITY · Downloads / Snapshots

**Toolbar** — segmented Grid / List picker, Appearance menu (System / Light / Dark), `+` New VM button.

**HostStatusRibbon** — above the grid: HOST / RAM / CORES / LIBRARY FREE | VMS / USED / RUNNING. Always visible so you know your constraints.

## VM cards

Every card speaks the OS it holds. `OSBranding.brand(for:family:)` resolves the variant into:

| OS | Accent | Name style | Glyph |
|---|---|---|---|
| Ubuntu | `#E95420` orange | lowercase serif | hexagon grid |
| Kali | `#367BF0` cyber blue | bold caps | shield |
| Fedora | `#3C6EB4` blue | sans semibold | `f.circle` |
| Debian | `#A80030` red | bold caps | swirl |
| Alpine | `#0D597F` blue | lowercase serif | mountain |
| Windows 11 | `#0078D4` MS blue | sans semibold | macwindow |
| macOS | `#8E8E93` silver | sans semibold | apple logo |

Each card has:
- 4pt left-edge accent stripe (glow on hover)
- Subtle top→bottom body tint in the brand gradient
- `DistroChip` capsule with brand name in brand typography
- Terminal-style state preview: `› last 8m ago · › disk 4.2 GB / 32 GB · › snaps 2` — or during install: `› stage installer attached · › disk 0 of 32 GB · › awaiting first boot`
- **Live disk-growth sparkline** — 60-sample ring buffer polled every 2s; flat line = idle, rising line = guest writing, KB/s rate badge when running + writing
- **Heartbeat** pulse next to the VM name when status is `.running`
- Hover reveals a `▶ BOOT` (amber) or `■ STOP` (red) button on the right

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| ⌘K | Command launcher — fuzzy-search VMs + verbs |
| ⌘N | New VM wizard |
| ⌘⇧U | New VM → Ubuntu |
| ⌘⇧W | New VM → Windows 11 ARM |
| ⌘⇧M | New VM → macOS |
| ⌘⇧O | New VM → Use my own ISO/IPSW |
| ⌘O | Open `.luminaVM` bundle |
| ⌘B | Boot selected VM |
| ⌘. | Stop selected VM |
| ⌘R | Restart selected VM |
| ⌘T | Take snapshot |
| ⌘⇧D | Clone VM |
| ⌘⇧R | Reveal bundle in Finder |
| ⌘⌫ | Move to Trash (with confirm) |
| ⌘⌃F | Enter / exit full screen (inside a running VM window) |
| ⌘1 / ⌘2 | Grid / List layout |
| ⌘, | Preferences |
| ⌘/ | Keyboard shortcuts help |

## Command launcher (⌘K)

Type any of:
- a VM name — `ubuntu` → **Boot Ubuntu Dev Box** + **Open Ubuntu Dev Box**
- `new ubuntu` / `new kali` / `new windows` / `new macos` — opens wizard with that tile pre-selected
- `reveal <name>` — opens in Finder
- `delete <name>` — moves to Trash with a confirm

↑↓ navigates, Enter runs, Esc dismisses.

## New VM wizard

Four steps:

1. **Choose an OS** — 7 tiles (Ubuntu, Kali, Fedora, Debian, Windows 11 ARM, macOS, BYO)
2. **Variant** — shows the canonical download URL + `Open in Browser` + `Copy URL` buttons + file picker for the ISO/IPSW you already have
3. **Resources** — sliders for Memory / CPU / Disk auto-ceil to host limits, warn on overcommit (> 2/3 host RAM, > 90% of free disk). HostChipBar above the sliders shows your Mac model + free disk live.
4. **Review + Create** — edit the default name, confirm, create.
   - **Integrity check**: If the picked file is associated with a catalog tile (Ubuntu / Kali / Fedora / Debian), the wizard streams it through SHA-256 and compares against the digest in `DesktopOSCatalog`. A "Verifying ISO against published SHA-256…" row shows during hashing (typically 2–6s for a multi-GB ISO). On mismatch, creation is refused with the expected and actual digests; the message tells you to re-download from the vendor URL shown in step 2. BYO / Windows-MSA / macOS-IPSW files don't have catalog digests and flow through unchecked (Apple IPSWs are signed and verified by VZ at restore time).

Esc / Cancel dismisses. ⌘↵ is Next / Create.

## Drag-drop

Drop any `.iso` / `.img` / `.ipsw` file onto the library window. The wizard opens pre-selected:
- `.iso` / `.img` → BYO Linux flow
- `.ipsw` → macOS flow

## Fullscreen

⌘⌃F enters macOS native fullscreen.

- **macOS 15+** uses the native toolbar auto-hide: `windowToolbarFullScreenVisibility(.onHover)` hides the unified toolbar and reveals it when the mouse approaches the top of the screen — the same gesture that unfurls the menu bar.
- **macOS 14** falls back to `LegacyFullscreenConfigurator`, which drives `NSApp.presentationOptions` on the enter/exit fullscreen notifications to match the same behavior.

ESC or ⌘⌃F exits. The macOS menu bar auto-reveals at the top edge so every `VM →` menu item is one hover away.

## Host-filesystem layout

```
~/.lumina/
├── desktop-vms/<uuid>/
│   ├── manifest.json          # name, OS, resources, created/lastBootedAt
│   ├── disk.img               # sparse APFS-backed rootfs
│   ├── efi.vars               # VZEFIVariableStore state (128 KB)
│   ├── aux.img                # macOS auxiliary storage (M5 only)
│   ├── pending-iso.path       # points at the staged installer ISO for first boot
│   ├── snapshots/<id>/        # snapshot subtree
│   └── logs/serial.log        # current + rotated serial console capture
├── images/                    # agent-path images (v0.6.0 unchanged)
├── sessions/                  # agent session sockets (v0.6.0 unchanged)
├── volumes/                   # named volumes (v0.6.0 unchanged)
└── cache/
    ├── alpine-efi.iso         # smoke-test Alpine ISO
    └── ipsw-catalog.json      # macOS IPSW scraped metadata (M5)
```

This layout is **shared with the CLI**. `lumina desktop ls` and the app both enumerate `desktop-vms/`. An FSEvents watcher in `AppModel` means VMs created via Terminal appear in the library within ~80ms.

## Preferences

`⌘,` opens Preferences with three tabs:

- **General** — sort order (last-used / created / name / OS), group-by preference
- **Library** — path to `~/.lumina/desktop-vms` (read-only in v0.7.0)
- **About** — version, credits

More tabs (custom accent, download location, snapshot ceiling) ship in v0.8.

## Light vs dark

The app follows the system appearance by default. Override via the sun/moon toolbar menu or the **View → Appearance** menu bar entry. Switching is instant — `@State` fast path with async `@AppStorage` persistence so the repaint commits before UserDefaults catches up.

The phosphor-amber brand accent `#FFB347` stays the same in both modes; surface tokens invert (warm cream in light, graphite in dark).

## Agent Images sidebar (v0.7.1)

The sidebar's **AGENT → Agent Images** section surfaces custom images built via the CLI:

```bash
lumina images create mypy --from default --run "apk add python3"
```

`mypy` now appears in the Desktop sidebar alongside `default`, `minimal`, `default-legacy`, etc. Each row shows:

- **Name** + a glyph — filled box for user-built, outline for baseline
- **BASELINE** or **ROSETTA** badge (baseline = the pristine `default`; rosetta = image built with `--rosetta`)
- **Metadata** — `from <base> · <created-date>` + the build command (`apk add python3`)
- **Size on disk** — via `URLResourceKey.totalFileAllocatedSizeKey`, excludes symlinked shared assets so `default-legacy`'s ~0-byte size accurately reflects its symlink-heavy layout

Row actions:

| Action | What it does |
|---|---|
| **Copy `run`** | Copies `lumina run --image <name> 'uname -a'` to clipboard for quick shell-paste |
| **Open in Terminal** | Spawns Terminal.app via `osascript` with `lumina session start --image <name>` pre-filled. You get a persistent session SID in the terminal; follow up with `lumina exec $SID …`, `lumina cp`, `lumina session stop`. |
| **Remove** | Calls `ImageStore.clean()`. Hidden for baseline images behind the BASELINE badge — delete those via `lumina images remove <name>` if you really want to. |

**Why not boot an agent image directly in a Desktop window?** Agent VMs are headless — vsock + `lumina-agent` only, no framebuffer. A running-VM window needs a graphics device. An in-app terminal widget for agent VMs is a v0.7.2+ wishlist item; for now the Open in Terminal action is the path.

## Serial tail during boot + crash (v0.7.1)

Previously the running-VM window showed a plain "CONNECTING TO DISPLAY… VZ handshake in progress" panel during EFI firmware init, bootloader, and the first 300–500 ms of kernel boot — the stretch where no virtio-GPU driver has claimed the framebuffer yet. Users couldn't tell "booting normally" from "silently panicked."

v0.7.1 adds a bottom-docked **SERIAL (tail)** strip while `session.status == .booting`. A ~4 Hz Task polls `VM.serialTail(lines: 12)` into `session.serialDigest`; `RunningVMView` renders the tail ANSI-CSI-stripped, selectable, capped at 120pt high so the `[ BOOTING ]` brand mark stays visible above. On `.crashed` the tail expands to 24 lines under the crash reason — usually the `dracut` / `systemd` line that preceded the panic.

No configuration knob; serial mirror runs for the VM's lifetime (start → shutdown/stop). Cancelled in `shutdown()` and `handleExternalStop()`.

## What's next (v0.7.2 / v0.8)

- Notarized `.dmg` via Developer ID — blocked on Apple Developer Program enrollment. Scaffolding in `scripts/build-app.sh` already selects the right per-cert-class entitlements; only the CI secrets + `notarytool submit --wait` + staple need to land.
- Lumina Guest Additions repo at `https://guest.lumina.app/` — activates the cloud-init-seeded clipboard/drag-drop (host → guest) in Linux guests
- Per-VM Settings window (9 tabs) — currently only the minimum viable Preferences exists
- Snapshot tree browser with VZ `saveMachineStateTo` / `restoreMachineStateFrom`
- Menu bar status item — persistent Dock-adjacent indicator showing running VMs (partially done in v0.7.1 via `AppModel.runningCount` — the menu-bar `square.on.square` already shows a live count)
- Multi-display per VM — `GraphicsConfig.additionalDisplays` ships in v0.7.1 at the config level; full Desktop UI (arranging N `LuminaVirtualMachineView` panes) is the gate
