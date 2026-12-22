[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltHttpsStream`

**Declared access** `public`

Streaming TLS 1.3 HTTPS response reader backed by `NetOpHttpsStreamRead`.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `HttpStatus` | `uint` | `get` | Gets the HTTP status code returned by the server. |
| `TlsCipher` | `ushort` | `get` | Gets the negotiated TLS 1.3 cipher suite identifier. |
| `ContentLength` | `ulong` | `get` | Gets the declared Content-Length (or unknown sentinel when chunked). |

### ReadChunk

```csharp
public int ReadChunk(Span<byte> destination, out int bytesRead, out bool eof)
```

Reads the next decoded body chunk into `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable byte span. |
| `bytesRead` | Receives exact decoded bytes written. |
| `eof` | Receives true when end-of-body was reached. |

**Returns** Signed RPC status code (0 on success).

### Dispose

```csharp
public void Dispose()
```

Closes the active HTTPS stream on `NET.IP`.

## Internal members

### Constructor

```csharp
internal BasaltHttpsStream(
    ServiceSession session,
    ulong streamId,
    uint httpStatus,
    ushort tlsCipher,
    ulong contentLength
)
```

Initializes an open HTTPS stream handle.

| Parameter | Description |
| --- | --- |
| `session` | Connected `NET.IP` session. |
| `streamId` | Active stream identifier. |
| `httpStatus` | HTTP status code. |
| `tlsCipher` | Negotiated TLS 1.3 cipher suite. |
| `contentLength` | Reported Content-Length or unknown sentinel. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_session` | `ServiceSession` | Underlying `NET.IP` session. |
| `_streamId` | `ulong` | Server-assigned stream identifier. |
