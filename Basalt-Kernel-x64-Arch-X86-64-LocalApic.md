[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.LocalApic`

**Declared access** `internal`

Drives per-core Local x2APIC (with MMIO xAPIC fallback), IPI delivery, and tickless one-shot deadline timers.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `VectorTimer` | `byte` | IDT vector assigned to the Local APIC one-shot deadline timer. |
| `VectorTlbShootdown` | `byte` | IDT vector assigned to synchronous cross-core TLB shootdown IPIs. |
| `VectorReschedule` | `byte` | IDT vector assigned to cross-core scheduler wakeup and preemption IPIs. |
| `VectorIommuFault` | `byte` | IDT vector assigned to hardware IOMMU DMA and interrupt-remapping fault events. |
| `VectorHaltCpu` | `byte` | IDT vector assigned to multi-core halt IPIs sent during kernel panic, reboot, or shutdown. |
| `VectorSpurious` | `byte` | IDT vector assigned to Local APIC spurious interrupts (never receives EOI). |
| `UseX2Apic` | `bool` | True when Local APIC operates in x2APIC MSR mode rather than MMIO xAPIC fallback. |
| `UseTscDeadline` | `bool` | True when the Local APIC timer operates in one-shot TSC-Deadline mode. |
| `MmioVirtBase` | `ulong` | Higher-half virtual address of the MMIO xAPIC register page when [`LocalApic.UseX2Apic`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-LocalApic) is false. |
| `TscHz` | `ulong` | Calibrated Time Stamp Counter frequency in Hz. |
| `ApicTimerDiv16Hz` | `ulong` | Calibrated Local APIC timer tick rate (at divide-by-16) in Hz for non-TSC-deadline fallback. |
| `CalibrationSource` | `ClockCalibrationSource` | Authoritative hardware or firmware source that calibrated [`LocalApic.TscHz`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-LocalApic). |

[InitializeBsp](#initializebsp) / [EnableCurrentCore](#enablecurrentcore) / [ReadId](#readid) / [SendEoi](#sendeoi) / [HaltOtherCpus](#haltothercpus) / [ComputeFallbackApicCount](#computefallbackapiccount) / [ArmOneShotTscDeadline](#armoneshottscdeadline) / [DisarmTimer](#disarmtimer) / [SendIpi](#sendipi) / [SendIpiAllExcludingSelf](#sendipiallexcludingself) / [SendInitIpi](#sendinitipi) / [SendStartupIpi](#sendstartupipi) / [DelayMicroseconds](#delaymicroseconds)

### InitializeBsp

```csharp
internal static void InitializeBsp(
    ulong lapicPhys,
    ushort pmTimerPort,
    bool pmTimer32Bit
)
```

Initializes the BSP Local APIC (x2APIC or uncacheable MMIO xAPIC) and calibrates TSC and APIC clocks without PIT/CMOS.

| Parameter | Description |
| --- | --- |
| `lapicPhys` | Physical base address of the Local APIC from ACPI MADT. |
| `pmTimerPort` | Optional ACPI FADT PM Timer I/O port, or 0 if unavailable. |
| `pmTimer32Bit` | True when the ACPI PM Timer is 32-bit wide. |

### EnableCurrentCore

```csharp
internal static void EnableCurrentCore()
```

Enables the Local APIC on the currently executing processor in x2APIC or xAPIC mode with timer disarmed.

### ReadId

```csharp
internal static uint ReadId()
```

Reads the executing core's hardware Local APIC identifier.

**Returns** Hardware APIC ID (32-bit in x2APIC mode, 8-bit in xAPIC mode).

### SendEoi

```csharp
internal static void SendEoi()
```

Acknowledges a serviced Local APIC interrupt by writing 0 to EOI.

### HaltOtherCpus

```csharp
internal static void HaltOtherCpus()
```

Sends a halt IPI ([`LocalApic.VectorHaltCpu`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-LocalApic)) to every other online logical processor before halting or rebooting.

### ComputeFallbackApicCount

```csharp
internal static uint ComputeFallbackApicCount(
    ulong deltaTsc,
    ulong tscHz,
    ulong apicDiv16Hz
)
```

Computes a clamped 32-bit Local APIC divide-by-16 initial count from `deltaTsc` without 64-bit multiplication overflow.

| Parameter | Description |
| --- | --- |
| `deltaTsc` | Positive TSC tick delta until the desired deadline. |
| `tscHz` | Calibrated Time Stamp Counter frequency in Hz. |
| `apicDiv16Hz` | Calibrated Local APIC divide-by-16 timer rate in Hz. |

**Returns** Clamped Local APIC initial count in \[16, 0xFFFFFFFF\].

### ArmOneShotTscDeadline

```csharp
internal static void ArmOneShotTscDeadline(ulong deadlineTsc)
```

Arms a one-shot Local APIC timer interrupt at absolute TSC value `deadlineTsc`.

| Parameter | Description |
| --- | --- |
| `deadlineTsc` | Absolute 64-bit TSC deadline at which to raise [`LocalApic.VectorTimer`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-LocalApic). |

### DisarmTimer

```csharp
internal static void DisarmTimer()
```

Disarms the Local APIC one-shot timer so idle or uncontended cores incur zero periodic interrupts.

### SendIpi

```csharp
internal static void SendIpi(uint destApicId, byte vector)
```

Sends a fixed-delivery Inter-Processor Interrupt to `destApicId`.

| Parameter | Description |
| --- | --- |
| `destApicId` | Destination hardware Local APIC ID. |
| `vector` | Target IDT interrupt vector. |

### SendIpiAllExcludingSelf

```csharp
internal static void SendIpiAllExcludingSelf(byte vector)
```

Broadcasts a fixed-delivery Inter-Processor Interrupt to all online processors except the caller using ICR shorthand 11b.

| Parameter | Description |
| --- | --- |
| `vector` | Target IDT interrupt vector. |

### SendInitIpi

```csharp
internal static void SendInitIpi(uint destApicId)
```

Sends an edge-triggered INIT assert IPI to reset Application Processor `destApicId`.

| Parameter | Description |
| --- | --- |
| `destApicId` | Target AP hardware Local APIC ID. |

### SendStartupIpi

```csharp
internal static void SendStartupIpi(uint destApicId, byte vectorPage)
```

Sends a Startup IPI (SIPI) launching Application Processor `destApicId` at real-mode page `vectorPage`.

| Parameter | Description |
| --- | --- |
| `destApicId` | Target AP hardware Local APIC ID. |
| `vectorPage` | 4 KB real-mode startup page number (physical address &gt;&gt; 12). |

### DelayMicroseconds

```csharp
internal static void DelayMicroseconds(ulong microseconds)
```

Busy-waits for approximately `microseconds` using the calibrated Time Stamp Counter.

| Parameter | Description |
| --- | --- |
| `microseconds` | Delay duration in microseconds. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MsrApicBase` | `uint` | Model-Specific Register address for IA32_APIC_BASE. |
| `MsrTscDeadline` | `uint` | Model-Specific Register address for IA32_TSC_DEADLINE. |
| `MsrX2ApicId` | `uint` | x2APIC MSR address for Local APIC ID. |
| `MsrX2ApicVersion` | `uint` | x2APIC MSR address for Local APIC Version Register. |
| `MsrX2ApicEoi` | `uint` | x2APIC MSR address for End Of Interrupt. |
| `MsrX2ApicSvr` | `uint` | x2APIC MSR address for Spurious Interrupt Vector Register. |
| `MsrX2ApicEsr` | `uint` | x2APIC MSR address for Error Status Register. |
| `MsrX2ApicIcr` | `uint` | x2APIC MSR address for Interrupt Command Register (64-bit). |
| `MsrX2ApicLvtTimer` | `uint` | x2APIC MSR address for LVT Timer Register. |
| `MsrX2ApicLvtThermal` | `uint` | x2APIC MSR address for LVT Thermal Monitor Register. |
| `MsrX2ApicLvtPerf` | `uint` | x2APIC MSR address for LVT Performance Counter Register. |
| `MsrX2ApicLvtLint0` | `uint` | x2APIC MSR address for LVT LINT0 Register. |
| `MsrX2ApicLvtLint1` | `uint` | x2APIC MSR address for LVT LINT1 Register. |
| `MsrX2ApicLvtError` | `uint` | x2APIC MSR address for LVT Error Register. |
| `MsrX2ApicTimerInit` | `uint` | x2APIC MSR address for Timer Initial Count Register. |
| `MsrX2ApicTimerCurr` | `uint` | x2APIC MSR address for Timer Current Count Register. |
| `MsrX2ApicTimerDiv` | `uint` | x2APIC MSR address for Timer Divide Configuration Register. |
| `LvtMasked` | `uint` | LVT Timer mask bit (bit 16). |
| `LvtModeTscDeadline` | `uint` | LVT Timer TSC-Deadline mode bits (bits 18:17 = 10b). |
| `AcpiPmTimerHz` | `ulong` | ACPI PM Timer crystal frequency in Hz (3.579545 MHz). |

[ReadMmio](#readmmio) / [WriteMmio](#writemmio) / [ReadReg](#readreg) / [WriteReg](#writereg) / [CalibrateClocks](#calibrateclocks) / [CalibrateWithAcpiPmTimer](#calibratewithacpipmtimer) / [WriteIcr](#writeicr)

### ReadMmio

```csharp
private static uint ReadMmio(uint offset)
```

Reads a 32-bit MMIO xAPIC register.

| Parameter | Description |
| --- | --- |
| `offset` | Byte offset inside the 4 KB xAPIC register page. |

**Returns** The 32-bit register value.

### WriteMmio

```csharp
private static void WriteMmio(uint offset, uint value)
```

Writes a 32-bit MMIO xAPIC register.

| Parameter | Description |
| --- | --- |
| `offset` | Byte offset inside the 4 KB xAPIC register page. |
| `value` | 32-bit value to write. |

### ReadReg

```csharp
private static uint ReadReg(uint x2Msr, uint mmioOffset)
```

Reads a Local APIC register using x2APIC MSR or MMIO xAPIC.

| Parameter | Description |
| --- | --- |
| `x2Msr` | x2APIC MSR address. |
| `mmioOffset` | xAPIC MMIO byte offset. |

**Returns** Low 32 bits of the register value.

### WriteReg

```csharp
private static void WriteReg(uint x2Msr, uint mmioOffset, uint value)
```

Writes a Local APIC register using x2APIC MSR or MMIO xAPIC.

| Parameter | Description |
| --- | --- |
| `x2Msr` | x2APIC MSR address. |
| `mmioOffset` | xAPIC MMIO byte offset. |
| `value` | 32-bit value to write. |

### CalibrateClocks

```csharp
private static void CalibrateClocks(ushort pmTimerPort, bool pmTimer32Bit)
```

Calibrates [`LocalApic.TscHz`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-LocalApic) and [`LocalApic.ApicTimerDiv16Hz`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-LocalApic) using CPUID leaves and optional ACPI PM Timer.

| Parameter | Description |
| --- | --- |
| `pmTimerPort` | ACPI FADT PM Timer I/O port, or 0 if absent. |
| `pmTimer32Bit` | True if the PM Timer counter is 32-bit wide. |

### CalibrateWithAcpiPmTimer

```csharp
private static void CalibrateWithAcpiPmTimer(
    ushort pmTimerPort,
    bool pmTimer32Bit
)
```

Measures TSC and Local APIC divide-by-16 timer rates across \~5 ms of the ACPI FADT PM Timer.

| Parameter | Description |
| --- | --- |
| `pmTimerPort` | ACPI PM Timer I/O port. |
| `pmTimer32Bit` | True when the PM Timer is 32-bit wide. |

### WriteIcr

```csharp
private static void WriteIcr(uint destApicId, uint icrLow)
```

Sends a raw ICR command to destination processor `destApicId`.

| Parameter | Description |
| --- | --- |
| `destApicId` | Target hardware Local APIC identifier. |
| `icrLow` | Low 32-bit ICR delivery mode, level, and vector flags. |
