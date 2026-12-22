[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sched.CoreRunQueue`

**Declared access** `internal`

Cache-line-aligned 64-byte intrusive per-CPU runqueue header protected by a dedicated per-core ticket spinlock.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Lock` | `TicketSpinLock` | Rank-2 IRQ-safe ticket spinlock protecting this logical processor's intrusive runqueue. |
| `HeadThreadId` | `uint` | One-based thread identifier at the FIFO head, or 0 when empty. |
| `TailThreadId` | `uint` | One-based thread identifier at the FIFO tail, or 0 when empty. |
| `Count` | `uint` | Current count of queued runnable threads on this processor. |
| `ConsecutiveFrontEnqueues` | `uint` | Count of consecutive front-enqueued wakeups bypassing older tail-queued threads on this core. |
| `BoostWakePending` | `uint` | Non-zero while a sleep-credit-boosted woken thread sits at the head of this core's runqueue. |
| `PendingHandoffSourceThreadId` | `uint` | One-based thread identifier of the caller that recorded a same-core direct handoff hint via Call 5, or 0. |
| `PendingHandoffTargetThreadId` | `uint` | One-based thread identifier of the single blocked peer woken by Call 5 for same-core direct handoff, or 0. |
| `PendingHandoffTargetGen` | `uint` | Expected thread object generation of [`CoreRunQueue.PendingHandoffTargetThreadId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-CoreRunQueue). |
| `CacheLinePad` | `CoreRunQueue.<CacheLinePad>e__FixedBuffer` | Cache-line padding ensuring adjacent per-core queues never share a 64-byte line. |
