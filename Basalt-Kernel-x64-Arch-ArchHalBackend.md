[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.ArchHalBackend`

**Declared access** `internal`

Implements [`ArchHal`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-ArchHal) for 64-bit x86_64 processors (UEFI, ACPI MADT/X2APIC, PML4, and VT-d/AMD-Vi).

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `ExpectedPeMachine` | `ushort` | `get` | Gets the COFF machine code for x86_64 PE32+ executables (0x8664). |
| `TrampolineSyscallInstructionBytes` | `ulong` | `get` | Gets the byte length of the x86_64 SYSCALL instruction inside the Ring-3 trampoline (2 bytes). |
| `AppliedBootRelocationCount` | `ulong` | `get` | Gets the count of applied DIR64 boot relocations. |
| `DiscoveredCpuCount` | `uint` | `get` | Gets the count of logical processors discovered in ACPI MADT. |
| `OnlineCpuCount` | `uint` | `get` | Gets the count of online logical x86_64 processors. |
| `CycleFrequencyHz` | `ulong` | `get` | Gets the calibrated TSC frequency in Hertz. |
| `CompletedTlbIpiAcks` | `ulong` | `get` | Gets the cumulative count of completed cross-core TLB shootdown IPI acknowledgements. |
| `TotalIommuHardwareFaults` | `ulong` | `get` | Gets the cumulative count of VT-d or AMD-Vi hardware faults observed. |
| `SerialIsPresent` | `bool` | `get` | Gets whether COM1 serial output is present. |
| `CpuCryptoFeatureFlags` | `ulong` | `get` | Gets the bitmask of detected x86_64 CPU hardware crypto and vector instructions for read-only Ring-3 dispatch. |
| `HardwareEntropyFlags` | `uint` | `get` | Gets the bitmask of detected x86_64 CPU hardware RNG instructions (RDRAND and RDSEED). |

[InitializeEarlySerial](#initializeearlyserial) / [GetSerialLock](#getseriallock) / [ReadCycleCounter](#readcyclecounter) / [ArmOneShotDeadline](#armoneshotdeadline) / [DisarmTimer](#disarmtimer) / [SendRescheduleIpi](#sendrescheduleipi) / [HaltOtherCpus](#haltothercpus) / [EnableIrqs](#enableirqs) / [EnableIrqsAndHaltOnce](#enableirqsandhaltonce) / [ConfigureCurrentCoreAutonomousIdle](#configurecurrentcoreautonomousidle) / [TryReadHardwareRandom64](#tryreadhardwarerandom64) / [VerifyCpuAndFirmwareFloor](#verifycpuandfirmwarefloor) / [PrepareHigherHalfAndActivate](#preparehigherhalfandactivate) / [InitializeInterruptsAndBsp](#initializeinterruptsandbsp) / [InitializeSmp](#initializesmp) / [InitializeContextIsolationAfterSmp](#initializecontextisolationaftersmp) / [PrepareTaskDispatchCr3](#preparetaskdispatchcr3) / [ClearTaskDispatchCr3](#cleartaskdispatchcr3) / [GetKernelSchedulerCr3](#getkernelschedulercr3) / [FlushTlbLocalAll](#flushtlblocalall) / [CanPreserveLocalContextTagAfterRangeShootdown](#canpreservelocalcontexttagafterrangeshootdown) / [InitializeIommuAfterSmp](#initializeiommuaftersmp) / [DrainPendingIommuFaults](#drainpendingiommufaults) / [FlushIommuTableCacheLine](#flushiommutablecacheline) / [IommuSyncDomain](#iommusyncdomain) / [IommuSyncIotlb](#iommusynciotlb) / [IommuSyncIotlbRange](#iommusynciotlbrange) / [IommuProgramIrteAndMsix](#iommuprogramirteandmsix) / [HardwareReset](#hardwarereset) / [HaltOrPlatformExit](#haltorplatformexit) / [InitializeThreadExtendedState](#initializethreadextendedstate) / [ComputeInitialUserStackPointer](#computeinitialuserstackpointer) / [InitializeThreadUserContext](#initializethreadusercontext) / [SetThreadWakeupResult](#setthreadwakeupresult) / [PopulateSyscallResumeContext](#populatesyscallresumecontext) / [SaveThreadExtendedState](#savethreadextendedstate) / [RestoreThreadExtendedState](#restorethreadextendedstate) / [TryHandleArchUserException](#tryhandlearchuserexception) / [ExtractUserFaultInfo](#extractuserfaultinfo) / [PopulateFrozenSnapshotRegisters](#populatefrozensnapshotregisters) / [SerialWrite](#serialwrite) / [SerialWriteLine](#serialwriteline) / [SerialWriteHex](#serialwritehex) / [SerialWriteDec](#serialwritedec) / [SerialWriteAsciiBuffer](#serialwriteasciibuffer) / [TryReadSerialByte](#tryreadserialbyte) / [SerialWriteByteUnlocked](#serialwritebyteunlocked) / [SerialWriteUnlocked](#serialwriteunlocked) / [SerialWriteLineUnlocked](#serialwritelineunlocked) / [SerialWriteDecUnlocked](#serialwritedecunlocked) / [SerialWriteHexUnlocked](#serialwritehexunlocked)

### InitializeEarlySerial

```csharp
internal static void InitializeEarlySerial()
```

Initializes COM1 serial telemetry output.

### GetSerialLock

```csharp
internal static TicketSpinLock* GetSerialLock()
```

Returns a pointer to [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

**Returns** Pointer to the COM1 serial ticket spinlock.

### ReadCycleCounter

```csharp
internal static ulong ReadCycleCounter()
```

Reads the serialized 64-bit x86_64 Time Stamp Counter.

**Returns** Current 64-bit TSC tick count.

### ArmOneShotDeadline

```csharp
internal static void ArmOneShotDeadline(ulong deadlineTicks)
```

Arms the Local APIC one-shot timer for `deadlineTicks`.

| Parameter | Description |
| --- | --- |
| `deadlineTicks` | Absolute TSC deadline. |

### DisarmTimer

```csharp
internal static void DisarmTimer()
```

Disarms the Local APIC one-shot timer.

### SendRescheduleIpi

```csharp
internal static void SendRescheduleIpi(uint targetCpuId)
```

Sends a reschedule IPI to logical processor `targetCpuId`.

| Parameter | Description |
| --- | --- |
| `targetCpuId` | Zero-based destination logical processor identifier. |

### HaltOtherCpus

```csharp
internal static void HaltOtherCpus()
```

Halts all secondary x86_64 logical processors.

### EnableIrqs

```csharp
internal static void EnableIrqs()
```

Enables maskable x86_64 interrupts by setting RFLAGS.IF.

### EnableIrqsAndHaltOnce

```csharp
internal static void EnableIrqsAndHaltOnce()
```

Enables interrupts, halts for one interrupt, and disables interrupts.

### ConfigureCurrentCoreAutonomousIdle

```csharp
internal static void ConfigureCurrentCoreAutonomousIdle()
```

Enables bare-metal x86_64 Hardware P-States (HWP) on the current logical processor with strict EPP capability gating.

### TryReadHardwareRandom64

```csharp
internal static bool TryReadHardwareRandom64(out ulong value)
```

Attempts to sample one 64-bit hardware random word via RDSEED (preferred) or RDRAND on x86_64.

| Parameter | Description |
| --- | --- |
| `value` | Receives the sampled 64-bit word on success, or 0 otherwise. |

**Returns** True when a hardware random word was produced.

### VerifyCpuAndFirmwareFloor

```csharp
internal static bool VerifyCpuAndFirmwareFloor(EfiSystemTable* systemTable)
```

Verifies the baseline x86-64-v1 CPUID floor and ACPI RSDP.

| Parameter | Description |
| --- | --- |
| `systemTable` | UEFI System Table pointer. |

**Returns** True when mandatory x86_64 baseline features and ACPI RSDP are valid.

### PrepareHigherHalfAndActivate

```csharp
internal static bool PrepareHigherHalfAndActivate(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize,
    out ulong appliedRelocs
)
```

Constructs higher-half W^X PML4 tables and activates virtual memory.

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

Initializes the shared IDT and BSP per-CPU GDT/TSS/GS state.

### InitializeSmp

```csharp
internal static bool InitializeSmp(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize
)
```

Parses ACPI MADT and brings all discovered x86_64 APs online.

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

Initializes per-core PCID tag caches and builds the minimal higher-half KPTI template when required by CPUID RDCL_NO or boot options.

| Parameter | Description |
| --- | --- |
| `forceKpti` | True when boot configuration forces KPTI active on Meltdown-immune x86_64 processors. |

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

Prepares epoch-checked PCID and optional KPTI CR3 state on `cpu` prior to Ring-3 thread dispatch.

| Parameter | Description |
| --- | --- |
| `cpu` | Executing processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) slot. |
| `taskId` | One-based target task identifier. |
| `taskGen` | Target task object generation. |
| `taskPml4Phys` | Physical address of the task's kernel-side PML4 root. |
| `mutationEpoch` | Task `Pml4MutationEpoch` captured under TaskLock. |

**Returns** Encoded CR3 value passed to [`CpuNative.DispatchThread`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuNative#dispatchthread).

### ClearTaskDispatchCr3

```csharp
internal static void ClearTaskDispatchCr3(CpuLocalData* cpu)
```

Clears active PCID and KPTI CR3 tracking fields on `cpu` upon returning to kernel scheduler context.

| Parameter | Description |
| --- | --- |
| `cpu` | Executing processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) slot. |

### GetKernelSchedulerCr3

```csharp
internal static ulong GetKernelSchedulerCr3()
```

Returns the root kernel CR3 value used when unwinding back into the Ring-0 scheduler loop.

**Returns** Kernel PML4 physical address tagged with PCID 0 and CR3_NOFLUSH when PCID is enabled.

### FlushTlbLocalAll

```csharp
internal static void FlushTlbLocalAll()
```

Flushes all non-global TLB contexts on the executing x86_64 processor.

### CanPreserveLocalContextTagAfterRangeShootdown

```csharp
internal static bool CanPreserveLocalContextTagAfterRangeShootdown()
```

Reports whether a synchronous local range shootdown leaves the executing CPU's cached PCID slot coherent for both kernel and user translations.

**Returns** True when INVPCID is present or KPTI is inactive.

### InitializeIommuAfterSmp

```csharp
internal static void InitializeIommuAfterSmp()
```

Discovers PCIe endpoints and initializes VT-d or AMD-Vi hardware IOMMUs.

### DrainPendingIommuFaults

```csharp
internal static void DrainPendingIommuFaults()
```

Drains pending VT-d or AMD-Vi fault records queued from interrupt context.

### FlushIommuTableCacheLine

```csharp
internal static void FlushIommuTableCacheLine(ulong virtAddr, bool coherent)
```

Flushes a modified IOMMU translation table cache line using CLFLUSHOPT or CLFLUSH when page walks are non-coherent.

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

Synchronizes a VT-d context or AMD-Vi device-table entry and flushes IOTLB synchronously.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `domainId` | Non-zero hardware domain identifier. |
| `slptRootPhys` | 4 KB physical root address of the SLPT, or 0 when clearing. |
| `agawCode` | VT-d address-width code. |
| `present` | True to install the active domain translation, or false to clear to default-deny. |

**Returns** True once hardware confirmed completion.

### IommuSyncIotlb

```csharp
internal static bool IommuSyncIotlb(byte unitIndex, ushort domainId)
```

Flushes hardware IOTLB for `domainId` on `unitIndex`.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `domainId` | Non-zero hardware domain identifier. |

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

Flushes a page-selective or domain-selective IOTLB range on `unitIndex`.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `domainId` | Non-zero hardware domain identifier. |
| `iova` | 4 KB-aligned starting IOVA. |
| `pageCount` | Number of contiguous 4 KB pages affected. |
| `wasPresent` | True when replacing or unmapping an existing entry. |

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

Programs a VT-d or AMD-Vi interrupt-remapping entry and updates the hardware PCIe MSI-X table entry.

| Parameter | Description |
| --- | --- |
| `unitIndex` | Owning IOMMU hardware unit index. |
| `irteIndex` | Zero-based IRTE slot index. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `cpuVector` | Target CPU IDT interrupt vector. |
| `msixEntryPhys` | Physical address of the 16-byte PCIe MSI-X table entry. |
| `enable` | True to enable remapped delivery, or false to mask and clear the IRTE. |

**Returns** True once hardware confirmed completion.

### HardwareReset

```csharp
internal static void HardwareReset()
```

Issues a hardware platform reset via ACPI FADT RESET_REG and PCI port 0x0CF9, then halts.

### HaltOrPlatformExit

```csharp
internal static void HaltOrPlatformExit(byte exitCode, bool rebootOnHalt)
```

Halts all other online x86_64 processors and exits QEMU via isa-debug-exit, reboots when requested, powers off via ACPI S5 on clean halt, or halts forever.

| Parameter | Description |
| --- | --- |
| `exitCode` | Exit code written to QEMU isa-debug-exit port 0xF4 when under a hypervisor (0x10 for clean pass halt). |
| `rebootOnHalt` | True to trigger a hardware reset on bare metal. |

### InitializeThreadExtendedState

```csharp
internal static void InitializeThreadExtendedState(byte* stateVirt)
```

Initializes an x86_64 FXSAVE/XSAVE state buffer with default FCW and MXCSR masks.

| Parameter | Description |
| --- | --- |
| `stateVirt` | Higher-half virtual address of the zeroed 4 KB state page. |

### ComputeInitialUserStackPointer

```csharp
internal static ulong ComputeInitialUserStackPointer(ulong stackTop)
```

Computes the SysV/Windows x86_64 initial Ring-3 RSP (16-byte aligned minus 8-byte return slot).

| Parameter | Description |
| --- | --- |
| `stackTop` | Page-aligned upper boundary of the thread stack. |

**Returns** Initial RSP for entry into Ring 3.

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

Initializes an x86_64 user thread's [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-TrapFrame) context.

| Parameter | Description |
| --- | --- |
| `context` | Target thread context. |
| `entryRip` | Initial Ring-3 RIP. |
| `initialRsp` | Initial Ring-3 RSP. |
| `arg0` | Initial RDI value. |
| `arg1` | Initial RSI value. |
| `argR14` | Initial R14 value. |

### SetThreadWakeupResult

```csharp
internal static void SetThreadWakeupResult(
    TrapFrame* context,
    KernelStatus status,
    ulong signaledIndex
)
```

Stores WaitSetWait wakeup status and signaled index in RAX and RDX.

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

Populates an x86_64 thread's resume [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-TrapFrame) from a [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Tasks-SyscallFrame).

| Parameter | Description |
| --- | --- |
| `context` | Target thread context. |
| `frame` | Active syscall register frame. |
| `returnStatus` | Default status stored in RAX when resumed. |

### SaveThreadExtendedState

```csharp
internal static void SaveThreadExtendedState(
    ThreadControlBlock* thread,
    byte* savedVolatileSimd
)
```

Saves x87/SSE/AVX and FS/GS bases into `thread`.

| Parameter | Description |
| --- | --- |
| `thread` | Target thread control block. |
| `savedVolatileSimd` | Optional pointer to 96 bytes holding saved caller XMM0..XMM5 lanes. |

### RestoreThreadExtendedState

```csharp
internal static void RestoreThreadExtendedState(ThreadControlBlock* thread)
```

Restores x87/SSE/AVX and FS/GS bases from `thread`.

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

Emulates unprivileged Ring-3 RDFSBASE/RDGSBASE/WRFSBASE/WRGSBASE on baseline x86-64-v1 CPUs without CR4.FSGSBASE.

| Parameter | Description |
| --- | --- |
| `task` | Active user task. |
| `thread` | Active user thread. |
| `frame` | Mutable Ring-3 trap frame. |

**Returns** True when a valid FSGSBASE instruction was emulated and RIP was advanced.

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

Extracts normalized fault vector, error code, RIP, and CR2 address from an x86_64 [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-TrapFrame).

| Parameter | Description |
| --- | --- |
| `frame` | Captured Ring-3 exception frame. |
| `faultKind` | Receives the x86_64 exception vector. |
| `extraCode` | Receives the x86_64 hardware error code. |
| `faultRip` | Receives the faulting RIP. |
| `faultAddress` | Receives CR2 when vector is 14 (#PF), or 0. |

### PopulateFrozenSnapshotRegisters

```csharp
internal static void PopulateFrozenSnapshotRegisters(
    TrapFrame* frame,
    FrozenRegisterState* dst
)
```

Copies the 22-qword x86_64 [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-TrapFrame) directly into [`FrozenRegisterState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Ipc-FrozenRegisterState).

