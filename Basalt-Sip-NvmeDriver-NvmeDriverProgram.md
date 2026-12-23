[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.NvmeDriver](https://github.com/obselate/Basalt/wiki/Basalt-Sip-NvmeDriver)

# `Basalt.Sip.NvmeDriver.NvmeDriverProgram`

**Declared access** `public`

Ring-3 G# PCIe NVMe driver SIP exercising MmioMapBar, IommuBindVmo, IrqBindEvent, MSI-X waits, and DMA containment.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Bar0Base` | `ulong` | Fixed Ring-3 virtual address where PCIe NVMe BAR0 is mapped uncacheable RW+NX. |
| `BufferVmoBytes` | `ulong` | Byte size of the NVMe queue and data VMOs (four 4 KB pages each). |
| `CoordBase` | `ulong` | Default Ring-3 virtual base address of the coordination VMO when spawned with coordVaddr equal to zero. |
| `DataIova` | `ulong` | Non-identity 8 GB I/O virtual base address bound for the 16 KB NVMe data VMO. |
| `DataVaddr` | `ulong` | Fixed Ring-3 virtual address where the 16 KB Identify and sector data VMO is mapped. |
| `DerivedIova` | `ulong` | Non-identity 12 GB I/O virtual base address used to verify derived-VMO DMA revocation. |
| `ModeBlockService` | `ulong` | Autonomous bootstrap sub-mode running the production multi-client zero-copy block-I/O service. |
| `ModeContinuousMultiQueueDma` | `ulong` | Execution mode running continuous 2-queue NVMe DMA until force-killed mid-DMA during chaos testing. |
| `ModeIdentifyAndRw` | `ulong` | Execution mode running Identify, 8-sector Write and Read DMA, and derived-VMO revocation. |
| `ModeRamDiskBlockService` | `ulong` | Autonomous bootstrap sub-mode running the supervisor-backed persistent 64 MB RAM-disk block service. |
| `ModeRespawnReadback` | `ulong` | Execution mode run after supervisor respawn to verify persisted 8-sector readback integrity. |
| `ModeRogueDma` | `ulong` | Execution mode issuing an intentional rogue DMA Read targeting an unbound physical canary address. |
| `MultiQueueVmoBytes` | `ulong` | Byte size of the multi-queue NVMe queue and data VMOs used in continuous DMA Mode 4 (six 4 KB pages each). |
| `QueueIova` | `ulong` | Non-identity 4 GB I/O virtual base address bound for the 16 KB NVMe queue VMO. |
| `QueueVaddr` | `ulong` | Fixed Ring-3 virtual address where the 16 KB Admin and I/O queue VMO is mapped. |

[Main](#main) / [SubmitAndAwait](#submitandawait) / [SubmitAndAwaitPrp](#submitandawaitprp) / [WaitControllerReady](#waitcontrollerready) / [WriteSqe](#writesqe) / [WriteSqePrp](#writesqeprp)

### Main

```csharp
public static void Main(ulong mode, ulong coordVaddr)
```

Entry point invoked by SipStart with execution mode or Ring-3 bootstrap channel handle and optional coordination VMO address.

| Parameter | Description |
| --- | --- |
| `mode` | Execution mode selector (1..4), or packed child bootstrap channel handle (&gt; 0xFFFF) in autonomous mode. |
| `coordVaddr` | Virtual base address of the coordination VMO, or 0 to use CoordBase. |

### SubmitAndAwait

```csharp
public static bool SubmitAndAwait(
    ulong barVirt,
    ulong dstrdBytes,
    ulong qid,
    ulong sqVaddr,
    ulong cqVaddr,
    ulong irqHandle,
    uint opcode,
    uint cid,
    uint nsid,
    ulong prp1,
    uint dw10,
    uint dw11,
    uint dw12,
    ref uint sqTail,
    ref uint cqHead,
    ref uint phase,
    ref ulong irqWakeups
)
```

Submits one NVMe command, rings the SQ tail doorbell, awaits its MSI-X IrqEvent via WaitSetWait, and checks CQE status.

| Parameter | Description |
| --- | --- |
| `barVirt` | Mapped BAR0 Ring-3 virtual base address. |
| `dstrdBytes` | NVMe doorbell stride in bytes. |
| `qid` | Queue identifier (0 for Admin, 1 for I/O). |
| `sqVaddr` | Virtual base address of the Submission Queue page. |
| `cqVaddr` | Virtual base address of the Completion Queue page. |
| `irqHandle` | Bound IrqEvent capability handle for this queue's MSI-X vector. |
| `opcode` | NVMe command opcode byte. |
| `cid` | Unique 16-bit command identifier. |
| `nsid` | Target NVMe namespace identifier. |
| `prp1` | 4 KB-aligned IOVA for PRP1. |
| `dw10` | Command-specific dword 10. |
| `dw11` | Command-specific dword 11. |
| `dw12` | Command-specific dword 12. |
| `sqTail` | Running Submission Queue tail index updated on submission. |
| `cqHead` | Running Completion Queue head index updated on completion. |
| `phase` | Expected Completion Queue phase bit flipped on wrap. |
| `irqWakeups` | Running count of WaitSetWait interrupt wakeups observed. |

**Returns** True when the CQE completes with zero NVMe status code.

### SubmitAndAwaitPrp

```csharp
public static bool SubmitAndAwaitPrp(
    ulong barVirt,
    ulong dstrdBytes,
    ulong qid,
    ulong sqVaddr,
    ulong cqVaddr,
    ulong irqHandle,
    uint opcode,
    uint cid,
    uint nsid,
    ulong prp1,
    ulong prp2,
    uint dw10,
    uint dw11,
    uint dw12,
    ref uint sqTail,
    ref uint cqHead,
    ref uint phase,
    ref ulong irqWakeups
)
```

Submits one multi-page PRP-list NVMe command, rings the SQ tail doorbell, awaits its MSI-X IrqEvent via WaitSetWait, and checks CQE status.

| Parameter | Description |
| --- | --- |
| `barVirt` | Mapped BAR0 Ring-3 virtual base address. |
| `dstrdBytes` | NVMe doorbell stride in bytes. |
| `qid` | Queue identifier (0 for Admin, 1 for I/O). |
| `sqVaddr` | Virtual base address of the Submission Queue page. |
| `cqVaddr` | Virtual base address of the Completion Queue page. |
| `irqHandle` | Bound IrqEvent capability handle for this queue's MSI-X vector. |
| `opcode` | NVMe command opcode byte. |
| `cid` | Unique 16-bit command identifier. |
| `nsid` | Target NVMe namespace identifier. |
| `prp1` | 4 KB-aligned IOVA for PRP1. |
| `prp2` | 4 KB-aligned IOVA for second page or PRP list page, or 0. |
| `dw10` | Command-specific dword 10. |
| `dw11` | Command-specific dword 11. |
| `dw12` | Command-specific dword 12. |
| `sqTail` | Running Submission Queue tail index updated on submission. |
| `cqHead` | Running Completion Queue head index updated on completion. |
| `phase` | Expected Completion Queue phase bit flipped on wrap. |
| `irqWakeups` | Running count of WaitSetWait interrupt wakeups observed. |

**Returns** True when the CQE completes with zero NVMe status code.

### WaitControllerReady

```csharp
public static bool WaitControllerReady(ulong barVirt, bool expectReady)
```

Polls NVMe CSTS.RDY until it matches &lt;paramref name="expectReady"/&gt; or times out.

| Parameter | Description |
| --- | --- |
| `barVirt` | Mapped BAR0 virtual base address. |
| `expectReady` | True to wait for RDY=1, or false to wait for RDY=0. |

**Returns** True when CSTS.RDY reaches the expected state without CFS fatal error.

### WriteSqe

```csharp
public static void WriteSqe(
    ulong sqVaddr,
    uint slot,
    uint opcode,
    uint cid,
    uint nsid,
    ulong prp1,
    uint dw10,
    uint dw11,
    uint dw12
)
```

Writes one 64-byte NVMe Submission Queue Entry into &lt;paramref name="sqVaddr"/&gt; at slot &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `sqVaddr` | Virtual base address of the Submission Queue page. |
| `slot` | Zero-based queue entry index (0 to 15). |
| `opcode` | NVMe command opcode byte. |
| `cid` | Command identifier written into DW0 upper 16 bits. |
| `nsid` | Target NVMe namespace identifier (0 for Admin). |
| `prp1` | 4 KB-aligned IOVA for PRP1. |
| `dw10` | Command-specific dword 10. |
| `dw11` | Command-specific dword 11. |
| `dw12` | Command-specific dword 12. |

### WriteSqePrp

```csharp
public static void WriteSqePrp(
    ulong sqVaddr,
    uint slot,
    uint opcode,
    uint cid,
    uint nsid,
    ulong prp1,
    ulong prp2,
    uint dw10,
    uint dw11,
    uint dw12
)
```

Writes one 64-byte NVMe Submission Queue Entry with both PRP1 and PRP2/PRP-list IOVA fields into &lt;paramref name="sqVaddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `sqVaddr` | Virtual base address of the Submission Queue page. |
| `slot` | Zero-based queue entry index (0 to 15). |
| `opcode` | NVMe command opcode byte. |
| `cid` | Command identifier written into DW0 upper 16 bits. |
| `nsid` | Target NVMe namespace identifier. |
| `prp1` | 4 KB-aligned IOVA for PRP1. |
| `prp2` | 4 KB-aligned IOVA for second page or PRP list page, or 0 for single-page transfers. |
| `dw10` | Command-specific dword 10. |
| `dw11` | Command-specific dword 11. |
| `dw12` | Command-specific dword 12. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `IrqWaitStepTicks` | `ulong` | Bounded TSC tick delta per WaitSetWait step while awaiting NVMe CQE MSI-X delivery. |
| `QualificationDiskSerial` | `ulong` | Expected 8-byte little-endian ASCII serial ("deadbeef") required before issuing raw test sector writes. |
| `QueueDepth` | `uint` | Number of entries in each NVMe Submission and Completion Queue. |
| `ReadySpinLimit` | `ulong` | Maximum poll iterations waiting for NVMe controller RDY transitions. |
| `SectorCount` | `ulong` | Number of 512-byte sectors written and verified (8 sectors = 4096 bytes). |

[FailAndSignal](#failandsignal) / [FillPattern](#fillpattern) / [RecvHandleBlocking](#recvhandleblocking) / [RunAutonomousBootstrapMode](#runautonomousbootstrapmode) / [RunContinuousMultiQueueDma](#runcontinuousmultiqueuedma) / [RunStandardNvmeFlow](#runstandardnvmeflow) / [VerifyDerivedDmaRevoke](#verifyderiveddmarevoke) / [VerifyPattern](#verifypattern) / [VerifySelectiveIovaRecycle](#verifyselectiveiovarecycle) / [ZeroPage](#zeropage)

### FailAndSignal

```csharp
private static void FailAndSignal(ulong baseAddr, ulong doneEp, ulong code)
```

Records a diagnostic failure code into the coordination VMO and signals &lt;paramref name="doneEp"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Coordination VMO virtual base address. |
| `doneEp` | Completion channel endpoint handle, or 0. |
| `code` | Non-zero error diagnostic code. |

### FillPattern

```csharp
private static void FillPattern(ulong pageVaddr, ulong seed)
```

Fills one 4 KB page (8 sectors) with a deterministic seed-derived 64-bit pattern.

| Parameter | Description |
| --- | --- |
| `pageVaddr` | Ring-3 virtual base address of the 4 KB page. |
| `seed` | Deterministic run seed. |

### RecvHandleBlocking

```csharp
private static bool RecvHandleBlocking(ulong ep, out ulong outHandle)
```

Blocks on &lt;paramref name="ep"/&gt; until one capability handle is dequeued via Call 6 HandleTransferRecv.

| Parameter | Description |
| --- | --- |
| `ep` | Receiver channel endpoint handle. |
| `outHandle` | Receives the dequeued packed 64-bit capability handle. |

**Returns** True when a non-zero capability handle was received.

### RunAutonomousBootstrapMode

```csharp
private static void RunAutonomousBootstrapMode(ulong childBootEp)
```

Executes autonomous Ring-3 NVMe bootstrap receiving its leased DeviceCap and coordination VMO over &lt;paramref name="childBootEp"/&gt;.

| Parameter | Description |
| --- | --- |
| `childBootEp` | Packed bootstrap channel endpoint handle installed at slot 0 by Call 10 TaskCreate. |

### RunContinuousMultiQueueDma

```csharp
private static void RunContinuousMultiQueueDma(
    ulong baseAddr,
    ulong devCap,
    ulong doneEp,
    ulong seed,
    ulong cycleId
)
```

Brings up Admin plus two hardware I/O queues (QID 1 and QID 2), verifies multi-queue DMA, and saturates both queues until force-killed.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Coordination VMO virtual base address. |
| `devCap` | Exclusive NVMe DeviceCap capability handle. |
| `doneEp` | Optional completion channel endpoint handle. |
| `seed` | Deterministic run seed. |
| `cycleId` | One-based chaos restart cycle identifier. |

### RunStandardNvmeFlow

```csharp
private static void RunStandardNvmeFlow(
    ulong mode,
    ulong baseAddr,
    ulong devCap,
    ulong doneEp,
    ulong seed,
    ulong rogueIova,
    bool autonomousMode
)
```

Runs the standard NVMe Admin+I/O bring-up, sector write/readback, and selective DMA verification flow.

| Parameter | Description |
| --- | --- |
| `mode` | Execution mode selector (1 identify+rw, 2 rogue DMA, 3 post-respawn readback). |
| `baseAddr` | Mapped coordination VMO virtual base address. |
| `devCap` | Exclusive or leased NVMe DeviceCap capability handle. |
| `doneEp` | Completion channel endpoint handle, or 0. |
| `seed` | Deterministic run seed. |
| `rogueIova` | Unbound physical canary IOVA for ModeRogueDma. |
| `autonomousMode` | True when launched by the autonomous Ring-3 supervisor. |

### VerifyDerivedDmaRevoke

```csharp
private static bool VerifyDerivedDmaRevoke(ulong devCap)
```

Verifies that binding an attenuated derived VMO grant for DMA succeeds and that CapRevoke synchronously unbinds it.

| Parameter | Description |
| --- | --- |
| `devCap` | Exclusive DeviceCap capability handle. |

**Returns** True when derived DMA bind, revocation, rejected rebind, and root close all succeed cleanly.

### VerifyPattern

```csharp
private static bool VerifyPattern(ulong pageVaddr, ulong seed)
```

Verifies that every 64-bit word in a 4 KB page matches the deterministic pattern for &lt;paramref name="seed"/&gt;.

| Parameter | Description |
| --- | --- |
| `pageVaddr` | Ring-3 virtual base address of the readback 4 KB page. |
| `seed` | Deterministic run seed. |

**Returns** True when all 512 words match without mismatch.

### VerifySelectiveIovaRecycle

```csharp
private static bool VerifySelectiveIovaRecycle(ulong devCap)
```

Verifies selective single-IOVA unbind and rebind via Call 12 DmaNone while Admin and I/O queue DMA bindings remain active.

| Parameter | Description |
| --- | --- |
| `devCap` | Active leased DeviceCap capability handle. |

**Returns** True when bind, selective unbind, rebind at the same IOVA, second unbind, and VMO close all succeed.

### ZeroPage

```csharp
private static void ZeroPage(ulong pageVaddr)
```

Zeroes one 4 KB page before an NVMe DMA readback operation.

| Parameter | Description |
| --- | --- |
| `pageVaddr` | Ring-3 virtual base address of the 4 KB page. |
