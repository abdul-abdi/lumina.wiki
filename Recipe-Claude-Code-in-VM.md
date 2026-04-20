# Recipe — Claude Code in a VM

The headline v0.6.0 use case: run Anthropic's Claude Code CLI inside an isolated Lumina VM so an agent can touch a codebase without touching your host.

## Why this shape

- **Isolation:** an agent pulling a PR, installing dependencies, running tests, writing files — contained to a COW clone that disappears when the session stops.
- **Persistence:** `session start` gives you a warm VM. Each `exec` is ~30ms. You can round-trip files with `lumina cp` between turns.
- **Interactivity:** `claude` (and any other REPL/TUI) drives a real PTY through `lumina exec --pty`. Colours, cursor moves, interactive approvals all work.
- **Port forwarding:** if the agent starts a dev server, `--forward` lets you hit it from the host browser.

## Minimum setup

You need (a) a base image with Node.js, (b) the Claude Code CLI installed in that image, (c) optionally a mounted host directory for the workspace.

### 1 — Bake an image once

```bash
# Create a node image (first run takes ~30–60s depending on network)
lumina images create node --from default \
  --run "apk add --no-cache nodejs npm git" \
  --run "npm install -g @anthropic-ai/claude-code"

lumina images inspect node
```

After this the image is cached at `~/.lumina/images/node/` and boots in ~300ms.

### 2 — Start a session with a workspace mount

```bash
WORKSPACE="$(pwd)/my-project"

SID=$(lumina session start \
    --image node \
    --memory 4GB \
    --cpus 4 \
    --volume "${WORKSPACE}:/workspace" \
    | jq -r .sid)

echo "Session: $SID"
```

- `--volume ./my-project:/workspace` bind-mounts the host directory via virtio-fs. Writes appear on the host.
- `--memory 4GB --cpus 4` is plenty for `npm install` and a typical TS/JS dev loop.

> **Heads-up:** virtio-fs is reliable for light writes and reads. For make/compile-heavy workloads with lots of small writes, prefer `lumina cp` before/after exec instead of `--volume`. This is captured in the project's own memory as a known gotcha.

### 3 — Set your Claude Code credentials

Claude Code reads `ANTHROPIC_API_KEY` from the environment:

```bash
lumina exec "$SID" -e ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" "claude --version"
```

Or bake a config into the image instead, if you prefer.

### 4 — Drop into Claude Code interactively

```bash
lumina exec --pty "$SID" \
    -e ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" \
    --workdir /workspace \
    "claude"
```

You're now inside Claude Code, running against `/workspace` (the mounted host directory). The PTY passes CR-overwrite, ANSI colours, and window resizes through byte-perfect. Ctrl-C and SIGTERM restore your terminal cleanly.

### 5 — When you're done

```bash
lumina session stop "$SID"
```

The session's COW clone and forwarded ports are released. Host workspace is untouched (but writes from the VM persist, because it was a host-directory mount).

## Variations

### Ephemeral instead of session

For a one-shot "give this task to Claude and tear down":

```bash
lumina run --image node \
    -e ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" \
    --copy ./my-project:/workspace \
    --download /workspace:./my-project-out \
    --workdir /workspace \
    "claude --print 'run the tests and fix anything broken'"
```

No `--pty` (disposable `run` can't allocate one — use a session). For headless / non-interactive Claude use `--print` (or whatever your CLI's one-shot flag is).

### Multiple parallel Claudes

Boot N sessions on different subsets of a monorepo:

```bash
for pkg in pkg-a pkg-b pkg-c; do
    SID=$(lumina session start --image node --volume "$(pwd)/$pkg:/work" | jq -r .sid)
    lumina exec --pty "$SID" \
        -e ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" \
        --workdir /work \
        "claude --print 'add types to every exported function'" &
done
wait
```

## Why not just `docker run -it claude`?

- **Hardware isolation** vs shared kernel — an untrusted prompt can't easily escape to the host.
- **~300ms boot** vs ~3s for a Docker container cold start.
- **`lumina cp` + `--volume`** give you both lossless transfer and live shared state, not a choice between them.
- **`--forward`** exposes guest ports without a daemon-managed network.

See also:
- [Recipe — Pre-warmed CI pool](Recipe-CI-Pool) — parallelize across many VMs
- [Recipe — Web dev with --forward](Recipe-Web-Dev-Forward) — if Claude starts a dev server
