[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltFsWriteStream`

**Declared access** `public`

Atomic chunked write stream over `FsOpOpenWriteStream`, `FsOpWriteStreamChunk`, and `FsOpCommitWriteStream`.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `StreamId` | `ulong` | `get` | Gets the active server-assigned stream identifier. |

### Write

```csharp
public int Write(ReadOnlySpan<byte> data)
```

Appends `data` into the open write stream in chunks up to 4 MB.

| Parameter | Description |
| --- | --- |
| `data` | Source bytes to append. |

**Returns** Signed RPC status code (0 on success).

### Commit

```csharp
public int Commit(out uint createdInode)
```

Atomically commits all written chunks into the target directory entry and persists CoW metadata.

| Parameter | Description |
| --- | --- |
| `createdInode` | Receives the committed file inode identifier. |

**Returns** Signed RPC status code (0 on success).

### Dispose

```csharp
public void Dispose()
```

Aborts any uncommitted server-side stream state and marks this write stream closed.

## Internal members

### Constructor

```csharp
internal BasaltFsWriteStream(ServiceSession session, ulong streamId)
```

Initializes an open write stream handle.

| Parameter | Description |
| --- | --- |
| `session` | Connected `FS.ROOT` session. |
| `streamId` | Active stream handle ID. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_session` | `ServiceSession` | Underlying filesystem session. |
| `_streamId` | `ulong` | Active write stream identifier assigned by `FS.EXE`. |
| `_committed` | `bool` | True once [`BasaltFsWriteStream.Commit`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFsWriteStream#commit) succeeded. |
