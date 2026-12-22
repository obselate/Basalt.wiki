[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltFsReadStream`

**Declared access** `public`

Streaming read cursor over an open regular file inode using zero-copy `FsOpReadRange` transfers.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Inode` | `uint` | `get` | Gets the target file inode identifier. |
| `TotalLength` | `ulong` | `get` | Gets the total byte length of the file. |
| `Position` | `ulong` | `get, set` | Gets or sets the current byte read offset. |

### Read

```csharp
public int Read(Span<byte> destination, out int bytesRead)
```

Reads up to `destination` length bytes from the current position.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable byte span. |
| `bytesRead` | Receives exact bytes read (0 on EOF). |

**Returns** Signed RPC status code (0 on success).

### Dispose

```csharp
public void Dispose()
```

Releases any transient state held by this read stream.

## Internal members

### Constructor

```csharp
internal BasaltFsReadStream(ServiceSession session, uint inode, ulong totalLength)
```

Initializes a streaming file reader.

| Parameter | Description |
| --- | --- |
| `session` | Connected `FS.ROOT` session. |
| `inode` | Regular file inode identifier. |
| `totalLength` | Total file length in bytes. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_session` | `ServiceSession` | Underlying filesystem session. |
| `_inode` | `uint` | Target regular file inode. |
| `_totalLength` | `ulong` | Total file byte length captured when the stream opened. |
| `_offset` | `ulong` | Current byte offset inside the file. |
