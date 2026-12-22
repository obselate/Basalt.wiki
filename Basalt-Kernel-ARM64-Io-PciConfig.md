[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.PciConfig`

**Declared access** `internal`

Dual-target PCIe ECAM configuration scanner, BAR sizer, and MSI-X capability mediation helper.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `RegVendorId` | `uint` | PCI Configuration Space Vendor ID register offset. |
| `RegCommand` | `uint` | PCI Configuration Space Command register offset. |
| `RegStatus` | `uint` | PCI Configuration Space Status register offset. |
| `RegClassRev` | `uint` | PCI Configuration Space Revision and Class Code register offset. |
| `RegHeaderType` | `uint` | PCI Configuration Space Header Type register offset. |
| `RegBar0` | `uint` | PCI Configuration Space BAR0 base register offset. |
| `RegCapPtr` | `uint` | PCI Configuration Space Capabilities Pointer register offset. |
| `CmdIoSpace` | `ushort` | PCI Command bit enabling I/O space decoding. |
| `CmdMemorySpace` | `ushort` | PCI Command bit enabling MMIO space decoding. |
| `CmdBusMaster` | `ushort` | PCI Command bit enabling PCIe bus-master DMA transactions. |
| `CmdIntxDisable` | `ushort` | PCI Command bit masking legacy INTx pin interrupts. |
| `StatusCapList` | `ushort` | PCI Status bit indicating presence of a Capabilities List. |
| `CapIdPm` | `byte` | PCI Capability ID for PCI Bus Power Management. |
| `CapIdMsi` | `byte` | PCI Capability ID for legacy MSI. |
| `CapIdVendorSpecific` | `byte` | PCI Capability ID for Vendor-Specific structures (including VirtIO PCIe capabilities). |
| `PciVendorVirtio` | `ushort` | PCI Vendor ID assigned to VirtIO PCIe devices. |
| `VirtioPciCapCommonCfg` | `byte` | VirtIO PCIe capability cfg_type for common configuration. |
| `VirtioPciCapNotifyCfg` | `byte` | VirtIO PCIe capability cfg_type for queue notifications. |
| `VirtioPciCapDeviceCfg` | `byte` | VirtIO PCIe capability cfg_type for device-specific configuration. |
| `CapIdPcie` | `byte` | PCI Capability ID for PCI Express capability structure. |
| `CapIdMsix` | `byte` | PCI Capability ID for MSI-X. |
| `PcieRegDevCap` | `uint` | Byte offset of the PCIe Device Capabilities register within the PCIe capability structure. |
| `PcieRegDevCtl` | `uint` | Byte offset of the PCIe Device Control register within the PCIe capability structure. |
| `PcieRegDevSta` | `uint` | Byte offset of the PCIe Device Status register within the PCIe capability structure. |
| `PcieDevCapFlr` | `uint` | PCIe Device Capabilities bit advertising Function Level Reset support (bit 28). |
| `PcieDevCtlInitiateFlr` | `ushort` | PCIe Device Control bit initiating a Function Level Reset (bit 15). |
| `PcieDevStaTransactionsPending` | `ushort` | PCIe Device Status bit indicating pending non-posted transactions (bit 5). |
| `ExtCapBaseOffset` | `uint` | PCIe Extended Capability configuration space base offset. |
| `ExtCapIdAts` | `ushort` | PCIe Extended Capability ID for Address Translation Services (ATS). |
| `AtsCtrlEnableBit` | `ushort` | ATS Control register Enable bit (bit 15 at offset +0x06 inside the ATS capability). |
| `ClassMassStorage` | `byte` | PCI Class Code for Mass Storage Controllers. |
| `SubclassNvm` | `byte` | PCI Subclass Code for Non-Volatile Memory Controllers (NVMe). |
| `ProgIfNvme` | `byte` | PCI Programming Interface for NVM Express (NVMe). |
| `ClassDisplay` | `byte` | PCI Class Code for Display and GPU Controllers. |
| `ClassSystemPeripheral` | `byte` | PCI Class Code for Base System Peripherals. |
| `SubclassIommu` | `byte` | PCI Subclass Code for IOMMU System Peripheral functions. |
| `MaxDirectMapMmioPhys` | `ulong` | Maximum physical PCIe address accepted for higher-half kernel direct mapping. |
| `MaxRing3BarPhys` | `ulong` | Maximum physical PCIe BAR address accepted for 64-bit Ring-3 MMIO mapping (64 TB). |
| `MaxBarByteSize` | `ulong` | Maximum PCIe BAR aperture size accepted during discovery (64 GB resizable BAR floor). |

[PackBdf](#packbdf) / [DiscoverEndpoints](#discoverendpoints) / [EnsureDevicePowerD0](#ensuredevicepowerd0) / [ProbeBarsAndCapabilities](#probebarsandcapabilities) / [PerformFunctionLevelReset](#performfunctionlevelreset) / [UpdateCommandFlags](#updatecommandflags) / [SetCommandFlags](#setcommandflags) / [ArmMsixFunctionMasked](#armmsixfunctionmasked) / [SetMsixState](#setmsixstate) / [FindCapability](#findcapability) / [DisableAtsIfPresent](#disableatsifpresent) / [ProgramMsiCapability](#programmsicapability) / [DoesPageOverlapMsix](#doespageoverlapmsix)

### PackBdf

```csharp
internal static ushort PackBdf(byte bus, byte dev, byte func)
```

Builds a 16-bit PCI Bus/Device/Function requester identifier.

| Parameter | Description |
| --- | --- |
| `bus` | PCI bus number (0..255). |
| `dev` | PCI device number (0..31). |
| `func` | PCI function number (0..7). |

**Returns** Packed 16-bit BDF value.

### DiscoverEndpoints

```csharp
internal static uint DiscoverEndpoints(byte maxBusToScan)
```

Scans PCIe ECAM buses covered by [`AcpiIommu`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu) and registers non-bridge endpoints (including Class 0x03 GPUs) in [`IommuDomainStore`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore).

| Parameter | Description |
| --- | --- |
| `maxBusToScan` | Inclusive maximum bus number to scan per MCFG segment. |

**Returns** Number of PCIe endpoint devices registered.

### EnsureDevicePowerD0

```csharp
internal static void EnsureDevicePowerD0(ulong ecamFuncPhys)
```

Transitions a PCIe function from PCI Power Management states D1, D2, or D3hot back to D0 before BAR probing.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical base address of the endpoint's 4 KB ECAM function space. |

### ProbeBarsAndCapabilities

```csharp
internal static void ProbeBarsAndCapabilities(
    ulong ecamFuncPhys,
    ref DeviceDescriptor desc
)
```

Sizes 32-bit and 64-bit Memory BARs, parses MSI and MSI-X capabilities, and disables bus-master DMA on an endpoint.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical base address of the endpoint's 4 KB ECAM function space. |
| `desc` | Device descriptor populated with BAR geometry and MSI-X metadata. |

### PerformFunctionLevelReset

```csharp
internal static bool PerformFunctionLevelReset(DeviceDescriptor* dev)
```

Executes a PCIe Function Level Reset on `dev` to drain all in-flight device DMA before restoring BARs and masked control state.

| Parameter | Description |
| --- | --- |
| `dev` | Target endpoint descriptor advertising [`DeviceDescriptor.HasPcieFlr`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor) without firmware RMRR continuity. |

**Returns** True when Function Level Reset ran and the endpoint returned ready with restored BARs.

### UpdateCommandFlags

```csharp
internal static void UpdateCommandFlags(
    ulong ecamFuncPhys,
    ref ushort cachedCmd,
    bool hasCachedCmd,
    bool enableMemory,
    bool enableBusMaster,
    bool disableIntx
)
```

Updates PCI Command Memory Space, Bus Master Enable, and legacy INTx disable bits via ECAM, reusing a cached register image when available.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical ECAM base address of the PCIe function, or 0 for synthetic devices. |
| `cachedCmd` | Cached 16-bit PCI Command register value updated in place. |
| `hasCachedCmd` | True when `cachedCmd` holds the current register image and ECAM read can be skipped. |
| `enableMemory` | True to enable MMIO BAR decoding. |
| `enableBusMaster` | True to enable PCIe bus-master DMA. |
| `disableIntx` | True to mask legacy INTx pin interrupts. |

### SetCommandFlags

```csharp
internal static void SetCommandFlags(
    ulong ecamFuncPhys,
    bool enableMemory,
    bool enableBusMaster,
    bool disableIntx
)
```

Updates PCI Command Memory Space, Bus Master Enable, and legacy INTx disable bits via ECAM.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical ECAM base address of the PCIe function, or 0 for synthetic devices. |
| `enableMemory` | True to enable MMIO BAR decoding. |
| `enableBusMaster` | True to enable PCIe bus-master DMA. |
| `disableIntx` | True to mask legacy INTx pin interrupts. |

### ArmMsixFunctionMasked

```csharp
internal static void ArmMsixFunctionMasked(
    ulong ecamFuncPhys,
    byte msixCapOffset,
    byte msiCapOffset
)
```

Enables PCIe MSI-X with Function Mask asserted while disabling legacy MSI so hardware MSI-X Table SRAM accepts writes safely.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical ECAM base address of the PCIe function, or 0 for synthetic devices. |
| `msixCapOffset` | Byte offset of the MSI-X capability structure. |
| `msiCapOffset` | Optional byte offset of legacy MSI capability to keep disabled. |

### SetMsixState

```csharp
internal static void SetMsixState(
    ulong ecamFuncPhys,
    byte msixCapOffset,
    byte msiCapOffset,
    bool enable
)
```

Enables or disables PCIe MSI-X delivery in the endpoint's MSI-X capability register.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical ECAM base address of the PCIe function, or 0 for synthetic devices. |
| `msixCapOffset` | Byte offset of the MSI-X capability structure. |
| `msiCapOffset` | Optional byte offset of legacy MSI capability to keep disabled. |
| `enable` | True to enable unmasked MSI-X delivery, or false to disable and mask MSI-X. |

### FindCapability

```csharp
internal static byte FindCapability(ulong ecamFuncPhys, byte targetCapId)
```

Locates the first PCI capability with `targetCapId` on an ECAM function.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical ECAM base address of the PCIe function. |
| `targetCapId` | PCI Capability ID (for example [`PciConfig.CapIdMsi`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-PciConfig)). |

**Returns** Byte offset of the matching capability header, or 0 if absent.

### DisableAtsIfPresent

```csharp
internal static bool DisableAtsIfPresent(ulong ecamFuncPhys)
```

Walks the PCIe Extended Capability chain on `ecamFuncPhys` and explicitly clears ATS Enable if an Address Translation Services capability exists.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical base address of the endpoint's 4 KB ECAM function space. |

**Returns** True when an ATS Extended Capability was discovered and forced disabled.

### ProgramMsiCapability

```csharp
internal static void ProgramMsiCapability(
    ulong ecamFuncPhys,
    byte msiCapOffset,
    uint msgAddrLow,
    uint msgAddrHigh,
    ushort msgData,
    bool enable
)
```

Programs a 32-bit or 64-bit PCI MSI capability structure via ECAM for remapped or IOMMU event interrupts.

| Parameter | Description |
| --- | --- |
| `ecamFuncPhys` | Physical ECAM base address of the PCIe function. |
| `msiCapOffset` | Byte offset of the MSI capability header. |
| `msgAddrLow` | Lower 32-bit MSI target address. |
| `msgAddrHigh` | Upper 32-bit MSI target address when 64-bit addressing is supported. |
| `msgData` | 16-bit MSI message data payload. |
| `enable` | True to unmask and enable MSI delivery, or false to disable MSI. |

### DoesPageOverlapMsix

```csharp
internal static bool DoesPageOverlapMsix(
    in DeviceDescriptor dev,
    uint barIndex,
    ulong pageOffsetInBar
)
```

Determines whether a 4 KB page at `pageOffsetInBar` overlaps the device MSI-X Table or PBA.

| Parameter | Description |
| --- | --- |
| `dev` | Device descriptor containing parsed MSI-X BAR indices and offsets. |
| `barIndex` | PCI BAR index (0..5) being mapped. |
| `pageOffsetInBar` | 4 KB-aligned byte offset inside `barIndex`. |

**Returns** True when the page overlaps kernel-mediated MSI-X Table or PBA storage and must stay unmapped in Ring 3.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxExtCapHops` | `int` | Maximum PCIe Extended Capability chain hops permitted to guard against malformed firmware cycles. |
| `MaxCapHops` | `int` | Maximum capability pointer hops permitted to prevent infinite loops on malformed devices. |

[AssignUnallocatedRootBusBars](#assignunallocatedrootbusbars) / [ClearUnassignedBarSizes](#clearunassignedbarsizes) / [FindRootBusBarSlot](#findrootbusbarslot) / [TryVerifySafeBarAperture](#tryverifysafebaraperture) / [OverlapsRootBusBridgeWindow](#overlapsrootbusbridgewindow) / [RangesOverlap](#rangesoverlap)

### AssignUnallocatedRootBusBars

```csharp
private static void AssignUnallocatedRootBusBars(McfgSegmentEntry* seg)
```

Assigns naturally aligned non-overlapping physical apertures to Root-Bus endpoint BARs left zeroed by firmware or D3 power-down.

| Parameter | Description |
| --- | --- |
| `seg` | ACPI MCFG segment entry covering the root bus. |

### ClearUnassignedBarSizes

```csharp
private static void ClearUnassignedBarSizes()
```

Clears advertised BAR byte sizes for any endpoint BAR whose physical base address remains zero after root-bus assignment.

### FindRootBusBarSlot

```csharp
private static ulong FindRootBusBarSlot(
    McfgSegmentEntry* seg,
    ulong barSize,
    bool above4G
)
```

Finds a naturally aligned, conflict-free physical MMIO slot searching top-down from the highest existing firmware-assigned Root-Bus BAR.

| Parameter | Description |
| --- | --- |
| `seg` | ACPI MCFG segment entry covering the root bus. |
| `barSize` | Power-of-two BAR byte length (at least 4 KB). |
| `above4G` | True to search the above-4-GB 64-bit Root-Bus MMIO window, or false for the below-4-GB 32-bit window. |

**Returns** Assigned physical base address, or 0 if no safe slot is available.

### TryVerifySafeBarAperture

```csharp
private static bool TryVerifySafeBarAperture(
    McfgSegmentEntry* seg,
    ulong cand,
    ulong barSize,
    bool above4G,
    out ulong conflictBase
)
```

Verifies that \[`cand`, `cand` + `barSize`) is clear of RAM, MSI windows, ECAM, IOMMUs, RMRRs, bridge windows, and active BARs.

| Parameter | Description |
| --- | --- |
| `seg` | ACPI MCFG segment entry covering the root bus. |
| `cand` | Naturally aligned candidate physical base address. |
| `barSize` | Candidate BAR byte size. |
| `above4G` | True when allocating above 4 GB, or false when allocating below 4 GB. |
| `conflictBase` | Receives the lowest physical base address among overlapping reserved or assigned ranges, or 0 on hard bounds rejection. |

**Returns** True when the range does not overlap any reserved or assigned aperture.

### OverlapsRootBusBridgeWindow

```csharp
private static bool OverlapsRootBusBridgeWindow(
    McfgSegmentEntry* seg,
    ulong cand,
    ulong candEnd,
    out ulong bridgeConflictBase
)
```

Checks whether \[`cand`, `candEnd`) overlaps any PCI-to-PCI bridge Memory or Prefetchable Memory window on `seg`'s root bus.

| Parameter | Description |
| --- | --- |
| `seg` | ACPI MCFG segment entry covering the root bus. |
| `cand` | Inclusive candidate start address. |
| `candEnd` | Exclusive candidate end address. |
| `bridgeConflictBase` | Receives the lowest physical base address among overlapping root-bus bridge windows, or 0 when clear. |

**Returns** True when any root-bus PCI-to-PCI bridge claims an overlapping MMIO window.

### RangesOverlap

```csharp
private static bool RangesOverlap(
    ulong aStart,
    ulong aEnd,
    ulong bStart,
    ulong bEnd
)
```

Returns true when half-open physical ranges \[`aStart`, `aEnd`) and \[`bStart`, `bEnd`) intersect.

| Parameter | Description |
| --- | --- |
| `aStart` | First range inclusive start. |
| `aEnd` | First range exclusive end. |
| `bStart` | Second range inclusive start. |
| `bEnd` | Second range exclusive end. |

**Returns** True when the ranges share at least one byte.
