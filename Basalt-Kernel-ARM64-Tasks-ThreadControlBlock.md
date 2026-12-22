[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.ThreadControlBlock`

**Declared access** `internal`

Stores full preemptive TrapFrame, XSAVEOPT buffer address, TLS bases, and guard-paged stack metadata for one thread.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `ThreadId` | `uint` | One-based thread identifier (0 when free). |
| `OwnerTaskId` | `uint` | One-based identifier of the owning [`TaskControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock). |
| `State` | `ThreadState` | Current execution state of the thread. |
| `ChargedQuotaGroupId` | `uint` | One-based [`TaskQuotaGroup`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskQuotaGroup) identifier charged for this thread slot and its XSAVE frame, or 0 if unconstrained. |
| `ObjectGeneration` | `uint` | Monotonically incremented generation counter preventing stale Thread handle aliasing across slot reuse. |
| `StackVmoId` | `uint` | Zero-based internal VMO identifier backing the kernel-allocated 16 KB stack, or [`ThreadManager.NoStackVmo`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadManager). |
| `HandleRefCount` | `uint` | Count of open [`ObjectKind.Thread`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-ObjectKind) capability handles currently referencing this thread. |
| `SleepCredit` | `ushort` | Current cycle-accounted scheduler sleep credit (0 to [`TicklessPolicy.MaxSleepCredit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy)). |
| `WakeBoostPending` | `byte` | Non-zero when this thread just woke with positive sleep credit and should enqueue at head. |
| `StackSlotIndex` | `byte` | Per-task bitmap stack slot index (0..63), or [`ThreadManager.NoBitmapStackSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadManager) when caller-supplied or overflow. |
| `XsaveAreaPhys` | `ulong` | Physical address of this thread's 4 KB 64-byte-aligned XSAVE/XSAVEOPT state buffer. |
| `StackGuardBottomVirt` | `ulong` | Virtual address of the permanently unmapped 4 KB lower stack-overflow guard page. |
| `StackBaseVirt` | `ulong` | Virtual base address of the mapped 16 KB RW+NX user stack. |
| `StackTopVirt` | `ulong` | Exclusive virtual top address of the mapped 16 KB RW+NX user stack. |
| `UserFsBase` | `ulong` | Saved Ring-3 FS segment base register preserved via RDFSBASE and WRFSBASE. |
| `UserGsBase` | `ulong` | Saved Ring-3 GS segment base register preserved via IA32_KERNEL_GS_BASE. |
| `PicoTrapHandlerRip` | `ulong` | Registered Ring-3 Pico-process trap handler RIP configured via Call 11, or 0 when unregistered. |
| `PicoTrapFrameVaddr` | `ulong` | Registered Ring-3 [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame) virtual address configured via Call 11, or 0 when unregistered. |
| `CachedPicoEpoch` | `ulong` | Cached [`TaskControlBlock.Pml4MutationEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock) validating [`ThreadControlBlock.CachedPicoFramePhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock) and [`ThreadControlBlock.CachedPicoStackPage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock). |
| `CachedPicoFramePhys` | `ulong` | Cached physical address of [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame) validated under [`ThreadControlBlock.CachedPicoEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock). |
| `CachedPicoStackPage` | `ulong` | Cached user-writable 4 KB page index of the Pico handler stack validated under [`ThreadControlBlock.CachedPicoEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock). |
| `Context` | `TrapFrame` | Full 22-qword saved architectural TrapFrame restored by `AsmDispatchThread`. |
| `LastDispatchTsc` | `ulong` | Cycle counter snapshot captured when this thread most recently entered Ring 3, or 0 when not executing. |
| `LastBlockTsc` | `ulong` | Cycle counter snapshot captured when this thread entered Blocked state in WaitSetWait. |
| `ConsumedSliceCycles` | `ulong` | Sub-quantum Ring-3 CPU cycles accumulated toward the next sleep credit decrement. |
| `AccumulatedSleepCycles` | `ulong` | Qualifying blocked WaitSetWait cycles accumulated toward the next sleep credit refill. |
