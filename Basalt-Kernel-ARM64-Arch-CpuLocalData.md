[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.CpuLocalData`

**Declared access** `internal`

Holds per-processor kernel state addressed directly through TPIDR_EL1 on ARM64 (128 bytes).

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `SelfPtr` | `ulong` | Self-referential higher-half pointer stored in TPIDR_EL1. |
| `KernelRsp0` | `ulong` | Top of this core's 16 KB EL1 exception and IRQ stack. |
| `SyscallStackTop` | `ulong` | Top of this core's 16 KB EL1 SVC syscall stack. |
| `ScratchUserRsp` | `ulong` | Scratch slot preserving temporary SP or register state during entry. |
| `CurrentThread` | `ulong` | Pointer to the currently running `ThreadControlBlock` on this core, or 0. |
| `CurrentTask` | `ulong` | Pointer to the currently running `TaskControlBlock` on this core, or 0. |
| `KernelSchedulerRsp` | `ulong` | Saved kernel scheduler stack pointer used by `AsmReturnToCpuScheduler`. |
| `CpuId` | `uint` | Zero-based logical processor index assigned by Basalt. |
| `ApicId` | `uint` | Compressed hardware affinity or GIC redistributor index for this processor. |
| `ActiveCr3` | `ulong` | Physical TTBR0_EL1 root table currently active on this processor. |
| `HeldLockRankMask` | `byte` | Bitmask of lock ranks currently held on this processor for lock-rank order enforcement. |
| `ReschedPending` | `byte` | Non-zero when a timer or reschedule interrupt arrived while this processor was in EL1 and must preempt before returning to EL0. |
| `TimerIrqCount` | `ulong` | Cumulative count of ARM Generic Timer interrupts handled on this core. |
| `PreemptCount` | `ulong` | Cumulative count of Ring-3 thread preemptions executed on this core. |
| `TlbShootdownAckCount` | `ulong` | Cumulative count of cross-core TLB shootdowns serviced on this core. |
| `RescheduleIpiCount` | `ulong` | Cumulative count of cross-core reschedule SGIs serviced by this core. |
| `MpidrAffinity` | `ulong` | Full 64-bit canonical MPIDR_EL1 affinity value for this processor. |
| `GicrBasePhys` | `ulong` | Physical base address of this processor's GICv3 Redistributor (GICR) frame. |
