[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sip.Common.HardwareCsprng`

**Declared access** `public`

Fast-key-erasure RFC 8439 ChaCha20 Ring-3 CSPRNG seeded from BasaltBootPlatformExt with periodic hardware reseeding.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `PlatformExtMagic` | `ulong` | Magic signature validating a 128-byte BasaltBootPlatformExt v1 trailer. |
| `PlatformExtBytes` | `ulong` | Byte length of the BasaltBootPlatformExt v1 trailer. |
| `SourceUefiRng` | `uint` | Entropy source flag indicating 64 bytes were captured from UEFI EFI_RNG_PROTOCOL. |
| `SourceCpuRng` | `uint` | Entropy source flag indicating CPU RDRAND (x64) or FEAT_RNG RNDR (ARM64) is available. |
| `SourceCpuRdSeed` | `uint` | Entropy source flag indicating CPU RDSEED (x64) is available. |
| `IsSeeded` | `bool` | True once initialized from BasaltBootPlatformExt or an explicit seed. |
| `EntropyFlags` | `uint` | Active hardware entropy source bitmask reported by Ring 0 in BasaltBootPlatformExt. |
| `CpuFeatureFlags` | `ulong` | Read-only hardware crypto and vector capability flags reported by Ring 0 in BasaltBootPlatformExt (+0x68). |

[FindPlatformExt](#findplatformext) / [CopyPlatformExt](#copyplatformext) / [SeedFromPlatformExt](#seedfromplatformext) / [Reseed](#reseed) / [MixAuxEntropy](#mixauxentropy) / [TryFillBytes32](#tryfillbytes32) / [FillBytes32](#fillbytes32) / [TryFillBytes](#tryfillbytes) / [FillBytes](#fillbytes) / [TryNextU64](#trynextu64) / [NextU64](#nextu64)

### FindPlatformExt

```csharp
public static ulong FindPlatformExt(ulong bootInfoVaddr)
```

Locates the 64-byte-aligned BasaltBootPlatformExt trailer immediately following the BasaltBootInfo image table.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped readable virtual base address of BasaltBootInfo v1. |

**Returns** Mapped virtual address of the validated BasaltBootPlatformExt trailer, or 0 if absent.

### CopyPlatformExt

```csharp
public static void CopyPlatformExt(ulong srcExtVaddr, ulong dstVaddr)
```

Copies a validated 128-byte BasaltBootPlatformExt block into a child service control ring buffer.

| Parameter | Description |
| --- | --- |
| `srcExtVaddr` | Source BasaltBootPlatformExt virtual address (or 0 to zero-fill). |
| `dstVaddr` | Writable destination virtual address (128 bytes). |

### SeedFromPlatformExt

```csharp
public static bool SeedFromPlatformExt(ulong extVaddr)
```

Initializes the fast-key-erasure ChaCha20 CSPRNG from a validated 128-byte BasaltBootPlatformExt block.

| Parameter | Description |
| --- | --- |
| `extVaddr` | Mapped readable virtual address of BasaltBootPlatformExt. |

**Returns** True when a valid BasaltBootPlatformExt block with non-zero hardware entropy flags and seed words was consumed.

### Reseed

```csharp
public static void Reseed()
```

Mixes fresh CPU hardware random words (when supported) and cycle counter jitter into the active key and immediately ratchets state.

### MixAuxEntropy

```csharp
public static void MixAuxEntropy(ulong domainTag, ulong word)
```

Mixes one caller-supplied 64-bit auxiliary entropy word and ratchets forward when hardware entropy is seeded.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit domain separation constant. |
| `word` | 64-bit auxiliary entropy word. |

### TryFillBytes32

```csharp
public static bool TryFillBytes32(ulong domainTag, byte[] out32)
```

Generates 32 cryptographically strong random bytes when seeded from hardware entropy.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit caller domain separation tag. |
| `out32` | Destination 32-byte array. |

**Returns** True when 32 random bytes were written, or false when hardware entropy is unavailable.

### FillBytes32

```csharp
public static void FillBytes32(ulong domainTag, byte[] out32)
```

Generates 32 cryptographically strong random bytes with immediate ChaCha20 fast key erasure, or zeroes `out32` when unseeded.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit caller domain separation tag. |
| `out32` | Destination 32-byte array. |

### TryFillBytes

```csharp
public static bool TryFillBytes(ulong domainTag, Span<byte> destination)
```

Generates up to 32 cryptographically strong random bytes into `destination` when seeded from hardware entropy.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit caller domain separation tag. |
| `destination` | Destination byte span (up to 32 bytes filled per call). |

**Returns** True when random bytes were written, or false when hardware entropy is unavailable.

### FillBytes

```csharp
public static void FillBytes(ulong domainTag, Span<byte> destination)
```

Generates up to 32 cryptographically strong random bytes directly into `destination`, or zeroes it when unseeded.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit caller domain separation tag. |
| `destination` | Destination byte span (up to 32 bytes filled per call). |

### TryNextU64

```csharp
public static bool TryNextU64(ulong domainTag, out ulong value)
```

Generates one 64-bit cryptographically strong random unsigned integer when seeded from hardware entropy.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit caller domain separation tag. |
| `value` | Receives the 64-bit random value on success, or 0 when unseeded. |

**Returns** True when a random word was generated, or false when hardware entropy is unavailable.

### NextU64

```csharp
public static ulong NextU64(ulong domainTag)
```

Generates one 64-bit cryptographically strong random unsigned integer with immediate fast key erasure, or returns 0 when unseeded.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit caller domain separation tag. |

**Returns** 64-bit random value, or 0 when hardware entropy is unavailable.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ReseedInterval` | `uint` | Number of generation calls between automatic CPU hardware entropy reseeds. |
| `_key` | `uint[]` | Active 256-bit ChaCha20 CSPRNG key erased and replaced on every output generation. |
| `_state` | `uint[]` | Reusable 16-word initial ChaCha20 block input state. |
| `_work` | `uint[]` | Reusable 16-word ChaCha20 working state. |
| `_counter` | `ulong` | Monotonic 64-bit block counter ensuring unique ChaCha20 inputs across every call. |
| `_reseedCountdown` | `uint` | Remaining calls before the next automatic CPU hardware reseed. |

[MixSeedWord](#mixseedword) / [AdvanceStateFastErase](#advancestatefasterase) / [RunBlockAndErase](#runblockanderase) / [QuarterRound](#quarterround) / [Rotl32](#rotl32) / [ClearWorkingState](#clearworkingstate)

### MixSeedWord

```csharp
private static void MixSeedWord(int wordIndex, ulong word)
```

Mixes a 64-bit word into two 32-bit key lanes.

| Parameter | Description |
| --- | --- |
| `wordIndex` | Seed word index (0..7). |
| `word` | 64-bit value to fold into [`HardwareCsprng._key`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-HardwareCsprng). |

### AdvanceStateFastErase

```csharp
private static void AdvanceStateFastErase(ulong domainTag)
```

Ratchets the internal key forward by one fast-key-erasure block and clears temporary state.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit domain separation tag. |

### RunBlockAndErase

```csharp
private static void RunBlockAndErase(ulong domainTag)
```

Evaluates one 20-round RFC 8439 ChaCha20 block, replaces [`HardwareCsprng._key`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-HardwareCsprng) with words 0..7, and leaves output in words 8..15.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit nonce domain tag. |

### QuarterRound

```csharp
private static void QuarterRound(int a, int b, int c, int d)
```

Executes one RFC 8439 ChaCha20 quarter round in place on [`HardwareCsprng._work`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-HardwareCsprng).

| Parameter | Description |
| --- | --- |
| `a` | Index a. |
| `b` | Index b. |
| `c` | Index c. |
| `d` | Index d. |

### Rotl32

```csharp
private static uint Rotl32(uint v, int bits)
```

Rotates a 32-bit unsigned integer left by `bits` positions.

| Parameter | Description |
| --- | --- |
| `v` | Input 32-bit value. |
| `bits` | Left rotation count (1..31). |

**Returns** Rotated 32-bit value.

### ClearWorkingState

```csharp
private static void ClearWorkingState()
```

Zeroes transient ChaCha20 working state buffers immediately after key erasure.
