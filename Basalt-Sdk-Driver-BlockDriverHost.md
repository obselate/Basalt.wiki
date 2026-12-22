[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.BlockDriverHost`

**Declared access** `public`

Standard [`IServiceRequestHandler`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-IServiceRequestHandler) adapter exposing an [`IBlockDeviceBackend`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-IBlockDeviceBackend) over Basalt's zero-copy `BlkOp*` protocol.

## Public members

[Constructor](#constructor) / [HandleRequest](#handlerequest) / [OnPoll](#onpoll) / [OnClientDisconnected](#onclientdisconnected) / [Dispose](#dispose)

### Constructor

```csharp
public BlockDriverHost(IBlockDeviceBackend backend, int maxBuffersPerClient)
```

Initializes a new block driver host around `backend` with dynamically scaled client tables.

| Parameter | Description |
| --- | --- |
| `backend` | Block storage backend implementation. |
| `maxBuffersPerClient` | Maximum concurrent registered DMA buffers per client (default 16). |

### HandleRequest

```csharp
public RpcReply HandleRequest(ServiceRequest request)
```

Dispatches one incoming `BlkOp*` client RPC request.

| Parameter | Description |
| --- | --- |
| `request` | Decoded client RPC request. |

**Returns** Structured 4-word RPC reply.

### OnPoll

```csharp
public bool OnPoll(BasaltServiceHost host)
```

Forwards periodic poll callbacks to the underlying [`IBlockDeviceBackend`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-IBlockDeviceBackend).

| Parameter | Description |
| --- | --- |
| `host` | Active service host. |

**Returns** True when the backend performed work.

### OnClientDisconnected

```csharp
public void OnClientDisconnected(int clientSlot)
```

Unmaps and revokes all buffers registered by disconnected client `clientSlot`.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Zero-based disconnected client slot. |

### Dispose

```csharp
public void Dispose()
```

Releases every registered client buffer across all slots.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `InitialClientSlots` | `int` | Initial client slot capacity allocated dynamically as clients connect. |
| `_maxBuffersPerClient` | `int` | Configured maximum registered VMO buffer slots per client session. |
| `_clientCapacity` | `int` | Current dynamically scaled client slot capacity. |
| `_backend` | `IBlockDeviceBackend` | Underlying block device implementation. |
| `_bufVmo` | `ulong[]` | Registered client VMO capability handles. |
| `_bufAddr` | `ulong[]` | Mapped Ring-3 virtual base addresses for registered client buffers. |
| `_bufPages` | `ulong[]` | Page counts for registered client buffers. |
| `_bufRights` | `DmaRights[]` | DMA rights bitmasks for registered client buffers. |

[EnsureClientSlot](#ensureclientslot) / [HandleRegisterBuffer](#handleregisterbuffer) / [HandleUnregisterBuffer](#handleunregisterbuffer) / [HandleBlockIo](#handleblockio) / [ReleaseBufferSlot](#releasebufferslot)

### EnsureClientSlot

```csharp
private void EnsureClientSlot(int clientSlot)
```

Grows the flat per-client buffer tables on demand so `clientSlot` is valid.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Non-negative zero-based client slot index. |

### HandleRegisterBuffer

```csharp
private RpcReply HandleRegisterBuffer(in ServiceRequest request, uint maxPages)
```

Handles `BlkOpRegisterBuffer` by receiving and mapping the client's VMO grant.

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |
| `maxPages` | Maximum permitted page count per buffer. |

**Returns** RPC reply containing buffer slot index and mapped address.

### HandleUnregisterBuffer

```csharp
private RpcReply HandleUnregisterBuffer(in ServiceRequest request)
```

Handles `BlkOpUnregisterBuffer` by unmapping and closing the target client buffer.

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |

**Returns** RPC reply status.

### HandleBlockIo

```csharp
private RpcReply HandleBlockIo(
    in ServiceRequest request,
    BlockDeviceGeometry geom,
    uint blockSize,
    uint maxPages
)
```

Handles `BlkOpReadBlocks` and `BlkOpWriteBlocks` with bounds and rights validation.

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |
| `geom` | Device geometry. |
| `blockSize` | Logical block byte size. |
| `maxPages` | Maximum buffer pages. |

**Returns** RPC reply containing blocks transferred.

### ReleaseBufferSlot

```csharp
private void ReleaseBufferSlot(int flatIndex)
```

Unmaps and revokes one flattened buffer slot.

| Parameter | Description |
| --- | --- |
| `flatIndex` | Flattened buffer index. |
