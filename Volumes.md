# Volumes

Named persistent storage mounted into VMs. Data survives across runs, sessions, and disposable VMs.

## CLI

```bash
lumina volume create mydata
lumina volume list
lumina volume inspect mydata
lumina volume remove mydata
```

## Mount at run or session start

```bash
# Disposable run — volume writes persist
lumina run --volume mydata:/data "echo hello > /data/file.txt"
lumina run --volume mydata:/data "cat /data/file.txt"     # → hello

# Session — same syntax, mounted once at boot
SID=$(lumina session start --volume mydata:/data)
lumina exec "$SID" "ls /data"
lumina session stop "$SID"
```

The `path_or_name:guest` syntax disambiguates:

| Left side starts with… | Interpreted as |
|-----------------------|----------------|
| `/` or `.` (e.g. `./src` or `/Users/me/data`) | Host directory mount |
| anything else (e.g. `mydata`) | Named volume lookup |

## Storage layout

Named volumes live at:

```
~/.lumina/volumes/mydata/data/
```

That's a real directory on the host APFS. You can `cd` into it, inspect, back it up, rsync it, whatever. `lumina volume remove` deletes the directory.

## Multiple volumes

```bash
lumina session start \
    --volume data:/data \
    --volume cache:/var/cache \
    --volume logs:/var/log
```

`--volume` is repeatable.

## Host directory mount

For live access to a host path (no volume abstraction):

```bash
lumina run --volume ./src:/mnt/src "cat /mnt/src/README.md"
```

Writes go straight back to `./src` on the host.

### Caveat: heavy-write workloads

Virtio-fs is **reliable for reads and light writes**. For build / compile workloads with many small writes (e.g. `make build` in a large C project), prefer `--copy` before exec and `--download` after:

```bash
lumina run \
    --copy ./project:/code \
    --download /code/build:./build \
    --workdir /code \
    "make"
```

This is captured in the project's own memory as a known gotcha. If you see missing files or partial writes from a mounted build tree, switch to `--copy`/`--download`.

## Volumes vs bind mounts — when to use each

| Use | Right tool |
|-----|------------|
| Persist data across runs **inside Lumina** | Named volume (`mydata:/data`) |
| Share state with a host tool (editor, IDE, agent) | Host directory mount (`./src:/code`) |
| One-shot input files into the VM | `--copy ./file:/tmp/file` |
| One-shot result files out of the VM | `--download /tmp/result:./result` |
| Heavy compile inside the VM | `--copy` in, `--download` out (not `--volume`) |
| State across many sessions | Named volume |

## From Swift

```swift
import Lumina

let store = VolumeStore()
try store.create(name: "mydata")
print(try store.list())                              // ["mydata"]
print(try store.inspect(name: "mydata"))             // VolumeInfo { name, sizeBytes, created }

// Mount at VM boot
let vm = VM(options: VMOptions(
    mounts: [MountPoint(hostPath: store.resolve(name: "mydata")!, guestPath: "/data")]
))
try await vm.boot()
```

Volumes and images are separate concerns — `VolumeStore` at `~/.lumina/volumes/` is for named host directories; `ImageStore` at `~/.lumina/images/` is for image caches. They don't interact.

## What you cannot do (yet)

- Shared read-write between concurrent VMs — two VMs mounting the same volume at once is untested and will likely see ext4/virtio-fs incoherence.
- Volume snapshots / backups — use host-side tools (`tar`, `rsync`) on `~/.lumina/volumes/<name>/data/` directly.
- Volume quotas or size limits — the volume grows as you write to it; bounded only by APFS free space.
