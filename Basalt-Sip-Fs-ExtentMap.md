[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.ExtentMap`

**Declared access** `public`

Copy-on-Write file extent map managing 4 inline extents inside each 128-byte inode record plus a 2-level CoW Extent Tree (up to 131,076 extents per file).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ExtentsPerLeaf` | `uint` | Number of 16-byte extents stored inside one 4 KB extent-tree leaf page. |
| `InlineCapacity` | `uint` | Number of (PhysStartBlk4K, BlockCount4K) extents stored inline inside an inode record (+0x40..+0x7F). |
| `MaxExtents` | `uint` | Maximum total extents supported per file (4 inline + 512 leaves x 256 extents = 131,076). |

### AppendExtent

```csharp
public static bool AppendExtent(
    MetadataBlockCache cache,
    AllocationGroupAllocator alloc,
    ulong[] rec16,
    ulong physStart,
    ulong blockCount
)
```

Appends (&lt;paramref name="physStart"/&gt;, &lt;paramref name="blockCount"/&gt;) to an inode's extent map, coalescing adjacent physical runs and spilling cleanly past 4 inline extents into a 2-level CoW Extent Tree.

| Parameter | Description |
| --- | --- |
| `cache` | Shared metadata block cache. |
| `alloc` | Shared Copy-on-Write block allocator. |
| `rec16` | In-memory 16-qword copy of the 128-byte inode record updated in place. |
| `physStart` | Starting physical 4 KB disk block index. |
| `blockCount` | Contiguous 4 KB block count (&gt; 0). |

**Returns** True when the extent was coalesced or appended cleanly.

### DeferFreeAll

```csharp
public static void DeferFreeAll(
    MetadataBlockCache cache,
    AllocationGroupAllocator alloc,
    ulong[] rec16
)
```

Enqueues all file data extents and extent-tree metadata blocks onto &lt;paramref name="alloc"/&gt;'s deferred-free list.

| Parameter | Description |
| --- | --- |
| `cache` | Shared metadata block cache. |
| `alloc` | Shared Copy-on-Write block allocator. |
| `rec16` | In-memory 16-qword copy of the file's 128-byte inode record. |

### ResolveLogicalBlock

```csharp
public static bool ResolveLogicalBlock(
    MetadataBlockCache cache,
    ulong[] rec16,
    ulong logicalBlk,
    out ulong outPhysBlk,
    out ulong outRunBlocks
)
```

Resolves logical 4 KB file block &lt;paramref name="logicalBlk"/&gt; to its physical disk block and remaining contiguous run length.

| Parameter | Description |
| --- | --- |
| `cache` | Shared metadata block cache. |
| `rec16` | In-memory 16-qword copy of the file's 128-byte inode record. |
| `logicalBlk` | Zero-based logical 4 KB block index inside the file. |
| `outPhysBlk` | Receives the matching physical 4 KB disk block index. |
| `outRunBlocks` | Receives the remaining contiguous blocks available from &lt;paramref name="outPhysBlk"/&gt;. |

**Returns** True when &lt;paramref name="logicalBlk"/&gt; fell within the file's extent list.
