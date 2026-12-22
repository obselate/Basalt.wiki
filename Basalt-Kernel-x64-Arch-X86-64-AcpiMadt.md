[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.AcpiMadt`

**Declared access** `internal`

Parses static ACPI XSDT or 32-bit RSDT, MADT (APIC), and FADT (FACP) tables without dynamic allocations.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxCpus` | `int` | Maximum number of logical processors captured from MADT. |
| `RsdpSignature` | `ulong` | ACPI RSDP 8-byte signature ("RSD PTR "). |
| `XsdtSignature` | `uint` | ACPI XSDT 4-byte signature ("XSDT"). |
| `RsdtSignature` | `uint` | ACPI 1.0 RSDT 4-byte signature ("RSDT"). |
| `MadtSignature` | `uint` | ACPI MADT 4-byte signature ("APIC"). |
| `FadtSignature` | `uint` | ACPI FADT 4-byte signature ("FACP"). |
| `LocalApicPhysAddr` | `ulong` | Physical base address of the Local APIC MMIO registers reported by MADT. |
| `DiscoveredCpuCount` | `uint` | Total number of enabled logical CPUs stored in [`AcpiMadt.CpuApicIds`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-AcpiMadt) (at least 1, capped at [`AcpiMadt.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-AcpiMadt)). |
| `TotalEnabledCpuCount` | `uint` | Total number of enabled logical CPUs reported by MADT before clamping to [`AcpiMadt.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-AcpiMadt). |
| `BspApicId` | `uint` | Hardware Local APIC identifier of the Bootstrap Processor stored in slot 0. |
| `PmTimerPort` | `ushort` | Optional ACPI FADT 3.579545 MHz PM Timer I/O port address, or 0 if absent. |
| `PmTimerIs32Bit` | `bool` | True when the ACPI FADT PM Timer counter is 32-bit wide rather than 24-bit. |
| `HwReducedAcpi` | `bool` | True when FADT bit 20 advertises HW-Reduced ACPI (no legacy PM Timer or fixed-hardware registers). |
| `ResetRegSupported` | `bool` | True when FADT bit 10 advertises an ACPI RESET_REG system reset register. |
| `ResetRegSpace` | `byte` | ACPI Generic Address Structure space ID for RESET_REG (0 for MMIO, 1 for System I/O). |
| `ResetValue` | `byte` | Byte value written to [`AcpiMadt.ResetRegAddr`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-AcpiMadt) to trigger a hardware reset. |
| `ResetRegAddr` | `ulong` | Physical MMIO address or I/O port address of ACPI FADT RESET_REG. |
| `HasX2ApicEntries` | `bool` | True when MADT contained at least one Type 9 Processor Local x2APIC entry. |
| `CpuApicIds` | `CpuApicIdStorage` | Ordered table of enabled hardware APIC IDs with BSP in index 0. |

[VerifyChecksum](#verifychecksum) / [GetApicId](#getapicid) / [SyncBspApicId](#syncbspapicid) / [TryResolveRootSdt](#tryresolverootsdt) / [ParseFromRsdp](#parsefromrsdp)

### VerifyChecksum

```csharp
internal static bool VerifyChecksum(byte* ptr, uint length)
```

Verifies that the sum of `length` bytes at `ptr` equals 0 modulo 256.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to the first byte of the ACPI structure. |
| `length` | Byte length to sum. |

**Returns** True when the checksum byte sum equals zero.

### GetApicId

```csharp
internal static uint GetApicId(uint cpuId)
```

Returns the discovered hardware APIC ID for logical processor `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical Basalt CPU index. |

**Returns** The hardware Local APIC identifier.

### SyncBspApicId

```csharp
internal static void SyncBspApicId(uint actualBspApicId)
```

Replaces the BSP APIC ID in slot 0 and compacts out any duplicate slot if hardware x2APIC ID differs from initial CPUID.

| Parameter | Description |
| --- | --- |
| `actualBspApicId` | Authoritative hardware Local APIC ID read from the BSP. |

### TryResolveRootSdt

```csharp
internal static bool TryResolveRootSdt(
    ulong rsdpPhys,
    out byte* entriesPtr,
    out uint entryCount,
    out bool is64Bit
)
```

Resolves the ACPI root table (64-bit XSDT preferred, 32-bit RSDT fallback) from `rsdpPhys`.

| Parameter | Description |
| --- | --- |
| `rsdpPhys` | Physical address of the ACPI RSDP. |
| `entriesPtr` | Receives pointer to the entry pointer array following the 36-byte SDT header. |
| `entryCount` | Receives number of table pointers in the root SDT. |
| `is64Bit` | True when `entriesPtr` contains 64-bit XSDT pointers, or false for 32-bit RSDT pointers. |

**Returns** True when RSDP and root SDT signatures and checksums are valid.

### ParseFromRsdp

```csharp
internal static bool ParseFromRsdp(ulong rsdpPhys, uint bspApicId)
```

Parses ACPI RSDP, XSDT or RSDT, MADT, and FADT tables from physical RAM via [`KernelPlatform.PhysToVirt`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Platform-KernelPlatform#phystovirt).

| Parameter | Description |
| --- | --- |
| `rsdpPhys` | Physical address of the verified ACPI RSDP. |
| `bspApicId` | Bootstrap Processor hardware Local APIC ID. |

**Returns** True when a valid MADT with at least one enabled processor was parsed.

## Private members

### ParseMadtTable

```csharp
private static bool ParseMadtTable(byte* madt, uint length, uint bspApicId)
```

Parses a validated MADT table body to extract the Local APIC base and enabled processor APIC IDs.

| Parameter | Description |
| --- | --- |
| `madt` | Virtual pointer to the MADT header. |
| `length` | Total byte length of the MADT table. |
| `bspApicId` | Bootstrap Processor Local APIC ID placed at index 0. |

**Returns** True when the MADT checksum and structure are valid.

### ParseFadtPmTimer

```csharp
private static void ParseFadtPmTimer(byte* fadt, uint length)
```

Extracts the ACPI 2.0+ PM Timer I/O port and width flag from a validated FADT table.

| Parameter | Description |
| --- | --- |
| `fadt` | Virtual pointer to the FADT header. |
| `length` | Total byte length of the FADT table. |

### AddUniqueApicId

```csharp
private static void AddUniqueApicId(uint apicId)
```

Appends `apicId` to [`AcpiMadt.CpuApicIds`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-AcpiMadt) if not already recorded and capacity remains.

| Parameter | Description |
| --- | --- |
| `apicId` | Enabled hardware Local APIC identifier. |
