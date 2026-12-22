[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.PendingIommuFault`

**Declared access** `internal`

Represents one hardware IOMMU DMA or interrupt-remapping fault captured asynchronously inside the fault ISR.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Segment` | `ushort` | PCI segment group of the faulting requester. |
| `SourceBdf` | `ushort` | 16-bit PCI Bus/Device/Function requester identifier (SID). |
| `FaultReason` | `byte` | Hardware VT-d Fault Reason (or AMD-Vi Event Code). |
| `IsRead` | `byte` | Non-zero when the faulting DMA transaction was a read rather than a write. |
| `FlushTimedOut` | `byte` | Non-zero when the fault ISR context-cache or IOTLB invalidation timed out. |
| `Pad` | `byte` | Explicit alignment padding. |
| `FaultIova` | `ulong` | Page-aligned faulting I/O virtual address captured from FRCD. |
