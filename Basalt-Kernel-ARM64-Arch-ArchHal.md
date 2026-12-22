[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.ArchHal`

**Declared access** `internal`

Provides the architecture-neutral Ring-0 Hardware Abstraction Layer contract isolating machine-specific boot, clock, console, SMP, IOMMU, and context operations.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `ExpectedPeMachine` | `ushort` | `get` | Gets the expected PE32+ COFF machine identifier for Ring-3 executables on this architecture. |
| `TrampolineSyscallInstructionBytes` | `ulong` | `get` | Gets the byte length of the Ring-3 trampoline system-call instruction (2 for x86_64 SYSCALL, 4 for ARM64 SVC). |
| `AppliedBootRelocationCount` | `ulong` | `get` | Gets the count of DIR64 PE32+ relocations applied during higher-half boot initialization. |
| `DiscoveredCpuCount` | `uint` | `get` | Gets the count of logical processors discovered in firmware ACPI tables. |
| `OnlineCpuCount` | `uint` | `get` | Gets the count of online logical processors initialized by SMP bring-up. |
| `CycleFrequencyHz` | `ulong` | `get` | Gets the calibrated monotonic cycle counter frequency in Hertz. |
| `CompletedTlbIpiAcks` | `ulong` | `get` | Gets the cumulative count of completed cross-core TLB shootdown IPI acknowledgements. |
| `TotalIommuHardwareFaults` | `ulong` | `get` | Gets the cumulative count of hardware IOMMU translation or interrupt-remapping faults observed. |
| `SerialIsPresent` | `bool` | `get` | Gets whether the early serial telemetry UART is present and initialized. |
| `CpuCryptoFeatureFlags` | `ulong` | `get` | Gets the bitmask of detected CPU hardware crypto and vector instructions for read-only Ring-3 dispatch. |
| `HardwareEntropyFlags` | `uint` | `get` | Gets the bitmask of CPU hardware random number instructions detected on this processor. |

[InitializeEarlySerial](#initializeearlyserial) / [GetSerialLock](#getseriallock) / [ReadCycleCounter](#readcyclecounter) / [ArmOneShotDeadline](#armoneshotdeadline) / [DisarmTimer](#disarmtimer) / [SendRescheduleIpi](#sendrescheduleipi) / [HaltOtherCpus](#haltothercpus) / [EnableIrqs](#enableirqs) / [EnableIrqsAndHaltOnce](#enableirqsandhaltonce) / [ConfigureCurrentCoreAutonomousIdle](#configurecurrentcoreautonomousidle) / [TryReadHardwareRandom64](#tryreadhardwarerandom64) / [VerifyCpuAndFirmwareFloor](#verifycpuandfirmwarefloor) / [PrepareHigherHalfAndActivate](#preparehigherhalfandactivate) / [InitializeInterruptsAndBsp](#initializeinterruptsandbsp) / [InitializeSmp](#initializesmp) / [InitializeContextIsolationAfterSmp](#initializecontextisolationaftersmp) / [PrepareTaskDispatchCr3](#preparetaskdispatchcr3) / [ClearTaskDispatchCr3](#cleartaskdispatchcr3) / [GetKernelSchedulerCr3](#getkernelschedulercr3) / [FlushTlbLocalAll](#flushtlblocalall) / [CanPreserveLocalContextTagAfterRangeShootdown](#canpreservelocalcontexttagafterrangeshootdown) / [InitializeIommuAfterSmp](#initializeiommuaftersmp) / [DrainPendingIommuFaults](#drainpendingiommufaults) / [FlushIommuTableCacheLine](#flushiommutablecacheline) / [IommuSyncDomain](#iommusyncdomain) / [IommuSyncIotlb](#iommusynciotlb) / [IommuSyncIotlbRange](#iommusynciotlbrange) / [IommuProgramIrteAndMsix](#iommuprogramirteandmsix) / [HardwareReset](#hardwarereset) / [HaltOrPlatformExit](#haltorplatformexit) / [InitializeThreadExtendedState](#initializethreadextendedstate) / [ComputeInitialUserStackPointer](#computeinitialuserstackpointer) / [InitializeThreadUserContext](#initializethreadusercontext) / [SetThreadWakeupResult](#setthreadwakeupresult) / [PopulateSyscallResumeContext](#populatesyscallresumecontext) / [SaveThreadExtendedState](#savethreadextendedstate) / [RestoreThreadExtendedState](#restorethreadextendedstate) / [TryHandleArchUserException](#tryhandlearchuserexception) / [ExtractUserFaultInfo](#extractuserfaultinfo) / [PopulateFrozenSnapshotRegisters](#populatefrozensnapshotregisters) / [SerialWrite](#serialwrite) / [SerialWriteLine](#serialwriteline) / [SerialWriteHex](#serialwritehex) / [SerialWriteDec](#serialwritedec) / [SerialWriteAsciiBuffer](#serialwriteasciibuffer) / [TryReadSerialByte](#tryreadserialbyte) / [SerialWriteByteUnlocked](#serialwritebyteunlocked) / [SerialWriteUnlocked](#serialwriteunlocked) / [SerialWriteLineUnlocked](#serialwritelineunlocked) / [SerialWriteDecUnlocked](#serialwritedecunlocked) / [SerialWriteHexUnlocked](#serialwritehexunlocked)

### InitializeEarlySerial

```csharp
internal static void InitializeEarlySerial()
```

Initializes the early boot serial output port.

### GetSerialLock

```csharp
internal static TicketSpinLock* GetSerialLock()
```

Returns a pointer to the shared serial telemetry ticket spinlock.

**Returns** Pointer to the serial output [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock).

### ReadCycleCounter

```csharp
internal static ulong ReadCycleCounter()
```

Reads the monotonic hardware cycle counter.

**Returns** Current 64-bit monotonic cycle count.

### ArmOneShotDeadline

```csharp
internal static void ArmOneShotDeadline(ulong deadlineTicks)
```

Arms the local processor's one-shot deadline timer for `deadlineTicks`.

| Parameter | Description |
| --- | --- |
| `deadlineTicks` | Absolute monotonic cycle deadline. |

### DisarmTimer

```csharp
internal static void DisarmTimer()
```

Disarms the local processor's one-shot timer.

### SendRescheduleIpi

```csharp
internal static void SendRescheduleIpi(uint targetCpuId)
```

Sends a reschedule inter-processor interrupt to logical processor `targetCpuId`.

| Parameter | Description |
| --- | --- |
| `targetCpuId` | Zero-based destination logical processor identifier. |

### HaltOtherCpus

```csharp
internal static void HaltOtherCpus()
```

Halts all other online logical processors prior to system reset or fatal halt.

### EnableIrqs

```csharp
internal static void EnableIrqs()
```

Enables maskable interrupts on the current processor.

### EnableIrqsAndHaltOnce

```csharp
internal static void EnableIrqsAndHaltOnce()
```

Enables maskable interrupts, halts until the next interrupt arrives, and clears interrupts on return.

### ConfigureCurrentCoreAutonomousIdle

```csharp
internal static void ConfigureCurrentCoreAutonomousIdle()
```

Configures architecture-native autonomous hardware idle and frequency scaling on the executing logical processor.

### TryReadHardwareRandom64

```csharp
internal static bool TryReadHardwareRandom64(out ulong value)
```

Attempts to sample one 64-bit hardware random word using CPU RDRAND/RDSEED (x86_64) or RNDR (ARM64).

| Parameter | Description |
| --- | --- |
| `value` | Receives the 64-bit hardware random word on success, or 0 when unavailable. |

**Returns** True when a verified hardware random word was sampled.

### VerifyCpuAndFirmwareFloor

```csharp
internal static bool VerifyCpuAndFirmwareFloor(EfiSystemTable* systemTable)
```

Verifies the baseline 64-bit processor and firmware ACPI floor prior to ExitBootServices.

| Parameter | Description |
| --- | --- |
| `systemTable` | UEFI System Table pointer. |

**Returns** True when mandatory architecture features and firmware tables are present.

### PrepareHigherHalfAndActivate

```csharp
internal static bool PrepareHigherHalfAndActivate(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize,
    out ulong appliedRelocs
)
```

Builds higher-half W^X kernel page tables, applies PE32+ relocations, and activates virtual memory.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `memMapSize` | Valid byte length of `memMapBuffer`. |
| `descriptorSize` | Stride in bytes between consecutive UEFI memory descriptors. |
| `appliedRelocs` | Receives the count of applied DIR64 relocations. |

**Returns** True when higher-half activation and W^X auditing succeeded.

### InitializeInterruptsAndBsp

```csharp
internal static void InitializeInterruptsAndBsp()
```

Initializes processor interrupt tables and BSP per-CPU state after higher-half entry.

### InitializeSmp

```csharp
internal static bool InitializeSmp(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize
)
```

Brings all secondary logical processors online in permanent higher-half mode.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `memMapSize` | Valid byte length of `memMapBuffer`. |
| `descriptorSize` | Stride in bytes between consecutive UEFI memory descriptors. |

**Returns** True when all discovered processors are online.

### InitializeContextIsolationAfterSmp

```csharp
internal static void InitializeContextIsolationAfterSmp(bool forceKpti)
```

Initializes per-core PCID/ASID tag caches and conditional x86_64 KPTI templates once all processors are online.

| Parameter | Description |
| --- | --- |
| `forceKpti` | True when boot configuration forces KPTI active on x86_64. |

### PrepareTaskDispatchCr3

```csharp
internal static ulong PrepareTaskDispatchCr3(
    CpuLocalData* cpu,
    uint taskId,
    uint taskGen,
    ulong taskPml4Phys,
    ulong mutationEpoch
)
```

Prepares epoch-checked PCID/ASID and optional KPTI dispatch root state for an incoming Ring-3 thread dispatch.

| Parameter | Description |
| --- | --- |
| `cpu` | Executing processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) slot. |
| `taskId` | One-based target task identifier. |
| `taskGen` | Target task object generation. |
| `taskPml4Phys` | Physical address of the task's kernel-side root page table. |
| `mutationEpoch` | Task `Pml4MutationEpoch` captured under TaskLock. |

**Returns** Encoded CR3 or TTBR0_EL1 word passed to [`CpuNative.DispatchThread`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuNative#dispatchthread).

### ClearTaskDispatchCr3

```csharp
internal static void ClearTaskDispatchCr3(CpuLocalData* cpu)
```

Clears active per-CPU PCID/ASID and KPTI dispatch tracking fields upon returning to kernel scheduler context.

| Parameter | Description |
| --- | --- |
| `cpu` | Executing processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) slot. |

### GetKernelSchedulerCr3

```csharp
internal static ulong GetKernelSchedulerCr3()
```

Returns the encoded kernel root CR3 or TTBR0_EL1 word passed to [`CpuNative.ReturnToCpuScheduler`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuNative#returntocpuscheduler).

**Returns** Encoded kernel root table register word.

### FlushTlbLocalAll

```csharp
internal static void FlushTlbLocalAll()
```

Flushes all non-global TLB translations on the executing processor and invalidates its cached context tags.

### CanPreserveLocalContextTagAfterRangeShootdown

```csharp
internal static bool CanPreserveLocalContextTagAfterRangeShootdown()
```

Reports whether a synchronous local range shootdown leaves the executing CPU's cached context tag coherent for both kernel and user translations.

**Returns** True when local context-tag preservation after a range shootdown is architecturally exact.

### InitializeIommuAfterSmp

```csharp
internal static void InitializeIommuAfterSmp()
```

Discovers PCIe endpoints and initializes hardware IOMMU default-deny isolation after SMP bring-up.

### DrainPendingIommuFaults

```csharp
internal static void DrainPendingIommuFaults()
```

Drains any asynchronous hardware IOMMU fault records queued from interrupt context.

### FlushIommuTableCacheLine

```csharp
internal static void FlushIommuTableCacheLine(ulong virtAddr, bool coherent)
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

Updates hardware IOMMU context or stream entry for `bdf` and completes synchronous invalidation.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `domainId` | Non-zero hardware domain identifier. |
| `slptRootPhys` | 4 KB physical root address of the device translation table, or 0 when clearing. |
| `agawCode` | Address-width code (1 for 39-bit 3-level, 2 for 48-bit 4-level). |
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

Programs an interrupt-remapping or ITS LPI entry and updates the hardware PCIe MSI-X table entry.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `irteIndex` | Zero-based interrupt slot index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `cpuVector` | Target CPU interrupt vector or slot identifier. |
| `msixEntryPhys` | Physical address of the 16-byte PCIe MSI-X table entry. |
| `enable` | True to enable remapped delivery, or false to mask and clear the entry. |

**Returns** True once hardware confirmed completion.

### HardwareReset

```csharp
internal static void HardwareReset()
```

Issues a hardware platform reset and halts.

### HaltOrPlatformExit

```csharp
internal static void HaltOrPlatformExit(byte exitCode, bool rebootOnHalt)
```

Halts all other online processors and exits the hypervisor/VM, reboots on bare metal when configured, or halts forever.

| Parameter | Description |
| --- | --- |
| `exitCode` | Diagnostic exit code. |
| `rebootOnHalt` | True to trigger a hardware reset on bare metal. |

### InitializeThreadExtendedState

```csharp
internal static void InitializeThreadExtendedState(byte* stateVirt)
```

Initializes a newly allocated 4 KB per-thread extended floating-point/SIMD state buffer.

| Parameter | Description |
| --- | --- |
| `stateVirt` | Higher-half virtual address of the zeroed 4 KB state page. |

### ComputeInitialUserStackPointer

```csharp
internal static ulong ComputeInitialUserStackPointer(ulong stackTop)
```

Computes the ABI-aligned initial Ring-3 stack pointer from a page-aligned stack top.

| Parameter | Description |
| --- | --- |
| `stackTop` | Exclusive upper virtual address of the allocated thread stack. |

**Returns** Initial Ring-3 stack pointer satisfying the target calling convention.

### InitializeThreadUserContext

```csharp
internal static void InitializeThreadUserContext(
    TrapFrame* context,
    ulong entryRip,
    ulong initialRsp,
    ulong arg0,
    ulong arg1,
    ulong argR14
)
```

Initializes a new user thread's entry [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) context.

| Parameter | Description |
| --- | --- |
| `context` | Target thread context structure. |
| `entryRip` | Initial Ring-3 instruction pointer. |
| `initialRsp` | Initial Ring-3 stack pointer. |
| `arg0` | First entry argument. |
| `arg1` | Second entry argument. |
| `argR14` | Auxiliary bootstrap argument. |

### SetThreadWakeupResult

```csharp
internal static void SetThreadWakeupResult(
    TrapFrame* context,
    KernelStatus status,
    ulong signaledIndex
)
```

Writes the return status and signaled index into a waking blocked thread's resume context.

| Parameter | Description |
| --- | --- |
| `context` | Target blocked thread context structure. |
| `status` | Wait completion status. |
| `signaledIndex` | Signaled handle index on success. |

### PopulateSyscallResumeContext

```csharp
internal static void PopulateSyscallResumeContext(
    TrapFrame* context,
    SyscallFrame* frame,
    KernelStatus returnStatus
)
```

Populates a thread's resume [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) from a Ring-3 [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame) prior to yielding or blocking.

| Parameter | Description |
| --- | --- |
| `context` | Target thread context structure. |
| `frame` | Active syscall register frame. |
| `returnStatus` | Default status stored in the primary return register when resumed. |

### SaveThreadExtendedState

```csharp
internal static void SaveThreadExtendedState(
    ThreadControlBlock* thread,
    byte* savedVolatileSimd
)
```

Saves extended floating-point/SIMD and TLS register state into `thread`.

| Parameter | Description |
| --- | --- |
| `thread` | Target thread control block. |
| `savedVolatileSimd` | Optional pointer to volatile SIMD registers saved on kernel entry. |

### RestoreThreadExtendedState

```csharp
internal static void RestoreThreadExtendedState(ThreadControlBlock* thread)
```

Restores extended floating-point/SIMD and TLS register state from `thread` prior to Ring-3 dispatch.

| Parameter | Description |
| --- | --- |
| `thread` | Target thread control block. |

### TryHandleArchUserException

```csharp
internal static bool TryHandleArchUserException(
    TaskControlBlock* task,
    ThreadControlBlock* thread,
    TrapFrame* frame
)
```

Attempts architecture-specific Ring-3 exception emulation (such as FSGSBASE on baseline x86-64-v1).

| Parameter | Description |
| --- | --- |
| `task` | Active user task. |
| `thread` | Active user thread. |
| `frame` | Mutable Ring-3 trap frame. |

**Returns** True when the exception was emulated in place and execution may resume.

### ExtractUserFaultInfo

```csharp
internal static void ExtractUserFaultInfo(
    TrapFrame* frame,
    out uint faultKind,
    out uint extraCode,
    out ulong faultRip,
    out ulong faultAddress
)
```

Extracts normalized Ring-3 fault metadata from an architectural [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame).

| Parameter | Description |
| --- | --- |
| `frame` | Captured Ring-3 exception frame. |
| `faultKind` | Receives the normalized fault kind (14 for page/translation aborts). |
| `extraCode` | Receives the hardware error code or exception syndrome. |
| `faultRip` | Receives the faulting instruction pointer. |
| `faultAddress` | Receives the faulting virtual address for memory aborts, or 0. |

### PopulateFrozenSnapshotRegisters

```csharp
internal static void PopulateFrozenSnapshotRegisters(
    TrapFrame* frame,
    FrozenRegisterState* dst
)
```

Converts an architectural [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) into the portable 176-byte [`FrozenRegisterState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenRegisterState).

| Parameter | Description |
| --- | --- |
| `frame` | Captured architectural trap frame. |
| `dst` | Destination portable register snapshot. |

### SerialWrite

```csharp
internal static void SerialWrite(string text)
```

Writes an ASCII string to the early serial telemetry stream.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string to write. |

### SerialWriteLine

```csharp
internal static void SerialWriteLine(string text)
```

Writes an ASCII line terminated by CRLF to the early serial telemetry stream.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string line. |

### SerialWriteHex

```csharp
internal static void SerialWriteHex(ulong value)
```

Writes a 64-bit unsigned integer as 0x-prefixed uppercase hexadecimal to serial output.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteDec

```csharp
internal static void SerialWriteDec(ulong value)
```

Writes a 64-bit unsigned integer in base 10 to serial output.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteAsciiBuffer

```csharp
internal static void SerialWriteAsciiBuffer(byte* buffer, int length)
```

Writes a raw ASCII byte buffer directly to serial output.

| Parameter | Description |
| --- | --- |
| `buffer` | Pointer to ASCII bytes. |
| `length` | Number of bytes to emit. |

### TryReadSerialByte

```csharp
internal static bool TryReadSerialByte(out byte value)
```

Attempts a non-blocking single-byte read from the active platform UART.

| Parameter | Description |
| --- | --- |
| `value` | Receives the dequeued UART byte on success, or 0 otherwise. |

**Returns** True when a byte was available and read.

### SerialWriteByteUnlocked

```csharp
internal static void SerialWriteByteUnlocked(byte value)
```

Writes a single byte directly to serial output while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | Byte to emit. |

### SerialWriteUnlocked

```csharp
internal static void SerialWriteUnlocked(string text)
```

Writes an ASCII string directly to serial output while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string to emit. |

### SerialWriteLineUnlocked

```csharp
internal static void SerialWriteLineUnlocked(string text)
```

Writes an ASCII line terminated by CRLF directly to serial output while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string line to emit. |

### SerialWriteDecUnlocked

```csharp
internal static void SerialWriteDecUnlocked(ulong value)
```

Writes a 64-bit unsigned integer in base 10 directly to serial output while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteHexUnlocked

```csharp
internal static void SerialWriteHexUnlocked(ulong value)
```

Writes a 64-bit unsigned integer in uppercase hexadecimal directly to serial output while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |
