[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.CpuLocal`

**Declared access** `internal`

Manages per-processor GS-based local state, per-core GDT/TSS instances, SYSCALL MSRs, and kernel stacks dynamically scaled up to 1,024 CPUs.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxCpus` | `int` | Maximum number of logical processors supported across dynamic per-CPU allocations. |
| `MsrFsBase` | `uint` | MSR address for IA32_FS_BASE. |
| `MsrKernelGsBase` | `uint` | MSR address for IA32_KERNEL_GS_BASE. |
| `IsInitialized` | `bool` | Indicates whether the BSP [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) and GS base are active. |
| `OnlineCpuCount` | `uint` | Count of logical processors initialized and online. |
| `CapacityCpuCount` | `uint` | Allocated logical processor capacity across BSP slot 0 and dynamic AP slots. |
| `AllocatedFrameCount` | `ulong` | Exact total count of 4 KB physical frames allocated for boot and per-CPU kernel stacks. |
| `AllocatedStackFrameCount` | `uint` | Number of recorded physical stack frame addresses tracked for [`KernelAudit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Audit-KernelAudit). |
| `BspMetaPhys` | `ulong` | Dedicated 4 KB physical frame holding BSP [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData), [`GdtStorage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-GdtStorage), and [`Tss64`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-Tss64) isolated from kernel .bss globals. |
| `ApCpusPhys` | `ulong` | Physical base address of the permanently carved AP [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) array (slots 1..N-1). |
| `ApCpusBytes` | `ulong` | Byte length of the carved AP [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) array. |
| `ApGdtsPhys` | `ulong` | Physical base address of the permanently carved AP [`GdtStorage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-GdtStorage) array (slots 1..N-1). |
| `ApGdtsBytes` | `ulong` | Byte length of the carved AP [`GdtStorage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-GdtStorage) array. |
| `ApTssesPhys` | `ulong` | Physical base address of the permanently carved AP [`Tss64`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-Tss64) array (slots 1..N-1). |
| `ApTssesBytes` | `ulong` | Byte length of the carved AP [`Tss64`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-Tss64) array. |

[RecordOwnedCoreFrame](#recordownedcoreframe) / [EnsureCapacityForCpus](#ensurecapacityforcpus) / [GetAllocatedStackFramePhys](#getallocatedstackframephys) / [GetCpuSlot](#getcpuslot) / [Current](#current) / [AllocateHigherHalfBootStack](#allocatehigherhalfbootstack) / [InitializeBsp](#initializebsp) / [PrepareApStacksAndSlot](#prepareapstacksandslot) / [ActivateAp](#activateap)

### RecordOwnedCoreFrame

```csharp
internal static void RecordOwnedCoreFrame(ulong phys)
```

Records one dedicated 4 KB core infrastructure frame (such as IDT or BSP metadata) for [`KernelAudit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Audit-KernelAudit).

| Parameter | Description |
| --- | --- |
| `phys` | 4 KB-aligned physical address of the allocated frame. |

### EnsureCapacityForCpus

```csharp
internal static bool EnsureCapacityForCpus(uint totalCpuCount)
```

Permanently carves dynamic AP per-CPU tables sized exactly to `totalCpuCount` discovered processors.

| Parameter | Description |
| --- | --- |
| `totalCpuCount` | Total discovered logical processor count (1 to [`CpuLocal.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocal)). |

**Returns** True when storage for all processors is ready.

### GetAllocatedStackFramePhys

```csharp
internal static ulong GetAllocatedStackFramePhys(uint index)
```

Returns the physical address of recorded per-CPU kernel stack frame `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based index below [`CpuLocal.AllocatedStackFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocal). |

**Returns** 4 KB-aligned physical address, or 0 if out of range.

### GetCpuSlot

```csharp
internal static CpuLocalData* GetCpuSlot(uint cpuId)
```

Returns a pointer to the 64-byte-aligned [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) slot for `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** Pointer to the requested per-CPU data block, or null if out of range.

### Current

```csharp
internal static CpuLocalData* Current()
```

Returns the current processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) directly from gs:\[0\].

**Returns** Higher-half pointer to the executing processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData).

### AllocateHigherHalfBootStack

```csharp
internal static ulong AllocateHigherHalfBootStack()
```

Allocates a 16 KB physically contiguous stack in the higher half for the permanent BSP boot pivot.

**Returns** 16-byte-aligned top virtual address of the new higher-half boot stack.

### InitializeBsp

```csharp
internal static void InitializeBsp()
```

Initializes the Bootstrap Processor per-CPU GDT, TSS, IST/RSP0/SYSCALL stacks, GS base, and SYSCALL MSRs.

### PrepareApStacksAndSlot

```csharp
internal static void PrepareApStacksAndSlot(
    uint cpuId,
    uint apicId,
    out ulong apBootSchedStackTop
)
```

Pre-allocates five 16 KB kernel stacks on the BSP and initializes the [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) slot for an AP.

| Parameter | Description |
| --- | --- |
| `cpuId` | Logical processor index (1 to [`CpuLocal.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocal) - 1). |
| `apicId` | Hardware Local APIC identifier discovered in MADT. |
| `apBootSchedStackTop` | Receives the higher-half 16 KB scheduler/boot stack top for the AP. |

