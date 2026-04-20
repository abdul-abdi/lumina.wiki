# Migration · 0.5 → 0.6

v0.6.0 is a **breaking release** for agents parsing Lumina's piped JSON output. Two changes require action; everything else is additive.

## 1. Unified JSON envelope (BREAKING)

Before v0.6.0, piped `lumina run` and `lumina exec` emitted per-chunk NDJSON:

```json
{"data":"hello\n","stream":"stdout"}
{"duration_ms":777,"exit_code":0}
```

v0.6.0 emits a **single** JSON object:

```json
{"stdout":"hello\n","stderr":"","exit_code":0,"duration_ms":777}
```

### Error responses

Errors now carry a typed `error` state and no `exit_code`:

```json
{"error":"timeout","duration_ms":3910,"partial_stdout":"begin\n","partial_stderr":""}
```

The four states are exhaustive and mutually exclusive:

| `error` | Meaning | Partials? |
|---------|---------|-----------|
| `timeout` | `--timeout` fired | yes |
| `vm_crashed` | Guest kernel / agent died mid-exec | yes |
| `session_disconnected` | Session IPC socket dropped mid-exec | yes |
| `connection_failed` | VM/session unreachable — command never started | no |

### Escape hatch

Set `LUMINA_OUTPUT=ndjson` to keep pre-v0.6.0 per-chunk streaming for migration:

```bash
LUMINA_OUTPUT=ndjson lumina run "echo hello" | head
# {"data":"hello\n","stream":"stdout"}
# {"duration_ms":608,"exit_code":0}
```

The env var is **removed in v0.8.0** — treat it as a temporary bridge.

### Update checklist

```bash
# Before:
OUT=$(lumina run "echo hi")
EXIT=$(echo "$OUT" | tail -1 | jq -r '.exit_code')
STDOUT=$(echo "$OUT" | grep '"stream":"stdout"' | jq -r '.data' | tr -d '\n')

# After:
OUT=$(lumina run "echo hi")
EXIT=$(echo "$OUT" | jq -r '.exit_code // empty')
STDOUT=$(echo "$OUT" | jq -r '.stdout // empty')
ERROR=$(echo "$OUT" | jq -r '.error // empty')
```

## 2. Session exec error strings (BREAKING)

v0.5.x session-exec errors passed the VM-level error through verbatim:

```json
{"error":"session failed: timeout"}
```

v0.6.0 maps them to the typed enum above:

```json
{"error":"timeout"}
```

If you were pattern-matching on `"session failed:"`, switch to matching the typed enum.

## 3. Removed CLI flags

| Flag | Status | Replacement |
|------|--------|-------------|
| `lumina run --stream` | Removed | Streaming is auto-detected (TTY=stream, pipe=unified envelope). Set `LUMINA_OUTPUT=ndjson` for legacy. |
| `lumina exec --stream` | Removed | Same — auto-detected. |
| `lumina run --copy-dir` | Removed | `--copy` auto-detects file vs directory from the local path. |
| `lumina run --download-dir` | Removed | `--download` auto-detects on the guest via `test -d`. |
| `lumina run --memory` / `--cpus` / `--disk-size` | Removed from `run` | Set via `LUMINA_MEMORY` / `LUMINA_CPUS` / `LUMINA_DISK_SIZE`, or use `session start` flags. |
| `lumina exec --copy` / `--download` | Removed | Use `lumina cp src dst` with `<sid>:/path` prefixes. |
| `lumina session start --boot-timeout` | Never existed | No replacement needed. |

## 4. New CLI surface

| Addition | Use |
|----------|-----|
| `lumina exec --pty` | Interactive PTY (REPLs, TUIs, shells). See [Recipe — Claude Code in a VM](Recipe-Claude-Code-in-VM). |
| `lumina session start --forward HOST:GUEST` | Host-to-guest TCP forwarding. Loopback-only on host. Repeatable. See [Recipe — Web dev with --forward](Recipe-Web-Dev-Forward). |
| `lumina ps` | Live session inventory: `sid`, `image`, `uptime_seconds`, `active_execs`. |

## 5. New vsock protocol messages

Existing clients on the vsock protocol (you're writing a guest agent? be careful!) need to ignore these without crashing:

- `pty_exec`, `pty_input`, `pty_output`, `window_resize`
- `port_forward_start`, `port_forward_ready`, `port_forward_stop`

See [Protocol Reference](Protocol-Reference).

## 6. Internal: MAC-stable vmnet gateway

Not user-visible unless you run on a host with multiple `bridge*` vmnet interfaces. Before v0.6.0 the gateway-discovery code picked the first `bridge*` interface, non-deterministically. v0.6.0 sorts the bridges and uses the VM's MAC last-octet modulo bridge count as a tie-breaker for stable per-VM assignment. Single-bridge hosts are unaffected.

## Why we made these changes

- **Unified envelope:** agents shouldn't have to parse two different output formats depending on whether they piped the output or not. A single JSON object means `jq -r .stdout` always works.
- **Typed error states:** `"session failed: timeout"` is a free-form string — agents had to string-match. Typed enums mean `if err == "timeout"` is reliable.
- **Removed `--stream` and friends:** auto-detection via `isatty(3)` + `LUMINA_OUTPUT` is a cleaner contract than CLI flags. One less thing to set per invocation.
- **Memory / CPUs via env, not flags on `run`:** agents set them once, every `run` inherits. Different concern from `session start` where per-session provisioning is a real use case.

See **commit `208c9d6`** for the envelope fix, **commit `1173745`** for the vmnet fix, and **PR #9** for the full diff.
