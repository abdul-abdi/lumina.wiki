# Architecture

Three-layer API, seven internal components, no shared state between runs.

## Three-layer API

```
                         +-----------------------------------+
  Convenience API        |  Lumina.run() / Lumina.stream()   |
  (one-shot)             |  withVM { boot -> exec -> shut }  |
                         +----------------+------------------+
                                          |
                         +----------------v------------------+
  Session API            |  session start / exec / cp / stop |
  (persistent)           |  Unix socket IPC, ~30ms exec      |
                         |  + exec --pty / --forward         |
                         +----------------+------------------+
                                          |
                         +----------------v------------------+
  Lifecycle API          |           VM actor                |
  (multi-command)        |  boot() -> exec() -> execPty() -> |
                         |  connectVsock() / uploadFiles() / |
                         |  shutdown()                       |
                         +-----------------------------------+
```

The convenience API is a scope: `withVM { … }` creates a VM, runs your closure, always shuts down. The session API layers Unix-socket IPC on top of a long-lived VM actor. The lifecycle API is raw — you manage the VM yourself.

## Core flow — `lumina run`

```mermaid
sequenceDiagram
    participant CLI as lumina run
    participant IS as ImageStore
    participant DC as DiskClone
    participant VM as VM Actor
    participant CR as CommandRunner
    participant GA as Guest Agent

    CLI->>IS: resolve("default")
    IS-->>CLI: kernel + rootfs (baked image)
    CLI->>DC: create APFS COW clone
    DC-->>CLI: ephemeral rootfs copy
    CLI->>VM: boot(VZVirtualMachine)
    Note over VM: Dedicated SerialExecutor<br/>for thread affinity
    VM->>VM: configure network (host-driven)
    VM->>CR: connect vsock:1024
    CR->>GA: waiting...
    GA-->>CR: {"type":"ready"}
    GA-->>CR: {"type":"network_ready"}
    CR->>GA: {"type":"exec","id":"uuid","cmd":"..."}
    loop streaming output
        GA-->>CR: {"type":"output","id":"uuid","stream":"stdout","data":"..."}
    end
    GA-->>CR: {"type":"exit","id":"uuid","code":0}
    CR-->>CLI: RunResult
    CLI->>VM: shutdown()
    VM->>DC: delete clone
```

Cold boot is ~300ms (baked image) or ~570ms (legacy). The agent signals readiness on vsock port 1024 before any command is sent.

## Session architecture (PTY + port forwarding)

```mermaid
sequenceDiagram
    participant CLI as lumina session start
    participant SP as SessionProcess
    participant SS as SessionServer
    participant VM as VM Actor
    participant EC as lumina exec / exec --pty
    participant PF as Port-forward proxy
    participant HC as Host TCP client

    CLI->>SP: spawn background process
    SP->>VM: boot VM + configure network
    SP->>SS: bind Unix socket
    Note over SP,SS: If --forward given:<br/>allocate guest vsock ports,<br/>start loopback TCP listeners
    SS-->>CLI: socket ready
    CLI-->>CLI: return SID

    EC->>SS: connect to socket
    alt regular exec
        EC->>SS: {"type":"exec","cmd":"..."}
        SS->>VM: exec(cmd, stdin: StdinChannel)
        VM-->>SS: output chunks + exit
        SS-->>EC: stream responses
    else PTY exec
        EC->>SS: {"type":"ptyExec","cols":120,"rows":40}
        SS->>VM: pty_exec (guest forkptys)
        loop raw bytes
            EC->>SS: {"type":"ptyInput"} (base64 stdin)
            SS->>VM: pty_input
            VM-->>SS: pty_output (base64 stdout)
            SS-->>EC: pty_output
        end
        EC->>SS: {"type":"windowResize"}
        SS->>VM: window_resize (TIOCSWINSZ)
    end

    HC->>PF: TCP connect 127.0.0.1:HOST_PORT
    PF->>VM: vsock to guest pool port
    VM->>VM: guest agent dials localhost:GUEST_PORT

    EC->>SS: {"type":"shutdown"}
    SS->>VM: shutdown()
    SS->>SP: cleanup session directory + release host listeners
```

Key invariants:

- **One client at a time per session IPC socket**, but a single connected client can drive multiple concurrent execs — the VM actor's `CommandRunner` multiplexes them via an ID-keyed dispatcher.
- **PTY is exclusive per session**. One active PTY at a time (`activePtyId`), but regular `exec` runs concurrently alongside.
- **Port forwards bind to loopback only** — the host side never listens on `0.0.0.0`. See [Recipe — Web Dev with --forward](Recipe-Web-Dev-Forward).

## Components

