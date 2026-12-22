[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.Arm64MpidrStorage`

**Declared access** `internal`

Fixed backing store holding up to 1,024 discovered ARM64 MPIDR_EL1 affinity values from ACPI MADT GICC entries.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Mpidrs` | `Arm64MpidrStorage.<Mpidrs>e__FixedBuffer` | 64-bit MPIDR affinity values ordered with BSP at index 0. |
