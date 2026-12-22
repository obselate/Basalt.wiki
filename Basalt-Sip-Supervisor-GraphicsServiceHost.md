[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.GraphicsServiceHost`

**Declared access** `public`

Supervises the Ring-3 GPU driver capsule (GPUDRV.EXE) and G# desktop compositor (COMP.EXE), handling brokering, fault respawns, and shutdown.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `CompDirRingBase` | `ulong` | Virtual base address for the 4 KB COMP.EXE SUP.DIR directory ring. |
| `CompDirSupEp` | `ulong` | Supervisor-side directory endpoint serving COMP.EXE. |
| `CompHealthy` | `uint` | Non-zero when COMP.EXE is online and healthy. |
| `CompLaunchTag` | `ulong` | Launch correlation tag for the active COMP.EXE instance. |
| `CompRestartCount` | `uint` | Cumulative supervisor restart count for COMP.EXE. |
| `CompSessions` | `uint` | Cumulative brokered session count accepted by COMP.EXE. |
| `GopByteLen` | `ulong` | Page-rounded byte length of the UEFI GOP framebuffer VMO. |
| `GopFormat` | `uint` | UEFI GOP pixel format (0=RGBX, 1=BGRX). |
| `GopHeight` | `uint` | Visible GOP vertical resolution in pixels. |
| `GopStride` | `uint` | GOP scanline stride in 32-bit pixels. |
| `GopVmoHandle` | `ulong` | Root GOP framebuffer VMO handle from BasaltBootInfo, or 0 if unavailable. |
| `GopWidth` | `uint` | Visible GOP horizontal resolution in pixels. |
| `GpuDirRingBase` | `ulong` | Virtual base address for the 4 KB GPUDRV.EXE SUP.DIR directory ring. |
| `GpuDirSupEp` | `ulong` | Supervisor-side directory endpoint serving GPUDRV.EXE. |
| `GpuHealthy` | `uint` | Non-zero when GPUDRV.EXE is online and healthy. |
| `GpuLaunchTag` | `ulong` | Launch correlation tag for the active GPUDRV.EXE instance. |
| `GpuRestartCount` | `uint` | Cumulative supervisor restart count for GPUDRV.EXE. |
| `GpuSessions` | `uint` | Cumulative brokered session count accepted by GPUDRV.EXE. |
| `LastStartError` | `ulong` | Last startup failure diagnostic code recorded by StartGraphicsStack. |

[AcceptCompClient](#acceptcompclient) / [AcceptGpuClient](#acceptgpuclient) / [ControlCompService](#controlcompservice) / [ControlGpuService](#controlgpuservice) / [HandleGpuAcquirePciDevice](#handlegpuacquirepcidevice) / [HandleGpuQueryPciDeviceBars](#handlegpuquerypcidevicebars) / [IsRootDevCapClaimed](#isrootdevcapclaimed) / [RespawnGpuDriver](#respawngpudriver) / [ShutdownGraphicsStack](#shutdowngraphicsstack) / [StartGraphicsStack](#startgraphicsstack)

### AcceptCompClient

```csharp
public static int AcceptCompClient(
    ulong serverEp,
    ulong serverRingGrant,
    ulong ctrlReqId,
    ulong callerCapMask
)
```

Forwards a linearly transferred client endpoint and ring grant to COMP.EXE (UI.COMP).

| Parameter | Description |
| --- | --- |
| `serverEp` | Server-side client channel endpoint handle. |
| `serverRingGrant` | Derived 4 KB client session ring VMO grant. |
| `ctrlReqId` | Unique control RPC request identifier. |
| `callerCapMask` | Supervisor-stamped caller capability mask passed in `arg0`. |

**Returns** RpcOk on success, or a negative RPC error code.

### AcceptGpuClient

```csharp
public static int AcceptGpuClient(
    ulong serverEp,
    ulong serverRingGrant,
    ulong ctrlReqId,
    ulong callerCapMask
)
```

Forwards a linearly transferred client endpoint and ring grant to GPUDRV.EXE (GPU.VK).

| Parameter | Description |
| --- | --- |
| `serverEp` | Server-side client channel endpoint handle. |
| `serverRingGrant` | Derived 4 KB client session ring VMO grant. |
| `ctrlReqId` | Unique control RPC request identifier. |
| `callerCapMask` | Supervisor-stamped caller capability mask passed in `arg0`. |

**Returns** RpcOk on success, or a negative RPC error code.

### ControlCompService

```csharp
public static int ControlCompService(ulong action)
```

Executes an interactive service lifecycle command (1=start, 2=stop, 3=restart) for COMP.EXE.

| Parameter | Description |
| --- | --- |
| `action` | Lifecycle verb selector (1=start, 2=stop, 3=restart). |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### ControlGpuService

```csharp
public static int ControlGpuService(ulong action)
```

Executes an interactive service lifecycle command (1=start, 2=stop, 3=restart) for GPUDRV.EXE.

| Parameter | Description |
| --- | --- |
| `action` | Lifecycle verb selector (1=start, 2=stop, 3=restart). |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### HandleGpuAcquirePciDevice

```csharp
public static int HandleGpuAcquirePciDevice(
    ulong dirEp,
    uint matchFlags,
    ulong vidDidFilter,
    ulong classFilterArg,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Leases an unclaimed PCIe Class 0x03 display DeviceCap to GPUDRV.EXE using the standard DirOpAcquirePciDevice wire contract.

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor-side SUP.DIR channel endpoint for GPUDRV.EXE. |
| `matchFlags` | PCI class match mode (0=24-bit, 1=16-bit, 2=8-bit base class). |
| `vidDidFilter` | Packed `(deviceId << 16) \| vendorId`, or 0 for wildcard. |
| `classFilterArg` | 24-bit PCI class/subclass/prog-if filter. |
| `outR0` | Receives packed `(bdf << 32) \| (deviceId << 16) \| vendorId`. |
| `outR1` | Receives packed `(msixCount << 32) \| class24`. |
| `outR2` | Receives BAR 0 byte size. |
| `outR3` | Receives BAR 2 byte size. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### HandleGpuQueryPciDeviceBars

```csharp
public static int HandleGpuQueryPciDeviceBars(
    ulong dirRingAddr,
    ulong bdfArg,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Writes all six BAR sizes, physical bases, prefetchable mask, and MSI-X exclusions for a PCIe GPU leased by GPUDRV.EXE.

| Parameter | Description |
| --- | --- |
| `dirRingAddr` | Mapped 4 KB SUP.DIR session ring address for GPUDRV.EXE. |
| `bdfArg` | Packed 16-bit PCI Bus/Device/Function identifier of the leased GPU. |
| `outR0` | Receives BAR 1 byte size. |
| `outR1` | Receives BAR 3 byte size. |
| `outR2` | Receives BAR 4 byte size. |
| `outR3` | Receives BAR 5 byte size. |

**Returns** RpcOk when metadata was written to RingPathOffset, or a negative RPC error code.

### IsRootDevCapClaimed

```csharp
public static bool IsRootDevCapClaimed(ulong rootCap)
```

Returns true when &lt;paramref name="rootCap"/&gt; is currently claimed by the graphics driver host.

| Parameter | Description |
| --- | --- |
| `rootCap` | Root PCIe DeviceCap handle from BasaltBootInfo. |

**Returns** True when claimed by GPUDRV.EXE.

### RespawnGpuDriver

```csharp
public static bool RespawnGpuDriver()
```

Respawns GPUDRV.EXE with a fresh Call 2 DeviceCap lease and GOP VMO grant after a supervised fault.

**Returns** True when GPUDRV.EXE recovered and signaled readiness.

### ShutdownGraphicsStack

```csharp
public static void ShutdownGraphicsStack()
```

Shuts down COMP.EXE first and then GPUDRV.EXE in reverse dependency order, releasing all handles and DeviceCap leases.

### StartGraphicsStack

```csharp
public static bool StartGraphicsStack(
    ulong bootInfoVaddr,
    ulong faultEp,
    ulong trackedHandlesBase,
    bool interactiveMode
)
```

Discovers virtio-gpu-pci and GOP handoff metadata, then boots GPUDRV.EXE and COMP.EXE.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped virtual base address of BasaltBootInfo v1. |
| `faultEp` | Supervisor fault channel endpoint handle. |
| `trackedHandlesBase` | Virtual base address of ServiceBus TrackedHandlesBase VMO. |
| `interactiveMode` | True to start COMP.EXE in full native GOP interactive desktop mode. |

**Returns** True when both GPUDRV.EXE and COMP.EXE initialized and opened their control rings.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `CompCtrlRingBase` | `ulong` | Virtual base address for the 4 KB COMP.EXE control session ring. |
| `CompRelocatedBase` | `ulong` | Relocated virtual base address for supervised COMP.EXE. |
| `GpuCtrlRingBase` | `ulong` | Virtual base address for the 4 KB GPUDRV.EXE control session ring. |
| `GpuRelocatedBase` | `ulong` | Relocated virtual base address for supervised GPUDRV.EXE. |
| `_compBootRingVmo` | `ulong` | Bootstrap channel backing ring VMO for COMP.EXE. |
| `_compCtrlEp` | `ulong` | Supervisor control endpoint connected to COMP.EXE slot 0. |
| `_compCtrlRingVmo` | `ulong` | Supervisor-owned 4 KB control session ring VMO for COMP.EXE. |
| `_compDirRingVmo` | `ulong` | Supervisor-owned 4 KB directory ring VMO serving COMP.EXE. |
| `_compImgBytes` | `ulong` | Exact byte length of COMP.EXE. |
| `_compImgVmo` | `ulong` | Staged read-only image VMO handle for COMP.EXE. |
| `_compTask` | `ulong` | Live task handle for COMP.EXE. |
| `_compThread` | `ulong` | Live thread handle for COMP.EXE. |
| `_compTrackedCount` | `ulong` | Count of tracked PE section VMOs for COMP.EXE at +0x400. |
| `_faultEp` | `ulong` | Supervisor fault channel endpoint shared with ServiceBus. |
| `_gpuBootRingVmo` | `ulong` | Bootstrap channel backing ring VMO for GPUDRV.EXE. |
| `_gpuCtrlEp` | `ulong` | Supervisor control endpoint connected to GPUDRV.EXE slot 0. |
| `_gpuCtrlRingVmo` | `ulong` | Supervisor-owned 4 KB control session ring VMO for GPUDRV.EXE. |
| `_gpuDirRingVmo` | `ulong` | Supervisor-owned 4 KB directory ring VMO serving GPUDRV.EXE. |
| `_gpuImgBytes` | `ulong` | Exact byte length of GPUDRV.EXE. |
| `_gpuImgVmo` | `ulong` | Staged read-only image VMO handle for GPUDRV.EXE. |
| `_gpuLeasedCap0` | `ulong` | First root PCIe Class 0x03 DeviceCap currently leased to GPUDRV.EXE, or 0. |
| `_gpuLeasedCap1` | `ulong` | Second root PCIe Class 0x03 DeviceCap currently leased to GPUDRV.EXE, or 0. |
| `_gpuTask` | `ulong` | Live task handle for GPUDRV.EXE. |
| `_gpuThread` | `ulong` | Live thread handle for GPUDRV.EXE. |
| `_gpuTrackedCount` | `ulong` | Count of tracked PE section VMOs for GPUDRV.EXE at +0x300. |
| `_interactiveMode` | `uint` | Non-zero when COMP.EXE is configured for full-resolution interactive desktop mode. |
| `_trackedHandlesBase` | `ulong` | Virtual base address of the ServiceBus tracked section-VMO table. |

### StartCompositorService

```csharp
private static bool StartCompositorService(ulong compImgVmo, ulong compImgBytes)
```

Launches relocated COMP.EXE, pumps its startup SUP.DIR connection to GPU.VK, and waits for control ring readiness.

| Parameter | Description |
| --- | --- |
| `compImgVmo` | Staged read-only VMO handle for COMP.EXE. |
| `compImgBytes` | Exact byte length of COMP.EXE. |

**Returns** True when COMP.EXE initialized and registered its scanout swapchains.

### StartGpuDriverService

```csharp
private static bool StartGpuDriverService()
```

Launches relocated GPUDRV.EXE with the standard BasaltServiceHost 3-handle bootstrap and pumps its startup SUP.DIR PCIe/GOP leases.

**Returns** True when GPUDRV.EXE completed initialization and signaled readiness.

### TeardownCompResources

```csharp
private static void TeardownCompResources()
```

Releases all COMP.EXE task, thread, control/directory channel, and tracked section VMOs.

### TeardownGpuResources

```csharp
private static void TeardownGpuResources()
```

Revokes the active GPU DeviceCap leases and releases all GPUDRV.EXE task, thread, channel, and tracked section VMOs.
