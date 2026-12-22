[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltTcpListener`

**Declared access** `public`

Listening TCP socket handle backed by `NET.IP`.

## Public members

### Accept

```csharp
public int Accept(
    uint timeoutMs,
    out BasaltTcpSocket client,
    out uint peerIpv4,
    out ushort peerPort
)
```

Awaits and accepts one inbound TCP connection.

| Parameter | Description |
| --- | --- |
| `timeoutMs` | Accept timeout in milliseconds (0 uses default 3000 ms). |
| `client` | Receives the accepted [`BasaltTcpSocket`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltTcpSocket) on success, or null. |
| `peerIpv4` | Receives the peer IPv4 address for IPv4 connections. |
| `peerPort` | Receives the peer TCP port. |

**Returns** Signed RPC status code (0 on success).

### Dispose

```csharp
public void Dispose()
```

Closes the listening TCP socket on `NET.IP`.

## Internal members

### Constructor

```csharp
internal BasaltTcpListener(ServiceSession session, ulong listenerHandle)
```

Initializes an open TCP listener wrapper.

| Parameter | Description |
| --- | --- |
| `session` | Connected `NET.IP` session. |
| `listenerHandle` | Server-assigned listener slot handle. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_session` | `ServiceSession` | Underlying `NET.IP` session. |
| `_listenerHandle` | `ulong` | Server-assigned listener socket slot handle. |
