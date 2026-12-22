[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.PortEvents`

**Declared access** `internal`

Defines event notification bits delivered in Event Port ring packets on Call 9.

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
| `ValidSubscribeMask` | `PortEvents` | Bitmask of caller-subscribable event bits accepted by [`WaitMode.PortBind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode). |
