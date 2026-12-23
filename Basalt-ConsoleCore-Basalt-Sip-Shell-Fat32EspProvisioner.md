[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.Fat32EspProvisioner`

**Declared access** `public`

Pure-G# non-destructive GPT partition provisioner and FAT32 EFI System Partition reader/writer operating over an admin BLK.\* session.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `AvailableMb` | `ulong` | Largest available contiguous gap in MB when &lt;see cref="LastErrorReason"/&gt; is &lt;see cref="ErrNoSpace"/&gt;. |
| `BasaltFirstLba` | `ulong` | Starting 512-byte LBA of the BasaltFS partition, or 0 if not yet provisioned. |
| `BasaltSectorCount` | `ulong` | Sector count of the BasaltFS partition, or 0 if not yet provisioned. |
| `CreatedFreshBasalt` | `bool` | True when the BasaltFS partition was newly created during this provision run. |
| `DmaStagingBase` | `ulong` | Virtual base address of the 512 KB DMA staging VMO registered with the target block driver. |
| `DmaStagingBytes` | `ulong` | Total byte size of the DMA staging VMO (512 KB = 128 pages = 1,024 sectors). |
| `DriverLayoutState` | `uint` | Driver-reported disk layout state (SipServiceProtocol.DiskLayout\*). |
| `ErrBackupConflict` | `uint` | Provisioner error code indicating an existing .OLD backup loader points at different clusters. |
| `ErrData` | `uint` | Provisioner error code indicating non-zero unpartitioned data on disk. |
| `ErrEspNotFat32` | `uint` | Provisioner error code indicating an existing EFI System Partition is not mountable FAT32. |
| `ErrGptBad` | `uint` | Provisioner error code indicating a damaged or unsupported GPT layout. |
| `ErrIoOrUnreadable` | `uint` | Provisioner error code indicating an unreadable disk or unsupported logical sector size. |
| `ErrMbr` | `uint` | Provisioner error code indicating an MBR partition table that requires explicit erase confirmation. |
| `ErrNoSpace` | `uint` | Provisioner error code indicating insufficient contiguous free space or GPT slots. |
| `ErrNone` | `uint` | Provisioner error code indicating no error. |
| `ErrWriteAfterStart` | `uint` | Provisioner error code indicating a failure after disk writes began. |
| `EspFirstLba` | `ulong` | Starting 512-byte LBA of the active EFI System Partition. |
| `EspPartNumber` | `uint` | 1-based GPT partition number of the active EFI System Partition. |
| `EspSectorCount` | `ulong` | Sector count of the active EFI System Partition. |
| `EspUniqueGuid` | `byte[]` | 16-byte UniquePartitionGUID of the active EFI System Partition. |
| `FallbackReplaced` | `uint` | Fallback loader outcome indicating an existing Basalt fallback loader was replaced. |
| `FallbackSavedBackup` | `uint` | Fallback loader outcome indicating a foreign fallback loader was preserved as .OLD before installing ours. |
| `FallbackWritten` | `uint` | Fallback loader outcome indicating a fresh fallback loader was written where none existed. |
| `ForeignPartCount` | `uint` | Number of protected pre-existing foreign GPT partitions detected on the disk. |
| `FormattedFreshEsp` | `bool` | True when the ESP was newly created and formatted during this provision run. |
| `FreeGapSectors` | `ulong` | Largest contiguous 1 MB-aligned unallocated LBA gap size in sectors. |
| `HasValidGpt` | `bool` | True when the disk already contains a valid GPT header. |
| `IsBlankDisk` | `bool` | True when the driver classified the disk as completely blank and total size is at least 128 MB. |
| `LastErrorReason` | `uint` | Structured failure reason code from the last failed inspect or provision call. |
| `NeededMb` | `ulong` | Contiguous space required in MB when &lt;see cref="LastErrorReason"/&gt; is &lt;see cref="ErrNoSpace"/&gt;. |
| `TotalSectors` | `ulong` | Total physical 512-byte sectors on the target disk. |

[Constructor](#constructor) / [ComputeCrc32Bytes](#computecrc32bytes) / [EnsureGptAndMountEsp](#ensuregptandmountesp) / [EnsureSubdirectory](#ensuresubdirectory) / [FlushDisk](#flushdisk) / [GetRootCluster](#getrootcluster) / [InitializeFreshBasaltPartition](#initializefreshbasaltpartition) / [InspectDirectoryEntry](#inspectdirectoryentry) / [InspectDisk](#inspectdisk) / [MountExistingEspOnly](#mountexistingesponly) / [ReadFileFromDirectory](#readfilefromdirectory) / [ReplaceFileKeepingBackup](#replacefilekeepingbackup) / [WriteFileAtomicReplace](#writefileatomicreplace) / [WriteOrReplaceFile](#writeorreplacefile)

### Constructor

```csharp
public Fat32EspProvisioner(
    ulong blkEp,
    ulong blkRing,
    ulong bufSlot,
    ulong totalSectors,
    uint driverLayoutState,
    ulong startReqId
)
```

Initializes a non-destructive GPT and FAT32 ESP provisioner over an already connected admin block session.

| Parameter | Description |
| --- | --- |
| `blkEp` | Admin block channel endpoint handle. |
| `blkRing` | Mapped 4 KB block session ring virtual base address. |
| `bufSlot` | Registered 512 KB DMA buffer slot index mapped at &lt;see cref="DmaStagingBase"/&gt;. |
| `totalSectors` | Total physical 512-byte sectors reported by BlkOpQueryDiskLayout. |
| `driverLayoutState` | Driver-classified disk layout state (SipServiceProtocol.DiskLayout\*). |
| `startReqId` | Initial RPC correlation identifier. |

### ComputeCrc32Bytes

```csharp
public uint ComputeCrc32Bytes(ulong srcVaddr, ulong len)
```

Computes IEEE 802.3 CRC-32 over &lt;paramref name="len"/&gt; bytes at &lt;paramref name="srcVaddr"/&gt; using the initialized table.

| Parameter | Description |
| --- | --- |
| `srcVaddr` | Readable Ring-3 virtual address. |
| `len` | Exact byte length to checksum. |

**Returns** Computed 32-bit CRC-32 value.

### EnsureGptAndMountEsp

```csharp
public bool EnsureGptAndMountEsp(bool eraseAuthorized)
```

Non-destructively provisions or reuses a GPT ESP and BasaltFS partition, rebinds the block driver, initializes a newly carved BasaltFS partition only, and mounts or formats the FAT32 ESP.

| Parameter | Description |
| --- | --- |
| `eraseAuthorized` | True only when the admin explicitly authorized erasing a non-blank non-GPT disk via BlkOpAuthorizeErase. |

**Returns** True when GPT headers, FAT32 ESP, and BasaltFS partition bounds are ready for installation.

### EnsureSubdirectory

```csharp
public bool EnsureSubdirectory(
    uint parentCluster,
    string name,
    out uint outSubCluster
)
```

Ensures a subdirectory exists under &lt;paramref name="parentCluster"/&gt; and returns its starting cluster.

| Parameter | Description |
| --- | --- |
| `parentCluster` | Starting cluster of the parent directory. |
| `name` | Subdirectory name (ASCII, 8.3 or VFAT LFN). |
| `outSubCluster` | Receives the existing or newly allocated subdirectory starting cluster. |

**Returns** True when the subdirectory exists or was created cleanly.

### FlushDisk

```csharp
public bool FlushDisk()
```

Flushes cached FAT writes and issues BlkOpFlushDiskRaw to commit all provisioning writes to non-volatile media.

**Returns** True when both FAT cache and device disk caches flushed cleanly.

### GetRootCluster

```csharp
public uint GetRootCluster()
```

Returns the root directory starting cluster of the mounted FAT32 ESP.

**Returns** Root cluster index (typically 2).

### InitializeFreshBasaltPartition

```csharp
public bool InitializeFreshBasaltPartition()
```

Zeroes the initial 64 KB of the provisioned BasaltFS partition so first cold boot formats fresh A/B superblocks cleanly.

**Returns** True when the BasaltFS superblock area was cleared cleanly.

### InspectDirectoryEntry

```csharp
public bool InspectDirectoryEntry(
    uint dirCluster,
    string name,
    out uint outFirstCluster,
    out uint outFileSize,
    out bool outIsDir
)
```

Looks up one entry in &lt;paramref name="dirCluster"/&gt; and returns its starting cluster, size, and directory flag.

| Parameter | Description |
| --- | --- |
| `dirCluster` | Starting cluster of the FAT32 directory. |
| `name` | Target ASCII entry name. |
| `outFirstCluster` | Receives the starting data cluster. |
| `outFileSize` | Receives the file size in bytes. |
| `outIsDir` | Receives true when the entry is a subdirectory. |

**Returns** True when the entry exists.

### InspectDisk

```csharp
public bool InspectDisk()
```

Reads the target disk GPT read-only using the driver's layout classification to populate ESP, BasaltFS, foreign partition count, and free gap telemetry.

**Returns** True when the disk is readable and raw LBA 0..33 was read cleanly.

### MountExistingEspOnly

```csharp
public bool MountExistingEspOnly()
```

Mounts an already existing FAT32 EFI System Partition for non-destructive file updates or rollbacks.

**Returns** True when a valid GPT ESP with a readable FAT32 BPB was mounted.

### ReadFileFromDirectory

```csharp
public bool ReadFileFromDirectory(
    uint dirCluster,
    string name,
    ulong dstVaddr,
    ulong maxBytes,
    out uint outFileSize
)
```

Reads an existing file from &lt;paramref name="dirCluster"/&gt; into &lt;paramref name="dstVaddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirCluster` | Starting cluster of the source FAT32 directory. |
| `name` | Source filename to look up. |
| `dstVaddr` | Writable Ring-3 destination buffer address. |
| `maxBytes` | Maximum byte capacity of &lt;paramref name="dstVaddr"/&gt;. |
| `outFileSize` | Receives exact bytes read. |

**Returns** True when the file existed, fit within &lt;paramref name="maxBytes"/&gt;, and was read cleanly.

### ReplaceFileKeepingBackup

```csharp
public bool ReplaceFileKeepingBackup(
    uint dirCluster,
    string name,
    string backupName,
    bool isExistingOurs,
    ulong srcVaddr,
    uint fileSize,
    out uint outResult
)
```

Replaces &lt;paramref name="name"/&gt; in &lt;paramref name="dirCluster"/&gt;, preserving an unrecognized foreign file by pointing &lt;paramref name="backupName"/&gt; at its existing cluster chain without copying payload bytes.

| Parameter | Description |
| --- | --- |
| `dirCluster` | Starting cluster of `\EFI\BOOT`. |
| `name` | Target loader filename (`BOOTX64.EFI` or `BOOTAA64.EFI`). |
| `backupName` | Backup filename (`BOOTX64.OLD` or `BOOTAA64.OLD`). |
| `isExistingOurs` | True when an existing &lt;paramref name="name"/&gt; has already been verified as a Basalt loader. |
| `srcVaddr` | Readable Ring-3 virtual address of our verified loader payload. |
| `fileSize` | Exact byte length of our verified loader payload. |
| `outResult` | Receives FallbackWritten, FallbackReplaced, or FallbackSavedBackup. |

**Returns** True when the replacement (and optional foreign cluster-chain backup) succeeded cleanly.

### WriteFileAtomicReplace

```csharp
public bool WriteFileAtomicReplace(
    uint dirCluster,
    string name,
    ulong srcVaddr,
    uint fileSize
)
```

Writes a new payload chain first, flushes FAT metadata, atomically swaps the directory entry, and only then releases the replaced cluster chain.

| Parameter | Description |
| --- | --- |
| `dirCluster` | Starting cluster of the target FAT32 directory. |
| `name` | Target filename (8.3 or VFAT LFN). |
| `srcVaddr` | Readable Ring-3 virtual address of file payload bytes. |
| `fileSize` | Exact file byte length. |

**Returns** True when the new chain, directory pointer update, and old chain reclamation succeeded.

### WriteOrReplaceFile

```csharp
public bool WriteOrReplaceFile(
    uint dirCluster,
    string name,
    ulong srcVaddr,
    uint fileSize
)
```

Writes or replaces a file inside &lt;paramref name="dirCluster"/&gt; from mapped memory at &lt;paramref name="srcVaddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirCluster` | Starting cluster of the target FAT32 directory. |
| `name` | Target filename (8.3 or VFAT LFN). |
| `srcVaddr` | Readable Ring-3 virtual address of file payload bytes. |
| `fileSize` | Exact file byte length. |

**Returns** True when all file clusters, FAT updates, and directory metadata were committed.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `DirBufOff` | `ulong` | Byte offset inside DmaStagingBase reserved for directory cluster manipulation (132 KB..164 KB). |
| `FatCacheOff` | `ulong` | Byte offset inside DmaStagingBase reserved for FAT sector read/modify/write cache (128 KB..132 KB). |
| `FatEoc` | `uint` | FAT32 end-of-cluster-chain marker. |
| `FileChunkMaxBytes` | `ulong` | Maximum bytes transferred per bulk file cluster batch (256 KB = 512 sectors). |
| `FileChunkOff` | `ulong` | Byte offset inside DmaStagingBase reserved for bulk file payload transfers (192 KB..448 KB = 256 KB). |
| `FixedDosDate` | `ushort` | Deterministic DOS calendar date representing 2026-01-01. |
| `WorkBufOff` | `ulong` | Byte offset inside DmaStagingBase reserved for raw sector and GPT transfers (0..128 KB). |
| `_blkEp` | `ulong` | Active admin block channel endpoint handle. |
| `_blkRing` | `ulong` | Mapped 4 KB block session ring virtual base address. |
| `_bufSlot` | `ulong` | Registered DMA buffer slot index on the target block service. |
| `_crcTable` | `uint[]` | Precomputed 256-entry IEEE CRC-32 lookup table. |
| `_dataStartSec` | `ulong` | Starting sector offset (relative to EspFirstLba) of cluster 2 data region. |
| `_fatCacheDirty` | `bool` | True when the cached FAT sector has dirty modifications pending write-back to FAT1 and FAT2. |
| `_fatCacheSec` | `uint` | Cached FAT sector index (relative to FAT1 start), or 0xFFFFFFFF if unloaded. |
| `_fatSz32` | `uint` | FAT32 BPB sectors per FAT copy. |
| `_nextFreeHint` | `uint` | Next free cluster search cursor. |
| `_numFats` | `uint` | FAT32 BPB FAT copy count (typically 2). |
| `_reqId` | `ulong` | Monotonic RPC correlation counter for block requests. |
| `_rootClus` | `uint` | FAT32 BPB root directory starting cluster. |
| `_rsvdSecCnt` | `uint` | FAT32 BPB reserved sector count before FAT1. |
| `_secPerClus` | `uint` | FAT32 BPB sectors per cluster. |
| `_totalClusters` | `uint` | Total addressable data clusters in the mounted FAT32 ESP. |

[AllocReq](#allocreq) / [AllocateClusterChain](#allocateclusterchain) / [AppendDirectoryEntry](#appenddirectoryentry) / [BuildFat32BootSector](#buildfat32bootsector) / [BuildFat32FsInfo](#buildfat32fsinfo) / [BuildGptHeader](#buildgptheader) / [BuildNumericShortAlias](#buildnumericshortalias) / [BuildProtectiveMbr](#buildprotectivembr) / [ComputeCrc32Mem](#computecrc32mem) / [ComputeShortNameChecksum](#computeshortnamechecksum) / [DecodeShortName83](#decodeshortname83) / [ExtractLfnChunk](#extractlfnchunk) / [FindEmptyGptSlot](#findemptygptslot) / [FindEntryInDirectory](#findentryindirectory) / [FindLargestFreeGap](#findlargestfreegap) / [FlushFatCache](#flushfatcache) / [FormatFreshFat32Esp](#formatfreshfat32esp) / [FreeClusterChain](#freeclusterchain) / [GetFatEntry](#getfatentry) / [InitCrc32Table](#initcrc32table) / [IsValidShortUpperByte](#isvalidshortupperbyte) / [LoadFatSector](#loadfatsector) / [MountExistingFat32Esp](#mountexistingfat32esp) / [ReadCluster](#readcluster) / [ReadRawSectors](#readrawsectors) / [RebindTargetBlockDriver](#rebindtargetblockdriver) / [SetFatEntry](#setfatentry) / [ToUpperByte](#toupperbyte) / [TryFormatPureShortName](#tryformatpureshortname) / [WriteAsciiBytes](#writeasciibytes) / [WriteCluster](#writecluster) / [WriteEntrySequence](#writeentrysequence) / [WriteGptPartitionEntry](#writegptpartitionentry) / [WriteLfnEntry](#writelfnentry) / [WritePayloadToChain](#writepayloadtochain) / [WriteProvisionSectors](#writeprovisionsectors) / [WriteShortDirEntry](#writeshortdirentry)

### AllocReq

```csharp
private ulong AllocReq()
```

Allocates the next monotonic RPC correlation identifier for the block session.

**Returns** Non-zero 64-bit correlation identifier.

### AllocateClusterChain

```csharp
private bool AllocateClusterChain(uint clusterCount, out uint outFirstCluster)
```

Allocates &lt;paramref name="clusterCount"/&gt; free FAT32 clusters and links them into an EOC-terminated chain.

| Parameter | Description |
| --- | --- |
| `clusterCount` | Number of clusters to allocate (must be &gt;= 1). |
| `outFirstCluster` | Receives the first cluster index of the allocated chain. |

**Returns** True when all clusters were allocated cleanly.

### AppendDirectoryEntry

```csharp
private bool AppendDirectoryEntry(
    uint dirCluster,
    string name,
    byte attr,
    uint firstCluster,
    uint fileSize
)
```

Appends a new file or subdirectory entry (including VFAT LFN entries when needed) into &lt;paramref name="dirCluster"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirCluster` | Starting cluster of the target directory. |
| `name` | Entry name (ASCII). |
| `attr` | FAT attribute byte (0x10 for directory, 0x20 for regular file). |
| `firstCluster` | Starting cluster of the new entry. |
| `fileSize` | Byte length of the file, or 0 for directories. |

**Returns** True when the entry slots were written cleanly.

### BuildFat32BootSector

```csharp
private void BuildFat32BootSector(
    ulong dstAddr,
    uint hiddenSectors,
    uint totalSectors,
    uint secPerClus,
    uint rsvdSec,
    uint numFats,
    uint fatSz
)
```

Writes a spec-compliant 512-byte FAT32 Volume Boot Record into &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable 512-byte destination address. |
| `hiddenSectors` | Starting LBA of the partition. |
| `totalSectors` | Total sectors in the FAT32 partition. |
| `secPerClus` | Sectors per cluster (1). |
| `rsvdSec` | Reserved sector count (32). |
| `numFats` | Number of FAT copies (2). |
| `fatSz` | Sectors per FAT copy. |

### BuildFat32FsInfo

```csharp
private void BuildFat32FsInfo(ulong dstAddr, uint freeClusters, uint nextFree)
```

Writes a 512-byte FAT32 FSInfo sector into &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable 512-byte destination address. |
| `freeClusters` | Approximate count of free clusters. |
| `nextFree` | First free cluster hint. |

### BuildGptHeader

```csharp
private void BuildGptHeader(
    ulong dstAddr,
    ulong myLba,
    ulong altLba,
    ulong entriesLba,
    ulong lastUsable,
    ulong diskGuidLo,
    ulong diskGuidHi,
    uint entriesCrc
)
```

Builds a 512-byte primary or backup GPT header sector with a valid IEEE CRC-32 header checksum.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable 512-byte sector address. |
| `myLba` | LBA of this GPT header. |
| `altLba` | LBA of the mirror GPT header. |
| `entriesLba` | Starting LBA of the 128-entry partition array. |
| `lastUsable` | Inclusive last usable disk LBA. |
| `diskGuidLo` | Low 64 bits of disk GUID. |
| `diskGuidHi` | High 64 bits of disk GUID. |
| `entriesCrc` | IEEE CRC-32 of the 16 KB partition entry array. |

### BuildNumericShortAlias

```csharp
private void BuildNumericShortAlias(string name, byte[] outShort11)
```

Generates a deterministic 11-byte `STEM~1EXT` short alias for a VFAT long filename.

| Parameter | Description |
| --- | --- |
| `name` | Original filename. |
| `outShort11` | Destination 11-byte array. |

### BuildProtectiveMbr

```csharp
private void BuildProtectiveMbr(ulong dstAddr, ulong totalSectors)
```

Writes a 512-byte protective MBR containing one 0xEE GPT guard partition.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable 512-byte destination address. |
| `totalSectors` | Total physical 512-byte sectors on the disk. |

### ComputeCrc32Mem

```csharp
private uint ComputeCrc32Mem(ulong vaddr, ulong len)
```

Computes standard IEEE CRC-32 over &lt;paramref name="len"/&gt; mapped bytes starting at &lt;paramref name="vaddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `vaddr` | Readable Ring-3 virtual base address. |
| `len` | Byte length to checksum. |

**Returns** 32-bit IEEE CRC-32 digest.

### ComputeShortNameChecksum

```csharp
private byte ComputeShortNameChecksum(byte[] short11)
```

Computes the standard 8-bit VFAT checksum over an 11-byte short filename.

| Parameter | Description |
| --- | --- |
| `short11` | 11-byte space-padded short filename. |

**Returns** 8-bit VFAT checksum.

### DecodeShortName83

```csharp
private int DecodeShortName83(byte[] short11, byte[] dstBuf)
```

Decodes an 11-byte FAT 8.3 short name into a dotted ASCII filename inside &lt;paramref name="dstBuf"/&gt;.

| Parameter | Description |
| --- | --- |
| `short11` | 11-byte raw directory entry name. |
| `dstBuf` | Destination buffer (at least 16 bytes). |

**Returns** Valid decoded ASCII byte length.

### ExtractLfnChunk

```csharp
private void ExtractLfnChunk(ulong entAddr, byte[] dstBuf, int baseIdx)
```

Extracts up to 13 ASCII characters from one 32-byte VFAT LFN entry into &lt;paramref name="dstBuf"/&gt;.

| Parameter | Description |
| --- | --- |
| `entAddr` | Readable 32-byte LFN entry address. |
| `dstBuf` | Destination 64-byte filename buffer. |
| `baseIdx` | Starting character index inside &lt;paramref name="dstBuf"/&gt;. |

### FindEmptyGptSlot

```csharp
private int FindEmptyGptSlot(ulong entriesBase)
```

Finds the first unused 128-byte GPT partition entry slot in the 128-entry array.

| Parameter | Description |
| --- | --- |
| `entriesBase` | Mapped base address of the 16 KB partition entry array. |

**Returns** Zero-based empty slot index (0..127), or -1 if full.

### FindEntryInDirectory

```csharp
private bool FindEntryInDirectory(
    uint dirCluster,
    string targetName,
    out uint outEntryCluster,
    out uint outEntryOffset,
    out uint outFirstCluster,
    out uint outFileSize,
    out bool outIsDir
)
```

Locates a file or subdirectory in &lt;paramref name="dirCluster"/&gt; matching either VFAT LFN or 8.3 short names case-insensitively.

| Parameter | Description |
| --- | --- |
| `dirCluster` | Starting cluster of the directory to search. |
| `targetName` | Target ASCII filename or directory name. |
| `outEntryCluster` | Receives the directory cluster containing the matching 8.3 entry. |
| `outEntryOffset` | Receives the byte offset inside &lt;paramref name="outEntryCluster"/&gt; of the matching 8.3 entry. |
| `outFirstCluster` | Receives the entry's starting data cluster. |
| `outFileSize` | Receives the entry's file byte length. |
| `outIsDir` | Receives true when the entry is a subdirectory. |

**Returns** True when a matching entry was found.

### FindLargestFreeGap

```csharp
private void FindLargestFreeGap(
    ulong[] usedFirst,
    ulong[] usedLast,
    int usedCount,
    ulong lastUsable,
    out ulong outBestStart,
    out ulong outBestEnd
)
```

Finds the largest contiguous 1 MB-aligned unallocated LBA interval between existing GPT partitions.

| Parameter | Description |
| --- | --- |
| `usedFirst` | Array of occupied partition starting LBAs. |
| `usedLast` | Array of occupied partition inclusive ending LBAs. |
| `usedCount` | Number of occupied partitions. |
| `lastUsable` | Inclusive last usable disk LBA. |
| `outBestStart` | Receives 1 MB-aligned starting LBA of the largest free gap, or 0 if none. |
| `outBestEnd` | Receives inclusive ending LBA of the largest free gap, or 0 if none. |

### FlushFatCache

```csharp
private bool FlushFatCache()
```

Writes any dirty cached FAT sector identically to all FAT copies (FAT1 and FAT2).

**Returns** True when no write error occurred.

### FormatFreshFat32Esp

```csharp
private bool FormatFreshFat32Esp()
```

Formats a freshly carved 64 MB FAT32 EFI System Partition using 1 sector per cluster (&gt;= 65,525 clusters).

**Returns** True when boot sector, FSInfo, backups, FAT1, FAT2, and root cluster were written cleanly.

### FreeClusterChain

```csharp
private bool FreeClusterChain(uint firstCluster)
```

Marks every cluster in the chain starting at &lt;paramref name="firstCluster"/&gt; as free (0) in the FAT.

| Parameter | Description |
| --- | --- |
| `firstCluster` | Starting cluster index to release. |

**Returns** True when all FAT entries were cleared cleanly.

### GetFatEntry

```csharp
private bool GetFatEntry(uint cluster, out uint outValue)
```

Reads one 28-bit FAT32 entry for &lt;paramref name="cluster"/&gt; using the single-sector FAT cache.

| Parameter | Description |
| --- | --- |
| `cluster` | Target cluster index. |
| `outValue` | Receives the 28-bit FAT entry value. |

**Returns** True when the FAT sector was loaded cleanly.

### InitCrc32Table

```csharp
private void InitCrc32Table()
```

Populates the 256-entry IEEE CRC-32 lookup table using reflected polynomial 0xEDB88320.

### IsValidShortUpperByte

```csharp
private bool IsValidShortUpperByte(byte c)
```

Checks whether &lt;paramref name="c"/&gt; is an allowed uppercase FAT 8.3 character.

| Parameter | Description |
| --- | --- |
| `c` | ASCII byte to validate. |

**Returns** True when permitted in a pure uppercase 8.3 entry.

### LoadFatSector

```csharp
private bool LoadFatSector(uint fatSec)
```

Ensures FAT sector &lt;paramref name="fatSec"/&gt; is loaded into &lt;see cref="FatCacheOff"/&gt;, flushing any dirty prior sector first.

| Parameter | Description |
| --- | --- |
| `fatSec` | Zero-based sector index inside FAT1. |

**Returns** True when the requested FAT sector is resident in cache.

### MountExistingFat32Esp

```csharp
private bool MountExistingFat32Esp()
```

Reads and validates the BPB of an existing FAT32 EFI System Partition.

**Returns** True when the ESP contains a valid FAT32 volume with 512-byte sectors.

### ReadCluster

```csharp
private bool ReadCluster(uint cluster, ulong dmaOff)
```

Reads one full FAT32 cluster into &lt;paramref name="dmaOff"/&gt; inside &lt;see cref="DmaStagingBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `cluster` | Cluster index (&gt;= 2). |
| `dmaOff` | 4 KB-aligned byte offset inside &lt;see cref="DmaStagingBase"/&gt;. |

**Returns** True when the cluster read succeeded.

### ReadRawSectors

```csharp
private bool ReadRawSectors(ulong rawLba, ulong count, ulong dmaOff)
```

Issues BlkOpReadDiskRaw for &lt;paramref name="count"/&gt; sectors starting at &lt;paramref name="rawLba"/&gt; into &lt;paramref name="dmaOff"/&gt;.

| Parameter | Description |
| --- | --- |
| `rawLba` | Starting physical 512-byte sector LBA. |
| `count` | Number of 512-byte sectors to read. |
| `dmaOff` | 4 KB-aligned byte offset inside &lt;see cref="DmaStagingBase"/&gt;. |

**Returns** True when the raw read RPC returned RpcOk.

### RebindTargetBlockDriver

```csharp
private bool RebindTargetBlockDriver()
```

Invokes BlkOpRebindBasaltPartition on the target block driver so newly carved ESP and BasaltFS extents become writable under DiskProvisionGuard.

**Returns** True when the block driver rescanned GPT cleanly.

### SetFatEntry

```csharp
private bool SetFatEntry(uint cluster, uint value)
```

Updates one 28-bit FAT32 entry for &lt;paramref name="cluster"/&gt; in the single-sector FAT cache, preserving the top 4 reserved bits.

| Parameter | Description |
| --- | --- |
| `cluster` | Target cluster index. |
| `value` | New 28-bit FAT entry value. |

**Returns** True when the FAT sector was loaded and updated.

### ToUpperByte

```csharp
private byte ToUpperByte(byte c)
```

Converts a lowercase ASCII letter to uppercase while leaving other bytes unchanged.

| Parameter | Description |
| --- | --- |
| `c` | Input ASCII byte. |

**Returns** Uppercased ASCII byte.

### TryFormatPureShortName

```csharp
private bool TryFormatPureShortName(string name, byte[] outShort11)
```

Attempts to encode &lt;paramref name="name"/&gt; directly as an uppercase 11-byte FAT 8.3 name without LFN entries.

| Parameter | Description |
| --- | --- |
| `name` | Input ASCII filename. |
| `outShort11` | Destination 11-byte array. |

**Returns** True when &lt;paramref name="name"/&gt; fits strictly within uppercase 8.3 rules.

### WriteAsciiBytes

```csharp
private void WriteAsciiBytes(ulong dstAddr, string s)
```

Writes ASCII bytes of &lt;paramref name="s"/&gt; directly to &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable Ring-3 destination address. |
| `s` | Source ASCII string. |

### WriteCluster

```csharp
private bool WriteCluster(uint cluster, ulong dmaOff)
```

Writes one full FAT32 cluster from &lt;paramref name="dmaOff"/&gt; inside &lt;see cref="DmaStagingBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `cluster` | Cluster index (&gt;= 2). |
| `dmaOff` | 4 KB-aligned byte offset inside &lt;see cref="DmaStagingBase"/&gt;. |

**Returns** True when the cluster write succeeded.

### WriteEntrySequence

```csharp
private void WriteEntrySequence(
    ulong dstAddr,
    string name,
    byte[] short11,
    int lfnCount,
    byte attr,
    uint firstCluster,
    uint fileSize
)
```

Writes &lt;paramref name="lfnCount"/&gt; VFAT LFN entries followed by the 32-byte 8.3 short entry at &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable memory address inside the directory cluster buffer. |
| `name` | Original filename. |
| `short11` | 11-byte uppercase 8.3 short filename. |
| `lfnCount` | Number of preceding 32-byte VFAT LFN entries (0 when pure 8.3). |
| `attr` | FAT attribute byte. |
| `firstCluster` | Starting cluster index. |
| `fileSize` | Byte length of the file. |

### WriteGptPartitionEntry

```csharp
private void WriteGptPartitionEntry(
    ulong dstAddr,
    ulong typeLo,
    ulong typeHi,
    ulong uniqLo,
    ulong uniqHi,
    ulong firstLba,
    ulong lastLba,
    string label
)
```

Populates one 128-byte GPT partition entry record with type GUID, unique GUID, LBA span, and UTF-16LE label.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable 128-byte GPT entry address. |
| `typeLo` | Low 64 bits of partition type GUID. |
| `typeHi` | High 64 bits of partition type GUID. |
| `uniqLo` | Low 64 bits of unique partition GUID. |
| `uniqHi` | High 64 bits of unique partition GUID. |
| `firstLba` | Starting 512-byte sector LBA. |
| `lastLba` | Inclusive ending 512-byte sector LBA. |
| `label` | ASCII partition label written as UTF-16LE. |

### WriteLfnEntry

```csharp
private void WriteLfnEntry(
    ulong dstAddr,
    string name,
    int startIdx,
    byte order,
    byte checksum
)
```

Writes one 32-byte VFAT LFN entry holding up to 13 UTF-16LE characters.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable 32-byte destination address. |
| `name` | Original filename string. |
| `startIdx` | Starting character index inside &lt;paramref name="name"/&gt;. |
| `order` | 1-based sequence byte with 0x40 set on the highest chunk. |
| `checksum` | 8-bit VFAT short-name checksum. |

### WritePayloadToChain

```csharp
private bool WritePayloadToChain(uint firstCluster, ulong srcVaddr, ulong byteLen)
```

Writes &lt;paramref name="byteLen"/&gt; bytes from &lt;paramref name="srcVaddr"/&gt; across the FAT cluster chain starting at &lt;paramref name="firstCluster"/&gt;, batching contiguous clusters.

| Parameter | Description |
| --- | --- |
| `firstCluster` | First allocated cluster of the destination file. |
| `srcVaddr` | Readable Ring-3 source virtual address. |
| `byteLen` | Exact payload length in bytes. |

**Returns** True when all sectors were written cleanly.

### WriteProvisionSectors

```csharp
private bool WriteProvisionSectors(ulong rawLba, ulong count, ulong dmaOff)
```

Issues BlkOpWriteDiskProvision for &lt;paramref name="count"/&gt; sectors starting at &lt;paramref name="rawLba"/&gt; from &lt;paramref name="dmaOff"/&gt;.

| Parameter | Description |
| --- | --- |
| `rawLba` | Starting physical 512-byte sector LBA. |
| `count` | Number of 512-byte sectors to write. |
| `dmaOff` | 4 KB-aligned byte offset inside &lt;see cref="DmaStagingBase"/&gt;. |

**Returns** True when the non-destructive provisioning write RPC returned RpcOk.

### WriteShortDirEntry

```csharp
private void WriteShortDirEntry(
    ulong dstAddr,
    byte[] short11,
    byte attr,
    uint firstCluster,
    uint fileSize
)
```

Writes one 32-byte FAT32 8.3 directory entry at &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable 32-byte destination address. |
| `short11` | 11-byte space-padded uppercase 8.3 filename. |
| `attr` | FAT attribute mask. |
| `firstCluster` | Starting cluster number. |
| `fileSize` | File byte size, or 0 for directories. |
