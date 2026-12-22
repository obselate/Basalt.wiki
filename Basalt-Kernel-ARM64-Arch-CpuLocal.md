[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.CpuLocal`

**Declared access** `internal`

Manages per-processor TPIDR_EL1 local state and 16 KB kernel stacks dynamically scaled up to 1,024 ARM64 CPUs.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxCpus` | `int` | Maximum number of logical processors supported across dynamic per-CPU allocations. |
| `IsInitialized` | `bool` | True once BSP TPIDR_EL1 local state has been initialized. |
| `OnlineCpuCount` | `uint` | Count of online logical processors. |
| `CapacityCpuCount` | `uint` | Allocated per-CPU slot capacity (1 during early BSP boot, expanded to discovered CPU count for SMP). |
| `AllocatedFrameCount` | `ulong` | Total count of 4 KB physical frames allocated for per-CPU metadata and kernel stacks. |
| `AllocatedStackFrameCount` | `uint` | Total count of tracked 4 KB per-CPU physical frames recorded for double-entry auditing. |

[EnsureCapacityForCpus](#ensurecapacityforcpus) / [GetAllocatedStackFramePhys](#getallocatedstackframephys) / [GetCpuSlot](#getcpuslot) / [Current](#current) / [AllocateHigherHalfBootStack](#allocatehigherhalfbootstack) / [InitializeBsp](#initializebsp) / [PrepareApStacksAndSlot](#prepareapstacksandslot) / [ActivateAp](#activateap)

### EnsureCapacityForCpus

```csharp
internal static bool EnsureCapacityForCpus(uint totalCpuCount)
```

Allocates dynamic per-CPU metadata arrays sized proportionally to `totalCpuCount`.

| Parameter | Description |
| --- | --- |
| `totalCpuCount` | Total logical processors discovered in ACPI MADT (1..1024). |

**Returns** True when dynamic per-CPU capacity is ready.

### GetAllocatedStackFramePhys

```csharp
internal static ulong GetAllocatedStackFramePhys(uint index)
```

Returns the physical address of tracked per-CPU frame `index` for `KernelAudit`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based index below [`CpuLocal.AllocatedStackFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocal). |

**Returns** 4 KB-aligned physical address, or 0 if out of range.

### GetCpuSlot

```csharp
internal static CpuLocalData* GetCpuSlot(uint cpuId)
```

Returns a pointer to the [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) slot for zero-based `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** Pointer to [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData), or null if out of range.

### Current

```csharp
internal static CpuLocalData* Current()
```

Returns the current processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) pointer read from TPIDR_EL1.

**Returns** Pointer to the active CPU's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData).

### AllocateHigherHalfBootStack

```csharp
internal static ulong AllocateHigherHalfBootStack()
```

Allocates the permanent 16 KB higher-half boot stack for BSP transition.

**Returns** 16-byte-aligned higher-half stack top address.

### InitializeBsp

```csharp
internal static void InitializeBsp()
```

Initializes BSP [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData), installs TPIDR_EL1, and records CPU 0 online.

### PrepareApStacksAndSlot

```csharp
internal static void PrepareApStacksAndSlot(
    uint cpuId,
    ulong mpidrAffinity,
    out ulong apBootSchedStackTop
)
```

Allocates per-CPU stacks and populates [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) for secondary processor `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier (1..CapacityCpuCount-1). |
| `mpidrAffinity` | Canonical 64-bit MPIDR affinity from ACPI MADT. |
| `apBootSchedStackTop` | Receives the 16-byte-aligned higher-half scheduler stack top for this AP. |

### ActivateAp

```csharp
internal static void ActivateAp(uint cpuId)
```

Activates TPIDR_EL1 on secondary processor `cpuId` after higher-half entry.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `StackFrames16KB` | `uint` | Number of contiguous 4 KB frames allocated for each 16 KB per-CPU kernel stack. |
| `StackBytes16KB` | `ulong` | Byte size of each 16 KB per-CPU kernel stack. |
| `_bspSlotStorage` | `BspCpuAlignedStorage` | Static 64-byte-aligned BSP [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) storage. |
| `_bspStackFrames` | `BspStackFramesStorage` | Early BSP frame ledger used before dynamic SMP metadata allocation. |
| `_dynamicCpuSlots` | `CpuLocalData*` | Dynamic array of [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) slots for secondary CPUs (indices 1..CapacityCpuCount-1). |
| `_dynamicFrameLedger` | `ulong*` | Dynamic array of tracked 4 KB frame physical addresses for all per-CPU allocations. |
| `_dynamicFrameLedgerCapacity` | `uint` | Maximum number of entries in [`CpuLocal._dynamicFrameLedger`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocal). |

### GetBspSlotPtr

```csharp
private static CpuLocalData* GetBspSlotPtr()
```

Returns the 64-byte-aligned pointer to BSP [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData).

**Returns** Aligned pointer to CPU 0 [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData).

### RecordOwnedFrame

```csharp
private static void RecordOwnedFrame(ulong phys)
```

Records one owned 4 KB per-CPU physical frame in the audit ledger.

| Parameter | Description |
| --- | --- |
| `phys` | 4 KB-aligned physical address of the allocated frame. |

### AllocateKernelStack16KB

```csharp
private static ulong AllocateKernelStack16KB()
```

Allocates a 16 KB higher-half kernel stack and records its 4 physical frames.

**Returns** 16-byte-aligned higher-half stack top address.
