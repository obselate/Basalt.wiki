[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.MetadataBlockCache`

**Declared access** `public`

Zero-copy 382-slot DMA-resident Copy-on-Write metadata block cache mapped inside pages 130..511 of DmaStagingBase.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `AutoCheckpointDirtyThreshold` | `int` | Dirty metadata block count threshold that triggers an automatic Copy-on-Write transaction checkpoint at an RPC boundary. |
| `DirtyCount` | `int` | Exact count of currently dirty metadata cache slots. |
| `SlotCapacity` | `int` | Number of 4 KB metadata block slots hosted inside the 2 MB DMA staging VMO (512 - 130 = 382). |
| `StartStagingPage` | `ulong` | Starting 4 KB page index inside DmaStagingBase reserved for cached metadata blocks. |

[Constructor](#constructor) / [AllocCopyCowBlock](#alloccopycowblock) / [AllocZeroCowBlock](#alloczerocowblock) / [FlushDirtyBlocks](#flushdirtyblocks) / [IsBornInCurrentTx](#isbornincurrenttx) / [MarkAllCommitted](#markallcommitted) / [MarkDirty](#markdirty) / [Pin](#pin) / [ReadBlock](#readblock) / [Release](#release) / [Reset](#reset) / [SlotStagingPage](#slotstagingpage) / [SlotVaddr](#slotvaddr) / [Unpin](#unpin)

### Constructor

```csharp
public MetadataBlockCache(BasaltFsVolume volume, ulong dmaBase)
```

Initializes a new zero-copy metadata block cache backed by &lt;paramref name="volume"/&gt;.

| Parameter | Description |
| --- | --- |
| `volume` | Volume transport providing ReadBlocks4K and WriteBlocks4K. |
| `dmaBase` | Mapped virtual base address of the 2 MB DMA staging VMO. |

### AllocCopyCowBlock

```csharp
public bool AllocCopyCowBlock(ulong newDiskBlk, ulong srcVaddr, out int outSlot)
```

Initializes a brand-new Copy-on-Write metadata block at &lt;paramref name="newDiskBlk"/&gt; copied from &lt;paramref name="srcVaddr"/&gt; and marks it dirty and born in the current transaction.

| Parameter | Description |
| --- | --- |
| `newDiskBlk` | Newly allocated free 4 KB disk block index (must be &gt;= 2). |
| `srcVaddr` | Mapped 4 KB source virtual address to copy. |
| `outSlot` | Receives the resident cache slot index. |

**Returns** True when a cache slot was allocated and copied.

### AllocZeroCowBlock

```csharp
public bool AllocZeroCowBlock(ulong newDiskBlk, out int outSlot)
```

Initializes a brand-new zeroed Copy-on-Write metadata block at &lt;paramref name="newDiskBlk"/&gt; in cache and marks it dirty and born in the current transaction.

| Parameter | Description |
| --- | --- |
| `newDiskBlk` | Newly allocated free 4 KB disk block index (must be &gt;= 2). |
| `outSlot` | Receives the resident cache slot index. |

**Returns** True when a cache slot was allocated and zeroed.

### FlushDirtyBlocks

```csharp
public bool FlushDirtyBlocks(bool tearHalfway)
```

Writes all dirty metadata cache blocks to the block device (or stops halfway when &lt;paramref name="tearHalfway"/&gt; is true for power-loss verification).

| Parameter | Description |
| --- | --- |
| `tearHalfway` | True to abort midway after writing half of the dirty blocks without touching the superblock. |

**Returns** True when all scheduled metadata block writes completed cleanly.

### IsBornInCurrentTx

```csharp
public bool IsBornInCurrentTx(ulong diskBlk)
```

Returns true when &lt;paramref name="diskBlk"/&gt; was allocated during the current uncommitted CoW transaction.

| Parameter | Description |
| --- | --- |
| `diskBlk` | On-disk 4 KB block index. |

**Returns** True when &lt;paramref name="diskBlk"/&gt; is resident and safe for in-place CoW mutation within the active transaction.

### MarkAllCommitted

```csharp
public void MarkAllCommitted()
```

Clears dirty and current-transaction CoW ownership flags on all cache slots after the new superblock commits durably.

### MarkDirty

```csharp
public void MarkDirty(int slot)
```

Marks cache slot &lt;paramref name="slot"/&gt; dirty so it will be flushed before the next superblock commit.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based cache slot index. |

### Pin

```csharp
public void Pin(int slot)
```

Increments the pin count on cache slot &lt;paramref name="slot"/&gt; to prevent eviction during nested block loads.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based cache slot index. |

### ReadBlock

```csharp
public bool ReadBlock(ulong diskBlk, out int outSlot)
```

Loads on-disk 4 KB metadata block &lt;paramref name="diskBlk"/&gt; into cache on a miss and returns its slot index.

| Parameter | Description |
| --- | --- |
| `diskBlk` | On-disk 4 KB block index (must be &gt;= 2). |
| `outSlot` | Receives the zero-based resident cache slot index. |

**Returns** True when the block is resident and valid in cache.

### Release

```csharp
public void Release()
```

Releases all heap-allocated arrays owned by this cache instance.

### Reset

```csharp
public void Reset()
```

Discards all cached metadata blocks and resets hash and dirty state.

### SlotStagingPage

```csharp
public ulong SlotStagingPage(int slot)
```

Returns the DMA staging page index corresponding to cache slot &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based cache slot index (0..381). |

**Returns** 4 KB page index inside DmaStagingBase (130..511).

### SlotVaddr

```csharp
public ulong SlotVaddr(int slot)
```

Returns the mapped virtual base address of 4 KB metadata cache slot &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based cache slot index (0..381). |

**Returns** Mapped 4 KB virtual address inside DmaStagingBase.

### Unpin

```csharp
public void Unpin(int slot)
```

Decrements the pin count on cache slot &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based cache slot index. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `HashCapacity` | `int` | Open-addressed hash table bucket count (power of two, load factor &lt;= 0.38). |
| `HashMask` | `int` | Bitmask for wrapping hash bucket indices. |
| `HashTombstone` | `int` | Sentinel stored in deleted hash buckets so linear probing remains intact. |
| `_clock` | `ulong` | Monotonic access clock counter. |
| `_dmaBase` | `ulong` | Virtual base address of the 2 MB DMA staging VMO. |
| `_hashBuckets` | `int[]` | Open-addressed hash table mapping disk block numbers to (slot + 1), 0 for empty, or -1 for tombstone. |
| `_slotBornCurrentTx` | `byte[]` | Non-zero when the block was allocated during the current uncommitted CoW transaction and may be mutated in place. |
| `_slotDirty` | `byte[]` | Non-zero when the cache slot holds modified metadata pending flush. |
| `_slotDiskBlk` | `ulong[]` | Disk 4 KB block index currently resident in each cache slot (0 means unused). |
| `_slotLastTick` | `ulong[]` | Monotonic access tick used for LRU eviction among clean unpinned slots. |
| `_slotPinDepth` | `ushort[]` | Active pin depth preventing eviction while a caller holds a slot reference across nested loads. |
| `_volume` | `BasaltFsVolume` | Backing volume instance providing zero-copy block reads and writes. |

[FindSlot](#findslot) / [HashBlock](#hashblock) / [HashInsert](#hashinsert) / [HashRemove](#hashremove) / [SelectVictimSlot](#selectvictimslot)

### FindSlot

```csharp
private int FindSlot(ulong diskBlk)
```

Looks up the resident slot index for &lt;paramref name="diskBlk"/&gt; in O(1) expected time.

| Parameter | Description |
| --- | --- |
| `diskBlk` | On-disk 4 KB block index. |

**Returns** Zero-based slot index, or -1 if absent.

### HashBlock

```csharp
private int HashBlock(ulong diskBlk)
```

Computes a well-mixed hash bucket index for &lt;paramref name="diskBlk"/&gt;.

| Parameter | Description |
| --- | --- |
| `diskBlk` | On-disk 4 KB block index. |

**Returns** Bucket index in 0..1023.

### HashInsert

```csharp
private void HashInsert(ulong diskBlk, int slot)
```

Inserts (&lt;paramref name="diskBlk"/&gt;, &lt;paramref name="slot"/&gt;) into the open-addressed lookup table.

| Parameter | Description |
| --- | --- |
| `diskBlk` | On-disk 4 KB block index. |
| `slot` | Zero-based cache slot index. |

### HashRemove

```csharp
private void HashRemove(ulong diskBlk, int slot)
```

Removes (&lt;paramref name="diskBlk"/&gt;, &lt;paramref name="slot"/&gt;) from the open-addressed lookup table using a tombstone.

| Parameter | Description |
| --- | --- |
| `diskBlk` | On-disk 4 KB block index. |
| `slot` | Zero-based cache slot index. |

### SelectVictimSlot

```csharp
private int SelectVictimSlot()
```

Selects an unused slot or the least-recently-used clean unpinned slot for eviction.

**Returns** Zero-based slot index, or -1 if every slot is dirty or pinned.
