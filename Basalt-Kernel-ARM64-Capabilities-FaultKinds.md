[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.FaultKinds`

**Declared access** `internal`

Defines synthetic non-CPU fault kind codes reported in [`FaultRecord.FaultKind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-FaultRecord).

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `IommuDma` | `uint` | Hardware IOMMU DMA or interrupt-remapping violation intercepted from VT-d or AMD-Vi. |
