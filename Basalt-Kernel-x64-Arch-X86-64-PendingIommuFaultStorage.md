[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.PendingIommuFaultStorage`

**Declared access** `internal`

Static 16-slot FIFO buffer staging asynchronous hardware IOMMU faults between ISR and scheduler teardown.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Bytes` | `PendingIommuFaultStorage.<Bytes>e__FixedBuffer` | Raw byte backing store sized for 16 [`PendingIommuFault`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-PendingIommuFault) entries. |
