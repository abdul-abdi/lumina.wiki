# Lumina Desktop Troubleshooting

Focused on the v0.7.0+ SwiftUI app. For the agent runtime (disposable `run`, sessions, `exec`) see [Debugging](Debugging).

## First launch

### Gatekeeper says "unidentified developer"

Expected — the build is still ad-hoc signed as of v0.7.1. Notarization is blocked on an Apple Developer Program enrollment and is tracked on the v0.7.2 runway (see [ROADMAP](https://github.com/abdul-abdi/lumina/blob/main/ROADMAP.md)). The signing scaffolding (per-cert-class entitlements, hardened runtime) is already in `scripts/build-app.sh`; the missing pieces are the certificate + 4 CI secrets + `notarytool submit` in `release.yml`.

```bash
# One-shot: clear quarantine
xattr -cr /Applications/Lumina.app
```

Or right-click `Lumina.app` → Open → Open. macOS remembers the choice.

### App launches then crashes with VZ error Code 2

Code 2 = "invalid storage device attachment" from VZ's config validator. In pre-v0.7.0 builds this was papered over with a retry loop; v0.7.0 replaced that with a re-entry guard in `LuminaDesktopSession.boot()` — **if you're still seeing Code 2 it's a real configuration problem**, not a race:

- **Missing primary disk.** Check `~/.lumina/desktop-vms/<uuid>/disk.img` exists and is non-zero bytes. `DiskImageAllocator` creates it at `ftruncate` time; a crashed create leaves the bundle without one.
- **Missing EFI variable store.** `efi.vars` should materialise on first boot; if the bundle directory is read-only (e.g., you copied it across filesystems) VZ can't write the 131 KB store.
- **Stale pending-iso sidecar.** If `pending-iso.path` points at a file you deleted, first boot fails to attach the CD-ROM. Recent Lumina auto-clears stale sidecars; older bundles from pre-ISO-checksum builds may need `rm ~/.lumina/desktop-vms/<uuid>/pending-iso.path`.

## Library / cards

### Sparkline is flat even though the guest is installing

`VMLiveStats` polls `VMBundle.actualDiskBytes` every 2 seconds into a 60-sample ring. Flat line = no writes landing on `disk.img`:

- Guest may be reading from the CD-ROM without writing yet (installer menu screen) — expected, will rise when user kicks off partitioning.
- Guest hasn't booted — check the VM window's status pill.
- `.onDisappear` stopped the timer (the card scrolled off-screen). Scroll it back; the timer restarts on the next render.

### "RUNNING" row persists after `poweroff` inside the guest

`VMStopForwarder` (a `VZVirtualMachineDelegate`) flips `session.status` to `.stopped` on guest-initiated halts. If a row is stuck on RUNNING:

```bash
# Check what the session thinks
lumina ps
```

If `lumina ps` also shows it running, the VZ delegate never fired — typically a crashed VZ process. Restart Lumina.app; the library re-scans on launch.

### VM created in Terminal not appearing in the app

The FSEvents watcher should pick it up within ~80ms. If it doesn't:

- Confirm `~/.lumina/desktop-vms/<uuid>/manifest.json` exists (not just the directory).
- Force-refresh: ⌘R in the library pane.
- Watcher may have been torn down by a sandbox or permissions prompt — restart the app.

## ⌘K doesn't catch focus

The Command Launcher (⌘K) is a SwiftUI `.sheet` attached to the library `WindowGroup`. It opens only when that window has focus.

- Click into the library window first, then ⌘K.
- If you have a per-VM window in front, ⌘` to cycle Lumina windows, then ⌘K.
- Keyboard shortcut hijack: some apps (Rectangle, Magnet, Raycast, Alfred) bind ⌘K globally. Test in System Settings → Keyboard → Shortcuts → App Shortcuts for conflicts.

## Wizard

### "ISO hash mismatch for <distro>"

The wizard streams your picked file through SHA-256 and compares against the digest baked into `DesktopOSCatalog`. A mismatch means one of:

1. **Corrupted or partial download.** Re-download from the URL shown in step 2 of the wizard. Verify with:
   ```bash
   shasum -a 256 ~/Downloads/your-iso.iso
   ```
   Compare against the "Expected SHA-256" shown in the error dialog.
2. **Wrong mirror.** Some "unofficial" mirrors serve repackaged ISOs. Stick with the canonical vendor URL the wizard provides.
3. **Vendor released a new build; our catalog is stale.** Rare — the `drift.yml` cron monitors vendor URLs weekly. If this happens, file an issue with the expected vs actual digest.

The wizard refuses to create the VM on mismatch; no half-initialized bundle is left behind.

### "Couldn't verify ISO: No such file or directory"

The file you picked moved or was deleted between the file-picker and the Create button. Re-pick.

## Running-VM window

### Fullscreen chrome doesn't reveal on mouse-to-top

- **macOS 15+** uses `windowToolbarFullScreenVisibility(.onHover)`. If the toolbar stays hidden, the window may have lost focus — click into the framebuffer first.
- **macOS 14** uses a `LegacyFullscreenConfigurator` driving `NSApp.presentationOptions`. Less reliable; upgrade to 15 if you can.
- ESC exits fullscreen regardless.

### Guest resolution is tiny / pixelated on window resize

The VZ view has `automaticallyReconfiguresDisplay = true` in v0.7.0 — resolution should follow the window size. If it doesn't:

- Guest may not support virtio-GPU hotplug (older Linux distros, Windows 11 at certain install stages). Reboot the guest.
- Resize in larger steps; some guests debounce hotplug events.
- Workaround: set the target resolution once in the guest's display settings; Lumina will respect it on next boot.

### No audio from the guest

`SoundConfig` is opt-in; the wizard enables it for all desktop guests in v0.7.0 but the guest must install the appropriate virtio-sound driver:

- **Linux:** `virtio-sound` module — Ubuntu 24.04 has it; Debian netinst may not. `modprobe virtio-sound` or build with `CONFIG_SND_VIRTIO=y`.
- **Windows 11 ARM:** virtio-sound driver comes with the v0.7.0 bundle; check Device Manager for yellow-bang devices.
- **macOS:** uses the built-in driver; no action needed.

## Performance

### Library launches feel slow

First launch after a Lumina update is a cold dyld; expect ~1.2s. Subsequent launches are ~540ms with warm caches. If warm launches are consistently slow:

```bash
# Shut down cleanly and purge dyld cache state
pkill Lumina
sudo update_dyld_shared_cache -force   # ~30s
```

### Sparkline lags or stutters on many cards

**v0.7.1**: `VMLiveStats` is now owned by `AppModel` via `liveStats(for:)`, keyed by `bundle.manifest.id`. Grid and list views of the same bundle share one timer regardless of how many times the layout swaps. A 30-card library runs one timer per bundle total (not per view). Tests: `liveStatsAreCachedByBundleID`. If you still see lag on post-v0.7.1 builds, file an issue with CPU sample output.

## Boot reliability (shipped in v0.7.1)

Five hardening changes shipped in v0.7.1. They change the troubleshooting surface for "installer shows DHCP failed", "cancel mid-boot then retry failed", "framebuffer blank during boot", and "Windows cannot find media" bugs.

### Kali / Debian installer: "Network autoconfiguration failed — DHCP server may be slow"

**Symptom.** Fresh Kali or Debian ARM64 installer reaches the `netcfg` step and displays "Network autoconfiguration failed. Your network is probably not using the DHCP protocol. Alternatively, the DHCP server may be slow or some network hardware is not working properly."

**Root cause (two interacting issues).**

1. **Random MAC per boot (pre-v0.7.1).** Every `VZVirtualMachine` was created with a fresh random locally-administered MAC. vmnet's `bootpd` tracked each boot as a new client and issued a fresh DHCP lease. The Debian installer's `netcfg` probes DHCP once with a short timeout — if the lease hasn't been fully recorded host-side by then, netcfg bails.
2. **First-boot carrier race.** On a true first boot of any bundle, vmnet takes ~20–50 ms to bring the bridge up after `vm.start` returns. `netcfg` may probe before carrier-up on the first attempt.

**Fix shipped in v0.7.1.** Every `.luminaVM` bundle now persists a stable `macAddress` in `manifest.json` (see [LuminaVM Bundle Format](LuminaVM-Bundle-Format)). Pre-v0.7.1 bundles are lazily backfilled on first boot via `VMBundle.ensureMACAddress()`. Subsequent reboots present the same L2 identity, vmnet keeps the lease hot, and the guest's IP is stable across reboots.

**First-install workaround for the carrier race** (unchanged, still applies). The race is a Debian-installer timing issue, not a Lumina issue. In the failure screen:

- Pick **"Retry network autoconfiguration"** from the installer menu. This works the majority of the time.
- Or hit **Ctrl-Alt-F2** to drop to a shell:

  ```
  ip link                                    # find the virtio-net interface name
  ip link set <iface> up
  dhclient -v <iface>
  exit
  ```

  Then return to the installer (Ctrl-Alt-F1) and re-run network config.

If retrying does nothing *and* the shell output shows `no carrier`, the issue is likely a vmnet-level host problem:

```bash
# On the host:
sudo log stream --predicate 'process == "bootpd"' --info
```

No DISCOVER → the packet isn't reaching vmnet's DHCP server. Check `sudo pfctl -sn | grep nat`.

### "I cancelled the VM mid-boot and now retry fails with VZErrorDomain Code 2"

**Pre-v0.7.1 symptom.** Clicking Stop during EFI firmware init, GRUB, or kernel boot left VZ holding an exclusive `flock()` on `disk.img` / `efi.vars`. The next boot attempt failed with `VZErrorDomain Code 2 — invalid storage device attachment`.

**Fix shipped in v0.7.1.** `VM.boot()` now uses `withTaskCancellationHandler` around `vm.start(…)`. An outer Task cancel (Stop button, window close, session shutdown) calls `vm.stop(…)` on the executor queue, which resumes the start continuation, funnels through a single `catch` that calls `shutdownVM()` to release all locks, and throws `LuminaError.bootFailed(underlying: VMError.cancelled)`. The desktop session transitions to `.stopped`, the re-entry guard allows an immediate retry, and the next boot starts cold.

If you still see Code 2 on post-v0.7.1 builds, one of the causes at the top of this page (stale pending-iso, missing primary disk, missing EFI variable store) applies — it's a real configuration problem, not a leaked lock.

### Windows 11 ARM installer: "Windows cannot find the media"

**Pre-v0.7.1 symptom.** The Windows 11 installer booted but could not locate installation media even though the ISO was attached.

**Root cause.** Windows setup is picky about media type and refuses to install from a device that advertises itself as a regular disk (`VZVirtioBlockDeviceConfiguration`). Linux installers accept this, so the previous default worked for Ubuntu / Kali / Fedora / Debian but failed on Windows.

**Fix shipped in v0.7.1.** `EFIBootConfig.preferUSBCDROM` (default `true` for `osFamily == .windows`) attaches the installer ISO via `VZUSBMassStorageDeviceConfiguration` on macOS 13+. Windows setup now sees a genuine removable drive and installs cleanly.

### Ubuntu / Fedora install takes >30 minutes on my M-series

Install-time I/O on APFS was slower than necessary because every guest flush issued a barrier-fsync. v0.7.1 introduces `EFIBootConfig.installPhase` (`true` automatically while `manifest.lastBootedAt == nil`) which uses `.fsync` synchronization on macOS 13+. On Debian partman the install time roughly halves. Post-install the disk returns to `.full` sync for real crash safety.

### Pre-start delegate install

A separate v0.7.1 reliability change that doesn't manifest as a specific error but affects every guest OS: the `VZVirtualMachineDelegate` is now attached **before** `vm.start(…)` in `VM.boot()` via `VM.setDelegate(_:)`. Any guest crash during the 300–500 ms kernel→init window (kernel panic, dracut timeout, missing hardware model, Windows TPM refusal) now fires `didStopWithError` into a live observer and the desktop session transitions to `.crashed(reason:)` instead of silently hanging at `.running`. If a VM card shows RUNNING but the framebuffer is frozen, that's the pre-v0.7.1 bug — it should not happen on a post-v0.7.1 build.

### Framebuffer is blank — "VZ handshake in progress"

**Pre-v0.7.1 symptom.** The running-VM window opens on a plain "CONNECTING TO DISPLAY… VZ handshake in progress" panel. EFI firmware init, bootloader, and the first 300–500 ms of kernel boot all run before the virtio-GPU driver claims the framebuffer. With no output at all, users couldn't tell the difference between "booting normally, wait a moment" and "silently panicked, reboot."

**Fix shipped in v0.7.1.** `VM.serialTail(lines:)` + a ~4 Hz `LuminaDesktopSession` mirror Task feed `serialDigest`, which `RunningVMView` renders as a bottom-docked **SERIAL (tail)** strip during `.booting`. Content is ANSI-CSI-stripped, selectable, scroll-bounded to 120pt so the brand mark stays visible. On `.crashed` the strip expands to show the last 24 lines inline with the crash reason — usually the `dracut` or `systemd` line that preceded the panic.

### Agent Images sidebar — how do I add one?

New in v0.7.1: Desktop's sidebar has an **AGENT → Agent Images** section surfacing `~/.lumina/images/*`. These are built via the CLI — the Desktop doesn't currently ship an "image builder UI":

```bash
lumina images create mypy --from default --run "apk add python3"
```

The sidebar then shows `mypy` alongside `default`, `minimal`, etc. Row actions:

- **Copy `run`** — copies `lumina run --image <name> 'uname -a'` to clipboard
- **Open in Terminal** — spawns Terminal.app (via `osascript`) with `lumina session start --image <name>` pre-filled. You get a persistent session SID in the terminal; `exec` / `cp` / `stop` from there.
- **Remove** — calls `ImageStore.clean()`. Baseline images (`default`, `default-legacy`, `default-baked-*`) are hidden behind a "BASELINE" badge and the Remove button — delete them via `lumina images remove` if you really want to.

**Why not boot an agent image from Desktop directly?** Agent VMs are headless (no framebuffer, vsock + `lumina-agent` only). The Desktop window needs a graphics device. A hybrid "agent VM in a terminal view inside Desktop" is on the v0.7.2+ wishlist — for now the Open in Terminal action is the path.

## Recovery cheat-sheet

```bash
# Close all Lumina windows (bundles are safe)
pkill -x Lumina

# List desktop bundles
lumina desktop ls --json | jq

# Remove a stuck bundle (files are yours)
rm -rf ~/.lumina/desktop-vms/<uuid>

# Nuke the whole library (drastic — keeps agent-path state)
rm -rf ~/.lumina/desktop-vms/

# Rebuild + reinstall the app
bash scripts/build-app.sh --install
```

For agent-runtime issues (disposable `run`, sessions, PTY, port forwards), see [Debugging](Debugging).
