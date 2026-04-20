# Recipe — Pre-warmed CI Pool

`lumina pool` is for workloads where boot time matters and you have many small jobs. It boots a fixed number of VMs once, keeps them warm, and hands incoming work to whichever is free.

## When to reach for a pool

| Use case | Right tool |
|----------|------------|
| Run one command, destroy VM | `lumina run` |
| Run many commands sharing state | `lumina session start` + multiple `exec` |
| Run many independent commands, each in a fresh VM | `lumina pool run` |

Pool gives you fresh-VM-per-invocation semantics at warm-exec latency.

## Minimum example

```bash
lumina pool run --size 4 --count 100 "python3 -c 'import random; print(random.random())'"
```

- Boots 4 VMs in parallel (~400ms).
- Hands 100 invocations of the command across them.
- Each invocation gets a clean rootfs (COW clone per run); state doesn't leak between invocations.
- Results stream as NDJSON to stdout.

## Real-world CI shape

A test matrix where each shard runs a subset of tests:

```bash
lumina pool run --size 8 --count 40 --concurrency 8 \
    --image my-ci-image \
    --memory 2GB \
    --copy ./repo:/code \
    -e CI=true \
    "cd /code && TEST_SHARD=\$INVOCATION_INDEX make test-shard"
```

- `--size 8` boots 8 pre-warmed VMs.
- `--count 40` total invocations — 5 per VM on average.
- `--concurrency 8` means 8 invocations run at once (one per VM slot).
- `--image my-ci-image` is a custom image you baked with your dependencies ([Custom Images](Custom-Images)).
- `--copy ./repo:/code` uploads the repo into each VM's ephemeral rootfs.
- `-e CI=true` mirrors the usual CI env var.

Each invocation sees `$INVOCATION_INDEX` as an env var (0 through 39) so shards can partition themselves.

## Streaming output

Pool output is NDJSON — one record per completed invocation:

```json
{"index":0,"exit_code":0,"duration_ms":2340,"stdout":"...","stderr":""}
{"index":1,"exit_code":0,"duration_ms":2518,"stdout":"...","stderr":""}
{"index":2,"exit_code":1,"duration_ms":1892,"stdout":"...","stderr":"test_foo failed\n"}
```

Parse live with `jq --unbuffered`:

```bash
lumina pool run --size 8 --count 40 "make test-shard" \
    | jq -r --unbuffered '"\(.index): exit=\(.exit_code) (\(.duration_ms)ms)"'
```

Or aggregate a summary at the end:

```bash
lumina pool run --size 8 --count 40 "make test-shard" > /tmp/results.ndjson
jq -s '[.[] | select(.exit_code != 0)] | length' /tmp/results.ndjson
# -> number of failed shards
```

## Sizing guidance

- **`--size`** = how many VMs to pre-boot. Memory-bound on your host (≈ 2/3 of host RAM / `LUMINA_MEMORY`). On an 18GB M3 Pro with 1GB VMs, ~8 is the validated ceiling.
- **`--count`** = total invocations across the pool lifetime. If `count > size`, VMs are reused across invocations (fresh rootfs each time via COW clones).
- **`--concurrency`** = max simultaneous invocations. Defaults to `size`. Lower it if individual jobs are I/O- or CPU-heavy and you want to avoid contention.

## Limits

- Pool is for **disposable-VM semantics across many invocations**. If you want the same filesystem state across runs, use a session instead, or mount a named `volume`.
- File transfers (`--copy`/`--download`) happen per invocation. A 100MB `--copy` with `--count 100` uploads 10GB total. Bake into a custom image instead if possible.
- `--forward` is **not** a pool flag — port forwards are per-session. If you need them, use `lumina session start --forward` in a loop.

## Library-level alternative

From Swift, `Pool` is an actor — same semantics, richer API:

```swift
import Lumina

let pool = Pool(size: 8, options: VMOptions(memory: 2.gigabytes))
try await pool.preWarm()

let results = try await pool.run(
    count: 40,
    command: "make test-shard",
    env: ["CI": "true"],
    uploads: [FileUpload(localPath: repoURL, remotePath: "/code")]
)

for r in results where !r.success {
    print("shard \(r.index) failed: \(r.stderr)")
}
await pool.shutdown()
```

See [Swift Library](Swift-Library) for the full `Pool` API.
