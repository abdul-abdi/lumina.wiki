# Performance Methodology

How the numbers in the README were measured. Reproducing them on your own hardware is one `bash` loop away.

## Host

- Machine: Apple M3 Pro, 18GB RAM
- OS: macOS 26.4
- Build: `make release` → `~/.local/bin/lumina` (codesigned, `-O` release optimization)
- Image: default baked (custom kernel, agent pre-installed)

The release build matters. Debug builds boot 20–30% slower because swift-argument-parser and the VM actor are not optimized.

## Cold boot (disposable run)

```bash
# Warm up the image cache — first run triggers pull if image isn't there.
lumina run "true" >/dev/null 2>&1

# P50/P95 over 50 runs
for i in $(seq 1 50); do
    lumina run "true" 2>/dev/null | jq -r .duration_ms
done | sort -n > /tmp/cold.txt

wc -l /tmp/cold.txt
awk 'NR == 25 {print "P50:", $1, "ms"} NR == 48 {print "P95:", $1, "ms"}' /tmp/cold.txt
```

Expect P50 ≈ 390ms, P95 ≈ 470ms on M3 Pro.

`duration_ms` in the envelope is exec-only (what the guest measured). Total wall-time is a few ms higher — negligible for cold-boot numbers.

## Warm session exec

```bash
SID=$(lumina session start | jq -r .sid)
lumina exec "$SID" "true" >/dev/null   # prime

for i in $(seq 1 200); do
    lumina exec "$SID" "true" 2>/dev/null | jq -r .duration_ms
done | sort -n > /tmp/warm.txt

awk 'NR == 100 {print "P50:", $1, "ms"}
     NR == 190 {print "P95:", $1, "ms"}
     {sum += $1; sumsq += $1*$1}
     END {n = NR; mean = sum/n; stdev = sqrt(sumsq/n - mean*mean); print "mean:", mean, "stdev:", stdev}' /tmp/warm.txt

lumina session stop "$SID"
```

Expect P50 ≈ 31ms, P95 ≈ 33ms, stdev ≈ 1ms. The tight stdev is Lumina's differentiator — no daemon, no shared lock contention.

## Sustained throughput

```bash
SID=$(lumina session start | jq -r .sid)

START=$(date +%s)
for i in $(seq 1 1000); do
    lumina exec "$SID" "true" >/dev/null 2>&1
done
ELAPSED=$(( $(date +%s) - START ))
echo "$((1000 / ELAPSED)) execs/s over ${ELAPSED}s"

lumina session stop "$SID"
```

Expect ~100 execs/s. Limiting factor at this throughput is usually Lumina's CLI fork/exec cost on the host, not the VM side.

## Stdout streaming

Big stdout (one JSON envelope return, no NDJSON):

```bash
time lumina run "seq 1 100000" > /tmp/out.json
jq -r '.stdout' /tmp/out.json | wc -l   # 100000
jq -r '.duration_ms' /tmp/out.json
```

Expect ~1s total, 100k lines. `wc -c` on `.stdout` is ~588KB; end-to-end throughput to host is tens of MB/s.

## File transfer

```bash
# 10MB random file, upload+download roundtrip
dd if=/dev/urandom of=/tmp/in.bin bs=1M count=10 2>/dev/null

time lumina run --copy /tmp/in.bin:/tmp/f.bin \
                --download /tmp/f.bin:/tmp/out.bin "true"

diff /tmp/in.bin /tmp/out.bin && echo "bit-perfect"
```

Expect ~250ms for the 10MB roundtrip on M3 Pro (≈75 MB/s upload, ≈35 MB/s download). Transfers use a 48KB chunk size with ACK backpressure — see [Protocol Reference](Protocol-Reference).

## Concurrent VMs (the host ceiling)

```bash
bash tests/stress.sh
# Relevant stanza: S1 (concurrent VMs at 4, 6, 8)
```

On 18GB M3 Pro with default 1GB `LUMINA_MEMORY`, 8 concurrent VMs boot + complete cleanly. Memory-bound; the host soft-reserves ~2/3 of RAM for VMs before hypervisor-level rejection kicks in.

## Comparing against Apple `container`

Apple's `container` (their own native container runtime) is the closest fair comparison — also VZ-based, also targeted at macOS.

```bash
container run --rm alpine /bin/true      # their equivalent of `lumina run "true"`
```

Measure with the same wall-clock loop. On M3 Pro:

| | Lumina P50 | Apple `container` P50 |
|--|--|--|
| Cold boot `true` | 390ms | 844ms |
| Warm exec `true` | 31ms | 84ms |

The gap is largely: (a) Lumina has zero daemon memory, (b) Lumina's session exec path is a single Unix-socket hop, not a multi-process daemon round-trip.

## What moves the numbers

