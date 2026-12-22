[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltHttpResponse`

**Declared access** `public`

Metadata returned by a completed `BasaltNet.HttpGet` TLS 1.3 request.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `HttpStatus` | `uint` | HTTP response status code (such as `200`). |
| `TlsCipher` | `ushort` | Negotiated TLS 1.3 cipher suite identifier (such as `0x1301` or `0x1303`). |
| `BodyLength` | `uint` | Number of decoded HTTP response body bytes written. |
| `BodyFnv1a` | `ulong` | 64-bit FNV-1a digest of the response body. |

### Constructor

```csharp
public BasaltHttpResponse(
    uint httpStatus,
    ushort tlsCipher,
    uint bodyLength,
    ulong bodyFnv1a
)
```

Initializes a new HTTP response summary.

| Parameter | Description |
| --- | --- |
| `httpStatus` | HTTP status code. |
| `tlsCipher` | Negotiated TLS 1.3 cipher suite. |
| `bodyLength` | Decoded body byte count. |
| `bodyFnv1a` | 64-bit FNV-1a body digest. |
