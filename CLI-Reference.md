# CLI Reference

All 11 subcommands, every flag. For the everyday usage snippets see the [README](https://github.com/abdul-abdi/lumina/blob/main/README.md). For the JSON output contract see [Protocol Reference](Protocol-Reference).

## `lumina run` — disposable VM

```bash
lumina run <command>                          # unified JSON when piped, text on TTY
lumina run --image python <command>           # custom image
lumina run --timeout 5m <command>             # command timeout (default 60s)
lumina run -e KEY=VAL <command>               # env var, repeatable
lumina run --copy local:remote <command>      # upload file or directory (auto-detected)
lumina run --download remote:local <command>  # download file or directory (auto-detected on guest)
lumina run --volume path_or_name:guest <cmd>  # mount host dir (./…) or named volume
lumina run --workdir /code <command>          # working directory inside the VM
```

Resources (`--memory`, `--cpus`, `--disk-size`) are **not** flags on `run` — they come from `LUMINA_MEMORY` / `LUMINA_CPUS` / `LUMINA_DISK_SIZE` env vars. Rationale: agents set them once in the shell env, every invocation inherits.

## `lumina exec` — run in an existing session

```bash
lumina exec <sid> <command>                   # unified JSON when piped
lumina exec <sid> --pty <command>             # allocate a PTY (REPLs / TUIs / shells)
lumina exec <sid> --timeout 5m <command>
lumina exec <sid> -e KEY=VAL <command>
lumina exec <sid> --workdir /code <command>
```

`<sid>` accepts either a bare UUID or a JSON `{"sid":"…"}` object — pipe `session start` straight in without `jq`.

## `lumina cp` — session file transfer

```bash
lumina cp ./local.txt <sid>:/remote.txt       # upload
lumina cp <sid>:/remote.txt ./local.txt       # download
```

Direction is inferred from the `<sid>:` prefix position. Works on files or directories; recurses transparently.

## `lumina session`

```bash
lumina session start                          # defaults
lumina session start --image python
lumina session start --memory 4GB --cpus 4
lumina session start --disk-size 8GB          # larger rootfs
lumina session start --volume data:/mnt       # mount at boot, repeatable
lumina session start --forward 3000:3000      # host:guest TCP, repeatable, loopback-only
lumina session start --ttl 30m                # v0.7.1: auto-shut-down after 30m idle
lumina session list                           # JSON array
lumina session stop <sid>                     # also releases forwarded ports
```

`--memory`, `--cpus`, `--disk-size`, and `--forward` override their env-var equivalents (but a host-side forward has no env var — flag only).

**`--ttl` (v0.7.1)** — idle-watchdog Task closes the listening socket when there has been no client activity AND zero active execs for the TTL. Parses `5s` / `3m` / `2h`. `0` (default) disables the watchdog; sessions live until `session stop`. A session with a live `exec` or `pty_exec` is never terminated mid-work — `activeExecCount` gates the shutdown. Exists to stop orphan `_session-serve` processes accumulating when callers crash or forget `session stop`; a 7-hour orphan was observed during stress testing pre-fix.

## `lumina ps` — live session inventory

```bash
lumina ps
# [{"sid": "...", "image": "default", "uptime_seconds": 42.6, "active_execs": 1}]
```

Iterates `~/.lumina/sessions/*/control.sock` and sends `SessionRequest.status` to each. Sessions that have become unresponsive surface with an `error: "unreachable"` field so they're visible for cleanup via `lumina session stop`.

## `lumina images`

```bash
lumina images list
lumina images create NAME --from BASE --run CMD          # build
lumina images create NAME --run CMD1 --run CMD2          # multi-step, abort on failure
lumina images create NAME --from default --run "apt install gcc" --rosetta   # x86_64
lumina images create NAME --timeout 10m --run CMD        # build timeout
lumina images inspect NAME
lumina images remove NAME                                # checks reverse-deps
```

Rosetta support is **image-level** — stored in `ImageMeta`, auto-detected at boot. You don't pass a `--rosetta` flag to `run`; bake it into the image once.

See [Custom Images](Custom-Images) for deeper patterns.

## `lumina volume`

```bash
lumina volume create NAME
lumina volume list
lumina volume inspect NAME
lumina volume remove NAME
```

Named persistent storage, mounted via virtio-fs at `~/.lumina/volumes/<name>/data/`. See [Volumes](Volumes).

## `lumina pool`

```bash
lumina pool run --size 4 "cmd"                # boot 4 VMs, run once each
lumina pool run --size 4 --count 20 "cmd"     # 4 VMs, 20 total invocations
lumina pool run --size 4 --concurrency 2 "cmd"
lumina pool run --size 4 --image python "cmd"
lumina pool run --size 4 --memory 2GB "cmd"
lumina pool run --size 4 -e KEY=VAL "cmd"
```

Pre-warms a set of VMs and runs commands across them concurrently. See [Recipe — Pre-warmed CI pool](Recipe-CI-Pool).

## `lumina pull`, `lumina clean`, `lumina network`

```bash
lumina pull                                   # download default image from GitHub Releases
lumina pull --force                           # re-download
lumina clean                                  # remove orphaned COW clones
lumina network run manifest.json              # multi-VM private network; see Multi-VM Networking
```

## Environment variables

| Variable | Controls | Default |
|----------|----------|---------|
| `LUMINA_MEMORY` | VM memory | `1GB` |
| `LUMINA_CPUS` | CPU cores | `2` |
| `LUMINA_TIMEOUT` | Command timeout | `60s` |
| `LUMINA_DISK_SIZE` | Rootfs size | image default |
| `LUMINA_FORMAT` | `json` / `text` | auto (JSON piped, text TTY) |
| `LUMINA_STREAM` | `0` / `1`, text mode only | auto (stream TTY, buffer piped) |
| `LUMINA_OUTPUT` | `ndjson` for legacy streaming | unset — unified envelope |

**Priority:** `session start` flags > env var > built-in default.

## Auto-detection

| Feature | How it works |
|---------|-------------|
| **Output format** | JSON when piped, text on TTY |
| **Text streaming** | Streams on TTY, buffers when piped |
| **JSON envelope** | Unified envelope by default; `LUMINA_OUTPUT=ndjson` for legacy per-chunk |
| **`--copy` file vs dir** | Stats the local path |
| **`--download` file vs dir** | Execs `test -d` on the guest before transfer |
| **`--volume` mount vs named** | Leading `/` or `.` → host mount; otherwise → named volume |
| **Rosetta** | Read from image metadata at boot |
| **Network** | Always configured, `network_ready` awaited before exec |
| **Image pull** | Auto-pulls default image on first `run` |
| **Session ID parsing** | Accepts `{"sid":"UUID"}` JSON or bare UUID |

---

## `lumina desktop` (v0.7.0) — full-OS guests

Parallel subcommand tree for booting Linux desktop ISOs, Windows 11 ARM, and macOS guests. Bundles live at `~/.lumina/desktop-vms/<uuid>/` and are shared with the Lumina Desktop app (FSEvents watcher picks up CLI changes in ~80ms).

### `lumina desktop create`

```bash
lumina desktop create \
    [--root <path>] \
    --name <name> \
    --os-variant <id> \
    --memory <e.g. 4GB> \
    --cpus <N> \
    --disk-size <e.g. 32GB> \
    [--iso <path>] \
    [--force] \
    [--no-verify-iso] \
    [--network nat|bridged] \
    [--bridge-interface <iface>] \
    [--json]
```

Creates a `.luminaVM` bundle: `manifest.json` + sparse `disk.img` allocated via `ftruncate` + an optional `pending-iso.path` sidecar pointing at the installer ISO for first boot. `--root` defaults to `~/.lumina/desktop-vms/<uuid>/`.

`--force` skips the ARM64 architecture pre-flight that `ISOInspector.detectArchitecture` runs on `--iso`. Pre-flight rejects x86_64 and RISC-V ISOs with exit code 2 by default.

**`--no-verify-iso` (v0.7.1)** — When the `--iso` filename matches the tail of a `DesktopOSCatalog` URL (e.g. `ubuntu-24.04.3-live-server-arm64.iso`), `desktop create` now streams 4 MB chunks through `CryptoKit.SHA256` and refuses mismatch (exit 2). BYO ISOs with no catalog match are silently skipped. `--no-verify-iso` opts out — useful for locally-rebuilt ISOs that reuse a catalog filename legitimately. See [ISO Integrity](ISO-Integrity#cli-parity-v071).

**`--network` (v0.7.1)** — `nat` (default) uses vmnet NAT via `VZNATNetworkDeviceAttachment`. `bridged` uses `VZBridgedNetworkDeviceAttachment` — delegates DHCP to the user's real router and sidesteps vmnet's `bootpd` DISCOVER race entirely. Requires a Developer-ID-signed build with `com.apple.vm.networking`; ad-hoc builds reject the config at boot. `--bridge-interface en0` (optional) pins the bridge to a specific host NIC.

Valid `--os-variant` IDs: `ubuntu-24.04`, `kali-rolling`, `fedora-42`, `debian-12`, `alpine-virt`, `windows-11-arm`, `macos-latest`.

### `lumina desktop boot`

```bash
lumina desktop boot <bundle-path> \
    [--headless] \
    [--serial <file>] \
    [--timeout <seconds>] \
    [--rosetta]
```

Loads the bundle, constructs `VMOptions.bootable = .efi(EFIBootConfig(...))`, starts the VM. Graphics enabled by default; `--headless` omits them for diagnostic serial-only boots. `--serial <file>` captures the guest serial console. `--timeout 0` (default) runs indefinitely; any positive value auto-shuts after that many seconds. `--rosetta` mounts `VZLinuxRosettaDirectoryShare` as `/run/lumina-rosetta` in Linux guests — lets the guest execute x86_64 user binaries.

The bundle's `pending-iso.path` sidecar is consumed on first boot and auto-cleaned if the referenced file no longer exists (stale-temp-ISO resilience).

### `lumina desktop ls`

```bash
lumina desktop ls [--json]
```

Enumerates `~/.lumina/desktop-vms/`. Human-readable table on TTY, JSON when piped. Empty library prints `No desktop VMs found in ...`.

JSON payload per entry:

```json
{
  "id": "<uuid>",
  "name": "Ubuntu Dev",
  "osFamily": "linux",
  "osVariant": "ubuntu-24.04",
  "memoryBytes": 4294967296,
  "cpuCount": 2,
  "diskBytes": 34359738368,
  "createdAt": "2026-04-20T...Z",
  "lastBootedAt": "2026-04-20T...Z" | null,
  "schemaVersion": 1
}
```

### `lumina desktop install-macos`

```bash
lumina desktop install-macos <bundle-path> \
    --ipsw <path> \
    [--memory <e.g. 8GB>] \
    [--cpus <N>]
```

Takes a bundle created with `--os-variant macos-latest`, runs `VZMacOSInstaller.install` against the IPSW, prints progress every 5%. Resolves the hardware model from the IPSW's `mostFeaturefulSupportedConfiguration`, generates a fresh `VZMacMachineIdentifier`, persists both as sidecars so subsequent boots use the same identity. Takes 30+ minutes.

### Compatibility

- All `lumina desktop` commands require macOS 14+ on Apple Silicon (same as the rest of Lumina).
- `install-macos` additionally requires an IPSW corresponding to macOS 12+ (Apple's licensing floor for VM guests).
- x86 ISOs rejected by `desktop create` unless `--force`.
