[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.BspContextTagStorage`

**Declared access** `internal`

Fixed 3 KB storage providing the BSP's 128-entry [`ContextTagSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagSlot) table prior to SMP scaling.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Bytes` | `BspContextTagStorage.<Bytes>e__FixedBuffer` | Raw byte backing store holding 128 24-byte [`ContextTagSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagSlot) records for CPU 0. |
