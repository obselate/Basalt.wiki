[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sched.RunQueueNode`

**Declared access** `internal`

16-byte per-thread intrusive doubly-linked runqueue node enabling O(1) enqueue, pop, and cross-core removal.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `NextThreadId` | `uint` | One-based thread identifier of the next queued thread, or 0 at tail. |
| `PrevThreadId` | `uint` | One-based thread identifier of the previous queued thread, or 0 at head. |
| `QueuedCpuPlusOne` | `uint` | Zero when not queued, or (cpuId + 1) identifying the owning per-CPU runqueue. |
| `BoostedWake` | `uint` | Non-zero while this queued node carries a sleep-credit-boosted front wakeup. |
