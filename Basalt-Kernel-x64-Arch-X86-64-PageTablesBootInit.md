[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.PageTablesBootInit`

**Declared access** `internal`

Constructs the higher-half W^X PML4 hierarchy, relocates PE32+ DIR64 pointers, and enables CPU security controls.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `AppliedRelocationCount` | `ulong` | Total count of PE32+ DIR64 pointers rebased to [`PageTables.HigherHalfBase`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables). |

### PrepareHigherHalfAndActivate

```csharp
internal static bool PrepareHigherHalfAndActivate(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize,
    out ulong appliedRelocs
)
```

Builds temporary lower-half plus permanent higher-half W^X tables across all discovered RAM up to 64 TB, loads CR3, rebases PE32+ DIR64 fixups, and enables supported CR0/CR4/XSAVE controls.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `memMapSize` | Valid byte length of `memMapBuffer`. |
| `descriptorSize` | Stride in bytes between consecutive [`EfiMemoryDescriptor`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Uefi-EfiMemoryDescriptor) records. |
| `appliedRelocs` | Receives the exact count of rebased DIR64 image pointers. |

**Returns** True if all W^X, relocation, higher-half direct-map, and extended state checks succeed.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ImageScnMemExecute` | `uint` | PE32+ section characteristic bit marking executable code. |
| `ImageScnMemWrite` | `uint` | PE32+ section characteristic bit marking writable data. |
| `ImageRelBasedDir64` | `ushort` | PE32+ base relocation type indicating a 64-bit absolute virtual address fixup. |
| `MsrEfer` | `uint` | Model-Specific Register address for IA32_EFER. |
| `EferSce` | `ulong` | IA32_EFER Syscall Enable bit (bit 0). |
| `EferNxe` | `ulong` | IA32_EFER No-Execute Enable bit (bit 11). |
| `Cr0Wp` | `ulong` | CR0 Write Protect bit enforcing read-only pages in Ring 0 (bit 16). |
| `Cr4Pge` | `ulong` | CR4 Page Global Enable bit cleared consistently across BSP and APs (bit 7). |

### MapHigherHalfRange2M

```csharp
private static void MapHigherHalfRange2M(
    ulong startPhys,
    ulong endPhys,
    ulong alreadyMappedLimit,
    ulong flags
)
```

Maps all 2 MB physical pages in \[`startPhys`, `endPhys`) above `alreadyMappedLimit` into the higher-half direct map.

| Parameter | Description |
| --- | --- |
| `startPhys` | Inclusive physical start address. |
| `endPhys` | Exclusive physical end address. |
| `alreadyMappedLimit` | Lower physical address already mapped in the higher half. |
| `flags` | 2 MB leaf page flags. |

### EnsureDualMapped2M

```csharp
private static void EnsureDualMapped2M(
    ulong startPhys,
    ulong endPhys,
    ulong mapLimit,
    ulong flags
)
```

Ensures any 2 MB physical pages in \[`startPhys`, `endPhys`) above `mapLimit` are mapped in both lower and higher halves.

| Parameter | Description |
| --- | --- |
| `startPhys` | Inclusive physical start address. |
| `endPhys` | Exclusive physical end address. |
| `mapLimit` | Upper physical address already identity and direct mapped. |
| `flags` | 2 MB leaf page flags. |
