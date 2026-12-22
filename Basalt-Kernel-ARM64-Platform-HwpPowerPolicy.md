[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Platform.HwpPowerPolicy`

**Declared access** `internal`

Computes bare-metal x86_64 Hardware P-States (HWP) MSR payloads with strict EPP capability gating and firmware range clamping.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MsrPmEnable` | `uint` | Model-Specific Register index enabling autonomous Hardware P-States (IA32_PM_ENABLE). |
| `MsrHwpCapabilities` | `uint` | Model-Specific Register index reporting hardware performance bounds (IA32_HWP_CAPABILITIES). |
| `MsrHwpRequest` | `uint` | Model-Specific Register index programming autonomous performance limits and preference (IA32_HWP_REQUEST). |
| `BalancedEnergyPerformancePreference` | `byte` | Balanced Energy-Performance Preference value programmed into bits \[31:24\] when HWP_EPP is advertised. |

### ShouldConfigureBareMetalHwp

```csharp
internal static bool ShouldConfigureBareMetalHwp(
    bool hasHwp,
    bool isHypervisorPresent
)
```

Determines whether the current logical processor should program bare-metal HWP MSRs.

| Parameter | Description |
| --- | --- |
| `hasHwp` | True when CPUID leaf 0x06 EAX\[7\] advertises Hardware P-States. |
| `isHypervisorPresent` | True when CPUID leaf 0x01 ECX\[31\] reports execution inside a hypervisor. |

**Returns** True only on bare-metal processors advertising HWP.

### ComputeAutonomousHwpRequest

```csharp
internal static ulong ComputeAutonomousHwpRequest(
    ulong currentRequest,
    ulong capabilities,
    bool hasHwpEpp
)
```

Builds a safe IA32_HWP_REQUEST value from existing firmware state and IA32_HWP_CAPABILITIES bounds.

| Parameter | Description |
| --- | --- |
| `currentRequest` | Existing 64-bit IA32_HWP_REQUEST value read from the logical processor. |
| `capabilities` | 64-bit IA32_HWP_CAPABILITIES value reporting highest and lowest performance levels. |
| `hasHwpEpp` | True when CPUID leaf 0x06 EAX\[10\] advertises Energy-Performance Preference support. |

**Returns** Sanitized IA32_HWP_REQUEST value selecting autonomous hardware frequency scaling without writing unsupported EPP bits.
