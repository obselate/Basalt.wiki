[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.AllocationGroupAllocator`

**Declared access** `public`

Demand-paged 128 MB Copy-on-Write allocation group block allocator scaling uniformly up to 16 TB with deferred-free commit safety.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `AllocatedBlocks4K` | `ulong` | Exact count of allocated 4 KB blocks on the volume (including superblocks 0..1 and all live metadata and file data). |
| `BlocksPerGroup` | `ulong` | Number of 4 KB data blocks managed by one 4 KB allocation group bitmap block (32,768 blocks = 128 MB). |
| `DescsPerLeaf` | `ulong` | Number of 16-byte group descriptors stored inside one 4 KB group descriptor leaf page. |
| `GroupCount` | `ulong` | Number of 128 MB allocation groups covering &lt;see cref="TotalBlocks4K"/&gt;. |
| `GroupDescRootBlk` | `ulong` | On-disk 4 KB block index of the 2-level CoW Group Descriptor Tree root. |
| `MaxDescLeaves` | `ulong` | Maximum group descriptor leaves indexed by the 4 KB GroupDescRootBlk (512 leaves x 256 groups = 131,072 groups = 16 TB). |
| `MaxGroups` | `ulong` | Maximum addressable allocation groups (131,072 groups = 16 TB). |
| `TotalBlocks4K` | `ulong` | Total 4 KB blocks available on the mounted volume. |

[Constructor](#constructor) / [AllocateDataRun](#allocatedatarun) / [AllocateSingleMetaBlock](#allocatesinglemetablock) / [ClearDeferred](#cleardeferred) / [DeferFreeExtent](#deferfreeextent) / [EnsureBlockCow](#ensureblockcow) / [FormatInitial](#formatinitial) / [MountExisting](#mountexisting) / [NeedsDeferredCheckpoint](#needsdeferredcheckpoint) / [PrepareCommitBitmaps](#preparecommitbitmaps) / [Release](#release) / [SetNextGroupHint](#setnextgrouphint)

### Constructor

```csharp
public AllocationGroupAllocator(MetadataBlockCache cache)
```

Initializes a new allocation group allocator bound to &lt;paramref name="cache"/&gt;.

| Parameter | Description |
| --- | --- |
| `cache` | Resident zero-copy metadata block cache. |

### AllocateDataRun

```csharp
public bool AllocateDataRun(
    ulong wantBlocks,
    ulong maxRun,
    out ulong outStartBlk,
    out ulong outRunLen
)
```

Allocates up to &lt;paramref name="wantBlocks"/&gt; contiguous free 4 KB blocks (capped by &lt;paramref name="maxRun"/&gt;), falling back to the largest available run in any group with free space.

| Parameter | Description |
| --- | --- |
| `wantBlocks` | Desired contiguous block count. |
| `maxRun` | Upper bound on a single returned run. |
| `outStartBlk` | Receives the starting 4 KB disk block index. |
| `outRunLen` | Receives the exact allocated block count (1..min(wantBlocks, maxRun)). |

**Returns** True when at least one free block was allocated.

### AllocateSingleMetaBlock

```csharp
public bool AllocateSingleMetaBlock(out ulong outBlk)
```

Allocates one free 4 KB block for Copy-on-Write metadata structures.

| Parameter | Description |
| --- | --- |
| `outBlk` | Receives the allocated 4 KB disk block index. |

**Returns** True when a free block was allocated.

### ClearDeferred

```csharp
public void ClearDeferred()
```

Clears the uncommitted deferred-free list (used when discarding uncommitted state on remount or tear).

### DeferFreeExtent

```csharp
public void DeferFreeExtent(ulong startBlk, ulong count)
```

Records a freed disk extent so its bits are cleared only inside new CoW bitmaps at transaction commit time.

| Parameter | Description |
| --- | --- |
| `startBlk` | Starting 4 KB disk block index (must be &gt;= 2). |
| `count` | Number of contiguous 4 KB blocks to free on commit. |

### EnsureBlockCow

```csharp
public bool EnsureBlockCow(ulong oldBlk, out ulong outNewBlk, out int outSlot)
```

Ensures &lt;paramref name="oldBlk"/&gt; is mutable in the current CoW transaction: reuses in place if born in current tx, or allocates a CoW copy and defers &lt;paramref name="oldBlk"/&gt;.

| Parameter | Description |
| --- | --- |
| `oldBlk` | Existing committed 4 KB block index, or 0 to allocate a new zeroed CoW block. |
| `outNewBlk` | Receives the mutable 4 KB block index in the current transaction. |
| `outSlot` | Receives the resident dirty cache slot index for &lt;paramref name="outNewBlk"/&gt;. |

**Returns** True when the CoW block is allocated and resident in cache.

### FormatInitial

```csharp
public bool FormatInitial(ulong totalBlocks4K)
```

Initializes a fresh volume's 2-level group descriptor tree and Group 0 bitmap in 5 blocks (blocks 0..4), leaving groups 1..N-1 lazy.

| Parameter | Description |
| --- | --- |
| `totalBlocks4K` | Total 4 KB blocks on the target volume (must be &gt;= 32). |

**Returns** True when initial bootstrap metadata blocks were initialized in cache.

### MountExisting

```csharp
public void MountExisting(
    ulong totalBlocks4K,
    ulong groupCount,
    ulong groupDescRootBlk,
    ulong allocatedBlocks4K
)
```

Loads existing allocator geometry from a validated mounted BasaltFS v2 superblock.

| Parameter | Description |
| --- | --- |
| `totalBlocks4K` | Total 4 KB blocks recorded in the superblock. |
| `groupCount` | Number of allocation groups recorded in the superblock. |
| `groupDescRootBlk` | Root 4 KB block index of the 2-level group descriptor tree. |
| `allocatedBlocks4K` | Live allocated 4 KB block count recorded in the superblock. |

### NeedsDeferredCheckpoint

```csharp
public bool NeedsDeferredCheckpoint()
```

Returns true when the transaction deferred-free list is approaching capacity and should commit at the RPC boundary.

**Returns** True when deferred-free entries exceed 3072.

### PrepareCommitBitmaps

```csharp
public bool PrepareCommitBitmaps()
```

Materializes CoW bitmaps for every group touched by deferred frees, then clears all deferred extents in place with zero circular allocations.

**Returns** True when all deferred-free bits were applied cleanly to current-transaction CoW bitmaps.

### Release

```csharp
public void Release()
```

Releases heap arrays owned by this allocator.

### SetNextGroupHint

```csharp
public void SetNextGroupHint(ulong groupIdx)
```

Updates the roving allocation group hint to &lt;paramref name="groupIdx"/&gt; when in bounds, or resets to group 0.

| Parameter | Description |
| --- | --- |
| `groupIdx` | Target zero-based allocation group index. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `DeferredCap` | `int` | Maximum deferred-free extents tracked inside a single uncommitted CoW transaction. |
| `_cache` | `MetadataBlockCache` | Shared Copy-on-Write metadata block cache. |
| `_deferCount` | `ulong[]` | Block lengths of extents deferred for freeing at commit time. |
| `_deferLen` | `int` | Current entry count stored in &lt;see cref="_deferStart"/&gt; and &lt;see cref="_deferCount"/&gt;. |
| `_deferStart` | `ulong[]` | Starting 4 KB disk block indices of extents deferred for freeing at commit time. |
| `_nextGroup` | `ulong` | Roving group index hint for amortized O(1) extent allocation. |
| `_tmpPickedBits` | `ulong[]` | Reusable 4-slot scratch array for self-contained CoW bootstrap bit carving. |

[AllocateBootstrapBlockRaw](#allocatebootstrapblockraw) / [ClaimSpecificBitWithSelfCow](#claimspecificbitwithselfcow) / [ComputeGroupCapacity](#computegroupcapacity) / [EnsureGroupBitmapCow](#ensuregroupbitmapcow) / [FindAndClaimSingleFreeBit](#findandclaimsinglefreebit) / [FindFirstFreeBitReadOnly](#findfirstfreebitreadonly) / [LocateGroupBitmapSlot](#locategroupbitmapslot) / [PeekGroupFreeCount](#peekgroupfreecount) / [TryAllocateFromGroup](#tryallocatefromgroup)

### AllocateBootstrapBlockRaw

```csharp
private bool AllocateBootstrapBlockRaw(ulong preferGroup, out ulong outBlk)
```

Allocates one single free 4 KB block from any available group for internal bitmap or group-descriptor CoW transitions without recursing into EnsureGroupBitmapCow.

| Parameter | Description |
| --- | --- |
| `preferGroup` | Preferred allocation group index to inspect first. |
| `outBlk` | Receives the allocated 4 KB disk block index. |

**Returns** True when a free block was claimed.

### ClaimSpecificBitWithSelfCow

```csharp
private bool ClaimSpecificBitWithSelfCow(ulong groupIdx, ulong reservedOutBlk)
```

Performs a direct self-contained CoW transition of GroupDescRootBlk, leaf, and bitmap for &lt;paramref name="groupIdx"/&gt; by carving consecutive free bits from the same group.

| Parameter | Description |
| --- | --- |
| `groupIdx` | Target allocation group index. |
| `reservedOutBlk` | The first free block reserved for the caller. |

**Returns** True when the group metadata transitioned cleanly to current-tx CoW blocks and marked &lt;paramref name="reservedOutBlk"/&gt; allocated.

### ComputeGroupCapacity

```csharp
private ulong ComputeGroupCapacity(ulong groupIdx)
```

Returns the number of valid 4 KB blocks belonging to allocation group &lt;paramref name="groupIdx"/&gt;.

| Parameter | Description |
| --- | --- |
| `groupIdx` | Zero-based allocation group index. |

**Returns** Block capacity in the range 1..32768.

### EnsureGroupBitmapCow

```csharp
private bool EnsureGroupBitmapCow(
    ulong groupIdx,
    out int outLeafSlot,
    out int outBmpSlot
)
```

Ensures GroupDescRootBlk, the group descriptor leaf, and the bitmap block for &lt;paramref name="groupIdx"/&gt; are CoW-mutable in the current transaction.

| Parameter | Description |
| --- | --- |
| `groupIdx` | Zero-based allocation group index. |
| `outLeafSlot` | Receives the resident dirty cache slot for the group descriptor leaf. |
| `outBmpSlot` | Receives the resident dirty cache slot for the group bitmap block. |

**Returns** True when all three levels are born in the current transaction and resident in cache.

### FindAndClaimSingleFreeBit

```csharp
private ulong FindAndClaimSingleFreeBit(ulong bmpVaddr, ulong cap)
```

Finds the first zero bit in a writable 4 KB bitmap below &lt;paramref name="cap"/&gt; and marks it allocated.

| Parameter | Description |
| --- | --- |
| `bmpVaddr` | Mapped writable 4 KB bitmap virtual base address. |
| `cap` | Valid block count in this group. |

**Returns** Claimed bit index, or BlocksPerGroup if full.

### FindFirstFreeBitReadOnly

```csharp
private ulong FindFirstFreeBitReadOnly(ulong bmpVaddr, ulong cap)
```

Scans a 4 KB bitmap read-only for the first zero bit below &lt;paramref name="cap"/&gt;.

| Parameter | Description |
| --- | --- |
| `bmpVaddr` | Mapped 4 KB bitmap virtual base address. |
| `cap` | Valid block count in this group. |

**Returns** First zero bit index, or BlocksPerGroup if full.

### LocateGroupBitmapSlot

```csharp
private bool LocateGroupBitmapSlot(
    ulong groupIdx,
    out int outLeafSlot,
    out int outBmpSlot
)
```

Locates already-born CoW leaf and bitmap cache slots for &lt;paramref name="groupIdx"/&gt;.

| Parameter | Description |
| --- | --- |
| `groupIdx` | Zero-based allocation group index. |
| `outLeafSlot` | Receives the resident group descriptor leaf cache slot. |
| `outBmpSlot` | Receives the resident group bitmap cache slot. |

**Returns** True when both slots were located in cache.

### PeekGroupFreeCount

```csharp
private ulong PeekGroupFreeCount(ulong groupIdx)
```

Reads the cached free-block count of allocation group &lt;paramref name="groupIdx"/&gt; without performing any CoW writes.

| Parameter | Description |
| --- | --- |
| `groupIdx` | Zero-based allocation group index. |

**Returns** Number of currently free 4 KB blocks in the group.

### TryAllocateFromGroup

```csharp
private bool TryAllocateFromGroup(
    ulong groupIdx,
    ulong target,
    out ulong outStartBlk,
    out ulong outRunLen
)
```

Allocates 1..target contiguous free blocks inside allocation group &lt;paramref name="groupIdx"/&gt;.

| Parameter | Description |
| --- | --- |
| `groupIdx` | Target allocation group index. |
| `target` | Maximum desired contiguous blocks. |
| `outStartBlk` | Receives the starting global 4 KB block index. |
| `outRunLen` | Receives the exact allocated block count. |

**Returns** True when at least 1 block was allocated from the group.
