[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.ServiceBus`

**Declared access** `public`

Production Ring-3 capability service bus launching, brokering, supervising, respawning, and shutting down NVME.EXE, FS.EXE, and SHELL.EXE.

## Public members

[AllocCtrlReqId](#allocctrlreqid) / [BootAndVerifyServices](#bootandverifyservices) / [DrainDirectoryEndpoint](#draindirectoryendpoint) / [ForwardBrokeredClient](#forwardbrokeredclient) / [GetBootInfoVaddr](#getbootinfovaddr) / [GetHardwareCompatMask](#gethardwarecompatmask) / [GetPlatformExtVaddr](#getplatformextvaddr) / [HandleListServices](#handlelistservices) / [HandleSystemControl](#handlesystemcontrol) / [HasPendingFaultForTag](#haspendingfaultfortag) / [IsEntropyReady](#isentropyready) / [IsRootDeviceClaimedByBase](#isrootdeviceclaimedbybase) / [QueryVirtioCapsForBdf](#queryvirtiocapsforbdf) / [RunInteractiveSupervisorLoop](#runinteractivesupervisorloop) / [ShutdownAllServices](#shutdownallservices) / [StartInteractiveDesktopServices](#startinteractivedesktopservices) / [TryConsumeFaultForTag](#tryconsumefaultfortag)

### AllocCtrlReqId

```csharp
public static ulong AllocCtrlReqId()
```

Allocates the next monotonic control-RPC correlation identifier.

**Returns** Non-zero 64-bit request identifier.

### BootAndVerifyServices

```csharp
public static bool BootAndVerifyServices(
    ulong bootInfoVaddr,
    ulong serviceEp,
    ulong seed,
    ulong resultVaddr,
    out ulong outSvcBusOk,
    out ulong outFsPersistedOk,
    out ulong outShellPipesOk,
    out ulong outGpuVkOk,
    out ulong outVkCompOk,
    out ulong outFrameHash,
    out ulong outPicoElfOk,
    out ulong outPicoPeOk,
    out ulong outPicoFrameHash,
    out ulong outCRustElfOk,
    out ulong outCWin64PeOk,
    out ulong outCRustFsOk,
    out ulong outCRustFrameHash,
    out ulong outConsoleCOk,
    out ulong outConsoleRustOk,
    out ulong outConsoleHash,
    out ulong outUsbXhciOk,
    out ulong outNetIpv4Ok,
    out ulong outIoDigest,
    out ulong outDynElfCppOk,
    out ulong outWin64Dx12Ok,
    out ulong outVendorGpuOk,
    out ulong outDx12FrameHash,
    out ulong outScalePacingOk,
    out ulong outFrameP50Us,
    out ulong outFrameP99Us,
    out ulong outFrameP100Us
)
```

Boots NVME.EXE, FS.EXE, GPUDRV.EXE, COMP.EXE, and SHELL.EXE via the production service bus, verifies all storage and graphics pipelines, and leaves core services resident.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped virtual base address of BasaltBootInfo v1. |
| `serviceEp` | Supervisor root kernel service channel endpoint handle. |
| `seed` | Deterministic 64-bit boot seed. |
| `resultVaddr` | Root supervisor result telemetry VMO virtual base address for live progress breadcrumbs. |
| `outSvcBusOk` | Receives 1 when service bus brokering and driver respawns succeeded, or an error diagnostic. |
| `outFsPersistedOk` | Receives 1 when BasaltFS v2 persisted across NVMe driver respawn, or 0. |
| `outShellPipesOk` | Receives 1 when all structured G# shell capability pipelines passed, or 0. |
| `outGpuVkOk` | Receives 1 when GPU.VK virtio-gpu-pci VT-d DMA, timeline semaphores, and respawn succeeded, or an error diagnostic. |
| `outVkCompOk` | Receives 1 when UI.COMP multi-window composition and GPU crash recovery succeeded, or 0. |
| `outFrameHash` | Receives the verified 64-bit FNV-1a digest of the composited 640x480 desktop scanout frame. |
| `outPicoElfOk` | Receives 1 when Wave 3D Linux ELF64 foreign workload checks passed, or an error diagnostic. |
| `outPicoPeOk` | Receives 1 when Wave 3D Windows PE32+ foreign workload checks passed, or 0. |
| `outPicoFrameHash` | Receives the verified 64-bit FNV-1a digest of the Wave 3D two-window foreign desktop frame. |
| `outCRustElfOk` | Receives 1 when Wave 4A off-the-shelf C and Rust ELF64 workloads passed, or an error diagnostic. |
| `outCWin64PeOk` | Receives 1 when Wave 4A Win64 C + relocated DLL checks passed, or 0. |
| `outCRustFsOk` | Receives 1 when Wave 4A cold NVMe remount persistence checks passed, or 0. |
| `outCRustFrameHash` | Receives the verified 64-bit FNV-1a digest of the Wave 4A three-window desktop frame. |
| `outConsoleCOk` | Receives 1 when unmodified C qoiconv checks passed, or a diagnostic code. |
| `outConsoleRustOk` | Receives 1 when unmodified multi-threaded Rust brotli checks passed, or a diagnostic code. |
| `outConsoleHash` | Receives the combined XOR 64-bit FNV-1a digest of console codec outputs. |
| `outUsbXhciOk` | Receives 1 when Ring-3 USB xHCI HID input and compositor focus checks passed, or a diagnostic code. |
| `outNetIpv4Ok` | Receives 1 when Ring-3 VirtIO-Net IPv4/ARP/ICMP/UDP/TCP checks passed, or a diagnostic code. |
| `outIoDigest` | Receives the combined deterministic 64-bit interactive I/O verification digest. |
| `outDynElfCppOk` | Receives 1 when dynamically linked C++20 ELF64 checks passed, or a diagnostic code. |
| `outWin64Dx12Ok` | Receives 1 when Win64 multi-DLL and DirectX 12 checks passed, or a diagnostic code. |
| `outVendorGpuOk` | Receives 1 when bare-metal vendor PCIe GPU hardware VRAM blit scanout parity passed. |
| `outDx12FrameHash` | Receives the verified 64-bit FNV-1a two-window C++20 and DirectX 12 desktop frame digest. |
| `outScalePacingOk` | Receives 1 when scaled storage, multi-page NVMe PRP-list DMA, 16-window compositing, and 240-frame pacing passed. |
| `outFrameP50Us` | Receives median damage-tracked frame presentation latency in microseconds. |
| `outFrameP99Us` | Receives 99th-percentile damage-tracked frame presentation latency in microseconds. |
| `outFrameP100Us` | Receives worst-case damage-tracked frame presentation latency in microseconds. |

**Returns** True when all core services, graphics, guest apps, console tools, interactive I/O, dynamic linking, DirectX 12, vendor GPU, and scaling checks succeeded.

### DrainDirectoryEndpoint

```csharp
public static bool DrainDirectoryEndpoint(ulong dirEp, ulong dirRingVaddr)
```

Drains all pending SUP.DIR requests from one client directory endpoint and brokers connections or lists services.

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor-side directory channel endpoint handle. |
| `dirRingVaddr` | Mapped 4 KB directory session ring virtual base address. |

**Returns** True when at least one request was processed.

### ForwardBrokeredClient

```csharp
public static int ForwardBrokeredClient(
    ulong targetServiceTag,
    ulong serverEp,
    ulong serverRingGrant,
    ulong callerCapMask
)
```

Forwards an already-received client session endpoint and ring VMO grant to a static or dynamically loaded service.

| Parameter | Description |
| --- | --- |
| `targetServiceTag` | 8-byte ASCII service tag. |
| `serverEp` | Server-side client channel endpoint handle. |
| `serverRingGrant` | Server-side 4 KB client session ring VMO grant. |
| `callerCapMask` | Supervisor-stamped caller capability mask forwarded in `CtrlOpAcceptClient``arg0`. |

**Returns** RpcOk when accepted, or an explicit negative RPC error code.

### GetBootInfoVaddr

```csharp
public static ulong GetBootInfoVaddr()
```

Returns the mapped virtual base address of BasaltBootInfo v1 retained by Supervisor.

**Returns** Mapped BasaltBootInfo virtual base address, or 0 if uninitialized.

### GetHardwareCompatMask

```csharp
public static ulong GetHardwareCompatMask()
```

Returns a bitmask of live hardware subsystem probes (bit 0=NVMe, 1=AHCI, 2=xHCI, 3=NET, 4=GOP, 5=SecBoot, 6=ReadOnlyCompat).

**Returns** Packed hardware compatibility status bitmask.

### GetPlatformExtVaddr

```csharp
public static ulong GetPlatformExtVaddr()
```

Returns the mapped readable virtual address of the 128-byte BasaltBootPlatformExt trailer, or 0 if unavailable.

**Returns** Mapped virtual address of BasaltBootPlatformExt.

### HandleListServices

```csharp
public static int HandleListServices(ulong callerDirEp, out ulong outCount)
```

Writes 32-byte registered service descriptors for BLK.NVME, FS.ROOT, GPU.VK, UI.COMP, SUP.DIR, HID.IN, and NET.IP into a caller-transferred output VMO grant.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling client's directory endpoint handle. |
| `outCount` | Receives the number of 32-byte service records written. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### HandleSystemControl

```csharp
public static int HandleSystemControl(
    ulong callerDirEp,
    ulong dirRingVaddr,
    ulong reqId,
    ulong cmd,
    ulong writeVmoFlag,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Executes an authenticated Ring-0 system control command (1=live audit, 2=reboot, 3=halt) through the persistent root supervisor result VMO.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling client's directory endpoint handle. |
| `dirRingVaddr` | Calling client's directory ring virtual base address. |
| `reqId` | RPC request correlation identifier. |
| `cmd` | Command selector (1=audit, 2=reboot, 3=halt). |
| `writeVmoFlag` | Non-zero to copy all 8 AuditReport qwords into a caller-transferred output VMO grant. |
| `outR0` | Receives TotalFrames for audit. |
| `outR1` | Receives FreeReported for audit. |
| `outR2` | Receives packed VmoFrames (low 32) and IommuFrames (high 32). |
| `outR3` | Receives packed FrameAccountingDelta (low 32) and PassedFlags (high 32). |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### HasPendingFaultForTag

```csharp
public static bool HasPendingFaultForTag(ulong targetTag)
```

Checks whether an unread FaultRecord matching &lt;paramref name="targetTag"/&gt; is queued in FaultRingBase and consumes it if at the head.

| Parameter | Description |
| --- | --- |
| `targetTag` | 64-bit launch correlation tag of the child task being monitored. |

**Returns** True when a pending fault record matches &lt;paramref name="targetTag"/&gt;.

### IsEntropyReady

```csharp
public static bool IsEntropyReady()
```

Returns whether Supervisor's CSPRNG was initialized from validated hardware entropy.

**Returns** True when hardware entropy is available.

### IsRootDeviceClaimedByBase

```csharp
public static bool IsRootDeviceClaimedByBase(ulong rootCap, uint cls24)
```

Returns true when a PCIe device in BasaltBootInfo is owned or reserved by Base OS or platform drivers and cannot be leased to packages.

| Parameter | Description |
| --- | --- |
| `rootCap` | Root DeviceCap handle from BasaltBootInfo. |
| `cls24` | 24-bit PCI Class/SubClass/ProgIf value (`classRev >> 8`). |

**Returns** True when the device is claimed or reserved by core Base OS services.

### QueryVirtioCapsForBdf

```csharp
public static void QueryVirtioCapsForBdf(ushort bdf, ulong dstAddr)
```

Queries discovered VirtIO PCIe vendor-specific capabilities for &lt;paramref name="bdf"/&gt; via Ring-0 host command 8 and writes 20 bytes into &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `bdf` | Packed 16-bit PCI Bus/Device/Function identifier. |
| `dstAddr` | Writable 20-byte destination buffer receiving VirtIO capability metadata. |

### RunInteractiveSupervisorLoop

```csharp
public static void RunInteractiveSupervisorLoop(
    ulong serviceEp,
    ulong resultVaddr
)
```

Runs the permanent tickless interactive supervisor service bus, brokering SUP.DIR connections, service lifecycle controls, Ring-0 system controls, and automatic fault respawns.

| Parameter | Description |
| --- | --- |
| `serviceEp` | Supervisor-side kernel host service channel endpoint. |
| `resultVaddr` | Root supervisor result telemetry VMO virtual base address. |

### ShutdownAllServices

```csharp
public static void ShutdownAllServices()
```

Cleanly shuts down resident COMP.EXE, GPUDRV.EXE, FS.EXE, and NVME.EXE services and releases all ServiceBus VMOs, handles, and DeviceCap leases.

### StartInteractiveDesktopServices

```csharp
public static bool StartInteractiveDesktopServices(
    ulong bootInfoVaddr,
    ulong seed,
    ulong resultVaddr
)
```

Boots all Ring-3 I/O, storage, filesystem, Vulkan graphics, compositor, and interactive desktop shell services without automated self-tests and leaves them resident.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped virtual base address of BasaltBootInfo v1. |
| `seed` | Deterministic 64-bit boot seed. |
| `resultVaddr` | Root supervisor result telemetry VMO virtual base address. |

**Returns** True when the interactive desktop shell painted its initial frame and entered live operation.

### TryConsumeFaultForTag

```csharp
public static bool TryConsumeFaultForTag(
    ulong targetTag,
    out ulong outFaultKind,
    out ulong outFaultAddr
)
```

Checks whether an unread FaultRecord matching &lt;paramref name="targetTag"/&gt; is queued in FaultRingBase, captures its kind and address, and consumes it when at the head.

| Parameter | Description |
| --- | --- |
| `targetTag` | 64-bit launch correlation tag of the child task being monitored. |
| `outFaultKind` | Receives the 32-bit kernel FaultKind code when a matching record is found. |
| `outFaultAddr` | Receives the 64-bit faulting virtual address when a matching record is found. |

**Returns** True when a pending fault record matches &lt;paramref name="targetTag"/&gt;.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `DirListScratchBase` | `ulong` | Virtual scratch window for writing DirOpListServices output records. |
| `FaultRingBase` | `ulong` | Virtual base address for the 4 KB supervisor fault ring VMO. |
| `FsCtrlRingBase` | `ulong` | Virtual base address for the 4 KB FS control session ring VMO. |
| `FsDirRingBase` | `ulong` | Virtual base address for the 4 KB FS directory channel ring VMO. |
| `FsRelocatedBase` | `ulong` | Relocated virtual base address for supervised FS.EXE. |
| `KeyCompDir` | `ulong` | Event Port correlation key for the COMP.EXE directory endpoint. |
| `KeyFault` | `ulong` | Event Port correlation key for the Supervisor fault channel. |
| `KeyFsDir` | `ulong` | Event Port correlation key for the FS.EXE directory endpoint. |
| `KeyGpuDir` | `ulong` | Event Port correlation key for the GPUDRV.EXE directory endpoint. |
| `KeyShellBoot` | `ulong` | Event Port correlation key for the shell bootstrap channel endpoint. |
| `KeyShellDir` | `ulong` | Event Port correlation key for the shell or console directory endpoint. |
| `KeyShellThread` | `ulong` | Event Port correlation key for the shell primary thread handle. |
| `NvmeCtrlRingBase` | `ulong` | Virtual base address for the 4 KB NVMe control session ring VMO. |
| `NvmeRelocatedBase` | `ulong` | Relocated virtual base address for supervised NVME.EXE. |
| `PortCapacity` | `ulong` | Power-of-two packet capacity of Supervisor's Event Port ring VMO. |
| `PortRingBase` | `ulong` | Virtual base address for the 8 KB Event Port ring VMO. |
| `PortRingBytes` | `ulong` | Byte size of Supervisor's Event Port ring VMO (256 packets). |
| `ShellDirRingBase` | `ulong` | Virtual base address for the 4 KB Shell directory channel ring VMO. |
| `ShellRelocatedBase` | `ulong` | Relocated virtual base address for SHELL.EXE. |
| `ShellResultBase` | `ulong` | Virtual base address for the 4 KB Shell result VMO. |
| `TrackedHandlesBase` | `ulong` | Virtual base address for the 4 KB tracked section-VMO handle table (NVMe +0x000, FS +0x100, Shell +0x200). |
| `WaitSetBase` | `ulong` | Virtual base address for the 4 KB WaitSetWait handle-array VMO. |
| `_bootInfoVaddr` | `ulong` | Mapped virtual base address of BasaltBootInfo v1 retained for privileged boot-image handoff. |
| `_boundCompDirEp` | `ulong` | Last compositor directory endpoint bound to &lt;see cref="_portEp"/&gt;. |
| `_boundFaultEp` | `ulong` | Last fault endpoint bound to &lt;see cref="_portEp"/&gt;. |
| `_boundFsDirEp` | `ulong` | Last FS directory endpoint bound to &lt;see cref="_portEp"/&gt;. |
| `_boundGpuDirEp` | `ulong` | Last GPU driver directory endpoint bound to &lt;see cref="_portEp"/&gt;. |
| `_boundShellBootEp` | `ulong` | Last shell bootstrap endpoint bound to &lt;see cref="_portEp"/&gt;. |
| `_boundShellDirEp` | `ulong` | Last shell/console directory endpoint bound to &lt;see cref="_portEp"/&gt;. |
| `_boundShellThread` | `ulong` | Last shell thread handle bound to &lt;see cref="_portEp"/&gt;. |
| `_entropyReady` | `bool` | True when Supervisor's CSPRNG was seeded from validated hardware entropy in BasaltBootPlatformExt. |
| `_faultEp` | `ulong` | Supervisor fault channel receiving endpoint handle. |
| `_faultPeerEp` | `ulong` | Supervisor fault channel peer endpoint handle. |
| `_faultRingVmo` | `ulong` | Supervisor fault channel ring VMO handle. |
| `_fsBootRingVmo` | `ulong` | Bootstrap channel backing ring VMO for FS.EXE. |
| `_fsCtrlEp` | `ulong` | Supervisor control endpoint connected to FS.EXE slot 0. |
| `_fsCtrlRingVmo` | `ulong` | Supervisor-owned 4 KB control session ring VMO for FS.EXE. |
| `_fsDirRingVmo` | `ulong` | Supervisor-owned 4 KB directory ring VMO serving FS.EXE. |
| `_fsDirSupEp` | `ulong` | Supervisor directory endpoint serving FS.EXE. |
| `_fsHealthy` | `uint` | Non-zero when FS.EXE is online and healthy. |
| `_fsImgBytes` | `ulong` | Exact byte length of FS.EXE retained for interactive restarts. |
| `_fsImgVmo` | `ulong` | Staged read-only VMO handle for FS.EXE retained for interactive restarts. |
| `_fsLaunchTag` | `ulong` | Launch correlation tag for FS.EXE. |
| `_fsPreferredBackend` | `ulong` | Preferred block backend tag forwarded to FS.EXE (ServiceTagBlockAhci, ServiceTagBlockUsb, or 0 for BLK.NVME). |
| `_fsRestartCount` | `uint` | Cumulative supervisor restart count for FS.EXE. |
| `_fsSessions` | `uint` | Cumulative brokered session count accepted by FS.EXE. |
| `_fsTask` | `ulong` | Live task handle for FS.EXE. |
| `_fsThread` | `ulong` | Live thread handle for FS.EXE. |
| `_fsTrackedCount` | `ulong` | Number of tracked PE section VMOs for FS.EXE. |
| `_hwCompatReadOnly` | `uint` | Non-zero when profile=hwcheck read-only hardware compatibility mode forbids all physical storage writes. |
| `_initialized` | `ulong` | Non-zero once ServiceBus infrastructure VMOs are initialized. |
| `_nextCtrlReqId` | `ulong` | Running monotonic control-RPC correlation counter. |
| `_nvmeBar0Size` | `ulong` | NVMe PCIe BAR0 byte length from BasaltBootInfo. |
| `_nvmeBootRingVmo` | `ulong` | Bootstrap channel backing ring VMO for NVME.EXE. |
| `_nvmeCtrlEp` | `ulong` | Supervisor control endpoint connected to NVME.EXE slot 0. |
| `_nvmeCtrlRingVmo` | `ulong` | Supervisor-owned 4 KB control session ring VMO for NVME.EXE. |
| `_nvmeHasBasaltExtent` | `uint` | Non-zero when physical NVMe hardware has an authorized BasaltFS partition or QEMU whole-disk extent. |
| `_nvmeHealthy` | `uint` | Non-zero when NVME.EXE is online and healthy. |
| `_nvmeImgBytes` | `ulong` | Exact byte length of NVME.EXE. |
| `_nvmeImgVmo` | `ulong` | Staged read-only VMO handle for NVME.EXE. |
| `_nvmeLaunchTag` | `ulong` | Current launch correlation tag for NVME.EXE. |
| `_nvmeMsixVectors` | `ulong` | NVMe PCIe MSI-X vector count from BasaltBootInfo. |
| `_nvmeRamDiskActive` | `uint` | Non-zero when NVME.EXE is serving the persistent RAM-disk fallback rather than raw NVMe hardware. |
| `_nvmeRamDiskSerial` | `ulong` | 8-byte serial identifier retained for RAM-disk fallback restarts. |
| `_nvmeRamDiskVmo` | `ulong` | Supervisor-owned persistent 64 MB RAM-disk fallback VMO retained across NVME.EXE respawns when no dedicated Basalt NVMe partition exists. |
| `_nvmeRestartCount` | `uint` | Cumulative supervisor restart count for NVME.EXE. |
| `_nvmeRootDevCap` | `ulong` | Root DeviceCap handle for the PCIe NVMe controller. |
| `_nvmeSessions` | `uint` | Cumulative brokered session count accepted by NVME.EXE. |
| `_nvmeTask` | `ulong` | Live task handle for NVME.EXE. |
| `_nvmeThread` | `ulong` | Live thread handle for NVME.EXE. |
| `_nvmeTrackedCount` | `ulong` | Number of tracked PE section VMOs for NVME.EXE. |
| `_platformExtVaddr` | `ulong` | Mapped readable virtual address of BasaltBootPlatformExt forwarded to FS.EXE and queried via system status. |
| `_portEp` | `ulong` | Consumer-side Event Port endpoint handle. |
| `_portRingVmo` | `ulong` | 8 KB Event Port ring VMO handle multiplexing Supervisor wait loops. |
| `_portWakeEp` | `ulong` | Peer-side Event Port endpoint kept alive for port lifetime. |
| `_privilegedShellDirEp` | `ulong` | Active privileged console/shell directory endpoint authorized for admin block provisioning and boot-image handoff. |
| `_seed` | `ulong` | Deterministic boot seed retained across driver respawns. |
| `_shellBootEp` | `ulong` | Resident SHELL.EXE bootstrap channel endpoint in interactive desktop mode. |
| `_shellBootRingVmo` | `ulong` | Resident SHELL.EXE bootstrap channel ring VMO in interactive desktop mode. |
| `_shellDirRingVmo` | `ulong` | Supervisor-owned 4 KB directory ring VMO serving resident SHELL.EXE. |
| `_shellResVmo` | `ulong` | Supervisor-owned 4 KB result VMO shared with resident SHELL.EXE. |
| `_shellTask` | `ulong` | Resident SHELL.EXE task capability handle in interactive desktop mode. |
| `_shellThread` | `ulong` | Resident SHELL.EXE thread capability handle in interactive desktop mode. |
| `_shellTrackedCount` | `ulong` | Tracked PE section VMO count for resident SHELL.EXE. |
| `_supShellDirEp` | `ulong` | Supervisor-side directory endpoint serving resident SHELL.EXE. |
| `_sysResultVaddr` | `ulong` | Root supervisor result telemetry VMO virtual base address used for Ring-0 system commands. |
| `_sysServiceEp` | `ulong` | Kernel host service endpoint used for live Ring-0 audit, reboot, and halt commands. |
| `_trackedVmo` | `ulong` | 4 KB tracked child section-VMO table VMO handle. |
| `_tscHz` | `ulong` | Calibrated hardware cycle frequency in Hertz captured from BasaltBootInfo. |
| `_waitSetVmo` | `ulong` | 4 KB WaitSetWait handle-array VMO handle. |

[BrokerAdminBlockConnection](#brokeradminblockconnection) / [BrokerClientConnection](#brokerclientconnection) / [CleanupShellResources](#cleanupshellresources) / [DrainEventPortPackets](#draineventportpackets) / [DrainFaultsAndRespawn](#drainfaultsandrespawn) / [EnsureRamDiskVmo](#ensureramdiskvmo) / [HandleConsoleSerialIo](#handleconsoleserialio) / [HandleGetBootImageVmo](#handlegetbootimagevmo) / [HandleServiceControl](#handleservicecontrol) / [InitEventPort](#initeventport) / [InitializePlatformEntropyAndClock](#initializeplatformentropyandclock) / [StartFsService](#startfsservice) / [StartNvmeService](#startnvmeservice) / [SyncEventPortBindings](#synceventportbindings) / [TeardownFsResources](#teardownfsresources) / [TeardownNvmeResources](#teardownnvmeresources) / [WaitOnEventPort](#waitoneventport) / [WriteProgressBreadcrumb](#writeprogressbreadcrumb)

### BrokerAdminBlockConnection

```csharp
private static int BrokerAdminBlockConnection(
    ulong callerDirEp,
    ulong targetServiceTag,
    bool isPrivileged
)
```

Receives a client block session endpoint and ring VMO and forwards it with admin provisioning rights only when requested on the privileged console directory channel.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling client's directory endpoint handle. |
| `targetServiceTag` | Target block service tag (BLK.NVME, BLK.AHCI, or BLK.USB). |
| `isPrivileged` | True only when the request arrived on the trusted Supervisor console/shell directory channel. |

**Returns** RpcOk when accepted, RpcErrDenied for unprivileged callers, or an explicit negative RPC error code.

### BrokerClientConnection

```csharp
private static int BrokerClientConnection(
    ulong callerDirEp,
    ulong targetServiceTag
)
```

Linearly forwards a client's newly created server endpoint and ring VMO grant to the requested registered service without retaining any handles in Supervisor.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling client's directory endpoint handle. |
| `targetServiceTag` | 8-byte ASCII service tag (BLK.NVME or FS.ROOT). |

**Returns** RpcOk when the target service accepted the client session, or an explicit negative RPC error code.

### CleanupShellResources

```csharp
private static void CleanupShellResources(
    ulong shellTask,
    ulong shellThread,
    ulong shellBootEp,
    ulong shellBootRingVmo,
    ulong shellTracked,
    ulong supDirEp,
    ulong childDirEp,
    ulong dirRingVmo,
    ulong resVmo
)
```

Reaps SHELL.EXE task, thread, channel, result VMO, and tracked PE section VMOs cleanly.

| Parameter | Description |
| --- | --- |
| `shellTask` | Shell task capability handle, or 0. |
| `shellThread` | Shell thread capability handle, or 0. |
| `shellBootEp` | Shell bootstrap channel endpoint, or 0. |
| `shellBootRingVmo` | Shell bootstrap ring VMO, or 0. |
| `shellTracked` | Count of tracked PE section VMOs at TrackedHandlesBase + 0x200. |
| `supDirEp` | Supervisor-side directory endpoint for Shell, or 0. |
| `childDirEp` | Unsent child-side directory endpoint for Shell, or 0. |
| `dirRingVmo` | Directory ring VMO for Shell, or 0. |
| `resVmo` | Shell result VMO, or 0. |

### DrainEventPortPackets

```csharp
private static bool DrainEventPortPackets(out bool sawPeerClosed)
```

Drains all queued packets from Supervisor's Event Port ring VMO and checks ring overflow.

| Parameter | Description |
| --- | --- |
| `sawPeerClosed` | Receives true when any packet reported closure, revocation, move, or ring overflow. |

**Returns** True when at least one packet or overflow was consumed.

### DrainFaultsAndRespawn

```csharp
private static bool DrainFaultsAndRespawn()
```

Drains all unread FaultRecords from FaultRingBase and automatically respawns NVME.EXE if its launch tag faulted.

**Returns** True when at least one fault record was processed.

### EnsureRamDiskVmo

```csharp
private static bool EnsureRamDiskVmo()
```

Ensures the persistent 64 MB supervisor-owned RAM-disk fallback VMO is allocated.

**Returns** True when &lt;see cref="_nvmeRamDiskVmo"/&gt; holds a valid VMO capability handle.

### HandleConsoleSerialIo

```csharp
private static int HandleConsoleSerialIo(
    ulong dirRingVaddr,
    ulong txLen,
    bool isPrivileged,
    out ulong outRxCount,
    out ulong outW0,
    out ulong outW1,
    out ulong outW2
)
```

Services a privileged console UART serial TX/RX exchange through Ring 0 (`cmd == 7`), strictly denying unprivileged directory channels.

| Parameter | Description |
| --- | --- |
| `dirRingVaddr` | Calling console directory session ring virtual base address holding optional TX bytes at `RingPathOffset`. |
| `txLen` | Number of optional TX bytes to transmit before polling RX (clamped to 256). |
| `isPrivileged` | True only when requested on the trusted Supervisor console/shell directory channel. |
| `outRxCount` | Receives count of received UART bytes (`0..24`). |
| `outW0` | Receives RX bytes `0..7` packed little-endian. |
| `outW1` | Receives RX bytes `8..15` packed little-endian. |
| `outW2` | Receives RX bytes `16..23` packed little-endian. |

**Returns** RpcOk when processed, or RpcErrDenied for unprivileged callers.

### HandleGetBootImageVmo

```csharp
private static int HandleGetBootImageVmo(
    ulong callerDirEp,
    ulong imageTag,
    bool isPrivileged,
    out ulong outByteLen,
    out ulong outBootFlags,
    out ulong outArchKind
)
```

Grants an attenuated read-only VMO for the staged kernel EFI binary (imageTag=0) or one staged boot SIP image to the privileged console/shell.

| Parameter | Description |
| --- | --- |
| `callerDirEp` | Calling client's directory endpoint handle. |
| `imageTag` | 0 for the running kernel EFI binary, or an 8-byte ASCII BasaltBootImageEntry tag. |
| `isPrivileged` | True only when requested on the trusted Supervisor console/shell directory channel. |
| `outByteLen` | Receives the exact byte length of the staged PE32+ image. |
| `outBootFlags` | Receives the BasaltBootInfo BootFlags byte (SecureBoot, SetupMode, ActiveSlot, NvramBoot). |
| `outArchKind` | Receives the BasaltBootInfo ArchKind byte (1=x64, 2=arm64). |

**Returns** RpcOk when the attenuated RO VMO grant was sent over &lt;paramref name="callerDirEp"/&gt;.

### HandleServiceControl

```csharp
private static int HandleServiceControl(ulong serviceTag, ulong action)
```

Executes an interactive service lifecycle command (1=start, 2=stop, 3=restart) against a supervised Ring-3 service.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte ASCII service tag. |
| `action` | Lifecycle verb selector (1=start, 2=stop, 3=restart). |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### InitEventPort

```csharp
private static bool InitEventPort()
```

Initializes Supervisor's 8 KB O(1) Event Port channel pair and ring VMO.

**Returns** True when the Event Port ring was mapped and bound to &lt;see cref="PackageServiceHost"/&gt;.

### InitializePlatformEntropyAndClock

```csharp
private static void InitializePlatformEntropyAndClock(ulong bootInfoVaddr)
```

Initializes Supervisor's CSPRNG and monotonic UTC clock from the BasaltBootPlatformExt trailer.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped readable virtual base address of BasaltBootInfo v1. |

### StartFsService

```csharp
private static bool StartFsService(ulong fsImgVmo, ulong fsImgBytes)
```

Launches relocated FS.EXE, services its startup BLK.NVME directory connection, and waits until BasaltFS v2 mounts.

| Parameter | Description |
| --- | --- |
| `fsImgVmo` | Staged read-only VMO handle for FS.EXE. |
| `fsImgBytes` | Exact byte length of FS.EXE. |

**Returns** True when FS.EXE mounted BasaltFS v2 and opened its control ring.

### StartNvmeService

```csharp
private static bool StartNvmeService()
```

Launches relocated NVME.EXE in ModeBlockService or ModeRamDiskBlockService and waits until ready.

**Returns** True when NVME.EXE completed bring-up and opened its control ring.

### SyncEventPortBindings

```csharp
private static void SyncEventPortBindings(
    ulong shellDirEp,
    ulong shellBootEp,
    ulong shellThread
)
```

Binds active Supervisor core endpoints and optional shell handles to &lt;see cref="_portEp"/&gt; whenever a handle changed.

| Parameter | Description |
| --- | --- |
| `shellDirEp` | Active shell/console directory endpoint or 0. |
| `shellBootEp` | Active shell bootstrap endpoint or 0. |
| `shellThread` | Active shell primary thread handle or 0. |

### TeardownFsResources

```csharp
private static void TeardownFsResources()
```

Closes all FS.EXE task, thread, control/directory channel, and tracked section VMO handles.

### TeardownNvmeResources

```csharp
private static void TeardownNvmeResources()
```

Revokes the active NVMe DeviceCap lease and closes all NVME.EXE task, thread, channel, and tracked section VMO handles.

### WaitOnEventPort

```csharp
private static long WaitOnEventPort(out bool sawPeerClosed)
```

Drains ready Event Port packets or blocks ticklessly on &lt;see cref="_portEp"/&gt;, flagging peer closures and overflows for reaping.

| Parameter | Description |
| --- | --- |
| `sawPeerClosed` | Receives true when any drained packet reported closure, revocation, move, or ring overflow. |

**Returns** Signed KernelStatus code returned by Call 9.

### WriteProgressBreadcrumb

```csharp
private static void WriteProgressBreadcrumb(ulong resultVaddr, ulong stageCode)
```

Writes a live boot-progress breadcrumb into the root supervisor result VMO detail slot for bare-metal timeout diagnosis.

| Parameter | Description |
| --- | --- |
| `resultVaddr` | Root supervisor result telemetry VMO virtual base address. |
| `stageCode` | 64-bit progress stage tag written into resultVaddr + 0x68. |
