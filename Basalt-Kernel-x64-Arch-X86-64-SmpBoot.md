[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.SmpBoot`

**Declared access** `internal`

Coordinates ACPI MADT discovery, Local APIC setup, and INIT-SIPI-SIPI Application Processor bring-up.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `IsInitialized` | `bool` | Tracks whether SMP initialization has already completed during this boot. |

### InitializeSmp

```csharp
internal static bool InitializeSmp(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize
)
```

Parses MADT, initializes BSP Local APIC and clocks, and brings all discovered APs online in higher half.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map buffer used to choose a safe low-memory startup page. |
| `memMapSize` | Valid byte size of `memMapBuffer`. |
| `descriptorSize` | Byte stride of each [`EfiMemoryDescriptor`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Uefi-EfiMemoryDescriptor) entry. |

**Returns** True when MADT, Local APIC, and all discovered processors are online.

### SelectTrampolinePage

```csharp
internal static ulong SelectTrampolinePage(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize
)
```

Selects a 4 KB-aligned low-memory page in \[0x8000, 0x9F000) for the real-mode AP startup trampoline (preferring Conventional Memory, falling back to reclaimable UEFI Loader/BootServices types).

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `memMapSize` | Valid byte length of the memory map. |
| `descriptorSize` | Stride of each descriptor in bytes. |

**Returns** 4 KB-aligned low physical address below 1 MB, or 0 if no usable page is available.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `Cr0Wp` | `ulong` | CR0 Write Protect bit enforced on every AP (bit 16). |
| `Cr4Pae` | `ulong` | CR4 Physical Address Extension bit enforced on every AP (bit 5). |
| `_apOnlineFlag` | `uint` | Synchronization flag set to 1 by each Application Processor once fully online in higher half. |

### BringUpAllAps

```csharp
private static bool BringUpAllAps(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize
)
```

Maps a temporary low-memory startup trampoline, starts every AP via INIT-SIPI-SIPI, restores memory, and clears PML4\[0\].

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `memMapSize` | Valid byte length of the memory map. |
| `descriptorSize` | Stride of each descriptor in bytes. |

**Returns** True when every discovered AP signaled higher-half online completion.

### WaitForApOnline

```csharp
private static bool WaitForApOnline(ulong timeoutMicros)
```

Spins up to `timeoutMicros` waiting for the booting AP to set [`SmpBoot._apOnlineFlag`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SmpBoot).

| Parameter | Description |
| --- | --- |
| `timeoutMicros` | Maximum wait time in microseconds. |

**Returns** True once the AP signaled higher-half readiness.

### ApEntry

```csharp
private static void ApEntry(uint cpuId)
```

Higher-half 64-bit C# entry point invoked by each Application Processor from the startup trampoline.

| Parameter | Description |
| --- | --- |
| `cpuId` | Logical processor identifier assigned by the BSP. |
