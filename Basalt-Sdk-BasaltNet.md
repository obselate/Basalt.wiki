[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltNet`

**Declared access** `public`

High-level `NET.IP` client facade supporting dual-stack DNS, ICMP ping, concurrent TCP sockets, and WebPKI TLS 1.3 HTTPS requests.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Session` | `ServiceSession` | `get` | Gets the underlying `NET.IP` [`ServiceSession`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceSession). |

[Connect](#connect) / [QueryStatus](#querystatus) / [ResolveDnsIpv4](#resolvednsipv4) / [ResolveDnsIpv6](#resolvednsipv6) / [PingIpv4](#pingipv4) / [PingIpv6](#pingipv6) / [HttpGet](#httpget) / [HttpOpenStream](#httpopenstream) / [TcpConnect](#tcpconnect) / [TcpListen](#tcplisten) / [Dispose](#dispose)

### Connect

```csharp
public static int Connect(ServiceSession directory, out BasaltNet net)
```

Connects to `NET.IP` via `directory`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` service session. |
| `net` | Receives the connected [`BasaltNet`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltNet) facade on success, or null. |

**Returns** Signed RPC status code (0 on success).

### QueryStatus

```csharp
public int QueryStatus(out BasaltNetStatus status)
```

Queries active NIC hardware metadata, IPv4 configuration, and packet counters.

| Parameter | Description |
| --- | --- |
| `status` | Receives the network status snapshot. |

**Returns** Signed RPC status code (0 on success).

### ResolveDnsIpv4

```csharp
public int ResolveDnsIpv4(string hostname, out uint ipv4)
```

Resolves `hostname` to an IPv4 A record.

| Parameter | Description |
| --- | --- |
| `hostname` | ASCII DNS hostname. |
| `ipv4` | Receives resolved IPv4 address packed in host big-endian order. |

**Returns** Signed RPC status code (0 on success).

### ResolveDnsIpv6

```csharp
public int ResolveDnsIpv6(string hostname, out ulong ipv6Hi, out ulong ipv6Lo)
```

Resolves `hostname` to an IPv6 AAAA record.

| Parameter | Description |
| --- | --- |
| `hostname` | ASCII DNS hostname. |
| `ipv6Hi` | Receives upper 64 bits of the resolved IPv6 address. |
| `ipv6Lo` | Receives lower 64 bits of the resolved IPv6 address. |

**Returns** Signed RPC status code (0 on success).

### PingIpv4

```csharp
public int PingIpv4(uint ipv4, ushort sequence)
```

Executes an ICMPv4 Echo Request/Reply ping to `ipv4`.

| Parameter | Description |
| --- | --- |
| `ipv4` | Destination IPv4 address packed big-endian. |
| `sequence` | 16-bit ICMP sequence number. |

**Returns** Signed RPC status code (0 on reply received).

### PingIpv6

```csharp
public int PingIpv6(ulong ipv6Hi, ulong ipv6Lo, ushort sequence)
```

Executes an ICMPv6 Echo Request/Reply ping to the specified 128-bit IPv6 destination.

| Parameter | Description |
| --- | --- |
| `ipv6Hi` | Upper 64 bits of the IPv6 address. |
| `ipv6Lo` | Lower 64 bits of the IPv6 address. |
| `sequence` | 16-bit ICMPv6 sequence number. |

**Returns** Signed RPC status code (0 on reply received).

### HttpGet

```csharp
public int HttpGet(
    string hostname,
    ushort port,
    string path,
    Span<byte> bodyDestination,
    out BasaltHttpResponse response,
    uint flags,
    uint ipv4Hint
)
```

Executes a complete TLS 1.3 HTTPS GET request and copies the decoded response body into `bodyDestination`.

| Parameter | Description |
| --- | --- |
| `hostname` | SNI and HTTP Host header ASCII hostname. |
| `port` | Remote TCP port (typically `443`). |
| `path` | HTTP request path starting with `/`. |
| `bodyDestination` | Target mutable byte span for the response body. |
| `response` | Receives response status, cipher, length, and digest metadata. |
| `flags` | Optional `NetFlag*` modifiers. |
| `ipv4Hint` | Optional pre-resolved IPv4 address (0 triggers DNS resolution). |

**Returns** Signed RPC status code (0 on success).

### HttpOpenStream

```csharp
public int HttpOpenStream(
    string hostname,
    ushort port,
    string path,
    out BasaltHttpsStream stream,
    uint flags,
    uint ipv4Hint
)
```

Opens a streaming TLS 1.3 HTTPS GET response reader.

| Parameter | Description |
| --- | --- |
| `hostname` | SNI and HTTP Host header ASCII hostname. |
| `port` | Remote TCP port (typically `443`). |
| `path` | HTTP request path starting with `/`. |
| `stream` | Receives the open [`BasaltHttpsStream`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltHttpsStream) on success, or null. |
| `flags` | Optional `NetFlag*` modifiers. |
| `ipv4Hint` | Optional pre-resolved IPv4 address (0 triggers DNS resolution). |

**Returns** Signed RPC status code (0 on success).

### TcpConnect

```csharp
public int TcpConnect(
    uint ipv4,
    ushort port,
    out BasaltTcpSocket socket,
    ushort localPort
)
```

Opens a persistent outbound IPv4 TCP connection.

| Parameter | Description |
| --- | --- |
| `ipv4` | Destination IPv4 address packed big-endian. |
| `port` | Destination TCP port. |
| `socket` | Receives the connected [`BasaltTcpSocket`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltTcpSocket) on success, or null. |
| `localPort` | Optional local ephemeral port (0 auto-assigns). |

**Returns** Signed RPC status code (0 on success).

### TcpListen

```csharp
public int TcpListen(ushort localPort, out BasaltTcpListener listener)
```

Binds a listening TCP socket on `localPort`.

| Parameter | Description |
| --- | --- |
| `localPort` | Local TCP port to bind. |
| `listener` | Receives the open [`BasaltTcpListener`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltTcpListener) on success, or null. |

**Returns** Signed RPC status code (0 on success).

### Dispose

```csharp
public void Dispose()
```

Closes the underlying `NET.IP` session if owned by this facade.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_session` | `ServiceSession` | Underlying `NET.IP` service session. |
| `_ownsSession` | `bool` | True when disposing this facade also disposes [`BasaltNet._session`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltNet). |

### Constructor

```csharp
private BasaltNet(ServiceSession session, bool ownsSession)
```

Initializes a new `BasaltNet` facade around `session`.

| Parameter | Description |
| --- | --- |
| `session` | Connected `NET.IP` session. |
| `ownsSession` | True to dispose `session` on teardown. |

### StageHostAndPath

```csharp
private bool StageHostAndPath(
    string hostname,
    string path,
    out int hostBytes,
    out int pathBytes
)
```

Stages a UTF-8 hostname at `RingPathOffset` and HTTP path at `UrlPathRingOffset`.

| Parameter | Description |
| --- | --- |
| `hostname` | UTF-8 hostname. |
| `path` | UTF-8 HTTP path. |
| `hostBytes` | Receives the encoded hostname byte length. |
| `pathBytes` | Receives the encoded path byte length. |

**Returns** True when both strings fit within ring bounds.
