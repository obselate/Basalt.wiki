[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.IpStackState`

**Declared access** `public`

Maintains dynamic IPv4 and IPv6 link-local configuration, subnet routing, ARP and Neighbor Discovery caches, DHCPv4 client negotiation, and background ICMP/ND responders.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `DhcpAcquiredUtcSec` | `ulong` | UTC timestamp in seconds when the current DHCPv4 lease was acquired or renewed. |
| `DhcpConfigured` | `bool` | True once DHCPv4 completed a full DISCOVER/OFFER/REQUEST/ACK handshake. |
| `DhcpLeaseSeconds` | `uint` | Granted DHCPv4 lease duration in seconds (0 while using static defaults). |
| `DhcpRenewCount` | `uint` | Number of successful RFC 2131 DHCPv4 lease renewals completed since boot. |
| `DhcpServerIpv4` | `uint` | Active DHCPv4 server IPv4 address used for RFC 2131 T1 unicast renewal. |
| `DnsServerIpv4` | `uint` | Active IPv4 DNS resolver address in host big-endian order (defaults to 10.0.2.3). |
| `GatewayIpv4` | `uint` | Active IPv4 default gateway address in host big-endian order (defaults to 10.0.2.2). |
| `GlobalIpv6Hi` | `ulong` | Upper 64 bits of the SLAAC global unicast IPv6 /64 prefix learned from Router Advertisements. |
| `GlobalIpv6Lo` | `ulong` | Lower 64 bits of the SLAAC global unicast IPv6 address (EUI-64 interface identifier). |
| `GlobalIpv6Valid` | `bool` | True once ICMPv6 SLAAC configured a valid global unicast IPv6 prefix. |
| `Ipv6DnsHi` | `ulong` | Upper 64 bits of the recursive IPv6 DNS server learned from RDNSS (RFC 8106). |
| `Ipv6DnsLo` | `ulong` | Lower 64 bits of the recursive IPv6 DNS server learned from RDNSS (RFC 8106). |
| `Ipv6RouterHi` | `ulong` | Upper 64 bits of the default IPv6 router link-local address learned from Router Advertisements. |
| `Ipv6RouterLo` | `ulong` | Lower 64 bits of the default IPv6 router link-local address. |
| `Ipv6RouterMac` | `ulong` | 48-bit Ethernet MAC address of the default IPv6 router. |
| `LocalIpv4` | `uint` | Active local IPv4 address in host big-endian order (defaults to 10.0.2.15 until DHCPv4 updates it). |
| `LocalIpv6Hi` | `ulong` | Upper 64 bits of the local IPv6 link-local address (fe80::). |
| `LocalIpv6Lo` | `ulong` | Lower 64 bits of the local IPv6 EUI-64 interface identifier derived from the NIC MAC address. |
| `SubnetMask` | `uint` | Active IPv4 subnet mask in host big-endian order (defaults to 255.255.255.0). |

[AllocEphemeralPort](#allocephemeralport) / [ComputeChecksum16](#computechecksum16) / [ComputeIpv4TransportChecksum](#computeipv4transportchecksum) / [ComputeIpv6TransportChecksum](#computeipv6transportchecksum) / [ConfigureIpv6Slaac](#configureipv6slaac) / [DhcpConfigure](#dhcpconfigure) / [DhcpRenew](#dhcprenew) / [DhcpRenewIfDue](#dhcprenewifdue) / [HandleBackgroundFrame](#handlebackgroundframe) / [IsLinkLocalIpv6](#islinklocalipv6) / [IsLocalIpv6](#islocalipv6) / [NextHopIpv4](#nexthopipv4) / [PingIpv6](#pingipv6) / [ProcessRouterAdvertisement](#processrouteradvertisement) / [ReadBe16](#readbe16) / [ReadBe32](#readbe32) / [ReadBe64](#readbe64) / [ReadMac48](#readmac48) / [Reset](#reset) / [ResolveArp](#resolvearp) / [ResolveIpv6Neighbor](#resolveipv6neighbor) / [ResolveIpv6NextHop](#resolveipv6nexthop) / [SelectSourceIpv6](#selectsourceipv6) / [WriteBe16](#writebe16) / [WriteBe32](#writebe32) / [WriteBe64](#writebe64) / [WriteEthIpv4Header](#writeethipv4header) / [WriteEthIpv4HeaderWithSrc](#writeethipv4headerwithsrc) / [WriteEthIpv6Header](#writeethipv6header) / [WriteMac48](#writemac48)

### AllocEphemeralPort

```csharp
public static ushort AllocEphemeralPort()
```

Allocates the next ephemeral client port in the range 49152..65534.

**Returns** 16-bit local UDP or TCP port number.

### ComputeChecksum16

```csharp
public static ushort ComputeChecksum16(ulong addr, uint len)
```

Computes an RFC 1071 16-bit ones-complement checksum over &lt;paramref name="len"/&gt; bytes at &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Starting virtual address. |
| `len` | Byte length to sum. |

**Returns** 16-bit internet checksum in host byte order.

### ComputeIpv4TransportChecksum

```csharp
public static ushort ComputeIpv4TransportChecksum(
    uint srcIp,
    uint dstIp,
    uint proto,
    ulong segAddr,
    uint segLen
)
```

Computes an IPv4 pseudo-header plus transport-segment 16-bit checksum for UDP or TCP.

| Parameter | Description |
| --- | --- |
| `srcIp` | Source IPv4 address. |
| `dstIp` | Destination IPv4 address. |
| `proto` | IPv4 protocol number (6=TCP, 17=UDP). |
| `segAddr` | Virtual address of the TCP or UDP header + payload. |
| `segLen` | Total byte length of the TCP or UDP segment. |

**Returns** 16-bit internet checksum in host byte order.

### ComputeIpv6TransportChecksum

```csharp
public static ushort ComputeIpv6TransportChecksum(
    ulong srcHi,
    ulong srcLo,
    ulong dstHi,
    ulong dstLo,
    uint nextHdr,
    ulong segAddr,
    uint segLen
)
```

Computes an IPv6 pseudo-header plus upper-layer 16-bit checksum for ICMPv6, UDP, or TCP.

| Parameter | Description |
| --- | --- |
| `srcHi` | Upper 64 bits of source IPv6 address. |
| `srcLo` | Lower 64 bits of source IPv6 address. |
| `dstHi` | Upper 64 bits of destination IPv6 address. |
| `dstLo` | Lower 64 bits of destination IPv6 address. |
| `nextHdr` | Upper-layer protocol number (58=ICMPv6). |
| `segAddr` | Virtual address of the upper-layer packet. |
| `segLen` | Total byte length of the upper-layer packet. |

**Returns** 16-bit internet checksum in host byte order.

### ConfigureIpv6Slaac

```csharp
public static bool ConfigureIpv6Slaac()
```

Transmits ICMPv6 Router Solicitations (Type 133) to `ff02::2` and awaits a Router Advertisement (Type 134) to configure SLAAC global IPv6 prefix, default router, and RDNSS.

**Returns** True when a valid /64 global unicast prefix was configured.

### DhcpConfigure

```csharp
public static bool DhcpConfigure(out uint outLeaseSeconds)
```

Executes a complete RFC 2131 DHCPv4 DISCOVER, OFFER, REQUEST, and ACK lease exchange and updates local IPv4 routing state.

| Parameter | Description |
| --- | --- |
| `outLeaseSeconds` | Receives the granted lease duration in seconds. |

**Returns** True when DHCPv4 configured local IPv4, subnet mask, gateway, and DNS server.

### DhcpRenew

```csharp
public static bool DhcpRenew(bool force, out uint outLeaseSeconds)
```

Executes an RFC 2131 DHCPv4 T1 unicast or T2 broadcast lease renewal and updates local IPv4 lease timestamps.

| Parameter | Description |
| --- | --- |
| `force` | True to force immediate renewal regardless of elapsed T1 timer. |
| `outLeaseSeconds` | Receives the renewed lease duration in seconds. |

**Returns** True when the DHCPv4 server confirmed renewal with a DHCPACK.

### DhcpRenewIfDue

```csharp
public static void DhcpRenewIfDue()
```

Checks whether the active DHCPv4 lease has reached its T1 renewal threshold and triggers a non-blocking renewal attempt when due.

### HandleBackgroundFrame

```csharp
public static bool HandleBackgroundFrame(ulong ethPtr, uint ethLen)
```

Processes background ARP requests, ICMPv4 Echo requests, and ICMPv6 Neighbor Solicitations/Echo requests on any received frame.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Mapped virtual address of received Ethernet II frame. |
| `ethLen` | Exact byte length of received Ethernet II frame. |

**Returns** True when the frame was consumed by a background link or ICMP responder.

### IsLinkLocalIpv6

```csharp
public static bool IsLinkLocalIpv6(ulong hi)
```

Returns true when &lt;paramref name="hi"/&gt; belongs to the IPv6 link-local prefix `fe80::/10`.

| Parameter | Description |
| --- | --- |
| `hi` | Upper 64 bits of an IPv6 address. |

**Returns** True when link-local.

### IsLocalIpv6

```csharp
public static bool IsLocalIpv6(ulong hi, ulong lo)
```

Returns true when (&lt;paramref name="hi"/&gt;, &lt;paramref name="lo"/&gt;) matches either the local link-local or SLAAC global unicast IPv6 address.

| Parameter | Description |
| --- | --- |
| `hi` | Upper 64 bits of the IPv6 address. |
| `lo` | Lower 64 bits of the IPv6 address. |

**Returns** True when addressed to this host.

### NextHopIpv4

```csharp
public static uint NextHopIpv4(uint dstIp)
```

Computes the IPv4 next-hop address for &lt;paramref name="dstIp"/&gt; using &lt;see cref="LocalIpv4"/&gt;, &lt;see cref="SubnetMask"/&gt;, and &lt;see cref="GatewayIpv4"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstIp` | Target IPv4 address. |

**Returns** &lt;paramref name="dstIp"/&gt; when on-link, or &lt;see cref="GatewayIpv4"/&gt; when off-subnet.

### PingIpv6

```csharp
public static bool PingIpv6(
    ulong dstHi,
    ulong dstLo,
    ushort seq,
    out ulong outRxSeq,
    out ulong outPeerMac
)
```

Sends one ICMPv6 Echo Request to (&lt;paramref name="dstHi"/&gt;, &lt;paramref name="dstLo"/&gt;) and awaits the matching Echo Reply.

| Parameter | Description |
| --- | --- |
| `dstHi` | Upper 64 bits of destination IPv6 address. |
| `dstLo` | Lower 64 bits of destination IPv6 address. |
| `seq` | 16-bit ICMPv6 Echo sequence number. |
| `outRxSeq` | Receives the echoed sequence number. |
| `outPeerMac` | Receives the resolved peer 48-bit MAC address. |

**Returns** True when a matching ICMPv6 Echo Reply arrived.

### ProcessRouterAdvertisement

```csharp
public static bool ProcessRouterAdvertisement(ulong ethPtr, uint ethLen)
```

Parses an incoming ICMPv6 Router Advertisement (Type 134), updating global SLAAC prefix, default router link-layer address, and RDNSS server.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Mapped virtual address of received Ethernet frame. |
| `ethLen` | Exact byte length of received Ethernet frame. |

**Returns** True when the frame was a valid ICMPv6 Router Advertisement.

### ReadBe16

```csharp
public static ushort ReadBe16(ulong addr)
```

Reads a 16-bit big-endian integer from &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Source virtual address. |

**Returns** Host-order 16-bit value.

### ReadBe32

```csharp
public static uint ReadBe32(ulong addr)
```

Reads a 32-bit big-endian integer from &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Source virtual address. |

**Returns** Host-order 32-bit value.

### ReadBe64

```csharp
public static ulong ReadBe64(ulong addr)
```

Reads a 64-bit big-endian integer from &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Source virtual address. |

**Returns** Host-order 64-bit value.

### ReadMac48

```csharp
public static ulong ReadMac48(ulong addr)
```

Reads 6 consecutive network-order MAC bytes into a little-endian packed 48-bit integer.

| Parameter | Description |
| --- | --- |
| `addr` | Source virtual address. |

**Returns** Packed 48-bit MAC address.

### Reset

```csharp
public static void Reset()
```

Resets dynamic IPv4/IPv6 state, derives the EUI-64 IPv6 link-local address from &lt;see cref="NetLinkManager.Mac48"/&gt;, and clears ARP/ND caches.

### ResolveArp

```csharp
public static bool ResolveArp(uint dstIp, out ulong outMac48)
```

Resolves the 48-bit MAC address for the IPv4 next-hop of &lt;paramref name="dstIp"/&gt; via cache or ARP Request/Reply.

| Parameter | Description |
| --- | --- |
| `dstIp` | Target destination IPv4 address. |
| `outMac48` | Receives the resolved next-hop 48-bit MAC address. |

**Returns** True when the next-hop MAC address was resolved.

### ResolveIpv6Neighbor

```csharp
public static bool ResolveIpv6Neighbor(
    ulong dstHi,
    ulong dstLo,
    out ulong outMac48
)
```

Resolves the 48-bit Ethernet MAC address for link-local IPv6 peer (&lt;paramref name="dstHi"/&gt;, &lt;paramref name="dstLo"/&gt;) via RFC 4861 Neighbor Discovery.

| Parameter | Description |
| --- | --- |
| `dstHi` | Upper 64 bits of target IPv6 address. |
| `dstLo` | Lower 64 bits of target IPv6 address. |
| `outMac48` | Receives the resolved 48-bit Ethernet MAC address. |

**Returns** True when Neighbor Discovery succeeded.

### ResolveIpv6NextHop

```csharp
public static bool ResolveIpv6NextHop(
    ulong dstHi,
    ulong dstLo,
    out ulong outMac48
)
```

Resolves the 48-bit Ethernet next-hop MAC for an IPv6 destination, routing off-link global addresses via the SLAAC default router.

| Parameter | Description |
| --- | --- |
| `dstHi` | Upper 64 bits of destination IPv6 address. |
| `dstLo` | Lower 64 bits of destination IPv6 address. |
| `outMac48` | Receives the resolved next-hop 48-bit MAC address. |

**Returns** True when a next-hop MAC was resolved.

### SelectSourceIpv6

```csharp
public static void SelectSourceIpv6(
    ulong dstHi,
    out ulong outSrcHi,
    out ulong outSrcLo
)
```

Selects the RFC 6724 source IPv6 address for reaching &lt;paramref name="dstHi"/&gt; (global unicast when configured and destination is non-link-local).

| Parameter | Description |
| --- | --- |
| `dstHi` | Upper 64 bits of the target IPv6 destination address. |
| `outSrcHi` | Receives the selected source upper 64 bits. |
| `outSrcLo` | Receives the selected source lower 64 bits. |

### WriteBe16

```csharp
public static void WriteBe16(ulong addr, ushort val)
```

Writes a 16-bit big-endian integer at &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Destination virtual address. |
| `val` | Host-order 16-bit value. |

### WriteBe32

```csharp
public static void WriteBe32(ulong addr, uint val)
```

Writes a 32-bit big-endian integer at &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Destination virtual address. |
| `val` | Host-order 32-bit value. |

### WriteBe64

```csharp
public static void WriteBe64(ulong addr, ulong val)
```

Writes a 64-bit big-endian integer at &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Destination virtual address. |
| `val` | Host-order 64-bit value. |

### WriteEthIpv4Header

```csharp
public static void WriteEthIpv4Header(
    ulong buf,
    ulong dstMac,
    uint dstIp,
    byte proto,
    uint payloadLen
)
```

Writes a 14-byte Ethernet II header followed by a 20-byte IPv4 header using &lt;see cref="LocalIpv4"/&gt; and a valid header checksum.

| Parameter | Description |
| --- | --- |
| `buf` | Base virtual address of the frame buffer. |
| `dstMac` | Destination 48-bit MAC address. |
| `dstIp` | Destination IPv4 address. |
| `proto` | IPv4 protocol number (1=ICMP, 6=TCP, 17=UDP). |
| `payloadLen` | Transport payload byte length following the 20-byte IPv4 header. |

### WriteEthIpv4HeaderWithSrc

```csharp
public static void WriteEthIpv4HeaderWithSrc(
    ulong buf,
    ulong dstMac,
    uint srcIp,
    uint dstIp,
    byte proto,
    uint payloadLen
)
```

Writes a 14-byte Ethernet II header followed by a 20-byte IPv4 header with an explicit source IPv4 address.

| Parameter | Description |
| --- | --- |
| `buf` | Base virtual address of the frame buffer. |
| `dstMac` | Destination 48-bit MAC address. |
| `srcIp` | Source IPv4 address (0.0.0.0 for DHCPv4). |
| `dstIp` | Destination IPv4 address. |
| `proto` | IPv4 protocol number. |
| `payloadLen` | Transport payload byte length. |

### WriteEthIpv6Header

```csharp
public static void WriteEthIpv6Header(
    ulong buf,
    ulong dstMac,
    ulong srcHi,
    ulong srcLo,
    ulong dstHi,
    ulong dstLo,
    byte nextHdr,
    uint payloadLen,
    byte hopLimit
)
```

Writes a 14-byte Ethernet II header followed by a 40-byte IPv6 header.

| Parameter | Description |
| --- | --- |
| `buf` | Base virtual address of the frame buffer. |
| `dstMac` | Destination 48-bit MAC address. |
| `srcHi` | Upper 64 bits of source IPv6 address. |
| `srcLo` | Lower 64 bits of source IPv6 address. |
| `dstHi` | Upper 64 bits of destination IPv6 address. |
| `dstLo` | Lower 64 bits of destination IPv6 address. |
| `nextHdr` | IPv6 Next Header protocol number (58=ICMPv6). |
| `payloadLen` | Byte length of the upper-layer payload. |
| `hopLimit` | IPv6 Hop Limit (255 for Neighbor Discovery, 64 otherwise). |

### WriteMac48

```csharp
public static void WriteMac48(ulong addr, ulong mac48)
```

Writes a 48-bit little-endian packed MAC address as 6 consecutive network-order bytes.

| Parameter | Description |
| --- | --- |
| `addr` | Destination virtual address. |
| `mac48` | 48-bit MAC address with byte 0 in low 8 bits. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ArpCacheSize` | `int` | Maximum cached IPv4 ARP table entries. |
| `NdCacheSize` | `int` | Maximum cached IPv6 Neighbor Discovery table entries. |
| `_arpIp` | `uint[]` | Cached ARP IPv4 addresses. |
| `_arpMac` | `ulong[]` | Cached ARP 48-bit MAC addresses. |
| `_arpNextSlot` | `int` | Next eviction slot in the ARP cache. |
| `_dhcpXid` | `uint` | Monotonic DHCPv4 transaction identifier seed. |
| `_ipIdent` | `ushort` | Monotonic IPv4 packet identification counter. |
| `_ndHi` | `ulong[]` | Cached IPv6 ND upper 64-bit addresses. |
| `_ndLo` | `ulong[]` | Cached IPv6 ND lower 64-bit addresses. |
| `_ndMac` | `ulong[]` | Cached IPv6 ND 48-bit MAC addresses. |
| `_ndNextSlot` | `int` | Next eviction slot in the IPv6 ND cache. |
| `_nextEphemeralPort` | `ushort` | Monotonic ephemeral local port allocator. |

[ClearArpCache](#cleararpcache) / [DeriveEui64FromMac](#deriveeui64frommac) / [FoldU64Words](#foldu64words) / [InsertArpCache](#insertarpcache) / [InsertNdCache](#insertndcache) / [LookupArpCache](#lookuparpcache) / [LookupNdCache](#lookupndcache) / [SendArpReply](#sendarpreply) / [SendDhcpMessage](#senddhcpmessage) / [SendDhcpRenewRequest](#senddhcprenewrequest) / [TryParseDhcpReply](#tryparsedhcpreply)

### ClearArpCache

```csharp
private static void ClearArpCache()
```

Clears all entries in the IPv4 ARP cache.

### DeriveEui64FromMac

```csharp
private static ulong DeriveEui64FromMac(ulong mac48)
```

Derives an RFC 4291 modified EUI-64 interface identifier from a 48-bit MAC address.

| Parameter | Description |
| --- | --- |
| `mac48` | 48-bit Ethernet MAC packed little-endian. |

**Returns** Lower 64-bit IPv6 interface identifier in host big-endian order.

### FoldU64Words

```csharp
private static uint FoldU64Words(ulong v)
```

Sums the four 16-bit big-endian words inside a 64-bit integer for IPv6 pseudo-header checksumming.

| Parameter | Description |
| --- | --- |
| `v` | 64-bit integer. |

**Returns** Unfolded 32-bit partial sum.

### InsertArpCache

```csharp
private static void InsertArpCache(uint ip, ulong mac)
```

Inserts or updates an ARP cache entry mapping &lt;paramref name="ip"/&gt; to &lt;paramref name="mac"/&gt;.

| Parameter | Description |
| --- | --- |
| `ip` | Peer IPv4 address. |
| `mac` | Peer 48-bit Ethernet MAC address. |

### InsertNdCache

```csharp
private static void InsertNdCache(ulong hi, ulong lo, ulong mac)
```

Inserts or updates an IPv6 Neighbor Discovery cache entry.

| Parameter | Description |
| --- | --- |
| `hi` | Upper 64 bits of peer IPv6 address. |
| `lo` | Lower 64 bits of peer IPv6 address. |
| `mac` | Peer 48-bit Ethernet MAC address. |

### LookupArpCache

```csharp
private static ulong LookupArpCache(uint ip)
```

Looks up &lt;paramref name="ip"/&gt; in the ARP cache.

| Parameter | Description |
| --- | --- |
| `ip` | Target IPv4 address. |

**Returns** Cached 48-bit MAC address, or 0 on cache miss.

### LookupNdCache

```csharp
private static ulong LookupNdCache(ulong hi, ulong lo)
```

Looks up (&lt;paramref name="hi"/&gt;, &lt;paramref name="lo"/&gt;) in the IPv6 Neighbor Discovery cache.

| Parameter | Description |
| --- | --- |
| `hi` | Upper 64 bits of IPv6 address. |
| `lo` | Lower 64 bits of IPv6 address. |

**Returns** Cached 48-bit MAC address, or 0 on cache miss.

### SendArpReply

```csharp
private static void SendArpReply(ulong dstMac, uint dstIp)
```

Transmits a 42-byte Ethernet+ARP Reply to a peer requesting &lt;see cref="LocalIpv4"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstMac` | Target peer 48-bit MAC address. |
| `dstIp` | Target peer IPv4 address. |

### SendDhcpMessage

```csharp
private static bool SendDhcpMessage(
    byte msgType,
    uint xid,
    uint reqIp,
    uint serverIp
)
```

Builds and transmits a broadcast DHCPv4 DISCOVER (msgType=1) or REQUEST (msgType=3) UDP frame on port 68-&gt;67.

| Parameter | Description |
| --- | --- |
| `msgType` | DHCP message type (1=DISCOVER, 3=REQUEST). |
| `xid` | 32-bit DHCP transaction ID. |
| `reqIp` | Requested IPv4 address for DHCPREQUEST (0 for DISCOVER). |
| `serverIp` | DHCP server identifier for DHCPREQUEST (0 for DISCOVER). |

**Returns** True when the DHCP frame transmitted cleanly.

### SendDhcpRenewRequest

```csharp
private static bool SendDhcpRenewRequest(uint xid, bool unicast)
```

Builds and transmits an RFC 2131 DHCPv4 RENEWING (unicast) or REBINDING (broadcast) DHCPREQUEST with `ciaddr` set to &lt;see cref="LocalIpv4"/&gt;.

| Parameter | Description |
| --- | --- |
| `xid` | 32-bit DHCP transaction ID. |
| `unicast` | True to transmit unicast to &lt;see cref="DhcpServerIpv4"/&gt;, false to broadcast to `255.255.255.255`. |

**Returns** True when the renewal frame transmitted cleanly.

### TryParseDhcpReply

```csharp
private static bool TryParseDhcpReply(
    ulong ethPtr,
    uint ethLen,
    uint expectedXid,
    out byte outMsgType,
    out uint outYiaddr,
    out uint outServerIp,
    out uint outMask,
    out uint outGw,
    out uint outDns,
    out uint outLease
)
```

Parses an incoming UDP port 68 DHCPv4 reply matching &lt;paramref name="expectedXid"/&gt;.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Received Ethernet frame pointer. |
| `ethLen` | Received Ethernet frame length. |
| `expectedXid` | Expected 32-bit DHCP transaction ID. |
| `outMsgType` | Receives DHCP option 53 message type (2=OFFER, 5=ACK). |
| `outYiaddr` | Receives offered or assigned IPv4 address. |
| `outServerIp` | Receives DHCP server identifier (option 54 or siaddr). |
| `outMask` | Receives subnet mask (option 1). |
| `outGw` | Receives router gateway (option 3). |
| `outDns` | Receives DNS server (option 6). |
| `outLease` | Receives lease duration in seconds (option 51). |

**Returns** True when a valid DHCPv4 reply matched &lt;paramref name="expectedXid"/&gt;.
