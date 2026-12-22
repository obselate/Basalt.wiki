[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.ArchHalBackend`

**Declared access** `internal`

Implements [`ArchHal`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ArchHal) for 64-bit ARMv8.0-A+ processors (UEFI, ACPI MADT/GTDT/IORT, VMSAv8-64, GICv3/ITS, PSCI, and SMMUv3).

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `ExpectedPeMachine` | `ushort` | `get` | Gets the COFF machine code for ARM64 PE32+ executables (0xAA64). |
| `TrampolineSyscallInstructionBytes` | `ulong` | `get` | Gets the byte length of the ARM64 SVC #0 instruction inside the Ring-3 trampoline (4 bytes). |
| `AppliedBootRelocationCount` | `ulong` | `get` | Gets the count of applied DIR64 boot relocations. |
| `DiscoveredCpuCount` | `uint` | `get` | Gets the count of logical processors discovered in ACPI MADT. |
| `OnlineCpuCount` | `uint` | `get` | Gets the count of online logical ARM64 processors. |
| `CycleFrequencyHz` | `ulong` | `get` | Gets the calibrated ARM Generic Timer frequency in Hertz. |
| `CompletedTlbIpiAcks` | `ulong` | `get` | Gets the cumulative count of completed cross-core TLB invalidation acknowledgements. |
| `TotalIommuHardwareFaults` | `ulong` | `get` | Gets the cumulative count of SMMUv3 hardware translation faults observed. |
| `SerialIsPresent` | `bool` | `get` | Gets whether the PL011 serial UART is present. |
| `CpuCryptoFeatureFlags` | `ulong` | `get` | Gets the bitmask of detected ARM64 CPU hardware crypto instructions for read-only Ring-3 dispatch. |
| `HardwareEntropyFlags` | `uint` | `get` | Gets the bitmask of detected ARM64 CPU hardware RNG instructions (FEAT_RNG RNDR). |

[InitializeEarlySerial](#initializeearlyserial) / [GetSerialLock](#getseriallock) / [ReadCycleCounter](#readcyclecounter) / [ArmOneShotDeadline](#armoneshotdeadline) / [DisarmTimer](#disarmtimer) / [SendRescheduleIpi](#sendrescheduleipi) / [HaltOtherCpus](#haltothercpus) / [EnableIrqs](#enableirqs) / [EnableIrqsAndHaltOnce](#enableirqsandhaltonce) / [ConfigureCurrentCoreAutonomousIdle](#configurecurrentcoreautonomousidle) / [TryReadHardwareRandom64](#tryreadhardwarerandom64) / [VerifyCpuAndFirmwareFloor](#verifycpuandfirmwarefloor) / [PrepareHigherHalfAndActivate](#preparehigherhalfandactivate) / [InitializeInterruptsAndBsp](#initializeinterruptsandbsp) / [InitializeSmp](#initializesmp) / [InitializeContextIsolationAfterSmp](#initializecontextisolationaftersmp) / [PrepareTaskDispatchCr3](#preparetaskdispatchcr3) / [ClearTaskDispatchCr3](#cleartaskdispatchcr3) / [GetKernelSchedulerCr3](#getkernelschedulercr3) / [FlushTlbLocalAll](#flushtlblocalall) / [CanPreserveLocalContextTagAfterRangeShootdown](#canpreservelocalcontexttagafterrangeshootdown) / [InitializeIommuAfterSmp](#initializeiommuaftersmp) / [DrainPendingIommuFaults](#drainpendingiommufaults) / [FlushIommuTableCacheLine](#flushiommutablecacheline) / [IommuSyncDomain](#iommusyncdomain) / [IommuSyncIotlb](#iommusynciotlb) / [IommuSyncIotlbRange](#iommusynciotlbrange) / [IommuProgramIrteAndMsix](#iommuprogramirteandmsix) / [HardwareReset](#hardwarereset) / [HaltOrPlatformExit](#haltorplatformexit) / [InitializeThreadExtendedState](#initializethreadextendedstate) / [ComputeInitialUserStackPointer](#computeinitialuserstackpointer) / [InitializeThreadUserContext](#initializethreadusercontext) / [SetThreadWakeupResult](#setthreadwakeupresult) / [PopulateSyscallResumeContext](#populatesyscallresumecontext) / [SaveThreadExtendedState](#savethreadextendedstate) / [RestoreThreadExtendedState](#restorethreadextendedstate) / [TryHandleArchUserException](#tryhandlearchuserexception) / [ExtractUserFaultInfo](#extractuserfaultinfo) / [PopulateFrozenSnapshotRegisters](#populatefrozensnapshotregisters) / [SerialWrite](#serialwrite) / [SerialWriteLine](#serialwriteline) / [SerialWriteHex](#serialwritehex) / [SerialWriteDec](#serialwritedec) / [SerialWriteAsciiBuffer](#serialwriteasciibuffer) / [TryReadSerialByte](#tryreadserialbyte) / [SerialWriteByteUnlocked](#serialwritebyteunlocked) / [SerialWriteUnlocked](#serialwriteunlocked) / [SerialWriteLineUnlocked](#serialwritelineunlocked) / [SerialWriteDecUnlocked](#serialwritedecunlocked) / [SerialWriteHexUnlocked](#serialwritehexunlocked)

### InitializeEarlySerial

```csharp
internal static void InitializeEarlySerial()
```

Initializes the PL011 UART for early boot telemetry.

### GetSerialLock

```csharp
internal static TicketSpinLock* GetSerialLock()
```

Returns a pointer to [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011).

**Returns** Pointer to the PL011 serial ticket spinlock.

### ReadCycleCounter

```csharp
internal static ulong ReadCycleCounter()
```

Reads the monotonic 64-bit ARM Generic Timer physical counter CNTPCT_EL0.

**Returns** Current 64-bit counter tick value.

### ArmOneShotDeadline

```csharp
internal static void ArmOneShotDeadline(ulong deadlineTicks)
```

Arms the ARM Generic Timer EL1 physical comparator for `deadlineTicks`.

| Parameter | Description |
| --- | --- |
| `deadlineTicks` | Absolute CNTPCT_EL0 deadline. |

### DisarmTimer

```csharp
internal static void DisarmTimer()
```

Disarms and masks the local ARM Generic Timer comparator.

### SendRescheduleIpi

```csharp
internal static void SendRescheduleIpi(uint targetCpuId)
```

Sends a GICv3 Reschedule SGI to logical processor `targetCpuId`.

| Parameter | Description |
| --- | --- |
| `targetCpuId` | Zero-based destination logical processor identifier. |

### HaltOtherCpus

```csharp
internal static void HaltOtherCpus()
```

Halts all secondary ARM64 logical processors via GICv3 SGI broadcast.

### EnableIrqs

```csharp
internal static void EnableIrqs()
```

Unmasks IRQ on the current ARM64 processor.

### EnableIrqsAndHaltOnce

```csharp
internal static void EnableIrqsAndHaltOnce()
```

Unmasks IRQ, waits for one interrupt via WFI, and re-masks IRQ before returning.

### ConfigureCurrentCoreAutonomousIdle

```csharp
internal static void ConfigureCurrentCoreAutonomousIdle()
```

Relies on ARMv8.0-A autonomous hardware idle via tickless WFI once the local Generic Timer is disarmed.

### TryReadHardwareRandom64

```csharp
internal static bool TryReadHardwareRandom64(out ulong value)
```

Attempts to sample one 64-bit hardware random word via ARMv8.5-RNG RNDR when FEAT_RNG is present.

| Parameter | Description |
| --- | --- |
| `value` | Receives the sampled 64-bit word on success, or 0 otherwise. |

**Returns** True when RNDR succeeded.

### VerifyCpuAndFirmwareFloor

```csharp
internal static bool VerifyCpuAndFirmwareFloor(EfiSystemTable* systemTable)
```

Verifies the baseline ARMv8.0-A 4 KB granule floor and ACPI RSDP.

| Parameter | Description |
| --- | --- |
| `systemTable` | UEFI System Table pointer. |

**Returns** True when mandatory ARM64 features and ACPI RSDP are valid.

### PrepareHigherHalfAndActivate

```csharp
internal static bool PrepareHigherHalfAndActivate(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize,
    out ulong appliedRelocs
)
```

Constructs higher-half W^X VMSAv8-64 tables, drops EL2 to EL1h if required, and activates virtual memory.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `memMapSize` | Valid byte length of `memMapBuffer`. |
| `descriptorSize` | Byte stride of each UEFI memory descriptor. |
| `appliedRelocs` | Receives the count of rebased DIR64 relocations. |

**Returns** True when higher-half activation succeeded.

### InitializeInterruptsAndBsp

```csharp
internal static void InitializeInterruptsAndBsp()
```

Installs VBAR_EL1 and initializes BSP TPIDR_EL1 per-CPU state.

### InitializeSmp

```csharp
internal static bool InitializeSmp(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize
)
```

Parses ACPI MADT/GTDT/FADT and brings all discovered ARM64 secondary CPUs online via PSCI.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `memMapSize` | Valid byte length of `memMapBuffer`. |
| `descriptorSize` | Byte stride of each UEFI memory descriptor. |

**Returns** True when all discovered processors are online.

### InitializeContextIsolationAfterSmp

```csharp
internal static void InitializeContextIsolationAfterSmp(bool forceKpti)
```

Initializes per-core ARM64 ASID context-tag caches once all secondary CPUs are online.

| Parameter | Description |
| --- | --- |
| `forceKpti` | Unused on ARM64 because hardware split TTBR0_EL1/TTBR1_EL1 already provides EL0/EL1 isolation. |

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

Prepares an epoch-checked ARM64 ASID-tagged TTBR0_EL1 value prior to EL0 thread dispatch.

| Parameter | Description |
| --- | --- |
| `cpu` | Executing processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) slot. |
| `taskId` | One-based target task identifier. |
| `taskGen` | Target task object generation. |
| `taskPml4Phys` | Physical address of the task's EL0 root translation table. |
| `mutationEpoch` | Task `Pml4MutationEpoch` captured under TaskLock. |

**Returns** ASID-tagged TTBR0_EL1 value passed to [`CpuNative.DispatchThread`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuNative#dispatchthread).

### ClearTaskDispatchCr3

```csharp
internal static void ClearTaskDispatchCr3(CpuLocalData* cpu)
```

No-op hook on ARM64 because TTBR0_EL1 ASID state does not require separate per-CPU KPTI CR3 slots.

| Parameter | Description |
| --- | --- |
| `cpu` | Executing processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) slot. |

### GetKernelSchedulerCr3

```csharp
internal static ulong GetKernelSchedulerCr3()
```

Returns the kernel root TTBR0_EL1 value (ASID 0) used when unwinding to the EL1 scheduler.

**Returns** Kernel root translation table physical address with ASID 0.

### FlushTlbLocalAll

```csharp
internal static void FlushTlbLocalAll()
```

Broadcasts a full Inner-Shareable TLB invalidation and invalidates cached ASIDs on the executing processor.

### CanPreserveLocalContextTagAfterRangeShootdown

```csharp
internal static bool CanPreserveLocalContextTagAfterRangeShootdown()
```

Reports whether a synchronous local range shootdown leaves the executing CPU's cached ASID slot coherent.

**Returns** Always true on ARM64 because TLBI VAALE1IS invalidates all ASIDs across the Inner Shareable domain.

### InitializeIommuAfterSmp

```csharp
internal static void InitializeIommuAfterSmp()
```

Discovers PCIe endpoints, initializes GICv3 ITS and SMMUv3 hardware units, and installs default-deny STEs.

### DrainPendingIommuFaults

```csharp
internal static void DrainPendingIommuFaults()
```

Drains pending SMMUv3 Event Queue faults queued from interrupt context.

### FlushIommuTableCacheLine

```csharp
internal static void FlushIommuTableCacheLine(ulong virtAddr, bool coherent)
```

Cleans and invalidates a modified IOMMU table cache line to Point of Coherency when page walks are non-coherent.

| Parameter | Description |
| --- | --- |
| `virtAddr` | Virtual address inside the modified table entry. |
| `coherent` | True when hardware SMMU page walks snoop CPU caches. |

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

Synchronizes an SMMUv3 STE/CD entry and flushes STE/TLB synchronously.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning SMMUv3 unit index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `domainId` | Non-zero ASID/domain identifier. |
| `slptRootPhys` | 4 KB physical root address of the VMSAv8-64 table, or 0 when clearing. |
| `agawCode` | Address-width code. |
| `present` | True to install the active domain translation, or false to revert to RMRR or default-deny. |

**Returns** True once hardware confirmed completion.

### IommuSyncIotlb

```csharp
internal static bool IommuSyncIotlb(byte unitIndex, ushort domainId)
```

Flushes SMMUv3 TLB entries for `domainId` on `unitIndex`.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning SMMUv3 unit index. |
| `domainId` | Non-zero ASID/domain identifier. |

**Returns** True once hardware confirmed completion.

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

Flushes a page-selective or ASID-selective SMMUv3 TLB range on `unitIndex`.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning SMMUv3 unit index. |
| `domainId` | Non-zero ASID/domain identifier. |
| `iova` | 4 KB-aligned starting IOVA. |
| `pageCount` | Number of contiguous 4 KB pages affected. |
| `wasPresent` | True when replacing or unmapping existing pages. |

**Returns** True once hardware confirmed completion.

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

Programs a GICv3 ITS LPI mapping and updates the PCIe MSI-X table entry.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning SMMUv3 unit index. |
| `irteIndex` | Zero-based interrupt slot index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `cpuVector` | Target Basalt device vector byte. |
| `msixEntryPhys` | Physical address of the 16-byte PCIe MSI-X table entry. |
| `enable` | True to bind and unmask, or false to mask and discard. |

**Returns** True once ITS synchronization completed.

### HardwareReset

```csharp
internal static void HardwareReset()
```

Issues a hardware platform reset via PSCI SYSTEM_RESET and halts.

### HaltOrPlatformExit

```csharp
internal static void HaltOrPlatformExit(byte exitCode, bool rebootOnHalt)
```

Halts all secondary ARM64 processors and invokes PSCI SYSTEM_RESET or SYSTEM_OFF cleanly without semihosting traps.

| Parameter | Description |
| --- | --- |
| `exitCode` | Diagnostic exit code (emitted over serial telemetry prior to poweroff). |
| `rebootOnHalt` | True to issue PSCI SYSTEM_RESET instead of SYSTEM_OFF. |

### InitializeThreadExtendedState

```csharp
internal static void InitializeThreadExtendedState(byte* stateVirt)
```

Initializes an ARM64 FP/SIMD state page (zeroed Q0..Q31, default FPCR=0 and FPSR=0).

| Parameter | Description |
| --- | --- |
| `stateVirt` | Higher-half virtual address of the zeroed 4 KB state page. |

### ComputeInitialUserStackPointer

```csharp
internal static ulong ComputeInitialUserStackPointer(ulong stackTop)
```

Returns the 16-byte-aligned AAPCS64 initial Ring-3 stack pointer.

| Parameter | Description |
| --- | --- |
| `stackTop` | Page-aligned upper boundary of the thread stack. |

**Returns** 16-byte-aligned SP_EL0 for entry into EL0.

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

Initializes an ARM64 user thread's [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) context for ERET to EL0t.

| Parameter | Description |
| --- | --- |
| `context` | Target thread context. |
| `entryRip` | Initial EL0 PC (ELR_EL1). |
| `initialRsp` | Initial 16-byte-aligned SP_EL0. |
| `arg0` | First argument passed in X0. |
| `arg1` | Second argument passed in X1. |
| `argR14` | Auxiliary bootstrap argument passed in X22. |

### SetThreadWakeupResult

```csharp
internal static void SetThreadWakeupResult(
    TrapFrame* context,
    KernelStatus status,
    ulong signaledIndex
)
```

Stores WaitSetWait wakeup status and signaled index in X0 and X1.

| Parameter | Description |
| --- | --- |
| `context` | Target waking thread context. |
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

Populates an ARM64 thread's resume [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) from a [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame) preserving all callee-saved registers X18..X30.

| Parameter | Description |
| --- | --- |
| `context` | Target thread context. |
| `frame` | Active syscall register frame. |
| `returnStatus` | Default status stored in X0 when resumed. |

### SaveThreadExtendedState

```csharp
internal static void SaveThreadExtendedState(
    ThreadControlBlock* thread,
    byte* savedVolatileSimd
)
```

Saves ARM64 FP/SIMD registers Q0..Q31, FPCR, FPSR, TPIDR_EL0, and TPIDRRO_EL0 into `thread`.

| Parameter | Description |
| --- | --- |
| `thread` | Target thread control block. |
| `savedVolatileSimd` | Optional pointer to either the 528-byte stack FP/SIMD snapshot or `SyscallFrame.SavedXmm0To5` containing an indirect snapshot pointer. |

### RestoreThreadExtendedState

```csharp
internal static void RestoreThreadExtendedState(ThreadControlBlock* thread)
```

Restores ARM64 FP/SIMD registers Q0..Q31, FPCR, FPSR, TPIDR_EL0, and TPIDRRO_EL0 from `thread`.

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

Returns false on ARM64 because no baseline EL0 instruction emulation is required.

| Parameter | Description |
| --- | --- |
| `task` | Active user task. |
| `thread` | Active user thread. |
| `frame` | Captured EL0 trap frame. |

**Returns** Always false on ARM64.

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

Extracts normalized fault kind, ESR_EL1 syndrome, ELR_EL1, and FAR_EL1 from an ARM64 [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame).

| Parameter | Description |
| --- | --- |
| `frame` | Captured EL0 exception frame. |
| `faultKind` | Receives the normalized fault kind (14 for instruction/data aborts). |
| `extraCode` | Receives the lower 32 bits of ESR_EL1. |
| `faultRip` | Receives ELR_EL1. |
| `faultAddress` | Receives FAR_EL1 for instruction/data aborts, or 0. |

### PopulateFrozenSnapshotRegisters

```csharp
internal static void PopulateFrozenSnapshotRegisters(
    TrapFrame* frame,
    FrozenRegisterState* dst
)
```

Projects an ARM64 [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) into the portable 176-byte [`FrozenRegisterState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenRegisterState).

