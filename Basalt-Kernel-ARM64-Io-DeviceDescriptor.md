[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.DeviceDescriptor`

**Declared access** `internal`

Stores hardware PCIe BAR geometry, MSI-X capability metadata, ownership, and SLPT root for one device capability.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero while this PCIe endpoint slot is populated. |
| `Segment` | `ushort` | PCI segment group number. |
| `Bdf` | `ushort` | Packed 16-bit PCI Bus/Device/Function requester identifier. |
| `VendorDeviceId` | `uint` | Packed 32-bit PCI Vendor ID (low 16) and Device ID (high 16). |
| `ClassRev` | `uint` | Packed 32-bit PCI Class/Subclass/ProgIf/Revision register. |
| `EcamPhys` | `ulong` | 4 KB physical ECAM base address of this PCIe function, or 0 for synthetic devices. |
| `UnitIndex` | `byte` | Zero-based owning IOMMU DRHD or IVHD hardware unit index. |
| `MsixCapOffset` | `byte` | PCI capability offset of MSI-X, or 0 if absent. |
| `MsiCapOffset` | `byte` | PCI capability offset of legacy MSI, or 0 if absent. |
| `MsixTableBir` | `byte` | PCI BAR index (0..5) hosting the MSI-X Table. |
| `MsixPbaBir` | `byte` | PCI BAR index (0..5) hosting the MSI-X Pending Bit Array. |
| `CachedCommandState` | `byte` | Cached PCI_COMMAND and MSI-X enable state avoiding redundant ECAM MMIO writes. |
| `BarPrefetchableMask` | `byte` | Bitmask of PCI BARs 0..5 marked prefetchable in their PCI BAR header. |
| `HasRmrr` | `byte` | Non-zero when ACPI DMAR defines one or more RMRR regions for this endpoint. |
| `AmdIntTabLinked` | `byte` | Non-zero when this endpoint's AMD-Vi DTE currently links [`DeviceDescriptor.AmdIntTabPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor). |
| `Bar64BitMask` | `byte` | Bitmask of PCI BARs 0..5 implemented as 64-bit Memory BAR decoders. |
| `PcieCapOffset` | `byte` | PCI capability offset of the PCI Express capability structure, or 0 if absent. |
| `HasPcieFlr` | `byte` | Non-zero when PCI Express Device Capabilities advertises Function Level Reset support. |
| `MsixTableCount` | `ushort` | Number of MSI-X table entries supported by this endpoint (1..2048). |
| `DomainId` | `ushort` | Non-zero IOMMU hardware domain identifier (1..MaxDevices, avoiding reserved domain 0 under VT-d CM=1). |
| `CachedPciCommand` | `ushort` | Cached 16-bit PCI Command register value avoiding redundant ECAM reads. |
| `MsixTableOffset` | `uint` | Byte offset of the MSI-X Table inside [`DeviceDescriptor.MsixTableBir`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor). |
| `MsixPbaOffset` | `uint` | Byte offset of the MSI-X PBA inside [`DeviceDescriptor.MsixPbaBir`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor). |
| `OwnerTaskId` | `uint` | One-based task identifier holding the exclusive DeviceCap handle, or 0 if unassigned. |
| `HolderSlotIndex` | `uint` | Zero-based handle slot index inside [`DeviceDescriptor.OwnerTaskId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor). |
| `ObjectGeneration` | `uint` | Monotonically incremented generation counter preventing stale DeviceCap handle reuse. |
| `BoundVmoCount` | `uint` | Number of active VMO DMA bindings currently mapped in this device's SLPT. |
| `ActiveIrqCount` | `uint` | Number of active MSI-X IRQ events currently bound to this device. |
| `Quarantined` | `uint` | Non-zero after a hardware IOMMU fault quarantined this device until explicitly released. |
| `AuthorityTaskId` | `uint` | One-based task identifier holding the root DeviceCap reassignment authority, or 0 if unassigned. |
| `AuthoritySlotIndex` | `uint` | Zero-based handle slot index of the root DeviceCap inside [`DeviceDescriptor.AuthorityTaskId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor). |
| `AuthorityGeneration` | `uint` | Monotonically incremented generation counter for root DeviceCap authority handles. |
| `PermanentlyQuarantined` | `uint` | Non-zero after a hardware IOMMU completion timeout permanently quarantined this device for the remainder of uptime. |
| `SlptFrameCount` | `uint` | Count of non-root SLPT intermediate and leaf table frames currently allocated for this device. |
| `SlptQuotaGroupId` | `uint` | One-based [`TaskQuotaGroup`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskQuotaGroup) identifier charged for this device's active SLPT frames, or 0 if unconstrained. |
| `SlptRootPhys` | `ulong` | 4 KB-aligned physical address of the device SLPT root table, or 0 when zero VMOs are bound. |
| `RmrrSlptRootPhys` | `ulong` | Permanent 4 KB-aligned SLPT root preserving 1-to-1 RMRR translations when zero user VMOs are bound, or 0. |
| `AmdIntTabPhys` | `ulong` | Lazily allocated permanent 4 KB physical frame hosting this endpoint's AMD-Vi per-device Interrupt Remapping Table, or 0. |
| `BarBasePhys` | `DeviceDescriptor.<BarBasePhys>e__FixedBuffer` | Physical base addresses of PCI Memory BARs 0..5. |
| `BarByteSize` | `DeviceDescriptor.<BarByteSize>e__FixedBuffer` | Page-rounded byte sizes of PCI Memory BARs 0..5 (0 for absent or I/O-port BARs). |
| `BarMappedVirt` | `DeviceDescriptor.<BarMappedVirt>e__FixedBuffer` | Ring-3 virtual base addresses currently mapped for BARs 0..5 inside [`DeviceDescriptor.OwnerTaskId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor), or 0 if unmapped. |
| `BarMappedBytes` | `DeviceDescriptor.<BarMappedBytes>e__FixedBuffer` | Actual Ring-3 mapped aperture byte lengths for BARs 0..5. |
| `VirtioCapFlags` | `byte` | Bitmask of discovered VirtIO PCIe capabilities (bit 0 common, bit 1 notify, bit 2 device config). |
| `VirtioCommonBar` | `byte` | PCI BAR index hosting the VirtIO common configuration structure, or 0xFF if absent. |
| `VirtioNotifyBar` | `byte` | PCI BAR index hosting the VirtIO queue notification structure, or 0xFF if absent. |
| `VirtioDeviceCfgBar` | `byte` | PCI BAR index hosting the VirtIO device-specific configuration structure, or 0xFF if absent. |
| `VirtioCommonOffset` | `uint` | Byte offset of the VirtIO common configuration structure within [`DeviceDescriptor.VirtioCommonBar`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor). |
| `VirtioNotifyOffset` | `uint` | Byte offset of the VirtIO notification region within [`DeviceDescriptor.VirtioNotifyBar`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor). |
| `VirtioNotifyMultiplier` | `uint` | Stride multiplier in bytes applied to VirtIO queue notify_off indices. |
| `VirtioDeviceCfgOffset` | `uint` | Byte offset of the VirtIO device configuration region within [`DeviceDescriptor.VirtioDeviceCfgBar`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor). |