### ActivateAp

```csharp
internal static void ActivateAp(uint cpuId)
```

Loads per-core GDT, TSS, GS_BASE, KERNEL_GS_BASE, and SYSCALL MSRs on an Application Processor.

| Parameter | Description |
| --- | --- |
| `cpuId` | Logical processor index assigned to this AP. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `StackFrames16KB` | `uint` | Number of contiguous 4 KB frames allocated for each 16 KB per-CPU kernel stack. |
| `StackBytes16KB` | `ulong` | Byte size of each 16 KB per-CPU kernel stack. |
| `MsrStar` | `uint` | MSR address for IA32_STAR. |
| `MsrLstar` | `uint` | MSR address for IA32_LSTAR. |
| `MsrSfmask` | `uint` | MSR address for IA32_FMASK (SFMASK). |
| `MsrGsBase` | `uint` | MSR address for IA32_GS_BASE. |
| `_bspStackFrames` | `BspStackFramesStorage` | Early BSP stack-frame ledger holding up to 24 physical 4 KB frame addresses. |
| `_stackLedgerPhys` | `ulong` | Physical base address of the permanently carved full stack-frame ledger once SMP expands past 1 CPU. |
| `_stackLedgerCapacity` | `uint` | Maximum number of physical stack-frame entries stored in [`CpuLocal._stackLedgerPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocal). |

[RecordStackFrames](#recordstackframes) / [GetGdtSlot](#getgdtslot) / [GetTssSlot](#gettssslot) / [AllocateCoreStack16KB](#allocatecorestack16kb) / [ReadInitialApicId](#readinitialapicid) / [LoadGsAndSyscallMsrs](#loadgsandsyscallmsrs) / [AllocateIstStack16KB](#allocateiststack16kb)

### RecordStackFrames

```csharp
private static void RecordStackFrames(ulong physBase, uint frameCount)
```

Records contiguous 4 KB stack frame physical addresses into the active audit ledger.

| Parameter | Description |
| --- | --- |
| `physBase` | Base physical address of the allocated stack. |
| `frameCount` | Number of contiguous 4 KB frames allocated. |

### GetGdtSlot

```csharp
private static GdtStorage* GetGdtSlot(uint cpuId)
```

Returns a pointer to the [`GdtStorage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-GdtStorage) slot for `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** Pointer to the requested per-CPU GDT storage, or null if out of range.

### GetTssSlot

```csharp
private static Tss64* GetTssSlot(uint cpuId)
```

Returns a pointer to the [`Tss64`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-Tss64) slot for `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** Pointer to the requested per-CPU TSS storage, or null if out of range.

### AllocateCoreStack16KB

```csharp
private static ulong AllocateCoreStack16KB()
```

Allocates a 16 KB physically contiguous kernel stack and returns its aligned higher-half top address.

**Returns** 16-byte-aligned higher-half stack top address.

### ReadInitialApicId

```csharp
private static uint ReadInitialApicId()
```

Reads the initial hardware Local APIC ID using CPUID leaf 0x0B EDX when supported or leaf 1 EBX\[31:24\].

**Returns** Initial APIC identifier for this processor.

### LoadGsAndSyscallMsrs

```csharp
private static void LoadGsAndSyscallMsrs(CpuLocalData* cpu)
```

Programs GS_BASE, KERNEL_GS_BASE, and SYSCALL MSRs on the executing processor for `cpu`.

| Parameter | Description |
| --- | --- |
| `cpu` | Pointer to this processor's higher-half [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) block. |

### AllocateIstStack16KB

```csharp
private static ulong AllocateIstStack16KB(CpuLocalData* cpu)
```

Allocates a 16 KB physically contiguous IST stack reserving the top 16 bytes for the owning [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) pointer.

| Parameter | Description |
| --- | --- |
| `cpu` | Owning processor's higher-half [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) pointer stored at the IST stack top. |

**Returns** 16-byte-aligned higher-half IST stack top address where `*(ulong*)istTop == (ulong)cpu`.
