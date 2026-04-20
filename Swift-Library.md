# Swift Library

Lumina ships as a Swift Package. Zero external dependencies beyond `Virtualization.framework` — importing `Lumina` only pulls Apple frameworks.

## Add to `Package.swift`

```swift
dependencies: [
    .package(url: "https://github.com/abdul-abdi/lumina.git", from: "0.6.0"),
],
targets: [
    .target(name: "YourTarget", dependencies: [
        .product(name: "Lumina", package: "lumina")
    ]),
]
```

## Three API layers

### Layer 1 — Convenience

One-shot: boot, exec, tear down.

```swift
import Lumina

let result = try await Lumina.run("cargo test", options: RunOptions(
    timeout: .seconds(120),
    image: "default",
    env: ["CI": "true"]
))
print(result.stdout, result.exitCode)    // RunResult { stdout, stderr, exitCode, wallTime }
```

Stream output live:

```swift
for try await chunk in Lumina.stream("make build") {
    switch chunk {
    case .stdout(let text): print(text, terminator: "")
    case .stderr(let text): FileHandle.standardError.write(Data(text.utf8))
    case .stdoutBytes(let b), .stderrBytes(let b): FileHandle.standardOutput.write(b)
    case .exit(let code):   print("Exit: \(code)")
    }
}
```

File transfers in `RunOptions`:

```swift
let result = try await Lumina.run("python3 /tmp/process.py", options: RunOptions(
    uploads: [FileUpload(localPath: inputURL, remotePath: "/tmp/process.py")],
    downloads: [FileDownload(remotePath: "/tmp/out.json", localPath: outputURL)]
))
```

### Layer 2 — Sessions (persistent VMs from code)

The Swift library exposes sessions through the lifecycle API below — sessions over IPC are a CLI concept. If you want persistent VMs from Swift, use `VM` directly (layer 3) and keep the actor alive.

### Layer 3 — `VM` actor lifecycle

Explicit control, multi-command workflows, PTY, port forwarding.

```swift
let vm = VM(options: VMOptions(cpuCount: 4, memory: 2.gigabytes))
try await vm.boot()
try await vm.configureNetwork()

try await vm.uploadFiles([FileUpload(localPath: scriptURL, remotePath: "/tmp/run.sh")])
let r1 = try await vm.exec("chmod +x /tmp/run.sh && /tmp/run.sh")
let r2 = try await vm.exec("cat /tmp/results.json")

// Concurrent exec (both run on the same VM, multiplexed by ID)
async let a = vm.exec("make check")
async let b = vm.exec("make docs")
_ = try await (a, b)

await vm.shutdown()
```

`VM` is an actor pinned to a dedicated `SerialExecutor`, so every `VZVirtualMachine` call happens on the right thread. You do **not** need to handle thread affinity yourself.

## Concurrent execs share a VM

```swift
let vm = VM(options: .init())
try await vm.boot()
try await vm.configureNetwork()

await withThrowingTaskGroup(of: RunResult.self) { group in
    for i in 0..<10 {
        group.addTask {
            try await vm.exec("echo job_\(i) && sleep 0.5")
        }
    }
    for try await _ in group {}
}

await vm.shutdown()
```

All 10 execs run concurrently via `CommandRunner`'s ID-keyed dispatcher. One VM, one vsock connection, ten parallel commands.

## Custom image creation

```swift
try await Lumina.createImage(
    name: "python",
    from: "default",
    command: "apk add --no-cache python3"
)

// Multi-step
try await Lumina.createImage(
    name: "godev",
    from: "default",
    commands: ["apk add go", "apk add git"]
)

// Rosetta (x86_64 Linux binaries inside ARM VM)
try await Lumina.createImage(
    name: "x86dev",
    from: "default",
    command: "apt install gcc",
    rosetta: true
)
```

Under the hood: boots a VM from `from:`, runs your commands, syncs, detaches the COW clone, and promotes the rootfs into the image store via staging-dir atomicity (no half-baked images if a build step fails). See [Custom Images](Custom-Images).

## Multi-VM networking

```swift
try await Lumina.withNetwork("mynet") { network in
    let db  = try await network.session(name: "db",  image: "default")
    let api = try await network.session(name: "api", image: "default")
    let result = try await api.exec("ping -c1 db")
    print(result.stdout)
}
```

`Network` is an actor; `withNetwork` ensures all VMs on the switch are cleanly shut down even on error. See [Multi-VM Networking](Multi-VM-Networking).

## `Pool` for throughput

```swift
let pool = Pool(size: 8, options: VMOptions(memory: .init(gigabytes: 2)))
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

See [Recipe — Pre-warmed CI Pool](Recipe-CI-Pool) for the CLI mirror of this.

## Error handling

`LuminaError` is a `Sendable` enum conforming to `LocalizedError`. Match on specific cases when you care about the cause:

```swift
do {
    _ = try await Lumina.run("sleep 30", options: RunOptions(timeout: .seconds(1)))
} catch let e as LuminaError {
    switch e {
    case .timeout:                           print("command timed out")
    case .guestCrashed(let serialOutput):    print("guest crashed:\n\(serialOutput)")
    case .bootFailed(let underlying):        print("boot failed: \(underlying)")
    case .imageNotFound(let name):           print("no image: \(name)")
    case .uploadFailed(let path, let reason),
         .downloadFailed(let path, let reason): print("transfer \(path): \(reason)")
    default:                                 print(e.errorDescription ?? "unknown")
    }
}
```

For CLI consumers, these cases map to the four unified-envelope error states — see [Migration 0.5 → 0.6](Migration-0.5-to-0.6) for the mapping.

## Sendable rules

- All public types are `Sendable`.
- `VZVirtioSocketConnection` is Apple's, not `Sendable` — `VM.connectVsock(port:)` returns `Int32` (the dup'd fd) so nothing non-`Sendable` crosses the actor boundary.
- `FileHandle` isn't `Sendable` either — `VMOptions.privateNetworkFd` is `Int32?` rather than `FileHandle?` for the same reason.

## Performance tips

- Re-use VMs. `Lumina.run` pays ~300ms boot every call. `VM` + multiple `exec` pays it once.
- Pool bulk work. If you have >4 concurrent invocations, `Pool` amortizes boot across them.
- Cache custom images. `createImage` is slow (it boots + builds), but the resulting image boots at the same ~300ms.
- Prefer `--copy` + `--download` to `--volume` for heavy writes. Virtio-fs is excellent for reads and light writes, less so for thousands of small writes.
