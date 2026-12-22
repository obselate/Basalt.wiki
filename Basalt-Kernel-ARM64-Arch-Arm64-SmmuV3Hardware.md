[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.SmmuV3Hardware`

**Declared access** `internal`

Drives ARM SMMUv3 hardware translation units with 2-level default-deny Stream Tables, first-level VMSAv8-64 Context Descriptors, and Event Queue fault quarantine.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `TotalHardwareFaults` | `ulong` | Cumulative count of hardware SMMUv3 translation faults captured across all units. |
| `ActiveUnitCount` | `uint` | Number of active SMMUv3 hardware units initialized. |
| `PrimaryEventGsiv` | `uint` | Primary Event Queue GIC SPI interrupt identifier, or 0 when inactive. |

[InitializeAfterSmp](#initializeaftersmp) / [SyncDeviceContextAndFlush](#syncdevicecontextandflush) / [FlushIotlbSynchronous](#flushiotlbsynchronous) / [FlushIotlbRangeSynchronous](#flushiotlbrangesynchronous) / [ProgramIrteAndMsix](#programirteandmsix) / [HandleEventIrq](#handleeventirq) / [DrainPendingFaults](#drainpendingfaults)

### InitializeAfterSmp

```csharp
internal static void InitializeAfterSmp()
```

Discovers PCIe endpoints via ACPI MCFG, parses ACPI IORT, initializes GICv3 ITS and SMMUv3 units, and installs default-deny STEs.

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

Updates the SMMUv3 Stream Table Entry and Context Descriptor for `bdf` and flushes STE/TLB synchronously.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning SMMUv3 unit index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `domainId` | Non-zero hardware ASID/domain identifier. |
| `slptRootPhys` | 4 KB physical root address of the first-level VMSAv8-64 table, or 0 when clearing. |
| `agawCode` | Unused on ARM64 (4-level 48-bit table always active). |
| `present` | True to install the active domain translation, or false to revert to RMRR or default-deny. |

**Returns** True once SMMUv3 CMD_SYNC completed.

### FlushIotlbSynchronous

```csharp
internal static bool FlushIotlbSynchronous(byte unitIndex, ushort domainId)
```

Executes a synchronous SMMUv3 ASID TLB invalidation for `domainId`.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning SMMUv3 unit index. |
| `domainId` | Non-zero ASID/domain identifier. |

**Returns** True once CMD_SYNC completed.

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

Executes a page-selective or ASID-selective SMMUv3 TLB invalidation.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning SMMUv3 unit index. |
| `domainId` | Non-zero ASID/domain identifier. |
| `iova` | 4 KB-aligned starting IOVA. |
| `pageCount` | Number of contiguous 4 KB pages affected. |
| `wasPresent` | True when unmapping or replacing existing pages. |

**Returns** True once CMD_SYNC completed or no flush was required.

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

Programs a GICv3 ITS LPI mapping and PCIe MSI-X table entry for `bdf`.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning SMMUv3 unit index. |
| `irteIndex` | Zero-based interrupt slot index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `cpuVector` | Target Basalt device vector byte. |
| `msixEntryPhys` | Physical address of the 16-byte PCIe MSI-X table entry. |
| `enable` | True to bind and unmask, or false to mask and discard. |

**Returns** True once ITS synchronization completed.

### HandleEventIrq

```csharp
internal static void HandleEventIrq()
```

Services an SMMUv3 Event Queue SPI inside interrupt context by immediately reverting the faulting STE to abort and queuing the fault record.

### DrainPendingFaults

```csharp
internal static void DrainPendingFaults()
```

Drains queued SMMUv3 faults outside interrupt context, quarantining the owning task and delivering structured FaultRecords.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxUnits` | `int` | Maximum number of SMMUv3 units supported concurrently. |
| `MaxPendingFaults` | `int` | Maximum number of queued asynchronous SMMUv3 faults buffered between ISR and scheduler drain. |
| `RegIdr0` | `ulong` | SMMUv3 register offset for IDR0. |
| `RegIdr5` | `ulong` | SMMUv3 register offset for IDR5. |
| `RegCr0` | `ulong` | SMMUv3 register offset for CR0. |
| `RegCr0Ack` | `ulong` | SMMUv3 register offset for CR0ACK. |
| `RegCr1` | `ulong` | SMMUv3 register offset for CR1. |
| `RegCr2` | `ulong` | SMMUv3 register offset for CR2. |
| `RegIrqCtrl` | `ulong` | SMMUv3 register offset for IRQ_CTRL. |
| `RegIrqCtrlAck` | `ulong` | SMMUv3 register offset for IRQ_CTRLACK. |
| `RegGerror` | `ulong` | SMMUv3 register offset for GERROR. |
| `RegGerrorN` | `ulong` | SMMUv3 register offset for GERRORN. |
| `RegStrtabBase` | `ulong` | SMMUv3 register offset for STRTAB_BASE. |
| `RegStrtabBaseCfg` | `ulong` | SMMUv3 register offset for STRTAB_BASE_CFG. |
| `RegCmdqBase` | `ulong` | SMMUv3 register offset for CMDQ_BASE. |
| `RegCmdqProd` | `ulong` | SMMUv3 register offset for CMDQ_PROD. |
| `RegCmdqCons` | `ulong` | SMMUv3 register offset for CMDQ_CONS. |
| `RegEvtqBase` | `ulong` | SMMUv3 register offset for EVENTQ_BASE. |
| `RegEvtqProd` | `ulong` | SMMUv3 Page-1 register offset for EVENTQ_PROD. |
| `RegEvtqCons` | `ulong` | SMMUv3 Page-1 register offset for EVENTQ_CONS. |
| `_hwLock` | `TicketSpinLock` | Spinlock serializing SMMUv3 CMDQ and STE mutations. |
| `_units` | `SmmuV3UnitStorage` | Static storage for active SMMUv3 unit descriptors. |
| `_pendingFaults` | `PendingSmmuFaultStorage` | Static ring buffer holding faults captured in ISR context. |
| `_pendingHead` | `uint` | Ring read cursor for [`SmmuV3Hardware._pendingFaults`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SmmuV3Hardware). |
| `_pendingTail` | `uint` | Ring write cursor for [`SmmuV3Hardware._pendingFaults`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SmmuV3Hardware). |

[GetUnit](#getunit) / [GetPendingFault](#getpendingfault) / [InitializeSmmuV3Units](#initializesmmuv3units) / [EnsureL2StreamTableAllocated](#ensurel2streamtableallocated) / [TryGetStePtr](#trygetsteptr) / [InstallSteUnlocked](#installsteunlocked) / [InvalidateSteAndTlbUnlocked](#invalidatesteandtlbunlocked) / [SubmitCommandUnlocked](#submitcommandunlocked) / [SubmitSyncUnlocked](#submitsyncunlocked) / [WriteCr0AndWait](#writecr0andwait) / [MapMmioRange](#mapmmiorange)

### GetUnit

```csharp
private static SmmuV3UnitState* GetUnit(uint index)
```

Returns a pointer to the SMMUv3 unit descriptor at `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based unit index. |

**Returns** Pointer to [`SmmuV3UnitState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SmmuV3UnitState).

### GetPendingFault

```csharp
private static PendingSmmuFault* GetPendingFault(uint index)
```

Returns a pointer to pending fault slot `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based slot index (0..63). |

**Returns** Pointer to [`PendingSmmuFault`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-PendingSmmuFault).

### InitializeSmmuV3Units

```csharp
private static bool InitializeSmmuV3Units()
```

Initializes all ACPI IORT SMMUv3 units with 2-level default-deny Stream Tables and GITS_TRANSLATER RMRRs.

**Returns** True when at least one SMMUv3 hardware unit entered active translation mode.

### EnsureL2StreamTableAllocated

```csharp
private static bool EnsureL2StreamTableAllocated(
    SmmuV3UnitState* state,
    uint streamId
)
```

Allocates a permanent 16 KB (256-STE) L2 Stream Table for the bus containing `streamId` if absent.

| Parameter | Description |
| --- | --- |
| `state` | Target SMMUv3 unit state. |
| `streamId` | 16-bit StreamID. |

**Returns** True when the L2 Stream Table exists.

### TryGetStePtr

```csharp
private static ulong* TryGetStePtr(SmmuV3UnitState* state, uint streamId)
```

Resolves the 64-byte L2 Stream Table Entry pointer for `streamId`.

| Parameter | Description |
| --- | --- |
| `state` | Owning SMMUv3 unit state. |
| `streamId` | 16-bit StreamID. |

**Returns** Pointer to the 8-qword STE, or null when the L1 bus descriptor is unpopulated.

### InstallSteUnlocked

```csharp
private static void InstallSteUnlocked(
    SmmuV3UnitState* state,
    uint streamId,
    uint cdSlot,
    ushort domainId,
    ulong slptRootPhys,
    bool present
)
```

Writes the 64-byte Context Descriptor and 64-byte Stream Table Entry for `streamId` while holding [`SmmuV3Hardware._hwLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SmmuV3Hardware).

| Parameter | Description |
| --- | --- |
| `state` | Owning SMMUv3 unit state. |
| `streamId` | 16-bit StreamID. |
| `cdSlot` | Zero-based slot index (0..63) inside [`SmmuV3UnitState.CdPoolPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SmmuV3UnitState). |
| `domainId` | Non-zero ASID/domain identifier. |
| `slptRootPhys` | 4 KB physical root address of the VMSAv8-64 first-level table. |
| `present` | True to enable translation via CD, or false to install default-deny Abort STE. |

### InvalidateSteAndTlbUnlocked

```csharp
private static bool InvalidateSteAndTlbUnlocked(
    SmmuV3UnitState* state,
    uint streamId,
    ushort domainId
)
```

Invalidates STE, CD, and ASID TLB entries on `state` and waits for CMD_SYNC.

| Parameter | Description |
| --- | --- |
| `state` | Target SMMUv3 unit. |
| `streamId` | Target StreamID. |
| `domainId` | Target ASID/domain identifier. |

**Returns** True once hardware consumed CMD_SYNC.

### SubmitCommandUnlocked

```csharp
private static void SubmitCommandUnlocked(
    SmmuV3UnitState* state,
    ulong dw0,
    ulong dw1
)
```

Appends one 16-byte command to `state` CMDQ and advances SMMU_CMDQ_PROD.

| Parameter | Description |
| --- | --- |
| `state` | Target SMMUv3 unit. |
| `dw0` | Command lower 64 bits. |
| `dw1` | Command upper 64 bits. |

### SubmitSyncUnlocked

```csharp
private static bool SubmitSyncUnlocked(SmmuV3UnitState* state)
```

Appends CMD_SYNC and polls SMMU_CMDQ_CONS until caught up with SMMU_CMDQ_PROD.

| Parameter | Description |
| --- | --- |
| `state` | Target SMMUv3 unit. |

**Returns** True when hardware confirmed command completion.

### WriteCr0AndWait

```csharp
private static bool WriteCr0AndWait(ulong mmioBase, uint cr0Val)
```

Writes `cr0Val` to SMMU_CR0 and waits for SMMU_CR0ACK to match.

| Parameter | Description |
| --- | --- |
| `mmioBase` | Physical MMIO base address of the SMMUv3 unit. |
| `cr0Val` | Target CR0 value. |

**Returns** True when hardware acknowledged CR0.

### MapMmioRange

```csharp
private static void MapMmioRange(ulong basePhys, ulong byteLength)
```

Maps an MMIO physical range of `byteLength` bytes as Device-nGnRnE.

| Parameter | Description |
| --- | --- |
| `basePhys` | 4 KB-aligned physical base address. |
| `byteLength` | Byte span to map. |
