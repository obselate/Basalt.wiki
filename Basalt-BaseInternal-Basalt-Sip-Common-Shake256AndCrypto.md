[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.Shake256AndCrypto`

**Declared access** `public`

Shared constant-time Ring-3 cryptographic primitives (FIPS 202 SHAKE128/SHAKE256, algebraic constant-time AES-128, and read-only CPU-feature-dispatched register zeroization). Keccak-f\[1600\] follows tiny_sha3 (MIT). See THIRD-PARTY-NOTICES.txt.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `CpuFeatArm64Aes` | `ulong` | CPU feature flag bit indicating ARM64 FEAT_AES hardware acceleration. |
| `CpuFeatX64AesNi` | `ulong` | CPU feature flag bit indicating x86_64 AES-NI hardware acceleration. |
| `CpuFeatX64Avx2` | `ulong` | CPU feature flag bit indicating x86_64 AVX2 hardware acceleration. |
| `CpuFeatX64Pclmul` | `ulong` | CPU feature flag bit indicating x86_64 PCLMULQDQ hardware acceleration. |
| `Shake128Rate` | `int` | SHAKE128 sponge rate in bytes (168 bytes = 1,344 bits). |
| `Shake256Rate` | `int` | SHAKE256 sponge rate in bytes (136 bytes = 1,088 bits). |

[Aes128EncryptBlock](#aes128encryptblock) / [Aes128EncryptBlockSoftwareCt](#aes128encryptblocksoftwarect) / [ConstantTimeEquals](#constanttimeequals) / [EnsureTables](#ensuretables) / [ExpandAes128KeyCt](#expandaes128keyct) / [RunSelfTests](#runselftests) / [Shake256MappedOnce](#shake256mappedonce) / [Shake256Once](#shake256once) / [ShakeAbsorb](#shakeabsorb) / [ShakeAbsorbByte](#shakeabsorbbyte) / [ShakeAbsorbMapped](#shakeabsorbmapped) / [ShakeFinalize](#shakefinalize) / [ShakeInit](#shakeinit) / [ShakeSqueeze](#shakesqueeze) / [ShakeSqueezeByte](#shakesqueezebyte) / [SubByteConstantTime](#subbyteconstanttime) / [ZeroBytes](#zerobytes) / [ZeroSpongeState](#zerospongestate)

### Aes128EncryptBlock

```csharp
public static void Aes128EncryptBlock(
    ulong cpuFeatureFlags,
    byte[] rk,
    byte[] inBlk,
    byte[] outBlk
)
```

Encrypts one 16-byte AES-128 block using read-only CPU-feature-dispatched hardware AES when available, or constant-time table-free software AES otherwise.

| Parameter | Description |
| --- | --- |
| `cpuFeatureFlags` | Read-only CPU feature flags from BasaltBootPlatformExt (pass 0 to force software path). |
| `rk` | Expanded 176-byte AES-128 round-key buffer. |
| `inBlk` | 16-byte input plaintext block. |
| `outBlk` | 16-byte destination ciphertext block (may alias &lt;paramref name="inBlk"/&gt;). |

### Aes128EncryptBlockSoftwareCt

```csharp
public static void Aes128EncryptBlockSoftwareCt(
    byte[] rk,
    byte[] inBlk,
    byte[] outBlk
)
```

Encrypts one 16-byte AES-128 block using strictly constant-time table-free software AES and immediately wipes internal state.

| Parameter | Description |
| --- | --- |
| `rk` | Expanded 176-byte AES-128 round-key buffer. |
| `inBlk` | 16-byte input block. |
| `outBlk` | 16-byte output block. |

### ConstantTimeEquals

```csharp
public static bool ConstantTimeEquals(
    byte[] a,
    int aOff,
    byte[] b,
    int bOff,
    int len
)
```

Compares &lt;paramref name="len"/&gt; bytes of &lt;paramref name="a"/&gt; and &lt;paramref name="b"/&gt; in constant time without early exit.

| Parameter | Description |
| --- | --- |
| `a` | First byte array. |
| `aOff` | Offset into &lt;paramref name="a"/&gt;. |
| `b` | Second byte array. |
| `bOff` | Offset into &lt;paramref name="b"/&gt;. |
| `len` | Number of bytes to compare. |

**Returns** True only when every byte matches.

### EnsureTables

```csharp
public static void EnsureTables()
```

Initializes the Keccak-f\[1600\] round constants and permutation tables once.

### ExpandAes128KeyCt

```csharp
public static void ExpandAes128KeyCt(byte[] key, byte[] rk)
```

Expands a 16-byte AES-128 key into 176 bytes of round keys using the constant-time algebraic S-box.

| Parameter | Description |
| --- | --- |
| `key` | 16-byte AES-128 key. |
| `rk` | 176-byte destination round-key array. |

### RunSelfTests

```csharp
public static bool RunSelfTests()
```

Runs FIPS 202 SHAKE256, constant-time AES S-box, and FIPS 197 AES-128 software and hardware-dispatched KAT self-tests.

**Returns** True when every vector and zeroization check passes.

### Shake256MappedOnce

```csharp
public static void Shake256MappedOnce(
    ulong vaddr,
    ulong len,
    byte[] outBuf,
    int outOff,
    int outLen
)
```

Computes one-shot FIPS 202 SHAKE256 over mapped Ring-3 virtual memory and wipes the sponge state before returning.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped readable Ring-3 virtual base address. |
| `len` | Exact byte length to hash. |
| `outBuf` | Output byte array. |
| `outOff` | Starting output offset. |
| `outLen` | Desired output byte length. |

### Shake256Once

```csharp
public static void Shake256Once(
    byte[] data,
    int off,
    int len,
    byte[] outBuf,
    int outOff,
    int outLen
)
```

Computes one-shot FIPS 202 SHAKE256 over &lt;paramref name="data"/&gt; and wipes the sponge state before returning.

| Parameter | Description |
| --- | --- |
| `data` | Input byte array. |
| `off` | Starting offset in &lt;paramref name="data"/&gt;. |
| `len` | Input byte length. |
| `outBuf` | Output byte array. |
| `outOff` | Starting output offset. |
| `outLen` | Desired output byte length. |

### ShakeAbsorb

```csharp
public static void ShakeAbsorb(byte[] data, int off, int len)
```

Absorbs &lt;paramref name="len"/&gt; bytes from &lt;paramref name="data"/&gt; starting at &lt;paramref name="off"/&gt; into the active SHAKE sponge.

| Parameter | Description |
| --- | --- |
| `data` | Source byte array. |
| `off` | Starting byte offset. |
| `len` | Exact number of bytes to absorb. |

### ShakeAbsorbByte

```csharp
public static void ShakeAbsorbByte(byte b)
```

Absorbs a single byte into the active SHAKE sponge.

| Parameter | Description |
| --- | --- |
| `b` | Byte value to absorb. |

### ShakeAbsorbMapped

```csharp
public static void ShakeAbsorbMapped(ulong vaddr, ulong len)
```

Absorbs &lt;paramref name="len"/&gt; bytes directly from mapped Ring-3 virtual address &lt;paramref name="vaddr"/&gt; into the active SHAKE sponge.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped readable Ring-3 virtual base address. |
| `len` | Exact byte length to absorb. |

### ShakeFinalize

```csharp
public static void ShakeFinalize()
```

Applies FIPS 202 SHAKE domain padding (`0x1F .. 0x80`) and prepares the sponge for squeezing.

### ShakeInit

```csharp
public static void ShakeInit(int rate)
```

Initializes the Keccak sponge for SHAKE128 (&lt;paramref name="rate"/&gt; = 168) or SHAKE256 (&lt;paramref name="rate"/&gt; = 136).

| Parameter | Description |
| --- | --- |
| `rate` | Sponge rate in bytes (168 for SHAKE128, 136 for SHAKE256). |

### ShakeSqueeze

```csharp
public static void ShakeSqueeze(byte[] outBuf, int outOff, int outLen)
```

Squeezes &lt;paramref name="outLen"/&gt; bytes from the finalized SHAKE sponge into &lt;paramref name="outBuf"/&gt; at &lt;paramref name="outOff"/&gt;.

| Parameter | Description |
| --- | --- |
| `outBuf` | Destination byte array. |
| `outOff` | Starting destination offset. |
| `outLen` | Exact number of bytes to squeeze. |

### ShakeSqueezeByte

```csharp
public static byte ShakeSqueezeByte()
```

Squeezes one byte from the finalized SHAKE sponge, permuting automatically across block boundaries.

**Returns** Next output byte from the SHAKE XOF stream.

### SubByteConstantTime

```csharp
public static byte SubByteConstantTime(byte x)
```

Computes one FIPS 197 AES SubBytes substitution algebraically over GF(2^8) in strict constant time with zero lookup tables.

| Parameter | Description |
| --- | --- |
| `x` | Input byte value (0..255). |

**Returns** Substituted S-box output byte.

### ZeroBytes

```csharp
public static void ZeroBytes(byte[] buf, int off, int len)
```

Wipes &lt;paramref name="len"/&gt; bytes in &lt;paramref name="buf"/&gt; starting at &lt;paramref name="off"/&gt; and issues a memory fence.

| Parameter | Description |
| --- | --- |
| `buf` | Sensitive byte array to zero. |
| `off` | Starting offset. |
| `len` | Number of bytes to zero. |

### ZeroSpongeState

```csharp
public static void ZeroSpongeState()
```

Resets and wipes all Keccak sponge state and scratch buffers.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_aesSt` | `byte[]` | Reusable 16-byte AES state buffer for constant-time software AES-128 block encryption. |
| `_aesTmp` | `byte[]` | Reusable 16-byte AES MixColumns temporary buffer. |
| `_bc` | `ulong[]` | Keccak Theta column parity scratch array. |
| `_buf` | `byte[]` | Active sponge block staging buffer (up to 168-byte SHAKE128 rate). |
| `_pi` | `int[]` | Keccak-f\[1600\] Pi lane permutation indices. |
| `_pos` | `int` | Current byte index within &lt;see cref="_buf"/&gt;. |
| `_rate` | `int` | Active sponge rate in bytes (136 for SHAKE256, 168 for SHAKE128). |
| `_rc` | `ulong[]` | Keccak-f\[1600\] 24-round Iota constants. |
| `_rot` | `int[]` | Keccak-f\[1600\] Rho bit rotation amounts. |
| `_st` | `ulong[]` | Active 25-lane Keccak-f\[1600\] sponge state. |
| `_tablesReady` | `bool` | True once Keccak permutation tables are initialized. |

[ExtractSpongeBlock](#extractspongeblock) / [GfMulCt](#gfmulct) / [KeccakF1600](#keccakf1600) / [Rotl64](#rotl64) / [Rotl8](#rotl8) / [XtimeCt](#xtimect)

### ExtractSpongeBlock

```csharp
private static void ExtractSpongeBlock()
```

Copies the active rate bytes from &lt;see cref="_st"/&gt; into &lt;see cref="_buf"/&gt; in little-endian lane order.

### GfMulCt

```csharp
private static uint GfMulCt(uint a, uint b)
```

Multiplies two GF(2^8) elements modulo x^8 + x^4 + x^3 + x + 1 in strict branchless constant time.

| Parameter | Description |
| --- | --- |
| `a` | First GF(2^8) operand. |
| `b` | Second GF(2^8) operand. |

**Returns** Product in GF(2^8).

### KeccakF1600

```csharp
private static void KeccakF1600()
```

Executes the 24-round Keccak-f\[1600\] permutation in place on &lt;see cref="_st"/&gt;.

### Rotl64

```csharp
private static ulong Rotl64(ulong v, int n)
```

Rotates a 64-bit value left by &lt;paramref name="n"/&gt; bits.

| Parameter | Description |
| --- | --- |
| `v` | Input 64-bit word. |
| `n` | Shift count (1..63). |

**Returns** Rotated 64-bit word.

### Rotl8

```csharp
private static uint Rotl8(uint v, int n)
```

Rotates an 8-bit value left by &lt;paramref name="n"/&gt; bits.

| Parameter | Description |
| --- | --- |
| `v` | Input byte. |
| `n` | Shift count (1..7). |

**Returns** Rotated byte value.

### XtimeCt

```csharp
private static uint XtimeCt(uint b)
```

Multiplies a GF(2^8) byte by x modulo x^8 + x^4 + x^3 + x + 1 without secret-dependent branches.

| Parameter | Description |
| --- | --- |
| `b` | Input byte value. |

**Returns** Product byte value.
