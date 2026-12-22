[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.DnsResolver`

**Declared access** `public`

Implements an RFC 1035 DNS stub resolver with UDP port 53 queries, TCP port 53 TC=1 truncation fallback, A/AAAA parsing, loop-guarded label decompression, and an 8-entry cache.

## Public members

### Reset

```csharp
public static void Reset()
```

Resets the DNS cache and transaction counter.

### Resolve

```csharp
public static int Resolve(
    ulong nameAddr,
    uint nameLen,
    bool wantAaaa,
    out ulong outRes0,
    out ulong outRes1,
    out ulong outFromCache
)
```

Resolves a UTF-8 hostname stored at &lt;paramref name="nameAddr"/&gt; into an IPv4 A record or IPv6 AAAA record.

| Parameter | Description |
| --- | --- |
| `nameAddr` | Mapped readable virtual address of the hostname bytes. |
| `nameLen` | Exact byte length of the hostname (1..253). |
| `wantAaaa` | True to query an IPv6 AAAA record (type 28), false for IPv4 A (type 1). |
| `outRes0` | Receives the resolved IPv4 address (low 32 bits) or IPv6 upper 64 bits. |
| `outRes1` | Receives 0 for IPv4 or IPv6 lower 64 bits. |
| `outFromCache` | Receives 1 when served from the local cache, or 0 after a wire query. |

**Returns** RpcOk on success, RpcErrDnsNotFound on NXDOMAIN/empty answer, or an explicit negative RPC error code.

### TryParseIpv4Literal

```csharp
public static bool TryParseIpv4Literal(ulong addr, uint len, out uint outIp)
```

Parses a dotted-quad ASCII IPv4 literal (e.g. "10.0.2.2") into a 32-bit host-order big-endian address.

| Parameter | Description |
| --- | --- |
| `addr` | Source ASCII buffer address. |
| `len` | Source ASCII byte length. |
| `outIp` | Receives the parsed 32-bit IPv4 address. |

**Returns** True when the input is an exact valid dotted-quad IPv4 literal.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `CacheSlots` | `int` | Maximum cached DNS lookup entries. |
| `_cacheHash` | `ulong[]` | Lowercased hostname FNV-1a hashes stored in the DNS cache. |
| `_cacheNext` | `int` | Next eviction index in the DNS cache. |
| `_cacheQtype` | `ushort[]` | Query type per cache slot (1=A, 28=AAAA). |
| `_cacheVal0` | `ulong[]` | Primary cached address word (IPv4 or IPv6 high 64 bits). |
| `_cacheVal1` | `ulong[]` | Secondary cached address word (0 for IPv4 or IPv6 low 64 bits). |
| `_cacheValid` | `uint[]` | Active flag per DNS cache slot. |
| `_nextQueryId` | `ushort` | Monotonic 16-bit DNS query transaction ID counter. |

[BuildDnsQuery](#builddnsquery) / [ComputeLowerHash](#computelowerhash) / [InsertCache](#insertcache) / [LookupCache](#lookupcache) / [ParseDnsResponse](#parsednsresponse) / [ResolveOverTcp53](#resolveovertcp53) / [SkipDnsName](#skipdnsname)

### BuildDnsQuery

```csharp
private static uint BuildDnsQuery(
    ulong dst,
    ushort qid,
    ulong nameAddr,
    uint nameLen,
    ushort qtype
)
```

Encodes a standard RFC 1035 DNS query message for &lt;paramref name="nameAddr"/&gt; into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Writable destination buffer (at least 512 bytes). |
| `qid` | 16-bit query transaction ID. |
| `nameAddr` | Source UTF-8 hostname address. |
| `nameLen` | Hostname byte length. |
| `qtype` | Query type (1=A, 28=AAAA). |

**Returns** Encoded DNS message byte length, or 0 on invalid hostname.

### ComputeLowerHash

```csharp
private static ulong ComputeLowerHash(ulong addr, uint len)
```

Computes a case-insensitive 64-bit FNV-1a hash of a DNS hostname for cache lookup.

| Parameter | Description |
| --- | --- |
| `addr` | Hostname buffer virtual address. |
| `len` | Hostname byte length. |

**Returns** 64-bit FNV-1a digest.

### InsertCache

```csharp
private static void InsertCache(ulong hash, ushort qtype, ulong res0, ulong res1)
```

Stores a resolved DNS answer into the 8-entry DNS cache.

| Parameter | Description |
| --- | --- |
| `hash` | Lowercased hostname FNV-1a hash. |
| `qtype` | Query type (1=A, 28=AAAA). |
| `res0` | Primary address word. |
| `res1` | Secondary address word. |

### LookupCache

```csharp
private static bool LookupCache(
    ulong hash,
    ushort qtype,
    out ulong outRes0,
    out ulong outRes1
)
```

Queries the 8-entry DNS cache for (&lt;paramref name="hash"/&gt;, &lt;paramref name="qtype"/&gt;).

| Parameter | Description |
| --- | --- |
| `hash` | Lowercased hostname FNV-1a hash. |
| `qtype` | Query type (1=A, 28=AAAA). |
| `outRes0` | Receives cached primary address word. |
| `outRes1` | Receives cached secondary address word. |

**Returns** True on cache hit.

### ParseDnsResponse

```csharp
private static int ParseDnsResponse(
    ulong pkt,
    uint pktLen,
    ushort wantType,
    out ulong outRes0,
    out ulong outRes1
)
```

Parses an RFC 1035 DNS response packet, skipping questions and extracting the first matching A or AAAA answer RR.

| Parameter | Description |
| --- | --- |
| `pkt` | Mapped DNS response packet address. |
| `pktLen` | Exact byte length of the DNS response packet. |
| `wantType` | Expected answer RR type (1=A, 28=AAAA). |
| `outRes0` | Receives IPv4 address or IPv6 upper 64 bits. |
| `outRes1` | Receives 0 or IPv6 lower 64 bits. |

**Returns** RpcOk, RpcErrDnsNotFound, or RpcErrIo.

### ResolveOverTcp53

```csharp
private static int ResolveOverTcp53(
    uint dnsIp,
    ulong queryBuf,
    uint queryLen,
    ushort qid,
    ushort qtype,
    ulong nameHash,
    out ulong outRes0,
    out ulong outRes1
)
```

Executes an RFC 1035 Section 4.2.2 TCP port 53 fallback query when a UDP DNS reply sets the TC truncation flag.

| Parameter | Description |
| --- | --- |
| `dnsIp` | DNS server IPv4 address. |
| `queryBuf` | Encoded DNS query payload buffer. |
| `queryLen` | DNS query payload length. |
| `qid` | Expected DNS query ID. |
| `qtype` | Expected answer RR type (1=A, 28=AAAA). |
| `nameHash` | Cache hash key. |
| `outRes0` | Receives resolved primary address word. |
| `outRes1` | Receives resolved secondary address word. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### SkipDnsName

```csharp
private static bool SkipDnsName(ulong pkt, uint pktLen, ref uint off)
```

Advances &lt;paramref name="off"/&gt; past a compressed or uncompressed RFC 1035 domain name while guarding against cyclic 0xC0 pointers.

| Parameter | Description |
| --- | --- |
| `pkt` | DNS packet base virtual address. |
| `pktLen` | Total DNS packet byte length. |
| `off` | In/out cursor offset inside &lt;paramref name="pkt"/&gt;. |

**Returns** True when the name terminated cleanly within bounds.
