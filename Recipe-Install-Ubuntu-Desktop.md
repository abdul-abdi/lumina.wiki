# Recipe — Install Ubuntu desktop in a VM

The fastest "I want a Linux desktop" path on Apple Silicon. ~10 minutes end-to-end including the download.

## Prerequisites

- macOS 14+ on Apple Silicon
- Lumina v0.7.0 installed (CLI or `.app` — either works)
- ~32 GB free disk for a comfortable install
- Ubuntu 24.04 ARM64 Server ISO (~2.8 GB)

## Get the ISO

Official canonical URL (verified 2026-04-20):

```
https://cdimage.ubuntu.com/releases/noble/release/ubuntu-24.04.3-live-server-arm64.iso
```

Download with `curl` — no browser needed:

```bash
curl -fL -o ~/Downloads/ubuntu-arm64.iso \
    https://cdimage.ubuntu.com/releases/noble/release/ubuntu-24.04.3-live-server-arm64.iso
```

Verify against SHA256SUMS (optional but recommended):

```bash
curl -s https://cdimage.ubuntu.com/releases/noble/release/SHA256SUMS \
    | grep 'live-server-arm64' | sha256sum -c --ignore-missing
```

> **If you use the Lumina.app wizard, this check runs automatically.** The
> wizard streams your picked file through SHA-256 and compares against the
> digest in `DesktopOSCatalog`; a mismatch blocks VM creation. The CLI
> path (`lumina desktop create --iso`) doesn't verify yet — scripting
> users should run `shasum -a 256` themselves. See [ISO Integrity](ISO-Integrity).

## Via the app (GUI)

1. Open Lumina → press **⌘K** → type `new ubuntu` → Enter. Or File → New VM from OS → Ubuntu 24.04 LTS.
2. **Variant step**: click **Choose File…** → pick the downloaded ISO.
3. **Resources step**: defaults are 4 GB RAM / 2 CPU / 32 GB disk. The HostChipBar above the sliders shows your free disk; adjust if needed.
4. **Review + Create**. Name defaults to "Ubuntu 24.04".
5. The card appears in the library. Click **▶ BOOT** on the card (or ⌘K → Enter).
6. The per-VM window opens. Ubuntu's graphical installer boots.
7. Walk through the installer: language, keyboard, network (already on), disk partitioning (use entire disk), user credentials.
8. When the installer finishes and prompts to reboot: click RESTART in the toolbar.
9. The pending-iso.path sidecar is auto-cleaned on second boot; the VM boots into the installed system from its own disk.

## Via the CLI

```bash
lumina desktop create \
    --name "Ubuntu Dev" \
    --os-variant ubuntu-24.04 \
    --memory 4GB --cpus 2 --disk-size 32GB \
    --iso ~/Downloads/ubuntu-arm64.iso

# Boot — shows the Ubuntu installer in a window
lumina desktop boot ~/.lumina/desktop-vms/<uuid>
```

Use `lumina desktop ls` (JSON when piped) to find the uuid. The app watches the same directory via FSEvents, so if you have it open the card appears in ~80 ms.

## After install: installing a desktop environment

The canonical ARM64 Ubuntu ISO is the **Server** image. For a graphical desktop inside the guest, after first boot log in on the serial/virtual console and:

```bash
sudo apt update
sudo apt install ubuntu-desktop-minimal -y    # or ubuntu-desktop for the full meta-package
sudo reboot
```

On reboot, GDM will come up and you get a GNOME session in the VM window.

For a headless server (SSH in from the host), leave it as-is. Forward port 22 when booting:

```bash
lumina desktop boot ~/.lumina/desktop-vms/<uuid> --headless
```

Session-style port forwarding for desktop VMs is on the v0.7.1 list.

## Troubleshooting

- **"This ISO isn't for ARM"** — `desktop create` runs an architecture preflight. If you downloaded `amd64` by mistake, grab the `arm64` URL above.
- **Boot hangs at the EFI shell** — the installer ISO didn't mount. Confirm the `--iso` path still exists; the path is stored verbatim in `pending-iso.path` inside the bundle. Stale sidecars are cleaned automatically on the next `vm.boot()`.
- **Installer window is small** — VZ uses 1920×1080 by default. Resize the window; the guest GNOME installer respects virtio-GPU hotplug.
- **Slow install** — expected 5–10 minutes on M3 Pro including package copy. Progress is genuine.

## What Lumina gives you that other tools don't

- **⌘K instead of a menu** — type `ubuntu` from anywhere in the app
- **Live disk-growth sparkline** on the card — you watch the install write, see it stabilize when user-space boots
- **CLI ↔ app coherence** — `lumina desktop ls` from Terminal shows the same VM the app shows
- **Ubuntu-orange branding** — you recognise the VM at a glance in a multi-distro library
