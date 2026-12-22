[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.VolumeMountTable`

**Declared access** `public`

Multi-volume mount table routing `/volumes/<label>` across up to 4 secondary `BasaltFS v2`, read-only `FAT32`, and external `KindFsDriver` mounts.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `MaxMounts` | `int` | Maximum concurrently mounted secondary volumes under `/volumes/<label>`. |

[Constructor](#constructor) / [DispatchMountedInodeOp](#dispatchmountedinodeop) / [DispatchMountedStreamOp](#dispatchmountedstreamop) / [HandleListMounts](#handlelistmounts) / [HandleMountVolume](#handlemountvolume) / [HandleUnmountVolume](#handleunmountvolume) / [Initialize](#initialize) / [IsLiveMountedDirectoryInSubtree](#islivemounteddirectoryinsubtree) / [IsMountedInSubtree](#ismountedinsubtree) / [ListVolumesDirectory](#listvolumesdirectory) / [OnClientDisconnected](#onclientdisconnected) / [ShutdownAll](#shutdownall) / [SyncAll](#syncall) / [TryRouteLookupPath](#tryroutelookuppath)

### Constructor

```csharp
public VolumeMountTable(ulong dirEp, ulong dirRingVaddr)
```

Initializes an empty multi-volume mount table.

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor directory channel endpoint handle. |
| `dirRingVaddr` | Mapped virtual base address of the Supervisor directory ring. |

### DispatchMountedInodeOp

```csharp
public int DispatchMountedInodeOp(
    int clientSlot,
    ulong ep,
    uint rootIno,
    bool canRead,
    bool canWrite,
    ulong ringAddr,
    uint opCode,
    uint flags,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong name0,
    ulong name1,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Dispatches an inode-targeted filesystem RPC onto the owning secondary mount slot when `arg0` is a mounted inode.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Calling client session slot index (`0..31`). |
| `ep` | Calling client endpoint handle. |
| `rootIno` | Caller's session subtree root inode. |
| `canRead` | True when caller holds read right. |
| `canWrite` | True when caller holds write right. |
| `ringAddr` | Mapped 4 KB caller session ring base address. |
| `opCode` | Filesystem RPC opcode. |
| `flags` | Request flags. |
| `arg0` | Primary mounted inode argument. |
| `arg1` | Secondary argument (size, destination inode, offset, or cursor). |
| `arg2` | Tertiary argument (buffer capacity or read length). |
| `name0` | Inline chunk 0 or ring path offset. |
| `name1` | Inline chunk 1 or ring path byte length. |
| `outR0` | Receives response word 0 (with child inodes re-encoded for the mount slot). |
| `outR1` | Receives response word 1. |
| `outR2` | Receives response word 2. |
| `outR3` | Receives response word 3. |

**Returns** Signed RPC status code.

### DispatchMountedStreamOp

```csharp
public int DispatchMountedStreamOp(
    int clientSlot,
    ulong ep,
    bool canWrite,
    uint opCode,
    ulong streamId,
    ulong arg1,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2
)
```

Dispatches a chunked write-stream chunk or commit RPC when &lt;paramref name="streamId"/&gt; encodes a mounted slot (`bits 16..19 != 0`).

| Parameter | Description |
| --- | --- |
| `clientSlot` | Calling client session slot index. |
| `ep` | Calling client endpoint handle. |
| `canWrite` | True when caller holds write right. |
| `opCode` | Either `FsOpWriteStreamChunk` or `FsOpCommitWriteStream`. |
| `streamId` | Encoded stream identifier. |
| `arg1` | Chunk byte length for `FsOpWriteStreamChunk`. |
| `outR0` | Receives response word 0. |
| `outR1` | Receives response word 1. |
| `outR2` | Receives response word 2. |

**Returns** Signed RPC status code.

### HandleListMounts

```csharp
public int HandleListMounts(ulong outVmoGrant, out ulong outCount)
```

Handles `FsOpListMounts`, writing 64-byte mount descriptor records into a caller-transferred writable VMO grant.

| Parameter | Description |
| --- | --- |
| `outVmoGrant` | Caller writable 4 KB output VMO grant. |
| `outCount` | Receives active mounted volume count (`0..4`). |

**Returns** RpcOk on success, or negative RPC status.

### HandleMountVolume

```csharp
public int HandleMountVolume(
    ulong ep,
    ulong ringAddr,
    bool isAdminRoot,
    uint flags,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong name0,
    ulong name1,
    out ulong outR0,
    out ulong outR1
)
```

Handles `FsOpMountVolume`, mounting a secondary `BasaltFS v2`, read-only `FAT32`, or external `KindFsDriver` at `/volumes/<label>`.

| Parameter | Description |
| --- | --- |
| `ep` | Caller client channel endpoint handle (for receiving optional RAM VMO or external session handles). |
| `ringAddr` | Mapped 4 KB caller session ring base address carrying the mount label at `RingPathOffset`. |
| `isAdminRoot` | True only when called on a full-rights root session (`rootIno == 1 && isAdmin`). |
| `flags` | Mount flags (`FsFlagRingPath`, `FsFlagMountReadOnly`, `FsFlagMountRamVmo`). |
| `arg0` | Block service tag (`BLK.NVME`, `BLK.AHCI`, `BLK.USB`) or RAM VMO byte length when `FsFlagMountRamVmo` is set. |
| `arg1` | Requested filesystem kind (`MountFsKindAuto`, `MountFsKindBasaltFs`, `MountFsKindFat32`, `MountFsKindExternal`). |
| `arg2` | Optional `FormatConfirmMagic` authorizing initial BasaltFS v2 format on an unformatted secondary disk/RAM VMO. |
| `name0` | Ring offset of mount label. |
| `name1` | Byte length of mount label. |
| `outR0` | Receives encoded mount root inode (`EncodeMountedInode(slot, 1U)`). |
| `outR1` | Receives resolved filesystem kind code. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### HandleUnmountVolume

```csharp
public int HandleUnmountVolume(
    ulong ringAddr,
    bool isAdminRoot,
    uint flags,
    ulong name0,
    ulong name1,
    ulong[] clientEp,
    uint[] clientRootInode,
    int maxClients
)
```

Handles `FsOpUnmountVolume`, rejecting non-admin callers or mounts held by open scoped sessions or write streams.

| Parameter | Description |
| --- | --- |
| `ringAddr` | Mapped 4 KB caller session ring base address carrying the mount label. |
| `isAdminRoot` | True only when called on a full-rights root session. |
| `flags` | Request flags (`FsFlagRingPath`). |
| `name0` | Ring offset or inline chunk 0 of mount label. |
| `name1` | Byte length or inline chunk 1 of mount label. |
| `clientEp` | Active client endpoint table (`MaxClients = 32`). |
| `clientRootInode` | Per-client subtree root inode table. |
| `maxClients` | Length of &lt;paramref name="clientEp"/&gt;. |

**Returns** RpcOk when unmounted cleanly, RpcErrDenied if unprivileged, RpcErrExists if busy, or RpcErrNotFound.

### Initialize

```csharp
public bool Initialize()
```

Allocates internal scratch VMO backing &lt;see cref="MountScratchBase"/&gt;.

**Returns** True when initialized cleanly.

### IsLiveMountedDirectoryInSubtree

```csharp
public bool IsLiveMountedDirectoryInSubtree(uint inodeId, uint scopedRoot)
```

Checks whether a mounted inode identifier &lt;paramref name="inodeId"/&gt; is an active directory inside &lt;paramref name="scopedRoot"/&gt;.

| Parameter | Description |
| --- | --- |
| `inodeId` | Candidate routed mounted inode identifier. |
| `scopedRoot` | Caller's session subtree root inode (`InodeRoot` or a mounted inode in the same slot). |

**Returns** True when valid and within subtree.

### IsMountedInSubtree

```csharp
public bool IsMountedInSubtree(uint inodeId, uint scopedRoot)
```

Checks whether &lt;paramref name="inodeId"/&gt; lies within &lt;paramref name="scopedRoot"/&gt; for mounted volumes.

| Parameter | Description |
| --- | --- |
| `inodeId` | Target mounted inode ID. |
| `scopedRoot` | Caller's session subtree root inode. |

**Returns** True when permitted.

### ListVolumesDirectory

```csharp
public int ListVolumesDirectory(
    ulong outVmoGrant,
    bool isUtf8,
    ulong startCursor,
    ulong outBufBytes,
    out ulong outCount,
    out ulong outNextCursor
)
```

Appends active mount labels as directory entries into `/volumes` listings (`FsOpListDirUtf8` or `FsOpListDir`).

| Parameter | Description |
| --- | --- |
| `outVmoGrant` | Caller writable output VMO grant. |
| `isUtf8` | True for `FsOpListDirUtf8`, false for 64-byte legacy `FsOpListDir`. |
| `startCursor` | Pagination start cursor for UTF-8 listings. |
| `outBufBytes` | Requested output VMO byte length. |
| `outCount` | Receives number of synthesized mount entries written. |
| `outNextCursor` | Receives next cursor (always 0 for `<= 4` mounts). |

**Returns** RpcOk on success, or negative RPC status.

### OnClientDisconnected

```csharp
public void OnClientDisconnected(int clientSlot)
```

Aborts any uncommitted write streams owned by disconnected &lt;paramref name="clientSlot"/&gt; across all mounted `BasaltFS v2` volumes.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Disconnected client session slot index. |

### ShutdownAll

```csharp
public void ShutdownAll()
```

Flushes and unmounts all active secondary volumes and releases internal scratch resources cleanly.

### SyncAll

```csharp
public void SyncAll()
```

Flushes all active writable secondary `BasaltFS v2` volumes.

### TryRouteLookupPath

```csharp
public void TryRouteLookupPath(
    uint rootIno,
    uint baseIno,
    uint flags,
    ulong ringAddr,
    ulong name0,
    ulong name1,
    out bool outHandled,
    out int outStatus,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Attempts to intercept and resolve a `FsOpLookupPath` traversing `/volumes/<label>[/...]` or starting from a mounted inode.

| Parameter | Description |
| --- | --- |
| `rootIno` | Caller's session subtree root inode. |
| `baseIno` | Caller's base directory inode (`arg0`). |
| `flags` | Request flags (`FsFlagRingPath`). |
| `ringAddr` | Mapped 4 KB caller session ring base address. |
| `name0` | Inline chunk 0 or ring path byte offset. |
| `name1` | Inline chunk 1 or ring path byte length. |
| `outHandled` | Set true when this mount table handled the lookup (and &lt;paramref name="outStatus"/&gt; is authoritative). |
| `outStatus` | Receives RPC status when &lt;paramref name="outHandled"/&gt; is true. |
| `outR0` | Receives resolved encoded inode ID (or 0 if final leaf missing). |
| `outR1` | Receives encoded parent inode ID. |
| `outR2` | Receives packed `(leafOff << 32) \| (leafLen << 16) \| kind`. |
| `outR3` | Receives regular file byte length. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ExtMountRingBase` | `ulong` | Disjoint 16 KB window for up to 4 external `KindFsDriver` 4 KB session rings (`0x110000..0x113FFF`). |
| `LabelStride` | `int` | Fixed byte stride per mount label slot (`1..31` ASCII bytes). |
| `MountListDstBase` | `ulong` | Disjoint 64 KB window for mapping caller output VMOs when synthesizing `/volumes` entries or encoding mounted inodes. |
| `MountListSrcBase` | `ulong` | Disjoint 64 KB temporary staging window for encoding mounted inode prefixes on directory listings. |
| `MountProbeBase` | `ulong` | Disjoint 8 KB probe window for auto-detecting BasaltFS v2 superblocks vs FAT32 BPB on RAM VMOs. |
| `MountScratchBase` | `ulong` | Disjoint 4 KB internal path scratch VMO base used to forward sub-paths into mounted volumes. |
| `_active` | `byte[]` | Per-slot active flag (0 = free, 1 = mounted). |
| `_backendTag` | `ulong[]` | Per-slot backing block or driver service tag. |
| `_basaltVols` | `BasaltFsVolume[]` | Active secondary `BasaltFsVolume` instances indexed by mount slot (`0..3`). |
| `_dirEp` | `ulong` | Supervisor directory endpoint handle used by secondary mounts to connect to `BLK.*`. |
| `_dirRingVaddr` | `ulong` | Mapped Supervisor directory session ring virtual base address. |
| `_extEp` | `ulong[]` | External `KindFsDriver` client channel endpoints indexed by mount slot (`0..3`). |
| `_extReqId` | `ulong` | Monotonic RPC correlation counter for external `KindFsDriver` forwarding calls. |
| `_extRingVmo` | `ulong[]` | External `KindFsDriver` 4 KB session ring VMO handles indexed by mount slot (`0..3`). |
| `_fatVols` | `Fat32MountedVolume[]` | Active read-only `Fat32MountedVolume` instances indexed by mount slot (`0..3`). |
| `_fsKind` | `uint[]` | Per-slot resolved filesystem kind (`MountFsKindBasaltFs`, `MountFsKindFat32`, `MountFsKindExternal`). |
| `_labelLens` | `int[]` | Per-slot label ASCII byte lengths (`1..31`). |
| `_labels` | `byte[]` | Flat label byte pool (`MaxMounts * LabelStride` bytes). |
| `_readOnly` | `byte[]` | Per-slot read-only enforcement flag (1 = read-only). |
| `_scratchVmo` | `ulong` | Backing 4 KB VMO handle for &lt;see cref="MountScratchBase"/&gt;. |

[CleanupMountTransfers](#cleanupmounttransfers) / [CopyCallerPathToScratch](#copycallerpathtoscratch) / [FindFreeSlot](#findfreeslot) / [FindSlotByLabelSlice](#findslotbylabelslice) / [FindSlotByMem](#findslotbymem) / [ListMountedDirectoryEncoded](#listmounteddirectoryencoded) / [LookupInsideMountedSlot](#lookupinsidemountedslot) / [MatchesPrefixAt](#matchesprefixat) / [NextExtReqId](#nextextreqid) / [ProbeRamVmoFsKind](#proberamvmofskind) / [ReadValidatedLabel](#readvalidatedlabel) / [ReleaseMountSlot](#releasemountslot) / [StatInSlot](#statinslot) / [StoreSlotMeta](#storeslotmeta)

### CleanupMountTransfers

```csharp
private void CleanupMountTransfers(ulong ramVmo, ulong extEp, ulong extRingVmo)
```

Revokes transferred mount handles on early error.

| Parameter | Description |
| --- | --- |
| `ramVmo` | Transferred RAM VMO handle, or 0. |
| `extEp` | Transferred external session endpoint handle, or 0. |
| `extRingVmo` | Transferred external session ring VMO handle, or 0. |

### CopyCallerPathToScratch

```csharp
private bool CopyCallerPathToScratch(
    uint flags,
    ulong ringAddr,
    ulong name0,
    ulong name1,
    out uint outLen
)
```

Copies a caller path argument into &lt;see cref="MountScratchBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `flags` | Request flags. |
| `ringAddr` | Caller session ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outLen` | Receives byte length copied. |

**Returns** True when valid.

### FindFreeSlot

```csharp
private int FindFreeSlot()
```

Returns the first unused mount slot index (`0..3`), or -1 when all 4 slots are mounted.

**Returns** Free slot index, or -1.

### FindSlotByLabelSlice

```csharp
private int FindSlotByLabelSlice(byte[] labelBuf, int labelLen)
```

Finds an active mount slot matching &lt;paramref name="labelBuf"/&gt; (`len` bytes), or returns -1.

| Parameter | Description |
| --- | --- |
| `labelBuf` | Label byte buffer. |
| `labelLen` | Label byte length. |

**Returns** Slot index (`0..3`), or -1.

### FindSlotByMem

```csharp
private int FindSlotByMem(ulong addr, int len)
```

Finds an active mount slot matching the ASCII bytes at &lt;paramref name="addr"/&gt; case-insensitively, or returns -1.

| Parameter | Description |
| --- | --- |
| `addr` | Readable virtual address of candidate label. |
| `len` | Byte length. |

**Returns** Slot index (`0..3`), or -1.

### ListMountedDirectoryEncoded

```csharp
private int ListMountedDirectoryEncoded(
    int slot,
    uint localScope,
    uint localDir,
    bool isUtf8,
    ulong startCursor,
    ulong outBufBytes,
    ulong outVmoGrant,
    out ulong outCount,
    out ulong outNextCursor
)
```

Lists a mounted directory via a temporary VMO and copies records into &lt;paramref name="outVmoGrant"/&gt; with mounted inode prefixes applied.

| Parameter | Description |
| --- | --- |
| `slot` | Mount slot index (`0..3`). |
| `localScope` | Local subtree root inode. |
| `localDir` | Local target directory inode. |
| `isUtf8` | True for `FsOpListDirUtf8`, false for legacy 64-byte `FsOpListDir`. |
| `startCursor` | Pagination start cursor for UTF-8 listings. |
| `outBufBytes` | Requested output VMO byte capacity. |
| `outVmoGrant` | Caller writable output VMO grant. |
| `outCount` | Receives number of records written. |
| `outNextCursor` | Receives next pagination cursor. |

**Returns** Signed RPC status code.

### LookupInsideMountedSlot

```csharp
private int LookupInsideMountedSlot(
    int slot,
    uint localScope,
    uint localBase,
    uint flags,
    ulong ringAddr,
    ulong name0,
    ulong name1,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Resolves a path inside mount &lt;paramref name="slot"/&gt; and re-encodes returned inode and parent IDs.

| Parameter | Description |
| --- | --- |
| `slot` | Mount slot index (`0..3`). |
| `localScope` | Local subtree root inode. |
| `localBase` | Local relative base directory inode. |
| `flags` | Path flags. |
| `ringAddr` | Readable ring virtual base address. |
| `name0` | Inline chunk 0 or ring byte offset. |
| `name1` | Inline chunk 1 or ring byte length. |
| `outR0` | Receives encoded resolved inode (or 0). |
| `outR1` | Receives encoded parent inode. |
| `outR2` | Receives packed leaf metadata. |
| `outR3` | Receives byte length. |

**Returns** Signed RPC status code.

### MatchesPrefixAt

```csharp
private bool MatchesPrefixAt(ulong addr, uint totalLen, string prefix)
```

Returns true when the bytes at &lt;paramref name="addr"/&gt; (`totalLen` bytes) start with &lt;paramref name="prefix"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Readable source address. |
| `totalLen` | Total valid byte length. |
| `prefix` | Expected ASCII prefix literal. |

**Returns** True when matching.

### NextExtReqId

```csharp
private ulong NextExtReqId()
```

Allocates the next monotonic request ID for external `KindFsDriver` forwarding.

**Returns** Non-zero 64-bit request ID.

### ProbeRamVmoFsKind

```csharp
private uint ProbeRamVmoFsKind(ulong ramVmo, ulong ramBytes)
```

Probes the first 8 KB of a RAM block VMO to distinguish BasaltFS v2 superblocks from a FAT32 BPB.

| Parameter | Description |
| --- | --- |
| `ramVmo` | Transferred RAM block VMO handle. |
| `ramBytes` | Byte length of &lt;paramref name="ramVmo"/&gt;. |

**Returns** Detected `MountFsKind*` code, or 0 if unrecognized.

### ReadValidatedLabel

```csharp
private bool ReadValidatedLabel(
    uint flags,
    ulong ringAddr,
    ulong name0,
    ulong name1,
    byte[] dst,
    out int outLen
)
```

Reads and validates a mount label (`1..31` lowercase ASCII `[a-z0-9_-]`) from caller ring or inline args.

| Parameter | Description |
| --- | --- |
| `flags` | Request flags (`FsFlagRingPath`). |
| `ringAddr` | Caller ring virtual base address. |
| `name0` | Inline chunk 0 or ring offset. |
| `name1` | Inline chunk 1 or byte length. |
| `dst` | Destination 32-byte array. |
| `outLen` | Receives validated byte length. |

**Returns** True when the label is valid.

### ReleaseMountSlot

```csharp
private void ReleaseMountSlot(int slot)
```

Shuts down and clears mount slot &lt;paramref name="slot"/&gt; cleanly.

| Parameter | Description |
| --- | --- |
| `slot` | Mount slot index (`0..3`). |

### StatInSlot

```csharp
private int StatInSlot(
    int slot,
    uint localScope,
    uint localIno,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Queries local entry metadata inside mount &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Mount slot index (`0..3`). |
| `localScope` | Local subtree root inode. |
| `localIno` | Local target inode. |
| `outR0` | Receives kind. |
| `outR1` | Receives byte length. |
| `outR2` | Receives hash. |
| `outR3` | Receives local parent inode. |

**Returns** Signed RPC status code.

### StoreSlotMeta

```csharp
private void StoreSlotMeta(
    int slot,
    uint fsKind,
    bool readOnly,
    ulong backendTag,
    byte[] labelBuf,
    int labelLen
)
```

Records metadata for a newly activated mount slot.

| Parameter | Description |
| --- | --- |
| `slot` | Mount slot index (`0..3`). |
| `fsKind` | Resolved `MountFsKind*` code. |
| `readOnly` | True if mounted read-only. |
| `backendTag` | Backing block or driver service tag. |
| `labelBuf` | Validated ASCII mount label bytes. |
| `labelLen` | Validated label byte length. |
