[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Platform.AcpiFadtS5`

**Declared access** `internal`

Parses ACPI FADT (FACP) and DSDT AML \\_S5_ objects without heap allocations to support clean hardware S5 soft-off.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `DsdtSignature` | `uint` | ACPI DSDT 4-byte ASCII signature ("DSDT"). |
| `Current` | `AcpiS5Config` | Active platform ACPI S5 configuration discovered at boot. |

### ParseFromRsdp

```csharp
internal static bool ParseFromRsdp(ulong rsdpPhys)
```

Resolves ACPI XSDT or RSDT from `rsdpPhys`, locates FACP and DSDT, and caches [`AcpiFadtS5.Current`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Platform-AcpiFadtS5).

| Parameter | Description |
| --- | --- |
| `rsdpPhys` | Physical address of the verified ACPI RSDP. |

**Returns** True when a valid S5 power-off descriptor was parsed.

### TryParseFadtAndDsdt

```csharp
internal static bool TryParseFadtAndDsdt(
    byte* fadt,
    uint fadtLen,
    byte* dsdt,
    uint dsdtLen,
    out AcpiS5Config config
)
```

Validates raw ACPI FADT (FACP) and DSDT byte buffers and extracts PM1a/PM1b or HW-Reduced S5 power-off parameters.

| Parameter | Description |
| --- | --- |
| `fadt` | Pointer to the ACPI FACP table. |
| `fadtLen` | Total byte length of `fadt`. |
| `dsdt` | Pointer to the ACPI DSDT table. |
| `dsdtLen` | Total byte length of `dsdt`. |
| `config` | Receives the validated [`AcpiS5Config`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Platform-AcpiS5Config). |

**Returns** True when both tables passed signature and checksum checks and yielded valid S5 parameters.

### TryExtractDsdtS5SleepTypes

```csharp
internal static bool TryExtractDsdtS5SleepTypes(
    byte* dsdt,
    uint dsdtLen,
    out byte slpTypA,
    out byte slpTypB
)
```

Scans a validated DSDT AML bytecode stream for NameOp + optional RootChar + "_S5_" + PackageOp to extract SLP_TYPa and SLP_TYPb.

| Parameter | Description |
| --- | --- |
| `dsdt` | Pointer to validated DSDT bytes. |
| `dsdtLen` | Total byte length of `dsdt`. |
| `slpTypA` | Receives 3-bit SLP_TYPa value. |
| `slpTypB` | Receives 3-bit SLP_TYPb value. |

**Returns** True when a structurally valid \\_S5_ AML package was decoded within bounds.

## Private members

### TryDecodeAmlPkgLength

```csharp
private static bool TryDecodeAmlPkgLength(
    byte* buf,
    uint bufLen,
    ref uint pos,
    out uint pkgEnd
)
```

Decodes an ACPI AML 1-to-4-byte PkgLength field and computes its exclusive end offset inside `bufLen`.

| Parameter | Description |
| --- | --- |
| `buf` | DSDT byte buffer. |
| `bufLen` | Total byte length of `buf`. |
| `pos` | Offset pointing at the PkgLength lead byte, advanced past the encoded length bytes on success. |
| `pkgEnd` | Receives exclusive byte offset where the package terminates. |

**Returns** True when PkgLength decoded cleanly within `bufLen`.

### TryDecodeAmlInteger

```csharp
private static bool TryDecodeAmlInteger(
    byte* buf,
    uint limit,
    ref uint pos,
    out ulong value
)
```

Decodes one AML integer constant (ZeroOp, OneOp, OnesOp, BytePrefix, WordPrefix, or DwordPrefix) within `limit`.

| Parameter | Description |
| --- | --- |
| `buf` | DSDT byte buffer. |
| `limit` | Exclusive byte end bound of the enclosing package. |
| `pos` | Current read cursor advanced past the integer object on success. |
| `value` | Receives decoded integer value. |

**Returns** True when a valid AML integer object was decoded.
