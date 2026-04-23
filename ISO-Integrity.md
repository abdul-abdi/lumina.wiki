# ISO Integrity

v0.7.0 ships fail-closed SHA-256 verification for catalog-picked ISOs in the app wizard. This page is the user-facing and contributor-facing reference for what verifies, what doesn't, how digests stay current, and what the guarantee actually covers.

## What verifies, what doesn't

| Path | Arch pre-flight | SHA-256 verify | Notes |
|---|---|---|---|
| App wizard → catalog tile (Ubuntu / Kali / Fedora / Debian) | ✓ | ✓ | Streams picked file through `CryptoKit.SHA256`, compares against `DesktopOSCatalog[...].sha256`, refuses mismatch. |
| App wizard → BYO tile (any file) | ✓ | — | No catalog digest to compare. User is responsible. |
| App wizard → Windows 11 tile | ✓ | — | Microsoft doesn't publish per-build SHA-256 on their download page. |
| App wizard → macOS tile (IPSW) | ✓ | — (Apple does) | `VZMacOSRestoreImage.load` validates Apple's signature at restore time. |
| `lumina desktop create --iso` | ✓ | — | CLI parity lands in v0.7.1. |
| `Guest/build-image.sh` (contributor path) | n/a | n/a | Builds images from source — the rootfs is what you made. |

## Where the digests live

`Sources/LuminaBootable/DesktopOSCatalog.swift` holds the catalog — URLs plus SHA-256 digests verified against each vendor's signed SHA256SUMS file on the catalog's `Verified` date (in the file header comment).

```swift
DesktopOSEntry(
    id: "ubuntu-24.04",
    displayName: "Ubuntu 24.04 LTS (Server, ARM64)",
    family: .linux,
    isoURL: URL(string: "https://cdimage.ubuntu.com/releases/noble/release/ubuntu-24.04.3-live-server-arm64.iso")!,
    sha256: "2ee2163c9b901ff5926400e80759088ff3b879982a3956c02100495b489fd555",
    // ...
)
```

Four entries as of v0.7.0: Ubuntu 24.04.3, Kali 2026.1, Fedora 42, Debian 12.12.

## The verification flow

Source: `Sources/LuminaDesktopKit/ISOVerifier.swift` + `NewVMWizard.createAndDismiss`.

1. User clicks **Create VM** at the Review step.
2. If the selected tile is `.catalogISO(entry)` and `byoFile != nil`, enter verification.
3. `isVerifying = true` is set; a "Verifying ISO against published SHA-256…" row appears under the review pane.
4. `Task.detached(priority: .userInitiated)` opens the file for reading and streams 4 MB chunks through `SHA256`.
5. Case-insensitive hex comparison against `entry.sha256`.
6. On `.match` → `performCreate(tile:)` runs, bundle is written, wizard dismisses.
7. On `.mismatch(actual)` → `model.pendingError` shows expected + actual digests and a "re-download from the vendor's canonical URL" hint. No bundle is created.
8. On `.ioError(message)` → error dialog; user re-picks.

Typical timings on M3 Pro:

| ISO size | Streaming hash time |
|---|---|
| 500 MB (Debian netinst) | ~1.0 s |
| 2.2 GB (Fedora Workstation) | ~4 s |
| 2.8 GB (Ubuntu Server) | ~5 s |
| 4.2 GB (Kali installer) | ~8 s |

## What the check catches

- **Corrupted or partial downloads** (browser abort, disk-full mid-write)
- **Wrong mirror** — the digest is per-file, not per-vendor, so an unofficial rebuild served under the same URL fails verification
- **Captive-portal interception** that substitutes an HTML page or a sentinel file
- **Stale cached file** — if you kept last quarter's ISO and the catalog moved to a new point release, the digest won't match

## What the check doesn't catch

- **A compromised vendor** — if Canonical's key-distribution infrastructure is owned, Canonical's signed SHA256SUMS is itself suspect. Lumina's catalog snapshot is as good as upstream's, not better.
- **A compromised Lumina catalog** — if someone lands a PR that changes both URL and digest to a malicious file, the verification passes. Mitigation: review catalog-changing PRs explicitly; the `drift.yml` weekly cron detects drift but not malice.
- **BYO ISOs** — no baked digest to compare against. User is trusting their own download pipeline.
- **Runtime compromise** — verification runs once, before VM creation. Anything the VM does post-boot is guest behavior.

See [Security & Signing](Security-and-Signing) for the broader host-guest threat model.

