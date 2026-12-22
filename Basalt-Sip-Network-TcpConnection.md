[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.TcpConnection`

**Declared access** `public`

Reliable concurrent multi-socket dual-stack IPv4 and IPv6 RFC 9293 TCP engine supporting up to 8 active client and listening sockets, 250 ms tickless RTO retransmission, per-socket 64 KB RX rings and 4-slot out-of-order reassembly, and clean FIN/RST teardown.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `IsConnected` | `bool` | True while internal slot 0 TCP connection is established and not locally closed. |
| `MaxSockets` | `int` | Maximum concurrent TCP sockets (slot 0 reserved for internal TLS/HTTPS callers, slots 1..7 for concurrent client and listener handles). |
| `PeerClosed` | `bool` | True once the remote peer on internal slot 0 sent FIN or RST and preceding bytes have been buffered. |
| `PeerReset` | `bool` | True if the remote peer on internal slot 0 aborted the connection with RST. |

[Accept](#accept) / [BufferedRxBytes](#bufferedrxbytes) / [BufferedRxBytesSlot](#bufferedrxbytesslot) / [Close](#close) / [CloseAllForClient](#closeallforclient) / [CloseSlot](#closeslot) / [Connect](#connect) / [ConnectIpv6](#connectipv6) / [DeliverIncomingTcp](#deliverincomingtcp) / [EnsureInitialized](#ensureinitialized) / [IsSlotEstablished](#isslotestablished) / [IsSlotOwnedBy](#isslotownedby) / [Listen](#listen) / [OpenClientIpv4](#openclientipv4) / [OpenClientIpv6](#openclientipv6) / [ReadAvailable](#readavailable) / [ReadAvailableSlot](#readavailableslot) / [ReadExact](#readexact) / [ReadExactSlot](#readexactslot) / [SendAll](#sendall) / [SendAllSlot](#sendallslot) / [Shutdown](#shutdown)

### Accept

```csharp
public static int Accept(
    int listenerSlot,
    ulong timeoutMs,
    out uint outPeerIp4,
    out ushort outPeerPort,
    out bool outIsIpv6,
    out ulong outPeerHi,
    out ulong outPeerLo
)
```

Waits up to &lt;paramref name="timeoutMs"/&gt; for an inbound TCP connection to complete its 3-way handshake on &lt;paramref name="listenerSlot"/&gt; and returns the accepted child socket handle.

| Parameter | Description |
| --- | --- |
| `listenerSlot` | Listening socket slot index (1..7). |
| `timeoutMs` | Maximum wait time in milliseconds. |
| `outPeerIp4` | Receives peer IPv4 address when IPv4. |
| `outPeerPort` | Receives peer TCP port. |
| `outIsIpv6` | Receives true when the accepted connection used IPv6. |
| `outPeerHi` | Receives peer IPv6 upper 64 bits when IPv6. |
| `outPeerLo` | Receives peer IPv6 lower 64 bits when IPv6. |

**Returns** Accepted child socket slot index (1..7), or -1 on timeout or invalid listener.

### BufferedRxBytes

```csharp
public static uint BufferedRxBytes()
```

Returns the number of unread in-order bytes currently buffered on internal slot 0.

**Returns** Buffered unread byte count.

### BufferedRxBytesSlot

```csharp
public static uint BufferedRxBytesSlot(int slot)
```

Returns the number of unread in-order bytes buffered in &lt;paramref name="slot"/&gt;'s RX stream ring.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |

**Returns** Buffered unread byte count.

### Close

```csharp
public static void Close()
```

Performs a clean TCP FIN-ACK teardown on internal slot 0.

### CloseAllForClient

```csharp
public static void CloseAllForClient(int ownerClient)
```

Closes all active user sockets owned by &lt;paramref name="ownerClient"/&gt; when that client disconnects.

| Parameter | Description |
| --- | --- |
| `ownerClient` | Disconnecting client session index. |

### CloseSlot

```csharp
public static void CloseSlot(int slot)
```

Performs a clean TCP FIN-ACK teardown and frees &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |

### Connect

```csharp
public static bool Connect(uint dstIp, ushort localPort, ushort dstPort)
```

Establishes an internal slot-0 IPv4 TCP connection to (&lt;paramref name="dstIp"/&gt;, &lt;paramref name="dstPort"/&gt;).

| Parameter | Description |
| --- | --- |
| `dstIp` | Destination IPv4 address. |
| `localPort` | Source TCP port. |
| `dstPort` | Destination TCP port. |

**Returns** True when the 3-way TCP handshake completed.

### ConnectIpv6

```csharp
public static bool ConnectIpv6(
    ulong dstHi,
    ulong dstLo,
    ushort localPort,
    ushort dstPort
)
```

Establishes an internal slot-0 IPv6 TCP connection to (&lt;paramref name="dstHi"/&gt;, &lt;paramref name="dstLo"/&gt;, &lt;paramref name="dstPort"/&gt;).

| Parameter | Description |
| --- | --- |
| `dstHi` | Upper 64 bits of destination IPv6 address. |
| `dstLo` | Lower 64 bits of destination IPv6 address. |
| `localPort` | Source TCP port. |
| `dstPort` | Destination TCP port. |

**Returns** True when the 3-way IPv6 TCP handshake completed.

### DeliverIncomingTcp

```csharp
public static bool DeliverIncomingTcp(ulong ethPtr, uint ethLen)
```

Global demultiplexer delivering any incoming IPv4 or IPv6 TCP Ethernet frame to the matching active socket or passive listener.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Mapped virtual address of received Ethernet II frame. |
| `ethLen` | Exact byte length of received Ethernet II frame. |

**Returns** True when the frame was a TCP segment matched and handled by an active socket or listener.

### EnsureInitialized

```csharp
public static bool EnsureInitialized()
```

Ensures the 640 KB multi-socket TCP working VMO is created and mapped.

**Returns** True when the working VMO is mapped and ready.

### IsSlotEstablished

```csharp
public static bool IsSlotEstablished(int slot)
```

Returns true when &lt;paramref name="slot"/&gt; is currently in the established data-transfer state.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index. |

**Returns** True when established.

### IsSlotOwnedBy

```csharp
public static bool IsSlotOwnedBy(int slot, int ownerClient)
```

Returns true when &lt;paramref name="slot"/&gt; is an active user socket owned by &lt;paramref name="ownerClient"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index. |
| `ownerClient` | Client session slot index. |

**Returns** True when owned and active.

### Listen

```csharp
public static int Listen(int ownerClient, ushort localPort)
```

Allocates a concurrent listening TCP socket bound to &lt;paramref name="localPort"/&gt; (accepting both IPv4 and IPv6 connections).

| Parameter | Description |
| --- | --- |
| `ownerClient` | Owning client session slot index. |
| `localPort` | Local TCP port to listen on (1..65535). |

**Returns** Allocated listener socket slot index (1..7), or -1 if unavailable.

### OpenClientIpv4

```csharp
public static int OpenClientIpv4(
    int ownerClient,
    uint dstIp,
    ushort localPort,
    ushort dstPort
)
```

Allocates a concurrent user socket slot (1..7) and establishes an outbound IPv4 TCP connection.

| Parameter | Description |
| --- | --- |
| `ownerClient` | Owning client session slot index. |
| `dstIp` | Destination IPv4 address. |
| `localPort` | Requested local TCP port (0 allocates an ephemeral port). |
| `dstPort` | Destination TCP port. |

**Returns** Allocated socket slot index (1..7), or -1 on error.

### OpenClientIpv6

```csharp
public static int OpenClientIpv6(
    int ownerClient,
    ulong dstHi,
    ulong dstLo,
    ushort localPort,
    ushort dstPort
)
```

Allocates a concurrent user socket slot (1..7) and establishes an outbound IPv6 TCP connection.

| Parameter | Description |
| --- | --- |
| `ownerClient` | Owning client session slot index. |
| `dstHi` | Upper 64 bits of destination IPv6 address. |
| `dstLo` | Lower 64 bits of destination IPv6 address. |
| `localPort` | Requested local TCP port (0 allocates an ephemeral port). |
| `dstPort` | Destination TCP port. |

**Returns** Allocated socket slot index (1..7), or -1 on error.

### ReadAvailable

```csharp
public static bool ReadAvailable(
    ulong dstAddr,
    uint maxLen,
    ulong timeoutMs,
    out uint outRead
)
```

Reads up to &lt;paramref name="maxLen"/&gt; bytes from internal slot 0 into &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Mapped writable destination address. |
| `maxLen` | Maximum byte count to read. |
| `timeoutMs` | Maximum wait time in milliseconds when no bytes are buffered. |
| `outRead` | Receives the exact number of bytes copied (0 on clean EOF). |

**Returns** True on data read or clean peer EOF, false on timeout or reset before any data.

### ReadAvailableSlot

```csharp
public static bool ReadAvailableSlot(
    int slot,
    ulong dstAddr,
    uint maxLen,
    ulong timeoutMs,
    out uint outRead
)
```

Reads up to &lt;paramref name="maxLen"/&gt; bytes from &lt;paramref name="slot"/&gt; into &lt;paramref name="dstAddr"/&gt;, waiting up to &lt;paramref name="timeoutMs"/&gt; if empty.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |
| `dstAddr` | Mapped writable destination address. |
| `maxLen` | Maximum byte count to read. |
| `timeoutMs` | Maximum wait budget in milliseconds. |
| `outRead` | Receives the exact number of bytes copied (0 on clean EOF). |

**Returns** True on data read or clean peer EOF, false on timeout or reset before data.

### ReadExact

```csharp
public static bool ReadExact(ulong dstAddr, uint exactLen, ulong timeoutMs)
```

Reads exactly &lt;paramref name="exactLen"/&gt; bytes from internal slot 0 before &lt;paramref name="timeoutMs"/&gt; elapses.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Mapped writable destination address. |
| `exactLen` | Required exact byte length. |
| `timeoutMs` | Maximum total wait budget in milliseconds. |

**Returns** True when all &lt;paramref name="exactLen"/&gt; bytes were received.

### ReadExactSlot

```csharp
public static bool ReadExactSlot(
    int slot,
    ulong dstAddr,
    uint exactLen,
    ulong timeoutMs
)
```

Reads exactly &lt;paramref name="exactLen"/&gt; bytes from &lt;paramref name="slot"/&gt; before &lt;paramref name="timeoutMs"/&gt; elapses.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |
| `dstAddr` | Mapped writable destination address. |
| `exactLen` | Required exact byte length. |
| `timeoutMs` | Maximum total wait budget in milliseconds. |

**Returns** True when all &lt;paramref name="exactLen"/&gt; bytes were received.

### SendAll

```csharp
public static bool SendAll(ulong srcAddr, uint byteLen)
```

Reliably transmits all &lt;paramref name="byteLen"/&gt; bytes over internal slot 0.

| Parameter | Description |
| --- | --- |
| `srcAddr` | Mapped readable source virtual address. |
| `byteLen` | Exact byte count to transmit. |

**Returns** True when every byte was acknowledged by the peer.

### SendAllSlot

```csharp
public static bool SendAllSlot(int slot, ulong srcAddr, uint byteLen)
```

Reliably transmits all &lt;paramref name="byteLen"/&gt; bytes on &lt;paramref name="slot"/&gt; with 250 ms RTO retransmission.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |
| `srcAddr` | Mapped readable source virtual address. |
| `byteLen` | Exact byte count to transmit. |

**Returns** True when every byte was acknowledged by the peer.

### Shutdown

```csharp
public static void Shutdown()
```

Unmaps and revokes the 640 KB multi-socket TCP working VMO during NET.EXE shutdown.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxSegPayloadIpv4` | `uint` | Maximum TCP payload bytes transmitted in a single IPv4 segment. |
| `MaxSegPayloadIpv6` | `uint` | Maximum TCP payload bytes transmitted in a single IPv6 segment. |
| `OffOooBase` | `ulong` | Base offset inside each socket slice for its 4-slot out-of-order reorder buffer (4 x 2 KB). |
| `OooSlotCount` | `int` | Number of out-of-order reorder slots per TCP socket. |
| `OooSlotStride` | `ulong` | Maximum payload bytes stored in one out-of-order reorder slot. |
| `RtoMs` | `ulong` | Retransmission timeout in milliseconds for unacknowledged SYN or data segments. |
| `RxRingMask` | `uint` | Index mask for each 64 KB circular RX stream buffer. |
| `RxRingSize` | `uint` | Size of each per-socket in-order circular RX stream buffer (64 KB, power of two). |
| `SlotStride` | `ulong` | Per-socket byte stride inside &lt;see cref="WorkVaddr"/&gt; (80 KB = 64 KB RX ring + 8 KB OOO + 8 KB reserve). |
| `StateAcceptedReady` | `uint` | Socket state indicating an inbound 3-way handshake completed and awaits caller acceptance. |
| `StateClosed` | `uint` | Socket state indicating an unused or closed slot. |
| `StateEstablished` | `uint` | Socket state indicating a full 3-way handshake completed and stream I/O is active. |
| `StateListen` | `uint` | Socket state indicating a passive listening socket accepting inbound SYN handshakes. |
| `StateSynReceived` | `uint` | Socket state indicating an inbound SYN was answered with SYN-ACK and final ACK is pending. |
| `StateSynSent` | `uint` | Socket state indicating an outbound SYN was transmitted and SYN-ACK is pending. |
| `WorkVaddr` | `ulong` | Virtual base address of the 640 KB multi-socket TCP RX ring and reorder VMO (8 slots x 80 KB). |
| `WorkVmoBytes` | `ulong` | Total byte size of the multi-socket TCP work VMO (640 KB). |
| `_dstIp4` | `uint[]` | Remote IPv4 address per socket. |
| `_dstIp6Hi` | `ulong[]` | Remote destination IPv6 upper 64 bits per socket. |
| `_dstIp6Lo` | `ulong[]` | Remote destination IPv6 lower 64 bits per socket. |
| `_dstMac` | `ulong[]` | Resolved 48-bit next-hop Ethernet MAC address per socket. |
| `_dstPort` | `ushort[]` | Remote TCP port per socket. |
| `_isIpv6` | `uint[]` | Non-zero when the socket carries IPv6 rather than IPv4. |
| `_isnSeed` | `uint` | Monotonic initial sequence number seed incremented per connection. |
| `_localPort` | `ushort[]` | Local TCP port per socket. |
| `_oooFin` | `uint[]` | Flattened FIN flags for all 8 x 4 out-of-order reorder slots. |
| `_oooLen` | `uint[]` | Flattened payload byte lengths for all 8 x 4 out-of-order reorder slots. |
| `_oooSeq` | `uint[]` | Flattened TCP sequence numbers for all 8 x 4 out-of-order reorder slots. |
| `_oooValid` | `uint[]` | Flattened valid flags for all 8 x 4 out-of-order reorder slots. |
| `_ownerClient` | `int[]` | Per-socket owning client session index (-1 for internal slot 0). |
| `_parentListener` | `int[]` | Parent listening socket index for inbound accepted child sockets (-1 if outbound or listener). |
| `_peerClosed` | `uint[]` | Non-zero once the remote peer sent FIN or RST on the socket. |
| `_peerReset` | `uint[]` | Non-zero if the remote peer aborted the socket with RST. |
| `_rcvNxt` | `uint[]` | Next expected inbound TCP sequence number per socket. |
| `_rxRead` | `uint[]` | RX circular stream read cursor per socket. |
| `_rxWrite` | `uint[]` | RX circular stream write cursor per socket. |
| `_sndNxt` | `uint[]` | Next outbound TCP sequence number per socket. |
| `_sndUna` | `uint[]` | Highest outbound sequence number acknowledged by the remote peer per socket. |
| `_srcIp6Hi` | `ulong[]` | Local source IPv6 upper 64 bits per socket. |
| `_srcIp6Lo` | `ulong[]` | Local source IPv6 lower 64 bits per socket. |
| `_state` | `uint[]` | Per-socket TCP state machine codes. |
| `_workVmo` | `ulong` | Backing 640 KB VMO handle for all 8 socket RX stream rings and out-of-order reorder buffers. |

[AllocUserSlot](#allocuserslot) / [CompleteOutboundHandshake](#completeoutboundhandshake) / [ConnectSlotIpv4](#connectslotipv4) / [ConnectSlotIpv6](#connectslotipv6) / [DrainOooSegmentsSlot](#drainooosegmentsslot) / [PopRxRingSlot](#poprxringslot) / [ProcessTcpSegmentSlot](#processtcpsegmentslot) / [PumpOneRx](#pumponerx) / [PushRxRingSlot](#pushrxringslot) / [ResetSlotState](#resetslotstate) / [SendSegmentSlot](#sendsegmentslot) / [SlotBaseAddr](#slotbaseaddr) / [StoreOooSegmentSlot](#storeooosegmentslot) / [SyncSlot0Flags](#syncslot0flags)

### AllocUserSlot

```csharp
private static int AllocUserSlot()
```

Allocates an unused user socket slot in the range 1..7.

**Returns** Free slot index 1..7, or -1 if all user slots are busy.

### CompleteOutboundHandshake

```csharp
private static bool CompleteOutboundHandshake(int slot)
```

Transmits SYN retries for &lt;paramref name="slot"/&gt; until SYN-ACK transitions the slot to &lt;see cref="StateEstablished"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Configured outbound socket slot (0..7). |

**Returns** True when the 3-way handshake succeeded.

### ConnectSlotIpv4

```csharp
private static bool ConnectSlotIpv4(
    int slot,
    int ownerClient,
    uint dstIp,
    ushort localPort,
    ushort dstPort
)
```

Executes an outbound IPv4 3-way TCP handshake on &lt;paramref name="slot"/&gt; with 250 ms SYN retransmission.

| Parameter | Description |
| --- | --- |
| `slot` | Target socket slot (0..7). |
| `ownerClient` | Owning client index (-1 for internal slot 0). |
| `dstIp` | Destination IPv4 address. |
| `localPort` | Source TCP port. |
| `dstPort` | Destination TCP port. |

**Returns** True when established.

### ConnectSlotIpv6

```csharp
private static bool ConnectSlotIpv6(
    int slot,
    int ownerClient,
    ulong dstHi,
    ulong dstLo,
    ushort localPort,
    ushort dstPort
)
```

Executes an outbound IPv6 3-way TCP handshake on &lt;paramref name="slot"/&gt; with 250 ms SYN retransmission.

| Parameter | Description |
| --- | --- |
| `slot` | Target socket slot (0..7). |
| `ownerClient` | Owning client index (-1 for internal slot 0). |
| `dstHi` | Upper 64 bits of destination IPv6 address. |
| `dstLo` | Lower 64 bits of destination IPv6 address. |
| `localPort` | Source TCP port. |
| `dstPort` | Destination TCP port. |

**Returns** True when established.

### DrainOooSegmentsSlot

```csharp
private static bool DrainOooSegmentsSlot(int slot)
```

Drains any buffered out-of-order segments on &lt;paramref name="slot"/&gt; contiguous with &lt;see cref="_rcvNxt"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |

**Returns** True when at least one out-of-order segment merged into the stream.

### PopRxRingSlot

```csharp
private static void PopRxRingSlot(int slot, ulong dstAddr, uint len)
```

Removes &lt;paramref name="len"/&gt; bytes from &lt;paramref name="slot"/&gt;'s 64 KB circular RX stream buffer into &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |
| `dstAddr` | Writable destination virtual address. |
| `len` | Byte count to pop. |

### ProcessTcpSegmentSlot

```csharp
private static void ProcessTcpSegmentSlot(
    int slot,
    uint rxSeq,
    uint rxAck,
    uint rxFlags,
    ulong dataPtr,
    uint dataLen
)
```

Applies one parsed TCP segment to &lt;paramref name="slot"/&gt; for ACK tracking, in-order stream assembly, out-of-order buffering, and peer FIN/RST handling.

| Parameter | Description |
| --- | --- |
| `slot` | Target socket slot (0..7). |
| `rxSeq` | Incoming TCP sequence number. |
| `rxAck` | Incoming TCP acknowledgement number. |
| `rxFlags` | Incoming TCP control flags. |
| `dataPtr` | Pointer to incoming TCP payload bytes. |
| `dataLen` | Incoming TCP payload byte length. |

### PumpOneRx

```csharp
private static bool PumpOneRx(ulong timeoutMs)
```

Waits for one Ethernet frame up to &lt;paramref name="timeoutMs"/&gt; and routes TCP frames through &lt;see cref="DeliverIncomingTcp"/&gt; or background ICMP/ARP/ND responders.

| Parameter | Description |
| --- | --- |
| `timeoutMs` | Maximum wait budget in milliseconds. |

**Returns** True when a frame was processed.

### PushRxRingSlot

```csharp
private static void PushRxRingSlot(int slot, ulong srcAddr, uint len)
```

Appends &lt;paramref name="len"/&gt; bytes into &lt;paramref name="slot"/&gt;'s 64 KB circular RX stream buffer.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |
| `srcAddr` | Source mapped virtual address. |
| `len` | Byte count to append. |

### ResetSlotState

```csharp
private static void ResetSlotState(int slot)
```

Resets all state, cursors, and out-of-order buffers for &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |

### SendSegmentSlot

```csharp
private static bool SendSegmentSlot(
    int slot,
    uint seq,
    uint ack,
    uint flags,
    ulong dataPtr,
    uint dataLen
)
```

Constructs and transmits one IPv4 or IPv6 TCP segment for &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |
| `seq` | TCP sequence number. |
| `ack` | TCP acknowledgement number. |
| `flags` | TCP control flags byte. |
| `dataPtr` | Optional payload virtual address, or 0. |
| `dataLen` | Payload byte length. |

**Returns** True when the frame transmitted cleanly.

### SlotBaseAddr

```csharp
private static ulong SlotBaseAddr(int slot)
```

Computes the virtual base address of &lt;paramref name="slot"/&gt;'s 80 KB RX ring and reorder slice.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |

**Returns** Mapped virtual address.

### StoreOooSegmentSlot

```csharp
private static void StoreOooSegmentSlot(
    int slot,
    uint seq,
    ulong dataPtr,
    uint dataLen,
    bool hasFin
)
```

Buffers an out-of-order TCP segment into one of &lt;paramref name="slot"/&gt;'s four reorder slots.

| Parameter | Description |
| --- | --- |
| `slot` | Socket slot index (0..7). |
| `seq` | Segment sequence number. |
| `dataPtr` | Payload virtual address. |
| `dataLen` | Payload byte length. |
| `hasFin` | True if the segment carries FIN. |

### SyncSlot0Flags

```csharp
private static void SyncSlot0Flags()
```

Synchronizes public slot-0 compatibility flags (&lt;see cref="IsConnected"/&gt;, &lt;see cref="PeerClosed"/&gt;, &lt;see cref="PeerReset"/&gt;).
