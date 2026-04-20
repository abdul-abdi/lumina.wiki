# Recipe — macOS in a VM

Run macOS as a guest on Apple Silicon. Useful for testing beta macOS releases, sandboxing app installers, keeping a clean slate for review builds.

## Hard constraints (Apple's, not Lumina's)

- **Host must be Apple Silicon.** VZ's macOS-guest path is arm64-only and is exposed via `VZMacOSVirtualMachine`, a sibling type to `VZVirtualMachine`.
- **Guest must be macOS 12 or newer.** Older versions aren't supported by the framework.
- **Host must be macOS 14+** (Lumina's baseline). macOS 26+ gives you Liquid Glass in the VM window for free.
- **Each host can run multiple macOS VMs** — Apple's current licensing permits up to two concurrent VMs for testing/development on each Apple Silicon Mac.

## Prerequisites

- Apple Silicon Mac, macOS 14+
- Lumina v0.7.0
- ~80 GB free disk (IPSW ~15 GB + restore disk + 50 GB for a usable guest + snapshots)
- Patience — IPSW restore takes 30+ minutes

## Get the IPSW

Two options:

### Option A: Lumina's IPSW catalog (scraped from Apple's mesu.apple.com)

In the wizard's macOS tile, step 2 shows a list of available macOS versions from `MesuIPSWCatalogScraper`. Pick one; Lumina will download it for you on first install. (Download UI in the wizard lands in v0.7.1 — today the catalog populates the list but download triggers via the CLI.)

### Option B: download the IPSW yourself

Visit https://developer.apple.com/download/all/ (free Apple ID) and grab a `UniversalMac_*.ipsw` file. Or use `ipsw.me` / Apple's `mesu.apple.com/assets/macho/com_apple_MobileAsset_MacSoftwareUpdate/com_apple_MobileAsset_MacSoftwareUpdate.xml` directly. Save to `~/Downloads/`.

## Create + install via the CLI

Two steps: create the bundle, then run the installer.

```bash
# Create an empty bundle (no --iso; macOS uses IPSW)
lumina desktop create \
    --name "macOS Sequoia Test" \
    --os-variant macos-latest \
    --memory 8GB --cpus 4 --disk-size 64GB

# Restore — takes 30+ minutes. Progress prints every 5%.
lumina desktop install-macos \
    ~/.lumina/desktop-vms/<uuid> \
    --ipsw ~/Downloads/UniversalMac_*.ipsw \
    --memory 8GB --cpus 4
```

What happens:

1. `MacOSBootable.prepare(bootConfig:)` loads `VZMacOSRestoreImage.image(from: ipsw)`, reads the `mostFeaturefulSupportedConfiguration`, pulls out the hardware-model bytes and generates a fresh `VZMacMachineIdentifier`.
2. The auxiliary storage (`aux.img`, ~64 MB) materialises, bound to that hardware model.
3. `VZMacOSInstaller.install(completionHandler:)` runs. Progress callbacks publish every ~0.5% to the KVO observer; `lumina desktop install-macos` prints on 5% boundaries.
4. On success, `hwmodel` + `machineid` are persisted as sidecars alongside the bundle's manifest so subsequent boots use the same identity.

## Create via the app

1. ⌘K → `new macos` → Enter. Or File → New VM from OS → macOS (⌘⇧M).
2. Variant step: wizard explains "IPSW ~15 GB download" and offers **Open Apple Developer Downloads** + file picker.
3. Pick your IPSW. Review. Create.
4. Click ▶ BOOT on the card — it routes to the installer via `MacOSVM.install()`.

*Note: v0.7.0 does the restore through the CLI path reliably. Full install-in-the-app UX with in-window progress bar lands in v0.7.1.*

## First boot

After the installer finishes, boot the VM normally:

```bash
lumina desktop boot ~/.lumina/desktop-vms/<uuid>
```

Setup Assistant runs inside the VM — region, language, Apple ID (optional), user account. Then you're at the desktop.

The guest runs natively on the host's Apple Silicon; there's no translation tax. CPU performance is near-native for user-space workloads.

## Resource recommendations

| Workload | RAM | CPU | Disk |
|---|---|---|---|
| Clean-install testing | 6 GB | 2 | 32 GB |
| Xcode + daily use | 10 GB | 4 | 80 GB |
| Beta macOS + apps | 12 GB | 6 | 100 GB |

Under 6 GB, macOS's own memory pressure kicks in and the guest thrashes. Lumina's wizard warns when you exceed 2/3 of host RAM.

## Snapshots

`VZVirtualMachine.saveMachineStateTo(url:)` works for macOS guests on macOS 14+. Pause → save state → APFS `clonefile()` the disk → you have a restorable snapshot. The Lumina Desktop app exposes ⌘T to take a snapshot; full tree UI + revert ships in v0.7.1.

## What the card looks like

`OSBranding.brand(for: "macos-latest", family: .macOS)`:
- 4pt silver (`#8E8E93`) left stripe
- Subtle cool-gray body gradient
- `macOS` chip in sans-semibold on silver
- Apple logo glyph
- Disk sparkline in silver — matches the card

## Caveats

- **No iCloud sign-in reliably works** in v0.7.0 VMs. Apple requires a T2/SEP-hardware binding for full iCloud. Lumina guests report as a generic VirtualMac hardware model; some iCloud features (Photos sync, Keychain) may refuse.
- **No Apple Silicon-native DRM content** — FairPlay DRM (iTunes movies, Apple TV+) requires hardware binding and won't play in a VM.
- **No guest-additions** — clipboard sync, drag-drop, resolution-auto-resize: all post-v0.7.0. For now you treat the guest like an independent machine.
- **Display resolution is fixed at install** (default 2560×1440). Changing it mid-VM needs a reboot with a new `GraphicsConfig`. v0.7.1 adds hotplug resolution negotiation.
