[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltTcpSocket`

**Declared access** `public`

Connected concurrent TCP socket handle backed by `NET.IP`.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Handle` | `ulong` | `get` | Gets the underlying `NET.IP` socket slot identifier. |

### Send

```csharp
public int Send(ReadOnlySpan<byte> data, out int bytesSent)
```

Transmits `data` over the connected TCP socket.

| Parameter | Description |
| --- | --- |
| `data` | Payload bytes to transmit. |
| `bytesSent` | Receives exact bytes transmitted. |

**Returns** Signed RPC status code (0 on success).

### Receive

```csharp
public int Receive(Span<byte> destination, uint timeoutMs, out int bytesRead)
```

Receives available bytes from the connected TCP socket into `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable byte span. |
| `timeoutMs` | Receive timeout in milliseconds (0 uses default 2000 ms). |
| `bytesRead` | Receives exact bytes read (0 on clean peer EOF). |

**Returns** Signed RPC status code (0 on success).

### Dispose

```csharp
public void Dispose()
```

Performs clean FIN-ACK teardown and releases the socket handle on `NET.IP`.

## Internal members

### Constructor

```csharp
internal BasaltTcpSocket(ServiceSession session, ulong socketHandle)
```

Initializes an open TCP socket wrapper.

| Parameter | Description |
| --- | --- |
| `session` | Connected `NET.IP` session. |
| `socketHandle` | Server-assigned socket slot handle. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_session` | `ServiceSession` | Underlying `NET.IP` session. |
| `_socketHandle` | `ulong` | Server-assigned TCP socket slot handle. |
