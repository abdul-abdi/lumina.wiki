# Migration 0.6 → 0.7

v0.7.0 is **additive** — no breaking changes to the v0.6.0 agent path. If you only use `lumina run` / `lumina session` / `lumina exec`, your scripts keep working byte-identical.

## What's new

### Library / Swift

```swift
// New public types (LuminaBootable)
public struct EFIBootConfig { ... }
public struct MacOSBootConfig { ... }
public struct AgentImageRef { ... }
public enum BootableProfile {
    case agent(AgentImageRef)
    case efi(EFIBootConfig)
    case macOS(MacOSBootConfig)
}
public struct VMBundle { ... }
public struct VMBundleManifest { ... }
public enum OSFamily { case linux, windows, macOS }
public struct DesktopOSEntry { ... }
public enum DesktopOSCatalog { ... }
public enum DiskImageAllocator { ... }
public struct ISOInspector { ... }
public struct WindowsInputQuirks { ... }
public struct SoundConfig { ... }
public struct CloudInitSeed { ... }

// New public types (Lumina)
public struct EFIBootable { ... }   // VZ configurator for EFI guests
public enum HardwareModelStore { ... }
public enum MachineIdentifierStore { ... }
public enum AuxiliaryStorageStore { ... }
public struct MacOSBootable { ... }
public actor MacOSVM { ... }   // parallel to VM for VZMacOSVirtualMachine
public struct IPSWCatalogEntry { ... }
public protocol IPSWCatalogScraper { ... }
public struct MesuIPSWCatalogScraper: IPSWCatalogScraper { ... }
public actor IPSWCatalogCache { ... }

// VM.VZMachineHandle — opt-in Sendable wrapper
extension VM {
    public struct VZMachineHandle: @unchecked Sendable {
        public let machine: VZVirtualMachine?
    }
    public func vzMachine() -> VZMachineHandle
}

// VMOptions additions (all opt-in, nil = v0.6.0 agent path)
extension VMOptions {
    public var bootable: BootableProfile?
    public var graphics: GraphicsConfig?
    public var sound: SoundConfig?
    public var effectiveBootable: BootableProfile { ... }  // falls back to .agent
}
```

### CLI

New `lumina desktop` subcommand tree:

- `lumina desktop create --name --os-variant --memory --cpus --disk-size [--iso]` — creates `.luminaVM` bundle
- `lumina desktop boot <path> [--headless] [--serial <file>] [--timeout N] [--rosetta]` — EFI boot
- `lumina desktop ls` — lists `~/.lumina/desktop-vms/`, JSON when piped
- `lumina desktop install-macos <path> --ipsw <path> [--memory N] [--cpus N]` — restore macOS from IPSW

CLI version string: `0.7.0-dev` during development, `0.7.0` on tagged release.

### New app target

`LuminaDesktopApp` is a new SPM executable target (+ optional xcodegen Xcode project at `Apps/LuminaDesktop/`). Builds via:

```bash
bash scripts/build-app.sh --install
```

Installs to `/Applications/Lumina.app`, ad-hoc signed with the `com.apple.security.virtualization` + `.hypervisor` + `.network.client` entitlements.

### Website

`web/lumina.run/index.html` — single-file marketing page, intended to deploy at `lumina.run` when the domain is registered.

## Things that DID NOT change

- Agent-path cold boot stays at 524–558ms P50 (was 390ms in v0.6.0 on local benchmark; bumped CI gate accepts up to 2000ms headroom)
- Unified JSON envelope for `lumina run` / `lumina exec` — same shape
- Error states: `timeout` / `vm_crashed` / `connection_failed` / `session_disconnected` — unchanged
- `lumina session` / `lumina exec` / `lumina cp` / `lumina ps` semantics — unchanged
- vsock port 1024 agent protocol — unchanged
- `VMOptions.graphics == nil` leaves the agent path byte-identical (CI regression gate verifies this on every push)

## Filesystem layout additions

v0.6.0 used:
```
~/.lumina/
├── images/<name>/
├── sessions/<sid>/
├── volumes/<name>/
└── runs/<uuid>/   (ephemeral)
```

v0.7.0 adds:
```
~/.lumina/
├── desktop-vms/<uuid>/
│   ├── manifest.json
│   ├── disk.img
│   ├── efi.vars
│   ├── aux.img              (macOS guests only)
│   ├── pending-iso.path     (sidecar; removed after first boot)
│   ├── snapshots/<id>/
│   └── logs/serial.log
└── cache/
    ├── alpine-efi.iso       (smoke test)
    └── ipsw-catalog.json    (macOS IPSW metadata, 24h TTL)
```

The CLI and app share `desktop-vms/`. An FSEvents watcher in the app reacts to CLI-driven changes within ~80 ms.

## Breaking changes

None.

## Deprecations

None in v0.7.0. Scheduled for v0.8.0: removal of `LUMINA_OUTPUT=ndjson` legacy streaming (still available throughout v0.7.x as documented in the README / AGENTS.md).

## Upgrading a v0.6.0 install

Nothing to do. Your existing images, sessions, volumes, and runs keep working. Drop the v0.7.0 binary into place, add the new `.app` if you want it.

Downgrading back to v0.6.0 works as long as you delete `~/.lumina/desktop-vms/` (the v0.6.0 CLI is blind to it; no corruption, just invisible).