## Keeping the catalog current

Two mechanisms defend against digest drift:

### Ship-gate test

`Tests/LuminaBootableTests/DesktopOSCatalogTests.swift#allEntriesHaveRealChecksums` refuses any build that carries `DesktopOSCatalog.placeholderSHA256` (64 zeros). A contributor copy-pasting a new entry without filling in the real digest breaks CI immediately.

### `drift.yml` weekly cron

`.github/workflows/drift.yml` HEADs each catalog URL every Tuesday. If the vendor returns 404 / 410 / 301, the workflow opens an issue with the drifted URL so a maintainer can re-verify and push a catalog update. This is a reachability check, not a content check — a vendor that silently serves a different file under the same URL won't trip it. Promoting the workflow to auto-PR with the new filename + re-verified digest is tracked on the v0.7.2 runway (skipped in v0.7.1 to avoid auto-opening broken PRs on silent vendor edits).

## Updating a catalog entry (contributor flow)

When Ubuntu pushes 24.04.4, or Kali pushes 2026.2:

```bash
# 1. Fetch the vendor SHA256SUMS
curl -O https://cdimage.ubuntu.com/releases/noble/release/SHA256SUMS

# 2. Verify signature (highly recommended)
gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys D94AA3F0EFE21092
curl -O https://cdimage.ubuntu.com/releases/noble/release/SHA256SUMS.gpg
gpg --verify SHA256SUMS.gpg SHA256SUMS

# 3. Extract the ARM64 server digest
grep 'live-server-arm64' SHA256SUMS

# 4. Update Sources/LuminaBootable/DesktopOSCatalog.swift:
#    - isoURL (new point-release filename)
#    - sha256 (new digest)
#    - Verified date in the file header

# 5. Run the test
swift test --filter DesktopOSCatalogTests

# 6. Open a PR. A human reviewer validates the digest matches the signed SHA256SUMS.
```

Per-vendor GPG keys:

| Vendor | Key ID | Source |
|---|---|---|
| Canonical (Ubuntu) | `D94AA3F0EFE21092` | https://help.ubuntu.com/community/VerifyIsoHowto |
| Kali | `44C6513A8E4FB3D30875F758ED444FF07D8D0BF6` | https://www.kali.org/docs/introduction/download-official-kali-linux-images/ |
| Fedora | Vendor signatures on a per-release basis | https://docs.fedoraproject.org/en-US/quick-docs/verify-fedora-iso/ |
| Debian | varies | https://www.debian.org/CD/verify |

## CLI parity (v0.7.1)

`lumina desktop create --iso <file>` now runs the same SHA-256 stream as the wizard:

```bash
lumina desktop create \
    --name "Ubuntu 24.04" --os-variant ubuntu-24.04 \
    --iso ~/Downloads/ubuntu-24.04.3-live-server-arm64.iso
# → verifying Ubuntu 24.04 LTS (Server, ARM64) SHA-256 (2ee2163c…)
# → ✓ SHA-256 matches
```

Matching is by **filename tail** against `DesktopOSCatalog[].isoURL.lastPathComponent`. A user-renamed ISO bypasses the check (no catalog match to anchor against); a catalog-named ISO that fails verification exits 2 without creating a bundle:

```bash
lumina desktop create --iso ./tampered.iso --os-variant ubuntu-24.04
# → verifying Ubuntu 24.04 LTS (Server, ARM64) SHA-256 (2ee2163c…)
# error: SHA-256 mismatch for ./tampered.iso.
#   expected 2ee2163c9b901ff5926400e80759088ff3b879982a3956c02100495b489fd555
#   actual   3f00deadbeef...
# The file is corrupted, tampered with, or not the catalog version.
# Pass --no-verify-iso to skip (not recommended).
```

Opt out explicitly with `--no-verify-iso` if you have a locally-rebuilt ISO that reuses a catalog filename legitimately. The flag is not needed for BYO distros with unique names — they're silently skipped (no catalog digest to compare against).

BYO / Windows-MSA / Apple IPSW paths remain unverified by the filename-match logic. Apple IPSWs still benefit from `VZMacOSRestoreImage.load` signature validation at restore time.

## Related

- [Security & Signing](Security-and-Signing) — the broader threat model
- [Recipe — Install Ubuntu desktop](Recipe-Install-Ubuntu-Desktop) — practical walkthrough
- [LuminaVM Bundle Format](LuminaVM-Bundle-Format) — what gets created after verification passes
