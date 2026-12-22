[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.CpuNative`

**Declared access** `internal`

Declares direct native imports resolved against the ARM64 boot_trap_arm64.S assembly object.

## Internal members

[ReadCr3](#readcr3) / [WriteCr3](#writecr3) / [Invlpg](#invlpg) / [TlbiAllIs](#tlbiallis) / [TlbiAsidLocal](#tlbiasidlocal) / [TlbiAsidIs](#tlbiasidis) / [SyncInstructionCachePage](#syncinstructioncachepage) / [CleanInvalidateCacheLine](#cleaninvalidatecacheline) / [DropToEl1AndActivatePaging](#droptoel1andactivatepaging) / [LoadVbarEl1](#loadvbarel1) / [ReadTpidrEl1](#readtpidrel1) / [WriteTpidrEl1](#writetpidrel1) / [ReadTpidrEl0](#readtpidrel0) / [WriteTpidrEl0](#writetpidrel0) / [ReadTpidrRoEl0](#readtpidrroel0) / [WriteTpidrRoEl0](#writetpidrroel0) / [ReadIdAa64Mmfr0](#readidaa64mmfr0) / [ReadIdAa64Pfr0](#readidaa64pfr0) / [ReadIdAa64Isar0](#readidaa64isar0) / [TryRndr64](#tryrndr64) / [ReadMpidr](#readmpidr) / [Rdtsc](#rdtsc) / [ReadCntfrq](#readcntfrq) / [WriteCntpTimer](#writecntptimer) / [InitGicV3CpuInterface](#initgicv3cpuinterface) / [ReadIccIar1](#readicciar1) / [WriteIccEoir1](#writeicceoir1) / [WriteIccSgi1r](#writeiccsgi1r) / [PsciCall](#pscicall) / [GetApEntryPhys](#getapentryphys) / [GetApHandoffBlock](#getaphandoffblock) / [SaveFpSimd](#savefpsimd) / [RestoreFpSimd](#restorefpsimd) / [ReadRsp](#readrsp) / [GetCurrentRip](#getcurrentrip) / [GetImageBase](#getimagebase) / [GetCapTrampolineStart](#getcaptrampolinestart) / [GetCapTrampolineEnd](#getcaptrampolineend) / [JumpToHigherHalf](#jumptohigherhalf) / [DispatchThread](#dispatchthread) / [ReturnToCpuScheduler](#returntocpuscheduler) / [SaveAndDisableIrqs](#saveanddisableirqs) / [RestoreIrqs](#restoreirqs) / [EnableIrqs](#enableirqs) / [EnableIrqsAndHaltOnce](#enableirqsandhaltonce) / [HaltLoop](#haltloop) / [SpinPause](#spinpause) / [Tzcnt64](#tzcnt64) / [ZeroPage4K](#zeropage4k) / [AtomicFetchAddU32](#atomicfetchaddu32) / [AtomicCompareExchangeU32](#atomiccompareexchangeu32) / [AtomicOrU64](#atomicoru64) / [AtomicAndU64](#atomicandu64) / [VolatileReadU8](#volatilereadu8) / [VolatileReadU16](#volatilereadu16) / [VolatileReadU32](#volatilereadu32) / [VolatileReadU64](#volatilereadu64) / [VolatileWriteU8](#volatilewriteu8) / [VolatileWriteU16](#volatilewriteu16) / [VolatileWriteU32](#volatilewriteu32) / [VolatileWriteU64](#volatilewriteu64)

### ReadCr3

```csharp
internal static ulong ReadCr3()
```

Reads the physical address of the active EL0 translation table root (TTBR0_EL1).

**Returns** Current TTBR0_EL1 physical base address.

### WriteCr3

```csharp
internal static void WriteCr3(ulong ttbr0Phys)
```

Loads `ttbr0Phys` into TTBR0_EL1 with full synchronization and local TLB invalidation.

| Parameter | Description |
| --- | --- |
| `ttbr0Phys` | 4 KB-aligned physical address of the translation table root. |

### Invlpg

```csharp
internal static void Invlpg(ulong virtAddr)
```

Invalidates a single virtual page translation across the Inner Shareable domain via TLBI VALE1IS.

| Parameter | Description |
| --- | --- |
| `virtAddr` | 4 KB-aligned virtual address to invalidate. |

### TlbiAllIs

```csharp
internal static void TlbiAllIs()
```

Invalidates all EL1 and EL0 TLB entries across the Inner Shareable domain via TLBI VMALLE1IS.

### TlbiAsidLocal

```csharp
internal static void TlbiAsidLocal(ulong asidShifted48)
```

Invalidates all EL1 and EL0 TLB entries matching the ASID in bits \[63:48\] on the local PE via TLBI ASIDE1.

| Parameter | Description |
| --- | --- |
| `asidShifted48` | ASID value pre-shifted into bits \[63:48\]. |

### TlbiAsidIs

```csharp
internal static void TlbiAsidIs(ulong asidShifted48)
```

Invalidates all EL1 and EL0 TLB entries matching the ASID in bits \[63:48\] across the Inner Shareable domain via TLBI ASIDE1IS.

| Parameter | Description |
| --- | --- |
| `asidShifted48` | ASID value pre-shifted into bits \[63:48\]. |

### SyncInstructionCachePage

```csharp
internal static void SyncInstructionCachePage(ulong virtAddr)
```

Cleans a 4 KB page to the Point of Unification and invalidates the instruction cache across all cores.

| Parameter | Description |
| --- | --- |
| `virtAddr` | 4 KB-aligned virtual address of the executable page. |

### CleanInvalidateCacheLine

```csharp
internal static void CleanInvalidateCacheLine(ulong virtAddr)
```

Cleans and invalidates one cache line to the Point of Coherency via DC CIVAC.

| Parameter | Description |
| --- | --- |
| `virtAddr` | Virtual address inside the target cache line. |

### DropToEl1AndActivatePaging

```csharp
internal static void DropToEl1AndActivatePaging(
    ulong mair,
    ulong tcr,
    ulong rootPhys,
    ulong sctlr
)
```

Drops from EL2 to EL1h if needed, configures MAIR_EL1, TCR_EL1, TTBR0_EL1, TTBR1_EL1, and activates SCTLR_EL1.

| Parameter | Description |
| --- | --- |
| `mair` | MAIR_EL1 attribute table value. |
| `tcr` | TCR_EL1 translation control value. |
| `rootPhys` | 4 KB physical address of the kernel root translation table. |
| `sctlr` | Target SCTLR_EL1 value with MMU and caches enabled. |

### LoadVbarEl1

```csharp
internal static void LoadVbarEl1()
```

Installs the ARM64 EL1 exception vector table address in VBAR_EL1.

### ReadTpidrEl1

```csharp
internal static ulong ReadTpidrEl1()
```

Reads the current processor's per-CPU pointer from TPIDR_EL1.

**Returns** Higher-half pointer to [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData).

### WriteTpidrEl1

```csharp
internal static void WriteTpidrEl1(ulong value)
```

Writes the current processor's per-CPU pointer into TPIDR_EL1.

| Parameter | Description |
| --- | --- |
| `value` | Higher-half pointer to [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData). |

### ReadTpidrEl0

```csharp
internal static ulong ReadTpidrEl0()
```

Reads the current EL0 thread pointer register TPIDR_EL0.

**Returns** Current 64-bit TPIDR_EL0 value.

### WriteTpidrEl0

```csharp
internal static void WriteTpidrEl0(ulong value)
```

Writes the EL0 thread pointer register TPIDR_EL0.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to load into TPIDR_EL0. |

### ReadTpidrRoEl0

```csharp
internal static ulong ReadTpidrRoEl0()
```

Reads the read-only EL0 thread pointer register TPIDRRO_EL0.

**Returns** Current 64-bit TPIDRRO_EL0 value.

### WriteTpidrRoEl0

```csharp
internal static void WriteTpidrRoEl0(ulong value)
```

Writes the read-only EL0 thread pointer register TPIDRRO_EL0.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit value to load into TPIDRRO_EL0. |

### ReadIdAa64Mmfr0

```csharp
internal static ulong ReadIdAa64Mmfr0()
```

Reads the architectural memory model feature register ID_AA64MMFR0_EL1.

**Returns** Raw ID_AA64MMFR0_EL1 register value.

### ReadIdAa64Pfr0

```csharp
internal static ulong ReadIdAa64Pfr0()
```

Reads the architectural processor feature register ID_AA64PFR0_EL1.

**Returns** Raw ID_AA64PFR0_EL1 register value.

### ReadIdAa64Isar0

```csharp
internal static ulong ReadIdAa64Isar0()
```

Reads the architectural instruction set attribute register ID_AA64ISAR0_EL1.

**Returns** Raw ID_AA64ISAR0_EL1 register value.

### TryRndr64

```csharp
internal static uint TryRndr64(ulong* outValue)
```

Attempts to read one 64-bit hardware random value via ARMv8.5-RNG RNDR when FEAT_RNG is present.

| Parameter | Description |
| --- | --- |
| `outValue` | Pointer receiving the 64-bit hardware random word on success. |

**Returns** Non-zero when RNDR succeeded, or 0 on retry exhaustion.

### ReadMpidr

```csharp
internal static ulong ReadMpidr()
```

Reads the current processor's MPIDR_EL1 affinity identifier.

**Returns** Raw MPIDR_EL1 value.

### Rdtsc

```csharp
internal static ulong Rdtsc()
```

Reads the monotonic ARM Generic Timer physical counter CNTPCT_EL0.

**Returns** Current 64-bit counter tick value.

### ReadCntfrq

```csharp
internal static ulong ReadCntfrq()
```

Reads the ARM Generic Timer frequency register CNTFRQ_EL0 in Hertz.

**Returns** Counter frequency in Hertz.

### WriteCntpTimer

```csharp
internal static void WriteCntpTimer(ulong cval, ulong ctl)
```

Programs the EL1 physical timer compare register CNTP_CVAL_EL0 and control register CNTP_CTL_EL0.

| Parameter | Description |
| --- | --- |
| `cval` | Absolute counter deadline written to CNTP_CVAL_EL0. |
| `ctl` | Control flags written to CNTP_CTL_EL0 (1 = enable unmasked, 2 = masked/disabled). |

### InitGicV3CpuInterface

```csharp
internal static void InitGicV3CpuInterface()
```

Configures GICv3 CPU system register interface (ICC_SRE_EL1, ICC_PMR_EL1, ICC_BPR1_EL1, ICC_IGRPEN1_EL1).

### ReadIccIar1

```csharp
internal static uint ReadIccIar1()
```

Acknowledges the highest-priority pending GICv3 Group-1 interrupt by reading ICC_IAR1_EL1.

**Returns** Raw 32-bit GIC interrupt identifier (1023 indicates spurious).

### WriteIccEoir1

```csharp
internal static void WriteIccEoir1(uint intId)
```

Signals end-of-interrupt to the GICv3 CPU interface by writing ICC_EOIR1_EL1.

| Parameter | Description |
| --- | --- |
| `intId` | Interrupt identifier previously returned by [`CpuNative.ReadIccIar1`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuNative#readicciar1). |

### WriteIccSgi1r

```csharp
internal static void WriteIccSgi1r(ulong sgiValue)
```

Generates a GICv3 Group-1 Software Generated Interrupt by writing ICC_SGI1R_EL1.

| Parameter | Description |
| --- | --- |
| `sgiValue` | Encoded ICC_SGI1R_EL1 routing and INTID word. |

### PsciCall

```csharp
internal static long PsciCall(
    uint useHvc,
    ulong funcId,
    ulong arg1,
    ulong arg2,
    ulong arg3
)
```

Invokes a PSCI firmware call via HVC #0 or SMC #0.

| Parameter | Description |
| --- | --- |
| `useHvc` | Non-zero to execute HVC #0, or 0 to execute SMC #0. |
| `funcId` | PSCI function identifier in X0. |
| `arg1` | First PSCI argument in X1. |
| `arg2` | Second PSCI argument in X2. |
| `arg3` | Third PSCI argument in X3. |

**Returns** Signed PSCI return status from X0.

### GetApEntryPhys

```csharp
internal static ulong GetApEntryPhys()
```

Returns the physical link address of the secondary-CPU PSCI entry trampoline inside BOOTAA64.EFI.

**Returns** Physical entry address passed to PSCI CPU_ON.

### GetApHandoffBlock

```csharp
internal static ulong* GetApHandoffBlock()
```

Returns the virtual address of the 64-byte secondary-CPU bring-up handoff block read by AsmApEntry.

**Returns** Pointer to the secondary-CPU handoff block.

### SaveFpSimd

```csharp
internal static void SaveFpSimd(void* area)
```

Saves all 32 128-bit FP/SIMD registers Q0..Q31, FPCR, and FPSR into `area`.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to a 16-byte-aligned 4 KB per-thread state page. |

### RestoreFpSimd

```csharp
internal static void RestoreFpSimd(void* area)
```

Restores all 32 128-bit FP/SIMD registers Q0..Q31, FPCR, and FPSR from `area`.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to a 16-byte-aligned 4 KB per-thread state page. |

### ReadRsp

```csharp
internal static ulong ReadRsp()
```

Returns the current stack pointer SP.

**Returns** Current 64-bit SP value.

### GetCurrentRip

```csharp
internal static ulong GetCurrentRip()
```

Returns the current program counter PC.

**Returns** Current 64-bit PC value.

### GetImageBase

```csharp
internal static ulong GetImageBase()
```

Returns the PE32+ image base address of BOOTAA64.EFI via __ImageBase.

**Returns** Virtual or physical load base of BOOTAA64.EFI.

### GetCapTrampolineStart

```csharp
internal static ulong GetCapTrampolineStart()
```

Returns the start address of the sealed Ring-3 ARM64 SVC trampoline code.

**Returns** Start address of AsmCapTrampolineStart.

### GetCapTrampolineEnd

```csharp
internal static ulong GetCapTrampolineEnd()
```

Returns the exclusive end address of the sealed Ring-3 ARM64 SVC trampoline code.

**Returns** End address of AsmCapTrampolineEnd.

### JumpToHigherHalf

```csharp
internal static void JumpToHigherHalf(ulong newSp, ulong continuation)
```

Switches SP permanently to `newSp` and branches to `continuation`.

| Parameter | Description |
| --- | --- |
| `newSp` | 16-byte-aligned higher-half kernel stack top. |
| `continuation` | Higher-half entry point address. |

### DispatchThread

```csharp
internal static int DispatchThread(TrapFrame* frame, ulong taskRootPhys)
```

Dispatches a Ring-3 thread by switching TTBR0_EL1 to `taskRootPhys` and executing ERET to EL0.

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the thread's saved [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame). |
| `taskRootPhys` | Physical address of the task's EL0 root translation table. |

**Returns** Integer `ThreadRunOutcome` returned via [`CpuNative.ReturnToCpuScheduler`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuNative#returntocpuscheduler).

### ReturnToCpuScheduler

```csharp
internal static void ReturnToCpuScheduler(int outcome, ulong kernelRootPhys)
```

Switches TTBR0_EL1 back to `kernelRootPhys` and unwinds directly to [`CpuNative.DispatchThread`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuNative#dispatchthread).

| Parameter | Description |
| --- | --- |
| `outcome` | Integer `ThreadRunOutcome` returned to the scheduler. |
| `kernelRootPhys` | Physical address of the kernel root translation table. |

### SaveAndDisableIrqs

```csharp
internal static ulong SaveAndDisableIrqs()
```

Saves current DAIF interrupt mask and masks IRQ/FIQ on the current processor.

**Returns** Previous DAIF register value.

### RestoreIrqs

```csharp
internal static void RestoreIrqs(ulong savedDaif)
```

Restores DAIF interrupt mask state from `savedDaif`.

| Parameter | Description |
| --- | --- |
| `savedDaif` | Previously saved DAIF value. |

### EnableIrqs

```csharp
internal static void EnableIrqs()
```

Unmasks IRQ on the current processor (MSR DAIFCLR, #2).

### EnableIrqsAndHaltOnce

```csharp
internal static void EnableIrqsAndHaltOnce()
```

Unmasks IRQ, waits for one interrupt via WFI, and re-masks IRQ before returning.

### HaltLoop

```csharp
internal static void HaltLoop()
```

Disables interrupts and halts forever in a WFI loop.

### SpinPause

```csharp
internal static void SpinPause()
```

Emits an ARM64 YIELD hint inside spin-wait loops.

### Tzcnt64

```csharp
internal static int Tzcnt64(ulong value)
```

Returns the count of trailing zero bits (0..63) in `value` using RBIT + CLZ.

| Parameter | Description |
| --- | --- |
| `value` | Non-zero 64-bit value. |

**Returns** Zero-based index of the lowest set bit.

### ZeroPage4K

```csharp
internal static void ZeroPage4K(ulong virtAddr)
```

Zeroes a 4 KB page at `virtAddr` using paired 16-byte STP stores.

| Parameter | Description |
| --- | --- |
| `virtAddr` | 4 KB-aligned writable virtual address. |

### AtomicFetchAddU32

```csharp
internal static uint AtomicFetchAddU32(uint* target, uint value)
```

Atomically adds `value` to `target` using LDXR/STLXR and returns the prior value.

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

Atomically compares and exchanges a 32-bit value using LDAXR/STLXR.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit target. |
| `newValue` | Replacement value. |
| `expected` | Expected original value. |

**Returns** Original 32-bit value observed.

### AtomicOrU64

```csharp
internal static void AtomicOrU64(ulong* target, ulong mask)
```

Atomically ORs `mask` into a 64-bit word using LDAXR/STLXR.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit target. |
| `mask` | Bitmask to set. |

### AtomicAndU64

```csharp
internal static void AtomicAndU64(ulong* target, ulong mask)
```

Atomically ANDs `mask` into a 64-bit word using LDAXR/STLXR.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit target. |
| `mask` | Bitmask to preserve. |

### VolatileReadU8

```csharp
internal static byte VolatileReadU8(byte* addr)
```

Performs a volatile 8-bit load with acquire ordering (LDARB).

| Parameter | Description |
| --- | --- |
| `addr` | Byte pointer. |

**Returns** Loaded byte.

### VolatileReadU16

```csharp
internal static ushort VolatileReadU16(ushort* addr)
```

Performs a volatile 16-bit load with acquire ordering (LDARH).

| Parameter | Description |
| --- | --- |
| `addr` | 16-bit pointer. |

**Returns** Loaded 16-bit value.

### VolatileReadU32

```csharp
internal static uint VolatileReadU32(uint* addr)
```

Performs a volatile 32-bit load with acquire ordering (LDAR).

| Parameter | Description |
| --- | --- |
| `addr` | 32-bit pointer. |

**Returns** Loaded 32-bit value.

### VolatileReadU64

```csharp
internal static ulong VolatileReadU64(ulong* addr)
```

Performs a volatile 64-bit load with acquire ordering (LDAR).

| Parameter | Description |
| --- | --- |
| `addr` | 64-bit pointer. |

**Returns** Loaded 64-bit value.

### VolatileWriteU8

```csharp
internal static void VolatileWriteU8(byte* addr, byte value)
```

Performs a volatile 8-bit store with release ordering (STLRB).

| Parameter | Description |
| --- | --- |
| `addr` | Byte pointer. |
| `value` | Byte value to store. |

### VolatileWriteU16

```csharp
internal static void VolatileWriteU16(ushort* addr, ushort value)
```

Performs a volatile 16-bit store with release ordering (STLRH).

| Parameter | Description |
| --- | --- |
| `addr` | 16-bit pointer. |
| `value` | 16-bit value to store. |

### VolatileWriteU32

```csharp
internal static void VolatileWriteU32(uint* addr, uint value)
```

Performs a volatile 32-bit store with release ordering (STLR).

| Parameter | Description |
| --- | --- |
| `addr` | 32-bit pointer. |
| `value` | 32-bit value to store. |

### VolatileWriteU64

```csharp
internal static void VolatileWriteU64(ulong* addr, ulong value)
```

Performs a volatile 64-bit store with release ordering (STLR).

| Parameter | Description |
| --- | --- |
| `addr` | 64-bit pointer. |
| `value` | 64-bit value to store. |
