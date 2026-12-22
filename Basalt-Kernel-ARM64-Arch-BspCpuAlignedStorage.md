[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.BspCpuAlignedStorage`

**Declared access** `internal`

Fixed 192-byte storage providing a 64-byte cache-line-aligned 128-byte BSP [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) slot.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Bytes` | `BspCpuAlignedStorage.<Bytes>e__FixedBuffer` | Raw byte backing store guaranteeing a 64-byte-aligned 128-byte window. |
