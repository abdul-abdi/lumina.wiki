# Lumina Desktop Troubleshooting

Focused on the v0.7.0 SwiftUI app. For the agent runtime (disposable `run`, sessions, `exec`) see [Debugging](Debugging).

## First launch

### Gatekeeper says "unidentified developer"

Expected in v0.7.0 — the build is ad-hoc signed, not notarized (that lands in v0.7.1).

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

Every visible card spawns a 2-second Timer. With 30+ visible cards scrolling, that's 15 timers/sec firing on the main actor. v0.7.1 plans to collapse these into a single shared timer; for now, scroll to the VMs you care about.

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
