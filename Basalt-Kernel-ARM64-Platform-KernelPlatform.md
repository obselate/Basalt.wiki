[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Platform.KernelPlatform`

**Declared access** `internal`

Provides Ring-0 hardware hooks used by pure kernel subsystems that also compile into host tests.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `TlbShootdownCount` | `ulong` | Cumulative count of TLB shootdown operations issued across tasks. |
| `RebootOnHalt` | `bool` | True when bare-metal halt or panic paths should issue a hardware reset after displaying status. |
| `MaxRangeShootdownPages` | `uint` | Maximum number of contiguous 4 KB pages invalidated individually before escalating to a full non-global TLB flush. |

[PhysToVirt](#phystovirt) / [InvalidatePage](#invalidatepage) / [ZeroPage4K](#zeropage4k) / [IsActiveCr3](#isactivecr3) / [FlushTlbGlobal](#flushtlbglobal) / [CanPreserveLocalContextTagAfterRangeShootdown](#canpreservelocalcontexttagafterrangeshootdown) / [ShootdownTlb](#shootdowntlb) / [GetOnlineCpuCount](#getonlinecpucount) / [SaveAndDisableIrqs](#saveanddisableirqs) / [RestoreIrqs](#restoreirqs) / [AtomicFetchAddU32](#atomicfetchaddu32) / [AtomicCompareExchangeU32](#atomiccompareexchangeu32) / [AtomicLoadAcquireU32](#atomicloadacquireu32) / [AtomicStoreReleaseU32](#atomicstorereleaseu32) / [AtomicLoadAcquireU64](#atomicloadacquireu64) / [AtomicStoreReleaseU64](#atomicstorereleaseu64) / [PollIpiWhileSpinning](#pollipiwhilespinning) / [AtomicOrU64](#atomicoru64) / [AtomicAndU64](#atomicandu64) / [AtomicReadFencedU64](#atomicreadfencedu64) / [SpinPause](#spinpause) / [TrailingZeroCount64](#trailingzerocount64) / [GetCurrentCpuId](#getcurrentcpuid) / [GetHeldLockRankMask](#getheldlockrankmask) / [SetHeldLockRankMask](#setheldlockrankmask) / [GetCpuLocalFrameCount](#getcpulocalframecount) / [GetCpuLocalStackFrameCount](#getcpulocalstackframecount) / [GetCpuLocalStackFramePhys](#getcpulocalstackframephys) / [ReadMmioU8](#readmmiou8) / [ReadMmioU16](#readmmiou16) / [ReadMmioU32](#readmmiou32) / [ReadMmioU64](#readmmiou64) / [WriteMmioU8](#writemmiou8) / [WriteMmioU16](#writemmiou16) / [WriteMmioU32](#writemmiou32) / [WriteMmioU64](#writemmiou64) / [FlushCacheLineIfNeeded](#flushcachelineifneeded) / [IommuSyncDomain](#iommusyncdomain) / [IommuSyncIotlb](#iommusynciotlb) / [IommuSyncIotlbRange](#iommusynciotlbrange) / [IommuProgramIrteAndMsix](#iommuprogramirteandmsix) / [DelayMilliseconds](#delaymilliseconds) / [HardwareReset](#hardwarereset) / [HaltOrQemuExit](#haltorqemuexit) / [Panic](#panic)

### PhysToVirt

```csharp
internal static ulong PhysToVirt(ulong phys)
```

Translates a physical address to its active kernel virtual address.

| Parameter | Description |
| --- | --- |
| `phys` | The physical byte address. |

**Returns** The direct-mapped higher-half virtual address when paging is active, or `phys` during early identity boot.

### InvalidatePage

```csharp
internal static void InvalidatePage(ulong vaddr)
```

Invalidates a single virtual page translation from the local CPU TLB.

| Parameter | Description |
| --- | --- |
| `vaddr` | The page-aligned virtual address to invalidate. |

### ZeroPage4K

```csharp
internal static void ZeroPage4K(ulong virtAddr)
```

Zero-fills a 4 KB page at virtual address `virtAddr` using REP STOSQ.

| Parameter | Description |
| --- | --- |
| `virtAddr` | Virtual address of the 4 KB page to clear. |

### IsActiveCr3

```csharp
internal static bool IsActiveCr3(ulong pml4Phys)
```

Reports whether `pml4Phys` is currently active in CR3 on this processor.

| Parameter | Description |
| --- | --- |
| `pml4Phys` | Physical address of a task or kernel PML4. |

**Returns** True when local TLB invalidations apply to `pml4Phys`.

### FlushTlbGlobal

```csharp
internal static void FlushTlbGlobal()
```

Flushes non-global TLB translations on the current processor and invalidates cached context tags.

### CanPreserveLocalContextTagAfterRangeShootdown

```csharp
internal static bool CanPreserveLocalContextTagAfterRangeShootdown()
```

Reports whether a synchronous local range shootdown leaves the executing CPU's cached context tag coherent.

**Returns** True when local context-tag preservation after a range shootdown is architecturally exact.

### ShootdownTlb

```csharp
internal static void ShootdownTlb(
    CpuMask* activeCpuMask,
    ulong vaddr,
    bool fullFlush,
    uint pageCount
)
```

Issues a synchronous TLB invalidation across the local core and all remote cores in `activeCpuMask`.

| Parameter | Description |
| --- | --- |
| `activeCpuMask` | Multi-word bitmask of logical CPUs currently holding this task's CR3. |
| `vaddr` | Starting virtual address invalidated when `fullFlush` is false. |
| `fullFlush` | True to flush all non-global TLB entries for the target address space. |
| `pageCount` | Number of contiguous 4 KB pages invalidated starting at `vaddr` when `fullFlush` is false. |

### GetOnlineCpuCount

```csharp
internal static uint GetOnlineCpuCount()
```

Returns the number of online logical processors initialized by SMP bring-up (at least 1).

**Returns** Online logical processor count.

### SaveAndDisableIrqs

```csharp
internal static ulong SaveAndDisableIrqs()
```

Saves current RFLAGS and disables maskable interrupts on this processor.

**Returns** Saved RFLAGS value.

### RestoreIrqs

```csharp
internal static void RestoreIrqs(ulong savedFlags)
```

Restores the interrupt flag from `savedFlags`.

| Parameter | Description |
| --- | --- |
| `savedFlags` | Previously saved RFLAGS value. |

### AtomicFetchAddU32

```csharp
internal static uint AtomicFetchAddU32(uint* target, uint value)
```

Atomically adds `value` to a 32-bit unsigned integer and returns its prior value.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit target. |
| `value` | Addend. |

**Returns** Previous 32-bit value.

### AtomicCompareExchangeU32

```csharp
internal static uint AtomicCompareExchangeU32(
    uint* target,
    uint newValue,
    uint expected
)
```

Atomically compares and exchanges a 32-bit unsigned integer.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit target. |
| `newValue` | Replacement value. |
| `expected` | Expected original value. |

**Returns** Original 32-bit value observed.

### AtomicLoadAcquireU32

```csharp
internal static uint AtomicLoadAcquireU32(uint* target)
```

Reads a 32-bit unsigned integer with acquire semantics on x86_64 TSO.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit value. |

**Returns** The loaded value.

### AtomicStoreReleaseU32

```csharp
internal static void AtomicStoreReleaseU32(uint* target, uint value)
```

Writes a 32-bit unsigned integer with release semantics on x86_64 TSO.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit target. |
| `value` | Value to store. |

### AtomicLoadAcquireU64

```csharp
internal static ulong AtomicLoadAcquireU64(ulong* target)
```

Reads a 64-bit unsigned integer with acquire semantics on x86_64 TSO.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit value. |

**Returns** The loaded 64-bit value.

### AtomicStoreReleaseU64

```csharp
internal static void AtomicStoreReleaseU64(ulong* target, ulong value)
```

Writes a 64-bit unsigned integer with release semantics on x86_64 TSO.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit target. |
| `value` | Value to store. |

### PollIpiWhileSpinning

```csharp
internal static void PollIpiWhileSpinning()
```

Services any pending cross-core TLB shootdown IPI targeting this core while spinning with IF=0.

### AtomicOrU64

```csharp
internal static void AtomicOrU64(ulong* target, ulong mask)
```

Atomically sets bits in a 64-bit unsigned integer.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit mask. |
| `mask` | Bitmask to OR. |

### AtomicAndU64

```csharp
internal static void AtomicAndU64(ulong* target, ulong mask)
```

Atomically clears masked bits in a 64-bit unsigned integer.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit mask. |
| `mask` | Bitmask to AND. |

### AtomicReadFencedU64

```csharp
internal static ulong AtomicReadFencedU64(ulong* target)
```

Performs a full hardware memory barrier followed by a volatile 64-bit read.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit value. |

**Returns** The loaded 64-bit value ordered after all prior stores.

### SpinPause

```csharp
internal static void SpinPause()
```

Emits a CPU pause hint inside spin-wait loops.

### TrailingZeroCount64

```csharp
internal static int TrailingZeroCount64(ulong value)
```

Returns the index of the lowest set bit (0..63) in `value` using BMI1 TZCNT.

| Parameter | Description |
| --- | --- |
| `value` | Non-zero 64-bit bitmask. |

**Returns** Trailing zero bit count.

### GetCurrentCpuId

```csharp
internal static uint GetCurrentCpuId()
```

Returns the current logical processor identifier.

**Returns** Zero-based CPU identifier.

### GetHeldLockRankMask

```csharp
internal static byte GetHeldLockRankMask()
```

Gets the bitmask of lock ranks currently held on this processor.

**Returns** Held lock rank bitmask.

### SetHeldLockRankMask

```csharp
internal static void SetHeldLockRankMask(byte mask)
```

Updates the bitmask of lock ranks currently held on this processor.

| Parameter | Description |
| --- | --- |
| `mask` | Updated lock rank bitmask. |

### GetCpuLocalFrameCount

```csharp
internal static ulong GetCpuLocalFrameCount()
```

Returns the total count of 4 KB physical frames allocated for per-CPU kernel stacks.

**Returns** Number of 4 KB frames owned by [`CpuLocal`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocal).

### GetCpuLocalStackFrameCount

```csharp
internal static uint GetCpuLocalStackFrameCount()
```

Returns the number of recorded per-CPU kernel stack frame physical addresses.

**Returns** Count of tracked per-CPU stack frames.

### GetCpuLocalStackFramePhys

```csharp
internal static ulong GetCpuLocalStackFramePhys(uint index)
```

Returns the physical address of the tracked per-CPU kernel stack frame at `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based index below [`KernelPlatform.GetCpuLocalStackFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Platform-KernelPlatform#getcpulocalstackframecount). |

**Returns** 4 KB-aligned physical address, or 0 if out of range.

### ReadMmioU8

```csharp
internal static byte ReadMmioU8(ulong physAddr)
```

Reads a volatile 8-bit hardware MMIO register at physical address `physAddr`.

| Parameter | Description |
| --- | --- |
| `physAddr` | Physical byte address. |

**Returns** The 8-bit register value.

### ReadMmioU16

```csharp
internal static ushort ReadMmioU16(ulong physAddr)
```

Reads a volatile 16-bit hardware MMIO register at physical address `physAddr`.

| Parameter | Description |
| --- | --- |
| `physAddr` | 2-byte-aligned physical address. |

**Returns** The 16-bit register value.

### ReadMmioU32

```csharp
internal static uint ReadMmioU32(ulong physAddr)
```

Reads a volatile 32-bit hardware MMIO register at physical address `physAddr`.

| Parameter | Description |
| --- | --- |
| `physAddr` | 4-byte-aligned physical address. |

**Returns** The 32-bit register value.

### ReadMmioU64

```csharp
internal static ulong ReadMmioU64(ulong physAddr)
```

Reads a volatile 64-bit hardware MMIO register at physical address `physAddr`.

| Parameter | Description |
| --- | --- |
| `physAddr` | 8-byte-aligned physical address. |

**Returns** The 64-bit register value.

### WriteMmioU8

```csharp
internal static void WriteMmioU8(ulong physAddr, byte value)
```

Writes a volatile 8-bit hardware MMIO register at physical address `physAddr`.

| Parameter | Description |
| --- | --- |
| `physAddr` | Physical byte address. |
| `value` | 8-bit value to store. |

### WriteMmioU16

```csharp
internal static void WriteMmioU16(ulong physAddr, ushort value)
```

Writes a volatile 16-bit hardware MMIO register at physical address `physAddr`.

| Parameter | Description |
| --- | --- |
| `physAddr` | 2-byte-aligned physical address. |
| `value` | 16-bit value to store. |

### WriteMmioU32

```csharp
internal static void WriteMmioU32(ulong physAddr, uint value)
```

Writes a volatile 32-bit hardware MMIO register at physical address `physAddr`.

| Parameter | Description |
| --- | --- |
| `physAddr` | 4-byte-aligned physical address. |
| `value` | 32-bit value to store. |

### WriteMmioU64

```csharp
internal static void WriteMmioU64(ulong physAddr, ulong value)
```

Writes a volatile 64-bit hardware MMIO register at physical address `physAddr`.

| Parameter | Description |
| --- | --- |
| `physAddr` | 8-byte-aligned physical address. |
| `value` | 64-bit value to store. |

### FlushCacheLineIfNeeded

```csharp
internal static void FlushCacheLineIfNeeded(ulong virtAddr, bool coherent)
```

Flushes a modified IOMMU translation table cache line when hardware page-walk coherency is absent.

| Parameter | Description |
| --- | --- |
| `virtAddr` | Virtual address inside the modified table entry. |
| `coherent` | True when hardware IOMMU page walks snoop CPU caches. |

### IommuSyncDomain

```csharp
internal static bool IommuSyncDomain(
    byte unitIndex,
    ushort bdf,
    ushort domainId,
    ulong slptRootPhys,
    byte agawCode,
    bool present
)
```

Updates hardware IOMMU context or device-table entry for `bdf` and completes synchronous context and IOTLB invalidation.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `domainId` | Non-zero hardware domain identifier. |
| `slptRootPhys` | 4 KB physical root address of the device second-level page table, or 0 when clearing. |
| `agawCode` | VT-d address-width code (1 for 39-bit 3-level, 2 for 48-bit 4-level). |
| `present` | True to install the active domain translation, or false to clear to default-deny. |

**Returns** True once hardware confirmed completion of context and IOTLB invalidation.

### IommuSyncIotlb

```csharp
internal static bool IommuSyncIotlb(byte unitIndex, ushort domainId)
```

Executes a synchronous hardware IOTLB invalidation for `domainId` on `unitIndex`.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `domainId` | Non-zero hardware domain identifier. |

**Returns** True once hardware confirmed IOTLB invalidation completion.

### IommuSyncIotlbRange

```csharp
internal static bool IommuSyncIotlbRange(
    byte unitIndex,
    ushort domainId,
    ulong iova,
    uint pageCount,
    bool wasPresent
)
```

Executes a page-selective or domain-selective synchronous IOTLB invalidation for a DMA mapping update.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `domainId` | Non-zero hardware domain identifier. |
| `iova` | 4 KB-aligned starting I/O virtual address. |
| `pageCount` | Number of contiguous 4 KB pages affected. |
| `wasPresent` | True when removing or replacing an existing mapping, or false for a newly mapped range. |

**Returns** True once hardware confirmed completion or no flush was required.

### IommuProgramIrteAndMsix

```csharp
internal static bool IommuProgramIrteAndMsix(
    byte unitIndex,
    uint irteIndex,
    ushort bdf,
    byte cpuVector,
    ulong msixEntryPhys,
    bool enable
)
```

Programs an IOMMU interrupt-remapping entry, flushes IEC synchronously, and updates the hardware MSI-X table entry.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `irteIndex` | Zero-based IRTE slot index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier locked in IRTE SID. |
| `cpuVector` | Target CPU IDT interrupt vector. |
| `msixEntryPhys` | Physical address of the 16-byte PCIe MSI-X table entry. |
| `enable` | True to enable remapped delivery, or false to mask and clear the IRTE. |

**Returns** True once hardware confirmed IEC invalidation completion.

### DelayMilliseconds

```csharp
internal static void DelayMilliseconds(uint milliseconds)
```

Busy-waits for approximately `milliseconds` milliseconds using the calibrated cycle counter.

| Parameter | Description |
| --- | --- |
| `milliseconds` | Elapsed duration to wait in milliseconds. |

### HardwareReset

```csharp
internal static void HardwareReset()
```

Issues a hardware platform reset and halts.

### HaltOrQemuExit

```csharp
internal static void HaltOrQemuExit(byte exitCode)
```

Halts all other online processors and exits QEMU/VM, reboots on bare metal when configured and `exitCode` equals 0x10, or halts forever.

| Parameter | Description |
| --- | --- |
| `exitCode` | Diagnostic exit code. |

### Panic

```csharp
internal static void Panic(string message)
```

Logs a fatal kernel panic message, renders a diagnostic banner on GOP, halts all other cores, and exits QEMU or halts.

| Parameter | Description |
| --- | --- |
| `message` | The diagnostic panic message. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_earlyLockRankMask` | `byte` | Fallback held lock-rank mask used during early boot prior to CpuLocal initialization. |
