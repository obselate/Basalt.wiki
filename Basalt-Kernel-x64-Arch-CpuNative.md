[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.CpuNative`

**Declared access** `internal`

Declares direct native imports resolved against the x86_64 boot_trap.S assembly object.

## Internal members

[OutByte](#outbyte) / [InByte](#inbyte) / [OutWord](#outword) / [InWord](#inword) / [InDword](#indword) / [Rdtsc](#rdtsc) / [CpuId](#cpuid) / [ReadCr0](#readcr0) / [WriteCr0](#writecr0) / [ReadCr2](#readcr2) / [ReadCr3](#readcr3) / [WriteCr3](#writecr3) / [ReadCr4](#readcr4) / [WriteCr4](#writecr4) / [ReadMsr](#readmsr) / [WriteMsr](#writemsr) / [ReadRsp](#readrsp) / [GetCurrentRip](#getcurrentrip) / [Invlpg](#invlpg) / [Invpcid](#invpcid) / [ZeroPage4K](#zeropage4k) / [SaveAndDisableIrqs](#saveanddisableirqs) / [RestoreIrqs](#restoreirqs) / [AtomicFetchAddU32](#atomicfetchaddu32) / [AtomicCompareExchangeU32](#atomiccompareexchangeu32) / [VolatileReadU8](#volatilereadu8) / [VolatileWriteU8](#volatilewriteu8) / [VolatileReadU16](#volatilereadu16) / [VolatileWriteU16](#volatilewriteu16) / [VolatileReadU32](#volatilereadu32) / [VolatileWriteU32](#volatilewriteu32) / [VolatileReadU64](#volatilereadu64) / [VolatileWriteU64](#volatilewriteu64) / [Clflush](#clflush) / [ClflushLegacy](#clflushlegacy) / [EnableIrqsAndHaltOnce](#enableirqsandhaltonce) / [AtomicOrU64](#atomicoru64) / [AtomicAndU64](#atomicandu64) / [SpinPause](#spinpause) / [Tzcnt64](#tzcnt64) / [Xsetbv](#xsetbv) / [ReadFsBase](#readfsbase) / [WriteFsBase](#writefsbase) / [RestoreXmm0To5](#restorexmm0to5) / [XsaveWithXmm](#xsavewithxmm) / [XsaveOptWithXmm](#xsaveoptwithxmm) / [Xsave](#xsave) / [XsaveOpt](#xsaveopt) / [Xrstor](#xrstor) / [FxsaveWithXmm](#fxsavewithxmm) / [Fxsave](#fxsave) / [Fxrstor](#fxrstor) / [GetCurrentCpuLocal](#getcurrentcpulocal) / [JumpToHigherHalf](#jumptohigherhalf) / [LoadGdtAndSegments](#loadgdtandsegments) / [LoadIdt](#loadidt) / [GetImageBase](#getimagebase) / [GetIsrStubTable](#getisrstubtable) / [GetSyscallEntryAddr](#getsyscallentryaddr) / [GetCapTrampolineStart](#getcaptrampolinestart) / [GetCapTrampolineEnd](#getcaptrampolineend) / [GetKptiTextStart](#getkptitextstart) / [GetKptiTextEnd](#getkptitextend) / [DispatchThread](#dispatchthread) / [ReturnToCpuScheduler](#returntocpuscheduler) / [GetApTrampolineStart](#getaptrampolinestart) / [GetApTrampolineEnd](#getaptrampolineend) / [GetApTrampolinePm32Offset](#getaptrampolinepm32offset) / [GetApTrampolineLm64Offset](#getaptrampolinelm64offset) / [QemuExit](#qemuexit) / [HaltLoop](#haltloop) / [TryRdRand64](#tryrdrand64) / [TryRdSeed64](#tryrdseed64)

### OutByte

```csharp
internal static void OutByte(ushort port, byte value)
```

Writes a byte to an x86 I/O port.

| Parameter | Description |
| --- | --- |
| `port` | 16-bit I/O port address. |
| `value` | Byte value to emit. |

### InByte

```csharp
internal static byte InByte(ushort port)
```

Reads a byte from an x86 I/O port.

| Parameter | Description |
| --- | --- |
| `port` | 16-bit I/O port address. |

**Returns** The byte read from `port`.

### OutWord

```csharp
internal static void OutWord(ushort port, ushort value)
```

Writes a 16-bit unsigned integer to an x86 I/O port such as ACPI PM1a_CNT_BLK.

| Parameter | Description |
| --- | --- |
| `port` | 16-bit I/O port address. |
| `value` | 16-bit value to emit. |

### InWord

```csharp
internal static ushort InWord(ushort port)
```

Reads a 16-bit unsigned integer from an x86 I/O port.

| Parameter | Description |
| --- | --- |
| `port` | 16-bit I/O port address. |

**Returns** The 16-bit value read from `port`.

### InDword

```csharp
internal static uint InDword(ushort port)
```

Reads a 32-bit unsigned integer from an x86 I/O port such as the ACPI FADT PM timer.

| Parameter | Description |
| --- | --- |
| `port` | 16-bit I/O port address. |

**Returns** The 32-bit value read from `port`.

### Rdtsc

```csharp
internal static ulong Rdtsc()
```

Reads the serialized 64-bit Time Stamp Counter via LFENCE and RDTSC.

**Returns** Current 64-bit TSC tick count.

### CpuId

```csharp
internal static void CpuId(uint leaf, uint subleaf, uint* regs4)
```

Executes the CPUID instruction for a leaf and subleaf.

| Parameter | Description |
| --- | --- |
| `leaf` | EAX leaf selector. |
| `subleaf` | ECX subleaf selector. |
| `regs4` | Pointer to four 32-bit unsigned integers receiving EAX, EBX, ECX, and EDX. |

### ReadCr0

```csharp
internal static ulong ReadCr0()
```

Reads the current CR0 control register value.

**Returns** The 64-bit CR0 register value.

### WriteCr0

```csharp
internal static void WriteCr0(ulong value)
```

Writes a new value to the CR0 control register.

| Parameter | Description |
| --- | --- |
| `value` | The 64-bit CR0 value to install. |

### ReadCr2

```csharp
internal static ulong ReadCr2()
```

Reads the CR2 page-fault linear address register.

**Returns** The faulting virtual address stored in CR2.

### ReadCr3

```csharp
internal static ulong ReadCr3()
```

Reads the current CR3 page-directory base register.

**Returns** The physical PML4 address stored in CR3.

### WriteCr3

```csharp
internal static void WriteCr3(ulong value)
```

Loads a new PML4 physical base into CR3, flushing non-global TLB entries.

| Parameter | Description |
| --- | --- |
| `value` | The 4 KB-aligned PML4 physical address. |

### ReadCr4

```csharp
internal static ulong ReadCr4()
```

Reads the current CR4 control register value.

**Returns** The 64-bit CR4 register value.

### WriteCr4

```csharp
internal static void WriteCr4(ulong value)
```

Writes a new value to the CR4 control register.

| Parameter | Description |
| --- | --- |
| `value` | The 64-bit CR4 value to install. |

### ReadMsr

```csharp
internal static ulong ReadMsr(uint msr)
```

Reads a 64-bit Model-Specific Register using RDMSR.

| Parameter | Description |
| --- | --- |
| `msr` | The 32-bit MSR address. |

**Returns** The 64-bit value read from the MSR.

### WriteMsr

```csharp
internal static void WriteMsr(uint msr, ulong value)
```

Writes a 64-bit Model-Specific Register using WRMSR.

| Parameter | Description |
| --- | --- |
| `msr` | The 32-bit MSR address. |
| `value` | The 64-bit value to write. |

### ReadRsp

```csharp
internal static ulong ReadRsp()
```

Reads the current stack pointer (RSP).

**Returns** The current RSP value.

### GetCurrentRip

```csharp
internal static ulong GetCurrentRip()
```

Returns the caller instruction pointer (RIP) from the current return slot.

**Returns** The active caller RIP address.

### Invlpg

```csharp
internal static void Invlpg(ulong vaddr)
```

Invalidates a single virtual address from the CPU TLB using INVLPG.

| Parameter | Description |
| --- | --- |
| `vaddr` | The virtual address to invalidate. |

### Invpcid

```csharp
internal static void Invpcid(ulong invType, ulong pcid, ulong vaddr)
```

Executes the x86_64 INVPCID instruction for the given invalidation type, 12-bit PCID, and linear address.

| Parameter | Description |
| --- | --- |
| `invType` | INVPCID type (0 = single address, 1 = single context, 2 = all contexts including globals, 3 = all contexts retaining globals). |
| `pcid` | 12-bit Process Context Identifier placed in descriptor bits \[11:0\]. |
| `vaddr` | Linear address placed in descriptor bits \[127:64\] for type 0. |

### ZeroPage4K

```csharp
internal static void ZeroPage4K(ulong virtAddr)
```

Zero-fills a 4 KB-aligned page at `virtAddr` using hardware REP STOSQ.

| Parameter | Description |
| --- | --- |
| `virtAddr` | Virtual address of the 4 KB page to zero. |

### SaveAndDisableIrqs

```csharp
internal static ulong SaveAndDisableIrqs()
```

Saves RFLAGS and disables maskable interrupts via CLI.

**Returns** The RFLAGS value prior to CLI.

### RestoreIrqs

```csharp
internal static void RestoreIrqs(ulong savedFlags)
```

Restores the interrupt flag (IF) when set in `savedFlags`.

| Parameter | Description |
| --- | --- |
| `savedFlags` | Previously captured RFLAGS value. |

### AtomicFetchAddU32

```csharp
internal static uint AtomicFetchAddU32(uint* target, uint value)
```

Atomically adds `value` to a 32-bit unsigned integer via LOCK XADD.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit counter. |
| `value` | Addend value. |

**Returns** The previous 32-bit value prior to addition.

### AtomicCompareExchangeU32

```csharp
internal static uint AtomicCompareExchangeU32(
    uint* target,
    uint newValue,
    uint expected
)
```

Atomically compares and exchanges a 32-bit unsigned integer via LOCK CMPXCHG.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit memory location. |
| `newValue` | Replacement value stored when equal to `expected`. |
| `expected` | Expected prior value. |

**Returns** The original value observed at `target`.

### VolatileReadU8

```csharp
internal static byte VolatileReadU8(byte* target)
```

Performs a non-hoistable volatile 8-bit memory load.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 8-bit memory location. |

**Returns** The 8-bit value loaded from memory.

### VolatileWriteU8

```csharp
internal static void VolatileWriteU8(byte* target, byte value)
```

Performs a non-hoistable volatile 8-bit memory store.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 8-bit memory location. |
| `value` | The 8-bit value to store. |

### VolatileReadU16

```csharp
internal static ushort VolatileReadU16(ushort* target)
```

Performs a non-hoistable volatile 16-bit memory load.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 16-bit memory location. |

**Returns** The 16-bit value loaded from memory.

### VolatileWriteU16

```csharp
internal static void VolatileWriteU16(ushort* target, ushort value)
```

Performs a non-hoistable volatile 16-bit memory store.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 16-bit memory location. |
| `value` | The 16-bit value to store. |

### VolatileReadU32

```csharp
internal static uint VolatileReadU32(uint* target)
```

Performs a non-hoistable volatile 32-bit memory load.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit memory location. |

**Returns** The 32-bit value loaded from memory.

### VolatileWriteU32

```csharp
internal static void VolatileWriteU32(uint* target, uint value)
```

Performs a non-hoistable volatile 32-bit memory store.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 32-bit memory location. |
| `value` | The 32-bit value to store. |

### VolatileReadU64

```csharp
internal static ulong VolatileReadU64(ulong* target)
```

Performs a non-hoistable volatile 64-bit memory load.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit memory location. |

**Returns** The 64-bit value loaded from memory.

### VolatileWriteU64

```csharp
internal static void VolatileWriteU64(ulong* target, ulong value)
```

Performs a non-hoistable volatile 64-bit memory store.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit memory location. |
| `value` | The 64-bit value to store. |

### Clflush

```csharp
internal static void Clflush(ulong virtAddr)
```

Flushes a single CPU cache line via CLFLUSHOPT followed by SFENCE for non-coherent IOMMU page tables.

| Parameter | Description |
| --- | --- |
| `virtAddr` | Virtual address inside the cache line to flush. |

### ClflushLegacy

```csharp
internal static void ClflushLegacy(ulong virtAddr)
```

Flushes a single CPU cache line via baseline CLFLUSH followed by SFENCE when CLFLUSHOPT is absent.

| Parameter | Description |
| --- | --- |
| `virtAddr` | Virtual address inside the cache line to flush. |

### EnableIrqsAndHaltOnce

```csharp
internal static void EnableIrqsAndHaltOnce()
```

Enables maskable interrupts, halts for one interrupt wakeup, and clears interrupts on return.

### AtomicOrU64

```csharp
internal static void AtomicOrU64(ulong* target, ulong mask)
```

Atomically ORs `mask` into a 64-bit value via LOCK OR.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit bitmask. |
| `mask` | Bitmask to set. |

### AtomicAndU64

```csharp
internal static void AtomicAndU64(ulong* target, ulong mask)
```

Atomically ANDs `mask` into a 64-bit value via LOCK AND.

| Parameter | Description |
| --- | --- |
| `target` | Pointer to the 64-bit bitmask. |
| `mask` | Bitmask to retain. |

### SpinPause

```csharp
internal static void SpinPause()
```

Emits the x86 PAUSE hint inside spin-wait loops.

### Tzcnt64

```csharp
internal static int Tzcnt64(ulong value)
```

Counts trailing zero bits in a 64-bit unsigned integer using baseline x86-64-v1 BSF.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit bitmask. |

**Returns** Number of trailing zero bits (0..64).

### Xsetbv

```csharp
internal static void Xsetbv(uint xcr, ulong value)
```

Programs an Extended Control Register (such as XCR0) via XSETBV.

| Parameter | Description |
| --- | --- |
| `xcr` | Extended control register index (0 for XCR0). |
| `value` | Feature bitmask to enable. |

### ReadFsBase

```csharp
internal static ulong ReadFsBase()
```

Reads the active FS segment base register using RDFSBASE.

**Returns** Current 64-bit FS base address.

### WriteFsBase

```csharp
internal static void WriteFsBase(ulong value)
```

Writes the active FS segment base register using WRFSBASE.

| Parameter | Description |
| --- | --- |
| `value` | Canonical 64-bit FS base address to install. |

### RestoreXmm0To5

```csharp
internal static void RestoreXmm0To5(byte* savedXmm0To5)
```

Restores XMM0..XMM5 low 128-bit lanes from a 96-byte buffer without disturbing upper YMM bits.

| Parameter | Description |
| --- | --- |
| `savedXmm0To5` | Pointer to 96 bytes holding saved XMM0..XMM5 lanes. |

### XsaveWithXmm

```csharp
internal static void XsaveWithXmm(void* area, byte* savedXmm0To5)
```

Restores XMM0..XMM5 when non-null and immediately executes XSAVE64 into a 64-byte-aligned buffer.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to the XSAVE state buffer. |
| `savedXmm0To5` | Optional pointer to 96 bytes holding Ring-3 XMM0..XMM5 lanes. |

### XsaveOptWithXmm

```csharp
internal static void XsaveOptWithXmm(void* area, byte* savedXmm0To5)
```

Restores XMM0..XMM5 when non-null and immediately executes XSAVEOPT64 into a 64-byte-aligned buffer.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to the XSAVE state buffer. |
| `savedXmm0To5` | Optional pointer to 96 bytes holding Ring-3 XMM0..XMM5 lanes. |

### Xsave

```csharp
internal static void Xsave(void* area)
```

Saves extended processor state into a 64-byte-aligned buffer using XSAVE64.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to the XSAVE state buffer. |

### XsaveOpt

```csharp
internal static void XsaveOpt(void* area)
```

Saves modified extended processor state into a 64-byte-aligned buffer using XSAVEOPT64.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to the XSAVE state buffer. |

### Xrstor

```csharp
internal static void Xrstor(void* area)
```

Restores extended processor state from a 64-byte-aligned buffer using XRSTOR64.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to the XSAVE state buffer. |

### FxsaveWithXmm

```csharp
internal static void FxsaveWithXmm(void* area, byte* savedXmm0To5)
```

Restores XMM0..XMM5 when non-null and saves legacy x87/SSE state using FXSAVE64 on CPUs without XSAVE.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to the 16-byte-aligned 512-byte FXSAVE state buffer. |
| `savedXmm0To5` | Optional pointer to 96 bytes holding Ring-3 XMM0..XMM5 lanes. |

### Fxsave

```csharp
internal static void Fxsave(void* area)
```

Saves legacy x87/SSE state into a 16-byte-aligned 512-byte buffer using FXSAVE64.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to the 512-byte FXSAVE state buffer. |

### Fxrstor

```csharp
internal static void Fxrstor(void* area)
```

Restores legacy x87/SSE state from a 16-byte-aligned 512-byte buffer using FXRSTOR64.

| Parameter | Description |
| --- | --- |
| `area` | Pointer to the 512-byte FXSAVE state buffer. |

### GetCurrentCpuLocal

```csharp
internal static CpuLocalData* GetCurrentCpuLocal()
```

Reads the active core's CpuLocalData pointer directly from gs:\[0\].

**Returns** Higher-half pointer to the current core's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData).

### JumpToHigherHalf

```csharp
internal static void JumpToHigherHalf(
    ulong newHigherHalfRsp,
    ulong higherHalfEntry
)
```

Switches RSP permanently to a higher-half stack and calls a higher-half continuation without returning.

| Parameter | Description |
| --- | --- |
| `newHigherHalfRsp` | Top address of the higher-half boot stack. |
| `higherHalfEntry` | Higher-half function address of the continuation. |

### LoadGdtAndSegments

```csharp
internal static void LoadGdtAndSegments(
    void* gdtr,
    ushort codeSel,
    ushort dataSel,
    ushort tssSel
)
```

Loads the GDTR, reloads CS/DS/ES/SS/FS/GS selectors, and activates the 64-bit TSS.

| Parameter | Description |
| --- | --- |
| `gdtr` | Pointer to the 10-byte GDT descriptor pointer. |
| `codeSel` | Ring-0 code segment selector. |
| `dataSel` | Ring-0 data segment selector. |
| `tssSel` | 64-bit TSS segment selector. |

### LoadIdt

```csharp
internal static void LoadIdt(void* idtr)
```

Loads the IDTR using LIDT.

| Parameter | Description |
| --- | --- |
| `idtr` | Pointer to the 10-byte IDT descriptor pointer. |

### GetImageBase

```csharp
internal static ulong GetImageBase()
```

Returns the linker-provided PE32+ image base address (__ImageBase).

**Returns** The base address of BOOTX64.EFI in memory.

### GetIsrStubTable

```csharp
internal static ulong* GetIsrStubTable()
```

Returns the address of the 256-entry ISR stub pointer table.

**Returns** Pointer to 256 64-bit ISR entry point addresses.

### GetSyscallEntryAddr

```csharp
internal static ulong GetSyscallEntryAddr()
```

Returns the entry point address installed into IA32_LSTAR.

**Returns** The virtual address of the SYSCALL assembly entry stub.

### GetCapTrampolineStart

```csharp
internal static ulong GetCapTrampolineStart()
```

Returns the start address of the sealed Ring-3 capability syscall trampoline machine code.

**Returns** Start address of the trampoline bytes.

### GetCapTrampolineEnd

```csharp
internal static ulong GetCapTrampolineEnd()
```

Returns the exclusive end address of the sealed Ring-3 capability syscall trampoline machine code.

**Returns** End address of the trampoline bytes.

### GetKptiTextStart

```csharp
internal static ulong GetKptiTextStart()
```

Returns the 4 KB-aligned higher-half start address of the minimal KPTI entry and exit text section.

**Returns** Start virtual address of the KPTI entry and exit code region.

### GetKptiTextEnd

```csharp
internal static ulong GetKptiTextEnd()
```

Returns the 4 KB-aligned higher-half exclusive end address of the minimal KPTI entry and exit text section.

**Returns** Exclusive end virtual address of the KPTI entry and exit code region.

### DispatchThread

```csharp
internal static int DispatchThread(TrapFrame* frame, ulong taskCr3)
```

Switches CR3, executes SWAPGS, and enters Ring 3 from a full 22-qword [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-TrapFrame).

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the thread's saved [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-TrapFrame). |
| `taskCr3` | Physical address of the task PML4. |

**Returns** An integer thread run outcome status value.

### ReturnToCpuScheduler

```csharp
internal static void ReturnToCpuScheduler(int outcome, ulong kernelCr3)
```

Restores the kernel CR3 and per-CPU scheduler stack from gs:\[0x30\], returning an outcome from [`CpuNative.DispatchThread`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuNative#dispatchthread).

| Parameter | Description |
| --- | --- |
| `outcome` | The thread run outcome code to return. |
| `kernelCr3` | Physical address of the kernel root PML4. |

### GetApTrampolineStart

```csharp
internal static ulong GetApTrampolineStart()
```

Returns the start address of the 16-bit to 64-bit SMP Application Processor startup trampoline.

**Returns** Start address of the AP trampoline machine code.

### GetApTrampolineEnd

```csharp
internal static ulong GetApTrampolineEnd()
```

Returns the exclusive end address of the SMP Application Processor startup trampoline.

**Returns** End address of the AP trampoline machine code.

### GetApTrampolinePm32Offset

```csharp
internal static ulong GetApTrampolinePm32Offset()
```

Returns the byte offset of the 32-bit protected-mode entry inside the AP trampoline.

**Returns** Byte offset from [`CpuNative.GetApTrampolineStart`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuNative#getaptrampolinestart).

### GetApTrampolineLm64Offset

```csharp
internal static ulong GetApTrampolineLm64Offset()
```

Returns the byte offset of the 64-bit long-mode entry inside the AP trampoline.

**Returns** Byte offset from [`CpuNative.GetApTrampolineStart`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuNative#getaptrampolinestart).

### QemuExit

```csharp
internal static void QemuExit(byte code)
```

Writes an exit code to QEMU isa-debug-exit port 0xF4 and halts.

| Parameter | Description |
| --- | --- |
| `code` | Exit code shifted by QEMU to (code &lt;&lt; 1) \| 1. |

### HaltLoop

```csharp
internal static void HaltLoop()
```

Disables interrupts and executes HLT in an infinite loop.

### TryRdRand64

```csharp
internal static uint TryRdRand64(ulong* outValue)
```

Attempts to read one 64-bit hardware random value via RDRAND with bounded retries.

| Parameter | Description |
| --- | --- |
| `outValue` | Pointer receiving the 64-bit hardware random word on success. |

**Returns** Non-zero when RDRAND succeeded, or 0 on retry exhaustion.

### TryRdSeed64

```csharp
internal static uint TryRdSeed64(ulong* outValue)
```

Attempts to read one 64-bit hardware seed word via RDSEED with bounded retries.

| Parameter | Description |
| --- | --- |
| `outValue` | Pointer receiving the 64-bit hardware entropy seed on success. |

**Returns** Non-zero when RDSEED succeeded, or 0 on retry exhaustion.
