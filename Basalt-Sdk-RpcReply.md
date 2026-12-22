[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.RpcReply`

**Declared access** `public`

Structured 4-word response returned by a synchronous [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession) RPC call.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `IsOk` | `bool` | `get` | Gets a value indicating whether the RPC succeeded ([`RpcReply.Status`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-RpcReply) == 0). |
| `IsDeferred` | `bool` | `get` | Gets a value indicating whether this reply is deferred and must not be written to the client ring yet. |
| `Deferred` | `RpcReply` | `get` | Sentinel reply instructing [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) to defer sending a response until the handler invokes [`BasaltServiceHost.TrySendReply`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost#trysendreply). |

| Field | Type | Description |
| --- | --- | --- |
| `Status` | `int` | Signed RPC status code (0 indicates success). |
| `Res0` | `ulong` | Primary 64-bit response word (Res0). |
| `Res1` | `ulong` | Secondary 64-bit response word (Res1). |
| `Res2` | `ulong` | Third 64-bit response word (Res2). |
| `Res3` | `ulong` | Fourth 64-bit response word (Res3). |

### Constructor

```csharp
public RpcReply(int status, ulong res0, ulong res1, ulong res2, ulong res3)
```

Initializes a new RPC reply value.

| Parameter | Description |
| --- | --- |
| `status` | Signed RPC status code. |
| `res0` | Primary response word. |
| `res1` | Secondary response word. |
| `res2` | Third response word. |
| `res3` | Fourth response word. |
