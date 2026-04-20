# Recipe — Web Dev with `--forward`

`lumina session start --forward HOST:GUEST` exposes a guest TCP port on the host's `127.0.0.1`. Useful for dev servers, databases, and anything else listening inside a VM.

## 60-second example

```bash
# 1. Bake a Node image once (or use an existing one)
lumina images create node --from default --run "apk add --no-cache nodejs npm"

# 2. Start a session with forwarding
SID=$(lumina session start --image node --forward 3000:3000 | jq -r .sid)

# 3. Start the dev server inside the VM (backgrounded)
lumina exec "$SID" "cd /tmp && npx --yes http-server -p 3000 --silent" &

# 4. Hit it from the host
curl http://127.0.0.1:3000/
# -> index listing from /tmp inside the VM

# 5. Cleanup — releases the host listener
lumina session stop "$SID"
```

## How it works

```
browser / curl                       vm
    |                                |
    v                                v
127.0.0.1:3000  ──host──►  vsock  ──guest──►  127.0.0.1:3000
   (Lumina)                 (agent proxy)        (your server)
```

1. Host sends `port_forward_start { guest_port: 3000 }` over vsock.
2. Guest agent picks a free vsock port from its pool, replies `port_forward_ready { guest_port: 3000, vsock_port: 1025 }`.
3. **Only then** does the host open a loopback TCP listener on `127.0.0.1:3000`.
4. Each accepted host connection is proxied through vsock to `localhost:3000` inside the VM.
5. On `session stop`, the host listener closes and `port_forward_stop` is sent.

Key property: the host side **always binds to loopback**. `--forward` will never expose a guest port to your LAN.

## Common shapes

### Multiple forwards per session

```bash
SID=$(lumina session start \
    --forward 3000:3000 \
    --forward 5432:5432 \
    --forward 6379:6379 \
    | jq -r .sid)
```

One line to expose your entire dev stack (app, Postgres, Redis).

### Different host port from guest port

```bash
# Guest server runs on :80 (root usually needed), expose to host on :8080
SID=$(lumina session start --forward 8080:80 | jq -r .sid)
lumina exec "$SID" "busybox httpd -f -p 80 -h /var/www" &
curl http://127.0.0.1:8080/
```

### Avoiding collisions with host services

Use high ports on the host side:

```bash
lumina session start --forward 34321:3000 --forward 34322:5432
```

If the host port is already in use, `session start` fails with a clear error.

## Host-to-guest HTTP proxy for an LLM agent

Good combo with [Claude Code in a VM](Recipe-Claude-Code-in-VM):

```bash
SID=$(lumina session start --image node \
    --volume "$(pwd):/workspace" \
    --forward 3000:3000 \
    | jq -r .sid)

# Agent starts a dev server inside the VM
lumina exec --pty "$SID" --workdir /workspace \
    -e ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" \
    "claude"
# -> inside Claude: "start a Next.js dev server on port 3000"

# Meanwhile in your real browser:
open http://127.0.0.1:3000
```

## Debugging forward issues

### Nothing's on the host listener

```bash
# Check the host side is actually listening
nc -z -w 2 127.0.0.1 3000 && echo UP || echo DOWN

# Check with lsof
lsof -iTCP:3000 -sTCP:LISTEN
```

If `DOWN` right after `session start`, the host couldn't bind (port in use, or `session start` errored out).

### Guest isn't serving

```bash
# Test from INSIDE the VM that the guest server is reachable on localhost
lumina exec "$SID" "nc -z -w 2 127.0.0.1 3000 && echo GUEST_UP || echo GUEST_DOWN"
```

If `GUEST_DOWN`, your server didn't start or is listening on a different port.

### Connection hangs mid-transfer

Usually a daemonization problem in the guest. `lumina exec "server &"` doesn't fully detach — the exec stays alive until the server's stdout/stderr close. Use:

```bash
lumina exec "$SID" "nohup server > /tmp/srv.log 2>&1 &"
```

Or drop into `--pty` and run interactively.

## What you **cannot** do with `--forward`

- Expose to your LAN (`0.0.0.0` is not supported — this is by design).
- Forward UDP (TCP only).
- Use it on `lumina run` (disposable VMs). Only `session start` takes `--forward` — if you need this on a disposable, wrap it in a session anyway.

See [Protocol Reference](Protocol-Reference) for the wire-level detail and [Architecture](Architecture) for the lifecycle diagram.
