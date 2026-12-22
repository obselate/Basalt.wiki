[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.BasaltBootPlatformExt`

**Declared access** `internal`

Fixed 128-byte V1-compatible platform entropy and UTC clock trailer appended at the 64-byte-aligned offset immediately following the BasaltBootInfo image table.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `ExpectedMagic` | `ulong` | Magic signature value identifying the BasaltBootPlatformExt v1 trailer. |
| `Magic` | `ulong` | Magic signature validating presence of this trailer. |
| `StructBytes` | `uint` | Byte length of this structure (128). |
| `EntropySourceFlags` | `uint` | Bitmask of boot entropy sources (bit 0 = UEFI RNG, bit 1 = CPU RDRAND/RNDR, bit 2 = CPU RDSEED). |
| `BootUtcSeconds` | `ulong` | Unix UTC epoch seconds captured from UEFI GetTime at boot, or 0 when unavailable. |
| `BootCycleAnchor` | `ulong` | Monotonic hardware cycle counter value paired with [`BasaltBootPlatformExt.BootUtcSeconds`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootPlatformExt). |
| `UtcSourceFlags` | `uint` | Bitmask of boot UTC clock sources (bit 0 = UEFI GetTime valid). |
| `Reserved0` | `uint` | Reserved zero padding field. |
| `CpuFeatX64AesNi` | `ulong` | CPU crypto feature flag indicating x86_64 AES-NI support. |
| `CpuFeatX64Pclmul` | `ulong` | CPU crypto feature flag indicating x86_64 PCLMULQDQ carry-less multiplication support. |
| `CpuFeatX64Avx2` | `ulong` | CPU crypto feature flag indicating x86_64 AVX2 vector support. |
| `CpuFeatX64Bmi2` | `ulong` | CPU crypto feature flag indicating x86_64 BMI2 bit manipulation support. |
| `CpuFeatX64Adx` | `ulong` | CPU crypto feature flag indicating x86_64 ADX multi-precision arithmetic support. |
| `CpuFeatX64ShaNi` | `ulong` | CPU crypto feature flag indicating x86_64 SHA-NI hardware hashing support. |
| `CpuFeatArm64Aes` | `ulong` | CPU crypto feature flag indicating ARM64 FEAT_AES hardware AES support. |
| `CpuFeatArm64Pmull` | `ulong` | CPU crypto feature flag indicating ARM64 FEAT_PMULL carry-less multiplication support. |
| `CpuFeatArm64Sha2` | `ulong` | CPU crypto feature flag indicating ARM64 FEAT_SHA256 hardware hashing support. |
| `CpuFeatArm64Sha512` | `ulong` | CPU crypto feature flag indicating ARM64 FEAT_SHA512 hardware hashing support. |
| `CpuFeatArm64Sha3` | `ulong` | CPU crypto feature flag indicating ARM64 FEAT_SHA3 hardware Keccak support. |
| `BootEntropySeed` | `BasaltBootPlatformExt.<BootEntropySeed>e__FixedBuffer` | 64-byte hardware-mixed boot entropy seed (8 x 64-bit words) for Ring-3 CSPRNG initialization. |
| `CpuFeatureFlags` | `ulong` | Read-only bitmask of detected x86_64 or ARM64 hardware crypto and vector extensions for RX-branched Ring-3 dispatch. |
| `BootCfgVmoHandle` | `ulong` | Packed read-only VMO handle holding the active slot's authenticated `BOOT.CFG` bytes, or 0 if absent. |
| `BootCfgBytes` | `ulong` | Exact byte length of the authenticated `BOOT.CFG` payload backed by [`BasaltBootPlatformExt.BootCfgVmoHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootPlatformExt). |
