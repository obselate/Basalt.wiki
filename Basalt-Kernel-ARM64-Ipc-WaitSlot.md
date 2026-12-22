[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Ipc.WaitSlot`

**Declared access** `internal`

Tracks one blocked thread registered in WaitSetWait across up to 16 channel or thread handles plus an optional deadline.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero while this thread is parked in WaitSetWait. |
| `ThreadId` | `uint` | One-based identifier of the blocked thread. |
| `OwnerTaskId` | `uint` | One-based identifier of the task owning [`WaitSlot.ThreadId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-WaitSlot). |
| `WaiterCpuId` | `uint` | Logical processor identifier preferred when re-enqueuing on wakeup. |
| `Mode` | `WaitMode` | Wait evaluation mode (WaitAny or WaitAll). |
| `HandleCount` | `uint` | Number of wait objects stored in [`WaitSlot.Kinds`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-WaitSlot) and [`WaitSlot.ObjectIds`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-WaitSlot) (0 to 16). |
| `DeadlineTsc` | `ulong` | Absolute TSC timeout deadline, or [`TicklessPolicy.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy) for infinite wait. |
| `Kinds` | `WaitSlot.<Kinds>e__FixedBuffer` | Resolved object kind tags for each handle in the wait set. |
| `ObjectIds` | `WaitSlot.<ObjectIds>e__FixedBuffer` | Resolved kernel object identifiers (endpoint IDs or thread IDs) for each handle in the wait set. |
| `TargetGenerations` | `WaitSlot.<TargetGenerations>e__FixedBuffer` | Captured object generation counters for thread handles in the wait set. |
