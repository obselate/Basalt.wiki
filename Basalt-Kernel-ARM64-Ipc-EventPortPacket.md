[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Ipc.EventPortPacket`

**Declared access** `internal`

Fixed 16-byte event notification record written into an Event Port ring VMO.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `UserKey` | `ulong` | Caller-supplied 64-bit correlation key registered during [`WaitMode.PortBind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode). |
| `Events` | `uint` | Bitmask of triggered [`PortEvents`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) flags. |
| `Reserved` | `uint` | Reserved zero padding preserving 16-byte alignment. |
