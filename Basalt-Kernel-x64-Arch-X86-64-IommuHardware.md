[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.IommuHardware`

**Declared access** `internal`

Drives Intel VT-d and AMD-Vi hardware registers, Queued Invalidation, IRTE programming, and fault-interrupt quarantine.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxUnits` | `int` | Maximum hardware IOMMU units managed concurrently. |
| `IommuHwLock` | `TicketSpinLock` | Rank-5 leaf IRQ-safe spinlock serializing hardware IOMMU MMIO queues, context writes, and fault records. |
| `HasPendingFaults` | `uint` | Atomic flag set to 1 while at least one hardware IOMMU fault awaits scheduler teardown. |
| `TotalHardwareFaults` | `ulong` | Cumulative count of hardware IOMMU DMA faults intercepted across this boot. |
| `LastFaultIova` | `ulong` | Most recent faulting IOVA observed by [`IommuHardware.HandleFaultInterrupt`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware#handlefaultinterrupt). |
| `LastFaultBdf` | `ushort` | Most recent faulting PCI BDF observed by [`IommuHardware.HandleFaultInterrupt`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware#handlefaultinterrupt). |
| `LastFaultReason` | `byte` | Most recent hardware fault reason byte observed by [`IommuHardware.HandleFaultInterrupt`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware#handlefaultinterrupt). |
| `ActiveUnitCount` | `uint` | Number of initialized hardware IOMMU units. |

[GetUnitPtr](#getunitptr) / [InitializeAfterSmp](#initializeaftersmp) / [SyncDeviceContextAndFlush](#syncdevicecontextandflush) / [FlushIotlbSynchronous](#flushiotlbsynchronous) / [FlushIotlbRangeSynchronous](#flushiotlbrangesynchronous) / [ProgramIrteAndMsix](#programirteandmsix) / [HandleFaultInterrupt](#handlefaultinterrupt) / [DrainPendingFaults](#drainpendingfaults) / [RecordPendingFaultLocked](#recordpendingfaultlocked)

### GetUnitPtr

```csharp
internal static HardwareIommuUnitState* GetUnitPtr(uint index)
```

Returns a pointer to hardware unit `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based hardware unit index (0..3). |

**Returns** Pointer to the [`HardwareIommuUnitState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-HardwareIommuUnitState) slot.

### InitializeAfterSmp

```csharp
internal static void InitializeAfterSmp()
```

Parses ACPI MCFG/DMAR/IVRS, discovers PCIe endpoints, maps kernel MMIO pages, and boots hardware IOMMU in default-deny mode.

### SyncDeviceContextAndFlush

```csharp
internal static bool SyncDeviceContextAndFlush(
    byte unitIndex,
    ushort bdf,
    ushort domainId,
    ulong slptRootPhys,
    byte agawCode,
    bool present
)
```

Updates the hardware Context Entry for `bdf` and completes synchronous Context-Cache and IOTLB invalidation.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU unit index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `domainId` | Non-zero hardware domain identifier. |
| `slptRootPhys` | 4 KB physical root address of the SLPT, or 0 when clearing. |
| `agawCode` | VT-d AW encoding (1 for 39-bit, 2 for 48-bit). |
| `present` | True to install active translation, false to revert to default-deny. |

**Returns** True once hardware confirmed completion of context and IOTLB invalidation.

### FlushIotlbSynchronous

```csharp
internal static bool FlushIotlbSynchronous(byte unitIndex, ushort domainId)
```

Executes a synchronous hardware IOTLB flush for `domainId` under [`IommuHardware.IommuHwLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware).

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU unit index. |
| `domainId` | Non-zero hardware domain identifier. |

**Returns** True once hardware confirmed IOTLB invalidation completion.

### FlushIotlbRangeSynchronous

```csharp
internal static bool FlushIotlbRangeSynchronous(
    byte unitIndex,
    ushort domainId,
    ulong iova,
    uint pageCount,
    bool wasPresent
)
```

Executes a page-selective or domain-selective synchronous hardware IOTLB flush under [`IommuHardware.IommuHwLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware).

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU unit index. |
| `domainId` | Non-zero hardware domain identifier. |
| `iova` | 4 KB-aligned starting I/O virtual address. |
| `pageCount` | Number of contiguous 4 KB pages affected. |
| `wasPresent` | True when unmapping or replacing an existing translation, false for a new mapping. |

**Returns** True once hardware confirmed completion or no invalidation was required.

### ProgramIrteAndMsix

```csharp
internal static bool ProgramIrteAndMsix(
    byte unitIndex,
    uint irteIndex,
    ushort bdf,
    byte cpuVector,
    ulong msixEntryPhys,
    bool enable
)
```

Programs a hardware VT-d IRTE locked to `bdf`, flushes IEC synchronously, and updates the MSI-X table entry.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU unit index. |
| `irteIndex` | Zero-based IRTE slot index (0..1023). |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier locked in IRTE SID. |
| `cpuVector` | Target CPU IDT interrupt vector. |
| `msixEntryPhys` | Physical address of the 16-byte PCIe MSI-X table entry. |
| `enable` | True to unmask remapped delivery, or false to mask and clear the IRTE. |

**Returns** True once hardware confirmed IEC invalidation completion.

### HandleFaultInterrupt

```csharp
internal static void HandleFaultInterrupt()
```

Handles hardware IOMMU Fault Event Interrupt (0xE3), immediately quarantining faulting BDFs and queuing teardown.

### DrainPendingFaults

```csharp
internal static void DrainPendingFaults()
```

Drains queued hardware IOMMU faults in clean Ring-0 scheduler context, terminating owning tasks and posting FaultRecords.

### RecordPendingFaultLocked

```csharp
internal static void RecordPendingFaultLocked(
    ushort segment,
    ushort sid,
    byte reason,
    byte isRead,
    bool flushOk,
    ulong faultIova
)
```

Appends one hardware IOMMU fault notification into the ISR-to-scheduler ring while holding [`IommuHardware.IommuHwLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware).

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group of the faulting requester. |
| `sid` | 16-bit PCI Bus/Device/Function requester identifier. |
| `reason` | VT-d fault reason or AMD-Vi event code. |
| `isRead` | Non-zero when the faulting DMA was a read. |
| `flushOk` | True when hardware context/DTE and IOTLB invalidation completed synchronously. |
| `faultIova` | Page-aligned faulting IOVA. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `VtdRegCap` | `uint` | VT-d Capability Register offset. |
| `VtdRegEcap` | `uint` | VT-d Extended Capability Register offset. |
| `VtdRegGcmd` | `uint` | VT-d Global Command Register offset. |
| `VtdRegGsts` | `uint` | VT-d Global Status Register offset. |
| `VtdRegRtaddr` | `uint` | VT-d Root Table Address Register offset. |
| `VtdRegFsts` | `uint` | VT-d Fault Status Register offset. |
| `VtdRegFectl` | `uint` | VT-d Fault Event Control Register offset. |
| `VtdRegFedata` | `uint` | VT-d Fault Event Data Register offset. |
| `VtdRegFeaddr` | `uint` | VT-d Fault Event Address Register offset. |
| `VtdRegFeuaddr` | `uint` | VT-d Fault Event Upper Address Register offset. |
| `VtdRegPmen` | `uint` | VT-d Protected Memory Enable Register offset. |
| `VtdRegIqt` | `uint` | VT-d Invalidation Queue Tail Register offset. |
| `VtdRegIqa` | `uint` | VT-d Invalidation Queue Address Register offset. |
| `VtdRegIrta` | `uint` | VT-d Interrupt Remapping Table Address Register offset. |
| `VtdGcmdTe` | `uint` | VT-d GCMD/GSTS Translation Enable bit (bit 31). |
| `VtdGcmdSrtp` | `uint` | VT-d GCMD/GSTS Set Root Table Pointer bit (bit 30). |
| `VtdGcmdWbf` | `uint` | VT-d GCMD/GSTS Write Buffer Flush bit (bit 27). |
| `VtdGcmdQie` | `uint` | VT-d GCMD/GSTS Queued Invalidation Enable bit (bit 26). |
| `VtdGcmdIre` | `uint` | VT-d GCMD/GSTS Interrupt Remapping Enable bit (bit 25). |
| `VtdGcmdSirtp` | `uint` | VT-d GCMD/GSTS Set Interrupt Remap Table Pointer bit (bit 24). |
| `VtdGcmdPreserveMask` | `uint` | Persistent GCMD enable mask preserving TE, QIE, and IRE while keeping CFI=0 and one-shot bits cleared. |
| `MaxPendingFaults` | `int` | Capacity of the pending hardware IOMMU fault FIFO. |
| `_units` | `HardwareIommuUnitStorage` | Static storage for active hardware IOMMU unit descriptors. |
| `_pendingFaults` | `PendingIommuFaultStorage` | Static FIFO storage for pending hardware IOMMU faults. |
| `_faultHead` | `uint` | Head index of [`IommuHardware._pendingFaults`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware). |
| `_faultTail` | `uint` | Tail index of [`IommuHardware._pendingFaults`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware). |
| `_faultCount` | `uint` | Number of queued faults in [`IommuHardware._pendingFaults`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware). |

[GetPendingFaultPtr](#getpendingfaultptr) / [InitializeIntelVtdUnits](#initializeintelvtdunits) / [PreallocateContextTableForBus](#preallocatecontexttableforbus) / [FindIrUnitForSegmentLocked](#findirunitforsegmentlocked) / [WriteVtdContextEntryAndFlushLocked](#writevtdcontextentryandflushlocked) / [SetVtdGcmdBit](#setvtdgcmdbit) / [PulseVtdOneShotGcmd](#pulsevtdoneshotgcmd) / [TriggerVtdWriteBufferFlush](#triggervtdwritebufferflush) / [EnqueueVtdQiDescriptor](#enqueuevtdqidescriptor) / [CommitAndWaitVtdQi](#commitandwaitvtdqi) / [EnqueueTwoVtdQiDescriptorsAndWait](#enqueuetwovtdqidescriptorsandwait) / [SubmitVtdQiContextAndIotlbWait](#submitvtdqicontextandiotlbwait) / [SubmitVtdQiIecWait](#submitvtdqiiecwait) / [ClearPendingFaultsForBdfLocked](#clearpendingfaultsforbdflocked) / [ClearVtdFaultRecordsForBdfLocked](#clearvtdfaultrecordsforbdflocked) / [ClearAllVtdFaultRecords](#clearallvtdfaultrecords)

### GetPendingFaultPtr

```csharp
private static PendingIommuFault* GetPendingFaultPtr(uint index)
```

Returns a pointer to pending fault slot `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based slot index (0..15). |

**Returns** Pointer to the [`PendingIommuFault`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-PendingIommuFault) slot.

### InitializeIntelVtdUnits

```csharp
private static bool InitializeIntelVtdUnits()
```

Initializes all discovered Intel VT-d DRHD units with default-deny Root/Context tables, pre-installed RMRR continuity, QI, IRTE, and fault IRQs.

**Returns** True when all active VT-d units initialized DMA Translation and at least one unit activated Interrupt Remapping.

### PreallocateContextTableForBus

```csharp
private static bool PreallocateContextTableForBus(
    ulong* rootVirt,
    byte bus,
    bool coherent
)
```

Allocates and links a zeroed default-deny 4 KB VT-d Context Table for `bus` if not already present.

| Parameter | Description |
| --- | --- |
| `rootVirt` | Higher-half pointer to the 256-entry Root Table. |
| `bus` | PCI bus number (0..255). |
| `coherent` | True when VT-d page walks snoop CPU caches. |

**Returns** True if the bus entry is linked to a valid Context Table.

### FindIrUnitForSegmentLocked

```csharp
private static HardwareIommuUnitState* FindIrUnitForSegmentLocked(ushort segment)
```

Finds an active VT-d hardware unit on `segment` with hardware Interrupt Remapping enabled.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |

**Returns** Pointer to the IR-capable unit, or null if none exists on `segment`.

### WriteVtdContextEntryAndFlushLocked

```csharp
private static bool WriteVtdContextEntryAndFlushLocked(
    HardwareIommuUnitState* unit,
    ushort bdf,
    ushort domainId,
    ulong slptRootPhys,
    byte agawCode,
    bool present,
    bool allowRmrrFallback
)
```

Writes a VT-d Context Entry for `bdf` and executes synchronous Context-Cache and IOTLB invalidation under IommuHwLock.

| Parameter | Description |
| --- | --- |
| `unit` | Target VT-d hardware unit state. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier. |
| `domainId` | Non-zero hardware domain identifier when installing, or 0 for global flush. |
| `slptRootPhys` | 4 KB physical root address of the device SLPT. |
| `agawCode` | VT-d AW encoding. |
| `present` | True to install active translation, or false to clear or restore RMRR continuity. |
| `allowRmrrFallback` | True to restore a non-quarantined device's permanent RMRR SLPT when `present` is false. |

**Returns** True once hardware confirmed completion of write-buffer flush and QI invalidation.

### SetVtdGcmdBit

```csharp
private static bool SetVtdGcmdBit(ulong mmio, uint bit, bool enable)
```

Updates a persistent VT-d Global Command bit and waits for the matching Global Status bit.

| Parameter | Description |
| --- | --- |
| `mmio` | Physical base address of the VT-d unit. |
| `bit` | Single persistent GCMD/GSTS bit to set or clear. |
| `enable` | True to set the bit, false to clear it. |

**Returns** True when GSTS matched the requested bit within the bounded hardware timeout.

### PulseVtdOneShotGcmd

```csharp
private static bool PulseVtdOneShotGcmd(ulong mmio, uint oneShotBit)
```

Pulses a one-shot VT-d Global Command trigger (SRTP or SIRTP) and waits for completion in GSTS.

| Parameter | Description |
| --- | --- |
| `mmio` | Physical base address of the VT-d unit. |
| `oneShotBit` | One-shot GCMD bit such as [`IommuHardware.VtdGcmdSrtp`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware) or [`IommuHardware.VtdGcmdSirtp`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware). |

**Returns** True when GSTS acknowledged the pointer latch.

### TriggerVtdWriteBufferFlush

```csharp
private static bool TriggerVtdWriteBufferFlush(ulong mmio)
```

Executes a VT-d Write Buffer Flush when CAP.RWBF is asserted.

| Parameter | Description |
| --- | --- |
| `mmio` | Physical base address of the VT-d unit. |

**Returns** True once GSTS cleared the WBF bit within the bounded hardware timeout.

### EnqueueVtdQiDescriptor

```csharp
private static void EnqueueVtdQiDescriptor(
    HardwareIommuUnitState* unit,
    ulong low,
    ulong high
)
```

Enqueues one 128-bit Queued Invalidation descriptor into `unit`.

| Parameter | Description |
| --- | --- |
| `unit` | Target VT-d hardware unit. |
| `low` | Low 64-bit descriptor word. |
| `high` | High 64-bit descriptor word. |

### CommitAndWaitVtdQi

```csharp
private static bool CommitAndWaitVtdQi(HardwareIommuUnitState* unit)
```

Appends an Invalidation Wait Descriptor, rings IQT, and spins until hardware writes the completion sequence.

| Parameter | Description |
| --- | --- |
| `unit` | Target VT-d hardware unit. |

**Returns** True once hardware confirmed completion of all preceding QI descriptors.

### EnqueueTwoVtdQiDescriptorsAndWait

```csharp
private static bool EnqueueTwoVtdQiDescriptorsAndWait(
    HardwareIommuUnitState* unit,
    ulong desc0Low,
    ulong desc0High
)
```

Enqueues one invalidation descriptor paired with an Invalidation Wait descriptor and spins for completion.

| Parameter | Description |
| --- | --- |
| `unit` | Target VT-d hardware unit. |
| `desc0Low` | Low 64-bit word of the invalidation descriptor. |
| `desc0High` | High 64-bit word of the invalidation descriptor. |

**Returns** True once hardware confirmed completion of the queued invalidation.

### SubmitVtdQiContextAndIotlbWait

```csharp
private static bool SubmitVtdQiContextAndIotlbWait(
    HardwareIommuUnitState* unit,
    bool flushContext,
    ushort domainId,
    ushort bdf
)
```

Submits synchronous VT-d Context-Cache and IOTLB invalidations through Queued Invalidation.

| Parameter | Description |
| --- | --- |
| `unit` | Target VT-d hardware unit. |
| `flushContext` | True to include a Device-Selective or Global Context-Cache invalidation descriptor. |
| `domainId` | Non-zero domain identifier for device/domain-selective invalidation, or 0 for global flush. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier for device-selective context invalidation when `domainId` is non-zero. |

**Returns** True when hardware acknowledged completion.

### SubmitVtdQiIecWait

```csharp
private static bool SubmitVtdQiIecWait(
    HardwareIommuUnitState* unit,
    uint irteIndex
)
```

Submits a synchronous global or index-selective Interrupt Entry Cache invalidation through Queued Invalidation.

| Parameter | Description |
| --- | --- |
| `unit` | Target VT-d hardware unit. |
| `irteIndex` | Zero-based IRTE slot index to invalidate, or 0xFFFFFFFF for global IEC flush. |

**Returns** True when hardware acknowledged completion.

### ClearPendingFaultsForBdfLocked

```csharp
private static void ClearPendingFaultsForBdfLocked(ushort segment, ushort bdf)
```

Removes queued software fault notifications matching `segment` and `bdf` under [`IommuHardware.IommuHwLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-IommuHardware).

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |

### ClearVtdFaultRecordsForBdfLocked

```csharp
private static void ClearVtdFaultRecordsForBdfLocked(
    HardwareIommuUnitState* unit,
    ushort bdf
)
```

Clears residual hardware VT-d fault records and queued software fault notifications for `bdf` during domain teardown.

| Parameter | Description |
| --- | --- |
| `unit` | Target VT-d hardware unit. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier being torn down. |

### ClearAllVtdFaultRecords

```csharp
private static void ClearAllVtdFaultRecords(HardwareIommuUnitState* unit)
```

Clears any pre-existing firmware fault status or fault recording entries before unmasking fault interrupts.

| Parameter | Description |
| --- | --- |
| `unit` | Target VT-d hardware unit. |
