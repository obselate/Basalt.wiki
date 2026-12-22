[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.Ipv4Stack`

**Declared access** `public`

Ring-3 IPv4 ICMP, UDP, and TCP RPC facade delegating to &lt;see cref="NetLinkManager"/&gt;, &lt;see cref="IpStackState"/&gt;, and &lt;see cref="TcpConnection"/&gt;.

## Public members

### PingIpv4

```csharp
public static bool PingIpv4(
    uint targetIp,
    ushort seq,
    out ulong outRxSeq,
    out ulong outPeerMac
)
```

Sends one ICMP Echo Request to &lt;paramref name="targetIp"/&gt; and waits for the matching Echo Reply.

| Parameter | Description |
| --- | --- |
| `targetIp` | Destination IPv4 address. |
| `seq` | 16-bit ICMP sequence number. |
| `outRxSeq` | Receives the echoed sequence number from the ICMP Echo Reply. |
| `outPeerMac` | Receives the resolved next-hop 48-bit MAC address. |

**Returns** True when a valid ICMP Echo Reply matched &lt;paramref name="seq"/&gt;.

### Reset

```csharp
public static void Reset()
```

Resets IPv4/IPv6 routing state and DNS resolver caches.

### TcpExchange

```csharp
public static bool TcpExchange(
    uint dstIp,
    ushort localPort,
    ushort dstPort,
    ulong payloadVaddr,
    uint reqLen,
    uint maxRespBytes,
    out uint outRespLen,
    out ulong outRespFnv
)
```

Executes a reliable streaming TCP exchange (3-way handshake, SendAll, multi-segment/out-of-order receive up to maxRespBytes, and FIN-ACK teardown).

| Parameter | Description |
| --- | --- |
| `dstIp` | Destination IPv4 address. |
| `localPort` | Source TCP port. |
| `dstPort` | Destination TCP port. |
| `payloadVaddr` | Mapped client payload VMO (request at +0, response written at +2048). |
| `reqLen` | Request payload byte length (1..2048). |
| `maxRespBytes` | Maximum response bytes writable starting at payloadVaddr + 2048. |
| `outRespLen` | Receives total received response payload byte length. |
| `outRespFnv` | Receives the 64-bit FNV-1a digest of the received response payload. |

**Returns** True when the TCP handshake, data exchange, and FIN teardown completed cleanly.

### UdpExchange

```csharp
public static bool UdpExchange(
    uint dstIp,
    ushort localPort,
    ushort dstPort,
    uint reqLen,
    ulong req0,
    ulong req1,
    out uint outRespLen,
    out ulong outResp0,
    out ulong outResp1,
    out ushort outPeerPort
)
```

Sends one inline up-to-16-byte UDP datagram and awaits a UDP reply addressed to &lt;paramref name="localPort"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstIp` | Destination IPv4 address. |
| `localPort` | Source UDP port bound for the reply. |
| `dstPort` | Destination UDP port. |
| `reqLen` | Exact request payload byte length (1..16). |
| `req0` | First 8 request payload bytes packed little-endian. |
| `req1` | Second 8 request payload bytes packed little-endian. |
| `outRespLen` | Receives the reply payload byte length. |
| `outResp0` | Receives the first 8 reply payload bytes packed little-endian. |
| `outResp1` | Receives the next 8 reply payload bytes packed little-endian. |
| `outPeerPort` | Receives the responder source UDP port. |

**Returns** True when a valid UDP reply was received.
