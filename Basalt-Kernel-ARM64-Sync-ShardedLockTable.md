[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sync.ShardedLockTable`

**Declared access** `internal`

Provides canonical minId-to-maxId sharded task locks at [`LockRank.TaskShard`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-LockRank) and a single-word atomic subtree revocation barrier.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `RevokeBarrierCount` | `uint` | `get` | Gets the total number of completed subtree revocation barriers. |
| `CanonicalPairAcquisitions` | `uint` | `get` | Gets the total number of canonical dual-shard acquisitions performed across tasks. |
| `IsRevokeBarrierActive` | `bool` | `get` | Gets a value indicating whether any subtree revocation barrier is currently active. |

| Field | Type | Description |
| --- | --- | --- |
| `ShardCount` | `int` | Number of power-of-two cache-line-aligned task lock shards. |
| `ShardMask` | `uint` | Bitmask mapping any task or endpoint identifier into \[0, [`ShardedLockTable.ShardCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable) - 1\]. |

[ResetForTests](#resetfortests) / [GetShardPtr](#getshardptr) / [ComputeCanonicalShards](#computecanonicalshards) / [AcquireTaskPair](#acquiretaskpair) / [ReleaseTaskPair](#releasetaskpair) / [EnterTransferReadGuard](#entertransferreadguard) / [TryEnterTransferReadGuardNonBlocking](#tryentertransferreadguardnonblocking) / [ExitTransferReadGuard](#exittransferreadguard) / [AcquireSubtreeRevokeBarrier](#acquiresubtreerevokebarrier) / [ReleaseSubtreeRevokeBarrier](#releasesubtreerevokebarrier)

### ResetForTests

```csharp
internal static void ResetForTests()
```

Resets all sharded locks, revocation barrier state, and counters for deterministic host test world resets.

### GetShardPtr

```csharp
internal static ShardedLockSlot* GetShardPtr(uint shardIndex)
```

Returns a pointer to the [`ShardedLockSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockSlot) at index `shardIndex`.

| Parameter | Description |
| --- | --- |
| `shardIndex` | Shard index masked by [`ShardedLockTable.ShardMask`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable). |

**Returns** Pointer to the requested shard slot.

### ComputeCanonicalShards

```csharp
internal static void ComputeCanonicalShards(
    uint taskIdA,
    uint taskIdB,
    out uint lowShard,
    out uint highShard
)
```

Computes the canonical ascending shard pair (low &lt;= high) for two task identifiers.

| Parameter | Description |
| --- | --- |
| `taskIdA` | First task identifier. |
| `taskIdB` | Second task identifier. |
| `lowShard` | Receives the lower-or-equal shard index. |
| `highShard` | Receives the higher-or-equal shard index. |

### AcquireTaskPair

```csharp
internal static ShardedPairToken AcquireTaskPair(uint taskIdA, uint taskIdB)
```

Acquires the canonical minId-to-maxId task shard pair at [`LockRank.TaskShard`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-LockRank).

| Parameter | Description |
| --- | --- |
| `taskIdA` | First task identifier. |
| `taskIdB` | Second task identifier. |

**Returns** A [`ShardedPairToken`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedPairToken) to pass to [`ShardedLockTable.ReleaseTaskPair`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable#releasetaskpair).

### ReleaseTaskPair

```csharp
internal static void ReleaseTaskPair(ShardedPairToken token)
```

Releases a canonical task shard pair previously acquired by [`ShardedLockTable.AcquireTaskPair`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable#acquiretaskpair).

| Parameter | Description |
| --- | --- |
| `token` | Token returned by [`ShardedLockTable.AcquireTaskPair`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable#acquiretaskpair). |

### EnterTransferReadGuard

```csharp
internal static void EnterTransferReadGuard()
```

Enters the handle-transfer read guard strictly outside all spinlocks, waiting for any active subtree revocation barrier to finish.

### TryEnterTransferReadGuardNonBlocking

```csharp
internal static bool TryEnterTransferReadGuardNonBlocking()
```

Attempts to enter the handle-transfer read guard without spinning, returning false if a subtree revocation barrier is active.

**Returns** True when the transfer read guard was acquired and must be paired with [`ShardedLockTable.ExitTransferReadGuard`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable#exittransferreadguard).

### ExitTransferReadGuard

```csharp
internal static void ExitTransferReadGuard()
```

Exits the handle-transfer read guard previously entered via [`ShardedLockTable.EnterTransferReadGuard`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable#entertransferreadguard) or [`ShardedLockTable.TryEnterTransferReadGuardNonBlocking`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable#tryentertransferreadguardnonblocking).

### AcquireSubtreeRevokeBarrier

```csharp
internal static void AcquireSubtreeRevokeBarrier()
```

Acquires the outer subtree revocation barrier strictly outside all spinlocks, blocking new handle transfers and draining in-flight transfers.

### ReleaseSubtreeRevokeBarrier

```csharp
internal static void ReleaseSubtreeRevokeBarrier()
```

Releases the outer subtree revocation barrier previously acquired by [`ShardedLockTable.AcquireSubtreeRevokeBarrier`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable#acquiresubtreerevokebarrier).

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ReaderMask` | `uint` | Bitmask of active handle-transfer reader count stored in the low 16 bits of [`ShardedLockTable._revokeBarrierState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable). |
| `WriterMask` | `uint` | Bitmask of active subtree-revocation writer count stored in the upper 16 bits of [`ShardedLockTable._revokeBarrierState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable). |
| `WriterUnit` | `uint` | Single-writer increment unit added to the upper 16 bits of [`ShardedLockTable._revokeBarrierState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-ShardedLockTable). |
| `_shards` | `ShardedLockArrayStorage` | Static .bss backing storage for the 64 task lock shards. |
| `_revokeBarrierState` | `uint` | Single-word atomic reader-writer barrier packing active transfer readers (bits 0..15) and active subtree revokers (bits 16..31). |
| `_revokeBarrierCount` | `uint` | Atomic count of completed subtree revocation barriers for telemetry and verification. |
| `_canonicalPairAcquisitions` | `uint` | Atomic count of canonical dual-shard acquisitions performed across tasks. |
