# Lumina Desktop App

v0.7.0 ships a macOS SwiftUI app on top of the headless runtime. This page is the user guide.

## Install

```bash
# From a repo checkout
bash scripts/build-app.sh --install
```

The script builds the SPM `LuminaDesktopApp` target, wraps it in a `.app` bundle with `codesign --sign -` (ad-hoc) + Hardened Runtime + entitlements, copies to `/Applications/Lumina.app`, and launches.

**Gatekeeper first-run:** macOS will warn about an unidentified developer. Right-click `Lumina.app` → Open → confirm. Notarization lands in v0.7.1 when an Apple Developer account is provisioned.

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

**Sidebar** — NavigationSplitView with `.sidebar` material. Three sections:
- LIBRARY · All VMs / Running (with live count)
- BY OS · Linux / Windows / macOS (with per-family counts)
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

## What's next (v0.7.1 / v0.8)

- Notarized `.dmg` via Developer ID (when Apple Dev account is provisioned)
- Lumina Guest Additions repo at `https://guest.lumina.app/` — activates the cloud-init-seeded clipboard/drag-drop (host → guest) in Linux guests
- Per-VM Settings window (9 tabs) — currently only the minimum viable Preferences exists
- Snapshot tree browser with VZ `saveMachineStateTo` / `restoreMachineStateFrom`
- Menu bar status item — persistent Dock-adjacent indicator showing running VMs
- Multi-display per VM (VZ supports it; windowing UX is the gate)
