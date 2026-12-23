[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.HttpsClient`

**Declared access** `public`

HTTP/1.1 over TLS 1.3 client supporting dual-stack IPv4/IPv6, bounded HTTPS redirect following with downgrade protection, Content-Length and incremental chunked transfer-encoding, and unlimited streaming downloads.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `UnknownContentLength` | `ulong` | Sentinel indicating unknown HTTP Content-Length (chunked or close-delimited response). |

[CloseStream](#closestream) / [CloseStreamForClient](#closestreamforclient) / [Get](#get) / [OpenStream](#openstream) / [ReadStreamChunk](#readstreamchunk)

### CloseStream

```csharp
public static void CloseStream(ulong streamId, int ownerClient)
```

Closes an active streaming HTTPS session and tears down its underlying TLS 1.3 and TCP connection.

| Parameter | Description |
| --- | --- |
| `streamId` | Stream identifier returned by &lt;see cref="OpenStream"/&gt;. |
| `ownerClient` | Caller client session index (-1 for internal callers). |

### CloseStreamForClient

```csharp
public static void CloseStreamForClient(int ownerClient)
```

Releases any open HTTPS stream owned by &lt;paramref name="ownerClient"/&gt; upon client disconnect.

| Parameter | Description |
| --- | --- |
| `ownerClient` | Disconnecting client session index. |

### Get

```csharp
public static int Get(
    uint dstIp,
    ulong dstHi,
    ulong dstLo,
    ushort dstPort,
    ulong hostAddr,
    uint hostLen,
    ulong pathAddr,
    uint pathLen,
    byte[] rootCaPub,
    uint flags,
    ulong outVaddr,
    uint maxOutBytes,
    out uint outHttpStatus,
    out uint outBodyLen,
    out ulong outBodyFnv,
    out ushort outCipher
)
```

Executes a one-shot authenticated HTTPS GET request over TLS 1.3 (IPv4 or IPv6) with bounded redirect following and writes the decoded response body directly into &lt;paramref name="outVaddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstIp` | Resolved server IPv4 address (or 0 to resolve via DNS). |
| `dstHi` | Resolved server IPv6 upper 64 bits when `NetFlagUseIpv6` is set (or 0 to resolve AAAA). |
| `dstLo` | Resolved server IPv6 lower 64 bits when `NetFlagUseIpv6` is set. |
| `dstPort` | Destination HTTPS TCP port (defaults to 443 when 0). |
| `hostAddr` | Mapped readable virtual address of UTF-8 hostname / SNI. |
| `hostLen` | Exact byte length of hostname (1..253). |
| `pathAddr` | Mapped readable virtual address of UTF-8 HTTP request path. |
| `pathLen` | Exact byte length of HTTP request path (1..512). |
| `rootCaPub` | 32-byte fallback or pinned Ed25519 Root CA public key. |
| `flags` | Request flags (`NetFlagForce*`, `NetFlagPinnedRootKey`, `NetFlagUseIpv6`, `NetFlagNoRedirects`). |
| `outVaddr` | Mapped writable caller output VMO base address. |
| `maxOutBytes` | Maximum response body bytes writable into &lt;paramref name="outVaddr"/&gt;. |
| `outHttpStatus` | Receives the final parsed HTTP status code. |
| `outBodyLen` | Receives the exact number of decoded response body bytes written. |
| `outBodyFnv` | Receives the 64-bit FNV-1a digest of the response body. |
| `outCipher` | Receives the negotiated TLS 1.3 cipher suite. |

**Returns** RpcOk on verified HTTPS transfer, or an explicit negative RPC error code.

### OpenStream

```csharp
public static int OpenStream(
    int ownerClient,
    uint dstIp,
    ulong dstHi,
    ulong dstLo,
    ushort dstPort,
    ulong hostAddr,
    uint hostLen,
    ulong pathAddr,
    uint pathLen,
    byte[] rootCaPub,
    uint flags,
    out uint outHttpStatus,
    out ulong outContentLen,
    out ushort outCipher,
    out ulong outStreamId
)
```

Opens a streaming authenticated HTTPS GET request over TLS 1.3, following up to 5 HTTPS redirects while strictly rejecting `http://` downgrades and redirect loops.

| Parameter | Description |
| --- | --- |
| `ownerClient` | Owning client session slot index (-1 for internal callers). |
| `dstIp` | Optional pre-resolved IPv4 address (0 triggers DNS A lookup). |
| `dstHi` | Optional pre-resolved IPv6 upper 64 bits when `NetFlagUseIpv6` is set (0 triggers DNS AAAA lookup). |
| `dstLo` | Optional pre-resolved IPv6 lower 64 bits. |
| `dstPort` | Destination HTTPS TCP port (0 defaults to 443). |
| `hostAddr` | Mapped readable virtual address of UTF-8 hostname / SNI. |
| `hostLen` | Exact byte length of hostname (1..253). |
| `pathAddr` | Mapped readable virtual address of UTF-8 HTTP request path. |
| `pathLen` | Exact byte length of HTTP request path (1..512). |
| `rootCaPub` | 32-byte fallback or pinned Ed25519 Root CA public key. |
| `flags` | Request flags bitmask. |
| `outHttpStatus` | Receives the final HTTP status code. |
| `outContentLen` | Receives the parsed Content-Length or &lt;see cref="UnknownContentLength"/&gt;. |
| `outCipher` | Receives the negotiated TLS 1.3 cipher suite. |
| `outStreamId` | Receives the non-zero stream handle identifier. |

**Returns** RpcOk when headers are parsed and the stream is ready for &lt;see cref="ReadStreamChunk"/&gt;, or an explicit negative RPC error code.

### ReadStreamChunk

```csharp
public static int ReadStreamChunk(
    ulong streamId,
    int ownerClient,
    ulong dstAddr,
    uint maxBytes,
    out uint outRead,
    out bool outEof
)
```

Reads the next decoded response body chunk (up to &lt;paramref name="maxBytes"/&gt;) from an open HTTPS stream into &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `streamId` | Stream identifier returned by &lt;see cref="OpenStream"/&gt;. |
| `ownerClient` | Caller client session index (-1 for internal callers). |
| `dstAddr` | Mapped writable destination buffer virtual address. |
| `maxBytes` | Maximum number of decoded bytes to copy. |
| `outRead` | Receives the exact number of decoded bytes written (0 on EOF). |
| `outEof` | Receives true when the end of the HTTP response body has been reached. |

**Returns** RpcOk on data or EOF, or an explicit negative RPC error code.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `HttpScratchVaddr` | `ulong` | Virtual base address inside Tls13Client's working window reserved for post-handshake HTTP request, header, and prefetch staging (32 KB). |
| `MaxHeaderBytes` | `uint` | Maximum HTTP response header bytes parsed before rejecting a malformed response (16 KB). |
| `MaxLocationBytes` | `uint` | Maximum HTTP Location header value length in bytes (scheme, host, port, and 8 KB path). |
| `MaxRedirectPathBytes` | `uint` | Maximum HTTP redirect request-target path length in bytes (8 KB, meeting RFC 9110 Section 4.1 8,000-octet recommendation). |
| `MaxRedirects` | `uint` | Maximum number of HTTP 301/302/307/308 redirects followed per request before returning RpcErrTooManyRedirects. |
| `OffPrefetch` | `ulong` | Offset inside &lt;see cref="HttpScratchVaddr"/&gt; for prefetched response body bytes (16 KB). |
| `PrefetchCap` | `uint` | Byte capacity of the prefetched response body staging buffer (matches MaxHeaderBytes so zero body bytes are truncated). |
| `_chunkNeedCrlf` | `bool` | True when a chunk's trailing CRLF must be consumed before reading the next chunk header. |
| `_chunkRem` | `uint` | Remaining data bytes in the current HTTP chunked block. |
| `_curHost` | `byte[]` | Active host staging array (preserved across redirect handshakes). |
| `_curPath` | `byte[]` | Active path staging array (preserved across redirect handshakes, 8 KB per RFC 9110 Section 4.1). |
| `_locBuf` | `byte[]` | Parsed Location header value staging array. |
| `_nextStreamId` | `ulong` | Monotonic stream identifier generator. |
| `_prefetchLen` | `uint` | Current unread byte count inside the prefetch buffer at &lt;see cref="OffPrefetch"/&gt;. |
| `_prefetchOff` | `uint` | Current unread byte offset inside the prefetch buffer at &lt;see cref="OffPrefetch"/&gt;. |
| `_streamActive` | `bool` | True while a streaming HTTPS response session is open. |
| `_streamChunked` | `bool` | True when the active stream uses HTTP/1.1 Transfer-Encoding: chunked. |
| `_streamContentLen` | `ulong` | Expected Content-Length for non-chunked streams, or &lt;see cref="UnknownContentLength"/&gt;. |
| `_streamDelivered` | `ulong` | Total decoded body bytes already delivered to the caller for the active stream. |
| `_streamEof` | `bool` | True once the active stream reached logical end-of-body. |
| `_streamId` | `ulong` | Monotonic active HTTPS stream identifier. |
| `_streamOwner` | `int` | Owning client session slot index (-1 for internal callers). |

[AppendAscii](#appendascii) / [ApplyRedirectLocation](#applyredirectlocation) / [ArrayStartsWithIgnoreCase](#arraystartswithignorecase) / [ContainsIgnoreCase](#containsignorecase) / [CopyFromMem](#copyfrommem) / [CopyToMem](#copytomem) / [DecodeHex](#decodehex) / [FindCrlfCrlf](#findcrlfcrlf) / [IsSafeHttpTokenBytes](#issafehttptokenbytes) / [ParseHeaders](#parseheaders) / [ParseHttpStatus](#parsehttpstatus) / [ReadChunkedDecoded](#readchunkeddecoded) / [ReadRawStreamByte](#readrawstreambyte) / [StartsWithIgnoreCase](#startswithignorecase) / [ToLowerAscii](#tolowerascii)

### AppendAscii

```csharp
private static void AppendAscii(ulong dst, ref uint pos, string text)
```

Appends ASCII string &lt;paramref name="text"/&gt; into mapped memory at &lt;paramref name="dst"/&gt; + &lt;paramref name="pos"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination virtual base address. |
| `pos` | In/out byte cursor. |
| `text` | ASCII string literal to write. |

### ApplyRedirectLocation

```csharp
private static int ApplyRedirectLocation(
    byte[] loc,
    uint locLen,
    ref uint curHostLen,
    ref uint curPathLen,
    ref ushort curPort,
    out bool outHostChanged
)
```

Applies an HTTP `Location:` header target to the active host, port, and path, strictly rejecting `http://` or non-HTTPS scheme downgrades.

| Parameter | Description |
| --- | --- |
| `loc` | Location header byte array. |
| `locLen` | Byte length of &lt;paramref name="loc"/&gt;. |
| `curHostLen` | In/out length of &lt;see cref="_curHost"/&gt;. |
| `curPathLen` | In/out length of &lt;see cref="_curPath"/&gt;. |
| `curPort` | In/out target HTTPS port. |
| `outHostChanged` | Receives true when the hostname changed and requires re-resolution. |

**Returns** RpcOk on valid HTTPS or relative target, or RpcErrTlsDowngrade on plaintext or invalid scheme.

### ArrayStartsWithIgnoreCase

```csharp
private static bool ArrayStartsWithIgnoreCase(byte[] arr, uint len, string prefix)
```

Case-insensitively checks whether byte array &lt;paramref name="arr"/&gt; starts with lowercase ASCII literal &lt;paramref name="prefix"/&gt;.

| Parameter | Description |
| --- | --- |
| `arr` | Byte array. |
| `len` | Valid byte length. |
| `prefix` | Lowercase ASCII prefix literal. |

**Returns** True when matched.

### ContainsIgnoreCase

```csharp
private static bool ContainsIgnoreCase(ulong addr, uint len, string needle)
```

Case-insensitively searches for ASCII literal &lt;paramref name="needle"/&gt; inside &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Mapped source buffer virtual address. |
| `len` | Available byte length. |
| `needle` | Lowercase ASCII substring literal. |

**Returns** True when found.

### CopyFromMem

```csharp
private static void CopyFromMem(ulong srcAddr, byte[] dst, uint len)
```

Copies &lt;paramref name="len"/&gt; bytes from mapped memory into a managed byte array.

| Parameter | Description |
| --- | --- |
| `srcAddr` | Source mapped virtual address. |
| `dst` | Destination byte array. |
| `len` | Byte length to copy. |

### CopyToMem

```csharp
private static void CopyToMem(byte[] src, uint len, ulong dstAddr)
```

Copies &lt;paramref name="len"/&gt; bytes from a managed byte array into mapped memory.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `len` | Byte length to copy. |
| `dstAddr` | Destination mapped virtual address. |

### DecodeHex

```csharp
private static uint DecodeHex(byte ch)
```

Decodes one ASCII hex digit into 0..15, or 255 if invalid.

| Parameter | Description |
| --- | --- |
| `ch` | ASCII byte. |

**Returns** Nibble value 0..15 or 255.

### FindCrlfCrlf

```csharp
private static int FindCrlfCrlf(ulong buf, uint len)
```

Searches for the "\\r\\n\\r\\n" HTTP header terminator inside &lt;paramref name="buf"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Mapped buffer virtual address. |
| `len` | Current valid byte length. |

**Returns** Byte offset of the first '\\r' of "\\r\\n\\r\\n", or -1 if not yet present.

### IsSafeHttpTokenBytes

```csharp
private static bool IsSafeHttpTokenBytes(byte[] buf, uint len)
```

Checks that every byte in &lt;paramref name="buf"/&gt; is printable non-whitespace ASCII (0x21..0x7E) to block HTTP CRLF and header injection.

| Parameter | Description |
| --- | --- |
| `buf` | Byte array to validate. |
| `len` | Active byte length to inspect. |

**Returns** True when every byte is safe visible ASCII.

### ParseHeaders

```csharp
private static bool ParseHeaders(
    ulong buf,
    uint len,
    out ulong outContentLength,
    out bool outChunked,
    byte[] outLocBuf,
    out uint outLocLen
)
```

Scans HTTP/1.1 header lines for `Content-Length`, `Transfer-Encoding: chunked`, and `Location`, rejecting conflicting or malformed framing headers.

| Parameter | Description |
| --- | --- |
| `buf` | Mapped header buffer virtual address. |
| `len` | Header byte length (excluding final CRLFCRLF). |
| `outContentLength` | Receives parsed 64-bit Content-Length or &lt;see cref="UnknownContentLength"/&gt;. |
| `outChunked` | Receives true when Transfer-Encoding includes "chunked". |
| `outLocBuf` | Destination array for trimmed `Location` header value. |
| `outLocLen` | Receives byte length written to &lt;paramref name="outLocBuf"/&gt;. |

**Returns** True when header framing is unambiguous and well-formed, false on smuggling or overflow anomalies.

### ParseHttpStatus

```csharp
private static uint ParseHttpStatus(ulong buf, uint len)
```

Parses the 3-digit HTTP status code from the "HTTP/1.x NNN" status line.

| Parameter | Description |
| --- | --- |
| `buf` | Mapped header buffer virtual address. |
| `len` | Header byte length. |

**Returns** Parsed numeric status code (e.g. 200), or 0 if malformed.

### ReadChunkedDecoded

```csharp
private static int ReadChunkedDecoded(
    ulong dstAddr,
    uint maxBytes,
    out uint outRead,
    out bool outEof
)
```

Incrementally decodes an HTTP/1.1 `Transfer-Encoding: chunked` body into &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Writable destination virtual address. |
| `maxBytes` | Maximum decoded bytes to produce in this call. |
| `outRead` | Receives decoded byte count written. |
| `outEof` | Receives true once the terminating 0-byte chunk is reached. |

**Returns** RpcOk or an explicit negative RPC error code.

### ReadRawStreamByte

```csharp
private static bool ReadRawStreamByte(out byte outByte)
```

Reads one raw decrypted HTTP stream byte using the 4 KB prefetch staging buffer.

| Parameter | Description |
| --- | --- |
| `outByte` | Receives the next raw byte. |

**Returns** True when a byte was read, false on EOF or TLS error.

### StartsWithIgnoreCase

```csharp
private static bool StartsWithIgnoreCase(ulong addr, uint len, string prefix)
```

Case-insensitively checks whether bytes at &lt;paramref name="addr"/&gt; begin with ASCII literal &lt;paramref name="prefix"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Mapped source buffer virtual address. |
| `len` | Available byte length at &lt;paramref name="addr"/&gt;. |
| `prefix` | Lowercase ASCII prefix literal. |

**Returns** True when the prefix matches.

### ToLowerAscii

```csharp
private static byte ToLowerAscii(byte c)
```

Converts an uppercase ASCII letter byte to lowercase.

| Parameter | Description |
| --- | --- |
| `c` | Input byte. |

**Returns** Lowercase byte if ASCII A..Z, otherwise unchanged.
