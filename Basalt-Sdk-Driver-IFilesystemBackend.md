[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.IFilesystemBackend`

**Declared access** `public`

Backend interface implemented by Ring-3 `KindFsDriver` packages mounted under `/volumes/<label>` via [`FsDriverHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-FsDriverHost).

## Public members

[StatVolume](#statvolume) / [LookupPath](#lookuppath) / [StatEntry](#statentry) / [ReadRange](#readrange) / [WriteFile](#writefile) / [Mkdir](#mkdir) / [Unlink](#unlink) / [Rmdir](#rmdir) / [ListDirUtf8](#listdirutf8) / [Sync](#sync)

### StatVolume

```csharp
public FilesystemVolumeInfo StatVolume()
```

Queries overall volume capacity and generation metrics.

**Returns** Current [`FilesystemVolumeInfo`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-FilesystemVolumeInfo).

### LookupPath

```csharp
public int LookupPath(
    uint baseInode,
    ReadOnlySpan<byte> utf8Path,
    out BasaltFsStat stat
)
```

Resolves a UTF-8 path relative to `baseInode` (or volume root when 0).

| Parameter | Description |
| --- | --- |
| `baseInode` | Base directory inode identifier. |
| `utf8Path` | UTF-8 path bytes. |
| `stat` | Receives resolved inode metadata. |

**Returns** Signed RPC status code (0 on success).

### StatEntry

```csharp
public int StatEntry(uint inode, out BasaltFsStat stat)
```

Queries metadata for an existing `inode`.

| Parameter | Description |
| --- | --- |
| `inode` | Target inode identifier. |
| `stat` | Receives inode metadata. |

**Returns** Signed RPC status code (0 on success).

### ReadRange

```csharp
public int ReadRange(
    uint inode,
    ulong offset,
    Span<byte> destination,
    out int bytesRead
)
```

Reads up to `destination` length bytes from regular file `inode` starting at `offset`.

| Parameter | Description |
| --- | --- |
| `inode` | Regular file inode identifier. |
| `offset` | Starting byte offset. |
| `destination` | Target mutable byte span. |
| `bytesRead` | Receives exact bytes read. |

**Returns** Signed RPC status code (0 on success).

### WriteFile

```csharp
public int WriteFile(
    uint parentInode,
    ReadOnlySpan<byte> utf8Name,
    ReadOnlySpan<byte> data,
    out uint createdInode
)
```

Writes a regular file named `utf8Name` inside `parentInode`.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `utf8Name` | Leaf UTF-8 filename. |
| `data` | Complete file payload bytes. |
| `createdInode` | Receives created or updated file inode. |

**Returns** Signed RPC status code (0 on success, `RpcErrDenied` for read-only drivers).

### Mkdir

```csharp
public int Mkdir(
    uint parentInode,
    ReadOnlySpan<byte> utf8Name,
    out uint createdInode
)
```

Creates a directory named `utf8Name` inside `parentInode`.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `utf8Name` | Leaf UTF-8 directory name. |
| `createdInode` | Receives created directory inode. |

**Returns** Signed RPC status code (0 on success, `RpcErrDenied` for read-only drivers).

### Unlink

```csharp
public int Unlink(uint parentInode, ReadOnlySpan<byte> utf8Name)
```

Deletes a regular file named `utf8Name` inside `parentInode`.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `utf8Name` | Leaf UTF-8 filename. |

**Returns** Signed RPC status code (0 on success, `RpcErrDenied` for read-only drivers).

### Rmdir

```csharp
public int Rmdir(uint parentInode, ReadOnlySpan<byte> utf8Name)
```

Deletes an empty directory named `utf8Name` inside `parentInode`.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode. |
| `utf8Name` | Leaf UTF-8 directory name. |

**Returns** Signed RPC status code (0 on success, `RpcErrDenied` for read-only drivers).

### ListDirUtf8

```csharp
public int ListDirUtf8(
    uint dirInode,
    ulong cursor,
    Span<byte> outputBuffer,
    out uint entryCount,
    out ulong nextCursor
)
```

Lists directory entries of `dirInode` into `outputBuffer` in `FsOpListDirUtf8` packed format.

| Parameter | Description |
| --- | --- |
| `dirInode` | Directory inode identifier. |
| `cursor` | Pagination cursor (0 for start). |
| `outputBuffer` | Target mutable byte buffer. |
| `entryCount` | Receives number of entries serialized. |
| `nextCursor` | Receives next pagination cursor (0 when complete). |

**Returns** Signed RPC status code (0 on success).

### Sync

```csharp
public int Sync()
```

Flushes any pending metadata or data writes to the underlying storage backend.

**Returns** Signed RPC status code (0 on success).
