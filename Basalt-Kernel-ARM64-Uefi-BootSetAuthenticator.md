[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.BootSetAuthenticator`

**Declared access** `internal`

Pure zero-allocation SHA-256 and RSA-2048 PKCS#1 v1.5 pre-execution boot-set verifier pinned to the Basalt DB public key.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `RequiredBaseSipCount` | `int` | Exact count of required Base OS Ring-3 SIP executables. |

[HasManifestMarker](#hasmanifestmarker) / [IsBaseSipTag](#isbasesiptag) / [VerifyBootSet](#verifybootset) / [ComputeSha256](#computesha256) / [VerifyRsa2048Sha256Signature](#verifyrsa2048sha256signature)

### HasManifestMarker

```csharp
internal static bool HasManifestMarker(byte* bootCfgPtr, int bootCfgLen)
```

Checks whether `bootCfgPtr` contains the signed boot-set manifest header marker.

| Parameter | Description |
| --- | --- |
| `bootCfgPtr` | Pointer to ASCII BOOT.CFG bytes. |
| `bootCfgLen` | Byte length of BOOT.CFG. |

**Returns** True when `# BASALT-BOOTSET-V1` appears as a line.

### IsBaseSipTag

```csharp
internal static bool IsBaseSipTag(ulong nameTag)
```

Checks whether a staged image tag identifies a verification harness or non-Base binary.

| Parameter | Description |
| --- | --- |
| `nameTag` | 8-byte little-endian ASCII image tag. |

**Returns** True when the tag is one of the seven canonical Base OS SIP tags.

### VerifyBootSet

```csharp
internal static BootSetAuthResult VerifyBootSet(
    byte* bootCfgPtr,
    int bootCfgLen,
    in BootConfig parsedCfg,
    bool loadOptionsOverrideForbidden,
    uint expectedPeMachine,
    byte* kernelPtr,
    nuint kernelLen,
    uint stagedCount,
    ulong* tags,
    byte** dataPtrs,
    nuint* lengths
)
```

Validates a signed Base OS `BOOT.CFG`, boot policy, LoadOptions restriction, kernel binary, and exact seven Base SIPs.

| Parameter | Description |
| --- | --- |
| `bootCfgPtr` | Pointer to the slot's ASCII `BOOT.CFG` buffer. |
| `bootCfgLen` | Exact byte length of `BOOT.CFG`. |
| `parsedCfg` | Boot configuration parsed from `bootCfgPtr`. |
| `loadOptionsOverrideForbidden` | True when non-empty UEFI LoadOptions attempted to alter a policy-locked field. |
| `expectedPeMachine` | Running architecture PE32+ machine code (`0x8664` or `0xAA64`). |
| `kernelPtr` | Pointer to the slot's staged kernel EFI binary. |
| `kernelLen` | Exact byte length of the staged kernel EFI binary. |
| `stagedCount` | Number of staged binaries in the candidate slot. |
| `tags` | Pointer to array of `stagedCount` staged image tags. |
| `dataPtrs` | Pointer to array of `stagedCount` readable image pointers. |
| `lengths` | Pointer to array of `stagedCount` exact image lengths. |

**Returns** [`BootSetAuthResult.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-BootSetAuthResult) when the complete boot set is authentic, or the first failure reason.

### ComputeSha256

```csharp
internal static void ComputeSha256(byte* data, nuint length, byte* out32)
```

Computes a standard FIPS 180-4 SHA-256 digest without heap allocations or vector instructions.

| Parameter | Description |
| --- | --- |
| `data` | Pointer to input bytes. |
| `length` | Exact byte count to hash. |
| `out32` | Pointer to 32-byte destination buffer. |

### VerifyRsa2048Sha256Signature

```csharp
internal static bool VerifyRsa2048Sha256Signature(
    byte* data,
    nuint dataLen,
    byte* sig256
)
```

Verifies an RSASSA-PKCS1-v1_5 SHA-256 signature against the pinned Basalt DB RSA-2048 modulus (e = 65537).

| Parameter | Description |
| --- | --- |
| `data` | Signed payload bytes. |
| `dataLen` | Length of `data` in bytes. |
| `sig256` | 256-byte big-endian RSA-2048 signature. |

**Returns** True when signature decryption and PKCS#1 v1.5 SHA-256 DigestInfo padding match.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `RsaLimbs` | `int` | Count of 32-bit limbs representing a 2048-bit RSA modulus. |
| `TagAhci` | `ulong` | 8-byte little-endian ASCII tag for AHCI.EXE. |
| `TagConsole` | `ulong` | 8-byte little-endian ASCII tag for CONSOLE.EXE. |
| `TagFs` | `ulong` | 8-byte little-endian ASCII tag for FS.EXE. |
| `TagNet` | `ulong` | 8-byte little-endian ASCII tag for NET.EXE. |
| `TagNvme` | `ulong` | 8-byte little-endian ASCII tag for NVME.EXE. |
| `TagSupervisor` | `ulong` | 8-byte little-endian ASCII tag for SUPERVISOR.EXE. |
| `TagXhci` | `ulong` | 8-byte little-endian ASCII tag for XHCI.EXE. |

[Sha256Compress](#sha256compress) / [Rotr32](#rotr32) / [LoadBigEndianToLimbs](#loadbigendiantolimbs) / [StoreLimbsToBigEndian](#storelimbstobigendian) / [CopyLimbs](#copylimbs) / [CompareLimbs](#comparelimbs) / [ComputeMontInv32](#computemontinv32) / [ComputeMontR2](#computemontr2) / [MontMul](#montmul) / [PopulateDbModulusBytes](#populatedbmodulusbytes) / [WriteMod16](#writemod16) / [CheckPeMachine](#checkpemachine) / [MatchSipManifestLine](#matchsipmanifestline) / [SipSlotForTag](#sipslotfortag) / [IsValidVersion](#isvalidversion) / [ConstantTimeEquals32](#constanttimeequals32) / [TryParseHexBytes](#tryparsehexbytes) / [HexValue](#hexvalue) / [EqualsAscii](#equalsascii) / [StartsWithAscii](#startswithascii)

### Sha256Compress

```csharp
private static void Sha256Compress(byte* block, uint* h, uint* k, uint* w)
```

Executes one SHA-256 compression round over a 64-byte block.

| Parameter | Description |
| --- | --- |
| `block` | Pointer to 64 input bytes. |
| `h` | Eight-word running hash state updated in place. |
| `k` | 64 SHA-256 round constants. |
| `w` | Scratch 64-word message schedule buffer. |

### Rotr32

```csharp
private static uint Rotr32(uint v, int bits)
```

Rotates a 32-bit unsigned word right by `bits` positions.

| Parameter | Description |
| --- | --- |
| `v` | Input 32-bit value. |
| `bits` | Right rotation count (1..31). |

**Returns** Rotated 32-bit value.

### LoadBigEndianToLimbs

```csharp
private static void LoadBigEndianToLimbs(byte* src256, uint* dst64)
```

Loads 256 big-endian bytes into 64 little-endian 32-bit limbs.

| Parameter | Description |
| --- | --- |
| `src256` | 256-byte big-endian buffer. |
| `dst64` | 64-limb little-endian output buffer. |

### StoreLimbsToBigEndian

```csharp
private static void StoreLimbsToBigEndian(uint* src64, byte* dst256)
```

Stores 64 little-endian 32-bit limbs into 256 big-endian bytes.

| Parameter | Description |
| --- | --- |
| `src64` | 64-limb little-endian input buffer. |
| `dst256` | 256-byte big-endian output buffer. |

### CopyLimbs

```csharp
private static void CopyLimbs(uint* src, uint* dst)
```

Copies 64 32-bit limbs from `src` to `dst`.

| Parameter | Description |
| --- | --- |
| `src` | Source 64-limb buffer. |
| `dst` | Destination 64-limb buffer. |

### CompareLimbs

```csharp
private static int CompareLimbs(uint* a, uint* b)
```

Compares two 64-limb unsigned integers.

| Parameter | Description |
| --- | --- |
| `a` | First operand. |
| `b` | Second operand. |

**Returns** -1 if a &lt; b, 0 if equal, or 1 if a &gt; b.

### ComputeMontInv32

```csharp
private static uint ComputeMontInv32(uint n0)
```

Computes `-n0^-1 mod 2^32` using Newton-Raphson iterations.

| Parameter | Description |
| --- | --- |
| `n0` | Least significant odd 32-bit limb of modulus N. |

**Returns** 32-bit Montgomery inverse constant.

### ComputeMontR2

```csharp
private static void ComputeMontR2(uint* modN, uint* outR2)
```

Computes `R^2 mod N` where `R = 2^2048` by repeated modular doubling.

| Parameter | Description |
| --- | --- |
| `modN` | 64-limb RSA-2048 modulus N. |
| `outR2` | Destination 64-limb buffer receiving `R^2 mod N`. |

### MontMul

```csharp
private static void MontMul(
    uint* a,
    uint* b,
    uint* modN,
    uint n0Inv,
    uint* outRes,
    uint* t
)
```

Computes CIOS Montgomery multiplication `a * b * R^-1 mod N`.

| Parameter | Description |
| --- | --- |
| `a` | 64-limb operand A. |
| `b` | 64-limb operand B. |
| `modN` | 64-limb odd modulus N. |
| `n0Inv` | Precomputed `-N[0]^-1 mod 2^32`. |
| `outRes` | Destination 64-limb product. |
| `t` | Scratch 130-limb accumulator. |

### PopulateDbModulusBytes

```csharp
private static void PopulateDbModulusBytes(byte* dst)
```

Populates the pinned 256-byte big-endian RSA-2048 modulus matching `PeAuthenticodeVerifier.gs`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 256-byte buffer. |

### WriteMod16

```csharp
private static void WriteMod16(byte* dst, int off, ulong hi, ulong lo)
```

Writes 16 big-endian bytes into `dst` starting at `off`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination buffer. |
| `off` | Starting byte offset. |
| `hi` | First 8 big-endian bytes. |
| `lo` | Second 8 big-endian bytes. |

### CheckPeMachine

```csharp
private static bool CheckPeMachine(byte* data, nuint length, uint expectedMachine)
```

Verifies that a staged binary starts with a valid PE32+ header matching `expectedMachine`.

| Parameter | Description |
| --- | --- |
| `data` | Pointer to PE32+ bytes. |
| `length` | Exact byte length. |
| `expectedMachine` | Expected COFF machine code (`0x8664` or `0xAA64`). |

**Returns** True when the header and machine code match.

### MatchSipManifestLine

```csharp
private static int MatchSipManifestLine(
    byte* line,
    int lineLen,
    out int valOffset
)
```

Maps one `# sip.<NAME>.EXE=` manifest line prefix to its canonical slot index (0..6).

| Parameter | Description |
| --- | --- |
| `line` | Pointer to ASCII line. |
| `lineLen` | Line length in bytes. |
| `valOffset` | Receives the offset immediately following `=`. |

**Returns** Canonical slot index 0..6, or -1 if unrecognized.

### SipSlotForTag

```csharp
private static int SipSlotForTag(ulong tag)
```

Maps a staged 8-byte ASCII image tag to its canonical Base SIP slot index (0..6).

| Parameter | Description |
| --- | --- |
| `tag` | 8-byte little-endian ASCII tag. |

**Returns** Canonical slot index 0..6, or -1 if not a Base SIP.

### IsValidVersion

```csharp
private static bool IsValidVersion(byte* ptr, int len)
```

Validates that a manifest version field contains 1..32 ASCII digits, letters, dots, or hyphens.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to version text. |
| `len` | Length in bytes. |

**Returns** True when syntactically valid.

### ConstantTimeEquals32

```csharp
private static bool ConstantTimeEquals32(byte* a, byte* b)
```

Compares two 32-byte digests in constant time.

| Parameter | Description |
| --- | --- |
| `a` | First 32-byte buffer. |
| `b` | Second 32-byte buffer. |

**Returns** True when all 32 bytes match.

### TryParseHexBytes

```csharp
private static bool TryParseHexBytes(byte* hex, int hexLen, byte* dst, int outLen)
```

Decodes exact `outLen` bytes from lowercase or uppercase hexadecimal ASCII.

| Parameter | Description |
| --- | --- |
| `hex` | Pointer to hexadecimal text. |
| `hexLen` | Text length in bytes. |
| `dst` | Destination byte buffer. |
| `outLen` | Expected decoded byte count. |

**Returns** True when length and all digits are valid.

### HexValue

```csharp
private static int HexValue(byte c)
```

Converts one ASCII hexadecimal digit to its numeric nibble value.

| Parameter | Description |
| --- | --- |
| `c` | ASCII byte. |

**Returns** Value 0..15, or -1 if invalid.

### EqualsAscii

```csharp
private static bool EqualsAscii(byte* ptr, int len, string literal)
```

Checks whether an ASCII slice equals a literal string.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to ASCII bytes. |
| `len` | Slice byte length. |
| `literal` | Expected ASCII literal. |

**Returns** True when lengths and bytes match.

### StartsWithAscii

```csharp
private static bool StartsWithAscii(byte* ptr, int len, string prefix)
```

Checks whether an ASCII slice starts with a literal prefix.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to ASCII bytes. |
| `len` | Slice byte length. |
| `prefix` | Expected ASCII prefix. |

**Returns** True when the slice begins with `prefix`.
