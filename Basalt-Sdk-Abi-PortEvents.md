[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.PortEvents`

**Declared access** `public`

Event notification bits delivered in Call 9 Event Port ring packets.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `PortEvents` | No event bits set. |
| `Readable` | `PortEvents` | Channel received a RingSignal, transferred handle, or fault record. |
| `PeerClosed` | `PortEvents` | Watched channel peer closed or watched IRQ event was disabled. |
| `Irq` | `PortEvents` | Watched kernel-mediated IrqEvent fired. |
| `ThreadExited` | `PortEvents` | Watched Thread exited, froze, or was reaped under a newer generation. |
| `HandleMoved` | `PortEvents` | Watched handle was transferred linearly away from the binding owner task. |
| `Revoked` | `PortEvents` | Watched handle was closed or revoked in its owner task. |
