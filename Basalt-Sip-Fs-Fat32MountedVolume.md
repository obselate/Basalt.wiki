[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.Fat32MountedVolume`

**Declared access** `public`

Zero-GC read-only FAT32 mounted volume reader supporting 8.3 and VFAT LFN UTF-8 filenames over `BLK.*` or RAM block VMOs.

## Public members

[Constructor](#constructor) / [GetBackendTag](#getbackendtag) / [InitializeAndMount](#initializeandmount) / [IsInSubtree](#isinsubtree) / [IsLiveDirectoryInSubtree](#islivedirectoryinsubtree) / [ListDirectoryLegacy](#listdirectorylegacy) / [ListDirectoryUtf8](#listdirectoryutf8) / [LookupPath](#lookuppath) / [LookupPathDirect](#lookuppathdirect) / [OpenFileReadOnlyVmo](#openfilereadonlyvmo) / [QueryTimestamps](#querytimestamps) / [ReadFileRange](#readfilerange) / [Shutdown](#shutdown) / [StatEntry](#statentry) / [StatVolume](#statvolume)

### Constructor

```csharp
public Fat32MountedVolume(
    ulong dirEp,
    ulong dirRingVaddr,
    ulong backendTag,
    int slotIndex,
    ulong ramVmo,
    ulong ramBytes
)
```

Initializes a new unmounted read-only FAT32 volume reader at disjoint virtual slot &lt;paramref name="slotIndex"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor directory channel endpoint handle. |
| `dirRingVaddr` | Mapped virtual base address of the Supervisor directory ring. |
| `backendTag` | Block service tag (`BLK.USB`, `BLK.AHCI`, `BLK.NVME`), or 0 for RAM VMO. |
| `slotIndex` | Disjoint virtual-address slot index (`1..4`). |
| `ramVmo` | Optional caller-transferred RAM block VMO handle, or 0. |
| `ramBytes` | Byte length of &lt;paramref name="ramVmo"/&gt;, or 0. |

### GetBackendTag

```csharp
public ulong GetBackendTag()
```

Returns the backing block service tag.

**Returns** 8-byte ASCII block service tag.

### InitializeAndMount

```csharp
public bool InitializeAndMount()
```

Connects the block backend or RAM VMO, validates the FAT32 BPB, and indexes directories and files read-only.

**Returns** True when a valid FAT32 volume was mounted cleanly.

### IsInSubtree

```csharp
public bool IsInSubtree(uint inodeId, uint scopedRoot)
```

Checks whether &lt;paramref name="inodeId"/&gt; equals or descends from &lt;paramref name="scopedRoot"/&gt;.

| Parameter | Description |
| --- | --- |
| `inodeId` | Target local inode ID. |
| `scopedRoot` | Subtree root local inode ID. |

**Returns** True when &lt;paramref name="inodeId"/&gt; lies within &lt;paramref name="scopedRoot"/&gt;.

### IsLiveDirectoryInSubtree

```csharp
public bool IsLiveDirectoryInSubtree(uint inodeId, uint scopedRoot)
```

Checks whether &lt;paramref name="inodeId"/&gt; is an active directory inside &lt;paramref name="scopedRoot"/&gt;.

| Parameter | Description |
| --- | --- |
| `inodeId` | Local inode ID (`1..256`). |
| `scopedRoot` | Allowed local subtree root inode ID. |

**Returns** True when &lt;paramref name="inodeId"/&gt; is a live directory inside &lt;paramref name="scopedRoot"/&gt;.

### ListDirectoryLegacy

```csharp
public int ListDirectoryLegacy(
    uint scopedRoot,
    uint dirInodeId,
    ulong outVmoGrant,
    out ulong outCount
)
```

Lists up to 64 direct children of &lt;paramref name="dirInodeId"/&gt; in 64-byte legacy records.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Allowed local subtree root inode. |
| `dirInodeId` | Target local directory inode ID. |
| `outVmoGrant` | Caller writable 4 KB output VMO grant. |
| `outCount` | Receives number of records written. |

**Returns** RpcOk or negative RPC status.

### ListDirectoryUtf8

```csharp
public int ListDirectoryUtf8(
    uint scopedRoot,
    uint dirInodeId,
    ulong startCursor,
    ulong outBufBytes,
    ulong outVmoGrant,
    out ulong outCount,
    out ulong outNextCursor
)
```

Lists paginated variable-length UTF-8 directory records matching `DirectoryTree.ListUtf8`.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Allowed local subtree root inode. |
| `dirInodeId` | Target local directory inode ID. |
| `startCursor` | Zero-based linear child cursor. |
| `outBufBytes` | Byte capacity of &lt;paramref name="outVmoGrant"/&gt;. |
| `outVmoGrant` | Caller writable output VMO grant. |
| `outCount` | Receives number of records written. |
| `outNextCursor` | Receives next pagination cursor, or 0 at end. |

**Returns** RpcOk or negative RPC status.

### LookupPath

```csharp
public int LookupPath(
    uint scopedRoot,
    uint baseInodeId,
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

Resolves a relative or absolute UTF-8 path inside this read-only FAT32 volume.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Caller's allowed local subtree root directory inode. |
| `baseInodeId` | Relative base directory inode (0 defaults to &lt;paramref name="scopedRoot"/&gt;). |
| `flags` | Request flags (`FsFlagRingPath`). |
| `ringVaddr` | Mapped 4 KB client session ring base address. |
| `name0` | Inline chunk 0 or ring path byte offset. |
| `name1` | Inline chunk 1 or ring path byte length. |
| `outInode` | Receives resolved local inode ID, or 0 if final component is missing. |
| `outParent` | Receives parent directory local inode ID. |
| `outMeta` | Receives packed `(leafOff << 32) \| (leafLen << 16) \| kind`. |
| `outByteLen` | Receives regular file byte length. |

**Returns** RpcOk on valid lookup, or negative RPC status.

### LookupPathDirect

```csharp
public int LookupPathDirect(
    uint scopedRoot,
    uint baseInodeId,
    ulong srcAddr,
    uint pathLen,
    out ulong outInode,
    out ulong outParent,
    out ulong outMeta,
    out ulong outByteLen
)
```

Resolves a path slice directly from readable memory &lt;paramref name="srcAddr"/&gt; (length &lt;paramref name="pathLen"/&gt;).

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Allowed local subtree root inode. |
| `baseInodeId` | Base directory local inode (0 for &lt;paramref name="scopedRoot"/&gt;). |
| `srcAddr` | Readable virtual address of UTF-8 path bytes. |
| `pathLen` | Path byte length (`0..1024`). |
| `outInode` | Receives resolved local inode ID, or 0 if missing. |
| `outParent` | Receives parent directory local inode ID. |
| `outMeta` | Receives packed kind/leaf metadata. |
| `outByteLen` | Receives file byte length. |

**Returns** RpcOk or negative RPC status.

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

Reads a FAT32 regular file into a freshly allocated read-only VMO grant matching `BasaltFsVolume.OpenFileReadOnlyVmo`.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Allowed local subtree root inode. |
| `parentOrInode` | Target file local inode (when name1 == 0) or parent directory inode. |
| `flags` | Request flags (`FsFlagRingPath`). |
| `ringVaddr` | Mapped 4 KB client session ring base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length (0 to open by inode). |
| `outRoGrant` | Receives attenuated read-only VMO grant. |
| `outInodeId` | Receives local file inode ID. |
| `outByteLen` | Receives exact file byte length. |
| `outHash` | Receives 64-bit FNV-1a content digest. |

**Returns** RpcOk or negative RPC status.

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

Queries UTC timestamps for local &lt;paramref name="inodeId"/&gt; inside &lt;paramref name="scopedRoot"/&gt;.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Allowed local subtree root inode. |
| `inodeId` | Target local inode ID. |
| `outCreatedUtc` | Receives modified/created UTC seconds. |
| `outModifiedUtc` | Receives modified UTC seconds. |
| `outKind` | Receives kind. |
| `outByteLen` | Receives byte length. |

**Returns** RpcOk or negative RPC status.

### ReadFileRange

```csharp
public int ReadFileRange(
    uint scopedRoot,
    uint fileInodeId,
    ulong byteOffset,
    ulong reqBytes,
    ulong outVmoGrant,
    out ulong outReadBytes,
    out ulong outFileLen,
    out ulong outFileHash
)
```

Reads an arbitrary byte range from a FAT32 regular file into a caller writable VMO grant.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Allowed local subtree root inode. |
| `fileInodeId` | Local file inode ID. |
| `byteOffset` | Starting byte offset in file. |
| `reqBytes` | Requested byte count. |
| `outVmoGrant` | Caller writable destination VMO grant. |
| `outReadBytes` | Receives exact bytes copied. |
| `outFileLen` | Receives total file byte length. |
| `outFileHash` | Receives 0. |

**Returns** RpcOk or negative RPC status.

### Shutdown

```csharp
public void Shutdown()
```

Unmaps and revokes all block channel handles, DMA/RAM VMOs, and SipHeap node tables cleanly.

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

Queries metadata for local &lt;paramref name="inodeId"/&gt; inside &lt;paramref name="scopedRoot"/&gt;.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Allowed local subtree root inode. |
| `inodeId` | Target local inode ID. |
| `outKind` | Receives kind (1=dir, 2=file). |
| `outByteLen` | Receives file byte length or child count. |
| `outHash` | Receives 0 (or file content digest when read). |
| `outParent` | Receives parent local inode ID. |

**Returns** RpcOk or negative RPC status.

### StatVolume

```csharp
public void StatVolume(
    out ulong outTotalBlocks,
    out ulong outUsedBlocks,
    out ulong outLiveInodes,
    out ulong outGeneration
)
```

Returns total 4 KB blocks, approximate used blocks, indexed live node count, and generation 1.

| Parameter | Description |
| --- | --- |
| `outTotalBlocks` | Receives total 4 KB blocks. |
| `outUsedBlocks` | Receives approximate allocated 4 KB blocks. |
| `outLiveInodes` | Receives indexed directory and file count. |
| `outGeneration` | Receives fixed generation 1 for read-only FAT32. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `DmaBytes` | `ulong` | Size of the internal DMA staging VMO in bytes (64 KB = 16 pages). |
| `MaxCachedFiles` | `int` | Maximum cached read-only file VMOs held per mounted FAT32 volume. |
| `MaxClusterHops` | `int` | Maximum FAT32 cluster chain hops followed per directory or file read to guard against corrupt cycles. |
| `MaxNodes` | `int` | Maximum indexed directory and file nodes cached per mounted FAT32 volume (inode 1 = mount root). |
| `NameStride` | `int` | Maximum UTF-8 filename byte length stored per indexed FAT32 entry. |
| `_backendSerial` | `ulong` | Hardware serial word reported by the backing block device. |
| `_backendTag` | `ulong` | Preferred block service tag (`BLK.USB`, `BLK.AHCI`, `BLK.NVME`), or 0 for RAM VMO. |
| `_blkEp` | `ulong` | Connected block service client endpoint handle, or 0. |
| `_blkRingBase` | `ulong` | Disjoint virtual base address for this mount's block session ring VMO. |
| `_blkRingVmo` | `ulong` | Client-owned 4 KB block session ring VMO handle, or 0. |
| `_cacheHash` | `ulong[]` | Cached 64-bit FNV-1a hashes for entries in &lt;see cref="_cacheVmo"/&gt;. |
| `_cacheInode` | `uint[]` | Local inode IDs cached in the bounded FIFO read-only file VMO cache. |
| `_cacheNext` | `int` | Next FIFO eviction slot index (`0..15`) in the read-only file VMO cache. |
| `_cacheVmo` | `ulong[]` | Root read-only file VMO handles held in the bounded FIFO cache. |
| `_clientScratchBase` | `ulong` | Disjoint virtual base address for mapping caller output/file VMOs. |
| `_dirEp` | `ulong` | Supervisor directory channel endpoint handle for connecting to `BLK.*`. |
| `_dirRingVaddr` | `ulong` | Mapped virtual base address of the Supervisor directory session ring. |
| `_dmaBase` | `ulong` | Disjoint virtual base address for this mount's 64 KB DMA staging VMO. |
| `_dmaBufSlot` | `ulong` | Registered DMA buffer slot on the connected block service. |
| `_dmaVmo` | `ulong` | Internal 64 KB DMA staging VMO handle, or 0. |
| `_fatSz32` | `uint` | Sectors per FAT32 allocation table. |
| `_firstDataSec` | `ulong` | First data sector relative to &lt;see cref="_partStartLba"/&gt;. |
| `_nextReqId` | `ulong` | Running RPC correlation counter for outbound `BLK.*` calls. |
| `_nodeCluster` | `uint[]` | Per-node starting FAT32 cluster number. |
| `_nodeCount` | `int` | Number of indexed nodes in the flat catalog (`1..MaxNodes`, index 0 = inode 1 root). |
| `_nodeKind` | `uint[]` | Per-node kind (`1` = directory, `2` = regular file). |
| `_nodeModUtc` | `ulong[]` | Per-node modified Unix UTC seconds decoded from FAT directory timestamps. |
| `_nodeNameLen` | `ushort[]` | Per-node UTF-8 filename lengths. |
| `_nodeNames` | `byte[]` | Flat UTF-8 filename pool (`MaxNodes * NameStride` bytes). |
| `_nodeParent` | `uint[]` | Per-node parent local inode ID (`1` for root). |
| `_nodeSize` | `ulong[]` | Per-node file byte length (or direct child count for directories). |
| `_numFats` | `uint` | Number of FAT copies. |
| `_partStartLba` | `ulong` | Starting 512-byte LBA of the FAT32 partition (0 for superfloppy or MBR partition offset). |
| `_pathScratchBase` | `ulong` | Disjoint virtual base address for this mount's 4 KB path scratch VMO. |
| `_pathScratchVmo` | `ulong` | Internal 4 KB path scratch VMO handle, or 0. |
| `_ramBytes` | `ulong` | Byte length of &lt;see cref="_ramVmo"/&gt; when non-zero. |
| `_ramMapBase` | `ulong` | Disjoint virtual base address for mapping an optional RAM block VMO. |
| `_ramVmo` | `ulong` | Optional caller-transferred RAM block device VMO handle, or 0 for `BLK.*`. |
| `_rootClus` | `uint` | First cluster of the root directory (`>= 2`). |
| `_rsvdSecCnt` | `uint` | Reserved sector count preceding FAT 0. |
| `_secPerClus` | `uint` | Sectors per FAT32 cluster (power of two `1..128`). |
| `_totalClusters` | `uint` | Total number of valid clusters in the FAT32 data area. |
| `_totalSectors512` | `ulong` | Total 512-byte sectors reported by the backing block device. |

[AttachBackend](#attachbackend) / [ComputeShortNameChecksum](#computeshortnamechecksum) / [CopyPathIntoScratch](#copypathintoscratch) / [DecodeFatTimestampUtc](#decodefattimestamputc) / [DecodeLfnSlot](#decodelfnslot) / [DecodeShort83Name](#decodeshort83name) / [FindDirectChild](#finddirectchild) / [IndexDirectory](#indexdirectory) / [IsSafeFatEntryName](#issafefatentryname) / [LookupPathFromScratch](#lookuppathfromscratch) / [NextReqId](#nextreqid) / [ProbeFat32Bpb](#probefat32bpb) / [ReadFileBytesInto](#readfilebytesinto) / [ReadNextCluster](#readnextcluster) / [ReadSector512](#readsector512) / [ToLowerAscii](#tolowerascii) / [TryParseBpbAt](#tryparsebpbat)

### AttachBackend

```csharp
private bool AttachBackend()
```

Attaches either the transferred RAM block VMO or a `BLK.*` session via Supervisor.

**Returns** True when the backing storage is ready.

### ComputeShortNameChecksum

```csharp
private byte ComputeShortNameChecksum(ulong ent)
```

Computes the standard VFAT 8.3 short-name checksum over the 11-byte name field at &lt;paramref name="ent"/&gt;.

| Parameter | Description |
| --- | --- |
| `ent` | Readable virtual address of the 32-byte 8.3 directory entry. |

**Returns** 8-bit VFAT checksum.

### CopyPathIntoScratch

```csharp
private bool CopyPathIntoScratch(
    uint flags,
    ulong ringVaddr,
    ulong name0,
    ulong name1,
    out uint outLen
)
```

Copies a path argument from either the upper session ring path slot or inline 16-byte chunks into &lt;see cref="_pathScratchBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `flags` | Request flags bitmask. |
| `ringVaddr` | Mapped 4 KB client session ring base address. |
| `name0` | Inline chunk 0 or ring offset. |
| `name1` | Inline chunk 1 or byte length. |
| `outLen` | Receives copied byte length. |

**Returns** True when valid.

### DecodeFatTimestampUtc

```csharp
private ulong DecodeFatTimestampUtc(ushort fatDate, ushort fatTime)
```

Decodes packed FAT32 16-bit date and time fields into Unix UTC seconds.

| Parameter | Description |
| --- | --- |
| `fatDate` | Packed FAT date (`bits 15..9 = year-1980, 8..5 = month, 4..0 = day`). |
| `fatTime` | Packed FAT time (`bits 15..11 = hour, 10..5 = minute, 4..0 = sec/2`). |

**Returns** Unix UTC seconds, or 0 if date is zero.

### DecodeLfnSlot

```csharp
private void DecodeLfnSlot(ulong ent, byte[] dst, int baseIdx)
```

Decodes one 13-character VFAT LFN entry into ASCII/UTF-8 bytes at &lt;paramref name="baseIdx"/&gt; in &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `ent` | Readable virtual address of the 32-byte LFN directory entry. |
| `dst` | Destination 260-byte LFN staging buffer. |
| `baseIdx` | Starting character offset (`(seq - 1) * 13`). |

### DecodeShort83Name

```csharp
private int DecodeShort83Name(ulong ent, byte[] dst, int dstOff)
```

Decodes a standard 8.3 directory entry name into &lt;paramref name="dst"/&gt; at &lt;paramref name="dstOff"/&gt;.

| Parameter | Description |
| --- | --- |
| `ent` | Readable virtual address of the 32-byte directory entry. |
| `dst` | Destination byte array. |
| `dstOff` | Starting offset inside &lt;paramref name="dst"/&gt;. |

**Returns** Byte length written.

### FindDirectChild

```csharp
private uint FindDirectChild(uint parentIno, ulong nameAddr, uint nameLen)
```

Finds a direct child of &lt;paramref name="parentIno"/&gt; matching the UTF-8 name at &lt;paramref name="nameAddr"/&gt; case-insensitively (FAT semantics).

| Parameter | Description |
| --- | --- |
| `parentIno` | Parent directory local inode ID. |
| `nameAddr` | Readable virtual base address of the name bytes. |
| `nameLen` | Byte length of the target name. |

**Returns** Matching local inode ID (`2..256`), or 0 if not found.

### IndexDirectory

```csharp
private void IndexDirectory(uint dirIno, uint startCluster, int depth)
```

Recursively indexes direct children of one FAT32 directory cluster chain, decoding VFAT LFN and 8.3 names.

| Parameter | Description |
| --- | --- |
| `dirIno` | Local directory inode ID (`1..256`). |
| `startCluster` | Starting FAT32 cluster number of the directory. |
| `depth` | Current recursion depth (capped at 8). |

### IsSafeFatEntryName

```csharp
private bool IsSafeFatEntryName(byte[] buf, int off, int len)
```

Validates that a decoded FAT32 entry filename contains no path separators, control bytes, or dot-traversal names.

| Parameter | Description |
| --- | --- |
| `buf` | Flat filename storage array. |
| `off` | Starting offset inside &lt;paramref name="buf"/&gt;. |
| `len` | Decoded filename byte length. |

**Returns** True when the filename is safe to expose in the mount index.

### LookupPathFromScratch

```csharp
private int LookupPathFromScratch(
    uint scopedRoot,
    uint baseInodeId,
    uint startOff,
    uint pathLen,
    out ulong outInode,
    out ulong outParent,
    out ulong outMeta,
    out ulong outByteLen
)
```

Resolves a path stored inside &lt;see cref="_pathScratchBase"/&gt; starting at &lt;paramref name="startOff"/&gt;.

| Parameter | Description |
| --- | --- |
| `scopedRoot` | Allowed local subtree root inode. |
| `baseInodeId` | Relative base directory local inode (0 defaults to &lt;paramref name="scopedRoot"/&gt;). |
| `startOff` | Byte offset inside &lt;see cref="_pathScratchBase"/&gt;. |
| `pathLen` | Path byte length. |
| `outInode` | Receives resolved local inode ID, or 0 if final component is absent. |
| `outParent` | Receives parent directory local inode ID. |
| `outMeta` | Receives packed kind/leaf metadata. |
| `outByteLen` | Receives regular file byte length. |

**Returns** RpcOk or negative RPC status.

### NextReqId

```csharp
private ulong NextReqId()
```

Allocates the next monotonic outbound block RPC request ID.

**Returns** Non-zero 64-bit request ID.

### ProbeFat32Bpb

```csharp
private bool ProbeFat32Bpb()
```

Probes LBA 0 (or MBR partition 0 offset) for a valid FAT32 BIOS Parameter Block.

**Returns** True when a valid FAT32 BPB was parsed.

### ReadFileBytesInto

```csharp
private bool ReadFileBytesInto(
    uint startCluster,
    ulong byteOffset,
    ulong length,
    ulong dstVaddr
)
```

Reads &lt;paramref name="length"/&gt; bytes starting at &lt;paramref name="byteOffset"/&gt; from a FAT32 cluster chain into &lt;paramref name="dstVaddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `startCluster` | Starting FAT32 cluster number. |
| `byteOffset` | Starting byte offset inside the file. |
| `length` | Exact byte count to copy. |
| `dstVaddr` | Writable destination virtual address. |

**Returns** True when all requested bytes were read cleanly.

### ReadNextCluster

```csharp
private uint ReadNextCluster(uint cluster)
```

Reads the next FAT32 cluster number from FAT 0 for &lt;paramref name="cluster"/&gt;.

| Parameter | Description |
| --- | --- |
| `cluster` | Current cluster number (`>= 2`). |

**Returns** Next cluster number, or `0x0FFFFFFFU` at end-of-chain or I/O error.

### ReadSector512

```csharp
private bool ReadSector512(ulong lba512, ulong dstVaddr)
```

Reads a single 512-byte sector at &lt;paramref name="lba512"/&gt; into &lt;paramref name="dstVaddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `lba512` | Zero-based 512-byte sector LBA on the backing block device. |
| `dstVaddr` | Writable 512-byte destination address. |

**Returns** True when the sector was read cleanly.

### ToLowerAscii

```csharp
private byte ToLowerAscii(byte c)
```

Lowercases an ASCII letter `A..Z` for FAT case-insensitive lookup.

| Parameter | Description |
| --- | --- |
| `c` | Input byte. |

**Returns** Lowercased ASCII byte.

### TryParseBpbAt

```csharp
private bool TryParseBpbAt(ulong partLba, ulong bpbAddr)
```

Validates a 512-byte FAT32 BPB buffer loaded from &lt;paramref name="partLba"/&gt;.

| Parameter | Description |
| --- | --- |
| `partLba` | Partition start LBA in 512-byte sectors. |
| `bpbAddr` | Readable virtual address of the 512-byte BPB sector. |

**Returns** True when all FAT32 geometry invariants hold.
