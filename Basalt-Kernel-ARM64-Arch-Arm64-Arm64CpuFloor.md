[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.Arm64CpuFloor`

**Declared access** `internal`

Verifies the baseline ARMv8.0-A 64-bit hardware floor (4 KB granule, Generic Timer, GICv3) and ACPI 2.0+ RSDP.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `AcpiRsdpPhys` | `ulong` | Physical address of the verified ACPI 2.0+ RSDP captured from the UEFI Configuration Table. |
| `SupportedIpsCode` | `ulong` | Maximum physical address range encoding decoded from ID_AA64MMFR0_EL1.PARange (clamped to 5 = 48-bit). |
| `HasGicSysRegs` | `bool` | True when ID_AA64PFR0_EL1 reports a GICv3/v4 system register CPU interface. |
| `HasRndr` | `bool` | True when ID_AA64ISAR0_EL1\[63:60\] reports ARMv8.5-RNG (FEAT_RNG) RNDR support. |
| `HasAes` | `bool` | True when ID_AA64ISAR0_EL1\[7:4\] reports ARMv8 FEAT_AES support. |
| `HasPmull` | `bool` | True when ID_AA64ISAR0_EL1\[7:4\] reports ARMv8 FEAT_PMULL support. |
| `HasSha2` | `bool` | True when ID_AA64ISAR0_EL1\[15:12\] reports ARMv8 FEAT_SHA256 support. |
| `HasSha512` | `bool` | True when ID_AA64ISAR0_EL1\[15:12\] reports ARMv8.2 FEAT_SHA512 support. |
| `HasSha3` | `bool` | True when ID_AA64ISAR0_EL1\[35:32\] reports ARMv8.2 FEAT_SHA3 support. |
| `Has16BitAsid` | `bool` | True when ID_AA64MMFR0_EL1\[7:4\] reports 16-bit ASID support (0b0010), false for 8-bit ASIDs. |

### VerifyArm64Floor

```csharp
internal static bool VerifyArm64Floor()
```

Verifies ARMv8.0-A 4 KB granule support and probes physical address width and GIC system registers.

**Returns** True when the processor satisfies the ARMv8.0-A 64-bit baseline floor.

### VerifyAcpiRsdp

```csharp
internal static bool VerifyAcpiRsdp(EfiSystemTable* systemTable)
```

Locates and validates the ACPI 2.0+ RSDP in the UEFI System Configuration Table and probes SPCR early.

| Parameter | Description |
| --- | --- |
| `systemTable` | UEFI System Table pointer. |

**Returns** True when a valid checksum-verified ACPI RSDP was found.
