# Migration 0.7.0 → 0.7.1

v0.7.1 is **additive and reliability-focused**. No breaking changes to:

- The unified exec output envelope (still `{stdout, stderr, exit_code, duration_ms, error?, partial_stdout?, partial_stderr?}`)
- The vsock wire protocol (additive guest-side bugfix; host-side messages unchanged)
- The session IPC protocol
- Any CLI flag that existed in v0.7.0
- The `.luminaVM` bundle layout (additive fields only, `schemaVersion` stays at 1)

If your v0.7.0 scripts / agents / Swift callers keep working, it's because v0.7.1 is designed that way.

## What changes

### `.luminaVM` manifest.json — two new optional fields

```jsonc
{
  "schemaVersion": 1,
  "id": "...",
  "name": "...",
  "osFamily": "linux",
  // ...existing fields unchanged...
  "macAddress": "5a:94:ef:00:01:23",         // NEW — nullable
  "networkMode": {"mode": "nat"}              // NEW — nullable (null → nat)
}
```

- **`macAddress`** — locally-administered MAC for the VM's virtio-net NIC. Persisted per-bundle so every boot presents the same L2 identity to vmnet. Missing manifests (pre-v0.7.1 bundles, BYO-edited JSON) get lazily backfilled on the next boot via `VMBundle.ensureMACAddress()` and re-saved. If the persist fails (permissions, disk-full), the boot proceeds with the in-memory MAC and a `lumina: warning: failed to persist MAC for <bundle>` line is printed to stderr — the warning is new in v0.7.1 (v0.7.0 would have silently swallowed it).
- **`networkMode`** — `{"mode":"nat"}` (default) or `{"mode":"bridged","interfaceIdentifier":"<optional-iface>"}`. Bridged mode requires a Developer-ID-signed build with the `com.apple.vm.networking` entitlement; **ad-hoc builds will refuse** the bridged config at `VZVirtualMachineConfiguration.validate()` and boot fails loudly with `LuminaError.bootFailed`. No silent downgrade.

Both fields are ignored by v0.7.0 Lumina — if a v0.7.1 bundle is opened on a v0.7.0 binary, the manifest decoder ignores the unknown keys (standard Codable behaviour) and the bundle boots with v0.7.0's random-MAC + nat-only defaults. **Forward-compatible only in that sense** — pre-v0.7.1 bindings do not respect the persisted MAC, so mixed-version usage defeats the DHCP-lease stability the field provides.

### `BootPhases` struct — one removed field

`Sources/Lumina/VM.swift#BootPhases` dropped the unused `agentReadyMs` field:

```swift
// Before (v0.7.0):
public struct BootPhases: Sendable, Equatable {
    public var configMs: Double = 0
    public var vzStartMs: Double = 0
    public var agentReadyMs: Double = 0   // ← removed in v0.7.1, never written
    public var totalMs: Double = 0
    public init() {}
}

// After (v0.7.1):
public struct BootPhases: Sendable, Equatable {
    public var configMs: Double = 0
    public var vzStartMs: Double = 0
    public var totalMs: Double = 0
    public init() {}
}
```

Library callers referencing `BootPhases().agentReadyMs` break at compile time. Agent-path boot instrumentation is tracked for v0.7.2 — if it lands, this field will come back with a real write path.

### New CLI flags (additive)

| Command | Flag | Purpose |
|---|---|---|
| `lumina session start` | `--ttl 30m` | Auto-shut-down after idle threshold; `0` (default) disables |
| `lumina desktop create` | `--no-verify-iso` | Skip SHA-256 verification even when the ISO filename matches a catalog entry |
| `lumina desktop create` | `--network nat\|bridged` | Network attachment mode (default `nat`) |
| `lumina desktop create` | `--bridge-interface <iface>` | Pin bridged attachment to a specific host NIC (e.g. `en0`) |

No v0.7.0 flag is removed or renamed.

### New Swift API surface

- `VM.serialTail(lines: Int = 12) -> String` — ANSI-CSI-stripped tail of the VM's serial console buffer. `LuminaDesktopSession` polls this at ~4 Hz into `serialDigest` during `.booting` / `.crashed` to drive the running-VM window's serial tail strip.
- `GraphicsConfig.additionalDisplays: [GraphicsConfig.Display]` — extra virtio-GPU scanouts (Linux/Windows) or `VZMacGraphicsDisplayConfiguration` entries (macOS). Empty by default (single-display behaviour preserved). The running-VM SwiftUI view still renders display 0; a multi-pane UI is v0.8 work.
- `LuminaDesktopSession.Status.canBoot: Bool` — true for `.stopped`/`.crashed`. Replaces the full-enum switch at the top of `boot()` as the re-entry guard.
- `LuminaDesktopSession.Status.isTerminal: Bool` — true for `.stopped`/`.shuttingDown`. Replaces the `if case = status { return }` pair in `handleExternalStop`.
- `AppModel.runningCount: Int` — computed from `sessions.values`, `@Observable`-tracked. Use this in views instead of reducing over `sessions` in a View body.
- `AppModel.liveStats(for: VMBundle) -> VMLiveStats` + `retireLiveStats(for: UUID)` — model-owned live-stats timers keyed by bundle ID, one instance per bundle regardless of how many views display it.
- `AppModel.reapIdleSessions(now: Date = Date())` — reaper that evicts sessions `.stopped`/`.crashed` for >300s. Runs on a 60s Task; the `now:` parameter is exposed for tests.