| Component | Role | Key detail |
|-----------|------|------------|
| **VM** | Actor wrapping `VZVirtualMachine` | Custom `VMExecutor` (SerialExecutor) pins all VZ calls to a dedicated `DispatchQueue`. `connectVsock(port:)` returns an `Int32` fd — the non-`Sendable` `VZVirtioSocketConnection` never crosses actor boundaries. |
| **CommandRunner** | vsock protocol + dispatcher | **Two** handler maps: `execLock` for regular `exec`, `ptyLock` for `pty_exec`. Per-request `AsyncStream` handlers keyed by command ID. One background `Task` reads all vsock frames and routes to the right stream. |
| **DiskClone** | Per-run ephemeral COW clones at `~/.lumina/runs/<uuid>/` | PID file-based orphan detection; `cleanOrphans()` via `atexit` + signal handlers. |
| **ImageStore** | Long-lived image cache at `~/.lumina/images/<name>/` | Staging-dir atomicity for crash-safe builds. Rosetta stored in `ImageMeta`. |
| **VolumeStore** | Named persistent volumes at `~/.lumina/volumes/<name>/data/` | Mounted via virtio-fs. |
| **SessionServer** | Unix socket IPC server at `~/.lumina/sessions/<sid>/control.sock` | Task-per-connection, one live client at a time. Enforces `activePtyId` for PTY exclusivity. Backs `lumina ps` via `SessionRequest.status`. |
| **SessionClient** | Unix socket IPC client | Validates session liveness before sending; streams responses back to the CLI. |
| **NetworkSwitch** | Ethernet frame relay for multi-VM networks | SOCK_DGRAM socketpairs, poll-based broadcast, dynamic VM join. |
| **Network** | VM-group manager | Actor coordinating multiple VMs on a shared switch with IP assignment. |
| **SerialConsole** | Serial output capture | Reads `hvc0` for crash diagnostics; surfaced in `LuminaError.guestCrashed(serialOutput:)`. |

## Image formats

| | Baked (default v0.5.0+) | Legacy (backward-compat) |
|---|---|---|
| **Contents** | `vmlinuz` + `rootfs.img` (2 files) | `vmlinuz` + `initrd` + `rootfs.img` + `lumina-agent` + `modules/` |
| **Kernel** | Custom, `CONFIG_MODULES=n`, all drivers built-in | Alpine virt kernel with modules as `=m` |
| **Agent location** | Pre-installed in rootfs (`/sbin/init` handoff) | Injected at boot via `InitrdPatcher` |
| **Network config** | Kernel cmdline params (`lumina_hosts`, `lumina_ip`, `lumina_mounts`) | Initrd overlay |
| **PTY** | devpts in the kernel | `devpts` mount added by `InitrdPatcher` since v0.6.0 |
| **Cold boot** | ~200–300ms | ~570ms |

Detection is automatic: `ImagePaths.bootContract` returns `.baked` when `initrd` is absent, else `.legacyWithInitrd`. `VM.boot()` selects the matching boot path.

## Design invariants

- **No shared mutable state** — each `Lumina.run()` creates its own VM, COW clone, and vsock connection.
- **Zero external Swift deps** — the library target links only `Virtualization.framework`. CLI adds only `swift-argument-parser`.
- **All public types are `Sendable`** — safe across concurrency domains.
- **Concurrent exec + exclusive PTY** — exec is multiplexed by ID; PTY is one-at-a-time per session and tracked under `ptyLock`.
- **Network always on** — host-driven config, `network_ready` awaited before any exec.
- **Loopback-only port forwards** — host side never binds `0.0.0.0`.
- **`LuminaError` is `LocalizedError`** — agents see the unified-envelope error states, not Swift enum case names.

---

## v0.7.0 additions — desktop stack

v0.7.0 layers three new pipelines on top of the v0.6.0 agent runtime without changing it. The agent path runs when `VMOptions.bootable == nil` and `VMOptions.graphics == nil`; every v0.7 code path is gated behind one of those being non-nil.

### Multi-product SPM layout

```
Sources/
├── Lumina              — agent runtime (v0.6.0 unchanged)
│                         + EFIBootable (routes VZEFIBootLoader)
│                         + MacOSSupport + MacOSVM (parallel actor for VZMacOSVirtualMachine)
├── LuminaGraphics      — GraphicsConfig factories
├── LuminaBootable      — higher-level surface:
│                         · VMBundle (.luminaVM document model)
│                         · DiskImageAllocator (sparse ftruncate)
│                         · DesktopOSCatalog (4 Linux distros, 2026 URLs)
│                         · IPSWCatalog (Apple mesu scraper + cache)
│                         · ISOInspector (arch preflight)
│                         · WindowsInputQuirks (scancode table)
│                         · CloudInitSeed (NoCloud ISO generation)
├── LuminaDesktopKit    — SwiftUI primitives:
│                         · AppModel (@MainActor @Observable, FSEvents watcher)
│                         · LuminaDesktopSession (actor↔MainActor bridge)
│                         · LibraryView + VMCard + VMRow
│                         · NewVMWizard (host-aware resources)
│                         · CommandLauncher (⌘K fuzzy)
│                         · OSBranding (per-OS identity)
│                         · VMLiveStats + DiskSparkline + Heartbeat
│                         · MaterialBackground (NSVisualEffectView wrapper)
│                         · LuminaVirtualMachineView (VZ view bridge)
├── LuminaDesktopApp    — @main entry + LuminaCommands (menu bar)
└── lumina-cli          — + `lumina desktop {create,boot,ls,install-macos}`
```

