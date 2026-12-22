[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.AcpiIommu`

**Declared access** `internal`

Dual-target parser for static ACPI MCFG (PCIe ECAM), DMAR (Intel VT-d), IVRS (AMD-Vi), and IORT (ARM SMMUv3) hardware tables.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxMcfgSegments` | `int` | Maximum PCIe ECAM segment windows retained from ACPI MCFG. |
| `MaxDrhdUnits` | `int` | Maximum Intel VT-d DRHD units retained from ACPI DMAR. |
| `MaxRmrrRegions` | `int` | Maximum Intel VT-d RMRR regions retained from ACPI DMAR. |
| `MaxIvhdUnits` | `int` | Maximum AMD-Vi IVHD units retained from ACPI IVRS. |
| `MaxSmmuV3Units` | `int` | Maximum ARM SMMUv3 hardware units retained from ACPI IORT. |
| `MaxIortPciMappings` | `int` | Maximum PCI Root Complex ID mappings retained from ACPI IORT. |
| `McfgSignature` | `uint` | ACPI MCFG 4-byte signature ("MCFG"). |
| `DmarSignature` | `uint` | ACPI DMAR 4-byte signature ("DMAR"). |
| `IvrsSignature` | `uint` | ACPI IVRS 4-byte signature ("IVRS"). |
| `IortSignature` | `uint` | ACPI IORT 4-byte signature ("IORT"). |
| `IortSmmuFlagCoherent` | `uint` | IORT SMMUv3 flags bit 0 indicating hardware cache-coherent page-table walks (COHACC). |
| `IortMapFlagSingle` | `uint` | IORT ID mapping flags bit 0 indicating a single-ID output mapping. |
| `DmarFlagIntrRemap` | `byte` | DMAR Flags bit 0 indicating platform interrupt remapping support. |
| `DmarFlagX2ApicOptOut` | `byte` | DMAR Flags bit 1 indicating platform x2APIC opt-out. |
| `DrhdFlagIncludePciAll` | `byte` | DRHD Flags bit 0 indicating INCLUDE_PCI_ALL catch-all scope. |
| `McfgFound` | `bool` | True when a valid checksum-verified ACPI MCFG table with at least one segment was parsed. |
| `McfgSegmentCount` | `uint` | Number of validated PCIe ECAM segment entries in [`AcpiIommu._mcfgSegments`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |
| `DmarFound` | `bool` | True when a valid checksum-verified ACPI DMAR table was parsed. |
| `DmarHostAddressWidth` | `byte` | Host physical address width in bits decoded from DMAR (HostAddressWidth + 1). |
| `DmarFlags` | `byte` | Raw DMAR table flags byte. |
| `DmarIntrRemapSupported` | `bool` | True when DMAR explicitly advertises platform Interrupt Remapping support. |
| `DrhdCount` | `uint` | Number of validated Intel VT-d DRHD units in [`AcpiIommu._drhdUnits`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |
| `DmarRmrrCount` | `uint` | Number of RMRR structures observed inside DMAR for diagnostic telemetry. |
| `RmrrRegionCount` | `uint` | Number of validated RMRR regions retained in [`AcpiIommu._rmrrRegions`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |
| `IvrsFound` | `bool` | True when a valid checksum-verified ACPI IVRS table was parsed. |
| `IvrsIvInfo` | `uint` | Raw IVRS IVinfo field reporting physical and virtual address sizes and EFR support. |
| `IvhdCount` | `uint` | Number of validated AMD-Vi IVHD units in [`AcpiIommu._ivhdUnits`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |
| `IortFound` | `bool` | True when a valid checksum-verified ACPI IORT table was parsed. |
| `SmmuV3Count` | `uint` | Number of validated ARM SMMUv3 units in [`AcpiIommu._smmuV3Units`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |
| `IortPciMappingCount` | `uint` | Number of validated IORT PCI Root Complex ID mappings in [`AcpiIommu._iortPciMappings`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |

[Reset](#reset) / [GetMcfgSegment](#getmcfgsegment) / [GetDrhdUnit](#getdrhdunit) / [GetRmrrRegion](#getrmrrregion) / [DoesRmrrApplyToBdf](#doesrmrrapplytobdf) / [HasRmrrForBdf](#hasrmrrforbdf) / [DoesIovaOverlapRmrr](#doesiovaoverlaprmrr) / [GetIvhdUnit](#getivhdunit) / [GetSmmuV3Unit](#getsmmuv3unit) / [GetIortPciMapping](#getiortpcimapping) / [TryMatchSmmuV3Unit](#trymatchsmmuv3unit) / [TryResolvePciToItsDeviceId](#tryresolvepcitoitsdeviceid) / [TryRegisterSyntheticRmrr](#tryregistersyntheticrmrr) / [ParseMcfgFromRsdp](#parsemcfgfromrsdp) / [ParseIommuTablesFromRsdp](#parseiommutablesfromrsdp) / [ParseFromRsdp](#parsefromrsdp) / [TryResolveEcamAddress](#tryresolveecamaddress) / [TryMatchDrhdUnit](#trymatchdrhdunit) / [TryMatchIvhdUnit](#trymatchivhdunit) / [ParseMcfgTable](#parsemcfgtable) / [ParseDmarTable](#parsedmartable) / [ParseIvrsTable](#parseivrstable) / [ParseIortTable](#parseiorttable)

### Reset

```csharp
internal static void Reset()
```

Resets all parsed ACPI MCFG, DMAR, IVRS, and IORT state to empty defaults.

### GetMcfgSegment

```csharp
internal static McfgSegmentEntry* GetMcfgSegment(uint index)
```

Returns a pointer to the parsed MCFG segment entry at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based segment index below [`AcpiIommu.McfgSegmentCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |

**Returns** Pointer to the [`McfgSegmentEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-McfgSegmentEntry) record.

### GetDrhdUnit

```csharp
internal static DmarDrhdUnit* GetDrhdUnit(uint index)
```

Returns a pointer to the parsed DMAR DRHD unit at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based unit index below [`AcpiIommu.DrhdCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |

**Returns** Pointer to the [`DmarDrhdUnit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarDrhdUnit) record.

### GetRmrrRegion

```csharp
internal static DmarRmrrRegion* GetRmrrRegion(uint index)
```

Returns a pointer to the parsed DMAR RMRR region at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based region index below [`AcpiIommu.RmrrRegionCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |

**Returns** Pointer to the [`DmarRmrrRegion`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarRmrrRegion) record.

### DoesRmrrApplyToBdf

```csharp
internal static bool DoesRmrrApplyToBdf(
    DmarRmrrRegion* region,
    ushort segment,
    ushort bdf
)
```

Checks whether `region` governs PCI endpoint `bdf` on `segment`.

| Parameter | Description |
| --- | --- |
| `region` | Validated RMRR region descriptor. |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier. |

**Returns** True when the RMRR scope matches `bdf`.

### HasRmrrForBdf

```csharp
internal static bool HasRmrrForBdf(ushort segment, ushort bdf)
```

Reports whether any validated DMAR RMRR region applies to PCI endpoint `bdf` on `segment`.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier. |

**Returns** True when at least one RMRR region covers this endpoint.

### DoesIovaOverlapRmrr

```csharp
internal static bool DoesIovaOverlapRmrr(
    ushort segment,
    ushort bdf,
    ulong iovaStart,
    ulong iovaEndExclusive
)
```

Reports whether the half-open IOVA range \[`iovaStart`, `iovaEndExclusive`) overlaps any RMRR region for `bdf`.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier. |
| `iovaStart` | 4 KB-aligned inclusive start IOVA. |
| `iovaEndExclusive` | 4 KB-aligned exclusive end IOVA. |

**Returns** True when any matching RMRR region overlaps the requested IOVA range.

### GetIvhdUnit

```csharp
internal static IvrsIvhdUnit* GetIvhdUnit(uint index)
```

Returns a pointer to the parsed IVRS IVHD unit at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based unit index below [`AcpiIommu.IvhdCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |

**Returns** Pointer to the [`IvrsIvhdUnit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IvrsIvhdUnit) record.

### GetSmmuV3Unit

```csharp
internal static IortSmmuV3Unit* GetSmmuV3Unit(uint index)
```

Returns a pointer to the parsed IORT SMMUv3 unit at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based unit index below [`AcpiIommu.SmmuV3Count`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |

**Returns** Pointer to the [`IortSmmuV3Unit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IortSmmuV3Unit) record.

### GetIortPciMapping

```csharp
internal static IortPciMapping* GetIortPciMapping(uint index)
```

Returns a pointer to the parsed IORT PCI Root Complex mapping at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based mapping index below [`AcpiIommu.IortPciMappingCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu). |

**Returns** Pointer to the [`IortPciMapping`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IortPciMapping) record.

### TryMatchSmmuV3Unit

```csharp
internal static bool TryMatchSmmuV3Unit(
    ushort segment,
    ushort bdf,
    out byte unitIndex,
    out uint streamId,
    out uint itsDeviceId
)
```

Matches a PCI segment and BDF through ACPI IORT to its owning ARM SMMUv3 unit, StreamID, and downstream ITS DeviceID.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `unitIndex` | Receives the zero-based SMMUv3 unit index. |
| `streamId` | Receives the translated SMMUv3 StreamID. |
| `itsDeviceId` | Receives the translated downstream GICv3 ITS DeviceID (or `streamId` if unmapped). |

**Returns** True when an ACPI IORT PCI Root Complex mapping routes `bdf` to a valid SMMUv3 unit.

### TryResolvePciToItsDeviceId

```csharp
internal static bool TryResolvePciToItsDeviceId(
    ushort segment,
    ushort bdf,
    out uint itsDeviceId
)
```

Resolves the downstream GICv3 ITS DeviceID for PCI endpoint `bdf` on `segment` via IORT (through SMMUv3 or direct ITS).

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `itsDeviceId` | Receives the resolved ITS DeviceID. |

**Returns** True when an ACPI IORT path to a GICv3 ITS exists.

### TryRegisterSyntheticRmrr

```csharp
internal static bool TryRegisterSyntheticRmrr(
    ushort segment,
    ushort bdf,
    ulong basePhys,
    ulong limitPhys
)
```

Registers a synthetic RMRR unity-mapped region (for example Intel IGD stolen memory when BIOS omits a DMAR RMRR).

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier governed by the region. |
| `basePhys` | Inclusive physical base address. |
| `limitPhys` | Inclusive physical limit address. |

**Returns** True when the region was recorded in [`AcpiIommu._rmrrRegions`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu).

### ParseMcfgFromRsdp

```csharp
internal static bool ParseMcfgFromRsdp(ulong rsdpPhys)
```

Resets parsed state and scans only ACPI MCFG from `rsdpPhys` so callers can map ECAM uncacheable before parsing DMAR, IVRS, or IORT.

| Parameter | Description |
| --- | --- |
| `rsdpPhys` | Physical address of the verified ACPI RSDP. |

**Returns** True when RSDP and root SDT checksums were valid and scanned successfully.

### ParseIommuTablesFromRsdp

```csharp
internal static bool ParseIommuTablesFromRsdp(ulong rsdpPhys)
```

Scans ACPI DMAR, IVRS, and IORT tables from `rsdpPhys` after ECAM windows have been mapped uncacheable.

| Parameter | Description |
| --- | --- |
| `rsdpPhys` | Physical address of the verified ACPI RSDP. |

**Returns** True when RSDP and root SDT checksums were valid and scanned successfully.

### ParseFromRsdp

```csharp
internal static bool ParseFromRsdp(ulong rsdpPhys)
```

Parses MCFG, DMAR, and IVRS tables from the ACPI 2.0+ RSDP and XSDT via [`KernelPlatform.PhysToVirt`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Platform-KernelPlatform#phystovirt).

| Parameter | Description |
| --- | --- |
| `rsdpPhys` | Physical address of the verified ACPI 2.0+ RSDP. |

**Returns** True when RSDP and XSDT checksums were valid and scanned successfully.

### TryResolveEcamAddress

```csharp
internal static bool TryResolveEcamAddress(
    ushort segment,
    byte bus,
    byte dev,
    byte func,
    uint regOffset,
    out ulong ecamPhys
)
```

Resolves the physical ECAM configuration address for a PCIe segment, bus, device, function, and register offset.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bus` | PCI bus number (0..255). |
| `dev` | PCI device number (0..31). |
| `func` | PCI function number (0..7). |
| `regOffset` | Byte offset inside the 4 KB extended configuration space. |
| `ecamPhys` | Receives the resolved physical MMIO address on success. |

**Returns** True when a matching MCFG segment covers the requested PCIe address.

### TryMatchDrhdUnit

```csharp
internal static bool TryMatchDrhdUnit(
    ushort segment,
    ushort bdf,
    out byte unitIndex
)
```

Matches a PCI segment and BDF to its owning Intel VT-d DRHD unit, checking explicit device scopes before INCLUDE_PCI_ALL.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier. |
| `unitIndex` | Receives the matching zero-based DRHD unit index. |

**Returns** True if a DRHD unit governs `bdf`.

### TryMatchIvhdUnit

```csharp
internal static bool TryMatchIvhdUnit(
    ushort segment,
    ushort bdf,
    out byte unitIndex
)
```

Matches a PCI segment and BDF to its owning AMD-Vi IVHD unit, checking explicit scopes and ranges before catch-all entries.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier. |
| `unitIndex` | Receives the matching zero-based IVHD unit index. |

**Returns** True if an IVHD unit governs `bdf`.

### ParseMcfgTable

```csharp
internal static void ParseMcfgTable(byte* table, uint length)
```

Parses a validated ACPI MCFG table body into [`AcpiIommu._mcfgSegments`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu).

| Parameter | Description |
| --- | --- |
| `table` | Pointer to the MCFG header. |
| `length` | Total MCFG table byte length. |

### ParseDmarTable

```csharp
internal static void ParseDmarTable(byte* table, uint length)
```

Parses a validated ACPI DMAR table body into [`AcpiIommu._drhdUnits`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu).

| Parameter | Description |
| --- | --- |
| `table` | Pointer to the DMAR header. |
| `length` | Total DMAR table byte length. |

### ParseIvrsTable

```csharp
internal static void ParseIvrsTable(byte* table, uint length)
```

Parses a validated ACPI IVRS table body into [`AcpiIommu._ivhdUnits`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-AcpiIommu).

| Parameter | Description |
| --- | --- |
| `table` | Pointer to the IVRS header. |
| `length` | Total IVRS table byte length. |

### ParseIortTable

```csharp
internal static void ParseIortTable(byte* table, uint length)
```

Parses a validated ACPI IORT table body into SMMUv3 units and PCI Root Complex ID mappings.

| Parameter | Description |
| --- | --- |
| `table` | Pointer to the IORT header. |
| `length` | Total IORT table byte length. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_mcfgSegments` | `McfgStorage` | Static storage for parsed MCFG segments. |
| `_drhdUnits` | `DmarDrhdStorage` | Static storage for parsed DMAR DRHD units. |
| `_rmrrRegions` | `DmarRmrrStorage` | Static storage for parsed DMAR RMRR regions. |
| `_ivhdUnits` | `IvrsIvhdStorage` | Static storage for parsed IVRS IVHD units. |
| `_smmuV3Units` | `IortSmmuV3Storage` | Static storage for parsed IORT SMMUv3 units. |
| `_iortPciMappings` | `IortPciMappingStorage` | Static storage for parsed IORT PCI Root Complex ID mappings. |

### TryResolveDmarEndpointPath

```csharp
private static bool TryResolveDmarEndpointPath(
    ushort segment,
    byte* table,
    uint scopeOff,
    byte scopeLen,
    out ushort outBdf
)
```

Walks a DMAR Device Scope Type 1 PCI Endpoint path (including multi-hop PCIe bridges via ECAM) to resolve the leaf endpoint BDF.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `table` | Pointer to the DMAR table base. |
| `scopeOff` | Byte offset of the Device Scope header. |
| `scopeLen` | Total byte length of the Device Scope structure (at least 8). |
| `outBdf` | Receives the resolved leaf 16-bit PCI BDF on success. |

**Returns** True when the endpoint path resolved cleanly.

### TryResolveDmarBridgeRange

```csharp
private static bool TryResolveDmarBridgeRange(
    ushort segment,
    byte* table,
    uint scopeOff,
    byte scopeLen,
    out ushort outBusRange
)
```

Walks a DMAR Device Scope Type 2 PCI Sub-hierarchy bridge path via ECAM and validates a non-zero subordinate bus window.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `table` | Pointer to the DMAR table base. |
| `scopeOff` | Byte offset of the Device Scope header. |
| `scopeLen` | Total byte length of the Device Scope structure (at least 8). |
| `outBusRange` | Receives the packed (subordinate &lt;&lt; 8) \| secondary bus range when valid. |

**Returns** True when ECAM returned a valid populated secondary-to-subordinate bus range.
