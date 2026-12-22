[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.EventPort`

**Declared access** `public`

Safe Ring-3 O(1) Event Port multiplexer built over a Channel endpoint, ring VMO, and frozen Call 9.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Handle` | `ulong` | `get` | Gets the consumer-side Channel endpoint handle bound to this Event Port, or 0 when disposed. |
| `Capacity` | `uint` | `get` | Gets the power-of-two packet slot capacity of this Event Port ring. |

| Field | Type | Description |
| --- | --- | --- |
| `DefaultCapacityPow2` | `uint` | Default packet capacity of an Event Port ring VMO. |

[Create](#create) / [CreateAt](#createat) / [Bind](#bind) / [Unbind](#unbind) / [UnbindAll](#unbindall) / [PostWake](#postwake) / [TryPop](#trypop) / [Drain](#drain) / [Wait](#wait) / [Dispose](#dispose)

### Create

```csharp
public static BasaltStatus Create(out EventPort port, uint capacityPow2)
```

Creates an Event Port using an automatically allocated virtual address from [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator).

| Parameter | Description |
| --- | --- |
| `port` | Receives the created [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort) on success, or null. |
| `capacityPow2` | Power-of-two ring packet capacity in \[4, 65536\]. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### CreateAt

```csharp
public static BasaltStatus CreateAt(
    ulong virtualAddress,
    out EventPort port,
    uint capacityPow2
)
```

Creates an Event Port mapping its ring VMO at an explicit 4 KB-aligned virtual address.

| Parameter | Description |
| --- | --- |
| `virtualAddress` | Caller-owned 4 KB-aligned virtual base address. |
| `port` | Receives the created [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort) on success, or null. |
| `capacityPow2` | Power-of-two ring packet capacity in \[4, 65536\]. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### Bind

```csharp
public BasaltStatus Bind(ulong handle, ulong userKey, PortEvents events)
```

Binds or updates `handle` on this Event Port with caller correlation key `userKey`.

| Parameter | Description |
| --- | --- |
| `handle` | Channel, IrqEvent, or Thread capability handle with Read rights. |
| `userKey` | Caller-supplied 64-bit correlation key echoed in delivered packets. |
| `events` | Subscribed [`PortEvents`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-PortEvents) mask, or [`PortEvents.None`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-PortEvents) for defaults. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### Unbind

```csharp
public BasaltStatus Unbind(ulong handle)
```

Unbinds a previously bound capability handle from this Event Port.

| Parameter | Description |
| --- | --- |
| `handle` | Bound Channel, IrqEvent, or Thread handle. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### UnbindAll

```csharp
public BasaltStatus UnbindAll()
```

Unbinds every watched handle currently attached to this Event Port.

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### PostWake

```csharp
public BasaltStatus PostWake()
```

Signals this Event Port's peer endpoint to wake a blocked waiter immediately.

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### TryPop

```csharp
public bool TryPop(out EventPortPacket packet)
```

Attempts to pop one notification packet without blocking, advancing ReadSeq before returning.

| Parameter | Description |
| --- | --- |
| `packet` | Receives the dequeued [`EventPortPacket`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-EventPortPacket) when returning true. |

**Returns** True when a packet was dequeued, or false when the ring is empty.

### Drain

```csharp
public int Drain(Span<EventPortPacket> destination, out bool overflowed)
```

Drains up to `destination`.Length queued packets and consumes any ring overflow flag.

| Parameter | Description |
| --- | --- |
| `destination` | Output span receiving drained packets. |
| `overflowed` | Receives true if Ring 0 recorded dropped packets since the prior drain. |

**Returns** Exact number of packets written into `destination`.

### Wait

```csharp
public BasaltStatus Wait(
    ulong timeoutTicks,
    Span<EventPortPacket> destination,
    out int count,
    out bool overflowed
)
```

Drains immediately ready packets or blocks ticklessly on this port endpoint until signaled or timed out.

| Parameter | Description |
| --- | --- |
| `timeoutTicks` | Relative TSC tick timeout, 0 to poll, or [`BasaltAbi.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltAbi) to wait indefinitely. |
| `destination` | Output span receiving drained packets. |
| `count` | Receives the number of packets placed into `destination`. |
| `overflowed` | Receives true when Ring 0 recorded dropped packets requiring a fallback scan. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### Dispose

```csharp
public void Dispose()
```

Unbinds all watched handles, closes both port endpoints, and unmaps/releases the ring VMO.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_portEp` | `ulong` | Consumer-side Channel endpoint handle waited on during [`EventPort.Wait`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort#wait). |
| `_wakePeerEp` | `ulong` | Peer-side Channel endpoint handle used exclusively by [`EventPort.PostWake`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort#postwake). |
| `_ringVmo` | `VmoBuffer` | Mapped shared Event Port ring VMO wrapper. |
| `_capacity` | `uint` | Power-of-two packet slot capacity. |
| `_ownsVa` | `bool` | True when disposing must return the ring VA range to [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |

### Constructor

```csharp
private EventPort(
    ulong portEp,
    ulong wakePeerEp,
    VmoBuffer ringVmo,
    uint capacity,
    bool ownsVa
)
```

Initializes an Event Port owning its channel pair and ring VMO.

| Parameter | Description |
| --- | --- |
| `portEp` | Consumer-side endpoint handle. |
| `wakePeerEp` | Peer endpoint handle for [`EventPort.PostWake`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort#postwake). |
| `ringVmo` | Mapped ring VMO buffer. |
| `capacity` | Power-of-two packet capacity. |
| `ownsVa` | True when the virtual address was allocated by [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |

### TryComputeRingBytes

```csharp
private static bool TryComputeRingBytes(uint capacityPow2, out ulong ringBytes)
```

Validates `capacityPow2` and returns the page-aligned ring VMO byte length.

| Parameter | Description |
| --- | --- |
| `capacityPow2` | Requested power-of-two packet capacity. |
| `ringBytes` | Receives the page-rounded byte length. |

**Returns** True when `capacityPow2` is valid.

### CreateCore

```csharp
private static BasaltStatus CreateCore(
    ulong virtualAddress,
    bool ownsVa,
    uint capacityPow2,
    ulong ringBytes,
    out EventPort port
)
```

Creates and maps the backing ring VMO and creates the Event Port channel pair.

| Parameter | Description |
| --- | --- |
| `virtualAddress` | Mapped destination virtual base address. |
| `ownsVa` | True when [`EventPort.Dispose`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort#dispose) must release `virtualAddress`. |
| `capacityPow2` | Validated power-of-two packet capacity. |
| `ringBytes` | Page-aligned ring byte size. |
| `port` | Receives the initialized [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort). |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.
