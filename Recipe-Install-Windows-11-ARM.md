# Recipe — Install Windows 11 on ARM

Windows 11 on an Apple Silicon Mac, via Lumina.

## What Lumina can do

- Boot the Windows 11 ARM retail ISO through `VZEFIBootLoader` + `VZEFIVariableStore`
- Serve keyboard + mouse via USB HID, virtio-GPU for graphics, virtio sound for audio
- Reboot cleanly into the installed system after setup
- Apply a compile-time scancode remap table for known-broken keys (backslash, F-row) once M6's runtime input layer wires it in

## What Lumina can't

- **Cannot emulate x86** — Virtualization.framework doesn't. Windows 11 **must** be the ARM64 (AArch64) build.
- **Cannot provide a license** — activation requires your own Microsoft product key or a Microsoft Account.
- **Cannot redistribute the ISO** — Microsoft gates downloads behind a Microsoft Account.

## Prerequisites

- macOS 14+ on Apple Silicon
- Lumina v0.7.0
- A Microsoft Account (free)
- ~64 GB free disk
- Windows 11 retail key or MSA (for post-install activation)

## Get the ISO

Microsoft only serves Windows 11 ARM ISOs through their Software Download page, authenticated to a Microsoft Account.

1. Sign in at https://www.microsoft.com/software-download/windows11arm64
2. Select the edition and language, download the ISO (~5–6 GB)

The Lumina wizard's Windows 11 tile has an **Open in Browser** button that jumps straight there.

## Create the VM

### Via the app

1. ⌘K → `new windows` → Enter. Or File → New VM from OS → Windows 11 on ARM (⌘⇧W).
2. Wizard opens on Variant step with the download-page link + a file picker.
3. Click **Choose File…** → pick the `.iso` you downloaded.
4. Resources step — defaults 8 GB RAM / 4 CPU / 64 GB disk. Windows 11 runs poorly under 4 GB; don't undersize.
5. Review → Create → ▶ BOOT from the card.

### Via the CLI

```bash
lumina desktop create \
    --name "Win 11 ARM" \
    --os-variant windows-11-arm \
    --memory 8GB --cpus 4 --disk-size 64GB \
    --iso ~/Downloads/Win11_ARM_EnglishInternational.iso

lumina desktop boot ~/.lumina/desktop-vms/<uuid>
```

## The install flow

Windows Setup boots like a regular PC:

1. Language / time / keyboard → Next
2. "Install now"
3. Accept the Microsoft license
4. **Custom: install Windows only** — Lumina's primary disk is empty; "Upgrade" isn't applicable
5. Select the unpartitioned space → Next. Setup will partition and install
6. Reboot when prompted. Lumina auto-removes the CD-ROM after first boot
7. Complete OOBE (region, keyboard, username, account)

First boot after OOBE reaches the Windows desktop. Activation happens through Settings → System → Activation.

## Known caveats

- **Backslash / F-row scancodes** — macOS sends some HID codes that Windows 11's inbox driver mishandles. `WindowsInputQuirks.defaultTable` (in `LuminaBootable`) holds the remap, but in v0.7.0 it's reference data; the Desktop app's input layer applies it in v0.7.1. Workaround until then: use the on-screen keyboard for backslash, or set a keyboard-layout remap inside Windows.
- **No Windows-guest clipboard** in v0.7.0 — clipboard/drag-drop targets Linux guests first (M7). Windows guest-additions ship in a later release.
- **No enhanced session / RemoteFX** — plain virtio-GPU. Resolution is set at boot (1920×1080 default) and doesn't auto-resize with the window; Lumina negotiates a resolution change when fullscreen lands in v0.7.1.
- **Activation** — the same key rules apply as bare metal. Genuine Windows keys activate; Insider Preview ISOs need an MSA bound to the Insider program.

## Space + performance

On M3 Pro with 18 GB host RAM, a Windows 11 ARM VM allocating 8 GB runs fluidly for typical workloads. VM RSS overhead is ~25 MB on the Lumina side; the 8 GB guest allocation is VZ-managed and partially copy-on-write (actual host RAM consumed grows as the guest dirties pages).

Cold boot to Windows login screen: roughly 35–50 seconds after install. Tree initialisation in EFI is <1 second; the rest is Windows boot itself, comparable to native Apple-Silicon Windows on Parallels.

Disk image grows sparsely. A clean Windows 11 install + minimal apps tends to consume ~18–20 GB actual. The `lumina desktop ls` DISK column shows allocated bytes (what the host is actually spending) vs capacity.

## Windows ARM compatibility

Most modern Windows applications now have native ARM64 builds:

- Office, Visual Studio, VS Code, Chrome, Edge, Firefox, Photoshop — native ARM64
- Legacy x64 apps — Windows's built-in x64-on-ARM emulation handles most; expect a 30–50% perf tax vs native
- Legacy x86 (32-bit) — also emulated, same tax
- **Games / DRM-heavy software** — quality varies; anti-cheat systems sometimes refuse ARM hosts

## Windows 11 ARM in the Lumina library

The VM card picks up Windows branding automatically via `OSBranding.brand(for: "windows-11-arm", family: .windows)`:

- 4pt blue (`#0078D4`) left stripe
- Gradient body tint in MS blue
- `Windows 11` chip in sans-semibold on an MS-blue capsule
- `macwindow` glyph
- Disk sparkline tinted MS blue

Scroll a library that contains Ubuntu + Kali + Windows + macOS cards and each one reads as its OS at a glance — no card looks like another.
