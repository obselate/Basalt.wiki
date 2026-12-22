[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.DeviceVectorHeadStorage`

**Declared access** `internal`

Static 640-byte storage holding per-vector head indices for device IDT vectors \[0x40..0xDF\].

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Heads` | `DeviceVectorHeadStorage.<Heads>e__FixedBuffer` | One-based head [`IrqEventEntry.IrqEventId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry) per multiplexed vector slot (0..159). |
