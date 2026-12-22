[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.BootConfig`

**Declared access** `internal`

Holds parsed runtime boot parameters selecting the root Ring-3 image, profile, seed, and auto-halt policy.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `RootImageTag` | `ulong` | Little-endian 8-byte ASCII image tag of the root Ring-3 PE32+ image to launch. |
| `Seed` | `ulong` | Deterministic 64-bit boot seed forwarded to the root Ring-3 task. |
| `Profile` | `uint` | Numeric boot profile identifier forwarded to the root Ring-3 task. |
| `AutoHalt` | `byte` | Completion action mode: 0 for interactive stay-up, 1 for halt after bounded profile execution, or 2 for hardware reboot on clean pass. |
| `AutoHaltExplicit` | `byte` | Non-zero when [`BootConfig.AutoHalt`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-BootConfig) was explicitly set by a boot option token. |
| `Source` | `BootConfigSource` | Indicates the highest-precedence source that configured these values. |
| `HardwareCompat` | `byte` | Non-zero when read-only hardware compatibility profile (profile=hwcheck) is active. |
| `ForceKpti` | `byte` | KPTI policy override: 0 for automatic CPUID RDCL_NO detection, 1 to force KPTI enabled on x86_64. |
