[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.DirectoryTree`

**Declared access** `public`

Copy-on-Write 1-or-2-level 510-bucket hashed UTF-8 directory tree supporting 1..255 byte validated names, O(1) lookup, legacy 64-byte listings, and paginated UTF-8 listings.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `LeafMagic` | `uint` | Magic header identifying a 4 KB packed directory leaf block ("DLF2"). |
| `RootMagic` | `uint` | Magic header identifying a 4 KB 510-bucket hashed directory root block ("DIR2"). |

[Constructor](#constructor) / [DeferFreeDirectoryTree](#deferfreedirectorytree) / [FindChild](#findchild) / [InsertChild](#insertchild) / [ListLegacy64](#listlegacy64) / [ListUtf8](#listutf8) / [Release](#release) / [RemoveChild](#removechild) / [RemoveChildByInode](#removechildbyinode)

### Constructor

```csharp
public DirectoryTree(MetadataBlockCache cache, AllocationGroupAllocator alloc)
```

Initializes a new Copy-on-Write directory tree manager.

| Parameter | Description |
| --- | --- |
| `cache` | Shared metadata block cache. |
| `alloc` | Shared Copy-on-Write block allocator. |

### DeferFreeDirectoryTree

```csharp
public void DeferFreeDirectoryTree(ulong dirRootBlk)
```

Releases any remaining empty directory root or leaf blocks onto the deferred-free list when an empty directory is removed.

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | Directory tree root block index (0 if already empty). |

### FindChild

```csharp
public bool FindChild(
    ulong dirRootBlk,
    ulong nameVaddr,
    uint nameLen,
    out uint outChildInode,
    out uint outKind
)
```

Searches directory tree &lt;paramref name="dirRootBlk"/&gt; for an exact UTF-8 match of (&lt;paramref name="nameVaddr"/&gt;, &lt;paramref name="nameLen"/&gt;).

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | On-disk 4 KB root block of the directory (0 means empty). |
| `nameVaddr` | Readable virtual base address of the validated UTF-8 filename. |
| `nameLen` | Byte length of the filename (1..255). |
| `outChildInode` | Receives the matching child inode identifier, or 0 if absent. |
| `outKind` | Receives the matching child inode kind, or 0 if absent. |

**Returns** True when a matching entry was found.

### InsertChild

```csharp
public bool InsertChild(
    ref ulong dirRootBlk,
    ulong nameVaddr,
    uint nameLen,
    uint childInode,
    uint childKind
)
```

Inserts a new unique UTF-8 directory entry into &lt;paramref name="dirRootBlk"/&gt;, automatically promoting a full single leaf to a 510-bucket "DIR2" hash root.

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | Directory tree root block updated in place after Copy-on-Write mutation. |
| `nameVaddr` | Readable virtual base address of the validated UTF-8 filename. |
| `nameLen` | Byte length of the filename (1..255). |
| `childInode` | Child inode identifier to store. |
| `childKind` | Child inode kind (KindDirectory or KindFile). |

**Returns** True when the entry was inserted cleanly.

### ListLegacy64

```csharp
public void ListLegacy64(
    ulong dirRootBlk,
    uint parentInode,
    InodeTree inodeTree,
    ulong dstVaddr,
    out ulong outCount
)
```

Writes up to 64 legacy 64-byte directory entry records into &lt;paramref name="dstVaddr"/&gt; for backward-compatible FsOpListDir callers.

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | Directory tree root block index. |
| `parentInode` | Parent directory inode identifier stored in each record. |
| `inodeTree` | Inode tree used to populate file sizes, block counts, and hashes. |
| `dstVaddr` | Writable 4 KB destination buffer address. |
| `outCount` | Receives the number of 64-byte records written (0..64). |

### ListUtf8

```csharp
public void ListUtf8(
    ulong dirRootBlk,
    ulong startCursor,
    InodeTree inodeTree,
    ulong dstVaddr,
    ulong dstBytes,
    out ulong outCount,
    out ulong outNextCursor
)
```

Writes paginated variable-length 8-byte-aligned UTF-8 directory records starting at linear entry index &lt;paramref name="startCursor"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | Directory tree root block index. |
| `startCursor` | Zero-based linear entry cursor to resume from. |
| `inodeTree` | Inode tree used to populate byte lengths and content hashes. |
| `dstVaddr` | Writable output VMO virtual base address. |
| `dstBytes` | Total writable byte capacity of &lt;paramref name="dstVaddr"/&gt;. |
| `outCount` | Receives the number of entries written into this page. |
| `outNextCursor` | Receives the next cursor index, or 0 when the directory end has been reached. |

### Release

```csharp
public void Release()
```

Releases heap arrays owned by this directory tree manager.

### RemoveChild

```csharp
public bool RemoveChild(
    ref ulong dirRootBlk,
    ulong nameVaddr,
    uint nameLen,
    out uint outRemovedInode
)
```

Removes the matching UTF-8 entry from &lt;paramref name="dirRootBlk"/&gt; via Copy-on-Write and defers any emptied leaf blocks.

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | Directory tree root block updated in place after Copy-on-Write mutation. |
| `nameVaddr` | Readable virtual base address of the validated UTF-8 filename. |
| `nameLen` | Byte length of the filename (1..255). |
| `outRemovedInode` | Receives the removed child inode identifier. |

**Returns** True when the entry existed and was removed cleanly.

### RemoveChildByInode

```csharp
public bool RemoveChildByInode(ref ulong dirRootBlk, uint targetInode)
```

Removes the directory entry referencing &lt;paramref name="targetInode"/&gt; from &lt;paramref name="dirRootBlk"/&gt; via Copy-on-Write without requiring the old filename.

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | Directory tree root block updated in place after Copy-on-Write mutation. |
| `targetInode` | Child inode identifier to detach from this directory. |

**Returns** True when a matching entry was located and removed cleanly.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `BucketCount` | `ulong` | Number of hash bucket pointers stored inside a 4 KB "DIR2" root block ((4096 - 16) / 8 = 510). |
| `EntryHeaderBytes` | `uint` | Fixed byte header size of one variable-length directory entry before UTF-8 name bytes. |
| `LeafHeaderBytes` | `uint` | Byte size of the 16-byte leaf header (\[Magic:4, EntryCount:2, UsedBytes:2, NextOverflowBlk:8\]). |
| `_alloc` | `AllocationGroupAllocator` | Shared Copy-on-Write allocation group block allocator. |
| `_cache` | `MetadataBlockCache` | Shared metadata block cache. |
| `_tmpChainBlks` | `ulong[]` | Reusable leaf-chain ancestor scratch array avoiding per-unlink heap allocations. |

[AppendRecordToLeaf](#appendrecordtoleaf) / [BytesEqual](#bytesequal) / [CollectLegacyLeafChain](#collectlegacyleafchain) / [CollectUtf8LeafChain](#collectutf8leafchain) / [ComputeRecLen](#computereclen) / [DeferFreeLeafChain](#deferfreeleafchain) / [FindInLeafChain](#findinleafchain) / [InitEmptyLeaf](#initemptyleaf) / [InsertIntoHashRoot](#insertintohashroot) / [PromoteSingleLeafToHashRoot](#promotesingleleaftohashroot) / [RemoveByInodeFromLeafChain](#removebyinodefromleafchain) / [RemoveFromLeafChain](#removefromleafchain)

### AppendRecordToLeaf

```csharp
private void AppendRecordToLeaf(
    ulong leafVaddr,
    uint childInode,
    ulong nameHash,
    uint childKind,
    ulong nameVaddr,
    uint nameLen,
    uint recLen
)
```

Appends one directory entry record to a "DLF2" leaf with verified remaining space.

| Parameter | Description |
| --- | --- |
| `leafVaddr` | Mapped writable 4 KB leaf virtual base address. |
| `childInode` | Child inode identifier. |
| `nameHash` | 64-bit FNV-1a hash of the UTF-8 filename. |
| `childKind` | Child inode kind. |
| `nameVaddr` | Readable source virtual base address of the filename. |
| `nameLen` | Filename byte length. |
| `recLen` | Precomputed 8-byte-aligned record length. |

### BytesEqual

```csharp
private bool BytesEqual(ulong a, ulong b, uint len)
```

Compares &lt;paramref name="len"/&gt; bytes at &lt;paramref name="a"/&gt; and &lt;paramref name="b"/&gt; for exact equality.

| Parameter | Description |
| --- | --- |
| `a` | First readable address. |
| `b` | Second readable address. |
| `len` | Byte length to compare. |

**Returns** True when all bytes match identically.

### CollectLegacyLeafChain

```csharp
private void CollectLegacyLeafChain(
    ulong headBlk,
    uint parentInode,
    InodeTree inodeTree,
    ulong dstVaddr,
    ref ulong count
)
```

Collects up to 64 legacy 64-byte directory entry records from one "DLF2" leaf chain.

| Parameter | Description |
| --- | --- |
| `headBlk` | Chain head disk block index. |
| `parentInode` | Parent directory inode identifier. |
| `inodeTree` | Inode tree for reading child metadata. |
| `dstVaddr` | Writable 4 KB destination buffer. |
| `count` | Running count of records written. |

### CollectUtf8LeafChain

```csharp
private void CollectUtf8LeafChain(
    ulong headBlk,
    ulong startCursor,
    InodeTree inodeTree,
    ulong dstVaddr,
    ulong dstBytes,
    ref ulong seen,
    ref ulong written,
    ref ulong usedBytes,
    ref bool hitLimit
)
```

Collects paginated variable-length UTF-8 directory records from one "DLF2" leaf chain.

| Parameter | Description |
| --- | --- |
| `headBlk` | Chain head disk block index. |
| `startCursor` | Linear entry index to begin emitting from. |
| `inodeTree` | Inode tree for child sizes and hashes. |
| `dstVaddr` | Writable output buffer virtual base address. |
| `dstBytes` | Output buffer byte capacity. |
| `seen` | Total entries walked so far across buckets. |
| `written` | Entries written into &lt;paramref name="dstVaddr"/&gt;. |
| `usedBytes` | Bytes consumed inside &lt;paramref name="dstVaddr"/&gt;. |
| `hitLimit` | Set true once the output buffer cannot fit the next entry. |

### ComputeRecLen

```csharp
private uint ComputeRecLen(uint nameLen)
```

Computes the 8-byte-aligned record byte length for a UTF-8 filename of &lt;paramref name="nameLen"/&gt; bytes.

| Parameter | Description |
| --- | --- |
| `nameLen` | Filename byte length (1..255). |

**Returns** Record byte size aligned to 8 bytes.

### DeferFreeLeafChain

```csharp
private void DeferFreeLeafChain(ulong headBlk)
```

Defers all blocks in a "DLF2" leaf chain onto the allocator's deferred-free list.

| Parameter | Description |
| --- | --- |
| `headBlk` | Starting leaf block index. |

### FindInLeafChain

```csharp
private bool FindInLeafChain(
    ulong headBlk,
    ulong nameHash,
    ulong nameVaddr,
    uint nameLen,
    out uint outChildInode,
    out uint outKind
)
```

Scans a "DLF2" leaf overflow chain for an exact (hash, length, bytes) match.

| Parameter | Description |
| --- | --- |
| `headBlk` | Starting leaf disk block index. |
| `nameHash` | 64-bit FNV-1a hash of the target filename. |
| `nameVaddr` | Target filename virtual base address. |
| `nameLen` | Target filename byte length. |
| `outChildInode` | Receives matching child inode identifier. |
| `outKind` | Receives matching child kind. |

**Returns** True when a matching entry was found.

### InitEmptyLeaf

```csharp
private void InitEmptyLeaf(ulong vaddr, ulong nextOverflow)
```

Initializes a 4 KB block as an empty "DLF2" directory leaf.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped 4 KB destination address. |
| `nextOverflow` | Next overflow leaf block index, or 0. |

### InsertIntoHashRoot

```csharp
private bool InsertIntoHashRoot(
    ref ulong dirRootBlk,
    uint childInode,
    ulong nameHash,
    uint childKind,
    ulong nameVaddr,
    uint nameLen,
    uint recLen
)
```

Inserts one entry into the appropriate bucket leaf chain of a "DIR2" hash root via Copy-on-Write.

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | "DIR2" root block index updated in place. |
| `childInode` | Child inode identifier. |
| `nameHash` | 64-bit FNV-1a hash of the UTF-8 filename. |
| `childKind` | Child inode kind. |
| `nameVaddr` | Readable source virtual base address of the filename. |
| `nameLen` | Filename byte length. |
| `recLen` | Precomputed 8-byte-aligned record length. |

**Returns** True when the entry was inserted cleanly.

### PromoteSingleLeafToHashRoot

```csharp
private bool PromoteSingleLeafToHashRoot(ref ulong dirRootBlk)
```

Promotes a full single "DLF2" leaf directory into a 2-level 510-bucket "DIR2" hash root via Copy-on-Write.

| Parameter | Description |
| --- | --- |
| `dirRootBlk` | Single-leaf block updated in place to the new "DIR2" root block. |

**Returns** True when all existing entries were redistributed cleanly.

### RemoveByInodeFromLeafChain

```csharp
private bool RemoveByInodeFromLeafChain(ref ulong headBlk, uint targetInode)
```

Scans a "DLF2" leaf chain for &lt;paramref name="targetInode"/&gt; and removes its record via Copy-on-Write.

| Parameter | Description |
| --- | --- |
| `headBlk` | Chain head disk block index updated in place. |
| `targetInode` | Child inode identifier to remove. |

**Returns** True when the entry existed in this chain and was removed cleanly.

### RemoveFromLeafChain

```csharp
private bool RemoveFromLeafChain(
    ref ulong headBlk,
    ulong nameHash,
    ulong nameVaddr,
    uint nameLen,
    out uint outRemovedInode
)
```

Removes one matching entry from a "DLF2" leaf chain via Copy-on-Write, unlinking any leaf that becomes empty.

| Parameter | Description |
| --- | --- |
| `headBlk` | Chain head disk block index updated in place (may become 0 if the chain becomes empty). |
| `nameHash` | 64-bit FNV-1a hash of the target filename. |
| `nameVaddr` | Readable source virtual base address of the target filename. |
| `nameLen` | Target filename byte length. |
| `outRemovedInode` | Receives the removed child inode identifier. |

**Returns** True when the entry was found and removed cleanly.
