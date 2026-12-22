[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.PendingSmmuFault`

**Declared access** `internal`

Represents one SMMUv3 translation fault captured asynchronously inside the Event Queue ISR.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Segment` | `ushort` | PCI segment group of the faulting endpoint. |
| `SourceBdf` | `ushort` | 16-bit PCI Bus/Device/Function requester identifier. |
| `FaultReason` | `byte` | SMMUv3 event code byte. |
| `IsRead` | `byte` | Non-zero when the faulting DMA access was a read rather than a write. |
| `FlushTimedOut` | `byte` | Non-zero when synchronous STE/TLB invalidation timed out inside the fault handler. |
| `Pad` | `byte` | Explicit alignment padding. |
| `FaultIova` | `ulong` | Page-aligned faulting I/O virtual address captured from Event Queue word 2. |
