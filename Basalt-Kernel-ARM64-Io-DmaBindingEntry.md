[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.DmaBindingEntry`

**Declared access** `internal`

Tracks one active VMO-to-IOVA hardware DMA binding inside a device's IOMMU domain.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero while this DMA binding is live in the device SLPT. |
| `DeviceId` | `uint` | One-based device descriptor identifier (1..MaxDevices). |
| `VmoId` | `uint` | Zero-based VMO descriptor identifier bound for DMA. |
| `TaskId` | `uint` | One-based task identifier that created this binding. |
| `PageCount` | `uint` | Number of contiguous 4 KB VMO backing pages mapped at [`DmaBindingEntry.IovaBase`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmaBindingEntry). |
| `Rights` | `DmaRights` | Hardware DMA read/write permission mask. |
| `IsDerivedGrant` | `byte` | Non-zero if created through an attenuated derived VMO grant handle. |
| `Pad0` | `byte` | Explicit alignment padding. |
| `Pad1` | `ushort` | Explicit alignment padding. |
| `Pad2` | `uint` | Explicit alignment padding. |
| `IovaBase` | `ulong` | 4 KB-aligned I/O virtual base address mapped in the device SLPT. |
