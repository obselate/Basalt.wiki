[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.Arm64SmpBoot`

**Declared access** `internal`

Brings secondary ARM64 processors online in permanent higher-half EL1h mode via ACPI MADT and PSCI CPU_ON.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `IsInitialized` | `bool` | True once ARM64 SMP bring-up has completed. |

### InitializeSmp

```csharp
internal static bool InitializeSmp(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize
)
```

Parses ACPI MADT/FADT/GTDT, initializes GICv3 on BSP, and powers on all secondary ARM64 CPUs via PSCI.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes (unused on ARM64 PSCI bring-up). |
| `memMapSize` | Captured UEFI memory map length. |
| `descriptorSize` | Captured UEFI memory descriptor stride. |

**Returns** True when every discovered logical processor is online.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `PsciCpuOn64` | `ulong` | PSCI 0.2+ 64-bit CPU_ON function identifier. |
| `_apOnlineFlag` | `uint` | Synchronization flag written by each booting AP once it reaches permanent higher-half execution. |

### BringUpAllAps

```csharp
private static bool BringUpAllAps()
```

Temporarily maps the AP entry trampoline page in L0\[0..255\], starts every AP via PSCI CPU_ON, and reclaims temporary tables.

**Returns** True when all secondary CPUs signaled online in higher half.

### WaitForApOnline

```csharp
private static bool WaitForApOnline(ulong timeoutMicros)
```

Spins up to `timeoutMicros` waiting for the booting AP to set [`Arm64SmpBoot._apOnlineFlag`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-Arm64SmpBoot).

| Parameter | Description |
| --- | --- |
| `timeoutMicros` | Maximum wait duration in microseconds. |

**Returns** True once the AP signaled higher-half readiness.

### ApEntry

```csharp
private static void ApEntry(uint cpuId)
```

Higher-half 64-bit C# entry point invoked by each ARM64 secondary processor from AsmApEntry.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier assigned by the BSP. |
