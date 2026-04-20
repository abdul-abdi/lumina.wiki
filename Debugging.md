# Debugging

What to check when things go wrong, where the logs live, and how to interpret the error envelope.

## The envelope tells you what class of problem

See [Migration 0.5 → 0.6](Migration-0.5-to-0.6) for the formal spec. Quick decode:

| Envelope | Meaning | Where to look |
|----------|---------|---------------|
| `{"error":"timeout","partial_stdout":"..."}` | Command ran but `--timeout` fired | Your command, not Lumina |
| `{"error":"vm_crashed","partial_stdout":"..."}` | Guest kernel or agent died mid-exec | Serial console (below) |
| `{"error":"session_disconnected","partial_stdout":"..."}` | Session IPC dropped | Host-side session process (below) |
| `{"error":"connection_failed"}` | Couldn't reach the VM at all — command never ran | Boot-time error (below) |

## Where the logs are

Lumina keeps per-run ephemeral state under `~/.lumina/runs/<uuid>/` and per-session state under `~/.lumina/sessions/<sid>/`:

```
~/.lumina/
    images/default/              # baked or legacy image
    volumes/<name>/data/          # named volume contents
    runs/<uuid>/                 # COW clone — deleted on clean shutdown
    sessions/<sid>/
        control.sock             # Unix IPC socket
        session.log              # session-serve stderr
        serial.log               # guest kernel + agent stderr via hvc0
```

Orphans (VMs whose host process died without cleanup) get cleaned by `lumina clean`.

## VM crashed (`vm_crashed`)

The most common cause: something in the guest hit a kernel panic or the agent exited unexpectedly.

### Quick diagnosis

```bash
# If it was a session:
cat ~/.lumina/sessions/$SID/serial.log | tail -50

# If it was a disposable run, the serial output is in the envelope's error when formatted:
lumina run "..." 2>&1 | head -50
```

Look for kernel oops messages (`Kernel panic -`, `BUG: kernel NULL pointer dereference`, `Unable to handle kernel paging request`) or agent crashes (Go panic traces).

### Common culprits

| Symptom | Likely cause |
|---------|--------------|
| Kernel panic on boot | Wrong image format / corrupted rootfs |
| `init: no such file` or `/sbin/init not found` | Corrupted baked rootfs — re-pull with `lumina pull --force` |
| Agent connects then drops | Agent binary version mismatch with image kernel |
| OOM during exec | Raise `LUMINA_MEMORY` or `--memory` |
| Virtio-fs EIO during heavy writes | Switch from `--volume` to `--copy` + `--download` (known limitation) |

## Connection failed (`connection_failed`)

The VM didn't come up at all, or the host couldn't connect to the vsock socket.

### Check the image

```bash
ls ~/.lumina/images/default/
# Must have at minimum: vmlinuz + rootfs.img

lumina pull --force   # re-pull if files are missing or stale
```

### Check macOS entitlements

```bash
codesign -d --entitlements - ~/.local/bin/lumina 2>&1 | head -10
```

Must show `com.apple.security.virtualization`. If missing, `make build` or `make install` wasn't run on a binary with access to your signing identity.

### Check for host resource exhaustion

```bash
# Too many VMs up? macOS refuses boot after ~2/3 of RAM in VMs.
lumina ps
```

If you're over the ceiling, `stop` some sessions before starting more.

## Session disconnected (`session_disconnected`)

The session was alive, then the control socket dropped mid-exec. Usually means the session-serve background process died.

```bash
# List sessions
lumina session list          # only shows reachable ones
lumina ps                    # shows unreachable ones too (error:"unreachable")

# Check session-serve logs
cat ~/.lumina/sessions/$SID/session.log

# Force cleanup of a wedged session
lumina session stop $SID
pkill -f "_session-serve --sid $SID"
rm -rf ~/.lumina/sessions/$SID
```

## Timeout (`timeout`)

Your command ran longer than `--timeout`. Raise the timeout or optimize the command. The `partial_stdout` / `partial_stderr` fields capture whatever the guest streamed before the watchdog fired.

```bash
lumina run --timeout 5m "long-build" | jq .
```

## PTY issues

### Terminal wedged after Ctrl-C

Shouldn't happen — `DispatchSourceSignal` handlers restore raw-mode `termios` before they forward the signal. If you see it:

```bash
stty sane
# or
reset
```

And open an issue with your terminal emulator (Terminal.app / Warp / iTerm2 / Ghostty).

### `--pty: requires stdin to be a TTY`

You piped into `lumina exec --pty`. PTY needs a real terminal. Use regular `lumina exec` for piped workloads.

### `PTY session already active`

One PTY per session in v0.6.0. Stop the existing PTY (usually `exit` or Ctrl-D inside it) before starting another.

## Port forwarding issues

See [Recipe — Web dev with --forward § Debugging forward issues](Recipe-Web-Dev-Forward).

## Concurrent-exec contention

On a session, many concurrent execs share one vsock connection. If one exec is emitting a torrent of stdout, others can see small bursts of added latency. Rule of thumb: ≤ 10 concurrent execs per session; for more, use multiple sessions or a pool.

## Enabling verbose logging

Lumina doesn't have a global `-v` flag — the design goal is quiet-on-success. For diagnostics:

```bash
# Serial console from a disposable run on error: surfaced in the error envelope automatically.

# For session-serve (background process):
tail -f ~/.lumina/sessions/$SID/session.log
tail -f ~/.lumina/sessions/$SID/serial.log
```

## Reporting bugs

Please include:

1. `lumina --version`
2. Whether the image is baked or legacy (`ls ~/.lumina/images/default/` — if you see `initrd`, it's legacy)
3. Host details: `sw_vers`, `system_profiler SPHardwareDataType | grep -E 'Model|Memory'`
4. The full envelope output of the failing command (with `2>&1`)
5. Relevant serial log excerpt if it was a `vm_crashed`

File at https://github.com/abdul-abdi/lumina/issues.

## Recovery cheat-sheet

```bash
# Stop everything
for sid in $(lumina session list | jq -r '.[].sid'); do
    lumina session stop "$sid"
done
pkill -f "_session-serve"

# Reap orphaned COW clones
lumina clean

# Re-pull image
lumina pull --force

# Rebuild binary fresh
cd /path/to/lumina-repo && make install

# Smoke test
lumina run "echo hello"
```
