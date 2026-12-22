[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.NetDriverBridge`

**Declared access** `public`

Wraps Basalt's 128 KB shared SPSC L2 Ethernet packet-ring bridge (`DirOpAttachNetLink`) so Ring-3 NIC and Wi-Fi drivers exchange Ethernet II frames without raw ring indexing.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `NotifyHandle` | `ulong` | `get` | Gets the waitable notification channel endpoint handle suitable for [`BasaltServiceHost.AddWaitHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost#addwaithandle). |
| `IsAttached` | `bool` | `get` | Gets a value indicating whether the bridge is currently attached to `NET.EXE`. |

[TryAttach](#tryattach) / [AttachOrNull](#attachornull) / [TryPopTxFrame](#trypoptxframe) / [TryPushRxFrame](#trypushrxframe) / [TryPopTxFrame (2)](#trypoptxframe-2) / [TryPushRxFrame (2)](#trypushrxframe-2) / [Dispose](#dispose)

### TryAttach

```csharp
public static int TryAttach(
    ServiceSession directory,
    ulong mac48,
    ulong vendorDeviceId,
    out NetDriverBridge bridge,
    ulong ringVirtualBase
)
```

Allocates a 128 KB shared Ethernet ring and attaches it to `NET.EXE` via `DirOpAttachNetLink`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session (requires `pci.network` capability). |
| `mac48` | 48-bit station Ethernet MAC address packed little-endian. |
| `vendorDeviceId` | Packed `(deviceId << 16) \| vendorId` reported to `NET.EXE`. |
| `bridge` | Receives the attached [`NetDriverBridge`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-NetDriverBridge) on success, or null. |
| `ringVirtualBase` | Optional explicit virtual base (0 allocates automatically via [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator)). |

**Returns** Signed RPC status code (0 on success, `RpcErrExists` if another NIC is already bound).

### AttachOrNull

```csharp
public static NetDriverBridge AttachOrNull(
    ServiceSession directory,
    ulong mac48,
    ulong vendorDeviceId,
    ulong ringVirtualBase,
    out int status
)
```

Attaches a 128 KB shared Ethernet ring to `NET.EXE` via `DirOpAttachNetLink` and returns the bridge, or null on error.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `mac48` | 48-bit Ethernet MAC address. |
| `vendorDeviceId` | Packed vendor/device identifier. |
| `ringVirtualBase` | Optional explicit virtual base (0 allocates automatically). |
| `status` | Receives the signed RPC status code. |

**Returns** Attached [`NetDriverBridge`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-NetDriverBridge), or null on failure.

### TryPopTxFrame

```csharp
public bool TryPopTxFrame(Span<byte> destination, out int frameLength)
```

Pops one outbound Ethernet II frame queued by `NET.EXE` into `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable byte span (at least 1522 bytes recommended). |
| `frameLength` | Receives the Ethernet frame byte length. |

**Returns** True when an outbound frame was dequeued.

### TryPushRxFrame

```csharp
public bool TryPushRxFrame(ReadOnlySpan<byte> frame)
```

Submits one inbound Ethernet II frame into the RX ring and wakes `NET.EXE`.

| Parameter | Description |
| --- | --- |
| `frame` | Ethernet II frame bytes (`14..1522` bytes). |

**Returns** True when the frame was enqueued cleanly.

### TryPopTxFrame (2)

```csharp
public bool TryPopTxFrame(byte[] destination, out int frameLength)
```

Pops one outbound Ethernet II frame queued by `NET.EXE` into byte array `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target byte array (at least 1522 bytes recommended). |
| `frameLength` | Receives the Ethernet frame byte length. |

**Returns** True when an outbound frame was dequeued.

### TryPushRxFrame (2)

```csharp
public bool TryPushRxFrame(byte[] frame, int offset, int length)
```

Submits one inbound Ethernet II frame from byte array `frame` into the RX ring and wakes `NET.EXE`.

| Parameter | Description |
| --- | --- |
| `frame` | Source Ethernet frame byte array. |
| `offset` | Starting byte offset inside `frame`. |
| `length` | Frame byte length (`14..1522`). |

**Returns** True when the frame was enqueued cleanly.

### Dispose

```csharp
public void Dispose()
```

Detaches from `NET.EXE`, unmaps the 128 KB packet ring, and closes all handles.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_notifyEp` | `ulong` | Driver-side notification channel endpoint connected to `NET.EXE`. |
| `_chanVmo` | `ulong` | Backing 4 KB IPC channel VMO handle. |
| `_ringVmo` | `VmoBuffer` | Owned 128 KB `UsbNetRingMagic` packet-ring VMO wrapper. |
| `_ownsVa` | `bool` | True when disposing must release the mapped 128 KB virtual window to [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |

### Constructor

```csharp
private NetDriverBridge(
    ulong notifyEp,
    ulong chanVmo,
    VmoBuffer ringVmo,
    bool ownsVa
)
```

Initializes an attached external Ethernet driver bridge.

| Parameter | Description |
| --- | --- |
| `notifyEp` | Driver-side notification channel endpoint. |
| `chanVmo` | Backing 4 KB channel VMO. |
| `ringVmo` | Mapped 128 KB shared packet ring VMO. |
| `ownsVa` | True when the ring virtual window was allocated by [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |
