[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.CpuLocalData`

**Declared access** `internal`

Holds per-processor kernel state addressed directly through GS base (gs:\[0x00..0x97\]) with SWAPGS and KPTI CR3 isolation.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `SelfPtr` | `ulong` | Self-referential higher-half pointer read by `mov rax, gs:[0]`. |
| `KernelRsp0` | `ulong` | Top of this core's 16 KB Ring-0 privilege-transition stack (TSS RSP0). |
| `SyscallStackTop` | `ulong` | Top of this core's 16 KB Ring-0 SYSCALL execution stack. |
| `ScratchUserRsp` | `ulong` | Scratch slot preserving user RSP across the SYSCALL stack pivot. |
| `CurrentThread` | `ulong` | Pointer to the currently running `ThreadControlBlock` on this core, or 0. |
| `CurrentTask` | `ulong` | Pointer to the currently running `TaskControlBlock` on this core, or 0. |
| `KernelSchedulerRsp` | `ulong` | Saved kernel scheduler stack pointer used by `AsmReturnToCpuScheduler`. |
| `CpuId` | `uint` | Zero-based logical processor index assigned by Basalt. |
| `ApicId` | `uint` | Hardware Local APIC identifier for this processor. |
| `ActiveCr3` | `ulong` | Physical PML4 base currently active in CR3 on this processor. |
| `HeldLockRankMask` | `byte` | Bitmask of lock ranks currently held on this processor for lock-rank order enforcement. |
| `ReschedPending` | `byte` | Non-zero when a timer or reschedule interrupt arrived while this processor was in Ring 0 and must preempt before returning to Ring 3. |
| `TimerIrqCount` | `ulong` | Cumulative count of Local APIC timer interrupts handled on this core. |
| `PreemptCount` | `ulong` | Cumulative count of Ring-3 thread preemptions executed on this core. |
| `TlbShootdownAckCount` | `ulong` | Cumulative count of cross-core TLB shootdown IPIs acknowledged by this core. |
| `RescheduleIpiCount` | `ulong` | Cumulative count of cross-core reschedule IPIs serviced by this core. |
| `Ist1Top` | `ulong` | Top of this core's 16 KB IST1 double-fault stack. |
| `Ist2Top` | `ulong` | Top of this core's 16 KB IST2 NMI stack. |
| `KptiKernelCr3` | `ulong` | Full kernel CR3 value (with kernel PCID and NOFLUSH bit) loaded on Ring-3 to Ring-0 KPTI entry, or 0 when KPTI is inactive. |
| `KptiUserCr3` | `ulong` | Paired KPTI user CR3 value (with user PCID and optional NOFLUSH bit) loaded on Ring-0 to Ring-3 exit, or 0 when KPTI is inactive. |
| `ActivePcid` | `ushort` | Active kernel-side 12-bit PCID loaded on this processor, or 0 when running the kernel root or without PCID. |
| `ActiveUserPcid` | `ushort` | Active KPTI user-side 12-bit PCID loaded for Ring-3 execution, or 0 when KPTI or PCID is inactive. |
| `KptiPad` | `uint` | Reserved alignment padding. |
