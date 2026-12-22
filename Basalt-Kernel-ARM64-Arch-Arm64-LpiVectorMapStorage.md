[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.LpiVectorMapStorage`

**Declared access** `internal`

Fixed 1,024-byte mapping table linking GICv3 ITS LPI slots (INTID 8192..9215) to Basalt device vector slots.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Vectors` | `LpiVectorMapStorage.<Vectors>e__FixedBuffer` | Basalt device IRQ vector slot (0x40..0xDF) for each LPI offset 0..1023. |
