[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.SupervisorProgram`

**Declared access** `public`

Ring-3 G# production root Supervisor SIP bootstrapping Basalt OS services from BasaltBootInfo v1.

## Public members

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

Verifies BasaltBootInfo inventory, boots Base OS services and console, emits telemetry, and enters the supervisor service loop or halts in hwcheck mode.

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

Validates BasaltBootInfo v1 and boots the Base OS services and console.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Virtual base address of the read-only BasaltBootInfo VMO. |
| `resultVaddr` | Virtual base address of the 4 KB root control VMO. |

### VerifyBootImageInventory

```csharp
private static ulong VerifyBootImageInventory(ulong bootInfoVaddr)
```

Validates all staged BasaltBootImageEntry tags, lengths, read-only mapping rights, and PE/ELF magic headers.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped BasaltBootInfo virtual base address. |

**Returns** Count of valid staged boot images, or 0 if any entry failed validation.
