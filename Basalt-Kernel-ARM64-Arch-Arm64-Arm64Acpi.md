[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.Arm64Acpi`

**Declared access** `internal`

Parses ARM64 ACPI MADT (GICC/GICD/GICR/GITS), GTDT, FADT (PSCI conduit), and SPCR (PL011 UART) tables.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxCpus` | `int` | Maximum number of logical CPUs tracked across ACPI MADT GICC entries. |
| `MadtSignature` | `uint` | ACPI MADT signature ("APIC"). |
| `FadtSignature` | `uint` | ACPI FADT signature ("FACP"). |
| `GtdtSignature` | `uint` | ACPI GTDT signature ("GTDT"). |
| `SpcrSignature` | `uint` | ACPI SPCR signature ("SPCR"). |
| `DefaultEl1PhysTimerGsiv` | `uint` | Default ARM Non-Secure EL1 physical timer PPI (INTID 30). |
| `DiscoveredCpuCount` | `uint` | Number of enabled logical CPUs stored in [`Arm64Acpi._cpuMpidrs`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-Arm64Acpi) (at least 1, capped at [`Arm64Acpi.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-Arm64Acpi)). |
| `TotalEnabledCpuCount` | `uint` | Total count of enabled GICC entries reported by MADT before capping to [`Arm64Acpi.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-Arm64Acpi). |
| `BspMpidr` | `ulong` | BSP 64-bit MPIDR affinity value (masked to Aff3:Aff2:Aff1:Aff0). |
| `GicdBasePhys` | `ulong` | Physical base address of the GICv3 Distributor (GICD). |
| `GicrBasePhys` | `ulong` | Physical base address of the GICv3 Redistributor discovery window (GICR). |
| `GicrLengthBytes` | `uint` | Byte length of the GICv3 Redistributor discovery window. |
| `GitsBasePhys` | `ulong` | Physical base address of the primary GICv3 ITS (GITS), or 0 if absent. |
| `GitsId` | `uint` | Identifier of the primary GICv3 ITS block. |
| `El1PhysTimerGsiv` | `uint` | Non-Secure EL1 physical timer interrupt ID from GTDT (defaults to 30). |
| `PsciCompliant` | `bool` | True when ACPI FADT advertises PSCI 0.2+ compliance. |
| `PsciUseHvc` | `bool` | True when ACPI FADT specifies HVC #0 as the PSCI conduit rather than SMC #0. |
| `SpcrUartBasePhys` | `ulong` | Physical base address of a PL011 or SBSA UART discovered in ACPI SPCR, or 0. |

### MaskMpidrAffinity

```csharp
internal static ulong MaskMpidrAffinity(ulong rawMpidr)
```

Masks raw MPIDR_EL1 to architectural affinity fields Aff3\[39:32\], Aff2\[23:16\], Aff1\[15:8\], Aff0\[7:0\].

| Parameter | Description |
| --- | --- |
| `rawMpidr` | Raw MPIDR_EL1 register value. |

**Returns** Canonical affinity-only MPIDR value.

### GetCpuMpidr

```csharp
internal static ulong GetCpuMpidr(uint cpuId)
```

Returns the discovered 64-bit MPIDR affinity for zero-based `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor index. |

**Returns** Canonical MPIDR affinity value.

### ParseSpcrEarly

```csharp
internal static void ParseSpcrEarly(ulong rsdpPhys)
```

Scans ACPI SPCR early before ExitBootServices to adopt the firmware PL011 base address when present.

| Parameter | Description |
| --- | --- |
| `rsdpPhys` | Physical address of the validated ACPI RSDP. |

### ParseFromRsdp

```csharp
internal static bool ParseFromRsdp(ulong rsdpPhys, ulong bspRawMpidr)
```

Parses ACPI MADT, FADT, GTDT, and SPCR from `rsdpPhys` in higher-half mode.

| Parameter | Description |
| --- | --- |
| `rsdpPhys` | Physical address of the validated ACPI RSDP. |
| `bspRawMpidr` | Raw MPIDR_EL1 read on the boot processor. |

**Returns** True when MADT and GICv3 base addresses were parsed cleanly.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_cpuMpidrs` | `Arm64MpidrStorage` | Static storage holding discovered MPIDR affinities. |

### ParseMadt

```csharp
private static void ParseMadt(byte* table, uint length)
```

Decodes MADT GICC, GICD, GICR, and GITS subtables.

| Parameter | Description |
| --- | --- |
| `table` | Pointer to the validated MADT table. |
| `length` | Total MADT table length in bytes. |
