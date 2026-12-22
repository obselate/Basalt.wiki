[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.Ring3PeChildLauncher`

**Declared access** `public`

Pure Ring-3 G# PE32+ child loader supporting relocation and W^X section mapping via public Calls 0, 1, 2, 3, 4, 7, and 10.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `MaxImageBytes` | `ulong` | Maximum raw PE32+ image byte length supported by the Ring-3 loader (16 MB). |
| `MaxTrackedSections` | `ulong` | Maximum number of PE32+ sections supported per Ring-3 launched child SIP. |
| `RawImageScratchBase` | `ulong` | Fixed scratch virtual base in the supervisor address space for mapping raw read-only boot image VMOs. |
| `SectionScratchBase` | `ulong` | Fixed scratch virtual base in the supervisor address space for staging writable child PE32+ sections. |

[CleanupTrackedVmos](#cleanuptrackedvmos) / [LaunchPeChild](#launchpechild) / [LaunchPeChildAtBase](#launchpechildatbase) / [LaunchPeChildWithQuota](#launchpechildwithquota) / [SetExpectedMachine](#setexpectedmachine)

### CleanupTrackedVmos

```csharp
public static void CleanupTrackedVmos(ulong trackedVmosBase, ulong count)
```

Closes and destroys every tracked section VMO created for a Ring-3 child launch.

| Parameter | Description |
| --- | --- |
| `trackedVmosBase` | Virtual base address of the tracked VMO handle array. |
| `count` | Number of section VMO handles to close. |

### LaunchPeChild

```csharp
public static bool LaunchPeChild(
    ulong imageVmoHandle,
    ulong imageBytes,
    ulong childFlags,
    ulong faultEp,
    ulong launchTag,
    ulong trackedVmosBase,
    out ulong outTrackedCount,
    out ulong outChildTask,
    out ulong outChildThread,
    out ulong outSupBootEp,
    out ulong outBootRingVmo
)
```

Loads a staged PE32+ SIP image VMO at its preferred image base into a freshly created child task and spawns its entry thread.

| Parameter | Description |
| --- | --- |
| `imageVmoHandle` | Read-only VMO handle holding the raw PE32+ image bytes. |
| `imageBytes` | Exact valid byte length of the PE32+ image. |
| `childFlags` | Additional TaskFlags (such as FreezeOnFault or PicoProcess) combined with BootstrapChannel and FaultTag. |
| `faultEp` | Validated supervisor fault channel endpoint handle, or 0. |
| `launchTag` | Non-zero 64-bit launch correlation tag recorded in FaultRecord.FaultingTask. |
| `trackedVmosBase` | Virtual address of a 24-qword caller buffer receiving created section VMO handles for later cleanup. |
| `outTrackedCount` | Receives the number of section VMO handles written to &lt;paramref name="trackedVmosBase"/&gt;. |
| `outChildTask` | Receives the parent's packed Task capability handle. |
| `outChildThread` | Receives the spawned thread capability handle. |
| `outSupBootEp` | Receives the supervisor's end of the bootstrap channel connected to child slot 0. |
| `outBootRingVmo` | Receives the backing ring VMO handle of the bootstrap channel. |

**Returns** True when the child was created, loaded with strict W^X, and spawned cleanly.

### LaunchPeChildAtBase

```csharp
public static bool LaunchPeChildAtBase(
    ulong imageVmoHandle,
    ulong imageBytes,
    ulong childFlags,
    ulong faultEp,
    ulong launchTag,
    ulong preferredBaseOverride,
    ulong trackedVmosBase,
    out ulong outTrackedCount,
    out ulong outChildTask,
    out ulong outChildThread,
    out ulong outSupBootEp,
    out ulong outBootRingVmo
)
```

Loads a staged PE32+ SIP image VMO into a freshly created child task at &lt;paramref name="preferredBaseOverride"/&gt; (applying DIR64 base relocations when relocated) and spawns its entry thread.

| Parameter | Description |
| --- | --- |
| `imageVmoHandle` | Read-only VMO handle holding the raw PE32+ image bytes. |
| `imageBytes` | Exact valid byte length of the PE32+ image. |
| `childFlags` | Additional TaskFlags combined with BootstrapChannel and FaultTag. |
| `faultEp` | Validated supervisor fault channel endpoint handle, or 0. |
| `launchTag` | Non-zero 64-bit launch correlation tag recorded in FaultRecord.FaultingTask. |
| `preferredBaseOverride` | Explicit 4 KB-aligned target virtual base address, or 0 to use PE OptionalHeader.ImageBase. |
| `trackedVmosBase` | Virtual address of a 24-qword caller buffer receiving created section VMO handles for later cleanup. |
| `outTrackedCount` | Receives the number of section VMO handles written to &lt;paramref name="trackedVmosBase"/&gt;. |
| `outChildTask` | Receives the parent's packed Task capability handle. |
| `outChildThread` | Receives the spawned thread capability handle. |
| `outSupBootEp` | Receives the supervisor's end of the bootstrap channel connected to child slot 0. |
| `outBootRingVmo` | Receives the backing ring VMO handle of the bootstrap channel. |

**Returns** True when the child was created, relocated if needed, loaded with strict W^X, and spawned cleanly.

### LaunchPeChildWithQuota

```csharp
public static bool LaunchPeChildWithQuota(
    ulong imageVmoHandle,
    ulong imageBytes,
    ulong childFlags,
    ulong faultEp,
    ulong launchTag,
    ulong preferredBaseOverride,
    ulong maxFrames,
    ulong maxHandles,
    ulong maxThreads,
    ulong trackedVmosBase,
    out ulong outTrackedCount,
    out ulong outChildTask,
    out ulong outChildThread,
    out ulong outSupBootEp,
    out ulong outBootRingVmo
)
```

Loads a staged PE32+ image VMO into a resource-quota-bounded child task and spawns its entry thread.

| Parameter | Description |
| --- | --- |
| `imageVmoHandle` | Read-only VMO handle holding the raw PE32+ image bytes. |
| `imageBytes` | Exact valid byte length of the PE32+ image. |
| `childFlags` | Additional TaskFlags combined with BootstrapChannel, FaultTag, and ResourceQuota. |
| `faultEp` | Validated supervisor fault channel endpoint handle, or 0. |
| `launchTag` | Non-zero 64-bit launch correlation tag recorded in FaultRecord.FaultingTask. |
| `preferredBaseOverride` | Explicit 4 KB-aligned target virtual base address, or 0 for PE ImageBase. |
| `maxFrames` | Maximum 4 KB physical frames permitted across the child subtree. |
| `maxHandles` | Maximum simultaneous live capability handles across the child subtree. |
| `maxThreads` | Maximum simultaneous live threads across the child subtree. |
| `trackedVmosBase` | Virtual address of a 24-qword caller buffer receiving created section VMO handles. |
| `outTrackedCount` | Receives the number of section VMO handles written to &lt;paramref name="trackedVmosBase"/&gt;. |
| `outChildTask` | Receives the parent's packed Task capability handle. |
| `outChildThread` | Receives the spawned thread capability handle. |
| `outSupBootEp` | Receives the supervisor's end of the bootstrap channel connected to child slot 0. |
| `outBootRingVmo` | Receives the backing ring VMO handle of the bootstrap channel. |

**Returns** True when the quota-bounded child was created, loaded with strict W^X, and spawned cleanly.

### SetExpectedMachine

```csharp
public static void SetExpectedMachine(ushort machine)
```

Records the active host PE32+ COFF machine identifier enforced on all subsequent child launches.

| Parameter | Description |
| --- | --- |
| `machine` | Active host COFF machine (`0x8664` or `0xAA64`). |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `UserMapLimit` | `ulong` | Maximum non-kernel canonical Ring-3 virtual address accepted for child PE32+ mappings. |
| `_expectedMachine` | `ushort` | Expected host PE32+ COFF machine identifier (`0x8664` x64 or `0xAA64` ARM64), or `0` before detection. |

### ApplySectionRelocations

```csharp
private static bool ApplySectionRelocations(
    ulong relocBase,
    ulong relocSize,
    ulong secVirtRva,
    ulong secMapBytes,
    ulong secScratchBase,
    ulong relocDelta
)
```

Applies all PE32+ IMAGE_REL_BASED_DIR64 base relocations targeting the currently staged section scratch buffer.

| Parameter | Description |
| --- | --- |
| `relocBase` | Virtual address of the raw .reloc base relocation table. |
| `relocSize` | Total byte length of the .reloc directory. |
| `secVirtRva` | Starting relative virtual address of the section being staged. |
| `secMapBytes` | Page-rounded virtual byte length of the section being staged. |
| `secScratchBase` | Writable scratch base address holding the section bytes. |
| `relocDelta` | Signed-compatible 64-bit relocation delta (targetBase - preferredBase). |

**Returns** True when every relocation block was valid and all matching DIR64 fixups were applied.

### LaunchPeChildCore

```csharp
private static bool LaunchPeChildCore(
    ulong imageVmoHandle,
    ulong imageBytes,
    ulong childFlags,
    ulong faultEp,
    ulong launchTag,
    ulong preferredBaseOverride,
    bool useQuota,
    ulong maxFrames,
    ulong maxHandles,
    ulong maxThreads,
    ulong trackedVmosBase,
    out ulong outTrackedCount,
    out ulong outChildTask,
    out ulong outChildThread,
    out ulong outSupBootEp,
    out ulong outBootRingVmo
)
```

Shared PE32+ Ring-3 child loader core supporting optional relocation and hierarchical subtree resource quotas.

| Parameter | Description |
| --- | --- |
| `imageVmoHandle` | Read-only VMO handle holding the raw PE32+ image bytes. |
| `imageBytes` | Exact valid byte length of the PE32+ image. |
| `childFlags` | Additional TaskFlags combined with BootstrapChannel and FaultTag. |
| `faultEp` | Validated supervisor fault channel endpoint handle, or 0. |
| `launchTag` | Non-zero 64-bit launch correlation tag. |
| `preferredBaseOverride` | Explicit 4 KB-aligned virtual base address, or 0 for PE ImageBase. |
| `useQuota` | True to enforce hierarchical subtree quotas via Call 10 ResourceQuota. |
| `maxFrames` | Subtree physical frame budget when &lt;paramref name="useQuota"/&gt; is true. |
| `maxHandles` | Subtree handle budget when &lt;paramref name="useQuota"/&gt; is true. |
| `maxThreads` | Subtree thread budget when &lt;paramref name="useQuota"/&gt; is true. |
| `trackedVmosBase` | Caller buffer receiving created section VMO handles. |
| `outTrackedCount` | Receives section VMO handle count. |
| `outChildTask` | Receives created Task handle. |
| `outChildThread` | Receives spawned Thread handle. |
| `outSupBootEp` | Receives parent bootstrap channel endpoint. |
| `outBootRingVmo` | Receives bootstrap channel ring VMO handle. |

**Returns** True when launch succeeded cleanly.

### TryRvaToFileOffset

```csharp
private static bool TryRvaToFileOffset(
    ulong rawBase,
    ulong secTableOff,
    ulong sectionCount,
    ulong imageBytes,
    ulong rva,
    ulong byteLen,
    out ulong outFileOff
)
```

Translates a PE32+ relative virtual address range to a bounds-checked raw file offset via section headers.

| Parameter | Description |
| --- | --- |
| `rawBase` | Mapped base virtual address of the raw PE32+ image. |
| `secTableOff` | Byte offset to the COFF section header table. |
| `sectionCount` | Number of COFF section headers. |
| `imageBytes` | Exact valid byte length of the raw PE32+ image. |
| `rva` | Target relative virtual address. |
| `byteLen` | Required byte length starting at &lt;paramref name="rva"/&gt;. |
| `outFileOff` | Receives the resolved file byte offset on success. |

**Returns** True when the RVA range falls wholly within one initialized section in the raw image.

### ValidateSectionsBeforeLaunch

```csharp
private static bool ValidateSectionsBeforeLaunch(
    ulong rawBase,
    ulong secTableOff,
    ulong sectionCount,
    ulong imageBytes,
    ulong targetBase,
    ulong entryRva,
    ulong sizeOfHeaders,
    ulong maxTotalMapped
)
```

Pre-validates all PE32+ section headers for page alignment, W^X, bounded mapped RAM, non-overlap, file bounds, and executable entry point before allocating any child task or VMO.

| Parameter | Description |
| --- | --- |
| `rawBase` | Mapped base virtual address of the raw PE32+ image. |
| `secTableOff` | Byte offset to the COFF section header table. |
| `sectionCount` | Number of COFF section headers. |
| `imageBytes` | Exact valid byte length of the raw PE32+ image. |
| `targetBase` | Validated page-aligned target virtual base address in the child task. |
| `entryRva` | PE OptionalHeader AddressOfEntryPoint RVA. |
| `sizeOfHeaders` | PE OptionalHeader SizeOfHeaders byte count. |
| `maxTotalMapped` | Maximum cumulative mapped virtual bytes permitted across all sections. |

**Returns** True when every section passes strict bounds, W^X, non-overlap, and entry-point checks.
