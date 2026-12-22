[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.InodeTree`

**Declared access** `public`

Uniform 3-level Copy-on-Write Inode Radix Tree supporting up to 8,388,608 dynamic 128-byte inodes with O(1) lookup and subtree containment checks.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `FlagSystemProtected` | `uint` | Inode flag marking one of the pinned top-level directories that cannot be unlinked, removed, or renamed. |
| `KindDirectory` | `uint` | Inode kind value indicating a directory. |
| `KindFile` | `uint` | Inode kind value indicating a regular file. |
| `KindFree` | `uint` | Inode kind value indicating an unused slot. |
| `LiveInodeCount` | `ulong` | Exact count of active directory and regular-file inodes on the volume. |
| `MaxInodeId` | `uint` | Maximum supported dynamic inode identifier (512 L1 x 512 leaves x 32 inodes - 1). |
| `NextInodeId` | `ulong` | Next monotonic inode identifier to issue when the free-inode recycle stack is empty. |
| `RecordSize` | `ulong` | Byte size of one on-disk inode record (32 inodes per 4 KB leaf page). |
| `RootBlk` | `ulong` | On-disk 4 KB block index of the Level-2 inode radix root page. |

[Constructor](#constructor) / [AllocateInodeId](#allocateinodeid) / [CopyInodeOut](#copyinodeout) / [FormatRoot](#formatroot) / [GetCreatedUtc](#getcreatedutc) / [GetModifiedUtc](#getmodifiedutc) / [IsLiveDirectory](#islivedirectory) / [IsWithinSubtree](#iswithinsubtree) / [MountExisting](#mountexisting) / [ReadInode](#readinode) / [ReadInodeKind](#readinodekind) / [ReadModifiedUtc](#readmodifiedutc) / [RecycleInodeId](#recycleinodeid) / [Release](#release) / [SetModifiedUtc](#setmodifiedutc) / [SetTimestamps](#settimestamps) / [WriteInodeCow](#writeinodecow)

### Constructor

```csharp
public InodeTree(MetadataBlockCache cache, AllocationGroupAllocator alloc)
```

Initializes a new dynamic Copy-on-Write inode tree bound to &lt;paramref name="cache"/&gt; and &lt;paramref name="alloc"/&gt;.

| Parameter | Description |
| --- | --- |
| `cache` | Metadata block cache. |
| `alloc` | Allocation group block allocator. |

### AllocateInodeId

```csharp
public uint AllocateInodeId()
```

Allocates the next available inode identifier, reusing recently unlinked IDs before advancing &lt;see cref="NextInodeId"/&gt;.

**Returns** Allocated one-based inode identifier, or 0 if exhausted.

### CopyInodeOut

```csharp
public bool CopyInodeOut(uint inodeId, ulong[] dst16)
```

Copies the 128-byte inode record of &lt;paramref name="inodeId"/&gt; into a 16-qword local array so callers never hold cache pointers across nested allocations.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based inode identifier. |
| `dst16` | Destination 16-qword array receiving the 128-byte record. |

**Returns** True when the inode record was found and copied.

### FormatRoot

```csharp
public bool FormatRoot()
```

Allocates an empty Level-2 inode radix root block for a freshly formatted volume.

**Returns** True when the root page was allocated cleanly.

### GetCreatedUtc

```csharp
public ulong GetCreatedUtc(ulong[] rec16)
```

Extracts the 40-bit created UTC timestamp from a 16-qword inode record.

| Parameter | Description |
| --- | --- |
| `rec16` | Source 16-qword inode record array. |

**Returns** 40-bit Unix UTC creation seconds.

### GetModifiedUtc

```csharp
public ulong GetModifiedUtc(ulong[] rec16)
```

Extracts the 40-bit modified UTC timestamp from a 16-qword inode record.

| Parameter | Description |
| --- | --- |
| `rec16` | Source 16-qword inode record array. |

**Returns** 40-bit Unix UTC modification seconds.

### IsLiveDirectory

```csharp
public bool IsLiveDirectory(uint inodeId)
```

Checks whether &lt;paramref name="inodeId"/&gt; refers to an active directory inode.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based inode identifier. |

**Returns** True when the inode is an active directory.

### IsWithinSubtree

```csharp
public bool IsWithinSubtree(uint targetInode, uint scopedRootInode)
```

Checks whether &lt;paramref name="targetInode"/&gt; lies within the directory subtree rooted at &lt;paramref name="scopedRootInode"/&gt; (cycle-guarded at 64 hops).

| Parameter | Description |
| --- | --- |
| `targetInode` | Target file or directory inode identifier. |
| `scopedRootInode` | Allowed subtree root directory inode identifier. |

**Returns** True when &lt;paramref name="targetInode"/&gt; equals or descends from &lt;paramref name="scopedRootInode"/&gt;.

### MountExisting

```csharp
public void MountExisting(ulong rootBlk, ulong nextInodeId, ulong liveInodeCount)
```

Loads existing inode tree state from a validated mounted BasaltFS v2 superblock.

| Parameter | Description |
| --- | --- |
| `rootBlk` | Level-2 inode radix root block index. |
| `nextInodeId` | Next monotonic inode identifier recorded in the superblock. |
| `liveInodeCount` | Live inode count recorded in the superblock. |

### ReadInode

```csharp
public bool ReadInode(uint inodeId, out int outSlot, out ulong outRecVaddr)
```

Resolves &lt;paramref name="inodeId"/&gt; read-only through the 3-level inode radix tree without allocating blocks.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based inode identifier. |
| `outSlot` | Receives the resident cache slot of the leaf page. |
| `outRecVaddr` | Receives the mapped virtual address of the 128-byte inode record. |

**Returns** True when the leaf page exists and was loaded into cache.

### ReadInodeKind

```csharp
public uint ReadInodeKind(uint inodeId)
```

Reads the kind field of &lt;paramref name="inodeId"/&gt; without modifying any blocks.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based inode identifier. |

**Returns** Inode kind (KindFree, KindDirectory, or KindFile).

### ReadModifiedUtc

```csharp
public ulong ReadModifiedUtc(ulong recVaddr)
```

Extracts the 40-bit modified UTC timestamp directly from a mapped on-disk 128-byte inode record.

| Parameter | Description |
| --- | --- |
| `recVaddr` | Mapped readable virtual address of the 128-byte inode record. |

**Returns** 40-bit Unix UTC modification seconds.

### RecycleInodeId

```csharp
public void RecycleInodeId(uint inodeId)
```

Returns a freed inode identifier (&gt; 6) to the fast recycle stack.

| Parameter | Description |
| --- | --- |
| `inodeId` | Freed inode identifier. |

### Release

```csharp
public void Release()
```

Releases heap arrays owned by this inode tree.

### SetModifiedUtc

```csharp
public void SetModifiedUtc(ulong[] rec16, ulong modifiedUtc)
```

Updates only the 40-bit modified UTC timestamp inside &lt;paramref name="rec16"/&gt; without disturbing kind, flags, or extent count.

| Parameter | Description |
| --- | --- |
| `rec16` | Mutable 16-qword inode record array. |
| `modifiedUtc` | Unix UTC modification timestamp (low 40 bits stored). |

### SetTimestamps

```csharp
public void SetTimestamps(
    ulong[] rec16,
    uint inodeId,
    ulong createdUtc,
    ulong modifiedUtc
)
```

Encodes a 24-bit inode identifier, 40-bit created UTC timestamp, and 40-bit modified UTC timestamp into &lt;paramref name="rec16"/&gt;.

| Parameter | Description |
| --- | --- |
| `rec16` | Mutable 16-qword inode record array. |
| `inodeId` | One-based inode identifier (1..8,388,607). |
| `createdUtc` | Unix UTC creation timestamp (low 40 bits stored). |
| `modifiedUtc` | Unix UTC modification timestamp (low 40 bits stored). |

### WriteInodeCow

```csharp
public bool WriteInodeCow(uint inodeId, ulong[] src16)
```

Writes a 16-qword (128-byte) inode record into the 3-level Copy-on-Write inode radix tree, updating &lt;see cref="LiveInodeCount"/&gt; automatically.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based inode identifier. |
| `src16` | Source 16-qword array holding the complete 128-byte inode record. |

**Returns** True when the CoW path update succeeded cleanly.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `FreeStackCap` | `int` | Capacity of the O(1) recently freed inode recycling stack. |
| `_alloc` | `AllocationGroupAllocator` | Shared Copy-on-Write allocation group block allocator. |
| `_cache` | `MetadataBlockCache` | Shared zero-copy Copy-on-Write metadata block cache. |
| `_freeStack` | `uint[]` | Recycle stack of freed user inode identifiers (&gt; 6) for fast O(1) reuse. |
| `_freeTop` | `int` | Current entry count stored in &lt;see cref="_freeStack"/&gt;. |
