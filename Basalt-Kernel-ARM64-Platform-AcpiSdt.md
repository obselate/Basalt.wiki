[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Platform.AcpiSdt`

**Declared access** `internal`

Provides architecture-neutral ACPI RSDP, XSDT, RSDT, and table checksum helpers.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `RsdpSignature` | `ulong` | ACPI RSDP 8-byte signature ("RSD PTR "). |
| `XsdtSignature` | `uint` | ACPI XSDT 4-byte signature ("XSDT"). |
| `RsdtSignature` | `uint` | ACPI 1.0 RSDT 4-byte signature ("RSDT"). |
| `MadtSignature` | `uint` | ACPI MADT 4-byte signature ("APIC"). |
| `FadtSignature` | `uint` | ACPI FADT 4-byte signature ("FACP"). |
| `SpcrSignature` | `uint` | ACPI SPCR 4-byte signature ("SPCR"). |

[ReadU16Le](#readu16le) / [ReadU32Le](#readu32le) / [ReadU64Le](#readu64le) / [VerifyChecksum](#verifychecksum) / [TryResolveRootSdt](#tryresolverootsdt)

### ReadU16Le

```csharp
internal static ushort ReadU16Le(byte* ptr)
```

Reads an unaligned 16-bit little-endian integer from a packed ACPI byte buffer.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to the first byte of the 16-bit value. |

**Returns** Decoded 16-bit unsigned integer.

### ReadU32Le

```csharp
internal static uint ReadU32Le(byte* ptr)
```

Reads an unaligned 32-bit little-endian integer from a packed ACPI byte buffer.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to the first byte of the 32-bit value. |

**Returns** Decoded 32-bit unsigned integer.

### ReadU64Le

```csharp
internal static ulong ReadU64Le(byte* ptr)
```

Reads an unaligned 64-bit little-endian integer from a packed ACPI byte buffer.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to the first byte of the 64-bit value. |

**Returns** Decoded 64-bit unsigned integer.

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
