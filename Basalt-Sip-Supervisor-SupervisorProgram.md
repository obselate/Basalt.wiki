[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.SupervisorProgram`

**Declared access** `public`

Ring-3 G# production root Supervisor SIP bootstrapping Basalt OS services from BasaltBootInfo v1.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `DiagRelocatedBase` | `ulong` | Explicit relocated virtual base address used to prove Ring-3 PE32+ DIR64 relocation on DIAG.EXE. |
| `ImageTagDiag` | `ulong` | 8-byte ASCII image tag identifying DIAG.EXE in BasaltBootInfo. |

[FindBootImage](#findbootimage) / [FindNvmeBootDevice](#findnvmebootdevice) / [GetSelfTestChildEnd](#getselftestchildend) / [GetSelfTestChildStart](#getselftestchildstart) / [Main](#main)

### FindBootImage

```csharp
public static bool FindBootImage(
    ulong bootInfoVaddr,
    ulong nameTag,
    out ulong outImageVmo,
    out ulong outByteLen
)
```

Searches the BasaltBootInfo staged image directory for &lt;paramref name="nameTag"/&gt;.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped BasaltBootInfo virtual base address. |
| `nameTag` | 8-byte ASCII image identifier tag. |
| `outImageVmo` | Receives the read-only image VMO handle. |
| `outByteLen` | Receives the exact byte length of the staged binary. |

**Returns** True when a matching image descriptor was found.

### FindNvmeBootDevice

```csharp
public static bool FindNvmeBootDevice(
    ulong bootInfoVaddr,
    out ulong outRootDevCap,
    out ulong outBar0Size,
    out ulong outMsixVectors
)
```

Searches the BasaltBootInfo device directory for the PCIe NVMe controller entry and validates its BAR0 and MSI-X metadata.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped BasaltBootInfo virtual base address. |
| `outRootDevCap` | Receives the root DeviceCap handle for Call 2 lease delegation. |
| `outBar0Size` | Receives the page-rounded byte length of BAR0. |
| `outMsixVectors` | Receives the hardware MSI-X vector count. |

**Returns** True when a valid NVMe controller descriptor was found.

### GetSelfTestChildEnd

```csharp
public static ulong GetSelfTestChildEnd()
```

Returns the exclusive ending Ring-3 virtual address of SupSelfTestChildEnd.

**Returns** Exclusive end address of the raw self-test child payload.

### GetSelfTestChildStart

```csharp
public static ulong GetSelfTestChildStart()
```

Returns the starting Ring-3 virtual address of SupSelfTestChildStart.

**Returns** Starting address of the raw self-test child payload.

### Main

```csharp
public static void Main(ulong bootInfoVaddr, ulong resultVaddr)
```

Entry point invoked by SipStart with BasaltBootInfo and root system control VMO virtual addresses.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Virtual base address of the read-only BasaltBootInfo VMO. |
| `resultVaddr` | Virtual base address of the 4 KB root control and telemetry VMO. |

## Private members

[PrewarmSysqualScratchPageTables](#prewarmsysqualscratchpagetables) / [RunBootDiagnostics](#runbootdiagnostics) / [RunBootSelfCheck](#runbootselfcheck) / [RunRootBootSupervisor](#runrootbootsupervisor) / [TouchSysqualWindow](#touchsysqualwindow) / [VerifyBootImageInventory](#verifybootimageinventory)

### PrewarmSysqualScratchPageTables

```csharp
private static void PrewarmSysqualScratchPageTables()
```

Pre-allocates intermediate user page-table frames for fixed Supervisor qualification scratch windows before baseline audit capture.

### RunBootDiagnostics

```csharp
private static bool RunBootDiagnostics(
    ulong bootInfoVaddr,
    ulong resultVaddr,
    out ulong outGopOk,
    out ulong outGpuOk,
    out ulong outDiagOk
)
```

Launches DIAG.EXE relocated at 0x0000_0002_4000_0000, transfers result, BootInfo, and GOP handles, waits for completion, and reclaims all child resources.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped BasaltBootInfo virtual base address. |
| `resultVaddr` | Root supervisor result telemetry VMO virtual base address. |
| `outGopOk` | Receives 1 when GOP WC framebuffer handoff and readback succeeded. |
| `outGpuOk` | Receives 1 when PCI Class 0x03 display discovery succeeded. |
| `outDiagOk` | Receives 1 when all Ring-3 managed runtime and large-VMO checks succeeded. |

**Returns** True when DIAG.EXE passed and all handles and section VMOs were reclaimed cleanly.

### RunBootSelfCheck

```csharp
private static void RunBootSelfCheck(
    ulong bootInfoVaddr,
    ulong tscHz,
    ulong cpuCount,
    ulong seed,
    ulong serviceEp,
    ulong resultVaddr
)
```

Verifies BasaltBootInfo inventory, boots interactive Base OS or runs automated qualification, emits telemetry, and enters service loop or halts.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Virtual base address of the read-only BasaltBootInfo VMO. |
| `tscHz` | Calibrated TSC frequency from BasaltBootInfoHeader. |
| `cpuCount` | Online logical CPU count from BasaltBootInfoHeader. |
| `seed` | Deterministic boot seed. |
| `serviceEp` | Root task kernel service endpoint handle. |
| `resultVaddr` | Result VMO virtual base address. |

### RunRootBootSupervisor

```csharp
private static void RunRootBootSupervisor(ulong bootInfoVaddr, ulong resultVaddr)
```

Validates BasaltBootInfo v1 and runs either live interactive Base OS boot or automated system qualification.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Virtual base address of the read-only BasaltBootInfo VMO. |
| `resultVaddr` | Virtual base address of the 4 KB root control VMO. |

### TouchSysqualWindow

```csharp
private static void TouchSysqualWindow(ulong vmo, ulong vaddr)
```

Maps and unmaps one 4 KB page at &lt;paramref name="vaddr"/&gt; to materialize its intermediate page-table frame.

| Parameter | Description |
| --- | --- |
| `vmo` | Temporary 4 KB VMO handle. |
| `vaddr` | 4 KB-aligned Ring-3 scratch virtual address. |

### VerifyBootImageInventory

```csharp
private static ulong VerifyBootImageInventory(ulong bootInfoVaddr)
```

Validates all staged BasaltBootImageEntry tags, lengths, read-only mapping rights, and PE/ELF magic headers.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped BasaltBootInfo virtual base address. |

**Returns** Count of valid staged boot images, or 0 if any entry failed validation.