| Parameter | Description |
| --- | --- |
| `frame` | Source ARM64 trap frame. |
| `dst` | Destination 176-byte portable snapshot register block. |

### SerialWrite

```csharp
internal static void SerialWrite(string text)
```

Writes an ASCII string to PL011 serial output.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string to emit. |

### SerialWriteLine

```csharp
internal static void SerialWriteLine(string text)
```

Writes an ASCII line terminated by CRLF to PL011 serial output.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string line. |

### SerialWriteHex

```csharp
internal static void SerialWriteHex(ulong value)
```

Writes a 64-bit unsigned integer as 0x-prefixed hexadecimal to PL011.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteDec

```csharp
internal static void SerialWriteDec(ulong value)
```

Writes a 64-bit unsigned integer in base 10 to PL011.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteAsciiBuffer

```csharp
internal static void SerialWriteAsciiBuffer(byte* buffer, int length)
```

Writes a raw ASCII byte buffer directly to PL011.

| Parameter | Description |
| --- | --- |
| `buffer` | Pointer to ASCII bytes. |
| `length` | Number of bytes to emit. |

### TryReadSerialByte

```csharp
internal static bool TryReadSerialByte(out byte value)
```

Attempts a non-blocking single-byte read from PL011.

| Parameter | Description |
| --- | --- |
| `value` | Receives the dequeued byte on success, or 0 otherwise. |

**Returns** True when a byte was read from PL011.

### SerialWriteByteUnlocked

```csharp
internal static void SerialWriteByteUnlocked(byte value)
```

Writes a single byte directly to PL011 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | Byte to emit. |

### SerialWriteUnlocked

```csharp
internal static void SerialWriteUnlocked(string text)
```

Writes an ASCII string directly to PL011 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string to emit. |

### SerialWriteLineUnlocked

```csharp
internal static void SerialWriteLineUnlocked(string text)
```

Writes an ASCII line terminated by CRLF directly to PL011 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string line to emit. |

### SerialWriteDecUnlocked

```csharp
internal static void SerialWriteDecUnlocked(ulong value)
```

Writes a 64-bit unsigned integer in base 10 directly to PL011 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteHexUnlocked

```csharp
internal static void SerialWriteHexUnlocked(ulong value)
```

Writes a 64-bit unsigned integer in uppercase hexadecimal directly to PL011 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `PsciSystemOff` | `ulong` | PSCI 0.2+ SYSTEM_OFF function identifier. |
| `PsciSystemReset` | `ulong` | PSCI 0.2+ SYSTEM_RESET function identifier. |
