[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.PeImageLoader`

**Declared access** `internal`

Validates and loads multi-section PE32+ executables into isolated Ring-3 tasks via W^X Virtual Memory Objects.

## Internal members

### LoadPe32Plus

```csharp
internal static KernelStatus LoadPe32Plus(
    TaskControlBlock* task,
    byte* imageBytes,
    nuint imageLength,
    ulong targetBaseOverride,
    out ulong entryRip,
    out ulong loadedBase
)
```

Parses a PE32+ image, enforces strict W^X, allocates per-section VMOs, applies DIR64 relocations, and maps sections into `task`.

| Parameter | Description |
| --- | --- |
| `task` | Target Ring-3 task receiving the mapped PE32+ sections. |
| `imageBytes` | Pointer to the raw PE32+ file image bytes. |
| `imageLength` | Total length in bytes of `imageBytes`. |
| `targetBaseOverride` | Optional page-aligned load base overriding the PE preferred ImageBase, or 0 to use the preferred base. |
| `entryRip` | Receives the resolved Ring-3 entry point virtual address on success. |
| `loadedBase` | Receives the resolved Ring-3 image base virtual address on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `DosMagic` | `ushort` | PE32+ DOS header magic signature (MZ). |
| `PeSignature` | `uint` | PE32+ NT header signature (PE\\0\\0). |
| `OptionalMagicPe32Plus` | `ushort` | PE32+ optional header magic value. |
| `ImageScnMemDiscardable` | `uint` | Section characteristic bit marking discardable metadata sections such as .reloc. |
| `ImageScnMemExecute` | `uint` | Section characteristic bit marking executable code. |
| `ImageScnMemWrite` | `uint` | Section characteristic bit marking writable data. |
| `ImageRelBasedDir64` | `ushort` | Base relocation type indicating a 64-bit absolute virtual address fixup. |
| `MaxSections` | `int` | Maximum number of PE32+ sections supported per Ring-3 image. |

### RollbackSectionVmos

```csharp
private static void RollbackSectionVmos(uint* secVmoIds, int count)
```

Destroys every internal section VMO created during a partially failed PE32+ load so zero frames or PTEs leak.

| Parameter | Description |
| --- | --- |
| `secVmoIds` | Array of created zero-based VMO identifiers. |
| `count` | Number of created VMOs to destroy. |

### TryResolveRawOffset

```csharp
private static bool TryResolveRawOffset(
    byte* sections,
    ushort sectionCount,
    uint rva,
    uint size,
    nuint imageLength,
    out ulong fileOffset
)
```

Resolves a directory RVA span to a bounds-checked raw file offset across the PE32+ section table.

| Parameter | Description |
| --- | --- |
| `sections` | Pointer to the first 40-byte PE section header. |
| `sectionCount` | Total section count in the PE header. |
| `rva` | Directory virtual RVA to locate. |
| `size` | Directory byte size. |
| `imageLength` | Total raw PE file byte length. |
| `fileOffset` | Receives the raw byte offset into the PE file buffer. |

**Returns** True when the full directory span lies inside a valid raw section.

### FindSectionContainingRva

```csharp
private static int FindSectionContainingRva(
    uint* secRvas,
    ulong* secSpans,
    int count,
    ulong rva,
    ulong length
)
```

Finds the loadable section index whose mapped RVA window fully contains \[`rva`, `rva` + `length`).

| Parameter | Description |
| --- | --- |
| `secRvas` | Array of loadable section RVAs. |
| `secSpans` | Array of page-rounded loadable section byte lengths. |
| `count` | Number of loadable sections. |
| `rva` | Target RVA. |
| `length` | Byte span required at `rva`. |

**Returns** Zero-based index into the loadable section arrays, or -1 if unmapped.
