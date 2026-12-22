[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.PcieDevice`

**Declared access** `public`

Safe Ring-3 PCIe device capability wrapper handling `DirOpAcquirePciDevice`, BAR metadata queries, MMIO mapping, volatile access, and MSI/MSI-X IRQ binding.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Handle` | `ulong` | `get` | Gets the underlying leased `DeviceCap` handle, or 0 when disposed. |
| `Bdf` | `ushort` | `get` | Gets the packed 16-bit PCI Bus/Device/Function identifier reported by Supervisor. |
| `VendorDeviceId` | `uint` | `get` | Gets the packed `(deviceId << 16) \| vendorId` of the leased controller. |
| `VendorId` | `ushort` | `get` | Gets the 16-bit PCI Vendor ID of the leased controller. |
| `DeviceId` | `ushort` | `get` | Gets the 16-bit PCI Device ID of the leased controller. |
| `MsixVectorCount` | `ushort` | `get, private set` | Gets the number of MSI-X vectors advertised by the controller. |
| `ClassCode` | `uint` | `get` | Gets the 24-bit PCI class/subclass/prog-if code reported by Supervisor. |
| `Bar0Bytes` | `ulong` | `get` | Gets the reported BAR0 byte length. |
| `Bar2Bytes` | `ulong` | `get` | Gets the reported BAR2 byte length. |
| `ExtraInfo` | `ulong` | `get` | Gets the auxiliary BAR2 byte length word returned in `Res3` by `DirOpAcquirePciDevice`. |
| `BarPrefetchableMask` | `ulong` | `get, private set` | Gets the bitmask of PCI BARs 0..5 marked prefetchable. |
| `Bar0PhysicalBase` | `ulong` | `get, private set` | Gets the physical base address of BAR0 when queried via `DirOpQueryPciDeviceBars`, or 0. |
| `SecondaryBarPhysicalBase` | `ulong` | `get, private set` | Gets the physical base address of BAR2 (or BAR1 fallback) when queried via `DirOpQueryPciDeviceBars`, or 0. |
| `MsixTableExcludedPageOffset` | `uint` | `get, private set` | Gets the page-aligned MSI-X table exclusion offset inside [`PcieDevice.MsixTableBir`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice). |
| `MsixTableExcludedPageCount` | `uint` | `get, private set` | Gets the excluded MSI-X table 4 KB page count. |
| `MsixPbaExcludedPageOffset` | `uint` | `get, private set` | Gets the page-aligned MSI-X PBA exclusion offset inside [`PcieDevice.MsixPbaBir`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice). |
| `MsixPbaExcludedPageCount` | `uint` | `get, private set` | Gets the excluded MSI-X PBA 4 KB page count. |
| `MsixTableBir` | `byte` | `get, private set` | Gets the PCI BAR index hosting the MSI-X table. |
| `MsixPbaBir` | `byte` | `get, private set` | Gets the PCI BAR index hosting the MSI-X PBA. |
| `VirtioCommonOffset` | `uint` | `get, private set` | Gets the byte offset of the VirtIO common configuration structure within [`PcieDevice.VirtioCommonBar`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice). |
| `VirtioNotifyOffset` | `uint` | `get, private set` | Gets the byte offset of the VirtIO notification region within [`PcieDevice.VirtioNotifyBar`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice). |
| `VirtioNotifyMultiplier` | `uint` | `get, private set` | Gets the VirtIO queue notification offset multiplier in bytes. |
| `VirtioDeviceCfgOffset` | `uint` | `get, private set` | Gets the byte offset of the VirtIO device configuration region within [`PcieDevice.VirtioDeviceCfgBar`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice). |
| `VirtioCommonBar` | `byte` | `get, private set` | Gets the PCI BAR index hosting the VirtIO common configuration structure, or 0xFF if absent. |
| `VirtioNotifyBar` | `byte` | `get, private set` | Gets the PCI BAR index hosting the VirtIO notification region, or 0xFF if absent. |
| `VirtioDeviceCfgBar` | `byte` | `get, private set` | Gets the PCI BAR index hosting the VirtIO device configuration region, or 0xFF if absent. |
| `VirtioCapFlags` | `byte` | `get, private set` | Gets the bitmask of discovered VirtIO PCIe capabilities (bit 0 common, bit 1 notify, bit 2 device config). |
| `HasVirtioCaps` | `bool` | `get` | Gets a value indicating whether VirtIO common and notify capabilities were discovered via PCI configuration space. |
| `Bar0Address` | `ulong` | `get` | Gets the mapped virtual base address of BAR0, or 0 when not mapped. |

[GetBarSize](#getbarsize) / [GetBarAddress](#getbaraddress) / [IsBarPrefetchable](#isbarprefetchable) / [TryAcquire](#tryacquire) / [TryAcquire (2)](#tryacquire-2) / [QueryBars](#querybars) / [MapBar](#mapbar) / [MapBarAt](#mapbarat) / [BindIrq](#bindirq) / [ReadBarU8](#readbaru8) / [WriteBarU8](#writebaru8) / [ReadBarU16](#readbaru16) / [WriteBarU16](#writebaru16) / [ReadBarU32](#readbaru32) / [WriteBarU32](#writebaru32) / [ReadBarU64](#readbaru64) / [WriteBarU64](#writebaru64) / [ReadBar0U32](#readbar0u32) / [WriteBar0U32](#writebar0u32) / [ReadBar0U64](#readbar0u64) / [WriteBar0U64](#writebar0u64) / [Dispose](#dispose)

### GetBarSize

```csharp
public ulong GetBarSize(uint barIndex)
```

Returns the reported byte length for PCIe BAR `barIndex`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |

**Returns** Page-rounded BAR size in bytes, or 0 when absent or out of range.

### GetBarAddress

```csharp
public ulong GetBarAddress(uint barIndex)
```

Returns the mapped virtual base address for PCIe BAR `barIndex`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |

**Returns** Mapped Ring-3 virtual base address, or 0 when unmapped or out of range.

### IsBarPrefetchable

```csharp
public bool IsBarPrefetchable(uint barIndex)
```

Reports whether PCIe BAR `barIndex` is marked prefetchable.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |

**Returns** True when the prefetchable bit is set for `barIndex`.

### TryAcquire

```csharp
public static int TryAcquire(
    ServiceSession directory,
    uint pciClass,
    uint vendorDeviceFilter,
    bool matchVendorDevice,
    out PcieDevice device,
    uint matchFlags,
    ulong arg2
)
```

Leases an unclaimed PCIe device matching `pciClass` and optional `vendorDeviceFilter` via `SUP.DIR`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `pciClass` | 24-bit PCI class/subclass filter (such as `0x028000` for Wi-Fi or `0x078000` for comms). |
| `vendorDeviceFilter` | Packed `(deviceId << 16) \| vendorId` when `matchVendorDevice` is true, or 0. |
| `matchVendorDevice` | True to filter by `vendorDeviceFilter`, false to match any vendor/device. |
| `device` | Receives the acquired [`PcieDevice`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice) on success, or null. |
| `matchFlags` | Class matching granularity (`0`=24-bit, `1`=16-bit, `2`=8-bit). |
| `arg2` | Optional `arg2` filter word. |

**Returns** Signed RPC status code (0 on success).

### TryAcquire (2)

```csharp
public static int TryAcquire(
    ServiceSession directory,
    uint pciClass,
    PciClassMatchMode matchMode,
    uint vendorDeviceFilter,
    out PcieDevice device
)
```

Leases an unclaimed PCIe device using a typed [`PciClassMatchMode`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PciClassMatchMode) and optional vendor/device filter via `SUP.DIR`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `pciClass` | 24-bit PCI class/subclass/prog-if filter. |
| `matchMode` | Class matching granularity. |
| `vendorDeviceFilter` | Packed `(deviceId << 16) \| vendorId`, or 0 to match any vendor/device. |
| `device` | Receives the acquired [`PcieDevice`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice) on success, or null. |

**Returns** Signed RPC status code (0 on success).

### QueryBars

```csharp
public bool QueryBars(ServiceSession directory)
```

Queries all six BAR sizes, physical bases, prefetchable bits, and MSI-X metadata from Supervisor for this leased device.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |

**Returns** True when extended BAR metadata was populated cleanly.

### MapBar

```csharp
public BasaltStatus MapBar(uint barIndex, out ulong mappedBase, ulong windowBytes)
```

Maps PCIe BAR `barIndex` into an automatically allocated Ring-3 MMIO virtual window sized to the BAR.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (`0..5`). |
| `mappedBase` | Receives the mapped MMIO virtual base address. |
| `windowBytes` | Optional explicit virtual reservation size (0 uses queried BAR size or 1 MB). |

**Returns** Kernel status code (`BasaltStatus.Ok` on success).

### MapBarAt

```csharp
public BasaltStatus MapBarAt(
    uint barIndex,
    ulong targetVirtualBase,
    out ulong mappedBase
)
```

Maps PCIe BAR `barIndex` at an explicit 4 KB-aligned virtual address `targetVirtualBase`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (`0..5`). |
| `targetVirtualBase` | Target virtual address. |
| `mappedBase` | Receives the mapped MMIO virtual base address. |

**Returns** Kernel status code (`BasaltStatus.Ok` on success).

### BindIrq

```csharp
public BasaltStatus BindIrq(uint vectorIndex, out ulong irqHandle)
```

Binds a kernel-mediated PCIe MSI or MSI-X interrupt vector to a waitable `IrqEvent` handle.

| Parameter | Description |
| --- | --- |
| `vectorIndex` | Zero-based MSI/MSI-X vector index. |
| `irqHandle` | Receives the waitable `IrqEvent` handle. |

**Returns** Kernel status code (`BasaltStatus.Ok` on success).

### ReadBarU8

```csharp
public byte ReadBarU8(uint barIndex, ulong offset)
```

Reads an 8-bit volatile register from BAR `barIndex` at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |
| `offset` | Byte offset from BAR base. |

**Returns** 8-bit MMIO value, or 0 if unmapped or out of range.

### WriteBarU8

```csharp
public void WriteBarU8(uint barIndex, ulong offset, byte value)
```

Writes an 8-bit volatile register to BAR `barIndex` at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |
| `offset` | Byte offset from BAR base. |
| `value` | 8-bit value to write. |

### ReadBarU16

```csharp
public ushort ReadBarU16(uint barIndex, ulong offset)
```

Reads a 16-bit volatile register from BAR `barIndex` at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |
| `offset` | Byte offset from BAR base. |

**Returns** 16-bit MMIO value, or 0 if unmapped or out of range.

### WriteBarU16

```csharp
public void WriteBarU16(uint barIndex, ulong offset, ushort value)
```

Writes a 16-bit volatile register to BAR `barIndex` at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |
| `offset` | Byte offset from BAR base. |
| `value` | 16-bit value to write. |

### ReadBarU32

```csharp
public uint ReadBarU32(uint barIndex, ulong offset)
```

Reads a 32-bit volatile register from BAR `barIndex` at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |
| `offset` | Byte offset from BAR base. |

**Returns** 32-bit MMIO value, or 0 if unmapped or out of range.

### WriteBarU32

```csharp
public void WriteBarU32(uint barIndex, ulong offset, uint value)
```

Writes a 32-bit volatile register to BAR `barIndex` at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |
| `offset` | Byte offset from BAR base. |
| `value` | 32-bit value to write. |

### ReadBarU64

```csharp
public ulong ReadBarU64(uint barIndex, ulong offset)
```

Reads a 64-bit volatile register from BAR `barIndex` at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |
| `offset` | Byte offset from BAR base. |

**Returns** 64-bit MMIO value, or 0 if unmapped or out of range.

### WriteBarU64

```csharp
public void WriteBarU64(uint barIndex, ulong offset, ulong value)
```

Writes a 64-bit volatile register to BAR `barIndex` at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `barIndex` | PCIe BAR index (0..5). |
| `offset` | Byte offset from BAR base. |
| `value` | 64-bit value to write. |

### ReadBar0U32

```csharp
public uint ReadBar0U32(ulong offset)
```

Reads a 32-bit volatile register from BAR0 at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `offset` | Byte offset from BAR0 base. |

**Returns** 32-bit MMIO register value, or 0 if BAR0 is not mapped.

### WriteBar0U32

```csharp
public void WriteBar0U32(ulong offset, uint value)
```

Writes a 32-bit volatile register to BAR0 at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `offset` | Byte offset from BAR0 base. |
| `value` | 32-bit value to write. |

### ReadBar0U64

```csharp
public ulong ReadBar0U64(ulong offset)
```

Reads a 64-bit volatile register from BAR0 at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `offset` | Byte offset from BAR0 base. |

**Returns** 64-bit MMIO register value, or 0 if BAR0 is not mapped.

### WriteBar0U64

```csharp
public void WriteBar0U64(ulong offset, ulong value)
```

Writes a 64-bit volatile register to BAR0 at byte offset `offset`.

| Parameter | Description |
| --- | --- |
| `offset` | Byte offset from BAR0 base. |
| `value` | 64-bit value to write. |

### Dispose

```csharp
public void Dispose()
```

Revokes all bound IRQ event handles, releases the leased `DeviceCap`, and returns owned BAR virtual windows.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxBars` | `int` | Number of standard PCIe Base Address Registers (BAR0..BAR5). |
| `InitialIrqCapacity` | `int` | Initial capacity of the dynamically growable bound IRQ handle array. |
| `LargeBarAlignment` | `ulong` | 2 MB superpage alignment threshold for prefetchable BAR virtual windows. |
| `_deviceCap` | `ulong` | Leased kernel PCIe `DeviceCap` handle. |
| `_barBases` | `ulong[]` | Mapped virtual base addresses for BAR0..BAR5 (0 when unmapped). |
| `_barSizes` | `ulong[]` | Page-rounded byte sizes reported for BAR0..BAR5. |
| `_barReservedBytes` | `ulong[]` | Reserved VA byte lengths owned by [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator) for BAR0..BAR5. |
| `_barOwnsVa` | `bool[]` | True for each BAR whose virtual window must be released to [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |
| `_irqHandles` | `ulong[]` | Dynamically growable array of bound kernel `IrqEvent` handles. |
| `_irqCount` | `int` | Number of active entries stored in [`PcieDevice._irqHandles`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice). |

### Constructor

```csharp
private PcieDevice(
    ulong deviceCap,
    ushort bdf,
    uint vendorDeviceId,
    ushort msixVectorCount,
    uint classCode,
    ulong bar0Bytes,
    ulong bar2Bytes
)
```

Initializes an acquired PCIe device wrapper.

| Parameter | Description |
| --- | --- |
| `deviceCap` | Leased PCIe `DeviceCap` handle. |
| `bdf` | Packed 16-bit PCI Bus/Device/Function requester ID. |
| `vendorDeviceId` | Packed `(deviceId << 16) \| vendorId`. |
| `msixVectorCount` | MSI-X interrupt vector count advertised by the device. |
| `classCode` | 24-bit PCI class/subclass/prog-if word. |
| `bar0Bytes` | Reported BAR0 byte length. |
| `bar2Bytes` | Reported BAR2 byte length. |

### TryAcquireCore

```csharp
private static int TryAcquireCore(
    ServiceSession directory,
    uint pciClass,
    uint matchFlags,
    uint vidDidFilter,
    ulong arg2,
    out PcieDevice device
)
```

Shared acquisition path calling `DirOpAcquirePciDevice`, unpacking all header fields, and querying BAR metadata.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `pciClass` | 24-bit PCI class filter. |
| `matchFlags` | Class matching granularity (`0`=24-bit, `1`=16-bit, `2`=8-bit). |
| `vidDidFilter` | Packed `(deviceId << 16) \| vendorId`, or 0. |
| `arg2` | Optional extra RPC argument. |
| `device` | Receives the acquired [`PcieDevice`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice) on success, or null. |

**Returns** Signed RPC status code (0 on success).
