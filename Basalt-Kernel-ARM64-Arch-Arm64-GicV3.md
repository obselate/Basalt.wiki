[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.GicV3`

**Declared access** `internal`

Drives the ARM GICv3 Distributor, Redistributors, CPU system-register interface, Generic Timer, and GICv3 ITS MSI-X LPIs.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `SgiReschedule` | `uint` | Software Generated Interrupt ID used to wake a target core for thread rescheduling. |
| `SgiHalt` | `uint` | Software Generated Interrupt ID used to halt all secondary cores before reset or exit. |
| `LpiBaseIntId` | `uint` | Base LPI interrupt identifier reserved by GICv3 architecture. |
| `MaxLpiSlots` | `uint` | Maximum number of concurrent MSI-X LPI slots supported (8192..9215). |
| `CounterHz` | `ulong` | Calibrated ARM Generic Timer frequency in Hertz read from CNTFRQ_EL0. |
| `GicdBasePhys` | `ulong` | Physical base address of the GICv3 Distributor. |
| `GicrBasePhys` | `ulong` | Physical base address of the GICv3 Redistributor discovery range. |
| `GitsBasePhys` | `ulong` | Physical base address of the primary GICv3 ITS, or 0 when absent. |
| `ItsActive` | `bool` | True once the GICv3 ITS command queue, tables, and CPU 0 LPI redistributor are active. |

[InitializeBsp](#initializebsp) / [InitializeCurrentCpuRedistributor](#initializecurrentcpuredistributor) / [EnableSpi](#enablespi) / [InitializeItsAndLpis](#initializeitsandlpis) / [ProgramDeviceLpiAndMsix](#programdevicelpiandmsix) / [LookupVectorForLpi](#lookupvectorforlpi) / [SendSgi](#sendsgi) / [HaltOtherCpus](#haltothercpus) / [ArmOneShotDeadline](#armoneshotdeadline) / [DisarmTimer](#disarmtimer) / [DelayMicroseconds](#delaymicroseconds) / [AllocAlignedZeroContiguous4K](#allocalignedzerocontiguous4k)

### InitializeBsp

```csharp
internal static bool InitializeBsp()
```

Maps GICD/GICR/GITS MMIO apertures, calibrates CNTFRQ_EL0, and enables GICv3 on the BSP.

**Returns** True when GICD and BSP GICR initialized cleanly.

### InitializeCurrentCpuRedistributor

```csharp
internal static void InitializeCurrentCpuRedistributor()
```

Initializes the calling processor's GICv3 Redistributor and ICC system register CPU interface.

### EnableSpi

```csharp
internal static void EnableSpi(uint spiId, bool edgeTriggered)
```

Routes and enables a shared peripheral interrupt (SPI 32..1019) to CPU 0 with edge-triggered or level-sensitive configuration.

| Parameter | Description |
| --- | --- |
| `spiId` | GIC SPI interrupt identifier (&gt;= 32). |
| `edgeTriggered` | True to configure GICD_ICFGR for rising-edge triggering (required by ARM SMMUv3 wired interrupts). |

### InitializeItsAndLpis

```csharp
internal static bool InitializeItsAndLpis(uint maxDeviceSlots)
```

Initializes CPU 0 LPI tables and GICv3 ITS so PCIe MSI-X interrupts deliver as LPIs 8192..9215.

| Parameter | Description |
| --- | --- |
| `maxDeviceSlots` | Number of PCIe devices requiring pre-allocated 4 KB ITT frames (capped at 64). |

**Returns** True when GICv3 ITS and LPI delivery are active.

### ProgramDeviceLpiAndMsix

```csharp
internal static bool ProgramDeviceLpiAndMsix(
    uint itsDeviceId,
    uint irteIndex,
    byte cpuVector,
    ulong msixEntryPhys,
    bool enable
)
```

Programs a GICv3 ITS device/event LPI mapping and updates the PCIe MSI-X table entry.

| Parameter | Description |
| --- | --- |
| `itsDeviceId` | Resolved ACPI IORT ITS DeviceID for this PCIe endpoint. |
| `irteIndex` | Zero-based Basalt interrupt slot index (0..1023). |
| `cpuVector` | Basalt device vector slot byte (0x40..0xDF) delivered on LPI arrival. |
| `msixEntryPhys` | Physical address of the 16-byte PCIe MSI-X table entry, or encoded legacy PCI MSI capability descriptor. |
| `enable` | True to bind and unmask, or false to mask and discard. |

**Returns** True once ITS command synchronization completed.

### LookupVectorForLpi

```csharp
internal static byte LookupVectorForLpi(uint lpiIntId)
```

Looks up the Basalt device vector byte registered for LPI `lpiIntId`.

| Parameter | Description |
| --- | --- |
| `lpiIntId` | Raw GICv3 LPI interrupt identifier (&gt;= 8192). |

**Returns** Registered Basalt device vector byte, or 0 if unbound.

### SendSgi

```csharp
internal static void SendSgi(ulong targetMpidr, uint sgiId)
```

Sends a Group-1 Software Generated Interrupt to the logical CPU identified by `targetMpidr`.

| Parameter | Description |
| --- | --- |
| `targetMpidr` | Canonical MPIDR affinity of the destination processor. |
| `sgiId` | SGI interrupt ID (0..15). |

### HaltOtherCpus

```csharp
internal static void HaltOtherCpus()
```

Broadcasts [`GicV3.SgiHalt`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-GicV3) to all other online ARM64 processors via ICC_SGI1R_EL1 IRM=1.

### ArmOneShotDeadline

```csharp
internal static void ArmOneShotDeadline(ulong deadlineTicks)
```

Arms the local ARM Generic Timer one-shot comparator for `deadlineTicks`.

| Parameter | Description |
| --- | --- |
| `deadlineTicks` | Absolute CNTPCT_EL0 counter deadline. |

### DisarmTimer

```csharp
internal static void DisarmTimer()
```

Disarms and masks the local ARM Generic Timer comparator.

### DelayMicroseconds

```csharp
internal static void DelayMicroseconds(ulong microseconds)
```

Spins using CNTPCT_EL0 for approximately `microseconds`.

| Parameter | Description |
| --- | --- |
| `microseconds` | Delay duration in microseconds. |

### AllocAlignedZeroContiguous4K

```csharp
internal static ulong AllocAlignedZeroContiguous4K(
    uint frameCount,
    uint alignFrames
)
```

Allocates a naturally aligned zeroed contiguous run of `frameCount` 4 KB frames and frees any alignment trim frames.

| Parameter | Description |
| --- | --- |
| `frameCount` | Number of contiguous 4 KB frames required. |
| `alignFrames` | Power-of-two alignment in 4 KB frames. |

**Returns** Aligned base physical address, or 0 if unavailable.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_itsCmdQueuePhys` | `ulong` | Physical base address of the 64 KB-aligned ITS command queue. |
| `_itsCmdWriteOffset` | `uint` | Current write byte offset into the 4 KB ITS command queue (0..4095). |
| `_bspItsTargetAddr` | `ulong` | Physical target address (or processor number) of CPU 0 Redistributor for ITS Collection 0. |
| `_itsUsesPhysicalTarget` | `bool` | True when GITS_TYPER.PTA is 1 (redistributor target uses physical address instead of processor number). |
| `_lpiToCpuVector` | `LpiVectorMapStorage` | Mapping from LPI offset (0..1023) to Basalt device vector byte. |
| `_itsDevices` | `ItsDeviceIttStorage` | Pre-allocated per-device ITT frames and mapped ITS DeviceID state. |
| `_itsPreallocSlots` | `uint` | Number of pre-allocated ITT slots available in [`GicV3._itsDevices`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-GicV3). |

[EnsureItsDeviceMapped](#ensureitsdevicemapped) / [SubmitItsCommand](#submititscommand) / [SubmitItsSync](#submititssync) / [FindRedistributorForMpidr](#findredistributorformpidr) / [MapMmioRange](#mapmmiorange) / [FlushRangeToRam](#flushrangetoram) / [WaitForGicdRwp](#waitforgicdrwp) / [WaitForGicrRwp](#waitforgicrrwp)

### EnsureItsDeviceMapped

```csharp
private static bool EnsureItsDeviceMapped(uint itsDeviceId)
```

Issues MAPD for `itsDeviceId` using a pre-allocated ITT frame if not yet mapped.

| Parameter | Description |
| --- | --- |
| `itsDeviceId` | Target ITS DeviceID. |

**Returns** True when the device is mapped in the ITS.

### SubmitItsCommand

```csharp
private static bool SubmitItsCommand(ulong dw0, ulong dw1, ulong dw2, ulong dw3)
```

Appends a 32-byte ITS command to the 64 KB command queue and updates GITS_CWRITER.

| Parameter | Description |
| --- | --- |
| `dw0` | Command word 0. |
| `dw1` | Command word 1. |
| `dw2` | Command word 2. |
| `dw3` | Command word 3. |

**Returns** True when the command queue accepted the entry.

### SubmitItsSync

```csharp
private static bool SubmitItsSync()
```

Submits a GICv3 ITS SYNC command targeting CPU 0 and polls GITS_CREADR until drained.

**Returns** True once GITS_CREADR matched GITS_CWRITER.

### FindRedistributorForMpidr

```csharp
private static ulong FindRedistributorForMpidr(ulong mpidrAffinity)
```

Walks the GICv3 Redistributor discovery range to find the 128 KB frame matching `mpidrAffinity`.

| Parameter | Description |
| --- | --- |
| `mpidrAffinity` | Canonical Aff3:Aff2:Aff1:Aff0 processor affinity. |

**Returns** Physical base address of the matching GICR frame, or 0 if not found.

### MapMmioRange

```csharp
private static void MapMmioRange(ulong basePhys, ulong byteLength)
```

Maps an MMIO physical range of `byteLength` bytes as Device-nGnRnE in the higher-half direct map.

| Parameter | Description |
| --- | --- |
| `basePhys` | 4 KB-aligned physical base address. |
| `byteLength` | Byte length to map. |

### FlushRangeToRam

```csharp
private static void FlushRangeToRam(ulong virtAddr, ulong byteLength)
```

Flushes a virtual RAM range to Point of Coherency for non-coherent GIC/ITS table walks.

| Parameter | Description |
| --- | --- |
| `virtAddr` | Starting virtual address. |
| `byteLength` | Number of bytes to flush. |

### WaitForGicdRwp

```csharp
private static void WaitForGicdRwp()
```

Waits until GICD_CTLR.RWP clears after distributor register mutations.

### WaitForGicrRwp

```csharp
private static void WaitForGicrRwp(ulong gicrPhys)
```

Waits until GICR_CTLR.RWP clears after redistributor register mutations.

| Parameter | Description |
| --- | --- |
| `gicrPhys` | Physical base address of the target GICR frame. |