| Parameter | Description |
| --- | --- |
| `frame` | Source x86_64 trap frame. |
| `dst` | Destination 176-byte portable snapshot register block. |

### SerialWrite

```csharp
internal static void SerialWrite(string text)
```

Writes an ASCII string to COM1 serial output.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string to emit. |

### SerialWriteLine

```csharp
internal static void SerialWriteLine(string text)
```

Writes an ASCII line terminated by CRLF to COM1 serial output.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string line. |

### SerialWriteHex

```csharp
internal static void SerialWriteHex(ulong value)
```

Writes a 64-bit unsigned integer as 0x-prefixed hexadecimal to COM1.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteDec

```csharp
internal static void SerialWriteDec(ulong value)
```

Writes a 64-bit unsigned integer in base 10 to COM1.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteAsciiBuffer

```csharp
internal static void SerialWriteAsciiBuffer(byte* buffer, int length)
```

Writes a raw ASCII byte buffer directly to COM1.

| Parameter | Description |
| --- | --- |
| `buffer` | Pointer to ASCII bytes. |
| `length` | Number of bytes to emit. |

### TryReadSerialByte

```csharp
internal static bool TryReadSerialByte(out byte value)
```

Attempts a non-blocking single-byte read from COM1.

| Parameter | Description |
| --- | --- |
| `value` | Receives the dequeued byte on success, or 0 otherwise. |

