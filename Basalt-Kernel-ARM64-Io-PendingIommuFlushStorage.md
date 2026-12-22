[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.PendingIommuFlushStorage`

**Declared access** `internal`

Fixed holding-pen storage buffering up to 256 destroyed-VMO physical frames awaiting a batched hardware IOTLB invalidation.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Frames` | `PendingIommuFlushStorage.<Frames>e__FixedBuffer` | 4 KB physical frame addresses withheld from [`PhysicalAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) until hardware IOTLB sync confirms. |
| `FrameDeviceIds` | `PendingIommuFlushStorage.<FrameDeviceIds>e__FixedBuffer` | One-based owning device identifier associated with each held frame in [`PendingIommuFlushStorage.Frames`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-PendingIommuFlushStorage). |
| `DirtyDeviceIds` | `PendingIommuFlushStorage.<DirtyDeviceIds>e__FixedBuffer` | Distinct one-based device identifiers requiring a batched domain IOTLB invalidation on drain. |
