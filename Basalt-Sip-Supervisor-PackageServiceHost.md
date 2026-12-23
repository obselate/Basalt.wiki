[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.PackageServiceHost`

**Declared access** `public`

Dynamic `.bpkg` package installer, hybrid cofactored Ed448 + ML-DSA-87 (`BSLTSIG1`) trust-store manager, and Ring-3 service host for Supervisor.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `MaxScaledDynServices` | `int` | Maximum scaled concurrent dynamic Ring-3 service table capacity grown dynamically on SipHeap. |
| `MaxScaledPackages` | `int` | Maximum scaled installed package table capacity grown dynamically on SipHeap. |
| `PkgArchiveMapBase` | `ulong` | Virtual base address for mapping private Supervisor-owned `.bpkg` archive snapshots and dynamic PE32+ executables up to 32 MB. |

[AppendServiceDescriptors](#appendservicedescriptors) / [AppendWaitHandles](#appendwaithandles) / [ControlDynamicService](#controldynamicservice) / [DrainAppDirectoryEndpoint](#drainappdirectoryendpoint) / [DrainDynamicServiceDirectoryEndpoints](#draindynamicservicedirectoryendpoints) / [GetFaultEp](#getfaultep) / [HandleAcquireGopFramebuffer](#handleacquiregopframebuffer) / [HandlePkgInfo](#handlepkginfo) / [HandlePkgInstall](#handlepkginstall) / [HandlePkgList](#handlepkglist) / [HandlePkgPackLocal](#handlepkgpacklocal) / [HandlePkgRemove](#handlepkgremove) / [HandlePkgResolveHandler](#handlepkgresolvehandler) / [HandlePkgRunApp](#handlepkgrunapp) / [LoadInstalledAppExecutable](#loadinstalledappexecutable) / [MintScopedAppFsSession](#mintscopedappfssession) / [NextLaunchSeq](#nextlaunchseq) / [OnFsServiceReady](#onfsserviceready) / [Prewarm](#prewarm) / [ReadRingSlice](#readringslice) / [ReapClosedEndpoints](#reapclosedendpoints) / [ResolveInstalledKindApp](#resolveinstalledkindapp) / [SetEventPort](#seteventport) / [ShutdownAll](#shutdownall) / [TryAcceptDynamicClient](#tryacceptdynamicclient) / [TryHandleServiceFault](#tryhandleservicefault)

### AppendServiceDescriptors

```csharp
public static ulong AppendServiceDescriptors(ulong scratchBase, ulong startCount)
```

Appends 32-byte service descriptors for active dynamic services (including `KindBundle` components) and stopped `KindService` packages into the `DirOpListServices` scratch buffer.

| Parameter | Description |
| --- | --- |
| `scratchBase` | Mapped virtual base address of the 4 KB `DirOpListServices` output VMO. |
| `startCount` | Current service descriptor count before dynamic services. |

**Returns** Updated total service descriptor count.

### AppendWaitHandles

```csharp
public static ulong AppendWaitHandles(ulong waitSetBase, ulong startCount)
```

Appends active dynamic service and detached app SUP.DIR endpoints into &lt;paramref name="waitSetBase"/&gt; for tickless WaitSetWait polling.

| Parameter | Description |
| --- | --- |
| `waitSetBase` | Mapped virtual base address of ServiceBus's WaitSet handle array. |
| `startCount` | Current count of wait handles in &lt;paramref name="waitSetBase"/&gt;. |

**Returns** Updated handle count.

### ControlDynamicService

```csharp
public static int ControlDynamicService(ulong serviceTag, ulong action)
```

Handles `service start\|stop\|restart <tag>` lifecycle commands for installed dynamic service packages.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte ASCII service tag. |
| `action` | Lifecycle verb (`1`=start, `2`=stop, `3`=restart). |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### DrainAppDirectoryEndpoint

```csharp
public static bool DrainAppDirectoryEndpoint(
    int pkgSlot,
    ulong dirEp,
    ulong ringAddr,
    uint caps
)
```

Drains all requests on a foreground or detached `KindApp`'s filtered SUP.DIR endpoint, enforcing its static capability mask.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table slot index. |
| `dirEp` | Supervisor-side filtered SUP.DIR channel endpoint. |
| `ringAddr` | Mapped 4 KB filtered SUP.DIR session ring base address. |
| `caps` | Static capability bitmask granted to the `KindApp`. |

**Returns** True when at least one request was processed.

### DrainDynamicServiceDirectoryEndpoints

```csharp
public static bool DrainDynamicServiceDirectoryEndpoints()
```

Drains all pending filtered SUP.DIR requests from active dynamic services and detached apps, enforcing each caller's static capability bitmask.

**Returns** True when at least one request was processed or detached app reaped.

### GetFaultEp

```csharp
public static ulong GetFaultEp()
```

Returns Supervisor's fault channel endpoint handle for child task launches.

**Returns** Fault channel endpoint handle.

### HandleAcquireGopFramebuffer

```csharp
public static int HandleAcquireGopFramebuffer(
    ulong dirEp,
    uint grantedCaps,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Leases an attenuated RW+Map+Transfer handle to the UEFI GOP linear framebuffer for callers holding `pci.display` or privileged status.

| Parameter | Description |
| --- | --- |
| `dirEp` | Destination SUP.DIR endpoint receiving the derived GOP VMO grant. |
| `grantedCaps` | Caller capability bitmask (including bit 31 privileged flag if trusted). |
| `outR0` | Receives page-rounded framebuffer byte length. |
| `outR1` | Receives framebuffer physical base address. |
| `outR2` | Receives packed `(height << 32) \| width`. |
| `outR3` | Receives packed `(pixelFormat << 32) \| pixelsPerScanLine`. |

**Returns** RpcOk when the attenuated handle was transferred, or an explicit negative RPC error code.

### HandlePkgInfo

```csharp
public static int HandlePkgInfo(
    ulong callerDirEp,
    ulong dirRingVaddr,
    ulong name0,
    ulong name1,
    out ulong outR0,
    out ulong outR1
)
```

Handles `DirOpPkgInfo`, writing the full 256-byte grant metadata and active service telemetry for one package into a caller output VMO grant.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling client's SUP.DIR endpoint handle. |
| `dirRingVaddr` | Calling client's SUP.DIR session ring virtual base address. |
| `name0` | Byte offset of package ID inside &lt;paramref name="dirRingVaddr"/&gt;. |
| `name1` | Byte length of package ID. |
| `outR0` | Receives packed active service state (low 32) and restart count (high 32). |
| `outR1` | Receives active service session count. |

**Returns** RpcOk on success, or `RpcErrNotFound` if the package is not installed.

### HandlePkgInstall

```csharp
public static int HandlePkgInstall(
    ulong callerDirEp,
    uint flags,
    ulong archiveBytes,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Handles `DirOpPkgInstall`, copying the caller `.bpkg` VMO into a private read-only snapshot before verifying integrity, hybrid Ed448 + ML-DSA-87 trust chain, capability-diff gate, single-folder extraction, and service activation.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling privileged client's SUP.DIR channel endpoint handle. |
| `flags` | Request flags (`PkgFlagApproveCapDiff` bit 0). |
| `archiveBytes` | Exact `.bpkg` archive byte length passed in `arg0`. |
| `outR0` | Receives signing tier on success, or newly added unapproved capability bits on `RpcErrPkgCapEscalation`. |
| `outR1` | Receives package kind on success. |
| `outR2` | Receives 8-byte service tag on success (0 for non-services). |
| `outR3` | Receives granted capability bitmask on success. |

**Returns** RpcOk on verified install/upgrade, or an explicit negative `RpcErrPkg*` error code.

### HandlePkgList

```csharp
public static int HandlePkgList(
    ulong callerDirEp,
    ulong reqOutBytes,
    out ulong outCount
)
```

Handles `DirOpPkgList`, writing 128-byte installed package summaries into a caller-transferred output VMO grant (4 KB..32 KB).

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling client's SUP.DIR endpoint handle. |
| `reqOutBytes` | Optional output VMO byte capacity (0 defaults to 4096, up to 32768 for 256 packages). |
| `outCount` | Receives the number of installed package records written. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### HandlePkgPackLocal

```csharp
public static int HandlePkgPackLocal(
    ulong callerDirEp,
    ulong dirRingVaddr,
    ulong exeBytes,
    ulong kindAndCaps,
    ulong serviceTag,
    ulong name0,
    ulong name1,
    out ulong outArchiveLen
)
```

Handles `DirOpPkgPackLocal`, signing a caller-transferred PE32+ executable into a Tier-3 `.bpkg` archive using `/system/keys/local-dev.seed`.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling privileged client's SUP.DIR endpoint handle. |
| `dirRingVaddr` | Calling privileged client's SUP.DIR session ring virtual base address. |
| `exeBytes` | Exact byte length of the source PE32+ executable (`arg0`). |
| `kindAndCaps` | Packed package kind (low 32) and capability bitmask (high 32) (`arg1`). |
| `serviceTag` | Optional 8-byte ASCII service tag (`arg2`). |
| `name0` | Byte offset of `local.<name>` package ID inside &lt;paramref name="dirRingVaddr"/&gt;. |
| `name1` | Byte length of `local.<name>` package ID. |
| `outArchiveLen` | Receives the exact generated `.bpkg` archive byte length. |

**Returns** RpcOk on success, or an explicit negative `RpcErrPkg*` error code.

### HandlePkgRemove

```csharp
public static int HandlePkgRemove(
    ulong dirRingVaddr,
    ulong name0,
    ulong name1,
    uint flags
)
```

Handles `DirOpPkgRemove`, stopping any active dynamic service, revoking capabilities, removing `/pkgs/<id>/` and grant, and optionally purging `/apps/<id>/`.

| Parameter | Description |
| --- | --- |
| `dirRingVaddr` | Calling privileged client's SUP.DIR session ring virtual base address. |
| `name0` | Byte offset of package ID inside &lt;paramref name="dirRingVaddr"/&gt;. |
| `name1` | Byte length of package ID. |
| `flags` | Request flags (`PkgFlagPurgeAppData` bit 1). |

**Returns** RpcOk on clean removal, or an explicit negative RPC error code.

### HandlePkgResolveHandler

```csharp
public static int HandlePkgResolveHandler(
    ulong dirRingVaddr,
    uint fmtCode,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Handles `DirOpPkgResolveHandler`, finding an installed package that declares &lt;paramref name="fmtCode"/&gt; in `media_types`.

| Parameter | Description |
| --- | --- |
| `dirRingVaddr` | Calling client's SUP.DIR session ring virtual base address (handler package ID is written to `+0x840`). |
| `fmtCode` | `FileFormatInspector` format code (e.g. `11` for `image/qoi`). |
| `outR0` | Receives handler package kind. |
| `outR1` | Receives handler service tag (or 0). |
| `outR2` | Receives handler signer fingerprint. |
| `outR3` | Receives byte length of the handler package ID written into `dirRingVaddr + 0x840`. |

**Returns** RpcOk when a declarative handler package is installed, or `RpcErrNotFound`.

### HandlePkgRunApp

```csharp
public static int HandlePkgRunApp(
    ulong callerDirEp,
    ulong callerDirRingVaddr,
    ulong name0,
    ulong name1,
    out ulong outExitCode,
    out ulong outStdoutLen,
    out ulong outFaultKind,
    out ulong outFaultAddr
)
```

Launches an installed foreground native `KindApp` executable in an isolated quota-bound Ring-3 task with an 8 KB shared stdio VMO, awaits exit or fault, copies output back, and revokes all resources cleanly.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Caller's SUP.DIR channel endpoint handle transferring the caller's 8 KB stdio VMO grant. |
| `callerDirRingVaddr` | Mapped 4 KB caller SUP.DIR session ring base address holding the package ID in its upper path slot. |
| `name0` | Byte offset of package ID inside &lt;paramref name="callerDirRingVaddr"/&gt;. |
| `name1` | Byte length of package ID. |
| `outExitCode` | Receives signed 32-bit exit code written by the `KindApp` (zero-extended to 64 bits). |
| `outStdoutLen` | Receives exact stdout byte length written by the `KindApp`. |
| `outFaultKind` | Receives kernel FaultKind code (or `0xDEAD071E` on 5-second timeout) when the app terminated abnormally, or 0 on normal exit. |
| `outFaultAddr` | Receives faulting virtual address on abnormal fault, or 0. |

**Returns** RpcOk when execution completed (check &lt;paramref name="outFaultKind"/&gt; and &lt;paramref name="outExitCode"/&gt;), or an explicit negative RPC error code.

### LoadInstalledAppExecutable

```csharp
public static int LoadInstalledAppExecutable(
    int pkgSlot,
    out ulong outExeRoVmo,
    out ulong outBytes
)
```

Opens a read-only executable VMO handle for an installed package's host entry binary.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package slot index. |
| `outExeRoVmo` | Receives the read-only VMO handle on success. |
| `outBytes` | Receives the executable byte length on success. |

**Returns** RpcOk on success, or a negative RPC error code.

### MintScopedAppFsSession

```csharp
public static bool MintScopedAppFsSession(
    int pkgSlot,
    out ulong outClientEp,
    out ulong outRootRingVmo,
    out ulong outClientRingGrant
)
```

Mints a subtree-locked ReadWrite FS.ROOT session rooted exclusively at `/apps/<id>` for a dynamic packaged service.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package slot index. |
| `outClientEp` | Receives the child-side scoped FS channel endpoint handle. |
| `outRootRingVmo` | Receives the temporary root ring VMO handle to close after sending &lt;paramref name="outClientRingGrant"/&gt;. |
| `outClientRingGrant` | Receives the 4 KB RW ring VMO grant to transfer to the child service. |

**Returns** True when FS.EXE accepted the scoped subtree session.

### NextLaunchSeq

```csharp
public static ulong NextLaunchSeq()
```

Allocates the next globally unique dynamic launch sequence identifier.

**Returns** Monotonic sequence identifier.

### OnFsServiceReady

```csharp
public static void OnFsServiceReady(
    ulong fsImgVmo,
    ulong fsCtrlEp,
    ulong fsCtrlRingBase,
    ulong faultEp,
    ulong seed
)
```

Detects the active host PE machine architecture, connects Supervisor's FS.ROOT session, seeds `/system/keys/`, and auto-starts verified installed services.

| Parameter | Description |
| --- | --- |
| `fsImgVmo` | Staged read-only VMO handle for FS.EXE used to read host PE machine architecture. |
| `fsCtrlEp` | Supervisor control endpoint connected to FS.EXE. |
| `fsCtrlRingBase` | Mapped virtual base address of FS.EXE's control ring. |
| `faultEp` | Supervisor fault channel endpoint handle. |
| `seed` | Deterministic boot seed. |

### Prewarm

```csharp
public static void Prewarm()
```

Touches all static buffers and cryptographic tables before qualification baseline audit capture.

### ReadRingSlice

```csharp
public static int ReadRingSlice(
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    byte[] dst,
    int maxLen
)
```

Reads a validated path/ID string from the caller's session ring upper path slot (`+0x840..+0xFFF`).

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Mapped 4 KB session ring virtual base address. |
| `name0` | Byte offset inside &lt;paramref name="ringVaddr"/&gt;. |
| `name1` | Byte length to read. |
| `dst` | Destination byte array. |
| `maxLen` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |

**Returns** Exact bytes copied, or 0 on invalid range.

### ReapClosedEndpoints

```csharp
public static void ReapClosedEndpoints()
```

Reaps any dynamic service or detached app SUP.DIR endpoint whose peer closed and unbinds it from Supervisor's Event Port.

### ResolveInstalledKindApp

```csharp
public static int ResolveInstalledKindApp(
    byte[] id,
    int idLen,
    out int outPkgSlot,
    out uint outPkgCaps
)
```

Resolves an installed `KindApp` package identifier into its table slot and granted capability bitmask.

| Parameter | Description |
| --- | --- |
| `id` | UTF-8 package ID buffer. |
| `idLen` | Exact byte length of &lt;paramref name="id"/&gt;. |
| `outPkgSlot` | Receives the resolved installed package slot index. |
| `outPkgCaps` | Receives the package's granted capability bitmask. |

**Returns** RpcOk when found and of kind `KindApp`, or a negative RPC error code.

### SetEventPort

```csharp
public static void SetEventPort(ulong portEp)
```

Registers Supervisor's Event Port endpoint and binds all currently active dynamic SUP.DIR and detached app handles.

| Parameter | Description |
| --- | --- |
| `portEp` | Supervisor Event Port endpoint handle, or 0 during teardown. |

### ShutdownAll

```csharp
public static void ShutdownAll()
```

Shuts down all running dynamic packaged services, detached apps, releases tracked VMOs, and closes Supervisor's FS.ROOT client session before FS.EXE stops.

### TryAcceptDynamicClient

```csharp
public static int TryAcceptDynamicClient(
    ulong targetServiceTag,
    ulong serverEp,
    ulong serverRingGrant,
    ulong callerCapMask
)
```

Linearly forwards a brokered client session to a running dynamic packaged service matching &lt;paramref name="targetServiceTag"/&gt;.

| Parameter | Description |
| --- | --- |
| `targetServiceTag` | 8-byte ASCII service tag. |
| `serverEp` | Server-side client channel endpoint handle. |
| `serverRingGrant` | Server-side 4 KB client session ring VMO grant. |
| `callerCapMask` | Supervisor-stamped caller capability mask passed in `arg0`. |

**Returns** RpcOk when accepted, `RpcErrPeerClosed` when registered but offline, or `RpcErrNotFound`.

### TryHandleServiceFault

```csharp
public static bool TryHandleServiceFault(ulong faultingTag)
```

Handles a Ring-0 fault notification for a dynamic packaged service by tearing it down and respawning from `/pkgs/<id>/` on BasaltFS.

| Parameter | Description |
| --- | --- |
| `faultingTag` | 64-bit launch correlation tag read from FaultRecord.FaultingTask. |

**Returns** True when &lt;paramref name="faultingTag"/&gt; matched an active dynamic service.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `AppDirRingBase` | `ulong` | Virtual base address for foreground `KindApp` filtered 4 KB SUP.DIR session ring. |
| `AppMaxFrames` | `ulong` | Default hierarchical 4 KB physical frame quota enforced on foreground `KindApp` tasks (32 MB). |
| `AppMaxHandles` | `ulong` | Default hierarchical live capability handle quota enforced on foreground `KindApp` tasks. |
| `AppMaxThreads` | `ulong` | Default hierarchical live thread quota enforced on foreground `KindApp` tasks. |
| `AppStdioChildMapBase` | `ulong` | Virtual base address for mapping Supervisor's 8 KB child `KindApp` stdio VMO. |
| `AppStdioMapBase` | `ulong` | Virtual base address for mapping the caller's 8 KB `KindApp` stdio VMO. |
| `AppTrackedHandlesBase` | `ulong` | Virtual base address for foreground `KindApp` 4 KB tracked PE section-VMO handle table. |
| `AppWaitSetBase` | `ulong` | Virtual base address for foreground `KindApp` 4 KB WaitSetWait handle-array VMO. |
| `DynCtrlRingBase` | `ulong` | Virtual base address for dynamic service 4 KB control session rings (up to 64 slots, 256 KB). |
| `DynDirPortKeyBase` | `ulong` | High-order Event Port correlation key prefix identifying dynamic service SUP.DIR endpoints. |
| `DynDirRingBase` | `ulong` | Virtual base address for dynamic service 4 KB filtered SUP.DIR rings (up to 64 slots, 256 KB). |
| `DynTrackedHandlesBase` | `ulong` | Virtual base address for the 32 KB tracked PE section-VMO handle table across up to 64 dynamic services (512 B/slot). |
| `DynTrackedVmoBytes` | `ulong` | Byte size of the tracked PE section-VMO handle table VMO (32 KB for 64 dynamic services). |
| `MaxConsecFaults` | `uint` | Maximum consecutive startup faults before halting auto-respawn on a broken dynamic service. |
| `MaxLeasedDevsPerSvc` | `int` | Maximum PCIe DeviceCap leases concurrently held by one dynamic packaged service. |
| `PkgArchiveSrcMapBase` | `ulong` | Virtual base address for temporary one-shot read-only mapping of untrusted caller VMOs during private snapshot copying (up to 32 MB). |
| `PkgScratchSmallBase` | `ulong` | Virtual base address for temporary small file and directory-list scratch mappings (up to 64 KB). |
| `PkgStreamChunkBase` | `ulong` | Virtual base address for 256 KB streamed BasaltFS extraction chunk VMO mappings. |
| `StreamExtractChunkBytes` | `ulong` | Chunk byte size for streaming large extracted `.bpkg` files (&gt; 256 KB) directly into BasaltFS write streams. |
| `SupFsClientRingBase` | `ulong` | Virtual base address for Supervisor's dedicated 4 KB FS.ROOT client session ring. |
| `_appRunInProgress` | `bool` | True while a foreground `KindApp` launch holds the shared `HandlePkgRunApp` scratch mappings. |
| `_bundleManBuf` | `byte[]` | Reusable 4,096-byte buffer for reading installed `/pkgs/<id>/manifest.json` files. |
| `_bundleParsed` | `BpkgParsedManifest` | Reusable secondary manifest container for loading installed `KindBundle` component tables from `/pkgs/<id>/manifest.json`. |
| `_depIdTmp` | `byte[]` | Reusable 48-byte dependency ID scratch buffer for checking `requires[]` entries. |
| `_dynTrackedVmo` | `ulong` | Supervisor-owned 4 KB VMO backing &lt;see cref="DynTrackedHandlesBase"/&gt;. |
| `_edSeedTmp` | `byte[]` | Reusable 57-byte local-dev Ed448 seed slice. |
| `_eventPortEp` | `ulong` | Supervisor Event Port endpoint handle used to watch dynamic service SUP.DIR channels in O(1). |
| `_faultEp` | `ulong` | Supervisor fault channel endpoint shared with ServiceBus. |
| `_fsClientEp` | `ulong` | Supervisor-owned root FS.ROOT client channel endpoint handle. |
| `_fsClientRingVmo` | `ulong` | Supervisor-owned 4 KB FS.ROOT client session ring VMO handle. |
| `_fsReqId` | `ulong` | Monotonic RPC request correlation counter for Supervisor's FS.ROOT client session. |
| `_grantBuf` | `byte[]` | Reusable 256-byte grant record serialization buffer. |
| `_hashTmp` | `byte[]` | Reusable 64-byte SHAKE256 digest staging buffer. |
| `_hostMachine` | `ushort` | Active host PE32+ machine identifier detected from FS.EXE (`0x8664` x64 or `0xAA64` ARM64). |
| `_idTmp` | `byte[]` | Reusable 64-byte package ID staging buffer. |
| `_localDevError` | `int` | Explicit RPC error code recorded by the most recent local developer key initialization attempt. |
| `_localDevPub` | `byte[]` | Reusable 2,649-byte local machine developer hybrid public key staging buffer. |
| `_localDevReady` | `bool` | True when &lt;see cref="_localDevPub"/&gt; and &lt;see cref="_localDevSeed"/&gt; are loaded from `/system/keys/`. |
| `_localDevSeed` | `byte[]` | Reusable 89-byte local machine developer private seed staging buffer (`edSeed57 \|\| mldsaSeed32`). |
| `_mlSeedTmp` | `byte[]` | Reusable 32-byte local-dev ML-DSA-87 seed slice. |
| `_newSignerPub` | `byte[]` | Reusable 2,649-byte freshly verified signer hybrid public key staging buffer. |
| `_nextDynLaunchSeq` | `ulong` | Monotonic launch sequence counter ensuring globally unique FaultRecord correlation tags across dynamic service slots. |
| `_parsed` | `BpkgParsedManifest` | Reusable parsed manifest container avoiding per-install allocations. |
| `_pathBuf` | `byte[]` | Reusable 128-byte UTF-8 path assembly buffer. |
| `_pathBuf2` | `byte[]` | Reusable 128-byte secondary UTF-8 path assembly buffer. |
| `_pinnedPub` | `byte[]` | Reusable 2,649-byte pinned publisher hybrid public key staging buffer. |
| `_pkgActive` | `uint[]` | Per-package active flag (0 or 1). |
| `_pkgAutoStart` | `uint[]` | Per-package auto-start flag (0 or 1). |
| `_pkgCap` | `int` | Current SipHeap-backed installed package table capacity (starts at 16, grows dynamically up to 256). |
| `_pkgCaps` | `uint[]` | Per-package granted capability bitmask. |
| `_pkgEntryArm64` | `byte[]` | Per-package ARM64 relative entry path pool (16 \* 48 bytes). |
| `_pkgEntryArm64Lens` | `int[]` | Per-package ARM64 entry path byte lengths. |
| `_pkgEntryX64` | `byte[]` | Per-package x64 relative entry path pool (16 \* 48 bytes). |
| `_pkgEntryX64Lens` | `int[]` | Per-package x64 entry path byte lengths. |
| `_pkgIdLens` | `int[]` | Per-package ID byte lengths. |
| `_pkgIds` | `byte[]` | Per-package ID byte pool (16 \* 48 bytes). |
| `_pkgKinds` | `uint[]` | Per-package kind (`KindService`, `KindApp`, `KindFsDriver`). |
| `_pkgMediaCounts` | `int[]` | Per-package declarative media format counts. |
| `_pkgMediaFmts` | `uint[]` | Per-package declarative media format codes (16 \* 4 slots). |
| `_pkgPubLens` | `int[]` | Per-package publisher byte lengths. |
| `_pkgPubs` | `byte[]` | Per-package publisher byte pool (16 \* 24 bytes). |
| `_pkgSignerFps` | `ulong[]` | Per-package 64-bit signer key fingerprint. |
| `_pkgSvcTags` | `ulong[]` | Per-package 8-byte ASCII service tag (0 for non-services). |
| `_pkgTiers` | `uint[]` | Per-package signing tier (`1`, `2`, `3`). |
| `_pkgVerLens` | `int[]` | Per-package version byte lengths. |
| `_pkgVers` | `byte[]` | Per-package version byte pool (16 \* 24 bytes). |
| `_prewarmed` | `bool` | True once static buffers and cryptographic tables have been prewarmed. |
| `_rootAnchor` | `byte[]` | Reusable 64-byte Tier-1 Offline Root SHAKE256-512 anchor buffer. |
| `_seed` | `ulong` | Boot seed retained for deterministic first-boot local-dev key derivation. |
| `_svcActive` | `uint[]` | Per-dynamic-service active slot flag (0 or 1). |
| `_svcAppFsRingVmo` | `ulong[]` | Per-dynamic-service 4 KB scoped `/apps/<id>` FS.ROOT ring VMO root handle (0 when `storage.app` not granted). |
| `_svcBootRingVmo` | `ulong[]` | Per-dynamic-service bootstrap channel backing ring VMO handle. |
| `_svcCap` | `int` | Current SipHeap-backed dynamic service table capacity (starts at 8, grows dynamically up to 64). |
| `_svcCaps` | `uint[]` | Per-dynamic-service granted capability bitmask enforced on its SUP.DIR endpoint. |
| `_svcCompIdx` | `int[]` | Per-dynamic-service bundle component index (-1 for single-component packages, 0..3 for `KindBundle` components). |
| `_svcConsecFaults` | `uint[]` | Per-dynamic-service consecutive fault count before healthy ready. |
| `_svcCtrlEp` | `ulong[]` | Per-dynamic-service control channel endpoint handle. |
| `_svcCtrlRingVmo` | `ulong[]` | Per-dynamic-service 4 KB control session ring VMO handle. |
| `_svcDirRingVmo` | `ulong[]` | Per-dynamic-service 4 KB filtered SUP.DIR ring VMO handle. |
| `_svcDirSupEp` | `ulong[]` | Per-dynamic-service supervisor-side filtered SUP.DIR endpoint handle. |
| `_svcHealthy` | `uint[]` | Per-dynamic-service healthy status flag (0 or 1). |
| `_svcLaunchTag` | `ulong[]` | Per-dynamic-service launch correlation tag delivered in FaultRecord.FaultingTask. |
| `_svcLeasedRootCaps` | `ulong[]` | Root PCIe DeviceCap handles currently leased to dynamic services (`_svcCap * MaxLeasedDevsPerSvc`). |
| `_svcPkgIdx` | `int[]` | Per-dynamic-service index into the installed package table. |
| `_svcRestarts` | `uint[]` | Per-dynamic-service cumulative restart counter. |
| `_svcSessions` | `uint[]` | Per-dynamic-service cumulative brokered client session count. |
| `_svcTag` | `ulong[]` | Per-dynamic-service 8-byte ASCII service tag. |
| `_svcTask` | `ulong[]` | Per-dynamic-service task capability handle. |
| `_svcThread` | `ulong[]` | Per-dynamic-service primary thread capability handle. |
| `_svcTrackedCount` | `ulong[]` | Per-dynamic-service count of tracked PE32+ section VMO handles. |

[AppendLiteral](#appendliteral) / [AppendPool](#appendpool) / [AppendSlice](#appendslice) / [ApplyPendingPackageTransaction](#applypendingpackagetransaction) / [BuildPackageTxRecord](#buildpackagetxrecord) / [CleanupAppRunResources](#cleanupapprunresources) / [CleanupPartialDynamicResources](#cleanuppartialdynamicresources) / [CleanupStageArtifacts](#cleanupstageartifacts) / [CleanupStrayDirEntries](#cleanupstraydirentries) / [ClearDirectoryRecursive](#cleardirectoryrecursive) / [CloseFsClientSession](#closefsclientsession) / [ComputeCrc32Arr](#computecrc32arr) / [CopyFromPool](#copyfrompool) / [CopySliceToPool](#copyslicetopool) / [CopyToPool](#copytopool) / [DeriveLocalDevPublicKey](#derivelocaldevpublickey) / [DeserializeGrantIntoSlot](#deserializegrantintoslot) / [DetectHostMachine](#detecthostmachine) / [DiscoverInstalledPackagesOnFs](#discoverinstalledpackagesonfs) / [DrainFilteredDirectorySlot](#drainfiltereddirectoryslot) / [DynCtrlRingVaddr](#dynctrlringvaddr) / [DynDirRingVaddr](#dyndirringvaddr) / [EndsWithGrantExt](#endswithgrantext) / [EnsureAppDirTree](#ensureappdirtree) / [EnsureChildDir](#ensurechilddir) / [EnsureChildDirLiteral](#ensurechilddirliteral) / [EnsureSystemKeysOnFs](#ensuresystemkeysonfs) / [EnsureTrackedVmo](#ensuretrackedvmo) / [EqualsIdLiteral](#equalsidliteral) / [ExtractArchiveToStageDir](#extractarchivetostagedir) / [FindDynamicServiceByPkgAndComp](#finddynamicservicebypkgandcomp) / [FindDynamicServiceByPkgIdx](#finddynamicservicebypkgidx) / [FindDynamicServiceByTag](#finddynamicservicebytag) / [FindFreeDynamicServiceSlot](#findfreedynamicserviceslot) / [FindFreePackageSlot](#findfreepackageslot) / [FindInstalledPackageSlot](#findinstalledpackageslot) / [FindPackageByServiceTag](#findpackagebyservicetag) / [FsReadFileRoVmoByInode](#fsreadfilerovmobyinode) / [FsReadSmallFileByInode](#fsreadsmallfilebyinode) / [FsRenameSlice](#fsrenameslice) / [FsRmdirSlice](#fsrmdirslice) / [FsUnlinkSlice](#fsunlinkslice) / [FsWriteBytesFile](#fswritebytesfile) / [FsWriteBytesFileSlice](#fswritebytesfileslice) / [FsWriteFromMappedMem](#fswritefrommappedmem) / [FsWriteStreamedFromMappedMem](#fswritestreamedfrommappedmem) / [GrowDynamicServiceTable](#growdynamicservicetable) / [GrowI32Array](#growi32array) / [GrowPackageTable](#growpackagetable) / [GrowU32Array](#growu32array) / [GrowU64Array](#growu64array) / [GrowU8Array](#growu8array) / [HandleDynamicAcquirePciDevice](#handledynamicacquirepcidevice) / [HandleDynamicAttachNetLink](#handledynamicattachnetlink) / [HandleDynamicOpenPkgRoot](#handledynamicopenpkgroot) / [HandleDynamicQueryPciDeviceBars](#handledynamicquerypcidevicebars) / [HandleOpenPkgRootForPkgSlot](#handleopenpkgrootforpkgslot) / [HandlePkgRunAppCore](#handlepkgrunappcore) / [HasDuplicateActivePackageSlot](#hasduplicateactivepackageslot) / [IsDynamicServiceTagActive](#isdynamicservicetagactive) / [IsLegacyDeterministicDevSeed](#islegacydeterministicdevseed) / [IsPackageReferencedByActiveService](#ispackagereferencedbyactiveservice) / [IsPciClassFilterAllowedByCaps](#ispciclassfilterallowedbycaps) / [IsRootDevCapLeasedToDynamic](#isrootdevcapleasedtodynamic) / [IsRootDevCapLeasedToSlot](#isrootdevcapleasedtoslot) / [IsServiceConnectAllowedByCaps](#isserviceconnectallowedbycaps) / [LoadInstalledBundleManifest](#loadinstalledbundlemanifest) / [LookupBundleComponentEntryInode](#lookupbundlecomponententryinode) / [LookupChildLiteral](#lookupchildliteral) / [LookupChildSlice](#lookupchildslice) / [LookupInstalledEntryInode](#lookupinstalledentryinode) / [LookupPathLiteral](#lookuppathliteral) / [LookupPathSlice](#lookuppathslice) / [LookupPathSliceDetailed](#lookuppathslicedetailed) / [NextFsReqId](#nextfsreqid) / [OpenSupervisorFsClientSession](#opensupervisorfsclientsession) / [ReadPublisherKeyOnFs](#readpublisherkeyonfs) / [ReadTier1StampOnFs](#readtier1stamponfs) / [ReadU16LeArr](#readu16learr) / [ReadU32LeArr](#readu32learr) / [RecoverPendingPackageTransactionOnFs](#recoverpendingpackagetransactiononfs) / [RemovePackageFilesOnFs](#removepackagefilesonfs) / [ResolveHostEntryIndex](#resolvehostentryindex) / [SerializeGrantFromParsed](#serializegrantfromparsed) / [SerializeGrantFromSlot](#serializegrantfromslot) / [SnapshotCallerVmoToPrivate](#snapshotcallervmotoprivate) / [StartBundleComponentForPkg](#startbundlecomponentforpkg) / [StartBundleComponentFromParsed](#startbundlecomponentfromparsed) / [StartDynamicServiceForPkg](#startdynamicserviceforpkg) / [StartDynamicServiceWithParams](#startdynamicservicewithparams) / [StartDynamicServicesForPkg](#startdynamicservicesforpkg) / [StopAllDynamicServicesForPkg](#stopalldynamicservicesforpkg) / [StopDynamicServiceSlot](#stopdynamicserviceslot) / [StoreParsedManifestInSlot](#storeparsedmanifestinslot) / [SyncFsVolume](#syncfsvolume) / [TryLoadVerifiedGrantAtBoot](#tryloadverifiedgrantatboot) / [ValidateBundleComponentEntries](#validatebundlecomponententries) / [ValidateEntryPeHeader](#validateentrypeheader) / [VerifyAndInstallMappedArchive](#verifyandinstallmappedarchive) / [VerifyInstalledPackageSignatureOnFs](#verifyinstalledpackagesignatureonfs) / [VerifyRequiresInstalled](#verifyrequiresinstalled) / [WriteGrantRecordOnFs](#writegrantrecordonfs) / [WriteMemFromPool](#writememfrompool) / [WritePkgTxJournal](#writepkgtxjournal) / [WritePublisherKeyOnFs](#writepublisherkeyonfs) / [WriteTier1StampOnFs](#writetier1stamponfs) / [WriteU16LeArr](#writeu16learr) / [WriteU32LeArr](#writeu32learr)

### AppendLiteral

```csharp
private static void AppendLiteral(byte[] dst, ref int len, int maxLen, string lit)
```

Appends an ASCII literal into a bounded path buffer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte buffer. |
| `len` | Current length updated in place. |
| `maxLen` | Maximum byte capacity. |
| `lit` | ASCII literal string. |

### AppendPool

```csharp
private static void AppendPool(
    byte[] dst,
    ref int len,
    int maxLen,
    byte[] pool,
    int poolOff,
    int count
)
```

Appends bytes from a flat pool into a bounded path buffer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte buffer. |
| `len` | Current length updated in place. |
| `maxLen` | Maximum byte capacity. |
| `pool` | Source byte pool. |
| `poolOff` | Starting offset in &lt;paramref name="pool"/&gt;. |
| `count` | Byte count to append. |

### AppendSlice

```csharp
private static void AppendSlice(
    byte[] dst,
    ref int len,
    int maxLen,
    byte[] src,
    int off,
    int count
)
```

Appends a byte slice into a bounded path buffer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte buffer. |
| `len` | Current length updated in place. |
| `maxLen` | Maximum byte capacity. |
| `src` | Source byte buffer. |
| `off` | Starting offset in &lt;paramref name="src"/&gt;. |
| `count` | Byte count to append. |

### ApplyPendingPackageTransaction

```csharp
private static bool ApplyPendingPackageTransaction(
    uint txFlags,
    byte[] id,
    int idLen,
    byte[] pub,
    int pubLen
)
```

Applies a committed package transaction by swapping `/pkgs/.stage.<id>` into `/pkgs/<id>` and atomically promoting staged trust files.

| Parameter | Description |
| --- | --- |
| `txFlags` | Bitmask (`1` = publisher key staged, `2` = tier1 stamp staged). |
| `id` | Package ID bytes. |
| `idLen` | Package ID byte length. |
| `pub` | Publisher prefix bytes. |
| `pubLen` | Publisher prefix byte length. |

**Returns** True when the package directory, trust metadata, and journal cleanup completed cleanly.

### BuildPackageTxRecord

```csharp
private static void BuildPackageTxRecord(
    byte[] dst144,
    uint txFlags,
    ulong tier1Stamp,
    byte[] id,
    int idLen,
    byte[] pub,
    int pubLen
)
```

Encodes the 144-byte CRC-32-protected `/system/services/.pkgtx.bin` commit record.

| Parameter | Description |
| --- | --- |
| `dst144` | Destination 144-byte buffer. |
| `txFlags` | Bitmask (`1` = publisher key staged, `2` = tier1 stamp staged). |
| `tier1Stamp` | Staged Tier-1 UNIX timestamp. |
| `id` | Package ID bytes. |
| `idLen` | Package ID byte length. |
| `pub` | Publisher prefix bytes. |
| `pubLen` | Publisher prefix byte length. |

### CleanupAppRunResources

```csharp
private static void CleanupAppRunResources(
    ulong taskCap,
    ulong threadCap,
    ulong supBootEp,
    ulong bootRingVmo,
    ulong trackedCount,
    ulong trackedVmo,
    ulong waitVmo,
    ulong dirRingVmo,
    ulong supDirEp,
    ulong childDirEp,
    ulong dirRingGrant,
    ulong appStdioVmo,
    ulong childStdioGrant,
    ulong scopedAppEp,
    ulong scopedAppRingVmo,
    ulong scopedAppRingGrant
)
```

Revokes and unmaps every task, thread, channel, and VMO resource allocated for one foreground `KindApp` run.

| Parameter | Description |
| --- | --- |
| `taskCap` | Child task capability handle, or 0. |
| `threadCap` | Child thread capability handle, or 0. |
| `supBootEp` | Supervisor bootstrap channel endpoint handle, or 0. |
| `bootRingVmo` | Bootstrap channel ring VMO handle, or 0. |
| `trackedCount` | Number of tracked PE section VMOs recorded at &lt;see cref="AppTrackedHandlesBase"/&gt;. |
| `trackedVmo` | 4 KB tracked-handles VMO handle, or 0. |
| `waitVmo` | 4 KB WaitSetWait VMO handle, or 0. |
| `dirRingVmo` | Filtered SUP.DIR ring VMO handle, or 0. |
| `supDirEp` | Supervisor filtered SUP.DIR endpoint handle, or 0. |
| `childDirEp` | Unsent child SUP.DIR endpoint handle, or 0. |
| `dirRingGrant` | Unsent child SUP.DIR ring VMO grant, or 0. |
| `appStdioVmo` | Supervisor-owned 8 KB child stdio VMO handle, or 0. |
| `childStdioGrant` | Unsent child stdio VMO grant, or 0. |
| `scopedAppEp` | Unsent scoped app FS endpoint handle, or 0. |
| `scopedAppRingVmo` | Root scoped app FS ring VMO handle, or 0. |
| `scopedAppRingGrant` | Unsent child scoped app FS ring grant, or 0. |

### CleanupPartialDynamicResources

```csharp
private static void CleanupPartialDynamicResources(
    ulong ctrlRingVmo,
    ulong ctrlRingVaddr,
    ulong dirRingVmo,
    ulong dirRingVaddr,
    ulong supDirEp,
    ulong childDirEp,
    ulong ctrlGrant,
    ulong dirGrant
)
```

Releases partially created control/directory VMOs and endpoints if dynamic service launch aborts early.

| Parameter | Description |
| --- | --- |
| `ctrlRingVmo` | Control ring VMO handle, or 0. |
| `ctrlRingVaddr` | Mapped control ring address. |
| `dirRingVmo` | Directory ring VMO handle, or 0. |
| `dirRingVaddr` | Mapped directory ring address. |
| `supDirEp` | Supervisor directory endpoint, or 0. |
| `childDirEp` | Child directory endpoint, or 0. |
| `ctrlGrant` | Control ring VMO grant, or 0. |
| `dirGrant` | Directory ring VMO grant, or 0. |

### CleanupStageArtifacts

```csharp
private static void CleanupStageArtifacts(
    byte[] id,
    int idLen,
    byte[] pub,
    int pubLen,
    uint txFlags
)
```

Removes temporary staging directory and trust `.tmp` files after an aborted pre-commit installation.

| Parameter | Description |
| --- | --- |
| `id` | Package ID bytes. |
| `idLen` | Package ID byte length. |
| `pub` | Publisher prefix bytes. |
| `pubLen` | Publisher prefix byte length. |
| `txFlags` | Bitmask of staged optional trust files (`1` = publisher key, `2` = tier1 stamp). |

### CleanupStrayDirEntries

```csharp
private static void CleanupStrayDirEntries(
    uint parentInode,
    string prefix,
    string suffix,
    bool isDir
)
```

Removes stray entries inside &lt;paramref name="parentInode"/&gt; matching an optional prefix and suffix.

| Parameter | Description |
| --- | --- |
| `parentInode` | Directory inode to scan. |
| `prefix` | Required filename prefix (empty matches all). |
| `suffix` | Required filename suffix (empty matches all). |
| `isDir` | True to remove subdirectories recursively, false to unlink regular files. |

### ClearDirectoryRecursive

```csharp
private static void ClearDirectoryRecursive(uint dirInode, int maxDepth)
```

Recursively deletes all files and subdirectories inside &lt;paramref name="dirInode"/&gt; up to &lt;paramref name="maxDepth"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirInode` | Target BasaltFS directory inode. |
| `maxDepth` | Remaining recursion depth guard. |

### CloseFsClientSession

```csharp
private static void CloseFsClientSession()
```

Closes Supervisor's root FS.ROOT client session endpoint and unmaps its ring VMO.

### ComputeCrc32Arr

```csharp
private static uint ComputeCrc32Arr(byte[] buf, int byteLen)
```

Computes IEEE 802.3 CRC-32 over &lt;paramref name="byteLen"/&gt; bytes in &lt;paramref name="buf"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `byteLen` | Exact byte length to checksum. |

**Returns** Computed 32-bit CRC-32 checksum.

### CopyFromPool

```csharp
private static void CopyFromPool(
    byte[] dst,
    int dstOff,
    byte[] pool,
    int poolOff,
    int len
)
```

Copies bytes from a pool slot into a destination byte array at &lt;paramref name="dstOff"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |
| `pool` | Source byte pool array. |
| `poolOff` | Starting offset in &lt;paramref name="pool"/&gt;. |
| `len` | Byte length to copy. |

### CopySliceToPool

```csharp
private static void CopySliceToPool(
    byte[] pool,
    int poolOff,
    byte[] src,
    int srcOff,
    int len
)
```

Copies bytes from a slice offset into a pool slot.

| Parameter | Description |
| --- | --- |
| `pool` | Destination pool array. |
| `poolOff` | Starting slot offset. |
| `src` | Source byte array. |
| `srcOff` | Starting offset in &lt;paramref name="src"/&gt;. |
| `len` | Byte length to copy. |

### CopyToPool

```csharp
private static void CopyToPool(
    byte[] pool,
    int poolOff,
    byte[] src,
    int len,
    int stride
)
```

Copies bytes from a slice into a fixed-stride pool slot, zero-padding remainder.

| Parameter | Description |
| --- | --- |
| `pool` | Destination pool array. |
| `poolOff` | Starting slot offset in &lt;paramref name="pool"/&gt;. |
| `src` | Source byte array. |
| `len` | Valid byte length to copy. |
| `stride` | Total slot width in bytes. |

### DeriveLocalDevPublicKey

```csharp
private static void DeriveLocalDevPublicKey(byte[] seed, byte[] outPub)
```

Derives the Ed448 + ML-DSA-87 hybrid public key from &lt;paramref name="seed"/&gt; into &lt;paramref name="outPub"/&gt;.

| Parameter | Description |
| --- | --- |
| `seed` | 89-byte local developer seed. |
| `outPub` | Destination 2,649-byte hybrid public key buffer. |

### DeserializeGrantIntoSlot

```csharp
private static bool DeserializeGrantIntoSlot(int slot, byte[] src256)
```

Deserializes a 256-byte `PKGGRNT1` grant buffer into package table &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Destination package table slot index. |
| `src256` | Source 256-byte grant buffer. |

**Returns** True when the grant magic and field bounds are valid.

### DetectHostMachine

```csharp
private static void DetectHostMachine(ulong fsImgVmo)
```

Detects the active host PE32+ machine field (`0x8664` or `0xAA64`) by inspecting the staged FS.EXE PE header.

| Parameter | Description |
| --- | --- |
| `fsImgVmo` | Staged read-only VMO handle for FS.EXE. |

### DiscoverInstalledPackagesOnFs

```csharp
private static void DiscoverInstalledPackagesOnFs()
```

Scans `/system/services/*.grant` on cold boot, verifies `/pkgs/<id>/signature.sig` against `/system/keys/`, and auto-starts verified services.

### DrainFilteredDirectorySlot

```csharp
private static bool DrainFilteredDirectorySlot(int slot)
```

Drains all requests on one dynamic service's filtered SUP.DIR endpoint, denying any service connection outside `_svcCaps[slot]`.

| Parameter | Description |
| --- | --- |
| `slot` | Active dynamic service slot index (0..7). |

**Returns** True when at least one request was processed.

### DynCtrlRingVaddr

```csharp
private static ulong DynCtrlRingVaddr(int slot)
```

Returns the mapped control ring virtual base address for dynamic service &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Dynamic service slot index (0..7). |

**Returns** 4 KB-aligned virtual base address.

### DynDirRingVaddr

```csharp
private static ulong DynDirRingVaddr(int slot)
```

Returns the mapped filtered SUP.DIR ring virtual base address for dynamic service &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Dynamic service slot index (0..7). |

**Returns** 4 KB-aligned virtual base address.

### EndsWithGrantExt

```csharp
private static bool EndsWithGrantExt(ulong addr, int len)
```

Returns true when a mapped UTF-8 filename ends with ASCII `.grant`.

| Parameter | Description |
| --- | --- |
| `addr` | Mapped virtual address of filename bytes. |
| `len` | Byte length of filename. |

**Returns** True when the suffix equals `.grant`.

### EnsureAppDirTree

```csharp
private static uint EnsureAppDirTree(byte[] idBuf, int idOff, int idLen)
```

Ensures `/apps/<id>`, `/apps/<id>/config`, `/apps/<id>/data`, and `/apps/<id>/cache` exist and returns `/apps/<id>`'s inode.

| Parameter | Description |
| --- | --- |
| `idBuf` | Package ID byte buffer. |
| `idOff` | Starting offset in &lt;paramref name="idBuf"/&gt;. |
| `idLen` | Byte length of package ID. |

**Returns** Inode of `/apps/<id>`, or 0 on error.

### EnsureChildDir

```csharp
private static uint EnsureChildDir(uint parentInode, byte[] buf, int off, int len)
```

Ensures a child subdirectory by byte slice exists under &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `buf` | Subdirectory name buffer. |
| `off` | Starting offset. |
| `len` | Name byte length. |

**Returns** Existing or newly created subdirectory inode, or 0 on error.

### EnsureChildDirLiteral

```csharp
private static uint EnsureChildDirLiteral(uint parentInode, string nameLit)
```

Ensures a child subdirectory by literal name exists under &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `nameLit` | Subdirectory name literal. |

**Returns** Existing or newly created subdirectory inode, or 0 on error.

### EnsureSystemKeysOnFs

```csharp
private static void EnsureSystemKeysOnFs()
```

Ensures `/system/keys/root.pub`, `/system/keys/tier1.stamp`, and unique hardware-entropy `/system/keys/local-dev.{seed,pub}` exist on BasaltFS.

### EnsureTrackedVmo

```csharp
private static bool EnsureTrackedVmo()
```

Ensures the 32 KB VMO backing &lt;see cref="DynTrackedHandlesBase"/&gt; is allocated and mapped.

**Returns** True when &lt;see cref="_dynTrackedVmo"/&gt; is ready.

### EqualsIdLiteral

```csharp
private static bool EqualsIdLiteral(byte[] buf, int len, string lit)
```

Returns true when bytes `buf[0..len]` exactly match ASCII literal &lt;paramref name="lit"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Source ASCII byte array. |
| `len` | Valid byte length inside &lt;paramref name="buf"/&gt;. |
| `lit` | Expected ASCII string literal. |

**Returns** True on exact length and byte match.

### ExtractArchiveToStageDir

```csharp
private static bool ExtractArchiveToStageDir(
    ulong baseAddr,
    BpkgParsedManifest parsed
)
```

Extracts &lt;paramref name="parsed"/&gt; into staging directory `/pkgs/.stage.<id>/`, verifies manifest and signature files, and leaves any active `/pkgs/<id>/` untouched.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped `.bpkg` archive base address. |
| `parsed` | Validated archive manifest header. |

**Returns** True when all archive files and `/apps/<id>/` were staged cleanly.

### FindDynamicServiceByPkgAndComp

```csharp
private static int FindDynamicServiceByPkgAndComp(int pkgIdx, int compIdx)
```

Locates the active dynamic service slot matching both &lt;paramref name="pkgIdx"/&gt; and &lt;paramref name="compIdx"/&gt;.

| Parameter | Description |
| --- | --- |
| `pkgIdx` | Installed package table index. |
| `compIdx` | Bundle component index (-1 for single-component packages). |

**Returns** Dynamic service slot index, or -1 when not running.

### FindDynamicServiceByPkgIdx

```csharp
private static int FindDynamicServiceByPkgIdx(int pkgIdx)
```

Finds an active dynamic service slot matching &lt;paramref name="pkgIdx"/&gt;, or returns -1.

| Parameter | Description |
| --- | --- |
| `pkgIdx` | Installed package table index. |

**Returns** Dynamic service slot index, or -1.

### FindDynamicServiceByTag

```csharp
private static int FindDynamicServiceByTag(ulong serviceTag)
```

Finds an active dynamic service slot matching &lt;paramref name="serviceTag"/&gt;, or returns -1.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte ASCII service tag. |

**Returns** Dynamic service slot index, or -1.

### FindFreeDynamicServiceSlot

```csharp
private static int FindFreeDynamicServiceSlot()
```

Returns the first unused dynamic service slot index, dynamically growing SipHeap-backed service tables up to &lt;see cref="MaxScaledDynServices"/&gt; when full.

**Returns** Free slot index, or -1 if &lt;see cref="MaxScaledDynServices"/&gt; is reached.

### FindFreePackageSlot

```csharp
private static int FindFreePackageSlot()
```

Returns the first unused installed package slot index, dynamically growing SipHeap-backed package tables up to &lt;see cref="MaxScaledPackages"/&gt; when full.

**Returns** Free slot index, or -1 if &lt;see cref="MaxScaledPackages"/&gt; is reached.

### FindInstalledPackageSlot

```csharp
private static int FindInstalledPackageSlot(byte[] id, int idLen)
```

Finds an installed package slot matching &lt;paramref name="id"/&gt;, or returns -1.

| Parameter | Description |
| --- | --- |
| `id` | Package ID byte buffer. |
| `idLen` | Package ID byte length. |

**Returns** Slot index (0..15), or -1 if not found.

### FindPackageByServiceTag

```csharp
private static int FindPackageByServiceTag(ulong serviceTag)
```

Finds an installed package declaring &lt;paramref name="serviceTag"/&gt;, or returns -1.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte ASCII service tag. |

**Returns** Slot index, or -1 if absent.

### FsReadFileRoVmoByInode

```csharp
private static bool FsReadFileRoVmoByInode(
    uint fileInode,
    out ulong outRoVmo,
    out ulong outBytes
)
```

Opens a file by inode from FS.ROOT and receives its read-only page-cache VMO grant.

| Parameter | Description |
| --- | --- |
| `fileInode` | Regular file inode ID. |
| `outRoVmo` | Receives the read-only VMO handle (caller must revoke). |
| `outBytes` | Receives exact file byte length. |

**Returns** True on success.

### FsReadSmallFileByInode

```csharp
private static bool FsReadSmallFileByInode(
    uint fileInode,
    byte[] dst,
    int maxLen,
    out int outReadLen
)
```

Reads a small file (up to &lt;paramref name="maxLen"/&gt; &lt;= 64 KB) by inode into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `fileInode` | Regular file inode ID. |
| `dst` | Destination byte array. |
| `maxLen` | Maximum bytes writable to &lt;paramref name="dst"/&gt;. |
| `outReadLen` | Receives exact byte count read. |

**Returns** True on success.

### FsRenameSlice

```csharp
private static bool FsRenameSlice(
    uint srcInode,
    uint dstParentInode,
    byte[] dstBuf,
    int dstOff,
    int dstLen,
    bool replaceExisting
)
```

Atomically renames or moves &lt;paramref name="srcInode"/&gt; into &lt;paramref name="dstParentInode"/&gt; under the slice name in &lt;paramref name="dstBuf"/&gt;.

| Parameter | Description |
| --- | --- |
| `srcInode` | Existing file or directory inode ID. |
| `dstParentInode` | Destination parent directory inode ID. |
| `dstBuf` | Destination leaf name buffer. |
| `dstOff` | Starting offset of leaf name. |
| `dstLen` | Byte length of leaf name. |
| `replaceExisting` | True to set `FsFlagReplaceExisting` when overwriting a regular file. |

**Returns** True on success.

### FsRmdirSlice

```csharp
private static bool FsRmdirSlice(uint parentInode, byte[] buf, int off, int len)
```

Removes an empty child directory by slice name under &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `buf` | Directory name byte buffer. |
| `off` | Starting offset. |
| `len` | Name byte length. |

**Returns** True on success.

### FsUnlinkSlice

```csharp
private static bool FsUnlinkSlice(uint parentInode, byte[] buf, int off, int len)
```

Unlinks a child file by slice name under &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `buf` | Filename byte buffer. |
| `off` | Starting offset. |
| `len` | Filename byte length. |

**Returns** True on success.

### FsWriteBytesFile

```csharp
private static bool FsWriteBytesFile(
    uint parentInode,
    string nameLit,
    byte[] data,
    int len
)
```

Writes a small byte array to a named child file under &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `nameLit` | Filename literal. |
| `data` | Source data bytes. |
| `len` | Exact byte length to write. |

**Returns** True when written cleanly.

### FsWriteBytesFileSlice

```csharp
private static bool FsWriteBytesFileSlice(
    uint parentInode,
    byte[] nameBuf,
    int nameOff,
    int nameLen,
    byte[] data,
    int dataLen
)
```

Writes a byte array (up to 64 KB) to a child filename slice under &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `nameBuf` | Filename byte buffer. |
| `nameOff` | Starting offset of filename. |
| `nameLen` | Filename byte length. |
| `data` | Source data bytes. |
| `dataLen` | Exact byte length to write. |

**Returns** True when written cleanly.

### FsWriteFromMappedMem

```csharp
private static bool FsWriteFromMappedMem(
    uint parentInode,
    byte[] nameBuf,
    int nameOff,
    int nameLen,
    ulong srcAddr,
    ulong dataLen
)
```

Writes a file directly from mapped virtual memory (streaming via BasaltFS write streams for files &gt; 256 KB, supporting up to 32 MB) into &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `nameBuf` | Filename byte buffer. |
| `nameOff` | Starting offset of filename. |
| `nameLen` | Filename byte length. |
| `srcAddr` | Mapped readable source address inside `.bpkg` archive. |
| `dataLen` | Exact byte length to write. |

**Returns** True when written cleanly.

### FsWriteStreamedFromMappedMem

```csharp
private static bool FsWriteStreamedFromMappedMem(
    uint parentInode,
    byte[] nameBuf,
    int nameOff,
    int nameLen,
    ulong srcAddr,
    ulong dataLen
)
```

Streams a large file (&gt; 256 KB, up to 32 MB) from mapped archive memory into BasaltFS using bounded 256 KB `FsOpWriteStreamChunk` batches.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `nameBuf` | Filename byte buffer. |
| `nameOff` | Starting offset of filename. |
| `nameLen` | Filename byte length. |
| `srcAddr` | Mapped readable source virtual address. |
| `dataLen` | Exact byte length to stream. |

**Returns** True when opened, streamed, and committed cleanly.

### GrowDynamicServiceTable

```csharp
private static bool GrowDynamicServiceTable()
```

Doubles the SipHeap-backed dynamic service tables up to &lt;see cref="MaxScaledDynServices"/&gt;, copying live slots and releasing old arrays.

**Returns** True when table capacity increased.

### GrowI32Array

```csharp
private static int[] GrowI32Array(int[] oldArr, int oldLen, int newLen)
```

Reallocates an `int32[]` buffer on SipHeap from &lt;paramref name="oldLen"/&gt; to &lt;paramref name="newLen"/&gt; and releases the old buffer.

| Parameter | Description |
| --- | --- |
| `oldArr` | Existing source array. |
| `oldLen` | Number of elements to copy. |
| `newLen` | New element count. |

**Returns** Newly allocated SipHeap array.

### GrowPackageTable

```csharp
private static bool GrowPackageTable()
```

Doubles the SipHeap-backed installed package tables up to &lt;see cref="MaxScaledPackages"/&gt;, copying live records and releasing old arrays.

**Returns** True when table capacity increased.

### GrowU32Array

```csharp
private static uint[] GrowU32Array(uint[] oldArr, int oldLen, int newLen)
```

Reallocates a `uint32[]` buffer on SipHeap from &lt;paramref name="oldLen"/&gt; to &lt;paramref name="newLen"/&gt; and releases the old buffer.

| Parameter | Description |
| --- | --- |
| `oldArr` | Existing source array. |
| `oldLen` | Number of elements to copy. |
| `newLen` | New element count. |

**Returns** Newly allocated SipHeap array.

### GrowU64Array

```csharp
private static ulong[] GrowU64Array(ulong[] oldArr, int oldLen, int newLen)
```

Reallocates a `uint64[]` buffer on SipHeap from &lt;paramref name="oldLen"/&gt; to &lt;paramref name="newLen"/&gt; and releases the old buffer.

| Parameter | Description |
| --- | --- |
| `oldArr` | Existing source array. |
| `oldLen` | Number of elements to copy. |
| `newLen` | New element count. |

**Returns** Newly allocated SipHeap array.

### GrowU8Array

```csharp
private static byte[] GrowU8Array(byte[] oldArr, int oldLen, int newLen)
```

Reallocates a `uint8[]` buffer on SipHeap from &lt;paramref name="oldLen"/&gt; to &lt;paramref name="newLen"/&gt; and releases the old buffer.

| Parameter | Description |
| --- | --- |
| `oldArr` | Existing source array. |
| `oldLen` | Number of elements to copy. |
| `newLen` | New element count. |

**Returns** Newly allocated SipHeap array.

### HandleDynamicAcquirePciDevice

```csharp
private static int HandleDynamicAcquirePciDevice(
    int slot,
    ulong dirEp,
    uint grantedCaps,
    uint matchFlags,
    ulong vidDidFilter,
    ulong classFilterArg,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Leases an unclaimed PCIe DeviceCap from BasaltBootInfo to an authorized dynamic packaged service and tracks it for automatic fault or stop revocation.

| Parameter | Description |
| --- | --- |
| `slot` | Active dynamic service slot index (0..7). |
| `dirEp` | Supervisor-side filtered SUP.DIR channel endpoint for &lt;paramref name="slot"/&gt;. |
| `grantedCaps` | Static capability bitmask granted to &lt;paramref name="slot"/&gt;. |
| `matchFlags` | Class matching granularity (`0`=exact 24-bit class, `1`=16-bit class/subclass, `2`=8-bit base class). |
| `vidDidFilter` | Optional packed `(deviceId << 16) \| vendorId` filter, or 0 to match any vendor/device. |
| `classFilterArg` | Requested 24-bit PCI Class/SubClass/ProgIf filter value. |
| `outR0` | Receives packed `(bdf << 32) \| (deviceId << 16) \| vendorId`. |
| `outR1` | Receives packed `(msixCount << 32) \| cls24`. |
| `outR2` | Receives page-rounded BAR 0 byte length. |
| `outR3` | Receives page-rounded BAR 2 byte length. |

**Returns** RpcOk when a derived DeviceCap lease was transferred over &lt;paramref name="dirEp"/&gt;, or an explicit negative RPC error code.

### HandleDynamicAttachNetLink

```csharp
private static int HandleDynamicAttachNetLink(
    int slot,
    ulong dirEp,
    uint grantedCaps,
    ulong mac48,
    ulong vendorDeviceId
)
```

Attaches an external 128 KB L2 Ethernet packet-ring bridge onto NET.EXE for a dynamic package holding `pci.network`.

| Parameter | Description |
| --- | --- |
| `slot` | Active dynamic service slot index (0..7). |
| `dirEp` | Supervisor-side filtered SUP.DIR channel endpoint for &lt;paramref name="slot"/&gt;. |
| `grantedCaps` | Static capability bitmask granted to &lt;paramref name="slot"/&gt;. |
| `mac48` | 48-bit Ethernet MAC address packed little-endian. |
| `vendorDeviceId` | Packed vendor and device identifier for status reporting. |

**Returns** RpcOk when NET.EXE attached the external bridge cleanly, or an explicit negative RPC error code.

### HandleDynamicOpenPkgRoot

```csharp
private static int HandleDynamicOpenPkgRoot(
    int slot,
    ulong dirEp,
    out ulong outPkgInode
)
```

Opens a strictly read-only subtree-locked FS.ROOT session rooted at the calling dynamic service's own `/pkgs/<id>/` directory.

| Parameter | Description |
| --- | --- |
| `slot` | Active dynamic service slot index (0..7). |
| `dirEp` | Supervisor-side filtered SUP.DIR channel endpoint for &lt;paramref name="slot"/&gt;. |
| `outPkgInode` | Receives the resolved `/pkgs/<id>` directory inode on success. |

**Returns** RpcOk when FS.EXE accepted the read-only scoped session, or an explicit negative RPC error code.

### HandleDynamicQueryPciDeviceBars

```csharp
private static int HandleDynamicQueryPciDeviceBars(
    int slot,
    ulong dirRingAddr,
    ulong bdfArg,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Writes all six BAR sizes, physical bases, prefetchable mask, and MSI-X exclusions for a leased PCIe device matching &lt;paramref name="bdfArg"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Active dynamic service slot index. |
| `dirRingAddr` | Mapped 4 KB filtered SUP.DIR session ring address. |
| `bdfArg` | Packed 16-bit PCI Bus/Device/Function identifier of the leased device. |
| `outR0` | Receives BAR 1 byte size. |
| `outR1` | Receives BAR 3 byte size. |
| `outR2` | Receives BAR 4 byte size. |
| `outR3` | Receives BAR 5 byte size. |

**Returns** RpcOk when metadata was written to RingPathOffset, or an explicit negative RPC error code.

### HandleOpenPkgRootForPkgSlot

```csharp
private static int HandleOpenPkgRootForPkgSlot(
    int pkgSlot,
    ulong dirEp,
    out ulong outPkgInode
)
```

Opens a strictly read-only subtree-locked FS.ROOT session rooted at `/pkgs/<id>/` for package slot &lt;paramref name="pkgSlot"/&gt;.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table slot index (0..15). |
| `dirEp` | Supervisor-side filtered SUP.DIR channel endpoint transferring client endpoint and ring grant. |
| `outPkgInode` | Receives the resolved `/pkgs/<id>` directory inode on success. |

**Returns** RpcOk when FS.EXE accepted the read-only scoped session, or an explicit negative RPC error code.

### HandlePkgRunAppCore

```csharp
private static int HandlePkgRunAppCore(
    ulong callerDirEp,
    ulong callerDirRingVaddr,
    ulong name0,
    ulong name1,
    out ulong outExitCode,
    out ulong outStdoutLen,
    out ulong outFaultKind,
    out ulong outFaultAddr
)
```

Executes one non-reentrant foreground `KindApp` launch using Supervisor's shared app stdio and directory scratch mappings.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling client's SUP.DIR endpoint handle. |
| `callerDirRingVaddr` | Calling client's SUP.DIR session ring virtual base address. |
| `name0` | Byte offset of package ID inside &lt;paramref name="callerDirRingVaddr"/&gt;. |
| `name1` | Byte length of package ID. |
| `outExitCode` | Receives signed 32-bit exit code written by the `KindApp`. |
| `outStdoutLen` | Receives exact stdout byte length written by the `KindApp`. |
| `outFaultKind` | Receives kernel FaultKind code on abnormal exit, or 0. |
| `outFaultAddr` | Receives faulting virtual address on abnormal exit, or 0. |

**Returns** RpcOk when execution completed, or a negative RPC error code.

### HasDuplicateActivePackageSlot

```csharp
private static bool HasDuplicateActivePackageSlot(int candidateSlot)
```

Returns true when another active package slot already carries the same package identifier as &lt;paramref name="candidateSlot"/&gt;.

| Parameter | Description |
| --- | --- |
| `candidateSlot` | Newly deserialized package slot index. |

**Returns** True when a duplicate package entry already exists.

### IsDynamicServiceTagActive

```csharp
private static bool IsDynamicServiceTagActive(ulong serviceTag)
```

Returns true when any active dynamic service currently exposes &lt;paramref name="serviceTag"/&gt;.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte ASCII service tag to check. |

**Returns** True when a running dynamic service already holds &lt;paramref name="serviceTag"/&gt;.

### IsLegacyDeterministicDevSeed

```csharp
private static bool IsLegacyDeterministicDevSeed(byte[] seed)
```

Checks whether a local developer seed matches all-zero or a legacy deterministic boot-seed derivation.

| Parameter | Description |
| --- | --- |
| `seed` | Seed buffer of at least `BpkgProtocol.LocalDevSeedBytes` bytes. |

**Returns** True when the seed must be replaced with a freshly generated hardware-entropy credential.

### IsPackageReferencedByActiveService

```csharp
private static bool IsPackageReferencedByActiveService(int pkgSlot)
```

Returns true when any active dynamic service slot references package slot &lt;paramref name="pkgSlot"/&gt;.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table index. |

**Returns** True when at least one running service belongs to &lt;paramref name="pkgSlot"/&gt;.

### IsPciClassFilterAllowedByCaps

```csharp
private static bool IsPciClassFilterAllowedByCaps(
    uint clsFilter,
    uint matchFlags,
    uint grantedCaps
)
```

Returns true when &lt;paramref name="grantedCaps"/&gt; authorizes requesting PCI class filter &lt;paramref name="clsFilter"/&gt;.

| Parameter | Description |
| --- | --- |
| `clsFilter` | 24-bit PCI Class/SubClass/ProgIf value. |
| `matchFlags` | Matching granularity (`0`=24-bit, `1`=16-bit, `2`=8-bit base class). |
| `grantedCaps` | Static capability bitmask granted to the calling packaged service. |

**Returns** True when the capability bit authorizes the PCI class filter.

### IsRootDevCapLeasedToDynamic

```csharp
private static bool IsRootDevCapLeasedToDynamic(ulong rootCap)
```

Returns true when &lt;paramref name="rootCap"/&gt; is already leased to any active dynamic packaged service.

| Parameter | Description |
| --- | --- |
| `rootCap` | Root PCIe DeviceCap handle from BasaltBootInfo. |

**Returns** True when already leased.

### IsRootDevCapLeasedToSlot

```csharp
private static bool IsRootDevCapLeasedToSlot(int slot, ulong rootCap)
```

Returns true when &lt;paramref name="rootCap"/&gt; is currently leased to dynamic service &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Active dynamic service slot index. |
| `rootCap` | Root PCIe DeviceCap handle from BasaltBootInfo. |

**Returns** True when leased to &lt;paramref name="slot"/&gt;.

### IsServiceConnectAllowedByCaps

```csharp
private static bool IsServiceConnectAllowedByCaps(
    ulong targetTag,
    uint grantedCaps
)
```

Returns true when &lt;paramref name="grantedCaps"/&gt; authorizes a dynamic packaged service to connect to &lt;paramref name="targetTag"/&gt;.

| Parameter | Description |
| --- | --- |
| `targetTag` | Target 8-byte ASCII service tag. |
| `grantedCaps` | Static capability bitmask granted to the calling packaged service. |

**Returns** True when the capability bit authorizes the connection.

### LoadInstalledBundleManifest

```csharp
private static bool LoadInstalledBundleManifest(int pkgSlot)
```

Reads and parses `/pkgs/<id>/manifest.json` for installed bundle &lt;paramref name="pkgSlot"/&gt; into &lt;see cref="_bundleParsed"/&gt;.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table slot index. |

**Returns** True when the bundle manifest was read and parsed cleanly.

### LookupBundleComponentEntryInode

```csharp
private static bool LookupBundleComponentEntryInode(
    int pkgSlot,
    int compIdx,
    out uint outInode,
    out ulong outBytes
)
```

Looks up the installed host executable inode for component &lt;paramref name="compIdx"/&gt; of &lt;see cref="_bundleParsed"/&gt;.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table slot index. |
| `compIdx` | Zero-based bundle component index. |
| `outInode` | Receives regular file inode on success. |
| `outBytes` | Receives exact file byte length on success. |

**Returns** True when the component executable file exists.

### LookupChildLiteral

```csharp
private static uint LookupChildLiteral(uint parentInode, string nameLit)
```

Looks up a child entry by literal name inside &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `nameLit` | Child filename literal. |

**Returns** Child inode ID, or 0 if absent.

### LookupChildSlice

```csharp
private static uint LookupChildSlice(
    uint parentInode,
    byte[] buf,
    int off,
    int len
)
```

Looks up a child entry by byte slice inside &lt;paramref name="parentInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `buf` | Child filename byte buffer. |
| `off` | Starting offset. |
| `len` | Filename byte length. |

**Returns** Child inode ID, or 0 if absent.

### LookupInstalledEntryInode

```csharp
private static bool LookupInstalledEntryInode(
    int pkgSlot,
    out uint outInode,
    out ulong outBytes
)
```

Looks up the installed host executable inode and byte length under `/pkgs/<id>/<host_entry>`.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Package table slot index. |
| `outInode` | Receives regular file inode on success. |
| `outBytes` | Receives exact file byte length on success. |

**Returns** True when the installed executable file exists.

### LookupPathLiteral

```csharp
private static uint LookupPathLiteral(string lit)
```

Looks up a path literal from BasaltFS root inode 1.

| Parameter | Description |
| --- | --- |
| `lit` | Absolute or relative UTF-8 path literal. |

**Returns** Resolved inode ID, or 0 if not found.

### LookupPathSlice

```csharp
private static uint LookupPathSlice(byte[] buf, int off, int len)
```

Looks up a UTF-8 path slice from BasaltFS root inode 1.

| Parameter | Description |
| --- | --- |
| `buf` | Path byte buffer. |
| `off` | Starting offset. |
| `len` | Path byte length. |

**Returns** Resolved inode ID, or 0 if not found.

### LookupPathSliceDetailed

```csharp
private static uint LookupPathSliceDetailed(
    byte[] buf,
    int off,
    int len,
    out uint outKind,
    out ulong outBytes
)
```

Looks up a UTF-8 path slice from BasaltFS root inode 1 and returns kind and byte length.

| Parameter | Description |
| --- | --- |
| `buf` | Path byte buffer. |
| `off` | Starting offset. |
| `len` | Path byte length. |
| `outKind` | Receives inode kind (1=dir, 2=file). |
| `outBytes` | Receives regular file byte length. |

**Returns** Resolved inode ID, or 0 if not found.

### NextFsReqId

```csharp
private static ulong NextFsReqId()
```

Allocates the next monotonic FS.ROOT request correlation identifier.

**Returns** Non-zero 64-bit request ID.

### OpenSupervisorFsClientSession

```csharp
private static bool OpenSupervisorFsClientSession(
    ulong fsCtrlEp,
    ulong fsCtrlRingBase
)
```

Opens Supervisor's own root FS.ROOT client session directly via FS.EXE's control ring.

| Parameter | Description |
| --- | --- |
| `fsCtrlEp` | Supervisor control endpoint connected to FS.EXE. |
| `fsCtrlRingBase` | Mapped virtual base address of FS.EXE's control ring. |

**Returns** True when FS.EXE accepted Supervisor's root client session.

### ReadPublisherKeyOnFs

```csharp
private static bool ReadPublisherKeyOnFs(byte[] pub, int pubLen, byte[] dst2649)
```

Reads a pinned 2,649-byte publisher hybrid public key from `/system/keys/pub-<publisher>.key`.

| Parameter | Description |
| --- | --- |
| `pub` | Publisher prefix bytes. |
| `pubLen` | Publisher byte length. |
| `dst2649` | Destination 2,649-byte buffer. |

**Returns** True when the pinned key exists and was read cleanly.

### ReadTier1StampOnFs

```csharp
private static ulong ReadTier1StampOnFs()
```

Reads `/system/keys/tier1.stamp`, returning 0 when absent.

**Returns** Stored 64-bit minimum Tier-1 UNIX timestamp.

### ReadU16LeArr

```csharp
private static ushort ReadU16LeArr(byte[] src, int off)
```

Reads a 16-bit unsigned integer in little-endian byte order from an array.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `off` | Starting byte offset. |

**Returns** Decoded 16-bit unsigned value.

### ReadU32LeArr

```csharp
private static uint ReadU32LeArr(byte[] src, int off)
```

Reads a 32-bit unsigned integer in little-endian byte order from an array.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `off` | Starting byte offset. |

**Returns** Decoded 32-bit unsigned value.

### RecoverPendingPackageTransactionOnFs

```csharp
private static void RecoverPendingPackageTransactionOnFs()
```

Replays any valid committed `/system/services/.pkgtx.bin` at boot or cleans stray pre-commit `.stage.*`, `.old.*`, and `.tmp` artifacts.

### RemovePackageFilesOnFs

```csharp
private static void RemovePackageFilesOnFs(
    byte[] id,
    int idLen,
    bool purgeAppData
)
```

Removes `/pkgs/<id>/`, `/system/services/<id>.grant`, and optionally `/apps/<id>/` from BasaltFS.

| Parameter | Description |
| --- | --- |
| `id` | Package ID byte buffer. |
| `idLen` | Byte length of &lt;paramref name="id"/&gt;. |
| `purgeAppData` | True to also delete `/apps/<id>/` mutable state. |

### ResolveHostEntryIndex

```csharp
private static int ResolveHostEntryIndex(
    ulong baseAddr,
    BpkgParsedManifest parsed
)
```

Resolves the directory entry index matching the active host architecture executable (`entry_x64` or `entry_arm64`).

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped `.bpkg` archive virtual base address. |
| `parsed` | Validated manifest metadata. |

**Returns** Directory entry index, or -1 if the host architecture binary is absent.

### SerializeGrantFromParsed

```csharp
private static void SerializeGrantFromParsed(
    BpkgParsedManifest parsed,
    byte[] dst256
)
```

Serializes validated &lt;paramref name="parsed"/&gt; manifest metadata directly into a 256-byte `PKGGRNT1` grant buffer without mutating installed table slots.

| Parameter | Description |
| --- | --- |
| `parsed` | Validated package manifest metadata. |
| `dst256` | Destination 256-byte array. |

### SerializeGrantFromSlot

```csharp
private static void SerializeGrantFromSlot(int slot, byte[] dst256)
```

Serializes installed package table &lt;paramref name="slot"/&gt; into a 256-byte `PKGGRNT1` grant buffer.

| Parameter | Description |
| --- | --- |
| `slot` | Source package table slot index. |
| `dst256` | Destination 256-byte array. |

### SnapshotCallerVmoToPrivate

```csharp
private static int SnapshotCallerVmoToPrivate(
    ulong callerVmo,
    ulong byteLen,
    ulong dstMapBase,
    out ulong outPrivateVmo
)
```

Copies &lt;paramref name="byteLen"/&gt; bytes from untrusted caller VMO &lt;paramref name="callerVmo"/&gt; into a private Supervisor-owned read-only VMO mapped at &lt;paramref name="dstMapBase"/&gt;, closing &lt;paramref name="callerVmo"/&gt; immediately to eliminate TOCTOU double-fetch races.

| Parameter | Description |
| --- | --- |
| `callerVmo` | Caller-transferred VMO capability handle (always closed by this helper). |
| `byteLen` | Exact payload byte length to snapshot. |
| `dstMapBase` | Target Ring-3 virtual base address where the private read-only snapshot remains mapped on success. |
| `outPrivateVmo` | Receives the private Supervisor-owned VMO handle on success, or 0 on error. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### StartBundleComponentForPkg

```csharp
private static bool StartBundleComponentForPkg(
    int pkgSlot,
    int compIdx,
    uint initialRestarts
)
```

Launches a single isolated component &lt;paramref name="compIdx"/&gt; from an installed `KindBundle` package.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table index. |
| `compIdx` | Zero-based bundle component index (0..3). |
| `initialRestarts` | Cumulative restart count for this component instance. |

**Returns** True when the component initialized and signaled ready.

### StartBundleComponentFromParsed

```csharp
private static bool StartBundleComponentFromParsed(
    int pkgSlot,
    int compIdx,
    uint initialRestarts
)
```

Launches component &lt;paramref name="compIdx"/&gt; using the already loaded &lt;see cref="_bundleParsed"/&gt; manifest.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table index. |
| `compIdx` | Zero-based bundle component index (0..3). |
| `initialRestarts` | Cumulative restart count. |

**Returns** True when the component initialized cleanly.

### StartDynamicServiceForPkg

```csharp
private static bool StartDynamicServiceForPkg(int pkgSlot, uint initialRestarts)
```

Launches a dynamic Ring-3 PE32+ service directly from `/pkgs/<id>/<host_entry>` on BasaltFS with filtered SUP.DIR and optional scoped `/apps/<id>` storage session.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table index. |
| `initialRestarts` | Cumulative restart count recorded for this service instance. |

**Returns** True when the dynamic service initialized and signaled ready on its control ring.

### StartDynamicServiceWithParams

```csharp
private static bool StartDynamicServiceWithParams(
    int pkgSlot,
    int compIdx,
    ulong serviceTag,
    uint svcCaps,
    uint exeInode,
    ulong exeBytes,
    uint initialRestarts
)
```

Shared isolated dynamic Ring-3 PE32+ service launcher parameterized by service tag, capability mask, and binary inode.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table index. |
| `compIdx` | Bundle component index (-1 for single-component packages, 0..3 for bundle components). |
| `serviceTag` | 8-byte ASCII service tag exposed by this task. |
| `svcCaps` | Static capability bitmask granted exclusively to this task. |
| `exeInode` | BasaltFS file inode of the PE32+ executable. |
| `exeBytes` | Exact byte length of the PE32+ executable. |
| `initialRestarts` | Cumulative restart count. |

**Returns** True when the service initialized and signaled ready.

### StartDynamicServicesForPkg

```csharp
private static bool StartDynamicServicesForPkg(int pkgSlot)
```

Launches all auto-start services belonging to installed package &lt;paramref name="pkgSlot"/&gt; (single task for `KindService`, or one isolated Ring-3 task per auto-start component for `KindBundle`).

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table index. |

**Returns** True when all eligible services started cleanly.

### StopAllDynamicServicesForPkg

```csharp
private static void StopAllDynamicServicesForPkg(int pkgSlot, bool graceful)
```

Stops every active dynamic service slot owned by installed package &lt;paramref name="pkgSlot"/&gt;.

| Parameter | Description |
| --- | --- |
| `pkgSlot` | Installed package table index. |
| `graceful` | True to send `CtrlOpShutdown` before revoking handles. |

### StopDynamicServiceSlot

```csharp
private static void StopDynamicServiceSlot(int slot, bool graceful)
```

Cleanly shuts down (when &lt;paramref name="graceful"/&gt; is true) and revokes all resources of dynamic service &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Active dynamic service slot index (0..7). |
| `graceful` | True to send `CtrlOpShutdown` and await thread exit before revoking handles. |

### StoreParsedManifestInSlot

```csharp
private static void StoreParsedManifestInSlot(int slot, BpkgParsedManifest parsed)
```

Copies parsed manifest fields into installed package table &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Target package table slot index (0..15). |
| `parsed` | Validated manifest metadata. |

### SyncFsVolume

```csharp
private static bool SyncFsVolume()
```

Flushes any pending BasaltFS Copy-on-Write package transaction cleanly to disk.

**Returns** True when FsOpSyncVolume succeeded.

### TryLoadVerifiedGrantAtBoot

```csharp
private static void TryLoadVerifiedGrantAtBoot(uint grantInode)
```

Reads one persisted `/system/services/<id>.grant`, verifies `/pkgs/<id>/signature.sig` against `/system/keys/`, registers the package, and launches if `auto_start` is set.

| Parameter | Description |
| --- | --- |
| `grantInode` | BasaltFS file inode of the 256-byte `.grant` record. |

### ValidateBundleComponentEntries

```csharp
private static bool ValidateBundleComponentEntries(
    ulong baseAddr,
    BpkgParsedManifest parsed
)
```

Validates that every component inside a `KindBundle` archive has a valid host PE32+ executable.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped `.bpkg` archive virtual base address. |
| `parsed` | Validated bundle manifest. |

**Returns** True when every component binary is present and targets &lt;see cref="_hostMachine"/&gt;.

### ValidateEntryPeHeader

```csharp
private static bool ValidateEntryPeHeader(ulong baseAddr, int entryIdx)
```

Verifies that the host entry binary inside a `.bpkg` archive is a valid PE32+ image targeting &lt;see cref="_hostMachine"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped `.bpkg` archive virtual base address. |
| `entryIdx` | Directory entry index of the host executable. |

**Returns** True when MZ/PE headers and COFF Machine match the active host architecture.

### VerifyAndInstallMappedArchive

```csharp
private static int VerifyAndInstallMappedArchive(
    ulong baseAddr,
    ulong archiveBytes,
    uint flags,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Runs full archive validation, hybrid signature verification, capability-diff check, single-folder extraction, grant persistence, and auto-start.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped readable virtual base address of the `.bpkg` archive. |
| `archiveBytes` | Exact archive byte length. |
| `flags` | Install flags (`PkgFlagApproveCapDiff`). |
| `outR0` | Receives signing tier on success, or newly requested capability bits on `RpcErrPkgCapEscalation`. |
| `outR1` | Receives package kind on success. |
| `outR2` | Receives service tag on success. |
| `outR3` | Receives granted capability bitmask on success. |

**Returns** RpcOk on success, or an explicit negative `RpcErrPkg*` error code.

### VerifyInstalledPackageSignatureOnFs

```csharp
private static bool VerifyInstalledPackageSignatureOnFs(int slot)
```

Verifies `/pkgs/<id>/signature.sig` on disk matches the pinned key in `/system/keys/` and grant signer fingerprint at cold boot.

| Parameter | Description |
| --- | --- |
| `slot` | Package table slot index. |

**Returns** True when `/pkgs/<id>/signature.sig` and host binary are intact and trusted.

### VerifyRequiresInstalled

```csharp
private static bool VerifyRequiresInstalled(BpkgParsedManifest parsed)
```

Verifies that every package identifier listed in `requires[]` is currently installed.

| Parameter | Description |
| --- | --- |
| `parsed` | Validated manifest metadata. |

**Returns** True when all required packages are installed.

### WriteGrantRecordOnFs

```csharp
private static bool WriteGrantRecordOnFs(
    byte[] id,
    int idLen,
    byte[] grant256,
    bool isTmp
)
```

Persists a 256-byte grant record to `/system/services/<id>.grant` (or `.tmp` when staged).

| Parameter | Description |
| --- | --- |
| `id` | Package ID bytes. |
| `idLen` | Package ID byte length. |
| `grant256` | 256-byte serialized grant record. |
| `isTmp` | True to write `<id>.grant.tmp` prior to transactional commit. |

**Returns** True when written to BasaltFS.

### WriteMemFromPool

```csharp
private static void WriteMemFromPool(
    ulong dstAddr,
    byte[] pool,
    int poolOff,
    int len
)
```

Copies bytes from a flat pool into mapped virtual memory.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Mapped writable virtual address. |
| `pool` | Source byte pool array. |
| `poolOff` | Starting offset in &lt;paramref name="pool"/&gt;. |
| `len` | Byte count to write. |

### WritePkgTxJournal

```csharp
private static bool WritePkgTxJournal(uint svcRoot, byte[] tx144)
```

Writes `.pkgtx.tmp`, syncs, atomically renames to `/system/services/.pkgtx.bin`, and syncs the journal commit point.

| Parameter | Description |
| --- | --- |
| `svcRoot` | Inode ID of `/system/services`. |
| `tx144` | 144-byte encoded transaction record. |

**Returns** True when the journal record was durably committed.

### WritePublisherKeyOnFs

```csharp
private static bool WritePublisherKeyOnFs(
    byte[] pub,
    int pubLen,
    byte[] key2649,
    bool isTmp
)
```

Persists a pinned or rotated 2,649-byte publisher hybrid public key into `/system/keys/pub-<publisher>.key` (or `.tmp` when staged).

| Parameter | Description |
| --- | --- |
| `pub` | Publisher prefix bytes. |
| `pubLen` | Publisher byte length. |
| `key2649` | 2,649-byte hybrid public key bytes. |
| `isTmp` | True to write `pub-<publisher>.key.tmp` prior to transactional commit. |

**Returns** True when written to BasaltFS.

### WriteTier1StampOnFs

```csharp
private static bool WriteTier1StampOnFs(ulong stamp, bool isTmp)
```

Persists the updated Tier-1 anti-rollback snapshot timestamp into `/system/keys/tier1.stamp` (or `.tmp` when staged).

| Parameter | Description |
| --- | --- |
| `stamp` | New monotonic UNIX timestamp. |
| `isTmp` | True to write `tier1.stamp.tmp` prior to transactional commit. |

**Returns** True when written to BasaltFS.

### WriteU16LeArr

```csharp
private static void WriteU16LeArr(byte[] dst, int off, ushort v)
```

Writes a 16-bit unsigned integer in little-endian byte order into an array.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `off` | Starting byte offset. |
| `v` | 16-bit unsigned value. |

### WriteU32LeArr

```csharp
private static void WriteU32LeArr(byte[] dst, int off, uint v)
```

Writes a 32-bit unsigned integer in little-endian byte order into an array.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `off` | Starting byte offset. |
| `v` | 32-bit unsigned value. |