**Returns** True when a byte was read from COM1.

### SerialWriteByteUnlocked

```csharp
internal static void SerialWriteByteUnlocked(byte value)
```

Writes a single byte directly to COM1 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | Byte to emit. |

### SerialWriteUnlocked

```csharp
internal static void SerialWriteUnlocked(string text)
```

Writes an ASCII string directly to COM1 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string to emit. |

### SerialWriteLineUnlocked

```csharp
internal static void SerialWriteLineUnlocked(string text)
```

Writes an ASCII line terminated by CRLF directly to COM1 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string line to emit. |

### SerialWriteDecUnlocked

```csharp
internal static void SerialWriteDecUnlocked(ulong value)
```

Writes a 64-bit unsigned integer in base 10 directly to COM1 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

### SerialWriteHexUnlocked

```csharp
internal static void SerialWriteHexUnlocked(ulong value)
```

Writes a 64-bit unsigned integer in uppercase hexadecimal directly to COM1 while the caller holds the serial lock.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to format. |

## Private members

### TryExecuteAcpiS5SoftOff

```csharp
private static void TryExecuteAcpiS5SoftOff()
```

Attempts a hardware ACPI S5 soft power-off using parsed FADT PM1a/PM1b or HW-Reduced SLEEP_CONTROL_REG registers.

### GetTrapFrameGpr

```csharp
private static ulong GetTrapFrameGpr(TrapFrame* frame, int regIndex)
```

Reads one x86_64 GPR slot (0..15) from `frame`.

| Parameter | Description |
| --- | --- |
| `frame` | Target Ring-3 interrupt frame. |
| `regIndex` | Architectural x86_64 register encoding (0=RAX .. 15=R15). |

**Returns** 64-bit register value.

### SetTrapFrameGpr

```csharp
private static void SetTrapFrameGpr(TrapFrame* frame, int regIndex, ulong value)
```

Writes one x86_64 GPR slot (0..15) in `frame`.

| Parameter | Description |
| --- | --- |
| `frame` | Target Ring-3 interrupt frame. |
| `regIndex` | Architectural x86_64 register encoding (0=RAX .. 15=R15). |
| `value` | 64-bit value to store. |
