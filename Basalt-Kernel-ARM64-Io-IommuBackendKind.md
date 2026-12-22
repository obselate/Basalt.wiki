[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.IommuBackendKind`

**Declared access** `internal`

Identifies the active hardware IOMMU translation backend.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `IommuBackendKind` | No active hardware IOMMU with DMA and interrupt remapping is present. |
| `IntelVtd` | `IommuBackendKind` | Intel VT-d DMA and Interrupt Remapping hardware. |
| `AmdVi` | `IommuBackendKind` | AMD-Vi I/O Virtualization hardware. |
| `ArmSmmuV3` | `IommuBackendKind` | ARM System Memory Management Unit v3 hardware. |
