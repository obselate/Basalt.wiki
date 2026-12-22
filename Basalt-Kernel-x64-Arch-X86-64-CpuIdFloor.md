[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.CpuIdFloor`

**Declared access** `internal`

Verifies the universal x86-64-v1 hardware baseline, detects optional security and vector extensions, and locates the ACPI RSDP.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `HasPcid` | `bool` | Indicates whether the processor advertises Process Context Identifiers (PCID). |
| `HasInvpcid` | `bool` | Indicates whether the processor advertises the INVPCID instruction. |
| `HasX2Apic` | `bool` | Indicates whether the processor advertises x2APIC support. |
| `HasTscDeadline` | `bool` | Indicates whether the processor advertises APIC TSC-deadline timer support. |
| `HasXsave` | `bool` | Indicates whether the processor advertises XSAVE/XRSTOR support in CPUID leaf 0x01 ECX\[26\]. |
| `HasXsaveOpt` | `bool` | Indicates whether the processor advertises XSAVEOPT support in CPUID leaf 0x0D subleaf 1. |
| `HasAvx` | `bool` | Indicates whether the processor advertises AVX support in CPUID leaf 0x01 ECX\[28\]. |
| `HasFsgsbase` | `bool` | Indicates whether the processor advertises FSGSBASE instructions in CPUID leaf 0x07 subleaf 0 EBX\[0\]. |
| `HasSmep` | `bool` | Indicates whether the processor advertises Supervisor Mode Execution Prevention (SMEP). |
| `HasSmap` | `bool` | Indicates whether the processor advertises Supervisor Mode Access Prevention (SMAP). |
| `HasUmip` | `bool` | Indicates whether the processor advertises User-Mode Instruction Prevention (UMIP). |
| `HasClflushOpt` | `bool` | Indicates whether the processor advertises CLFLUSHOPT in CPUID leaf 0x07 subleaf 0 EBX\[23\]. |
| `HasHwp` | `bool` | Indicates whether CPUID leaf 0x06 EAX\[7\] advertises bare-metal Hardware P-States (HWP). |
| `HasHwpEpp` | `bool` | Indicates whether CPUID leaf 0x06 EAX\[10\] advertises HWP Energy-Performance Preference (EPP). |
| `HasRdRand` | `bool` | Indicates whether CPUID leaf 0x01 ECX\[30\] advertises the hardware RDRAND instruction. |
| `HasRdSeed` | `bool` | Indicates whether CPUID leaf 0x07 subleaf 0 EBX\[18\] advertises the hardware RDSEED instruction. |
| `HasAesNi` | `bool` | Indicates whether CPUID leaf 0x01 ECX\[25\] advertises hardware AES-NI instructions. |
| `HasPclmul` | `bool` | Indicates whether CPUID leaf 0x01 ECX\[1\] advertises hardware PCLMULQDQ carry-less multiplication. |
| `HasAvx2` | `bool` | Indicates whether CPUID leaf 0x07 subleaf 0 EBX\[5\] advertises AVX2 vector instructions (with OS XSAVE AVX enabled). |
| `HasBmi2` | `bool` | Indicates whether CPUID leaf 0x07 subleaf 0 EBX\[8\] advertises BMI2 instructions. |
| `HasAdx` | `bool` | Indicates whether CPUID leaf 0x07 subleaf 0 EBX\[19\] advertises ADX multi-precision instructions. |
| `HasShaNi` | `bool` | Indicates whether CPUID leaf 0x07 subleaf 0 EBX\[29\] advertises SHA-NI hardware hashing instructions. |
| `IsHypervisorPresent` | `bool` | Indicates whether CPUID leaf 0x01 ECX\[31\] reports execution inside a hypervisor (for example QEMU/KVM). |
| `IsAmdOrHygon` | `bool` | Indicates whether CPUID leaf 0x00 reports an AMD or Hygon processor architecturally immune to Meltdown. |
| `HasArchCapabilities` | `bool` | Indicates whether CPUID leaf 0x07 subleaf 0 EDX\[29\] advertises the IA32_ARCH_CAPABILITIES MSR (0x10A). |
| `HasRdclNo` | `bool` | Indicates whether IA32_ARCH_CAPABILITIES bit 0 (RDCL_NO) reports hardware immunity to Rogue Data Cache Load (Meltdown). |
| `NeedsKpti` | `bool` | Indicates whether conditional Kernel Page Table Isolation (KPTI) is required for this processor. |
| `XsaveAreaSize` | `uint` | Enabled extended thread state buffer size in bytes (512 for baseline FXSAVE64 or CPUID leaf 0x0D EBX for XSAVE). |
| `Xcr0Mask` | `ulong` | Active XCR0 feature bitmask programmed via XSETBV, or 0 when running on baseline FXSAVE64. |
| `RsdpPhysicalAddress` | `ulong` | Physical address of the verified ACPI RSDP structure. |

[VerifyCpuIdFloor](#verifycpuidfloor) / [BuildEnabledCr4FeatureMask](#buildenabledcr4featuremask) / [InitializeXsave](#initializexsave) / [EnableCurrentCoreXsave](#enablecurrentcorexsave) / [VerifyAcpiRsdp](#verifyacpirsdp)

### VerifyCpuIdFloor

```csharp
internal static bool VerifyCpuIdFloor()
```

Probes CPUID leaves to enforce the universal x86-64-v1 floor and record optional hardware extensions.

**Returns** True when all mandatory x86-64-v1 baseline features are present.

### BuildEnabledCr4FeatureMask

```csharp
internal static ulong BuildEnabledCr4FeatureMask()
```

Builds the architecture-safe CR4 feature mask combining baseline PGE/SSE/FXSR with detected optional extensions.

**Returns** CR4 bitmask safe to apply identically on the BSP and every Application Processor.

### InitializeXsave

```csharp
internal static bool InitializeXsave()
```

Probes CPUID leaf 0x0D and programs XCR0 via XSETBV when XSAVE is supported, or configures 512-byte FXSAVE64 fallback.

**Returns** True when extended state saving is ready on the BSP.

### EnableCurrentCoreXsave

```csharp
internal static void EnableCurrentCoreXsave()
```

Programs XCR0 on an Application Processor using the BSP-validated [`CpuIdFloor.Xcr0Mask`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-CpuIdFloor).

### VerifyAcpiRsdp

```csharp
internal static bool VerifyAcpiRsdp(EfiSystemTable* systemTable)
```

Locates and validates the ACPI 2.0+ RSDP pointer inside the UEFI configuration table array.

| Parameter | Description |
| --- | --- |
| `systemTable` | Pointer to the UEFI system table. |

**Returns** True when a valid ACPI 2.0+ or ACPI 1.0 RSDP is found.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MsrArchCapabilities` | `uint` | Model-Specific Register address for IA32_ARCH_CAPABILITIES. |
