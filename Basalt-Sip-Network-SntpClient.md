[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.SntpClient`

**Declared access** `public`

Pure-G# RFC 4330 SNTPv4 client exchanging 48-byte UDP port 123 timestamps and anchoring &lt;see cref="UtcWallClock"/&gt;.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `NtpToUnixEpochDelta` | `ulong` | Seconds separating the NTP epoch (1900-01-01T00:00:00Z) from the Unix epoch (1970-01-01T00:00:00Z). |
| `SntpPort` | `ushort` | Standard SNTP/NTP UDP destination port (123). |

### SyncUtc

```csharp
public static int SyncUtc(
    uint serverIpv4,
    ulong tscHz,
    out ulong outUnixUtcSec,
    out ulong outStratum,
    out ulong outRttUs,
    out ulong outClockFlags
)
```

Executes an RFC 4330 SNTPv4 query against &lt;paramref name="serverIpv4"/&gt; (or GatewayIpv4 when 0) and updates &lt;see cref="UtcWallClock"/&gt;.

| Parameter | Description |
| --- | --- |
| `serverIpv4` | Target SNTP server IPv4 address in host byte order, or 0 to query GatewayIpv4. |
| `tscHz` | Calibrated hardware cycle frequency in Hertz for round-trip microsecond computation. |
| `outUnixUtcSec` | Receives the synchronized Unix UTC seconds on success. |
| `outStratum` | Receives the server stratum (1..15). |
| `outRttUs` | Receives the measured round-trip latency in microseconds. |
| `outClockFlags` | Receives the updated &lt;see cref="UtcWallClock.SourceFlags"/&gt; bitmask. |

**Returns** RpcOk on authenticated origin-timestamp match, or RpcErrIo on timeout or invalid reply.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxBackwardJumpSec` | `ulong` | Maximum backward clock correction allowed once anchored to a valid wall clock (30 days). |
| `MaxValidUnixSec` | `ulong` | Upper sanity ceiling for accepted SNTP Unix UTC timestamps (2050-01-01T00:00:00Z). |
| `MinValidUnixSec` | `ulong` | Lower sanity floor for accepted SNTP Unix UTC timestamps (2025-01-01T00:00:00Z). |
