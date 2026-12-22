[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.ServiceRequest`

**Declared access** `public`

Decoded incoming client RPC request passed to [`IServiceRequestHandler.HandleRequest`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-IServiceRequestHandler#handlerequest).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ClientSlot` | `int` | Zero-based client session slot index. |
| `ClientEndpoint` | `ulong` | Client channel endpoint handle (used for linear handle send/receive). |
| `ClientRingAddress` | `ulong` | Mapped 4 KB virtual base address of the client session ring. |
| `OpCode` | `uint` | RPC operation code. |
| `Flags` | `uint` | Request flags bitmask. |
| `RequestId` | `ulong` | Monotonic client request correlation ID. |
| `Arg0` | `ulong` | First 64-bit request argument. |
| `Arg1` | `ulong` | Second 64-bit request argument. |
| `Arg2` | `ulong` | Third 64-bit request argument. |
| `Arg3` | `ulong` | Fourth 64-bit request argument. |
| `Name0` | `ulong` | First inline name word or ring path offset. |
| `Name1` | `ulong` | Second inline name word or ring path length. |
| `CallerCapabilities` | `PackageCapability` | Caller package capability mask stamped by Supervisor during `CtrlOpAcceptClient`. |
| `IsPrivilegedCaller` | `bool` | True when `CtrlOpAcceptClient` stamped bit 31 ([`SipServiceProtocol.CallerCapPrivileged`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol)). |

### Constructor

```csharp
public ServiceRequest(
    int clientSlot,
    ulong clientEndpoint,
    ulong clientRingAddress,
    uint opCode,
    uint flags,
    ulong requestId,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong name0,
    ulong name1
)
```

Initializes a decoded client service request without caller capability metadata.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Client session slot index. |
| `clientEndpoint` | Client endpoint handle. |
| `clientRingAddress` | Mapped client ring virtual base. |
| `opCode` | RPC opcode. |
| `flags` | Request flags. |
| `requestId` | Client correlation ID. |
| `arg0` | Argument 0. |
| `arg1` | Argument 1. |
| `arg2` | Argument 2. |
| `arg3` | Argument 3. |
| `name0` | Name word 0 or ring path offset. |
| `name1` | Name word 1 or ring path length. |

### Constructor (2)

```csharp
public ServiceRequest(
    int clientSlot,
    ulong clientEndpoint,
    ulong clientRingAddress,
    uint opCode,
    uint flags,
    ulong requestId,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong name0,
    ulong name1,
    PackageCapability callerCapabilities,
    bool isPrivilegedCaller
)
```

Initializes a decoded client service request carrying Supervisor-stamped caller capability metadata.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Client session slot index. |
| `clientEndpoint` | Client endpoint handle. |
| `clientRingAddress` | Mapped client ring virtual base. |
| `opCode` | RPC opcode. |
| `flags` | Request flags. |
| `requestId` | Client correlation ID. |
| `arg0` | Argument 0. |
| `arg1` | Argument 1. |
| `arg2` | Argument 2. |
| `arg3` | Argument 3. |
| `name0` | Name word 0 or ring path offset. |
| `name1` | Name word 1 or ring path length. |
| `callerCapabilities` | Granted caller package capability bits. |
| `isPrivilegedCaller` | True when invoked by a privileged Base OS or Supervisor caller. |

### IsValidRingPathRange

```csharp
public static bool IsValidRingPathRange(ulong offset, ulong length)
```

Validates that a ring-staged path slice (`offset`, `length`) lies strictly inside the 4 KB session ring without 64-bit wraparound.

| Parameter | Description |
| --- | --- |
| `offset` | Ring byte offset (`Name0`). |
| `length` | Requested path byte length (`Name1`). |

**Returns** True when the slice is non-empty, bounded by [`SipServiceProtocol.RingPathMaxBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol), and fits within bytes `RingPathOffset..4095`.

### TryReadRingPath

```csharp
public bool TryReadRingPath(Span<byte> destination, out int bytesRead)
```

Reads a UTF-8 ring path staged inside the client ring when `FsFlagRingPath` is set.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable byte span. |
| `bytesRead` | Receives exact bytes copied. |

**Returns** True when the path offset and length were valid and fit in `destination`.
