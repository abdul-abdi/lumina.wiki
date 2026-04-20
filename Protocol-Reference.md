# Protocol Reference

Two protocols, both newline-delimited JSON:

- **Guest agent** — vsock port 1024, max 128KB per message
- **Session IPC** — Unix socket at `~/.lumina/sessions/<sid>/control.sock`, max 64KB per message

For host-visible JSON (the unified envelope emitted by `run`/`exec` when piped), see the [Migration 0.5 → 0.6](Migration-0.5-to-0.6) page.

## Guest agent — vsock

The host reads/writes via `CommandRunner`; the guest side is `Guest/lumina-agent/main.go`.

### Lifecycle

```mermaid
sequenceDiagram
    participant H as Host (CommandRunner)
    participant G as Guest (lumina-agent)

    G->>H: {"type":"ready"}
    H->>G: {"type":"configure_network","ip":"...","gateway":"...","dns":"..."}
    G->>H: {"type":"network_ready","ip":"192.168.64.X"}
    loop idle
        G-->>H: {"type":"heartbeat"}    (every 2s)
    end
```

### `exec` (regular command)

All messages carry an `id` to multiplex concurrent commands on one vsock connection.

```json
// host -> guest
{"type":"exec","id":"uuid-a","cmd":"make build","timeout":60,"env":{"K":"V"},"cwd":"/code"}

// host -> guest (optional — pipe data to the running command)
{"type":"stdin","id":"uuid-a","data":"line1\n"}
{"type":"stdin_close","id":"uuid-a"}

// guest -> host (streamed)
{"type":"output","id":"uuid-a","stream":"stdout","data":"compiling…\n"}
{"type":"output","id":"uuid-a","stream":"stderr","data":"warning: …\n"}
{"type":"exit","id":"uuid-a","code":0}
```

Binary output variant: `{"type":"outputBytes","id":"...","stream":"stdout","base64":"..."}`.

### `pty_exec` (interactive — distinct message type, not a flag)

```json
// host -> guest
{"type":"pty_exec","id":"uuid-b","cmd":"python3","timeout":60,"env":{},"cols":120,"rows":40}
{"type":"pty_input","id":"uuid-b","data":"<base64 of raw stdin bytes>"}
{"type":"window_resize","id":"uuid-b","cols":120,"rows":40}

// guest -> host
{"type":"pty_output","id":"uuid-b","data":"<base64 of raw master-fd bytes>"}
{"type":"exit","id":"uuid-b","code":0}
```

Implementation notes:

- `pty_exec` is dispatched by the guest to `executePtyCommand()` in a **separate code path** from `executeCommand()` — two maps, two routes.
- Master-fd reads are chunked at 4KB with a ~5ms drain window. No per-character spam.
- `window_resize` arriving before the PTY is allocated is buffered in a pending map; silently dropped after exit.
- Exit is sent only after the master fd drains to EOF (captures final output).

### Port forwarding

```json
// host -> guest
{"type":"port_forward_start","guest_port":3000}

// guest -> host
{"type":"port_forward_ready","guest_port":3000,"vsock_port":1025}
// Host only now starts accepting TCP on 127.0.0.1:<host_port>.

// host -> guest
{"type":"port_forward_stop","guest_port":3000}
```

Guest-side vsock port allocation is deliberate: the host does **not** compute the vsock port (e.g. `1024 + guest_port`), because that wraps at high ports. The guest picks the next free port from its pool and replies.

### File transfers (ACK-based backpressure)

| Direction | Flow |
|-----------|------|
| **Upload** (host → guest) | `upload` → per-48KB `upload_ack` → `upload_done` |
| **Download** (guest → host) | `download_req` → per-48KB `download_data` (with `seq` + `eof`) |

### Cancellation

```json
{"type":"cancel","id":"uuid-a","signal":15,"grace_period":5}   // specific command
{"type":"cancel","signal":9}                                    // kill all running
```

## Session IPC — Unix socket

NDJSON over `~/.lumina/sessions/<sid>/control.sock`. One client at a time; a single connected client can drive many concurrent execs.

### Requests (client → server)

| Type | Body |
|------|------|
| `exec` | `{"type":"exec","cmd":"...","timeout":N,"env":{},"workdir":"..."}` |
| `ptyExec` | `{"type":"ptyExec","cmd":"...","timeout":N,"env":{},"cols":N,"rows":N}` |
| `ptyInput` | `{"type":"ptyInput","data":"<base64>"}` |
| `windowResize` | `{"type":"windowResize","cols":N,"rows":N}` |
| `stdin` | `{"type":"stdin","data":"..."}` |
| `stdinClose` | `{"type":"stdinClose"}` |
| `upload` / `download` | backing `lumina cp`, chunked |
| `status` | `{"type":"status"}` — backs `lumina ps` |
| `shutdown` | `{"type":"shutdown"}` |

### Responses (server → client)

| Type | Body |
|------|------|
| `output` | `{"type":"output","stream":"stdout","data":"..."}` |
| `outputBytes` | binary variant |
| `ptyOutput` | `{"type":"ptyOutput","data":"<base64>"}` |
| `exit` | `{"type":"exit","code":N,"duration_ms":N}` |
| `error` | `{"type":"error","message":"..."}` — see error mapping below |
| `uploadDone` / `downloadDone` | file transfer completion |
| `status` | `{"type":"status","uptime_seconds":F,"active_execs":N,"image":"..."}` |

### PTY exclusivity

The `SessionServer` holds `activePtyId: String?` under `ptyLock`. A second `ptyExec` arriving while one is live gets an immediate `error` response:

```json
{"type":"error","message":"PTY session already active. One PTY per session in v0.6.0."}
```

Regular `exec` is unaffected — it can run concurrently alongside a live PTY.

### Error-message mapping

On the client side, `.error(message:)` responses map back to the v0.6.0 unified-envelope error states via `errorStateForExecMessage`:

| Server message prefix | Envelope `error` |
|-----------------------|------------------|
| `timeout` | `"timeout"` |
| `guest crashed` / `guestCrashed` | `"vm_crashed"` |
| anything else | `"session_disconnected"` |

Socket-level disconnects (server dropped mid-stream) also map to `"session_disconnected"`. See `Sources/lumina-cli/CLI.swift:errorStateForExecMessage`.

---

## Clipboard + drag-drop protocol (v0.7.0 M7 scaffold) — vsock port 1025

Distinct from the agent protocol on port 1024. Newline-delimited JSON, same encoding style. The host-side types (`ClipboardMessage` in `Sources/Lumina/ClipboardProtocol.swift`) ship in v0.7.0; the guest-side `lumina-guest` binary + apt/dnf repo completing the loop land in v0.7.1.

### Messages

| `type` | Direction | Fields | Meaning |
|---|---|---|---|
| `set_guest_clipboard` | host → guest | `data`, `mime` | Replace the guest's clipboard. MIME is typically `text/plain` or `text/html`. |
| `get_guest_clipboard` | host → guest | — | Ask the guest to send its current clipboard. |
| `guest_clipboard_is` | guest → host | `data`, `mime` | Response to `get_guest_clipboard`, or unsolicited when the guest clipboard changes. |
| `file_drop_start` | host → guest | `name`, `size` | Begin a file drop. |
| `file_drop_chunk` | host → guest | `data` | Base64-encoded chunk (64 KB max before newline). Many in sequence. |
| `file_drop_end` | host → guest | — | All chunks sent; guest finalises. |
| `file_drop_done` | guest → host | `path` | File landed at `path` in the guest. |
| `heartbeat` | either | — | Keepalive. |
| `error` | either | `message` | Non-fatal error report. |

Unknown `type` values cause a decode failure — both sides fail hard rather than silently skip.

Connection is established once `lumina-guest.service` is running inside the guest; the host side opens a vsock listener on port 1025 when a Linux-desktop session starts with `VMOptions.graphics != nil`. Clipboard sync is off for VMs created without the cloud-init seed (BYO ISO path).
