# Custom Images

Bake packages, tools, or configuration into an image once. Every subsequent boot starts ready.

## Workflow

```bash
# Build — takes ~17s for a small apk install, longer for bigger stacks
lumina images create python --from default --run "apk add --no-cache python3"

# Use — boots in ~300ms, no install wait
lumina run --image python "python3 -c 'import sys; print(sys.version)'"

# List / inspect / remove
lumina images list
lumina images inspect python
lumina images remove python   # fails if anything depends on it
```

## Multi-step builds

```bash
lumina images create godev --from default \
    --run "apk add --no-cache go git make" \
    --run "mkdir -p /root/go/bin && echo 'export PATH=/root/go/bin:\$PATH' >> /root/.profile"
```

Each `--run` is executed sequentially. **Aborts on first non-zero exit** — the staging directory isn't promoted on failure, so you don't get half-baked images.

## Rosetta for x86_64 Linux binaries

```bash
lumina images create x86dev --from default --run "apt install -y gcc" --rosetta
```

`--rosetta` is an **image-level** setting. It's stored in the image's `ImageMeta` and applied automatically at boot. You don't pass anything to `run`:

```bash
lumina run --image x86dev "gcc --version"   # Rosetta kicks in transparently
```

(`--rosetta` without a matching Debian/Ubuntu base doesn't do much — Alpine's default userspace is already aarch64.)

## Build timeout

```bash
lumina images create heavy --from default --timeout 10m \
    --run "apt install -y build-essential"
```

Default build timeout is 60s, which is fine for `apk add`. Bump it when you're compiling.

## Chaining images

```bash
lumina images create python --from default --run "apk add python3"
lumina images create datasci --from python --run "pip install numpy pandas"
```

`datasci` inherits everything from `python`, which inherits from `default`. Remove-with-dependents protection means `lumina images remove python` will complain if `datasci` still exists — remove `datasci` first.

## Storage layout

```
~/.lumina/images/
    default/
        vmlinuz
        rootfs.img
        meta.json          <-- image metadata: base, rosetta, created-at, build commands
    python/
        ...
    datasci/
        ...
```

`meta.json`:

```json
{
  "name": "datasci",
  "base": "python",
  "command": "pip install numpy pandas",
  "rosetta": false,
  "created": "2026-04-20T08:30:00Z"
}
```

## Storage-space tip

Each image is a full rootfs copy. `lumina images list` shows sizes. If you're iterating on images, `lumina images remove` aggressively — COW clones at run-time are cheap, but on-disk images are full copies.

## From Swift

```swift
try await Lumina.createImage(
    name: "python",
    from: "default",
    command: "apk add python3"
)

// Multi-step
try await Lumina.createImage(
    name: "godev",
    from: "default",
    commands: ["apk add go", "apk add git"]
)
```

Implementation note: `createImage` boots a VM from `from:`, runs the commands, `sync`s, detaches the COW clone, and promotes the rootfs into the image store via a staging directory — so a crashing build won't leave a half-baked image on disk. See `Sources/Lumina/Lumina.swift:createImage`.

## What NOT to bake

- **Secrets** (API keys, tokens). Pass them per-invocation via `-e KEY=VAL`, or mount them via a named volume.
- **Large data files** that change often. Use `--copy` / `--download` / `--volume` instead.
- **Credentials from your host env at image-build time** — the image is shared across invocations, and the env exists forever in its filesystem.

## What to bake

- Package installs (`apk add`, `apt install`, `pip install`, `npm install -g`).
- Language toolchains (Go, Rust, Python, Node).
- System configuration that's identical across runs (timezone, locale, `/etc/resolv.conf` if overriding).
- Small static assets that never change.
