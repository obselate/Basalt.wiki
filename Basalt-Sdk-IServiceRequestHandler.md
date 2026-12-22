[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.IServiceRequestHandler`

**Declared access** `public`

Callback contract implemented by Ring-3 `KindService` and `KindDriver` packages hosted inside [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost).

## Public members

### HandleRequest

```csharp
public RpcReply HandleRequest(ServiceRequest request)
```

Handles one decoded client RPC request and returns a structured [`RpcReply`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-RpcReply).

| Parameter | Description |
| --- | --- |
| `request` | Decoded client request. |

**Returns** Structured 4-word reply pushed back to the caller.

### OnPoll

```csharp
public bool OnPoll(BasaltServiceHost host)
```

Optional hook invoked on each event loop iteration before sleeping, returning true if work was done.

| Parameter | Description |
| --- | --- |
| `host` | Active [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) instance. |

**Returns** True when the host should re-poll immediately without sleeping.

### OnClientDisconnected

```csharp
public void OnClientDisconnected(int clientSlot)
```

Optional hook invoked when client slot `clientSlot` disconnects or is closed.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Zero-based disconnected client slot index. |
