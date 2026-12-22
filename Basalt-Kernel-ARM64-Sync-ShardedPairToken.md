[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sync.ShardedPairToken`

**Declared access** `internal`

Captures canonical minId-to-maxId shard indices and saved lock state for a paired shard acquisition.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `LowShard` | `uint` | Lower-or-equal canonical shard index. |
| `HighShard` | `uint` | Higher-or-equal canonical shard index. |
| `LockToken` | `SpinLockToken` | Saved IRQ and lock-rank token returned by [`IrqSpinLock.AcquirePairCanonical`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#acquirepaircanonical). |
