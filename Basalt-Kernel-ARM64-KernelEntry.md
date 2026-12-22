[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.KernelEntry`

**Declared access** `internal`

Implements the UEFI EfiMain entry point, higher-half pivot, SMP and IOMMU bring-up, and Ring-3 root task handoff.

## Internal members

### EfiMain

```csharp
internal static ulong EfiMain(void* imageHandle, EfiSystemTable* systemTable)
```

Primary UEFI PE32+ entry point for BOOTX64.EFI executing early firmware handoff and higher-half transition.

| Parameter | Description |
| --- | --- |
| `imageHandle` | Firmware handle identifying the loaded EFI image. |
| `systemTable` | Firmware pointer to the UEFI System Table. |

**Returns** Zero on normal exit (never reached after pivoting to higher half).

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `AllocateAnyPages` | `uint` | UEFI AllocatePages mode allocating any available physical address. |
| `AllocateMaxAddress` | `uint` | UEFI AllocatePages mode requesting pages at or below the supplied physical address ceiling. |
| `EfiLoaderData` | `uint` | UEFI memory type preserved across ExitBootServices as non-conventional loader data. |
| `EfiBufferTooSmall` | `ulong` | UEFI status code indicating the supplied memory-map buffer was too small. |
| `_bootConfig` | `BootConfig` | Parsed boot configuration preserved across the permanent higher-half stack pivot. |
| `_savedMapPhys` | `ulong` | Physical address of the dynamically allocated UEFI memory-map EfiLoaderData buffer. |
| `_savedMapPages` | `ulong` | Number of 4 KB pages backing [`KernelEntry._savedMapPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-KernelEntry). |
| `_savedMapSize` | `nuint` | Captured UEFI memory map valid byte length preserved for SMP low-memory trampoline selection. |
| `_savedDescSize` | `nuint` | Captured UEFI memory descriptor stride preserved for SMP low-memory trampoline selection. |

### ExitUefiBootServices

```csharp
private static bool ExitUefiBootServices(
    void* imageHandle,
    EfiSystemTable* systemTable,
    out ulong mapPhys,
    out ulong mapPages,
    out nuint mapSize,
    out nuint descriptorSize
)
```

Dynamically sizes an EfiLoaderData buffer and retries GetMemoryMap and ExitBootServices until firmware relinquishes platform ownership.

| Parameter | Description |
| --- | --- |
| `imageHandle` | UEFI image handle passed to EfiMain. |
| `systemTable` | UEFI system table passed to EfiMain. |
| `mapPhys` | Receives the 4 KB-aligned physical address of the memory-map buffer. |
| `mapPages` | Receives the count of 4 KB pages allocated for the memory-map buffer. |
| `mapSize` | Receives the valid byte length of the captured memory map. |
| `descriptorSize` | Receives the stride in bytes of each descriptor entry. |

**Returns** True once ExitBootServices succeeds.

### HigherHalfContinue

```csharp
private static void HigherHalfContinue()
```

Higher-half kernel continuation invoked permanently on a higher-half stack with zero low-half return frames.
