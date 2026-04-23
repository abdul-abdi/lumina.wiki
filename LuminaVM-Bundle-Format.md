# The `.luminaVM` bundle format

v0.7.0 introduced a durable, filesystem-backed document format for desktop VMs. This page is the reference for what's inside a bundle, what's portable, and how to work with one from the outside.

## Location

```
~/.lumina/desktop-vms/<uuid>/
```

Created by:

- `lumina desktop create` (CLI)
- Lumina Desktop.app → New VM wizard
- `VMBundle.create(at:...)` (Swift, via `LuminaBootable`)

Enumerated by:

- `lumina desktop ls` (CLI)
- App library (FSEvents watcher picks up external changes in ~80 ms)

## Directory layout

```
<uuid>/
├── manifest.json        # VMBundleManifest — the source of truth for VM identity
├── disk.img             # primary disk, sparse APFS-backed (VZDiskImageStorageDeviceAttachment)
├── efi.vars             # EFI variable store (VZEFIVariableStore), EFI guests only
├── aux.img              # VZMacAuxiliaryStorage, macOS guests only
├── hwmodel              # VZMacHardwareModel.dataRepresentation, macOS guests only
├── machineid            # VZMacMachineIdentifier.dataRepresentation, macOS guests only
├── pending-iso.path     # sidecar pointing at an installer ISO for first boot (cleared after successful boot)
├── snapshots/           # snapshot subtree (reserved — full UI lands in v0.7.1)
│   └── <snap-id>/
└── logs/
    └── serial.log       # current + rotated serial console capture
```

Missing files are absent, not empty. `aux.img` / `hwmodel` / `machineid` appear only after `lumina desktop install-macos`. `pending-iso.path` appears only if you staged an installer ISO at create time and disappears on first successful boot.

## `manifest.json` schema

Source of truth: `VMBundleManifest` in `Sources/LuminaBootable/VMBundle.swift`.

```json
{
  "schemaVersion": 1,
  "id": "A1B2C3D4-E5F6-7890-ABCD-EF1234567890",
  "name": "Ubuntu Dev",
  "osFamily": "linux",
  "osVariant": "ubuntu-24.04",
  "memoryBytes": 4294967296,
  "cpuCount": 2,
  "diskBytes": 34359738368,
  "createdAt": "2026-04-20T14:32:10Z",
  "lastBootedAt": "2026-04-21T09:15:02Z",
  "macAddress": "5a:94:ef:00:01:23",
  "networkMode": {"mode": "nat"}
}
```

