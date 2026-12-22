[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.FsWriteStreamTable`

**Declared access** `public`

Tracks up to 8 concurrent uncommitted chunked multi-GB write streams with automatic rollback and extent cleanup on client disconnect.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `byte[]` | Non-zero when the stream slot is open and accepting chunks. |
| `ClientSlot` | `int[]` | Owning client session slot index (0..31) used for disconnect cleanup and authorization. |
| `Flags` | `uint[]` | Request flags captured at FsOpOpenWriteStream time (such as FsFlagCreateExclusive or FsFlagNoSync). |
| `MaxStreams` | `int` | Maximum concurrent open write streams supported across all connected sessions. |
| `NameBuf` | `byte[]` | Flat 256-byte-per-slot validated UTF-8 filename storage. |
| `NameLen` | `uint[]` | Byte length of the validated UTF-8 leaf filename (1..255). |
| `ParentInode` | `uint[]` | Target parent directory inode identifier for commit. |
| `Rec16` | `ulong[]` | In-progress 16-qword (128-byte) inode record template holding extents and allocated block counts. |
| `RunningHash` | `ulong[]` | Running 64-bit FNV-1a digest folded across all committed chunks. |
| `TotalBytes` | `ulong[]` | Running byte length written so far to this stream. |

[Constructor](#constructor) / [AbortClientStreams](#abortclientstreams) / [AbortSlot](#abortslot) / [ClearAll](#clearall) / [CopyRecIn](#copyrecin) / [CopyRecOut](#copyrecout) / [OpenStream](#openstream) / [Release](#release) / [ValidateOwner](#validateowner)

### Constructor

```csharp
public FsWriteStreamTable()
```

Initializes an empty write-stream table.

### AbortClientStreams

```csharp
public bool AbortClientStreams(
    int clientSlot,
    MetadataBlockCache cache,
    AllocationGroupAllocator alloc
)
```

Aborts all uncommitted streams belonging to a disconnected client session.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Disconnected client session slot index. |
| `cache` | Shared metadata block cache. |
| `alloc` | Shared Copy-on-Write block allocator. |

**Returns** True when at least one uncommitted stream was aborted and deferred blocks require cleanup.

### AbortSlot

```csharp
public void AbortSlot(
    int slot,
    MetadataBlockCache cache,
    AllocationGroupAllocator alloc
)
```

Aborts one open write stream and defers all uncommitted data and extent-tree blocks for reclamation.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based stream slot index. |
| `cache` | Shared metadata block cache. |
| `alloc` | Shared Copy-on-Write block allocator. |

### ClearAll

```csharp
public void ClearAll()
```

Marks every stream inactive without touching allocator state (used during remount or format).

### CopyRecIn

```csharp
public void CopyRecIn(int slot, ulong[] src16)
```

Stores an updated 16-qword inode record template back into stream slot &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based stream slot index. |
| `src16` | Source 16-qword array. |

### CopyRecOut

```csharp
public void CopyRecOut(int slot, ulong[] dst16)
```

Copies the stream's 16-qword inode record template into &lt;paramref name="dst16"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based stream slot index. |
| `dst16` | Destination 16-qword array. |

### OpenStream

```csharp
public bool OpenStream(
    int clientSlot,
    uint parentInode,
    uint flags,
    ulong nameVaddr,
    uint nameLen,
    out ulong outStreamId
)
```

Allocates a free write-stream slot and records its target directory, validated UTF-8 filename, and owner session.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Owning client session slot index. |
| `parentInode` | Target parent directory inode identifier. |
| `flags` | Request flags bitmask. |
| `nameVaddr` | Readable virtual base address of the validated UTF-8 filename. |
| `nameLen` | Filename byte length (1..255). |
| `outStreamId` | Receives the one-based stream identifier (1..8). |

**Returns** True when a stream slot was allocated.

### Release

```csharp
public void Release()
```

Releases heap arrays owned by this stream table.

### ValidateOwner

```csharp
public int ValidateOwner(ulong streamId, int clientSlot)
```

Validates that &lt;paramref name="streamId"/&gt; is open and owned by &lt;paramref name="clientSlot"/&gt;, returning its zero-based slot index.

| Parameter | Description |
| --- | --- |
| `streamId` | One-based stream identifier. |
| `clientSlot` | Caller client session slot index. |

**Returns** Zero-based stream slot index (0..7), or -1 if invalid or unauthorized.
