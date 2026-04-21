# Security & Signing

What Lumina does — and doesn't — to keep your host safe when you boot someone else's OS. Signing, entitlements, ISO integrity, network posture, all in one place.

## Signing: ad-hoc today, notarized in v0.7.1

### CLI (`~/.local/bin/lumina`)

`make build` / `make install` ad-hoc codesign with `-s -` plus the entitlements at `lumina.entitlements`. This is enough to run locally on any Mac; Gatekeeper doesn't block user-signed Unix executables.

```bash
codesign -d --entitlements - ~/.local/bin/lumina | sed -n '/<dict>/,/<\/dict>/p'
```

Entitlements on the CLI:

| Entitlement | Why |
|---|---|
| `com.apple.security.virtualization` | VZ framework access |
| `com.apple.security.hypervisor` | boot VMs via Hypervisor.framework under the hood |
| `com.apple.security.network.client` | guest networking (NAT, port forwards, IPSW download) |

No filesystem / USB / camera / microphone entitlements. VZ manages the guest's device surface through Apple's sandboxed APIs.

### Lumina Desktop.app (`/Applications/Lumina.app`)

`scripts/build-app.sh --install` ad-hoc codesigns the bundle with the same three entitlements plus Hardened Runtime (`--options runtime`). The app is **not notarized** in v0.7.0.

**First-launch Gatekeeper warning** is expected:

> "Lumina.app" cannot be opened because it is from an unidentified developer.

Three ways to open the app:

1. **Right-click → Open → Open.** One-time prompt, macOS remembers your choice.
2. **System Settings → Privacy & Security → "Lumina.app was blocked" → Open Anyway.**
3. **Clear the quarantine bit** if you downloaded a release tarball:

```bash
xattr -cr /Applications/Lumina.app
```

### Upgrading to Developer ID + notarization (v0.7.1)

When an Apple Developer Program account is in place, `scripts/build-app.sh` respects `LUMINA_SIGN_IDENTITY`:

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

v0.7.1 adds DMG packaging and a `.github/workflows/release.yml` notarize step — the infra above is what it scripts.

## ISO integrity

The `DesktopOSCatalog` (Ubuntu / Kali / Fedora / Debian) carries real SHA-256 digests verified against each vendor's signed SHA256SUMS file. The Lumina Desktop **app wizard** streams any user-picked catalog ISO through `CryptoKit.SHA256` and refuses to create the VM on mismatch.

| Path | Arch pre-flight | SHA-256 verify |
|---|---|---|
| App wizard → pick catalog ISO | ✓ (`ISOInspector.detectArchitecture`) | ✓ (against `DesktopOSCatalog[...].sha256`) |
| App wizard → BYO ISO / IPSW | ✓ | — (no catalog digest to check) |
| App wizard → Windows 11 ARM | ✓ | — (Microsoft doesn't publish per-build SHA-256) |
| App wizard → macOS IPSW | ✓ | Apple-signed IPSW; `VZMacOSRestoreImage.load` verifies |
| `lumina desktop create --iso` | ✓ | **— (v0.7.1 roadmap)** |

**What SHA-256 verification protects against:** corrupted/partial downloads, a compromised mirror serving the wrong file, captive-portal interception, a typo'd URL that landed on a look-alike.

**What it does not protect against:** a compromised *vendor* releasing a bad ISO with a matching signed digest — that's a trust-root problem (you're trusting Canonical / Kali / Fedora / Debian's key-distribution infrastructure). Lumina's catalog is a cached snapshot of those upstream digests, re-verified on every release of Lumina itself and monitored weekly by `drift.yml`.

If you care about tight integrity at the CLI today, pre-verify:

```bash
curl -s https://cdimage.ubuntu.com/releases/noble/release/SHA256SUMS \
    | grep 'live-server-arm64' \
    | sha256sum -c --ignore-missing
```

Then pass to `lumina desktop create --iso`.

## Host-guest boundary

### What the guest cannot reach

- **No host filesystem access by default.** The agent runtime guest sees its own rootfs — period. No `/Volumes`, no `~`, no NFS mounts.
- **No daemon socket.** Lumina has no root daemon, no `/var/run/lumina.sock`, no container socket. Every CLI invocation is a child process.
- **No SSH server.** The agent guest has no listening TCP services until you `--forward` one.
- **No arbitrary USB.** VZ exposes virtio-usb virtual devices only. Host webcams, YubiKeys, smartcards are not available to guests.

### Explicit channels in/out

Three, all opt-in:

1. **`lumina cp`** — per-session file transfer, chunked with ACK backpressure. See [Protocol Reference](Protocol-Reference).
2. **`--volume`** — host directory mount or named volume, virtio-fs. **Loopback read-write to the host if you mount host paths** — be deliberate.
3. **`--forward host:guest`** — host TCP listener **bound to `127.0.0.1` only**. You cannot `--forward 0.0.0.0:3000`; this is enforced at the Swift level, not the CLI parser.

### Network posture

- Guest networking is NAT'd through `vmnet`, just like any other VZ VM.
- Outbound is unrestricted (the guest is a full Linux / Windows / macOS).
- No inbound from the public network — the VM's IP is `vmnet`-local.
- Port forwards bind loopback; `0.0.0.0` binding would require code changes plus an explicit API surface, which Lumina does not expose.

### Desktop VMs

Desktop (`.luminaVM`) bundles run the same VZ sandbox. The guest OS has a full graphical login — VZ's own attack surface is what gates escape, same as any other macOS virtualization tool (Parallels, UTM, VirtualBuddy).

## Entitlement summary

For auditors who want the full picture, the shipped entitlements files live at:

- `lumina.entitlements` (CLI) — `Virtualization`, `Hypervisor`, `network.client`
- `Apps/LuminaDesktop/Resources/LuminaDesktop.entitlements` (.app) — same three

No `app-sandbox` on the .app (VZ can't fully run under App Sandbox in v0.7.0). When notarization lands in v0.7.1, Hardened Runtime + notarytool stapling provides the equivalent assurance at the distribution layer.

## Threats this doesn't address

Transparent about limitations:

- **Supply-chain on Lumina itself.** If `github.com/abdul-abdi/lumina` is compromised, your `make install` installs malicious code. Same as any open-source tool — read the diff, pin the tag, build from source.
- **VZ vulnerabilities.** Guest-to-host escape through VZ is an Apple problem; stay on current macOS.
- **User error.** `--volume /:/host_rw` on a desktop Linux VM gives that guest root-ish access to your home dir. Lumina doesn't prevent this; it assumes you know what you mounted.
- **Agent commands you run.** If an AI agent builds a command that does `rm -rf /` inside the guest, that happens. The guest is ephemeral; the guest's rootfs isn't your host. Lumina is the sandbox, not the policy.

See [Debugging](Debugging) for recovery if anything breaks. [Report security issues](https://github.com/abdul-abdi/lumina/security) privately before filing a public issue.
