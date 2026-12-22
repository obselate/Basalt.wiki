[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sync.ShardedLockSlot`

**Declared access** `internal`

Represents one 64-byte cache-line-isolated task shard ticket spinlock preventing cross-core false sharing.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Lock` | `TicketSpinLock` | Underlying FIFO ticket spinlock protecting this shard. |
| `Acquisitions` | `ulong` | Cumulative acquisitions observed on this shard for diagnostics and verification. |
| `Pad0` | `ulong` | Cache-line padding word 0. |
| `Pad1` | `ulong` | Cache-line padding word 1. |
| `Pad2` | `ulong` | Cache-line padding word 2. |
| `Pad3` | `ulong` | Cache-line padding word 3. |
| `Pad4` | `ulong` | Cache-line padding word 4. |
| `Pad5` | `ulong` | Cache-line padding word 5. |
