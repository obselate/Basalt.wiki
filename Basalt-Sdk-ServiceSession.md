[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.ServiceSession`

**Declared access** `public`

Safe Ring-3 client wrapper around a 4 KB SPSC IPC channel session brokered through `SUP.DIR`.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Endpoint` | `ulong` | `get` | Gets the active IPC channel endpoint handle, or 0 when closed. |
| `RingAddress` | `ulong` | `get` | Gets the mapped 4 KB session ring virtual base address, or 0 when closed. |
| `IsConnected` | `bool` | `get` | Gets a value indicating whether this session holds an open channel endpoint and mapped ring. |

[Attach](#attach) / [Connect](#connect) / [OpenPackageRootOrNull](#openpackagerootornull) / [ConnectOrNull](#connectornull) / [OpenPackageRoot](#openpackageroot) / [Connect (2)](#connect-2) / [AllocateRequestId](#allocaterequestid) / [Call](#call) / [SendHandle](#sendhandle) / [ReceiveHandle](#receivehandle) / [WritePath](#writepath) / [WritePath (2)](#writepath-2) / [WritePath (3)](#writepath-3) / [TryWriteUtf8String](#trywriteutf8string) / [Dispose](#dispose)

### Attach

```csharp
public static ServiceSession Attach(
    ulong endpoint,
    ulong ringAddress,
    bool ownsEndpoint
)
```

Wraps an already connected and mapped 4 KB session channel (such as Supervisor's `SUP.DIR` bootstrap channel).

| Parameter | Description |
| --- | --- |
| `endpoint` | Channel endpoint handle. |
| `ringAddress` | Mapped 4 KB ring virtual base address. |
| `ownsEndpoint` | True when disposing should close `endpoint`. |

**Returns** An attached [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession) instance.

### Connect

```csharp
public static int Connect(
    ServiceSession directory,
    ulong serviceTag,
    out ServiceSession session
)
```

Connects to a registered service `serviceTag` via `directory` using an automatically allocated 4 KB session ring window.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` service session. |
| `serviceTag` | 8-byte little-endian ASCII service tag (see [`ServiceTags`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-ServiceTags)). |
| `session` | Receives the connected [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession) on success, or null on error. |

**Returns** Signed RPC status code (0 on success).

### OpenPackageRootOrNull

```csharp
public static ServiceSession OpenPackageRootOrNull(
    ServiceSession directory,
    ulong ringVirtualBase
)
```

Opens a read-only `FS.ROOT` session rooted at `/pkgs/<id>/` mapped at `ringVirtualBase`, returning null on failure.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` service session. |
| `ringVirtualBase` | 4 KB-aligned virtual address for the session ring. |

**Returns** Connected package-root [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession), or null on error.

### ConnectOrNull

```csharp
public static ServiceSession ConnectOrNull(
    ServiceSession directory,
    ulong serviceTag,
    ulong ringVirtualBase
)
```

Connects to `serviceTag` via `directory` mapped at `ringVirtualBase`, returning null on failure.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` service session. |
| `serviceTag` | 8-byte little-endian ASCII service tag. |
| `ringVirtualBase` | 4 KB-aligned virtual address for the session ring. |

**Returns** Connected [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession), or null on error.

### OpenPackageRoot

```csharp
public static int OpenPackageRoot(
    ServiceSession directory,
    out ServiceSession session
)
```

Opens a read-only subtree-locked `FS.ROOT` session rooted at the calling package's `/pkgs/<id>/` directory via `DirOpOpenPkgRoot`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` service session. |
| `session` | Receives the connected read-only package-root session on success, or null on error. |

**Returns** Signed RPC status code (0 on success).

### Connect (2)

```csharp
public static int Connect(
    ServiceSession directory,
    ulong serviceTag,
    ulong ringVirtualBase,
    out ServiceSession session
)
```

Connects to a registered service `serviceTag` via `directory` using a newly allocated 4 KB session ring at `ringVirtualBase`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` service session. |
| `serviceTag` | 8-byte little-endian ASCII service tag (see [`ServiceTags`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-ServiceTags)). |
| `ringVirtualBase` | 4 KB-aligned virtual address where the new session ring will be mapped. |
| `session` | Receives the connected [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession) on success, or null on error. |

**Returns** Signed RPC status code (0 on success).

### AllocateRequestId

```csharp
public ulong AllocateRequestId()
```

Allocates the next monotonic request correlation identifier for this session.

**Returns** Monotonic 64-bit request identifier.

### Call

```csharp
public RpcReply Call(
    uint opCode,
    uint flags,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong name0,
    ulong name1
)
```

Executes a synchronous blocking RPC call and returns its 4-word [`RpcReply`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-RpcReply).

| Parameter | Description |
| --- | --- |
| `opCode` | Service RPC opcode. |
| `flags` | Optional request flags bitmask. |
| `arg0` | First 64-bit request argument. |
| `arg1` | Second 64-bit request argument. |
| `arg2` | Third 64-bit request argument. |
| `arg3` | Fourth 64-bit request argument. |
| `name0` | First 8-byte inline name chunk or ring path offset. |
| `name1` | Second 8-byte inline name chunk or ring path length. |

**Returns** Structured [`RpcReply`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-RpcReply) containing status and response words.

### SendHandle

```csharp
public bool SendHandle(ulong handle)
```

Linearly transfers one capability handle to the connected peer.

| Parameter | Description |
| --- | --- |
| `handle` | Capability handle to transfer linearly. |

**Returns** True when the handle transfer succeeded.

### ReceiveHandle

```csharp
public bool ReceiveHandle(out ulong handle)
```

Blocks until a linearly transferred capability handle is received from the peer.

| Parameter | Description |
| --- | --- |
| `handle` | Receives the transferred capability handle. |

**Returns** True when a valid non-zero handle was received.

### WritePath

```csharp
public bool WritePath(ReadOnlySpan<byte> utf8Path)
```

Stages a UTF-8 path or hostname into the upper ring path area at [`SipServiceProtocol.RingPathOffset`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol).

| Parameter | Description |
| --- | --- |
| `utf8Path` | UTF-8 bytes to stage (1..1024 bytes). |

**Returns** True when staged cleanly.

### WritePath (2)

```csharp
public bool WritePath(string path, out int utf8ByteLength)
```

UTF-8 encodes a string path or hostname into the upper ring path area at [`SipServiceProtocol.RingPathOffset`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol).

| Parameter | Description |
| --- | --- |
| `path` | String path or hostname to encode (non-empty, no NUL, valid UTF-16). |
| `utf8ByteLength` | Receives the exact encoded UTF-8 byte length written. |

**Returns** True when encoded cleanly within [`SipServiceProtocol.RingPathMaxBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol).

### WritePath (3)

```csharp
public bool WritePath(string path)
```

UTF-8 encodes a string path or hostname into the upper ring path area at [`SipServiceProtocol.RingPathOffset`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol).

| Parameter | Description |
| --- | --- |
| `path` | String path or hostname to encode (non-empty, no NUL, valid UTF-16). |

**Returns** True when encoded cleanly within [`SipServiceProtocol.RingPathMaxBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol).

### TryWriteUtf8String

```csharp
public static bool TryWriteUtf8String(
    ulong dst,
    int maxBytes,
    string value,
    out int bytesWritten
)
```

Encodes a UTF-16 string into strict UTF-8 bytes at `dst`, rejecting NUL characters and unpaired surrogates.

| Parameter | Description |
| --- | --- |
| `dst` | Destination virtual address. |
| `maxBytes` | Maximum byte capacity available at `dst`. |
| `value` | Source UTF-16 string. |
| `bytesWritten` | Receives the exact encoded UTF-8 byte count. |

**Returns** True when `value` was non-empty, well-formed, and fit within `maxBytes`.

### Dispose

```csharp
public void Dispose()
```

Closes the owned channel endpoint and unmaps/revokes the owned 4 KB session ring VMO.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_endpoint` | `ulong` | Client channel endpoint capability handle. |
| `_ringVmo` | `VmoBuffer` | Optional owned 4 KB session ring VMO wrapper. |
| `_ringAddress` | `ulong` | Mapped 4 KB session ring virtual base address. |
| `_ownsEndpoint` | `bool` | True when [`ServiceSession.Dispose`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession#dispose) must close [`ServiceSession._endpoint`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession). |
| `_nextRequestId` | `ulong` | Monotonic per-session request correlation identifier. |
| `_ownsRingVa` | `bool` | True when disposing this session must return [`ServiceSession._ringAddress`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession) to [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |

### Constructor

```csharp
private ServiceSession(
    ulong endpoint,
    VmoBuffer ringVmo,
    ulong ringAddress,
    bool ownsEndpoint,
    bool ownsRingVa
)
```

Initializes a new service session wrapper.

| Parameter | Description |
| --- | --- |
| `endpoint` | Client channel endpoint handle. |
| `ringVmo` | Owned 4 KB ring VMO buffer, or null when externally mapped. |
| `ringAddress` | Mapped 4 KB ring virtual base address. |
| `ownsEndpoint` | True when disposing this session closes `endpoint`. |
| `ownsRingVa` | True when disposing this session returns `ringAddress` to [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |

### ConnectInternal

```csharp
private static int ConnectInternal(
    ServiceSession directory,
    uint dirOp,
    ulong arg0,
    ulong ringVirtualBase,
    bool ownsVa,
    out ServiceSession session
)
```

Shared brokered session establishment path for `DirOpConnect` and `DirOpOpenPkgRoot`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `dirOp` | Directory broker opcode (`DirOpConnect` or `DirOpOpenPkgRoot`). |
| `arg0` | Primary directory RPC argument (target service tag or 0). |
| `ringVirtualBase` | 4 KB-aligned virtual base for mapping the new session ring. |
| `ownsVa` | True when disposing the session releases `ringVirtualBase` back to [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |
| `session` | Receives the established session on success. |

**Returns** Signed RPC status code (0 on success).
