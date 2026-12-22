[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.ClockCalibrationSource`

**Declared access** `internal`

Identifies the hardware or firmware source that calibrated the Time Stamp Counter frequency.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `FallbackConstant` | `ClockCalibrationSource` | Fallback constant used only when all CPUID and ACPI PM Timer calibration probes fail. |
| `HypervisorCpuid` | `ClockCalibrationSource` | Hypervisor timing leaf CPUID 0x40000010. |
| `CpuidLeaf15` | `ClockCalibrationSource` | Intel architectural crystal ratio leaf CPUID 0x15. |
| `CpuidLeaf16` | `ClockCalibrationSource` | Processor base frequency leaf CPUID 0x16. |
| `AcpiPmTimer` | `ClockCalibrationSource` | Measured directly against the 3.579545 MHz ACPI FADT PM Timer. |
