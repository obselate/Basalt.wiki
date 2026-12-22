[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.NetCommandHandler`

**Declared access** `public`

Executes the Basalt Console `net` noun (`status`, `dhcp`, `dns`, `ping`, `fetch`) against the Ring-3 NET.IP service and BasaltFS v2.

## Public members

### Execute

```csharp
public static void Execute(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes the `net` noun (`status`, `dhcp`, `dns`, `ping`, `fetch`).

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor providing SUP.DIR, FS.ROOT, and path helpers. |
| `line` | Input ASCII command buffer. |
| `st` | Parsed command stage. |
| `result` | Reusable output table populated with structured key-value telemetry or error text. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `FetchMaxBytes` | `ulong` | Maximum single `net fetch` response body size in the interactive console (256 KB). |
| `FetchOutVaddr` | `ulong` | Temporary 256 KB output buffer mapping base for `net fetch` HTTPS downloads. |
| `NetRingVaddr` | `ulong` | Temporary 4 KB session ring mapping base for ephemeral NET.IP RPC sessions. |

[AddKvHex](#addkvhex) / [AddKvIpv4](#addkvipv4) / [AddKvLiteral](#addkvliteral) / [AddKvMac](#addkvmac) / [AddKvSlice](#addkvslice) / [AddKvU64](#addkvu64) / [DescribeNicKind](#describenickind) / [ExecuteDhcp](#executedhcp) / [ExecuteDns](#executedns) / [ExecuteFetch](#executefetch) / [ExecutePing](#executeping) / [ExecuteStatus](#executestatus) / [ExecuteTime](#executetime) / [ParseHttpsUrl](#parsehttpsurl) / [SaveFetchedVmoToFs](#savefetchedvmotofs)

### AddKvHex

```csharp
private static void AddKvHex(ConsoleTable tbl, string key, ulong val, int digits)
```

Appends a 0x-prefixed hex key-value pair row.

| Parameter | Description |
| --- | --- |
| `tbl` | Output table. |
| `key` | Key string. |
| `val` | Unsigned value. |
| `digits` | Hex width. |

### AddKvIpv4

```csharp
private static void AddKvIpv4(ConsoleTable tbl, string key, uint ip)
```

Appends a formatted dotted-quad IPv4 key-value row.

| Parameter | Description |
| --- | --- |
| `tbl` | Output table. |
| `key` | Key string. |
| `ip` | Big-endian host-order IPv4 address. |

### AddKvLiteral

```csharp
private static void AddKvLiteral(ConsoleTable tbl, string key, string val)
```

Appends a literal key-value pair row.

| Parameter | Description |
| --- | --- |
| `tbl` | Output table. |
| `key` | Key string. |
| `val` | Value string. |

### AddKvMac

```csharp
private static void AddKvMac(ConsoleTable tbl, string key, ulong mac48)
```

Appends a colon-formatted 48-bit MAC address key-value row.

| Parameter | Description |
| --- | --- |
| `tbl` | Output table. |
| `key` | Key string. |
| `mac48` | 48-bit MAC packed little-endian. |

### AddKvSlice

```csharp
private static void AddKvSlice(
    ConsoleTable tbl,
    string key,
    byte[] buf,
    int off,
    int len
)
```

Appends a byte-slice key-value pair row.

| Parameter | Description |
| --- | --- |
| `tbl` | Output table. |
| `key` | Key string. |
| `buf` | Value buffer. |
| `off` | Offset. |
| `len` | Length. |

### AddKvU64

```csharp
private static void AddKvU64(ConsoleTable tbl, string key, ulong val)
```

Appends a numeric uint64 key-value pair row.

| Parameter | Description |
| --- | --- |
| `tbl` | Output table. |
| `key` | Key string. |
| `val` | Unsigned integer value. |

### DescribeNicKind

```csharp
private static string DescribeNicKind(uint kind)
```

Maps an InputNetworkProtocol.NicKind\* value to a concise human-readable driver label.

| Parameter | Description |
| --- | --- |
| `kind` | NIC kind constant. |

**Returns** Driver label literal.

### ExecuteDhcp

```csharp
private static void ExecuteDhcp(
    ShellContext ctx,
    ulong netEp,
    ConsoleTable result
)
```

Executes `net dhcp` triggering a live DHCPv4 lease negotiation.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell IPC context. |
| `netEp` | Connected NET.IP client channel endpoint. |
| `result` | Output key-value table. |

### ExecuteDns

```csharp
private static void ExecuteDns(
    ShellContext ctx,
    ulong netEp,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `net dns <host>` resolving an IPv4 A record via NET.IP.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell IPC context. |
| `netEp` | Connected NET.IP client channel endpoint. |
| `line` | Input command buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value table. |

### ExecuteFetch

```csharp
private static void ExecuteFetch(
    CommandExecutor exec,
    ulong netEp,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `net fetch <https://host[:port]/path> [out:<path>]` over authenticated TLS 1.3 and optionally saves the body to BasaltFS v2.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `netEp` | Connected NET.IP client channel endpoint. |
| `line` | Input command buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value table. |

### ExecutePing

```csharp
private static void ExecutePing(
    ShellContext ctx,
    ulong netEp,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `net ping <host-or-ip>` resolving the target and performing an ICMPv4 Echo exchange.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell IPC context. |
| `netEp` | Connected NET.IP client channel endpoint. |
| `line` | Input command buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value table. |

### ExecuteStatus

```csharp
private static void ExecuteStatus(
    ShellContext ctx,
    ulong netEp,
    ConsoleTable result
)
```

Executes `net status` querying NIC driver identity, MAC, IPv4/mask/gateway/DNS, DHCP lease, and packet counters.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell IPC context. |
| `netEp` | Connected NET.IP client channel endpoint. |
| `result` | Output key-value table. |

### ExecuteTime

```csharp
private static void ExecuteTime(
    CommandExecutor exec,
    ulong netEp,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `net time [server-ip]` running an RFC 4330 SNTPv4 UDP port 123 sync and propagating the UTC anchor to FS.ROOT.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor providing IPC handles. |
| `netEp` | Connected NET.IP client channel endpoint. |
| `line` | Command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value table. |

### ParseHttpsUrl

```csharp
private static bool ParseHttpsUrl(
    byte[] buf,
    int off,
    int len,
    out int outHostOff,
    out int outHostLen,
    out ushort outPort,
    out int outPathOff,
    out int outPathLen
)
```

Parses an `https://host[:port][/path]` URL into host slice, port number, and path slice.

| Parameter | Description |
| --- | --- |
| `buf` | Source ASCII buffer. |
| `off` | URL starting offset. |
| `len` | URL byte length. |
| `outHostOff` | Receives host slice offset. |
| `outHostLen` | Receives host slice length. |
| `outPort` | Receives TCP port (defaults to 443). |
| `outPathOff` | Receives path slice offset. |
| `outPathLen` | Receives path slice length (0 if no path present). |

**Returns** True when the URL has a valid `https://` scheme and non-empty host.

### SaveFetchedVmoToFs

```csharp
private static bool SaveFetchedVmoToFs(
    CommandExecutor exec,
    byte[] line,
    int pathOff,
    int pathLen,
    ulong vmo,
    ulong bodyLen
)
```

Saves &lt;paramref name="bodyLen"/&gt; bytes from &lt;paramref name="vmo"/&gt; into a BasaltFS v2 file at &lt;paramref name="pathOff"/&gt;.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Source command line buffer. |
| `pathOff` | Destination path token offset. |
| `pathLen` | Destination path token byte length. |
| `vmo` | Root VMO containing the fetched HTTPS response body. |
| `bodyLen` | Exact response body byte length. |

**Returns** True when BasaltFS v2 committed the file cleanly.
