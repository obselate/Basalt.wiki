[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sync.ShardedLockArrayStorage`

**Declared access** `internal`

Fixed 4 KB .bss storage backing 64 cache-line-aligned [`ShardedLockSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockSlot) entries.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Bytes` | `ShardedLockArrayStorage.<Bytes>e__FixedBuffer` | Raw byte backing store for 64 shards of 64 bytes each (4,096 bytes total). |