| Field | Type | Notes |
|---|---|---|
| `schemaVersion` | `Int` | Currently `1`. Bumped on any breaking change; older versions forward-compatible. |
| `id` | `UUID` (string) | Stable bundle identifier. Always matches the parent directory name. |
| `name` | `String` | Human-readable display name. Editable in the app; can contain any characters. |
| `osFamily` | `"linux" \| "windows" \| "macOS"` | Drives branding + boot pipeline selection. |
| `osVariant` | `String` | Free-form tag. Catalog IDs: `ubuntu-24.04`, `kali-rolling`, `fedora-42`, `debian-12`, `windows-11-arm`, `macos-latest`, `alpine-virt` (smoke test). BYO bundles can carry any value. |
| `memoryBytes` | `UInt64` | Provisioned guest RAM; VZ manages the actual page residency. |
| `cpuCount` | `Int` | vCPU count. VZ caps this to host physical cores minus one by default. |
| `diskBytes` | `UInt64` | **Logical** disk size (what the guest sees). Actual host consumption is whatever the guest has dirtied (sparse). |
| `createdAt` | `Date` (ISO-8601) | Bundle creation time. |
| `lastBootedAt` | `Date?` (ISO-8601, nullable) | Updated on every successful boot. Drives the "RECENT" menu and last-used sort. |
| `macAddress` | `String?` (`xx:xx:xx:xx:xx:xx`, nullable) | **New in v0.7.1.** Stable locally-administered MAC persisted per bundle so every VZ machine instantiated from this bundle presents the same L2 identity to vmnet. Nil for pre-v0.7.1 bundles; lazily backfilled on first boot via `VMBundle.ensureMACAddress()`. See [Lumina Desktop Troubleshooting](Lumina-Desktop-Troubleshooting#kali--debian-installer-network-autoconfiguration-failed--dhcp-server-may-be-slow) for the DHCP-reliability motivation. |
| `networkMode` | `NetworkMode?` (object, nullable) | **New in v0.7.1.** Network attachment mode. `null` → `{"mode":"nat"}` (default, vmnet NAT via `VZNATNetworkDeviceAttachment`). `{"mode":"bridged","interfaceIdentifier":"en0"}` (optional `interfaceIdentifier`) → `VZBridgedNetworkDeviceAttachment` — delegates DHCP to the user's real router and sidesteps vmnet's `bootpd` DISCOVER race entirely. **Requires a Developer-ID-signed build** with the `com.apple.vm.networking` entitlement; ad-hoc builds reject the config at `VZVirtualMachineConfiguration.validate()` and `VM.boot()` surfaces `LuminaError.bootFailed`. The CLI and app never silently downgrade — if you set `bridged` on an ad-hoc build the next boot fails loudly, surfacing the entitlement gap. |

### Editing manifest.json by hand

Safe if the app / CLI aren't running. Edit with any JSON tool:

```bash
# Rename a VM
jq '.name = "Ubuntu Research"' \
    ~/.lumina/desktop-vms/<uuid>/manifest.json \
    > /tmp/m.json && mv /tmp/m.json ~/.lumina/desktop-vms/<uuid>/manifest.json
```

The app's FSEvents watcher will notice the `manifest.json` write and re-read the manifest within ~80 ms.

**Do not edit** `memoryBytes` / `cpuCount` / `diskBytes` on a running VM — they're applied at boot time, so a manual edit takes effect on next boot. For running guests, stop + edit + boot.

## Sidecars

| File | When | Who writes | Who reads | Who clears |
|---|---|---|---|---|
| `pending-iso.path` | You passed `--iso` at create time, or picked a file in the wizard | `desktop create` / `NewVMWizard.createAndDismiss` | `VMBundle.pendingInstallerISOURL` on first boot | Auto-cleared on first successful boot (v0.7.0 + fix) |
| `hwmodel` | `lumina desktop install-macos` | `HardwareModelStore.save` | `MacOSVM.boot` | Never — persists for the bundle's lifetime |
| `machineid` | `lumina desktop install-macos` | `MachineIdentifierStore.save` | `MacOSVM.boot` | Never |
| `efi.vars` | First EFI boot, auto-created empty by `EFIBootable` if missing | VZ | VZ | Never (131 KB; edit breaks boot) |

## Portability

### Linux + Windows bundles — mostly portable

- Copy `~/.lumina/desktop-vms/<uuid>/` to a new Mac with Lumina installed and it'll boot.
- UUID is in the filename + manifest; rename both if you move the bundle.
- EFI vars include NVRAM state (BootOrder, Secure Boot configuration) — portable.

### macOS bundles — NOT portable

- `hwmodel` + `machineid` are bound to Apple's licensing tying. Moving a macOS bundle to a new host may cause activation / iCloud to refuse.
- Regenerating them breaks the installed OS (FileVault, etc.).
- Treat macOS bundles as installed-on-this-Mac, not migratable artifacts. Back them up on-disk but don't expect them to boot elsewhere.

### Backup

The bundle is self-contained. `tar` / `zip` / Time Machine / rsync all work:

```bash
# Compressed backup
tar --zstd -cf ~/backups/ubuntu-dev.tar.zst \
    -C ~/.lumina/desktop-vms <uuid>

# Restore
tar --zstd -xf ~/backups/ubuntu-dev.tar.zst \
    -C ~/.lumina/desktop-vms
```

Live VMs have an open fd on `disk.img`; shut down cleanly (`poweroff` inside the guest, or Stop in the app) before backing up. Backing up a running bundle risks capturing a partially-written disk.

### Disk image specifics

`disk.img` is a raw disk image, not a `qcow2` or `vmdk`. Sparse-allocated via `ftruncate`; the host only spends bytes the guest has actually dirtied. Mounting it on the host:

```bash
# Read-only loopback
hdiutil attach -imagekey diskimage-class=CRawDiskImage -readonly \
    ~/.lumina/desktop-vms/<uuid>/disk.img

# Look for the partitions, mount the one you want, then:
hdiutil detach /dev/diskN
```

Write-mounting a running guest's disk is a recipe for filesystem corruption — don't.

## Deleting a bundle

The whole directory is the VM:

```bash
# Move to Trash (keeps recovery option, how the app does it)
mv ~/.lumina/desktop-vms/<uuid> ~/.Trash/

# Or nuke immediately
rm -rf ~/.lumina/desktop-vms/<uuid>
```

`lumina desktop ls` and the app both rescan `desktop-vms/` — no registry, no orphaned state.

## Schema evolution

`schemaVersion: 1` is the current format.

When a breaking field is introduced (new required field, type change), we'll bump to `2` and add a one-shot migration in `VMBundle.load`. Additive fields (new optional properties) stay at v1 — `Codable` ignores unknown keys.

See [Migration 0.6 → 0.7](Migration-0.6-to-0.7) for the additions that landed in this release.
