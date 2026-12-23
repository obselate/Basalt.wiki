[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.NvmeDriver](https://github.com/obselate/Basalt/wiki/Basalt-Sip-NvmeDriver)

# `Basalt.Sip.NvmeDriver.NvmeBlockService`

**Declared access** `public`

Production Ring-3 NVMe zero-copy block-I/O service multiplexing up to 15 concurrent client sessions over multi-page PRP-list VT-d DMA and MSI-X.

## Public members

### Run

```csharp
public static void Run(
    ulong devCap,
    ulong msixVectors,
    ulong ctrlEp,
    ulong ctrlRingVmo,
    ulong ctrlRingVaddr
)
```

Executes the persistent multi-client NVMe zero-copy block-I/O service loop until CtrlOpShutdown or control-channel closure.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased DeviceCap capability handle for the PCIe NVMe controller. |
| `msixVectors` | Available hardware interrupt vector count (1 for legacy MSI or &gt;= 2 for MSI-X). |
| `ctrlEp` | Supervisor control channel endpoint handle (slot 0). |
| `ctrlRingVmo` | Derived VMO handle backing &lt;paramref name="ctrlRingVaddr"/&gt;. |
| `ctrlRingVaddr` | Mapped 4 KB virtual address of the supervisor control ring. |

### RunRamDisk

```csharp
public static void RunRamDisk(
    ulong ramDiskVmo,
    ulong ramDiskBytes,
    ulong serialWord,
    ulong ctrlEp,
    ulong ctrlRingVmo,
    ulong ctrlRingVaddr
)
```

Runs the persistent multi-client BLK.NVME block service backed by a supervisor-owned RAM-disk VMO when no writable Basalt NVMe partition is present.

| Parameter | Description |
| --- | --- |
| `ramDiskVmo` | Derived read-write VMO handle backing the persistent RAM-disk volume. |
| `ramDiskBytes` | Exact byte length of &lt;paramref name="ramDiskVmo"/&gt; (must be &gt;= 16 MB and page-aligned). |
| `serialWord` | 8-byte ASCII serial identifier reported by BlkOpQueryGeometry. |
| `ctrlEp` | Supervisor control channel endpoint handle (slot 0). |
| `ctrlRingVmo` | Derived VMO handle backing &lt;paramref name="ctrlRingVaddr"/&gt;. |
| `ctrlRingVaddr` | Mapped 4 KB virtual address of the supervisor control ring. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ClientDmaIovaBase` | `ulong` | Non-identity 12 GB IOVA base aperture for client-registered DMA buffer VMOs. |
| `ClientRingBase` | `ulong` | Virtual base address for mapped client 4 KB SPSC block session rings. |
| `MaxBufsPerClient` | `int` | Maximum registered DMA buffer VMOs per client session. |
| `MaxClients` | `int` | Maximum concurrent client sessions supported by the block service. |
| `MaxPagesPerBuffer` | `ulong` | Maximum 4 KB pages allowed per registered client DMA buffer (2 MB). |
| `MaxPagesPerNvmeCommand` | `ulong` | Maximum 4 KB pages submitted in a single multi-page NVMe PRP-list command (512 KB). |
| `PrpListPageOffset` | `ulong` | Byte offset inside the service queue VMO holding the 4 KB NVMe PRP list page. |
| `RamClientBufBase` | `ulong` | Virtual base aperture for client-registered buffer VMOs in RAM-disk mode (2 MB per flat slot). |
| `RamDiskVaddr` | `ulong` | Virtual base address where the supervisor-backed persistent 64 MB RAM-disk VMO is mapped. |
| `ServiceQueueVmoBytes` | `ulong` | Byte size of the persistent service queue VMO (5 pages: ASQ, ACQ, IOSQ, IOCQ, and 4 KB PRP list page). |
| `WaitArrayVaddr` | `ulong` | Virtual base address for the 4 KB WaitSetWait handle-array VMO. |

[AcceptClientSession](#acceptclientsession) / [CheckRangeAllZeroNvme](#checkrangeallzeronvme) / [CleanupHardware](#cleanuphardware) / [CloseClientSession](#closeclientsession) / [CloseHardwareOrOverlayClientSession](#closehardwareoroverlayclientsession) / [CloseRamDiskClientSession](#closeramdiskclientsession) / [FallbackToRamDisk](#fallbacktoramdisk) / [HandleClientRequest](#handleclientrequest) / [HandleRamDiskClientRequest](#handleramdiskclientrequest) / [InspectNamespaceWriteSafety](#inspectnamespacewritesafety) / [ReadInspect8Sectors](#readinspect8sectors)

### AcceptClientSession

```csharp
private static int AcceptClientSession(
    ulong ctrlEp,
    bool isAdmin,
    ulong[] clientEp,
    ulong[] clientRingVmo,
    byte[] clientIsAdmin
)
```

Receives a linearly transferred client session endpoint and ring VMO grant from Supervisor into a free client slot.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control channel endpoint. |
| `isAdmin` | True when Supervisor authorized admin disk provisioning RPCs on this session. |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client session ring VMO grant table. |
| `clientIsAdmin` | Active per-client admin authorization flag table. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### CheckRangeAllZeroNvme

```csharp
private static bool CheckRangeAllZeroNvme(
    ulong barVirt,
    ulong dstrdBytes,
    ulong ioIrq,
    ulong startLba,
    ulong sectorCount,
    ref uint nextCid,
    ref uint ioSqTail,
    ref uint ioCqHead,
    ref uint ioPhase,
    ref ulong ioIrqs,
    out bool outReadOk
)
```

Scans &lt;paramref name="sectorCount"/&gt; 512-byte sectors starting at &lt;paramref name="startLba"/&gt; read-only and returns true only if every byte is zero.

| Parameter | Description |
| --- | --- |
| `barVirt` | Mapped BAR0 Ring-3 virtual base address. |
| `dstrdBytes` | NVMe doorbell stride in bytes. |
| `ioIrq` | Bound I/O interrupt event handle. |
| `startLba` | Starting physical 512-byte LBA. |
| `sectorCount` | Number of 512-byte sectors to check. |
| `nextCid` | Running NVMe command identifier. |
| `ioSqTail` | Running I/O SQ1 tail index. |
| `ioCqHead` | Running I/O CQ1 head index. |
| `ioPhase` | Expected I/O CQ1 phase bit. |
| `ioIrqs` | Cumulative I/O interrupt count. |
| `outReadOk` | Receives false if any read failed. |

**Returns** True when all reads succeeded and every byte in the range was zero.

### CleanupHardware

```csharp
private static void CleanupHardware(
    ulong devCap,
    ulong queueVmo,
    ulong idVmo,
    ulong waitVmo,
    ulong adminIrq,
    ulong ioIrq,
    ulong ctrlRingVmo,
    ulong ctrlRingVaddr,
    ulong failSignalEp,
    ulong failCode
)
```

Unbinds driver DMA queues, closes IRQ and VMO handles, and optionally writes a startup failure code before exiting.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased NVMe DeviceCap capability handle. |
| `queueVmo` | 16 KB Admin and I/O queue VMO handle, or 0. |
| `idVmo` | 4 KB Identify scratch VMO handle, or 0. |
| `waitVmo` | 4 KB WaitSetWait handle-array VMO handle, or 0. |
| `adminIrq` | Admin MSI-X IrqEvent handle, or 0. |
| `ioIrq` | I/O MSI-X IrqEvent handle, or 0. |
| `ctrlRingVmo` | Derived control ring VMO grant handle, or 0. |
| `ctrlRingVaddr` | Mapped virtual base address of the control ring. |
| `failSignalEp` | Non-zero control endpoint to signal on startup failure, or 0 on orderly shutdown. |
| `failCode` | Diagnostic failure code written to ctrlRingVaddr + 0x20 when &lt;paramref name="failSignalEp"/&gt; is non-zero. |

### CloseClientSession

```csharp
private static void CloseClientSession(
    ulong devCap,
    int sessionSlot,
    ulong[] clientEp,
    ulong[] clientRingVmo,
    ulong[] bufVmo,
    ulong[] bufPages,
    ulong[] bufIova
)
```

Unbinds all registered DMA buffers and releases ring and endpoint handles for one closed client session.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased NVMe DeviceCap capability handle. |
| `sessionSlot` | Zero-based client session slot (0..14). |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client session ring VMO grant table. |
| `bufVmo` | Flat 120-entry registered DMA buffer VMO handle table. |
| `bufPages` | Flat 120-entry registered DMA buffer page count table. |
| `bufIova` | Flat 120-entry registered DMA buffer IOVA table. |

### CloseHardwareOrOverlayClientSession

```csharp
private static void CloseHardwareOrOverlayClientSession(
    ulong devCap,
    int sessionSlot,
    bool usedRamOverlay,
    ulong[] clientEp,
    ulong[] clientRingVmo,
    byte[] clientIsAdmin,
    ulong[] bufVmo,
    ulong[] bufPages,
    ulong[] bufIova,
    ulong[] bufRights
)
```

Unbinds all registered DMA or overlay buffers and releases ring and endpoint handles for one closed client session.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased NVMe DeviceCap capability handle. |
| `sessionSlot` | Zero-based client session slot (0..14). |
| `usedRamOverlay` | True when this session mapped client buffers for RAM-disk overlay access instead of IOMMU DMA. |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client session ring VMO grant table. |
| `clientIsAdmin` | Active per-client admin flag table. |
| `bufVmo` | Flat 120-entry registered DMA buffer VMO handle table. |
| `bufPages` | Flat 120-entry registered DMA buffer page count table. |
| `bufIova` | Flat 120-entry registered DMA buffer IOVA table. |
| `bufRights` | Flat 120-entry registered buffer rights table for RAM-disk overlay clients. |

### CloseRamDiskClientSession

```csharp
private static void CloseRamDiskClientSession(
    int sessionSlot,
    ulong[] clientEp,
    ulong[] clientRingVmo,
    ulong[] bufVmo,
    ulong[] bufPages,
    ulong[] bufRights
)
```

Unmaps all registered client buffer VMOs and closes ring and endpoint handles for one closed RAM-disk client session.

| Parameter | Description |
| --- | --- |
| `sessionSlot` | Zero-based client session slot (0..14). |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client session ring VMO grant table. |
| `bufVmo` | Flat 120-entry registered client buffer VMO handle table. |
| `bufPages` | Flat 120-entry registered client buffer page count table. |
| `bufRights` | Flat 120-entry registered client buffer DMA rights table. |

### FallbackToRamDisk

```csharp
private static void FallbackToRamDisk(
    ulong devCap,
    ulong barVirt,
    ulong queueVmo,
    ulong idVmo,
    ulong waitVmo,
    ulong adminIrq,
    ulong ioIrq,
    ulong serialWord,
    ulong ctrlEp,
    ulong ctrlRingVmo,
    ulong ctrlRingVaddr
)
```

Releases hardware NVMe DMA, IRQ, and DeviceCap resources and hands control to the supervisor-backed persistent 64 MB RAM-disk block service.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased NVMe DeviceCap capability handle. |
| `barVirt` | Mapped BAR0 virtual base address to disable CC.EN on, or 0 to skip MMIO disable. |
| `queueVmo` | 20 KB Admin and I/O queue VMO handle. |
| `idVmo` | 4 KB Identify scratch VMO handle. |
| `waitVmo` | 4 KB WaitSetWait handle-array VMO handle. |
| `adminIrq` | Admin IrqEvent capability handle. |
| `ioIrq` | I/O IrqEvent capability handle. |
| `serialWord` | First 8 bytes of the NVMe serial number, or 0 if unavailable. |
| `ctrlEp` | Supervisor control channel endpoint handle. |
| `ctrlRingVmo` | Derived control ring VMO grant handle. |
| `ctrlRingVaddr` | Mapped virtual base address of the control ring. |

### HandleClientRequest

```csharp
private static int HandleClientRequest(
    ulong devCap,
    ulong barVirt,
    ulong dstrdBytes,
    ulong ioIrq,
    ulong nsBlocks,
    DiskProvisionGuard provGuard,
    ref ulong partitionBaseLba,
    ref ulong visibleBlocks,
    ulong serialWord,
    ulong maxPagesPerCmd,
    bool hasVwc,
    int sessionSlot,
    bool isAdmin,
    bool readOnlyCompat,
    ulong ep,
    uint opCode,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong[] bufVmo,
    ulong[] bufPages,
    ulong[] bufIova,
    ref uint nextCid,
    ref uint ioSqTail,
    ref uint ioCqHead,
    ref uint ioPhase,
    ref ulong ioIrqs,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Dispatches one block-I/O or admin provisioning request for client session &lt;paramref name="sessionSlot"/&gt;.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased NVMe DeviceCap capability handle. |
| `barVirt` | Mapped BAR0 Ring-3 virtual base address. |
| `dstrdBytes` | NVMe doorbell stride in bytes. |
| `ioIrq` | Bound I/O MSI-X IrqEvent capability handle. |
| `nsBlocks` | Total physical 512-byte sectors reported by NVMe Namespace 1. |
| `provGuard` | Non-destructive GPT provisioning guard protecting pre-existing foreign partitions. |
| `partitionBaseLba` | First physical 512-byte sector of the authorized BasaltFS extent. |
| `visibleBlocks` | Total authorized BasaltFS 512-byte sectors exposed to normal clients. |
| `serialWord` | First 8 bytes of the NVMe controller serial number. |
| `maxPagesPerCmd` | Maximum 4 KB pages allowed in a single NVMe PRP-list command per controller MDTS. |
| `hasVwc` | True when NVMe Identify Controller advertises a volatile write cache. |
| `sessionSlot` | Zero-based client session slot (0..14). |
| `isAdmin` | True when Supervisor authorized admin disk provisioning RPCs for this session. |
| `readOnlyCompat` | True when profile=hwcheck read-only lockout forbids all physical disk writes. |
| `ep` | Client session channel endpoint handle. |
| `opCode` | Block-I/O operation code. |
| `arg0` | First request argument word. |
| `arg1` | Second request argument word. |
| `arg2` | Third request argument word. |
| `arg3` | Fourth request argument word. |
| `bufVmo` | Flat 120-entry table of registered client DMA VMO handles. |
| `bufPages` | Flat 120-entry table of registered DMA buffer page counts. |
| `bufIova` | Flat 120-entry table of bound non-identity IOVAs. |
| `nextCid` | Running NVMe command identifier. |
| `ioSqTail` | Running I/O SQ1 tail index. |
| `ioCqHead` | Running I/O CQ1 head index. |
| `ioPhase` | Expected I/O CQ1 phase bit. |
| `ioIrqs` | Cumulative I/O MSI-X interrupt count. |
| `outR0` | Receives response Res0. |
| `outR1` | Receives response Res1. |
| `outR2` | Receives response Res2. |
| `outR3` | Receives response Res3. |

**Returns** Signed RPC status code.

### HandleRamDiskClientRequest

```csharp
private static int HandleRamDiskClientRequest(
    ulong nsBlocks,
    ulong serialWord,
    int sessionSlot,
    ulong ep,
    uint opCode,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong[] bufVmo,
    ulong[] bufPages,
    ulong[] bufRights,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Dispatches one BLK.NVME request against the persistent RAM-disk backing VMO.

| Parameter | Description |
| --- | --- |
| `nsBlocks` | Total 512-byte sectors in the RAM-disk volume. |
| `serialWord` | 8-byte serial identifier reported by BlkOpQueryGeometry. |
| `sessionSlot` | Zero-based client session slot (0..14). |
| `ep` | Client session channel endpoint handle. |
| `opCode` | Block-I/O operation code. |
| `arg0` | First request argument word. |
| `arg1` | Second request argument word. |
| `arg2` | Third request argument word. |
| `arg3` | Fourth request argument word. |
| `bufVmo` | Flat 120-entry table of registered client buffer VMO handles. |
| `bufPages` | Flat 120-entry table of registered client buffer page counts. |
| `bufRights` | Flat 120-entry table of client buffer DMA direction rights. |
| `outR0` | Receives response Res0. |
| `outR1` | Receives response Res1. |
| `outR2` | Receives response Res2. |
| `outR3` | Receives response Res3. |

**Returns** Signed RPC status code.

### InspectNamespaceWriteSafety

```csharp
private static bool InspectNamespaceWriteSafety(
    ulong barVirt,
    ulong dstrdBytes,
    ulong ioIrq,
    ulong nsBlocks,
    DiskProvisionGuard provGuard,
    ref uint nextCid,
    ref uint ioSqTail,
    ref uint ioCqHead,
    ref uint ioPhase,
    ref ulong ioIrqs,
    out ulong outBaseLba,
    out ulong outVisibleBlocks
)
```

Reads NVMe Namespace 1 metadata strictly read-only to populate &lt;paramref name="provGuard"/&gt; and locate an authorized whole-disk or GPT BasaltFS extent while protecting foreign OS partitions.

| Parameter | Description |
| --- | --- |
| `barVirt` | Mapped BAR0 Ring-3 virtual base address. |
| `dstrdBytes` | NVMe doorbell stride in bytes. |
| `ioIrq` | Bound I/O interrupt event handle. |
| `nsBlocks` | Total 512-byte sectors reported by Namespace 1. |
| `provGuard` | Non-destructive GPT provisioning guard populated with foreign, ESP, and BasaltFS extents. |
| `nextCid` | Running NVMe command identifier. |
| `ioSqTail` | Running I/O SQ1 tail index. |
| `ioCqHead` | Running I/O CQ1 head index. |
| `ioPhase` | Expected I/O CQ1 phase bit. |
| `ioIrqs` | Cumulative I/O interrupt count. |
| `outBaseLba` | Receives the authorized starting physical LBA (0 for whole disk or GPT FirstLba). |
| `outVisibleBlocks` | Receives the authorized visible 512-byte sector count. |

**Returns** True when hardware read/write access is authorized on the returned BasaltFS extent, or false for foreign OS disks without a BasaltFS partition.

### ReadInspect8Sectors

```csharp
private static bool ReadInspect8Sectors(
    ulong barVirt,
    ulong dstrdBytes,
    ulong ioIrq,
    ulong startLba,
    ref uint nextCid,
    ref uint ioSqTail,
    ref uint ioCqHead,
    ref uint ioPhase,
    ref ulong ioIrqs
)
```

Reads 8 contiguous 512-byte sectors into DataVaddr strictly read-only during namespace safety inspection.

| Parameter | Description |
| --- | --- |
| `barVirt` | Mapped BAR0 Ring-3 virtual base address. |
| `dstrdBytes` | NVMe doorbell stride in bytes. |
| `ioIrq` | Bound I/O interrupt event handle. |
| `startLba` | Starting 512-byte logical block address. |
| `nextCid` | Running NVMe command identifier. |
| `ioSqTail` | Running I/O SQ1 tail index. |
| `ioCqHead` | Running I/O CQ1 head index. |
| `ioPhase` | Expected I/O CQ1 phase bit. |
| `ioIrqs` | Cumulative I/O interrupt count. |

**Returns** True when the 4 KB read completed without error.