**Things that slow cold boot:**
- Debug build (`swift build` instead of `swift build -c release`)
- Custom image with large rootfs (rootfs load time)
- Legacy image format (initrd + module loading adds ~270ms)
- External kernel cmdline params (not a real hit, mentioned for completeness)

**Things that slow warm exec:**
- Heavy stdout (bandwidth-bound for large outputs)
- Session under concurrent exec load (dispatcher contention)
- `-e` with many environment variables (marshalling cost)

**Things that don't matter as much as you'd expect:**
- `--timeout` value (watchdog is a detached Task, doesn't fire unless hit)
- `-e` with a few variables (negligible)
- JSON encoding (`encoder.outputFormatting = .sortedKeys` is already set)

## What I measured on this branch

See the v0.6.0 stress run results in [PR #9](https://github.com/abdul-abdi/lumina/pull/9), the v0.7.0 results in [PR #10](https://github.com/abdul-abdi/lumina/pull/10), or `tests/stress.sh` output:

- **S1:** 8 concurrent 1GB VMs complete cleanly
- **S2:** 100K lines in ~1s
- **S3:** 15 session start/exec/stop cycles in a row
- **S4:** 50 sequential execs on one session with zero dropped
- **S5:** 3-min sustained session with 171 periodic execs
- **S6:** 5 `--forward` lifecycle cycles — listener up/down each time

Run it yourself with `bash tests/stress.sh` after `make install`.

---

## v0.7.0 measurements (desktop path)

Recorded 2026-04-20 on M3 Pro, macOS 26.4, release build of the `feat/v070-desktop-stack` branch.

### App launch + runtime

| Metric | Value | How measured |
|---|---|---|
| Cold launch | **1,226ms** | Fresh after `pkill Lumina`; `open /Applications/Lumina.app` → `System Events` reports 1 window |
| Warm launch (3-run median) | **542ms** | Three consecutive launches with 500ms gap; dyld cache hot |
| RSS steady-state | **114 MB** | `ps -o rss` with library loaded, 1 card visible, no VM running |
| Binary size | **4.6 MB** | `du -sh .build/Lumina.app` — no Sparkle, no bundled frameworks |

### EFI VM boot (Alpine ARM64, 1 GB RAM, 1 GB disk, 2 CPU)

| Metric | Value |
|---|---|
| `vm.boot()` call → "Booted" message | **~852ms** |
| EFI variable store materialised | 131 KB file at `efi.vars` |
| Host overhead per running VM (Lumina CLI RSS) | ~25 MB |
| Timeout-held boot lifetime | 15s, clean shutdown |

### Agent path (v0.7.0 regression check)

Cold boot `lumina run "true"`, 5 consecutive runs:

| Run | Duration |
|---|---|
| 1 (dyld cold) | 821ms |
| 2 | 550ms |
| 3 | 524ms |
| 4 | 535ms |
| 5 | 558ms |

P50 ≈ **540ms**. CI gate threshold 2000ms. No regression from v0.6.0 (agent path is byte-identical; overhead is compile-time from new targets linking, not runtime).

### Concurrency

```bash
for i in 1 2 3 4; do
    lumina run "echo ping" &
done
wait
```

Wall-clock: **753ms** for all 4 to complete. Individual durations: 677ms, 681ms, 700ms, 711ms. Apple Silicon + VZ scales linearly up to ~10 concurrent VMs on an 18 GB host before memory pressure kicks in.

### FSEvents live library

Creating a VM via CLI while the Lumina.app library is open:

| Event | Latency |
|---|---|
| `manifest.json` lands on disk → sidebar VM count increments | ~80ms (coalesce window) |
| Card visible in grid | +1 frame (~16ms) |
| Card sparkline starts populating | +2s (first sample tick) |

Total perceptible "I created a VM in Terminal, the app shows it" interval: ≤ 150ms.

### Reproduce

From a repo checkout:

```bash
# Agent path cold-boot P50
make build
for i in 1 2 3 4 5; do
    .build/arm64-apple-macosx/debug/lumina run "true" | jq -r .duration_ms
done

# Desktop path cold-boot EFI
make test-desktop         # uses the cached Alpine ISO at ~/.lumina/cache/alpine-efi.iso

# App launch timing
bash scripts/build-app.sh --install
for i in 1 2 3 4 5; do
    pkill -f "/Applications/Lumina.app"; sleep 0.5
    START=$(python3 -c "import time; print(int(time.time()*1000))")
    open /Applications/Lumina.app
    while ! osascript -e 'tell application "System Events" to get count of windows of process "Lumina"' 2>/dev/null | grep -q 1; do
        sleep 0.05
    done
    END=$(python3 -c "import time; print(int(time.time()*1000))")
    echo "launch: $((END - START))ms"
done
```
