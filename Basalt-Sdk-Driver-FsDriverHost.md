[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.FsDriverHost`

**Declared access** `public`

Standard [`IServiceRequestHandler`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-IServiceRequestHandler) adapter exposing an [`IFilesystemBackend`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-IFilesystemBackend) over Basalt's `KindFsDriver` `FsOp*` protocol.

## Public members

### Constructor

```csharp
public FsDriverHost(IFilesystemBackend backend)
```

Initializes a new external filesystem driver host around `backend`.

| Parameter | Description |
| --- | --- |
| `backend` | Filesystem backend implementation. |

### HandleRequest

```csharp
public RpcReply HandleRequest(ServiceRequest request)
```

Dispatches one incoming `FsOp*` RPC request from `FS.EXE` or direct clients.

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |

**Returns** Structured 4-word RPC reply.

### OnPoll

```csharp
public bool OnPoll(BasaltServiceHost host)
```

Idle poll hook (filesystem drivers wake purely on incoming RPC channels).

| Parameter | Description |
| --- | --- |
| `host` | Active service host. |

**Returns** Always false.

### OnClientDisconnected

```csharp
public void OnClientDisconnected(int clientSlot)
```

Client disconnect hook.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Zero-based disconnected client slot. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxTransferBytes` | `ulong` | Maximum single range read or file write transfer size (4 MB). |
| `_backend` | `IFilesystemBackend` | Underlying filesystem implementation. |
| `_pathBuf` | `byte[]` | Reusable 1024-byte path decoding scratch buffer. |

### HandleReadRange

```csharp
private RpcReply HandleReadRange(in ServiceRequest request)
```

Handles `FsOpReadRange` by mapping the caller's writable VMO grant and invoking [`IFilesystemBackend.ReadRange`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-IFilesystemBackend#readrange).

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |

**Returns** RPC reply with exact bytes read.

### HandleWriteFile

```csharp
private RpcReply HandleWriteFile(in ServiceRequest request)
```

Handles `FsOpWriteFile` by mapping the caller's read-only VMO grant and invoking [`IFilesystemBackend.WriteFile`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-IFilesystemBackend#writefile).

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |

**Returns** RPC reply with created inode identifier.

### HandleListDirUtf8

```csharp
private RpcReply HandleListDirUtf8(in ServiceRequest request)
```

Handles `FsOpListDirUtf8` by mapping the caller's writable output VMO grant.

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |

**Returns** RPC reply with serialized entry count and next pagination cursor.

### DecodePath

```csharp
private int DecodePath(in ServiceRequest request)
```

Decodes either a ring-staged UTF-8 path or inline 16-byte ASCII name into [`FsDriverHost._pathBuf`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-FsDriverHost).

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |

**Returns** Decoded byte length, or 0 if invalid.
