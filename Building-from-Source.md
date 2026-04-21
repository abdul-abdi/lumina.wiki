# Building from Source

Most contributors only need `make install`. This page covers the deeper builds: guest agent, custom kernel, baked VM image.

## Swift CLI + library

```bash
make build       # debug + codesign (entitlements required for VZ)
make test        # 289 unit + 36 integration tests (v0.7.0)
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

---

## Build Lumina Desktop.app (v0.7.0)

Two paths — pick one.

### Option A: SPM only, no Xcode needed (recommended)

```bash
bash scripts/build-app.sh --install
```

What the script does:

1. `swift build -c release --product LuminaDesktopApp`
2. Copies the binary into `.build/Lumina.app/Contents/MacOS/Lumina`
3. Writes `Info.plist` (CFBundleExecutable, `.luminaVM` UTI, ARM64 minimum macOS 14)
4. Copies the generated `scripts/AppIcon.icns` into `Contents/Resources/` and sets `CFBundleIconFile`
5. `codesign --force --sign - --entitlements … --options runtime`
6. Installs to `/Applications/Lumina.app` and opens it

Environment variables:

- `LUMINA_BUILD_CONFIG=debug` — build debug instead of release (faster, larger)
- `LUMINA_SIGN_IDENTITY="Developer ID Application: Your Name (XXXXXXX)"` — codesign with a real identity instead of ad-hoc (required for notarization)

Regenerate the `.icns` after editing `scripts/generate-icon.swift`:

```bash
swift scripts/generate-icon.swift
```

### Option B: Xcode project via xcodegen

```bash
brew install xcodegen
cd Apps/LuminaDesktop
xcodegen generate                # reads project.yml, writes LuminaDesktop.xcodeproj
xcodebuild -scheme LuminaDesktop -configuration Release build
```

The `.xcodeproj` is gitignored — `project.yml` is the source of truth. Contributors who prefer Xcode's editor/debugger use this path; SPM is still the primary build system.

## Smoke-test the EFI pipeline

```bash
make test-desktop
```

Downloads a small Alpine ARM64 ISO into `~/.lumina/cache/` on first run (trust-on-first-use checksum pinning), boots it through `VZEFIBootLoader` for 20 seconds, asserts `vm.boot()` succeeded + EFI variable store materialised + VM stayed alive. Expected runtime: ~45s including first-time ISO download.

## Notarization (for v0.7.1+)

Once Apple Developer Program access is configured:

```bash
export LUMINA_SIGN_IDENTITY="Developer ID Application: Your Name (TEAM_ID)"
bash scripts/build-app.sh

# Then notarize:
ditto -c -k --keepParent .build/Lumina.app /tmp/Lumina.zip
xcrun notarytool submit /tmp/Lumina.zip \
    --apple-id you@example.com \
    --team-id TEAM_ID \
    --password @keychain:NOTARYTOOL_PASSWORD \
    --wait
xcrun stapler staple .build/Lumina.app
```

Finally build a DMG with `create-dmg` or `hdiutil`. v0.7.0 ships ad-hoc only; v0.7.1 adds the notarized distribution script.

## Release workflow (CI)

A tag push (`git tag lumina-v0.7.0 && git push --tags`) triggers `.github/workflows/ci.yml`'s release job on a `macos-15` runner. Current release artifacts:

- `lumina-cli-0.7.0-darwin-arm64.tar.gz` — the CLI binary + default agent image
- `lumina-image-default.tar.gz` — the baked agent-path VM image
- (v0.7.1+) `Lumina-Desktop-0.7.0.dmg` — notarized `.app` bundle

Ad-hoc `.app` tarball already ships as a release attachment; the DMG awaits notarization infra.
