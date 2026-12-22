[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.AmdViHardware`

**Declared access** `internal`

Implements AMD-Vi (IVRS) hardware MMIO initialization, default-deny DTEs, Command Buffer invalidation, per-BDF IRTEs, and Event Log fault handling.

## Internal members

[InitializeUnits](#initializeunits) / [WriteDteAndFlushLocked](#writedteandflushlocked) / [FlushIotlbRangeLocked](#flushiotlbrangelocked) / [ProgramIrteAndMsixLocked](#programirteandmsixlocked) / [DrainEventLogFaultsLocked](#draineventlogfaultslocked)

### InitializeUnits

```csharp
internal static bool InitializeUnits()
```

Initializes all discovered AMD-Vi IVHD hardware units with default-deny DTEs, Command Buffer, Event Log MSI, and per-device IRTE tables.

**Returns** True when at least one AMD-Vi unit activated DMA Translation and Interrupt Remapping cleanly.

### WriteDteAndFlushLocked

```csharp
internal static bool WriteDteAndFlushLocked(
    HardwareIommuUnitState* unit,
    ushort bdf,
    ushort domainId,
    ulong slptRootPhys,
    bool present,
    bool allowRmrrFallback
)
```

Updates the AMD-Vi DTE for `bdf` and executes synchronous DTE and IOTLB invalidation under IommuHwLock.

| Parameter | Description |
| --- | --- |
| `unit` | Target AMD-Vi unit state. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `domainId` | Non-zero hardware domain identifier (1..32), or 0 when clearing. |
| `slptRootPhys` | 4 KB physical address of the AMD-Vi 4-level host page table root, or 0 when clearing. |
| `present` | True to enable DMA translation for `slptRootPhys`, false to revert to default-deny or IVMD unity fallback. |
| `allowRmrrFallback` | True to restore a non-quarantined device's permanent IVMD unity SLPT when `present` is false. |

**Returns** True once COMPLETION_WAIT confirmed hardware completion.

### FlushIotlbRangeLocked

```csharp
internal static bool FlushIotlbRangeLocked(
    HardwareIommuUnitState* unit,
    ushort domainId,
    ulong iova,
    uint pageCount
)
```

Executes a synchronous AMD-Vi page-selective or domain-selective IOTLB flush under IommuHwLock.

| Parameter | Description |
| --- | --- |
| `unit` | Target AMD-Vi unit state. |
| `domainId` | Non-zero domain identifier. |
| `iova` | 4 KB-aligned starting IOVA when invalidating a single page. |
| `pageCount` | Contiguous 4 KB page count (1 uses single-page flush, otherwise full-domain flush). |

**Returns** True once COMPLETION_WAIT confirmed hardware completion.

### ProgramIrteAndMsixLocked

```csharp
internal static bool ProgramIrteAndMsixLocked(
    HardwareIommuUnitState* unit,
    uint irteIndex,
    ushort bdf,
    byte cpuVector,
    ulong msixEntryPhys,
    bool enable
)
```

Programs a per-BDF AMD-Vi IRTE entry, flushes the interrupt table synchronously, and updates PCIe MSI-X or MSI.

| Parameter | Description |
| --- | --- |
| `unit` | Target AMD-Vi unit state. |
| `irteIndex` | Zero-based IRTE slot index (0..63 per device). |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `cpuVector` | Target CPU IDT interrupt vector. |
| `msixEntryPhys` | Physical address of the 16-byte MSI-X table entry, or ECAM MSI marker with bit 0 set. |
| `enable` | True to enable remapped delivery, false to mask and clear the IRTE. |

**Returns** True once COMPLETION_WAIT confirmed hardware completion.

### DrainEventLogFaultsLocked

```csharp
internal static void DrainEventLogFaultsLocked(HardwareIommuUnitState* unit)
```

Drains AMD-Vi Event Log DMA faults in the 0xE3 ISR, quarantining faulting BDFs and queuing scheduler teardown.

| Parameter | Description |
| --- | --- |
| `unit` | Target AMD-Vi unit state. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `RegDevTabBase` | `uint` | AMD-Vi Device Table Base Address Register MMIO offset. |
| `RegCmdBufBase` | `uint` | AMD-Vi Command Buffer Base Address Register MMIO offset. |
| `RegEvtLogBase` | `uint` | AMD-Vi Event Log Base Address Register MMIO offset. |
| `RegControl` | `uint` | AMD-Vi Control Register MMIO offset. |
| `RegExtFeatures` | `uint` | AMD-Vi Extended Feature Register MMIO offset. |
| `RegCmdBufHead` | `uint` | AMD-Vi Command Buffer Head Pointer Register MMIO offset. |
| `RegCmdBufTail` | `uint` | AMD-Vi Command Buffer Tail Pointer Register MMIO offset. |
| `RegEvtLogHead` | `uint` | AMD-Vi Event Log Head Pointer Register MMIO offset. |
| `RegEvtLogTail` | `uint` | AMD-Vi Event Log Tail Pointer Register MMIO offset. |
| `RegStatus` | `uint` | AMD-Vi Status Register MMIO offset. |
| `CtrlIommuEn` | `ulong` | AMD-Vi Control Register IOMMU Enable bit (bit 0). |
| `CtrlEventLogEn` | `ulong` | AMD-Vi Control Register Event Log Enable bit (bit 2). |
| `CtrlEventIntEn` | `ulong` | AMD-Vi Control Register Event Log Interrupt Enable bit (bit 3). |
| `CtrlCmdBufEn` | `ulong` | AMD-Vi Control Register Command Buffer Enable bit (bit 12). |
| `CtrlGaEn` | `ulong` | AMD-Vi Control Register Guest APIC 128-bit IRTE Enable bit (bit 17). |
| `CtrlXtEn` | `ulong` | AMD-Vi Control Register x2APIC Extended Interrupt Mode Enable bit (bit 50). |
| `EfrXtSup` | `ulong` | AMD-Vi Extended Feature Register x2APIC Support bit (bit 2). |
| `EfrIaSup` | `ulong` | AMD-Vi Extended Feature Register Invalidate All Command Support bit (bit 6). |
| `EfrGaSup` | `ulong` | AMD-Vi Extended Feature Register Guest APIC 128-bit IRTE Support bit (bit 7). |
| `CmdCompletionWait` | `ulong` | AMD-Vi Command opcode for COMPLETION_WAIT (0x1). |
| `CmdInvalDevTab` | `ulong` | AMD-Vi Command opcode for INVALIDATE_DEVTAB_ENTRY (0x2). |
| `CmdInvalIommuPages` | `ulong` | AMD-Vi Command opcode for INVALIDATE_IOMMU_PAGES (0x3). |
| `CmdInvalIntTable` | `ulong` | AMD-Vi Command opcode for INVALIDATE_INTERRUPT_TABLE (0x5). |
| `CmdInvalIommuAll` | `ulong` | AMD-Vi Command opcode for INVALIDATE_IOMMU_ALL (0x8). |
| `DteIntCtlRemap` | `ulong` | AMD-Vi DTE Interrupt Control field value 10b enabling Interrupt Remapping via IntTabRootPtr. |
| `DteIntTabLen64` | `ulong` | AMD-Vi DTE IntTabLen encoding 6 for 64 interrupt remapping table entries per device. |
| `DteIntTabAddrMask` | `ulong` | AMD-Vi DTE 64-byte aligned Interrupt Table Root Pointer mask (bits \[51:6\]). |
| `DefaultDenyDomainId` | `ulong` | Reserved AMD-Vi domain identifier assigned to default-deny DTEs so it never aliases active device domain IDs. |
| `FullDomainInvalAddr` | `ulong` | AMD-Vi INVALIDATE_IOMMU_PAGES full-domain address operand (S=1, PDE=1, all pages). |

### GetDtePtr

```csharp
private static ulong* GetDtePtr(HardwareIommuUnitState* unit, ushort bdf)
```

Resolves the 32-byte DTE pointer for `bdf` in `unit`.

| Parameter | Description |
| --- | --- |
| `unit` | Target AMD-Vi unit state. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier. |

**Returns** Pointer to the 4-qword DTE entry.

### EnqueueCommand

```csharp
private static void EnqueueCommand(
    HardwareIommuUnitState* unit,
    ulong low,
    ulong high
)
```

Appends one 128-bit command descriptor into the AMD-Vi Command Buffer ring.

| Parameter | Description |
| --- | --- |
| `unit` | Target AMD-Vi unit state. |
| `low` | Low 64-bit command word (dwords 0..1). |
| `high` | High 64-bit command word (dwords 2..3). |

### CommitAndWait

```csharp
private static bool CommitAndWait(HardwareIommuUnitState* unit)
```

Appends a COMPLETION_WAIT store descriptor, rings CmdBufTail, and spins until hardware writes the sequence number.

| Parameter | Description |
| --- | --- |
| `unit` | Target AMD-Vi unit state. |

**Returns** True once hardware confirmed completion of all preceding AMD-Vi commands.