### BootableProfile routing

`VMOptions.bootable: BootableProfile?` dispatches three paths inside `VM.boot()`:

```swift
switch options.effectiveBootable {
case .agent(let ref):       // falls through to v0.6.0 agent path
    break
case .efi(let cfg):         // Linux desktop + Windows 11 ARM
    try await bootEFIPath(cfg: cfg)
    return
case .macOS:
    throw ...  // use MacOSVM actor instead
}
```

`bootEFIPath` is a dedicated method that:

1. Applies `EFIBootable(cfg).apply(to: config)` — wires `VZEFIBootLoader` + `VZEFIVariableStore` (created if missing) + primary `VZVirtioBlockDevice` + optional read-only CD-ROM virtio block + any extra disks
2. Wires serial console, network, entropy, graphics (if `options.graphics`), sound (if `options.sound`)
3. Validates the VZ config and starts the VM
4. **Does NOT** connect a CommandRunner — desktop guests have no `lumina-agent` inside (you use them interactively or via the Lumina Desktop app)

### macOS path — parallel actor

`VZMacOSVirtualMachine` is a sibling type to `VZVirtualMachine`, so we have a parallel `MacOSVM` actor. Same executor-pinned pattern. Methods: `install(progress:)` wraps `VZMacOSInstaller`; `boot()` brings up an already-installed guest with a `VZMacPlatformConfiguration` (hardware model + machine identifier + auxiliary storage).

### Lumina Desktop.app scene graph

```
LuminaDesktopApp (@main)
├── WindowGroup "Lumina" (hiddenTitleBar, unified toolbar)
│   └── LibraryView
│       ├── NavigationSplitView
│       │   ├── sidebar (List with .sidebar material + amber accent)
│       │   └── detail
│       │       ├── HostStatusRibbon
│       │       └── VMGridView | VMListView
│       │           └── VMCard | VMRow
│       │               ├── OSBranding accent stripe + tint + DistroChip
│       │               ├── VMStatePreview (terminal-style lines)
│       │               ├── DiskSparkline (Canvas, 2s polled)
│       │               ├── Heartbeat (when running)
│       │               └── VMActionButton (▶ BOOT / ■ STOP)
│       ├── toolbar (search / layout / appearance / +)
│       ├── ⌘K → CommandLauncher sheet
│       ├── ⌘N → NewVMWizard sheet
│       └── .onDrop(.iso/.img/.ipsw) → opens wizard pre-filled
│
├── WindowGroup "vm-window" (per-VM)
│   └── RunningVMView
│       ├── LuminaVirtualMachineView (VZ view bridge)
│       ├── toolbar (STOP / RESTART / SNAPSHOT / FULLSCREEN)
│       ├── FullscreenObserver (NSWindow fullscreen state mirror)
│       └── FullscreenChrome (auto-hiding overlay on top-edge hover)
│
├── Settings → PreferencesView
└── .commands { LuminaCommands(model:) }  // full macOS menu bar
```

### FSEvents live library

`AppModel.installFilesystemWatcher()` opens `~/.lumina/desktop-vms/` via `open(O_EVTONLY)` and creates a `DispatchSource.makeFileSystemObjectSource` for `[.write, .rename, .delete, .attrib]`. Events coalesce on a 80ms timer (burst-of-5-events → single scan). VMs created via CLI become visible in the app library in ~80–180ms.

### Design invariant additions

- **Agent cold boot cannot regress.** The CI gate in `.github/workflows/ci.yml` measures 5 consecutive `lumina run "true"` P50. Any change that pushes median over 2000ms fails CI. All v0.7 additions live behind `VMOptions.bootable != nil || options.graphics != nil`.
- **CLI is authoritative; app is a view.** Both enumerate `~/.lumina/desktop-vms/`. No separate registry.
- **No new external Swift deps.** Still only `swift-argument-parser` (CLI) + `swift-testing` (tests).
- **Ad-hoc signing is supported; notarization is a configuration change.** `scripts/build-app.sh` respects `LUMINA_SIGN_IDENTITY` — set it to a `Developer ID Application: …` identity when available.
