[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Platform.AcpiS5Config`

**Declared access** `internal`

Captures parsed ACPI FADT and DSDT \\_S5_ parameters required for hardware S5 soft power-off.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Valid` | `bool` | True when a valid FADT and DSDT \\_S5_ package were parsed. |
| `HwReduced` | `bool` | True when FADT Flags bit 20 indicates HW-Reduced ACPI using SLEEP_CONTROL_REG. |
| `SleepControlSpace` | `byte` | ACPI Generic Address Structure space ID for HW-Reduced SLEEP_CONTROL_REG (0=MMIO, 1=System I/O). |
| `SlpTypA` | `byte` | 3-bit SLP_TYPa value parsed from DSDT \\_S5_ element 0. |
| `SlpTypB` | `byte` | 3-bit SLP_TYPb value parsed from DSDT \\_S5_ element 1 (or matching [`AcpiS5Config.SlpTypA`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Platform-AcpiS5Config)). |
| `Pm1aCntPort` | `ushort` | 16-bit x86 System I/O port for PM1a_CNT_BLK (or X_PM1a_CNT_BLK override). |
| `Pm1bCntPort` | `ushort` | Optional 16-bit x86 System I/O port for PM1b_CNT_BLK (or 0 if absent). |
| `SleepControlAddr` | `ulong` | Physical MMIO or I/O address of HW-Reduced SLEEP_CONTROL_REG. |
