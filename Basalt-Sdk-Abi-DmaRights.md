[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.DmaRights`

**Declared access** `public`

Hardware IOMMU Second-Level Page Table DMA permission flags for Call 12.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `DmaRights` | Selectively unbind an existing VMO-to-IOVA mapping. |
| `Read` | `DmaRights` | Permit hardware DMA reads from bound VMO pages. |
| `Write` | `DmaRights` | Permit hardware DMA writes into bound VMO pages. |
| `ReadWrite` | `DmaRights` | Permit bidirectional hardware DMA access to bound VMO pages. |
