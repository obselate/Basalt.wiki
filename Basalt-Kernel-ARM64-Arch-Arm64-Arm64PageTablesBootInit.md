[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.Arm64PageTablesBootInit`

**Declared access** `internal`

Constructs the higher-half ARM64 VMSAv8-64 kernel map, rebases PE32+ relocations, and activates EL1 paging.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `AppliedRelocationCount` | `ulong` | Count of PE32+ DIR64 relocations applied to BOOTAA64.EFI prior to higher-half pivot. |
| `ActiveTcrEl1` | `ulong` | Encoded TCR_EL1 value cached for secondary-CPU PSCI bring-up. |
| `ActiveSctlrEl1` | `ulong` | Encoded SCTLR_EL1 value cached for secondary-CPU PSCI bring-up. |

### PrepareHigherHalfAndActivate

```csharp
internal static bool PrepareHigherHalfAndActivate(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize,
    out ulong appliedRelocs
)
```

Builds higher-half W^X VMSAv8-64 tables, applies PE32+ DIR64 relocations, and activates EL1h paging.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `memMapSize` | Valid byte length of `memMapBuffer`. |
| `descriptorSize` | Stride in bytes between consecutive UEFI descriptors. |
| `appliedRelocs` | Receives the count of applied DIR64 relocations. |

**Returns** True when higher-half activation and W^X auditing succeeded.

## Private members

### ApplyKernelHigherHalfRelocations

```csharp
private static ulong ApplyKernelHigherHalfRelocations(
    ulong imageBase,
    byte* peHeader
)
```

Rebases all PE32+ IMAGE_REL_BASED_DIR64 entries in BOOTAA64.EFI through the higher-half direct map.

| Parameter | Description |
| --- | --- |
| `imageBase` | Physical load base of BOOTAA64.EFI. |
| `peHeader` | Higher-half pointer to the PE signature header. |

**Returns** Count of DIR64 relocations applied.