### Guest-agent refactor (transparent unless you're the author)

`Guest/lumina-agent/main.go` went from 1362 lines to 48 (accept loop only). State moved into per-responsibility Manager structs under `Guest/lumina-agent/internal/`:

- `internal/agent/` — per-connection dispatch + heartbeat
- `internal/execmgr/` — `exec` lifecycle, stdin piping, cancellation
- `internal/ptymgr/` — PTY allocation, master fd reads, window resize
- `internal/portfwd/` — vsock ↔ TCP port forwarding
- `internal/transfer/` — upload/download
- `internal/network/` — `configure_network` + carrier poll
- `internal/wire/` — NDJSON framer with internal mutex
- `internal/protocol/` — typed wire messages (no more `map[string]interface{}`)
- `internal/vsock/` — `AF_VSOCK` listener/connector
- `internal/bootmark/` — `/dev/kmsg` phase markers

**Bugfix**: heartbeat failure now kills PTY process groups alongside exec commands. Prior to v0.7.1, a dropped host connection left shell processes running until the next accept cycle (session-tenancy leak).

Wire protocol is byte-for-byte identical to v0.7.0 — no host-side change needed.

### Desktop UX changes

- **Sidebar**: new `AGENT → Agent Images` section surfacing `~/.lumina/images/*`
- **Running-VM window**: serial tail strip during `.booting` and `.crashed` (no knob)
- **Menu bar**: running-count badge already existed, now backed by `AppModel.runningCount` instead of a reduce-in-View-body observation trick
- **Boot flow**: cancel-mid-boot now cleans up `flock()` on disk/EFI-vars and the next boot works; VZErrorDomain Code 2 should no longer appear from this specific cause
- **Install flow**: Windows 11 ARM installer attaches via USB mass-storage (fixes "cannot find media"); install phase uses `.fsync` disk sync (~2× faster partman)

## What's deferred to v0.7.2

- **Notarization** — blocked on Apple Developer Program enrollment. The code paths, entitlements selection, and Hardened Runtime are already wired. What's missing: the cert + 4 GitHub Secrets + `notarytool submit --wait` + staple + DMG packaging in `release.yml`.
- **Lumina Guest Additions repo** — `.deb` / `.rpm` packages hosted at `https://guest.lumina.app/` to finish the cloud-init clipboard install.
- **Automated catalog re-scrape → auto-PR** — `drift.yml` already opens issues on URL rot; promoting to auto-PR that rewrites the Swift source is deferred to avoid opening broken PRs on silent vendor changes.
- **Full `SessionSnapshot` decomposition** (issue #14 heavy version) — v0.7.1 landed the accessor-split piece (`canBoot`, `isTerminal`). The full value-type funnel is pre-v0.8 work.
- **Agent-path BootPhases instrumentation** — `agentReadyMs` was deleted; re-added when the agent boot path is actually instrumented.
- **Go integration tests for the guest agent** — the v0.7.1 refactor shipped without a test harness. Manual swap-binary smoke worked but doesn't scale as a CI gate.
- **Multi-display running-VM UI** — `GraphicsConfig.additionalDisplays` ships the config surface; arranging N `LuminaVirtualMachineView` panes is the gate.

## How to verify you're on v0.7.1

```bash
lumina --version
# lumina 0.7.1

# For the Desktop app:
/Applications/Lumina.app/Contents/MacOS/Lumina --version   # not yet — check About pane
# Or:
defaults read /Applications/Lumina.app/Contents/Info CFBundleShortVersionString
# 0.7.1
```

## Upgrading existing bundles

No action required. First boot of an existing `.luminaVM` on a v0.7.1 binary will:

1. Read the v0.7.0 manifest (ignores the missing `macAddress` / `networkMode` keys)
2. `ensureMACAddress()` generates a locally-administered MAC and persists it
3. Boot proceeds normally; the guest's DHCP lease stabilizes from this boot onward

You can force the backfill without actually booting by opening the bundle in the app (which triggers `session(for:)` and thus the manifest reload) and then closing it — the MAC persists before the next boot completes.

## Upgrading callers of the Swift library

The only compile-break is `BootPhases.agentReadyMs` (remove references). Everything else is additive. If you use any of the new `AppModel.*` APIs, your minimum deployment bumps to v0.7.1; otherwise nothing changes.

## Related

- [ROADMAP](https://github.com/abdul-abdi/lumina/blob/main/ROADMAP.md) — v0.7.2 candidates
- [LuminaVM Bundle Format](LuminaVM-Bundle-Format) — full manifest schema including v0.7.1 fields
- [Lumina Desktop Troubleshooting](Lumina-Desktop-Troubleshooting#boot-reliability-shipped-in-v071) — per-failure-mode detail on the v0.7.1 reliability fixes
- [ISO Integrity](ISO-Integrity#cli-parity-v071) — the CLI verification parity details
