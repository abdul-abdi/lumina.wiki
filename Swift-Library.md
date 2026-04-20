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

---

## Desktop guests (v0.7.0)

v0.7.0 adds full-OS guest support via `VMOptions.bootable: BootableProfile?`. When nil (default), the agent path runs unchanged. When set, you get EFI boot (Linux / Windows) or the macOS path (`MacOSVM` actor).

### Boot a `.luminaVM` bundle

```swift
import Lumina
import LuminaBootable

let bundle = try VMBundle.load(
    from: URL(fileURLWithPath: NSString(string: "~/.lumina/desktop-vms/<uuid>").expandingTildeInPath)
)

var opts = VMOptions.default
opts.memory = bundle.manifest.memoryBytes
opts.cpuCount = bundle.manifest.cpuCount
opts.graphics = GraphicsConfig(widthInPixels: 1920, heightInPixels: 1080)
opts.sound = SoundConfig(enabled: true)
opts.bootable = .efi(EFIBootConfig(
    variableStoreURL: bundle.efiVarsURL,
    primaryDisk: bundle.primaryDiskURL,
    cdromISO: nil       // set on first boot from `pending-iso.path`
))

let vm = VM(options: opts)
try await vm.boot()

// Render in SwiftUI via LuminaDesktopKit's LuminaVirtualMachineView
// (needs @MainActor):
let handle = await vm.vzMachine()
if let vz = handle.machine {
    // Pass `vz` into LuminaVirtualMachineView(virtualMachine:)
}
```

### Create a bundle from code

```swift
let root = FileManager.default.homeDirectoryForCurrentUser
    .appendingPathComponent(".lumina/desktop-vms/\(UUID().uuidString)")

let bundle = try VMBundle.create(
    at: root,
    name: "Ubuntu Dev",
    osFamily: .linux,
    osVariant: "ubuntu-24.04",
    memoryBytes: 4 * 1024 * 1024 * 1024,
    cpuCount: 2,
    diskBytes: 32 * 1024 * 1024 * 1024
)

try DiskImageAllocator.allocate(
    at: bundle.primaryDiskURL,
    logicalSize: 32 * 1024 * 1024 * 1024
)

// Optional: stage an installer ISO for first boot
let sidecar = bundle.rootURL.appendingPathComponent("pending-iso.path")
try Data("/path/to/ubuntu-arm64.iso".utf8).write(to: sidecar)
```

### macOS guests

```swift
var cfg = MacOSBootConfig(
    ipsw: URL(fileURLWithPath: "/path/to/UniversalMac.ipsw"),
    auxiliaryStorage: bundle.auxiliaryStorageURL,
    primaryDisk: bundle.primaryDiskURL
)

let vm = MacOSVM(bootConfig: cfg, memoryBytes: 8 * 1024 * 1024 * 1024, cpuCount: 4)

// Install (30+ minutes)
try await vm.install { progress in
    print("  \(Int(progress * 100))% complete")
}

// Boot an already-installed macOS guest (persists hw model + machine id)
try await vm.boot()
```

### The IPSW catalog

```swift
let cache = IPSWCatalogCache()   // defaults to Mesu scraper + 24h TTL
let entries = await cache.entries()
for e in entries {
    print("\(e.version) \(e.build) — \(e.url.absoluteString)")
}
```

Scraper failures fall through to the last known-good cache, so the wizard stays usable offline.

### Host inspection

```swift
let host = HostInfo.current
print(host.modelName)                     // "MacBookPro17,1" etc.
print(host.physicalMemoryBytes)
print(host.processorCount)

let freeBytes = HostInfo.freeDiskBytes(at: bundle.rootURL) ?? 0
print(formatBytesHuman(freeBytes))
```

### Live stats from the app

`LuminaDesktopKit.VMLiveStats(bundle:)` runs a 2-second timer polling `actualDiskBytes` into a 60-sample ring buffer. Exposes `normalised: [Double]` for Canvas rendering and `growthRate: Double` (bytes/sec over the last 5 samples). The `DiskSparkline` SwiftUI view consumes this directly.

```swift
let stats = VMLiveStats(bundle: bundle)
// in a SwiftUI view:
DiskSparkline(stats: stats, tint: .orange, running: session.status == .running)
    .frame(height: 24)
```

### Sendable boundaries for the desktop path

- `VZVirtualMachine` is not `Sendable`. `VM.vzMachine()` returns a `VM.VZMachineHandle` which is `@unchecked Sendable` — the contract is "touch it on the main thread only." `LuminaVirtualMachineView` is `@MainActor` so this is natural.
- `MacOSVM` is a parallel actor to `VM` — same executor-pinned pattern. The VZ object never leaves the actor.
- All `BootableProfile` / `EFIBootConfig` / `MacOSBootConfig` / `VMBundle` values are `Sendable, Equatable`.
