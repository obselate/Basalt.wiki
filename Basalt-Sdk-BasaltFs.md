[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltFs`

**Declared access** `public`

High-level `FS.ROOT` client facade handling path resolution, single-VMO and chunked streaming file I/O, directory operations, and volume sync.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Session` | `ServiceSession` | `get` | Gets the underlying `FS.ROOT` [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession). |

[Connect](#connect) / [OpenPackageRoot](#openpackageroot) / [Attach](#attach) / [Lookup](#lookup) / [Stat](#stat) / [ReadAllBytes](#readallbytes) / [ReadAllBytes (2)](#readallbytes-2) / [OpenReadStream](#openreadstream) / [OpenWriteStream](#openwritestream) / [WriteAllBytes](#writeallbytes) / [WriteAllBytes (2)](#writeallbytes-2) / [WriteAllBytes (3)](#writeallbytes-3) / [Mkdir](#mkdir) / [ListDirRaw](#listdirraw) / [ListDirRaw (2)](#listdirraw-2) / [RemoveFile](#removefile) / [RemoveDirectory](#removedirectory) / [Sync](#sync) / [Dispose](#dispose)

### Connect

```csharp
public static int Connect(ServiceSession directory, out BasaltFs fs)
```

Connects to the root `FS.ROOT` service via `directory`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` service session. |
| `fs` | Receives the connected [`BasaltFs`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFs) facade on success, or null. |

**Returns** Signed RPC status code (0 on success).

### OpenPackageRoot

```csharp
public static int OpenPackageRoot(ServiceSession directory, out BasaltFs fs)
```

Opens a read-only `FS.ROOT` facade rooted at the calling package's `/pkgs/<id>/` directory.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` service session. |
| `fs` | Receives the connected package-root [`BasaltFs`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFs) facade on success, or null. |

**Returns** Signed RPC status code (0 on success).

### Attach

```csharp
public static BasaltFs Attach(ServiceSession session, bool ownsSession)
```

Wraps an already established `FS.ROOT` or scoped `/apps/<id>` [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession).

| Parameter | Description |
| --- | --- |
| `session` | Connected filesystem session. |
| `ownsSession` | True when disposing this facade disposes `session`. |

**Returns** Attached [`BasaltFs`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFs) facade.

### Lookup

```csharp
public int Lookup(string path, out BasaltFsStat stat, uint baseInode)
```

Resolves `path` relative to `baseInode` (or session root when 0) and returns its metadata.

| Parameter | Description |
| --- | --- |
| `path` | Absolute or relative ASCII/UTF-8 path. |
| `stat` | Receives entry metadata on success. |
| `baseInode` | Optional base directory inode (0 = session root). |

**Returns** Signed RPC status code (0 on success).

### Stat

```csharp
public int Stat(uint inode, out BasaltFsStat stat)
```

Queries metadata for an existing `inode` inside the session subtree.

| Parameter | Description |
| --- | --- |
| `inode` | Target inode identifier. |
| `stat` | Receives entry metadata on success. |

**Returns** Signed RPC status code (0 on success).

### ReadAllBytes

```csharp
public int ReadAllBytes(string path, Span<byte> destination, out int bytesRead)
```

Reads an entire regular file at `path` into `destination`, transparently streaming files larger than 256 KB.

| Parameter | Description |
| --- | --- |
| `path` | Absolute or relative file path. |
| `destination` | Target mutable byte span. |
| `bytesRead` | Receives exact bytes copied. |

**Returns** Signed RPC status code (0 on success).

### ReadAllBytes (2)

```csharp
public int ReadAllBytes(string path, byte[] destination, out int bytesRead)
```

Reads the complete regular file at `path` into `destination` for ZeroCore G# and C# callers.

| Parameter | Description |
| --- | --- |
| `path` | Absolute or relative file path. |
| `destination` | Destination byte array. |
| `bytesRead` | Receives exact bytes read. |

**Returns** Signed RPC status code (0 on success).

### OpenReadStream

```csharp
public int OpenReadStream(string path, out BasaltFsReadStream stream)
```

Opens a streaming reader for the regular file at `path`.

| Parameter | Description |
| --- | --- |
| `path` | Absolute or relative file path. |
| `stream` | Receives the open [`BasaltFsReadStream`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFsReadStream) on success, or null. |

**Returns** Signed RPC status code (0 on success).

### OpenWriteStream

```csharp
public int OpenWriteStream(
    uint parentInode,
    string fileName,
    out BasaltFsWriteStream stream,
    uint flags
)
```

Opens an atomic chunked write stream for `fileName` under `parentInode`.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode identifier. |
| `fileName` | Leaf filename. |
| `stream` | Receives the open [`BasaltFsWriteStream`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFsWriteStream) on success, or null. |
| `flags` | Optional `FsFlag*` modifiers (in addition to `FsFlagRingPath`). |

**Returns** Signed RPC status code (0 on success).

### WriteAllBytes

```csharp
public int WriteAllBytes(
    string parentDirPath,
    string fileName,
    ReadOnlySpan<byte> data
)
```

Writes `data` atomically to `fileName` inside `parentDirPath`.

| Parameter | Description |
| --- | --- |
| `parentDirPath` | Path to existing parent directory. |
| `fileName` | Leaf filename. |
| `data` | File payload bytes. |

**Returns** Signed RPC status code (0 on success).

### WriteAllBytes (2)

```csharp
public int WriteAllBytes(
    string parentDirPath,
    string fileName,
    byte[] data,
    int length
)
```

Writes `length` bytes from `data` atomically to `fileName` inside `parentDirPath` for ZeroCore G# and C# callers.

| Parameter | Description |
| --- | --- |
| `parentDirPath` | Path to existing parent directory. |
| `fileName` | Leaf filename. |
| `data` | Source byte array. |
| `length` | Number of leading bytes from `data` to write. |

**Returns** Signed RPC status code (0 on success).

### WriteAllBytes (3)

```csharp
public int WriteAllBytes(
    uint parentInode,
    string fileName,
    ReadOnlySpan<byte> data
)
```

Writes `data` atomically to `fileName` under `parentInode`, using streaming chunks above 256 KB.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode identifier. |
| `fileName` | Leaf filename. |
| `data` | File payload bytes. |

**Returns** Signed RPC status code (0 on success).

### Mkdir

```csharp
public int Mkdir(uint parentInode, string name, out uint createdInode)
```

Creates a subdirectory named `name` under `parentInode`.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode identifier. |
| `name` | Subdirectory leaf name. |
| `createdInode` | Receives the created directory inode on success. |

**Returns** Signed RPC status code (0 on success).

### ListDirRaw

```csharp
public int ListDirRaw(
    uint dirInode,
    ulong cursor,
    Span<byte> outputBuffer,
    out uint entryCount,
    out ulong nextCursor
)
```

Lists variable-length UTF-8 directory entries of `dirInode` into `outputBuffer`.

| Parameter | Description |
| --- | --- |
| `dirInode` | Directory inode identifier (0 = session root). |
| `cursor` | Pagination cursor (0 for first page). |
| `outputBuffer` | Target byte buffer receiving raw packed `FsOpListDirUtf8` records. |
| `entryCount` | Receives number of entries written. |
| `nextCursor` | Receives next pagination cursor (0 when complete). |

**Returns** Signed RPC status code (0 on success).

### ListDirRaw (2)

```csharp
public int ListDirRaw(
    uint dirInode,
    ulong cursor,
    byte[] outputBuffer,
    out uint entryCount,
    out ulong nextCursor
)
```

Lists variable-length UTF-8 directory entries of `dirInode` into a managed byte array without requiring `System.Span`.

| Parameter | Description |
| --- | --- |
| `dirInode` | Directory inode identifier (0 = session root). |
| `cursor` | Pagination cursor (0 for first page). |
| `outputBuffer` | Target byte array receiving raw packed `FsOpListDirUtf8` records. |
| `entryCount` | Receives number of entries written. |
| `nextCursor` | Receives next pagination cursor (0 when complete). |

**Returns** Signed RPC status code (0 on success).

### RemoveFile

```csharp
public int RemoveFile(uint parentInode, string fileName)
```

Deletes a regular file named `fileName` inside `parentInode`.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode identifier. |
| `fileName` | Leaf filename to unlink. |

**Returns** Signed RPC status code (0 on success).

### RemoveDirectory

```csharp
public int RemoveDirectory(uint parentInode, string dirName)
```

Deletes an empty directory named `dirName` inside `parentInode`.

| Parameter | Description |
| --- | --- |
| `parentInode` | Parent directory inode identifier. |
| `dirName` | Empty subdirectory leaf name. |

**Returns** Signed RPC status code (0 on success).

### Sync

```csharp
public int Sync()
```

Flushes any pending deferred-sync Copy-on-Write metadata atomically to disk.

**Returns** Signed RPC status code (0 on success).

### Dispose

```csharp
public void Dispose()
```

Closes the underlying filesystem session if owned by this facade.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `SingleVmoWriteLimit` | `int` | Threshold above which [`BasaltFs.WriteAllBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFs#writeallbytes-3) automatically switches to chunked streaming writes (256 KB). |
| `_session` | `ServiceSession` | Underlying `FS.ROOT` IPC session. |
| `_ownsSession` | `bool` | True when disposing this facade also disposes [`BasaltFs._session`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFs). |

### Constructor

```csharp
private BasaltFs(ServiceSession session, bool ownsSession)
```

Initializes a new `BasaltFs` facade around `session`.

| Parameter | Description |
| --- | --- |
| `session` | Connected `FS.ROOT` session. |
| `ownsSession` | True to dispose `session` on teardown. |
