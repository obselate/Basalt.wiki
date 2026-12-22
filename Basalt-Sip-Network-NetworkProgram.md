[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.NetworkProgram`

**Declared access** `public`

Ring-3 G# multi-NIC IPv4/IPv6/DHCP/DNS/TCP/TLS 1.3/HTTPS service SIP serving "NET.IP" over zero-copy session rings.

## Public members

### Main

```csharp
public static void Main(ulong ctrlEp, ulong reserved)
```

Primary SIP entry point receiving the Supervisor control endpoint in slot 0.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Bootstrap control channel endpoint connected to Supervisor IoServiceHost. |
| `reserved` | Unused secondary entry argument. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ClientPayloadBase` | `ulong` | Temporary mapping window (up to 4 MB) for zero-copy TCP and HTTPS payload VMOs transferred by clients. |
| `ClientRingBase` | `ulong` | Base virtual address for mapped per-client 4 KB session rings (4 KB stride). |
| `CtrlRingVaddr` | `ulong` | Virtual mapping base for the 4 KB Supervisor control session ring. |
| `MaxClients` | `int` | Maximum concurrent client sessions connected to NET.IP. |
| `MaxPayloadMapBytes` | `ulong` | Maximum single client payload VMO mapping size (4 MB). |
| `WaitArrayVaddr` | `ulong` | Virtual mapping base for the 4 KB WaitSetWait handle array VMO. |
| `_clientActive` | `uint[]` | Active flag per client session slot. |
| `_clientEp` | `ulong[]` | Client channel endpoint handles per slot. |
| `_clientRingVmo` | `ulong[]` | Client 4 KB session ring VMO grants per slot. |
| `_entropyReady` | `bool` | True when hardware entropy seeding from BasaltBootPlatformExt succeeded. |
| `_rootCaPub` | `byte[]` | Reusable 32-byte Root CA public key staging array for HTTPS requests. |
| `_tscHz` | `ulong` | Calibrated hardware cycle frequency in Hertz captured from the control ring header. |

[AcceptClientSession](#acceptclientsession) / [CloseAllClients](#closeallclients) / [CloseClientSlot](#closeclientslot) / [DrainIdleRxFrames](#drainidlerxframes) / [HandleHttpsGet](#handlehttpsget) / [HandleHttpsStreamOpen](#handlehttpsstreamopen) / [HandleHttpsStreamRead](#handlehttpsstreamread) / [HandleLoadCaBundle](#handleloadcabundle) / [HandleTcpAccept](#handletcpaccept) / [HandleTcpExchange](#handletcpexchange) / [HandleTcpOpen](#handletcpopen) / [HandleTcpRecv](#handletcprecv) / [HandleTcpSend](#handletcpsend) / [LoadRootCaPublicKey](#loadrootcapublickey) / [NormalizeMapBytes](#normalizemapbytes) / [ProcessClientRequests](#processclientrequests) / [SignalFailureAndCleanup](#signalfailureandcleanup)

### AcceptClientSession

```csharp
private static int AcceptClientSession(ulong ctrlEp)
```

Accepts a linearly transferred client session endpoint and 4 KB ring VMO grant from Supervisor.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control channel endpoint. |

**Returns** RpcOk on success, or an explicit error code.

### CloseAllClients

```csharp
private static void CloseAllClients()
```

Closes all active client session slots.

### CloseClientSlot

```csharp
private static void CloseClientSlot(int slot)
```

Closes one client session slot and unmaps its session ring VMO grant.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |

### DrainIdleRxFrames

```csharp
private static bool DrainIdleRxFrames()
```

Drains any unsolicited RX frames in a masked-poll burst of up to 64 frames and answers ARP, ICMPv4 Echo, and ICMPv6 ND/Echo requests.

**Returns** True when at least one RX frame was processed.

### HandleHttpsGet

```csharp
private static int HandleHttpsGet(
    ulong ep,
    ulong ring,
    uint fl,
    ulong a0,
    ulong a1,
    ulong a2,
    ulong a3,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Maps the caller output VMO (up to 4 MB), loads the trusted Ed25519 Root CA key, and runs &lt;see cref="HttpsClient.Get"/&gt;.

| Parameter | Description |
| --- | --- |
| `ep` | Client channel endpoint handle. |
| `ring` | Mapped 4 KB client session ring base address. |
| `fl` | Request flags bitmask. |
| `a0` | Target IPv4 address (or 0 to resolve hostname via DNS). |
| `a1` | Packed dstPort (low 16) and hostname length (bits 32..47). |
| `a2` | HTTP request path byte length. |
| `a3` | Output VMO byte size (0 defaults to 65536). |
| `outR0` | Receives response body byte length. |
| `outR1` | Receives response body 64-bit FNV-1a digest. |
| `outR2` | Receives packed HTTP status (low 32) and negotiated TLS cipher suite (high 32). |
| `outR3` | Receives packed RX packets (low 32) and TX packets (high 32). |

**Returns** RpcOk or an explicit negative RPC error code.

### HandleHttpsStreamOpen

```csharp
private static int HandleHttpsStreamOpen(
    int slot,
    ulong ring,
    uint fl,
    ulong a0,
    ulong a1,
    ulong a2,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Opens a streaming HTTPS GET request over TLS 1.3 owned by client &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |
| `ring` | Mapped 4 KB client session ring base address. |
| `fl` | Request flags bitmask. |
| `a0` | Optional pre-resolved IPv4 address. |
| `a1` | Packed dstPort (low 16) and hostname length (bits 32..47). |
| `a2` | HTTP request path byte length. |
| `outR0` | Receives active stream handle ID. |
| `outR1` | Receives Content-Length or UnknownContentLength. |
| `outR2` | Receives packed HTTP status (low 32) and negotiated TLS cipher (high 32). |
| `outR3` | Receives packed RX/TX packet counters. |

**Returns** RpcOk or an explicit negative RPC error code.

### HandleHttpsStreamRead

```csharp
private static int HandleHttpsStreamRead(
    int slot,
    ulong ep,
    ulong a0,
    ulong a1,
    ulong a2,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Reads the next decoded response body chunk from an open HTTPS stream into a caller-transferred chunk VMO.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |
| `ep` | Client channel endpoint handle. |
| `a0` | Active stream handle ID. |
| `a1` | Maximum bytes to read into the chunk VMO. |
| `a2` | Optional chunk VMO map byte size (0 defaults to normalized &lt;paramref name="a1"/&gt;). |
| `outR0` | Receives exact decoded bytes written. |
| `outR1` | Receives 1 on end-of-body EOF, 0 otherwise. |
| `outR2` | Receives 64-bit FNV-1a digest of the delivered chunk. |
| `outR3` | Receives packed RX/TX packet counters. |

**Returns** RpcOk or an explicit negative RPC error code.

### HandleLoadCaBundle

```csharp
private static int HandleLoadCaBundle(
    ulong ep,
    uint fl,
    ulong a0,
    ulong a1,
    out ulong outR0,
    out ulong outR1
)
```

Loads one or more concatenated DER X.509v3 Root CA certificates from a caller-transferred VMO into &lt;see cref="X509WebPkiVerifier"/&gt;.

| Parameter | Description |
| --- | --- |
| `ep` | Client channel endpoint handle. |
| `fl` | Request flags (bit 0 = replace existing Root CA store before loading). |
| `a0` | Exact byte length of the concatenated DER CA bundle. |
| `a1` | Optional VMO map byte size (0 defaults to normalized &lt;paramref name="a0"/&gt;). |
| `outR0` | Receives count of newly added Root CA certificates. |
| `outR1` | Receives total Root CA certificates loaded in the WebPKI trust store. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### HandleTcpAccept

```csharp
private static int HandleTcpAccept(
    int slot,
    ulong ring,
    ulong a0,
    ulong a1,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Accepts one inbound TCP connection on a listening socket owned by &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |
| `ring` | Mapped 4 KB client session ring base address. |
| `a0` | Listener socket slot handle (1..7). |
| `a1` | Wait timeout in milliseconds (0 defaults to 3000 ms). |
| `outR0` | Receives accepted child socket slot handle (1..7). |
| `outR1` | Receives packed peer IPv4 (low 32) and peer TCP port (bits 32..47). |
| `outR2` | Receives 1 when accepted connection used IPv6, 0 for IPv4. |
| `outR3` | Receives packed RX/TX packet counters. |

**Returns** RpcOk on accept, RpcErrInvalid on bad handle, or RpcErrIo on timeout.

### HandleTcpExchange

```csharp
private static int HandleTcpExchange(
    ulong ep,
    ulong a0,
    ulong a1,
    ulong a2,
    ulong a3,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Maps the caller payload VMO (4 KB..4 MB) and runs &lt;see cref="Ipv4Stack.TcpExchange"/&gt;.

| Parameter | Description |
| --- | --- |
| `ep` | Client channel endpoint handle. |
| `a0` | Destination IPv4 address. |
| `a1` | Packed dstPort (low 16) and localPort (bits 32..47). |
| `a2` | Request byte length. |
| `a3` | Optional payload VMO byte size (0 defaults to 4096). |
| `outR0` | Receives response byte length. |
| `outR1` | Receives response 64-bit FNV-1a digest. |
| `outR2` | Receives cumulative RX packet count. |
| `outR3` | Receives cumulative TX packet count. |

**Returns** RpcOk or an explicit negative RPC error code.

### HandleTcpOpen

```csharp
private static int HandleTcpOpen(
    int slot,
    ulong ring,
    uint fl,
    ulong a0,
    ulong a1,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Opens a persistent concurrent IPv4 or IPv6 client TCP socket for &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |
| `ring` | Mapped 4 KB client session ring base address. |
| `fl` | Request flags (`NetFlagUseIpv6` selects IPv6 from `Ipv6AddrRingOffset`). |
| `a0` | Destination IPv4 address when IPv4. |
| `a1` | Packed dstPort (low 16) and optional localPort (bits 32..47). |
| `outR0` | Receives allocated socket handle (1..7). |
| `outR1` | Unused (0). |
| `outR2` | Receives cumulative RX packet count. |
| `outR3` | Receives cumulative TX packet count. |

**Returns** RpcOk or RpcErrIo.

### HandleTcpRecv

```csharp
private static int HandleTcpRecv(
    int slot,
    ulong ep,
    ulong a0,
    ulong a1,
    ulong a2,
    ulong a3,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Receives available bytes from an open concurrent TCP socket into a caller-transferred VMO.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |
| `ep` | Client channel endpoint handle. |
| `a0` | Socket slot handle (1..7). |
| `a1` | Maximum bytes to receive. |
| `a2` | Receive timeout in milliseconds (0 defaults to 2000 ms). |
| `a3` | Optional VMO map size (0 defaults to normalized &lt;paramref name="a1"/&gt;). |
| `outR0` | Receives exact bytes read (0 on clean peer EOF). |
| `outR1` | Receives 64-bit FNV-1a digest of received bytes. |
| `outR2` | Receives cumulative RX packet count. |
| `outR3` | Receives cumulative TX packet count. |

**Returns** RpcOk or an explicit negative RPC error code.

### HandleTcpSend

```csharp
private static int HandleTcpSend(
    int slot,
    ulong ep,
    ulong a0,
    ulong a1,
    ulong a2,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Transmits bytes from a caller-transferred VMO over an open concurrent TCP socket.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |
| `ep` | Client channel endpoint handle. |
| `a0` | Socket slot handle (1..7). |
| `a1` | Exact byte length to send. |
| `a2` | Optional VMO map size (0 defaults to normalized &lt;paramref name="a1"/&gt;). |
| `outR0` | Receives bytes transmitted. |
| `outR1` | Unused (0). |
| `outR2` | Receives cumulative RX packet count. |
| `outR3` | Receives cumulative TX packet count. |

**Returns** RpcOk or an explicit negative RPC error code.

### LoadRootCaPublicKey

```csharp
private static void LoadRootCaPublicKey(ulong ring, uint fl)
```

Populates &lt;see cref="_rootCaPub"/&gt; strictly from the caller-pinned key at PinnedKeyRingOffset when `NetFlagPinnedRootKey` is set, otherwise zeroes it.

| Parameter | Description |
| --- | --- |
| `ring` | Client session ring base virtual address. |
| `fl` | Request flags bitmask. |

### NormalizeMapBytes

```csharp
private static ulong NormalizeMapBytes(ulong reqBytes, ulong defaultBytes)
```

Rounds and clamps a requested client payload VMO mapping size to a page multiple in \[4 KB, 4 MB\].

| Parameter | Description |
| --- | --- |
| `reqBytes` | Caller-specified byte size (0 uses &lt;paramref name="defaultBytes"/&gt;). |
| `defaultBytes` | Fallback size when &lt;paramref name="reqBytes"/&gt; is 0. |

**Returns** Clamped page-aligned byte length.

### ProcessClientRequests

```csharp
private static bool ProcessClientRequests(int slot)
```

Processes all queued NET.IP RPC requests for client &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |

**Returns** True when at least one request was processed.

### SignalFailureAndCleanup

```csharp
private static void SignalFailureAndCleanup(
    ulong ctrlEp,
    ulong ctrlRingVmo,
    ulong waitVmo,
    ulong code
)
```

Writes a diagnostic startup failure code to the control ring, signals Supervisor, and releases bootstrap VMOs.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control endpoint handle. |
| `ctrlRingVmo` | Supervisor control ring VMO grant. |
| `waitVmo` | Optional wait-array VMO handle. |
| `code` | Non-zero failure diagnostic code. |
