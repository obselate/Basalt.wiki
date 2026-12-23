[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.BasaltFsVolume`

**Declared access** `public`

Crash-consistent BasaltFS volume manager with A/B Copy-on-Write superblocks, 128 MB allocation groups up to 16 TB, 3-level CoW inode radix trees, inline+tree extents, 255-byte UTF-8 directories, scoped directory containment, bounded VMO page cache, and multi-GB chunked streaming I/O.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `InodeApps` | `uint` | Pinned protected "/apps" directory inode identifier. |
| `InodePkgs` | `uint` | Pinned protected "/pkgs" directory inode identifier. |
| `InodeRoot` | `uint` | Pinned root directory inode identifier ("/"). |
| `InodeSystem` | `uint` | Pinned protected "/system" directory inode identifier. |
| `InodeUsers` | `uint` | Pinned protected "/users" directory inode identifier. |
| `InodeVolumes` | `uint` | Pinned protected "/volumes" directory inode identifier. |
| `SuperblockMagic` | `ulong` | Magic signature identifying a formatted BasaltFS superblock. |

[Constructor](#constructor) / [Constructor (2)](#constructor-2) / [AbortWriteStream](#abortwritestream) / [CommitWriteStream](#commitwritestream) / [FormatVolume](#formatvolume) / [GetBackendTag](#getbackendtag) / [HasActiveStreams](#hasactivestreams) / [InitializeAndMount](#initializeandmount) / [InitializeSecondaryMount](#initializesecondarymount) / [IsInSubtree](#isinsubtree) / [IsLiveDirectoryInSubtree](#islivedirectoryinsubtree) / [IsReadOnly](#isreadonly) / [ListDirectoryLegacy](#listdirectorylegacy) / [ListDirectoryUtf8](#listdirectoryutf8) / [LookupPath](#lookuppath) / [MakeDirectory](#makedirectory) / [OnClientDisconnected](#onclientdisconnected) / [OpenFileReadOnlyVmo](#openfilereadonlyvmo) / [OpenWriteStream](#openwritestream) / [QueryBackend](#querybackend) / [QueryTimestamps](#querytimestamps) / [ReadBlocks4K](#readblocks4k) / [ReadFileRange](#readfilerange) / [RemountFromDisk](#remountfromdisk) / [RemoveDirectory](#removedirectory) / [RenameEntry](#renameentry) / [SetAllocGroupHint](#setallocgrouphint) / [Shutdown](#shutdown) / [SimulatePowerLossAndRecover](#simulatepowerlossandrecover) / [StatEntry](#statentry) / [StatVolume](#statvolume) / [SyncVolume](#syncvolume) / [UnlinkFile](#unlinkfile) / [WriteBlocks4K](#writeblocks4k) / [WriteFileFromVmo](#writefilefromvmo) / [WriteStreamChunk](#writestreamchunk)

### Constructor

```csharp
public BasaltFsVolume(ulong dirEp, ulong dirRingVaddr, ulong preferredBackendTag)
```

Initializes a new unmounted root BasaltFS volume manager bound to the Supervisor directory channel.

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor directory channel endpoint handle. |
| `dirRingVaddr` | Mapped virtual base address of the Supervisor directory ring. |
| `preferredBackendTag` | Preferred block service tag (BLK.AHCI, BLK.USB, or 0 for BLK.NVME). |

### Constructor (2)

```csharp
public BasaltFsVolume(
    ulong dirEp,
    ulong dirRingVaddr,
    ulong preferredBackendTag,
    int slotIndex,
    ulong ramVmo,
    ulong ramBytes,
    bool readOnly
)
```

Initializes a secondary mounted BasaltFS volume manager isolated at slot offset &lt;paramref name="slotIndex"/&gt; (`1..4`).

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor directory channel endpoint handle. |
| `dirRingVaddr` | Mapped virtual base address of the Supervisor directory ring. |
| `preferredBackendTag` | Preferred block service tag (BLK.NVME, BLK.AHCI, BLK.USB, or 0 for RAM VMO). |
| `slotIndex` | Disjoint virtual-address slot index (`1..4`). |
| `ramVmo` | Optional caller-transferred RAM block device VMO handle, or 0 for `BLK.*`. |
| `ramBytes` | Byte length of &lt;paramref name="ramVmo"/&gt; (4 KB-aligned), or 0. |
| `readOnly` | True to enforce strict read-only mount semantics. |

### AbortWriteStream

```csharp
public int AbortWriteStream(int clientSlot, ulong streamId)
```

Aborts one uncommitted write stream owned by &lt;paramref name="clientSlot"/&gt; and reclaims its deferred extents.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Calling client session slot index. |
| `streamId` | One-based write stream identifier. |

**Returns** RpcOk when aborted cleanly, or RpcErrInvalid when the stream is not owned by the caller.

### CommitWriteStream

```csharp
public int CommitWriteStream(
    int clientSlot,
    ulong streamId,
    out ulong outInodeId,
    out ulong outGeneration,
    out ulong outHash
)
```

Atomically links and commits an open write stream into its target directory via Copy-on-Write.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Caller client session slot index. |
| `streamId` | One-based stream identifier. |
| `outInodeId` | Receives the committed file inode identifier. |
| `outGeneration` | Receives the committed superblock generation. |
| `outHash` | Receives the final 64-bit FNV-1a content digest. |

**Returns** RpcOk on success, or negative RPC status.

### FormatVolume

```csharp
public int FormatVolume(ulong confirmMagic)
```

Formats a clean BasaltFS volume with the 5 protected root directories after verifying confirmation magic, reconnecting a held unrecognized physical disk when active.

| Parameter | Description |
| --- | --- |
| `confirmMagic` | Must equal SipServiceProtocol.FormatConfirmMagic. |

**Returns** RpcOk on success, or a negative RPC error code.

### GetBackendTag

```csharp
public ulong GetBackendTag()
```

Returns the active block service tag backing this volume.

**Returns** 8-byte ASCII block service tag.

### HasActiveStreams

```csharp
public bool HasActiveStreams()
```

Returns true when at least one uncommitted write stream is open on this volume.

**Returns** True if any write stream slot is active.

### InitializeAndMount

```csharp
public bool InitializeAndMount()
```

Allocates internal VMOs, connects to the authorized block driver, and mounts BasaltFS, auto-formatting only if blocks 0 and 1 are entirely zero or falling back to temporary RAM storage without modifying an unrecognized physical partition.

**Returns** True when either the physical volume or temporary storage fallback is mounted and ready.

### InitializeSecondaryMount

```csharp
public bool InitializeSecondaryMount(bool allowFormat)
```

Allocates internal VMOs, attaches the block backend or RAM VMO, and mounts BasaltFS with optional explicit initial format.

| Parameter | Description |
| --- | --- |
| `allowFormat` | True when the caller supplied FormatConfirmMagic to authorize formatting an unformatted writable secondary mount. |

**Returns** True when the volume is mounted and ready for filesystem operations.

### IsInSubtree

```csharp
public bool IsInSubtree(uint inodeId, uint scopedRootInode)
```

Checks whether &lt;paramref name="inodeId"/&gt; lies within &lt;paramref name="scopedRootInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `inodeId` | Target inode identifier. |
| `scopedRootInode` | Allowed subtree root directory inode. |

**Returns** True when &lt;paramref name="inodeId"/&gt; equals or descends from &lt;paramref name="scopedRootInode"/&gt;.

### IsLiveDirectoryInSubtree

```csharp
public bool IsLiveDirectoryInSubtree(uint inodeId, uint scopedRootInode)
```

Checks whether &lt;paramref name="inodeId"/&gt; is an active directory inside &lt;paramref name="scopedRootInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `inodeId` | Candidate directory inode identifier. |
| `scopedRootInode` | Caller's allowed subtree root directory inode. |

**Returns** True when &lt;paramref name="inodeId"/&gt; is a live directory within the allowed subtree.

### IsReadOnly

```csharp
public bool IsReadOnly()
```

Returns true when this volume was mounted read-only.

**Returns** True if read-only.

### ListDirectoryLegacy

```csharp
public int ListDirectoryLegacy(
    uint scopedRoot,
    uint dirInodeId,
    ulong outVmoGrant,
    out ulong outCount
)
```

Writes up to 64 legacy 64-byte directory entry records for &lt;paramref name="dirInodeId"/&gt; into a caller-transferred 4 KB output VMO.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Caller's allowed subtree root directory inode. |
| `dirInodeId` | Target directory inode identifier. |
| `outVmoGrant` | Caller-transferred writable 4 KB output VMO grant. |
| `outCount` | Receives number of 64-byte records written. |

**Returns** RpcOk on success, or negative RPC status.

### ListDirectoryUtf8

```csharp
public int ListDirectoryUtf8(
    uint scopedRoot,
    uint dirInodeId,
    ulong startCursor,
    ulong vmoBytes,
    ulong outVmoGrant,
    out ulong outCount,
    out ulong outNextCursor
)
```

Writes paginated variable-length 8-byte-aligned UTF-8 directory records for &lt;paramref name="dirInodeId"/&gt; into a caller-transferred output VMO (4..64 KB).

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Caller's allowed subtree root directory inode. |
| `dirInodeId` | Target directory inode identifier. |
| `startCursor` | Zero-based linear entry cursor to resume from. |
| `vmoBytes` | Byte capacity of &lt;paramref name="outVmoGrant"/&gt; (4096..65536). |
| `outVmoGrant` | Caller-transferred writable output VMO grant. |
| `outCount` | Receives entry count written in this page. |
| `outNextCursor` | Receives next cursor to continue pagination, or 0 when complete. |

**Returns** RpcOk on success, or negative RPC status.

### LookupPath

```csharp
public int LookupPath(
    uint scopedRoot,
    uint baseDirInode,
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out ulong outInode,
    out ulong outParent,
    out ulong outMeta,
    out ulong outByteLen
)
```

Resolves a relative or absolute UTF-8 path inside &lt;paramref name="scopedRoot"/&gt; into parent inode, leaf inode (0 if absent), leaf span, kind, and byte length.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Caller's allowed subtree root directory inode. |
| `baseDirInode` | Starting directory inode for relative paths. |
| `flags` | Request flags (FsFlagRingPath when reading path from client ring). |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outInode` | Receives resolved target inode (0 if leaf does not yet exist). |
| `outParent` | Receives parent directory inode. |
| `outMeta` | Receives packed (leafOff &lt;&lt; 32) \| (leafLen &lt;&lt; 16) \| kind. |
| `outByteLen` | Receives file byte length (or directory child count). |

**Returns** RpcOk when all intermediate directories existed and leaf syntax is valid, or negative RPC status.

### MakeDirectory

```csharp
public int MakeDirectory(
    uint parentInodeId,
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out ulong outInodeId,
    out ulong outGeneration
)
```

Creates a new subdirectory under &lt;paramref name="parentInodeId"/&gt; and commits via Copy-on-Write.

| Parameter | Description |
| --- | --- |
| `parentInodeId` | Parent directory inode identifier. |
| `flags` | Request flags (FsFlagRingPath, FsFlagNoSync). |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outInodeId` | Receives the newly allocated directory inode identifier. |
| `outGeneration` | Receives the committed (or current) superblock generation. |

**Returns** RpcOk on success, or negative RPC status.

### OnClientDisconnected

```csharp
public void OnClientDisconnected(int clientSlot)
```

Aborts any uncommitted write streams belonging to disconnected session &lt;paramref name="clientSlot"/&gt;.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Zero-based client session slot index. |

### OpenFileReadOnlyVmo

```csharp
public int OpenFileReadOnlyVmo(
    uint scopedRoot,
    uint parentOrInode,
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out ulong outRoGrant,
    out ulong outInodeId,
    out ulong outByteLen,
    out ulong outHash
)
```

Opens a file (&lt;= 64 MB) by inode or (parent, name) and derives a zero-copy attenuated read-only VMO capability from the associative FIFO page cache.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Caller's allowed subtree root directory inode. |
| `parentOrInode` | Parent directory inode when a name is supplied, or direct file inode when name0 == 0 and FsFlagRingPath is clear. |
| `flags` | Request flags (FsFlagRingPath for 1..255 byte UTF-8 leaf lookup). |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset (0 for direct inode open). |
| `name1` | Inline chunk 1 or ring byte length. |
| `outRoGrant` | Receives the attenuated read-only VMO handle. |
| `outInodeId` | Receives the opened file inode identifier. |
| `outByteLen` | Receives exact file byte length. |
| `outHash` | Receives verified 64-bit FNV-1a digest. |

**Returns** RpcOk on success, RpcErrTooLarge if file &gt; 64 MB, or negative RPC status.

### OpenWriteStream

```csharp
public int OpenWriteStream(
    int clientSlot,
    uint parentInodeId,
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out ulong outStreamId
)
```

Opens a chunked write stream for a multi-GB file under &lt;paramref name="parentInodeId"/&gt;.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Owning client session slot index. |
| `parentInodeId` | Parent directory inode identifier. |
| `flags` | Request flags (FsFlagRingPath, FsFlagCreateExclusive, FsFlagNoSync). |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outStreamId` | Receives the one-based stream handle (1..8). |

**Returns** RpcOk on success, or negative RPC status.

### QueryBackend

```csharp
public void QueryBackend(
    out ulong outBackendTag,
    out ulong outTotalBlocks,
    out ulong outUsedBlocks,
    out ulong outSerial
)
```

Returns active block backend tag, total blocks, used blocks, and 8-byte ASCII serial identifier.

| Parameter | Description |
| --- | --- |
| `outBackendTag` | Receives BLK.NVME, BLK.AHCI, or BLK.USB. |
| `outTotalBlocks` | Receives total 4 KB volume blocks. |
| `outUsedBlocks` | Receives allocated 4 KB volume blocks. |
| `outSerial` | Receives the 8-byte ASCII serial word. |

### QueryTimestamps

```csharp
public int QueryTimestamps(
    uint scopedRoot,
    uint inodeId,
    out ulong outCreatedUtc,
    out ulong outModifiedUtc,
    out ulong outKind,
    out ulong outByteLen
)
```

Queries the 40-bit created and modified UTC timestamps, inode kind, and byte length for &lt;paramref name="inodeId"/&gt; inside &lt;paramref name="scopedRoot"/&gt;.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Caller's allowed subtree root directory inode. |
| `inodeId` | Target inode identifier. |
| `outCreatedUtc` | Receives 40-bit created Unix UTC seconds. |
| `outModifiedUtc` | Receives 40-bit modified Unix UTC seconds. |
| `outKind` | Receives inode kind (KindDirectory or KindFile). |
| `outByteLen` | Receives byte length (file size or directory child count). |

**Returns** RpcOk on success, RpcErrDenied outside subtree, or RpcErrNotFound if free.

### ReadBlocks4K

```csharp
public bool ReadBlocks4K(ulong stagingPage, ulong startBlock4K, uint blockCount)
```

Reads &lt;paramref name="blockCount"/&gt; 4 KB blocks from disk into &lt;see cref="DmaStagingBase"/&gt; page &lt;paramref name="stagingPage"/&gt; with automatic reconnect on block driver respawn.

| Parameter | Description |
| --- | --- |
| `stagingPage` | Starting 4 KB page index inside the 2 MB DMA staging VMO. |
| `startBlock4K` | Starting 64-bit 4 KB filesystem block index on disk. |
| `blockCount` | Number of contiguous 4 KB blocks to read. |

**Returns** True when the zero-copy block read succeeded.

### ReadFileRange

```csharp
public int ReadFileRange(
    uint scopedRoot,
    uint fileInodeId,
    ulong byteOffset,
    ulong byteCount,
    ulong outVmoGrant,
    out ulong outBytesRead,
    out ulong outTotalBytes,
    out ulong outHash
)
```

Reads up to 4 MB starting at arbitrary byte offset &lt;paramref name="byteOffset"/&gt; from regular file &lt;paramref name="fileInodeId"/&gt; into a caller writable VMO grant.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Caller's allowed subtree root directory inode. |
| `fileInodeId` | Target regular file inode identifier. |
| `byteOffset` | Starting byte offset inside the file. |
| `byteCount` | Desired byte length to read (1..4 MB). |
| `outVmoGrant` | Caller-transferred writable output VMO grant. |
| `outBytesRead` | Receives actual bytes copied into &lt;paramref name="outVmoGrant"/&gt;. |
| `outTotalBytes` | Receives exact total file byte length. |
| `outHash` | Receives the file's 64-bit FNV-1a content digest. |

**Returns** RpcOk on success, or negative RPC status.

### RemountFromDisk

```csharp
public int RemountFromDisk()
```

Discards all cached VMOs and metadata cache blocks, aborts uncommitted streams, and remounts strictly from disk.

**Returns** RpcOk on success, or RpcErrIo.

### RemoveDirectory

```csharp
public int RemoveDirectory(
    uint parentInodeId,
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out ulong outInodeId,
    out ulong outGeneration
)
```

Removes an empty non-protected subdirectory under &lt;paramref name="parentInodeId"/&gt; in O(1) using ChildCount and commits via Copy-on-Write.

| Parameter | Description |
| --- | --- |
| `parentInodeId` | Parent directory inode identifier. |
| `flags` | Request flags (FsFlagRingPath, FsFlagNoSync). |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outInodeId` | Receives the removed directory inode identifier. |
| `outGeneration` | Receives committed superblock generation. |

**Returns** RpcOk on success, or negative RPC status.

### RenameEntry

```csharp
public int RenameEntry(
    uint targetInodeId,
    uint dstParentId,
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out ulong outGeneration
)
```

Atomically moves or renames an existing file or directory inode into &lt;paramref name="dstParentId"/&gt; with cycle protection and optional regular-file replacement.

| Parameter | Description |
| --- | --- |
| `targetInodeId` | Existing file or directory inode identifier. |
| `dstParentId` | Destination parent directory inode identifier. |
| `flags` | Request flags (FsFlagRingPath, FsFlagNoSync, FsFlagReplaceExisting). |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outGeneration` | Receives committed superblock generation. |

**Returns** RpcOk on success, or negative RPC status.

### SetAllocGroupHint

```csharp
public void SetAllocGroupHint(ulong groupIdx, out ulong outGroupCount)
```

Updates the allocation group rover hint for subsequent allocations and returns the mounted allocation group count.

| Parameter | Description |
| --- | --- |
| `groupIdx` | Target zero-based allocation group index (out-of-range values reset the rover to 0). |
| `outGroupCount` | Receives the mounted volume allocation group count. |

### Shutdown

```csharp
public void Shutdown()
```

Flushes any pending writes, closes cached VMOs, disconnects the block driver, and releases internal resources cleanly.

### SimulatePowerLossAndRecover

```csharp
public int SimulatePowerLossAndRecover(
    ulong guardMagic,
    ulong tearMode,
    uint parentInodeId,
    out ulong outGen,
    out ulong outUsed,
    out ulong outLive
)
```

Controlled admin-only power-loss crash-consistency verification hook simulating torn CoW metadata writes (mode 1) or a torn inactive superblock checksum (mode 2) followed by a cold disk remount.

| Parameter | Description |
| --- | --- |
| `guardMagic` | Must equal SipServiceProtocol.CrashInjectMagic. |
| `tearMode` | 1 for torn uncommitted CoW metadata flush before superblock write, 2 for corrupted inactive superblock checksum. |
| `parentInodeId` | Live directory inode used for mode 1 uncommitted test file creation. |
| `outGen` | Receives mounted generation after cold disk recovery. |
| `outUsed` | Receives allocated block count after cold disk recovery. |
| `outLive` | Receives live inode count after cold disk recovery. |

**Returns** RpcOk when recovery succeeded cleanly.

### StatEntry

```csharp
public int StatEntry(
    uint scopedRoot,
    uint inodeId,
    out ulong outKind,
    out ulong outByteLen,
    out ulong outHash,
    out ulong outParent
)
```

Queries metadata fields for &lt;paramref name="inodeId"/&gt; inside &lt;paramref name="scopedRoot"/&gt;.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Caller's allowed subtree root directory inode. |
| `inodeId` | Target inode identifier. |
| `outKind` | Receives inode kind. |
| `outByteLen` | Receives file byte length or directory child count. |
| `outHash` | Receives file FNV-1a content hash (or 0 for directories). |
| `outParent` | Receives parent inode identifier (clamped to scopedRoot if at root). |

**Returns** RpcOk on success, or negative RPC status.

### StatVolume

```csharp
public void StatVolume(
    out ulong outTotalBlocks,
    out ulong outUsedBlocks,
    out ulong outLiveInodes,
    out ulong outGeneration
)
```

Returns total 4 KB blocks, allocated 4 KB blocks, live inode count, and committed superblock generation.

| Parameter | Description |
| --- | --- |
| `outTotalBlocks` | Receives total 4 KB blocks. |
| `outUsedBlocks` | Receives allocated 4 KB blocks. |
| `outLiveInodes` | Receives live directory and regular-file inode count. |
| `outGeneration` | Receives current committed superblock generation. |

### SyncVolume

```csharp
public int SyncVolume()
```

Flushes any pending deferred-sync Copy-on-Write transaction atomically to disk.

**Returns** RpcOk on success, or RpcErrIo if flush failed.

### UnlinkFile

```csharp
public int UnlinkFile(
    uint parentInodeId,
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out ulong outInodeId,
    out ulong outGeneration
)
```

Deletes a regular file under &lt;paramref name="parentInodeId"/&gt;, defers its extents and extent tree, invalidates its cache VMO, and commits via Copy-on-Write.

| Parameter | Description |
| --- | --- |
| `parentInodeId` | Parent directory inode identifier. |
| `flags` | Request flags (FsFlagRingPath, FsFlagNoSync). |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outInodeId` | Receives the unlinked file inode identifier. |
| `outGeneration` | Receives committed superblock generation. |

**Returns** RpcOk on success, or negative RPC status.

### WriteBlocks4K

```csharp
public bool WriteBlocks4K(ulong stagingPage, ulong startBlock4K, uint blockCount)
```

Writes &lt;paramref name="blockCount"/&gt; 4 KB blocks from &lt;see cref="DmaStagingBase"/&gt; page &lt;paramref name="stagingPage"/&gt; to disk with automatic reconnect on block driver respawn.

| Parameter | Description |
| --- | --- |
| `stagingPage` | Starting 4 KB page index inside the 2 MB DMA staging VMO. |
| `startBlock4K` | Starting 64-bit 4 KB filesystem block index on disk. |
| `blockCount` | Number of contiguous 4 KB blocks to write. |

**Returns** True when the zero-copy block write succeeded.

### WriteFileFromVmo

```csharp
public int WriteFileFromVmo(
    uint parentInodeId,
    ulong byteLen,
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    ulong srcVmoGrant,
    out ulong outInodeId,
    out ulong outGeneration,
    out ulong outHash
)
```

Creates or atomically replaces a regular file (0..64 MB) from a caller-transferred VMO grant via Copy-on-Write.

| Parameter | Description |
| --- | --- |
| `parentInodeId` | Parent directory inode identifier. |
| `byteLen` | Exact file payload byte length (0..64 MB). |
| `flags` | Request flags (FsFlagRingPath, FsFlagNoSync, FsFlagCreateExclusive). |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `srcVmoGrant` | Caller-transferred VMO grant carrying file payload bytes. |
| `outInodeId` | Receives committed file inode identifier. |
| `outGeneration` | Receives committed superblock generation. |
| `outHash` | Receives 64-bit FNV-1a content digest. |

**Returns** RpcOk on success, or negative RPC status.

### WriteStreamChunk

```csharp
public int WriteStreamChunk(
    int clientSlot,
    ulong streamId,
    ulong chunkBytes,
    ulong chunkVmoGrant,
    out ulong outCumulativeBytes
)
```

Appends up to 4 MB of chunk data from &lt;paramref name="chunkVmoGrant"/&gt; onto open write stream &lt;paramref name="streamId"/&gt;.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Caller client session slot index. |
| `streamId` | One-based stream identifier returned by OpenWriteStream. |
| `chunkBytes` | Exact valid byte length inside &lt;paramref name="chunkVmoGrant"/&gt; (1..4 MB). |
| `chunkVmoGrant` | Caller-transferred readable chunk VMO grant. |
| `outCumulativeBytes` | Receives total bytes written to the stream so far. |

**Returns** RpcOk on success, or negative RPC status.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `BlkRingBase` | `ulong` | Virtual base address for the client-owned 4 KB block-service session ring. |
| `ClientScratchBase` | `ulong` | Virtual scratch window for mapping caller file/list/stream VMOs (64 MB window). |
| `DataTransferByteOffset` | `ulong` | Byte offset inside &lt;see cref="DmaStagingBase"/&gt; reserved for bulk file data DMA transfers (+8 KB). |
| `DataTransferStagingPage` | `ulong` | Starting 4 KB page index inside &lt;see cref="DmaStagingBase"/&gt; reserved for bulk file data DMA transfers (pages 2..129). |
| `DmaStagingBase` | `ulong` | Virtual base address for the 2 MB DMA staging and metadata cache VMO (512 pages). |
| `DmaStagingBytes` | `ulong` | Total byte length of the DMA staging and metadata cache VMO (2 MB = 512 pages). |
| `FormatModeAlways` | `uint` | Mount format policy always formatting after explicit caller confirmation. |
| `FormatModeNever` | `uint` | Mount format policy never formatting an unrecognized volume. |
| `FormatModeOnlyIfBlank` | `uint` | Mount format policy formatting only when both superblock blocks (0 and 1) are entirely zero. |
| `HeldRamFallbackBytes` | `ulong` | Fallback temporary RAM volume size if task quota rejects 16 MB (4 MB). |
| `HeldRamPrimaryBytes` | `ulong` | Primary temporary RAM volume size used when a physical BasaltFS partition is unrecognized (16 MB). |
| `MaxCachedFiles` | `int` | Maximum simultaneously cached root file VMOs retained by FS.EXE to stay well below the task handle ceiling. |
| `MaxStreamChunkBytes` | `ulong` | Maximum single streaming read or write chunk VMO byte size (4 MB). |
| `MaxTransferChunkBlocks4K` | `uint` | Maximum 4 KB blocks transferred in a single NVMe/AHCI/USB block RPC chunk (128 blocks = 512 KB). |
| `MaxWholeFileBytes` | `ulong` | Maximum single-VMO whole-file byte size supported by FsOpWriteFile and FsOpReadFileRoVmo (64 MB). |
| `PathScratchBase` | `ulong` | Virtual base address for the 4 KB internal UTF-8 path and name scratch VMO. |
| `VmoCacheHashCap` | `int` | Hash table bucket count for O(1) inode-to-cache-slot lookup across arbitrary 23-bit inode IDs. |
| `VmoCacheHashMask` | `int` | Bitmask for wrapping VMO cache hash bucket indices. |
| `_alloc` | `AllocationGroupAllocator` | Demand-paged 128 MB Copy-on-Write allocation group block allocator. |
| `_backendBlocks4K` | `ulong` | Total 4 KB blocks reported by the connected block backend. |
| `_backendSerial` | `ulong` | 8-byte ASCII serial identifier reported by the active block backend. |
| `_backendServiceTag` | `ulong` | Active block backend service tag (BLK.NVME, BLK.AHCI, or BLK.USB). |
| `_blkEp` | `ulong` | Active client endpoint handle connected to the block storage service. |
| `_blkRingVmo` | `ulong` | Client-owned root VMO backing the block service session ring. |
| `_cacheFifoNext` | `int` | Next circular FIFO eviction cursor inside &lt;see cref="_cacheInode"/&gt;. |
| `_cacheHash` | `int[]` | Associative FIFO VMO cache hash index storing (slot + 1), 0 for empty, or -1 for tombstone. |
| `_cacheInode` | `uint[]` | Associative FIFO VMO cache inode identifiers (128 slots). |
| `_cacheVmo` | `ulong[]` | Associative FIFO VMO cache root VMO handles (128 slots). |
| `_dirEp` | `ulong` | Supervisor directory channel endpoint handle for connecting to BLK.\*. |
| `_dirRingVaddr` | `ulong` | Mapped virtual base address of the 4 KB Supervisor directory session ring. |
| `_dirs` | `DirectoryTree` | Copy-on-Write 1-or-2-level hashed UTF-8 directory tree manager. |
| `_dmaBufSlot` | `ulong` | Registered buffer slot index on the block service for &lt;see cref="_dmaVmo"/&gt;. |
| `_dmaVmo` | `ulong` | Root 2 MB DMA staging and metadata cache VMO handle. |
| `_generation` | `ulong` | Committed A/B superblock generation counter. |
| `_heldBackendTag` | `ulong` | Physical block service tag remembered while &lt;see cref="_heldUnrecognizedDisk"/&gt; is active. |
| `_heldUnrecognizedDisk` | `bool` | True when an unrecognized physical BasaltFS volume was left untouched and temporary RAM storage is active. |
| `_inodes` | `InodeTree` | Uniform 3-level Copy-on-Write inode radix tree. |
| `_metaCache` | `MetadataBlockCache` | Zero-copy DMA-resident Copy-on-Write metadata block cache. |
| `_nextReqId` | `ulong` | Running client RPC correlation counter. |
| `_pathScratchVmo` | `ulong` | Internal 4 KB UTF-8 path staging scratch VMO handle. |
| `_ramBytes` | `ulong` | Byte length of &lt;see cref="_ramVmo"/&gt; when non-zero (4 KB-aligned). |
| `_ramMapBase` | `ulong` | Virtual base address for an optional RAM-backed block device VMO mapping (up to 16 MB). |
| `_ramVmo` | `ulong` | Optional caller-transferred RAM block device VMO handle for secondary RAM mounts, or 0 for `BLK.*`. |
| `_readOnly` | `bool` | True when this mounted volume enforces strict read-only access. |
| `_streams` | `FsWriteStreamTable` | Concurrent chunked write-stream state table. |

[CommitMetadataAtomic](#commitmetadataatomic) / [ConnectBlockService](#connectblockservice) / [CreateDirectoryInternal](#createdirectoryinternal) / [DisconnectBlockSession](#disconnectblocksession) / [EnterHeldTemporaryStorageMode](#enterheldtemporarystoragemode) / [ExecuteBlockIoWithRetry](#executeblockiowithretry) / [ExtractLeafNameToScratch](#extractleafnametoscratch) / [ExtractPathToScratch](#extractpathtoscratch) / [FindCachedVmo](#findcachedvmo) / [FinishMutationCommit](#finishmutationcommit) / [FlushDisk](#flushdisk) / [FormatFreshVolume](#formatfreshvolume) / [GetParentInode](#getparentinode) / [InsertCachedInode](#insertcachedinode) / [InvalidateAllCaches](#invalidateallcaches) / [InvalidateCachedInode](#invalidatecachedinode) / [IsValidSuperblock](#isvalidsuperblock) / [MountOrFormatInternal](#mountorformatinternal) / [NextReqId](#nextreqid) / [WriteLiteralBytes](#writeliteralbytes)

### CommitMetadataAtomic

```csharp
private bool CommitMetadataAtomic()
```

Drains deferred frees into CoW bitmaps, flushes all dirty CoW metadata blocks, issues disk flush, writes the inactive A/B superblock, and issues final disk flush.

**Returns** True when the new superblock generation persisted durably.

### ConnectBlockService

```csharp
private bool ConnectBlockService()
```

Connects to the authorized block driver via Supervisor and registers the 2 MB DMA staging VMO.

**Returns** True when connected, geometry queried, and DMA VMO registered.

### CreateDirectoryInternal

```csharp
private int CreateDirectoryInternal(
    uint parentInodeId,
    ulong nameVaddr,
    uint nameLen,
    uint flagsBits,
    out ulong outNewId
)
```

Creates one directory entry inside &lt;paramref name="parentInodeId"/&gt; without committing the superblock yet.

| Parameter | Description |
| --- | --- |
| `parentInodeId` | Live parent directory inode identifier. |
| `nameVaddr` | Validated UTF-8 directory name virtual base address. |
| `nameLen` | Filename byte length (1..255). |
| `flagsBits` | Inode flags bitmask (e.g. FlagSystemProtected). |
| `outNewId` | Receives newly allocated directory inode identifier. |

**Returns** RpcOk on success, or negative RPC status.

### DisconnectBlockSession

```csharp
private void DisconnectBlockSession()
```

Closes the active block backend session endpoint and unmaps its 4 KB session ring VMO.

### EnterHeldTemporaryStorageMode

```csharp
private bool EnterHeldTemporaryStorageMode()
```

Disconnects an unrecognized physical disk without writing to it, allocates a private temporary RAM VMO, and formats temporary storage so the console boots safely.

**Returns** True when temporary memory storage was initialized and formatted cleanly.

### ExecuteBlockIoWithRetry

```csharp
private bool ExecuteBlockIoWithRetry(
    uint opCode,
    ulong stagingPage,
    ulong startBlock4K,
    uint blockCount
)
```

Executes one zero-copy 64-bit LBA block read or write over the connected block driver with transparent crash/respawn reconnect.

| Parameter | Description |
| --- | --- |
| `opCode` | BlkOpReadBlocks or BlkOpWriteBlocks. |
| `stagingPage` | Starting 4 KB page index inside the 2 MB DMA staging VMO. |
| `startBlock4K` | Starting 64-bit 4 KB block index on disk. |
| `blockCount` | Number of contiguous 4 KB blocks to transfer. |

**Returns** True when the block operation completed cleanly.

### ExtractLeafNameToScratch

```csharp
private bool ExtractLeafNameToScratch(
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out uint outLen
)
```

Copies and validates a single UTF-8 leaf filename (1..255 bytes) into &lt;see cref="PathScratchBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `flags` | Request flags bitmask. |
| `ringVaddr` | Client 4 KB session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outLen` | Receives validated byte length (1..255). |

**Returns** True when the extracted leaf name passed strict UTF-8 component validation.

### ExtractPathToScratch

```csharp
private bool ExtractPathToScratch(
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out uint outLen
)
```

Copies a full relative or absolute UTF-8 path (1..1024 bytes) from inline chunks or client ring into &lt;see cref="PathScratchBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `flags` | Request flags bitmask. |
| `ringVaddr` | Client 4 KB session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outLen` | Receives copied byte length. |

**Returns** True when a non-empty bounded path was extracted.

### FindCachedVmo

```csharp
private ulong FindCachedVmo(uint inodeId)
```

Looks up a cached root file VMO for &lt;paramref name="inodeId"/&gt; in O(1) expected time.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based file inode identifier. |

**Returns** Cached root VMO handle, or 0 on miss.

### FinishMutationCommit

```csharp
private bool FinishMutationCommit(uint flags)
```

Commits immediately for synchronous mutations or automatically checkpoints deferred-sync batches when dirty metadata exceeds threshold.

| Parameter | Description |
| --- | --- |
| `flags` | Request flags bitmask. |

**Returns** True when durability or checkpoint criteria succeeded.

### FlushDisk

```csharp
private bool FlushDisk()
```

Issues BlkOpFlush to the connected block driver with automatic reconnect on driver respawn.

**Returns** True when flush completed cleanly.

### FormatFreshVolume

```csharp
private bool FormatFreshVolume()
```

Initializes a clean BasaltFS volume with the 5 protected top-level directories (/system, /pkgs, /apps, /users, /volumes) plus standard bootstrap subdirectories and commits Generation 1.

**Returns** True when the formatted volume committed durably to disk.

### GetParentInode

```csharp
private uint GetParentInode(uint inodeId, uint fallback)
```

Returns the parent directory inode identifier of &lt;paramref name="inodeId"/&gt;, clamping to &lt;paramref name="fallback"/&gt; if absent.

| Parameter | Description |
| --- | --- |
| `inodeId` | Target inode identifier. |
| `fallback` | Fallback inode identifier. |

**Returns** Parent inode identifier.

### InsertCachedInode

```csharp
private void InsertCachedInode(uint inodeId, ulong rootVmo)
```

Inserts (&lt;paramref name="inodeId"/&gt;, &lt;paramref name="rootVmo"/&gt;) into the bounded 128-slot associative FIFO VMO page cache.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based file inode identifier. |
| `rootVmo` | Verified root VMO handle holding file bytes. |

### InvalidateAllCaches

```csharp
private void InvalidateAllCaches()
```

Invalidates and revokes every cached read-only file VMO and clears the associative lookup table.

### InvalidateCachedInode

```csharp
private void InvalidateCachedInode(uint inodeId)
```

Invalidates and revokes the cached root file VMO for &lt;paramref name="inodeId"/&gt; if present.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based file inode identifier. |

### IsValidSuperblock

```csharp
private bool IsValidSuperblock(ulong sbVaddr)
```

Validates magic, generation, geometry, root pointers, and 64-bit FNV-1a checksum of a 4 KB BasaltFS superblock page.

| Parameter | Description |
| --- | --- |
| `sbVaddr` | Mapped virtual base address of the 4 KB superblock page. |

**Returns** True when the superblock is intact and valid.

### MountOrFormatInternal

```csharp
private bool MountOrFormatInternal(uint formatMode, bool allowHeldFallback)
```

Reads Superblocks A and B, mounts the highest valid BasaltFS generation, formats only according to &lt;paramref name="formatMode"/&gt;, or enters temporary RAM storage without writing to an unrecognized physical disk.

| Parameter | Description |
| --- | --- |
| `formatMode` | FormatModeNever, FormatModeOnlyIfBlank, or FormatModeAlways. |
| `allowHeldFallback` | True on the root boot mount to fall back to private temporary RAM storage when a physical partition is unrecognized or unreadable. |

**Returns** True when the volume is mounted cleanly.

### NextReqId

```csharp
private ulong NextReqId()
```

Allocates the next monotonic client RPC correlation identifier.

**Returns** Unique non-zero request identifier.

### WriteLiteralBytes

```csharp
private uint WriteLiteralBytes(ulong dstVaddr, string lit)
```

Writes an ASCII literal string into &lt;paramref name="dstVaddr"/&gt; and returns its byte length.

| Parameter | Description |
| --- | --- |
| `dstVaddr` | Writable destination address. |
| `lit` | ASCII literal string. |

**Returns** Byte length written.
