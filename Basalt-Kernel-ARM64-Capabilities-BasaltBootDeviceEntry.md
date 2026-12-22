[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.BasaltBootDeviceEntry`

**Declared access** `internal`

Fixed 128-byte PCIe device descriptor published in the root supervisor boot handoff VMO.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `RootDeviceCapHandle` | `ulong` | Packed root DeviceCap handle installed in the root supervisor for Call 2 lease delegation. |
| `Segment` | `ushort` | PCI segment group number. |
| `Bdf` | `ushort` | Packed 16-bit PCI Bus/Device/Function requester identifier. |
| `VendorId` | `ushort` | PCI Vendor identifier. |
| `DeviceId` | `ushort` | PCI Device identifier. |
| `ClassRev` | `uint` | Packed PCI Class, Subclass, ProgIf, and Revision register. |
| `MsixVectorCount` | `ushort` | Number of MSI-X interrupt vectors exposed by the endpoint. |
| `MsixTableBir` | `byte` | PCI BAR index (0..5) containing the MSI-X Table. |
| `MsixPbaBir` | `byte` | PCI BAR index (0..5) containing the MSI-X Pending Bit Array. |
| `MsixTableOffset` | `uint` | Byte offset of the MSI-X Table inside [`BasaltBootDeviceEntry.MsixTableBir`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootDeviceEntry). |
| `MsixTableBytes` | `uint` | Byte length of the MSI-X Table. |
| `MsixPbaOffset` | `uint` | Byte offset of the MSI-X PBA inside [`BasaltBootDeviceEntry.MsixPbaBir`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootDeviceEntry). |
| `MsixPbaBytes` | `uint` | Byte length of the MSI-X PBA. |
| `BarByteSize` | `BasaltBootDeviceEntry.<BarByteSize>e__FixedBuffer` | Page-rounded byte sizes of PCI Memory BARs 0..5 (0 for absent or I/O-port BARs). |
| `MsixTableExcludedPageOffset` | `uint` | Page-aligned byte offset of the first MSI-X Table page excluded by Call 13 inside [`BasaltBootDeviceEntry.MsixTableBir`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootDeviceEntry). |
| `MsixTableExcludedPageCount` | `uint` | Count of 4 KB pages excluded for the MSI-X Table inside [`BasaltBootDeviceEntry.MsixTableBir`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootDeviceEntry). |
| `MsixPbaExcludedPageOffset` | `uint` | Page-aligned byte offset of the first MSI-X PBA page excluded by Call 13 inside [`BasaltBootDeviceEntry.MsixPbaBir`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootDeviceEntry). |
| `MsixPbaExcludedPageCount` | `uint` | Count of 4 KB pages excluded for the MSI-X PBA inside [`BasaltBootDeviceEntry.MsixPbaBir`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootDeviceEntry). |
| `BarPrefetchableMask` | `ulong` | Bitmask of PCI BARs 0..5 marked prefetchable in their PCI BAR header. |
| `Bar0PhysicalBase` | `ulong` | Physical base address of PCI Memory BAR 0, or 0 if absent. |
| `SecondaryBarPhysicalBase` | `ulong` | Physical base address of PCI Memory BAR 2 when present, or BAR 1 otherwise, keeping each descriptor 128 bytes. |
