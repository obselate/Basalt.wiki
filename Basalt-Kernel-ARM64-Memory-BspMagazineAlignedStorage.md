[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.BspMagazineAlignedStorage`

**Declared access** `internal`

Fixed 640-byte .bss storage guaranteeing a 64-byte cache-line-aligned BSP [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine) during early boot.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Bytes` | `BspMagazineAlignedStorage.<Bytes>e__FixedBuffer` | Raw byte backing store holding one 64-byte-aligned 576-byte [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine). |
