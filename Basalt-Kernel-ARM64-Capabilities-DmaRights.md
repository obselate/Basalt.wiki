[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.DmaRights`

**Declared access** `internal`

Specifies hardware DMA access permissions for an IOMMU VMO binding.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `DmaRights` | No DMA access permitted. |
| `Read` | `DmaRights` | Permits the PCIe device to DMA-read from the bound VMO frames. |
| `Write` | `DmaRights` | Permits the PCIe device to DMA-write into the bound VMO frames. |
| `ReadWrite` | `DmaRights` | Permits both device DMA reads and DMA writes on the bound VMO frames. |
