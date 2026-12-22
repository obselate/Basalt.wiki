[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.EventPortPacket`

**Declared access** `public`

Fixed 16-byte event notification record written into an Event Port ring VMO.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `RingHeaderBytes` | `ulong` | Byte offset inside an Event Port ring VMO where packet slot 0 begins. |
| `PacketStride` | `ulong` | Byte stride of one [`EventPortPacket`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-EventPortPacket) slot inside an Event Port ring VMO. |
| `UserKey` | `ulong` | Caller-supplied 64-bit correlation key registered during [`WaitMode.PortBind`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-WaitMode). |
| `Events` | `uint` | Bitmask of triggered [`PortEvents`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-PortEvents) flags. |
| `Reserved` | `uint` | Reserved zero padding preserving 16-byte alignment. |

### Constructor

```csharp
public EventPortPacket(ulong userKey, PortEvents events)
```

Initializes an Event Port notification packet value.

| Parameter | Description |
| --- | --- |
| `userKey` | Caller correlation key. |
| `events` | Triggered event flags. |
