# Building from Source

Most contributors only need `make install`. This page covers the deeper builds: guest agent, custom kernel, baked VM image.

## Swift CLI + library

```bash
make build       # debug + codesign (entitlements required for VZ)
make test        # 193 unit + 36 integration tests
make release     # optimized + codesign
make install     # release build → ~/.local/bin/lumina
make run ARGS="echo hello"
make clean
```

`swift build` alone produces an unsigned binary that can't talk to Virtualization.framework. `make build` adds the codesign step with `lumina.entitlements`:

```bash
codesign --entitlements lumina.entitlements --force -s - .build/.../lumina
```

If you need a system-wide install:

```bash
sudo make install PREFIX=/usr/local
```

## Guest agent (cross-compiled Go → linux/arm64)

```bash
cd Guest/lumina-agent
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -ldflags="-s -w" -o lumina-agent
```

The agent is a statically linked Go binary that runs as PID 1 (baked image) or early in init (legacy image). Source is a single `main.go` plus vendored stdlib.

Used by:

- `Guest/build-image.sh` (includes it in the rootfs for baked images, or next to the image for legacy).
- Runtime (legacy path): `InitrdPatcher` injects it into the initrd at VM boot.

## VM image (legacy — works on macOS)

```bash
# Prereq: e2fsprogs for ext4 tools
brew install e2fsprogs

cd Guest
bash build-image.sh
```

Produces `~/.lumina/images/default/` with:

- `vmlinuz` — Alpine 3.20 virt kernel
- `initrd` — Alpine initramfs
- `rootfs.img` — ext4 Alpine minirootfs
- `lumina-agent` — guest agent binary
- `modules/` — kernel modules loaded during init

Cold boot on this image: ~570ms.

## VM image (baked — needs Linux arm64)

Baked images use a custom kernel with `CONFIG_MODULES=n` and all drivers built-in — no initrd, no module loading, agent pre-installed in the rootfs. Cold boot drops to ~200–300ms.

Kernel build happens on Linux ARM (CI uses `ubuntu-24.04-arm`):

```bash
# On a Linux arm64 host:
bash Guest/build-kernel.sh /tmp/lumina-kernel/vmlinuz

LUMINA_KERNEL=/tmp/lumina-kernel/vmlinuz bash Guest/build-image.sh
```

The kernel build takes ~5 min on CI runners. Locally you can use Docker or a Linux arm64 VM.

**Release workflow (`.github/workflows/release.yml`)** automates the baked-image build on every `lumina-v*` tag push.

## Running the full test matrix

```bash
# Unit tests (fast — ~15s)
swift test

# Integration tests (require codesigned test binary + LUMINA_INTEGRATION_TESTS=1)
swift build --build-tests
codesign --entitlements lumina.entitlements --force -s - \
    "$(swift build --build-tests --show-bin-path)/LuminaPackageTests.xctest"
LUMINA_INTEGRATION_TESTS=1 swift test

# E2E CLI tests (require a built image)
make test-integration
# or: bash tests/e2e.sh /path/to/lumina-binary

# Stress suite (not in CI — ~12 min)
bash tests/stress.sh
```

## Release workflow

`.github/workflows/release.yml` triggers on any tag matching `lumina-v*`:

1. **build-cli** (macos-15) — `swift build -c release`, codesign, `swift test`, upload binary.
2. **build-image** (ubuntu-24.04-arm) — guest agent + custom kernel + baked image, upload tarball.
3. **publish** (ubuntu-latest) — generate notes from `git log`, compute SHA-256s, create the GitHub Release.

Notes are categorized by conventional-commit prefix:

| Prefix | Bucket |
|--------|--------|
| `feat:` | Features |
| `fix:` | Bug Fixes |
| `perf:` | Performance |
| `chore:` / `ci:` / `docs:` / `test:` / `refactor:` | Maintenance |
| anything else | Other |

The release title is derived from the first `feat:` commit in the range. Override by pushing a hand-written note file before tagging if needed.

## Sign your own builds (optional)

The ad-hoc `-s -` signature is enough for local use. For distribution-signed binaries:

```bash
codesign --entitlements lumina.entitlements --force \
    -s "Developer ID Application: Your Name (TEAMID)" \
    .build/arm64-apple-macosx/release/lumina

# Then notarize (xcnotary, notarytool, etc.)
```

This is optional — the release workflow publishes an ad-hoc signed binary that runs everywhere macOS allows user-signed code.

## Contribution notes

- **No external Swift deps** beyond `swift-argument-parser` (CLI target only). Don't add dependencies to the library target.
- **All public types must be `Sendable`.**
- **All VZ calls happen on the VM actor's dedicated executor** — never call `VZVirtualMachine` methods from outside the actor.
- Respect the dispatcher pattern in `CommandRunner` — don't share state between `exec` and `pty_exec` maps.

See `CLAUDE.md` at the repo root for the architecture invariants agents are expected to follow.
