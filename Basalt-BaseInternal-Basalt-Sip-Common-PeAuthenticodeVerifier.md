[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.PeAuthenticodeVerifier`

**Declared access** `public`

Pure Ring-3 G# Microsoft PE32+ Authenticode SHA-256 and RSA-2048 PKCS#1 v1.5 verifier pinned to the Basalt OS Release DB 2026 key.

## Public members

### Prewarm

```csharp
public static void Prewarm()
```

Initializes pinned DB RSA-2048 modulus limbs and Montgomery precomputation tables.

### VerifyMappedPe

```csharp
public static bool VerifyMappedPe(ulong baseAddr, ulong byteLen)
```

Verifies a mapped PE32+ executable's Microsoft Authenticode SHA-256 digest and RSA-2048 PKCS#7 signature against the pinned Basalt OS Release DB 2026 key.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped readable virtual base address of the PE32+ binary. |
| `byteLen` | Exact file byte length of the PE32+ binary. |

**Returns** True when headers, Authenticode PE SHA-256 digest, and RSA-2048 PKCS#7 signature all verify cleanly.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `Limbs` | `int` | Number of 32-bit limbs in a 2048-bit RSA integer (64 \* 32 = 2048 bits). |
| `MaxSections` | `int` | Maximum COFF section headers handled during PE32+ Authenticode hashing. |
| `_attrHash` | `byte[]` | Static 32-byte SHA-256 digest of DER SET-tagged authenticatedAttributes. |
| `_attrTagBuf` | `byte[]` | Static 256-byte DER tag-rewritten staging buffer for authenticatedAttributes hashing. |
| `_dbModBytes` | `byte[]` | Static 256-byte big-endian RSA-2048 modulus N for Basalt OS Release DB 2026. |
| `_emBytes` | `byte[]` | Static 256-byte decrypted RSA PKCS#1 v1.5 block output buffer. |
| `_initialized` | `bool` | True once modulus limbs and Montgomery constants have been initialized. |
| `_limbOne` | `uint[]` | Static 64-limb constant 1 in little-endian limb form. |
| `_modN` | `uint[]` | Static 64-limb little-endian RSA-2048 modulus N. |
| `_montR2` | `uint[]` | Static 64-limb Montgomery R^2 mod N precomputation for fast modular multiplication. |
| `_montT` | `uint[]` | Static 130-limb CIOS product accumulator for Montgomery multiplication. |
| `_n0Inv` | `uint` | Static 32-bit Montgomery inverse `-N[0]^(-1) mod 2^32`. |
| `_peDigest` | `byte[]` | Static 32-byte computed PE Authenticode SHA-256 digest. |
| `_rsaAcc` | `uint[]` | Static 64-limb accumulator for RSA exponentiation. |
| `_rsaBase` | `uint[]` | Static 64-limb base value for RSA exponentiation. |
| `_rsaTmp` | `uint[]` | Static 64-limb temporary buffer for RSA exponentiation. |
| `_secRawPtr` | `ulong[]` | Static work buffer for sorted section raw file offsets. |
| `_secRawSize` | `ulong[]` | Static work buffer for sorted section raw byte sizes. |
| `_sha256Prefix` | `byte[]` | Static 19-byte ASN.1 DER DigestInfo prefix for SHA-256 PKCS#1 v1.5 signatures. |
| `_sigBytes` | `byte[]` | Static 256-byte signature byte staging buffer. |
| `_spcHash` | `byte[]` | Static 32-byte SHA-256 digest of SpcIndirectDataContent value octets. |

[CompareLimbs](#comparelimbs) / [ComputeAuthenticodeSha256](#computeauthenticodesha256) / [ComputeMontInv32](#computemontinv32) / [ComputeMontR2](#computemontr2) / [CopyLimbs](#copylimbs) / [LoadBigEndianToLimbs](#loadbigendiantolimbs) / [MatchesOidMessageDigest](#matchesoidmessagedigest) / [MatchesOidSignedData](#matchesoidsigneddata) / [MatchesOidSpcIndirectData](#matchesoidspcindirectdata) / [MontMul](#montmul) / [PopulateDbModulusBytes](#populatedbmodulusbytes) / [PopulateSha256Prefix](#populatesha256prefix) / [ReadDerTlv](#readdertlv) / [StoreLimbsToBigEndian](#storelimbstobigendian) / [VerifyAuthenticatedAttributes](#verifyauthenticatedattributes) / [VerifyPkcs7SignedData](#verifypkcs7signeddata) / [VerifyRsa2048Pkcs1Sha256](#verifyrsa2048pkcs1sha256) / [VerifySpcIndirectData](#verifyspcindirectdata) / [WriteMod16](#writemod16)

### CompareLimbs

```csharp
private static int CompareLimbs(uint[] a, uint[] b)
```

Compares two 64-limb little-endian unsigned integers.

| Parameter | Description |
| --- | --- |
| `a` | First operand. |
| `b` | Second operand. |

**Returns** -1 if a &lt; b, 0 if equal, 1 if a &gt; b.

### ComputeAuthenticodeSha256

```csharp
private static bool ComputeAuthenticodeSha256(
    ulong baseAddr,
    ulong optOff,
    ulong optSize,
    int sectionCount,
    ulong unsignedLen
)
```

Computes the Microsoft PE32+ Authenticode SHA-256 digest into &lt;see cref="_peDigest"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped PE32+ virtual base address. |
| `optOff` | Byte offset of OptionalHeader. |
| `optSize` | Byte size of OptionalHeader. |
| `sectionCount` | Number of COFF section headers. |
| `unsignedLen` | Unsigned PE byte length excluding trailing Certificate Table. |

**Returns** True when all sections are in bounds and the digest was computed.

### ComputeMontInv32

```csharp
private static uint ComputeMontInv32(uint n0)
```

Computes `-n0^(-1) mod 2^32` using Newton-Raphson iteration for Montgomery reduction.

| Parameter | Description |
| --- | --- |
| `n0` | Least-significant odd 32-bit limb of modulus N. |

**Returns** 32-bit Montgomery inverse constant.

### ComputeMontR2

```csharp
private static void ComputeMontR2(uint[] modN, uint[] outR2)
```

Computes `R^2 mod N` where `R = 2^2048` via repeated modular doubling from `1`.

| Parameter | Description |
| --- | --- |
| `modN` | 64-limb little-endian modulus N. |
| `outR2` | Receives 64-limb `R^2 mod N`. |

### CopyLimbs

```csharp
private static void CopyLimbs(uint[] src, uint[] dst)
```

Copies 64 limbs from &lt;paramref name="src"/&gt; to &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Source 64-limb array. |
| `dst` | Destination 64-limb array. |

### LoadBigEndianToLimbs

```csharp
private static void LoadBigEndianToLimbs(byte[] src256, uint[] dst64)
```

Converts a 256-byte big-endian unsigned integer into 64 little-endian 32-bit limbs.

| Parameter | Description |
| --- | --- |
| `src256` | Source 256-byte big-endian buffer. |
| `dst64` | Destination 64-limb array. |

### MatchesOidMessageDigest

```csharp
private static bool MatchesOidMessageDigest(ulong addr, ulong len)
```

Checks whether mapped OID value bytes match PKCS#9 messageDigest (`1.2.840.113549.1.9.4`).

| Parameter | Description |
| --- | --- |
| `addr` | Mapped OID value address. |
| `len` | OID byte length. |

**Returns** True on exact match.

### MatchesOidSignedData

```csharp
private static bool MatchesOidSignedData(ulong addr, ulong len)
```

Checks whether mapped OID value bytes match PKCS#7 SignedData (`1.2.840.113549.1.7.2`).

| Parameter | Description |
| --- | --- |
| `addr` | Mapped OID value address. |
| `len` | OID byte length. |

**Returns** True on exact match.

### MatchesOidSpcIndirectData

```csharp
private static bool MatchesOidSpcIndirectData(ulong addr, ulong len)
```

Checks whether mapped OID value bytes match SPC_INDIRECT_DATA_CONTENT (`1.3.6.1.4.1.311.2.1.4`).

| Parameter | Description |
| --- | --- |
| `addr` | Mapped OID value address. |
| `len` | OID byte length. |

**Returns** True on exact match.

### MontMul

```csharp
private static void MontMul(uint[] a, uint[] b, uint[] dst)
```

Computes CIOS Montgomery multiplication `dst = (a * b * R^(-1)) mod N` on 64-limb 2048-bit integers.

| Parameter | Description |
| --- | --- |
| `a` | First 64-limb Montgomery-domain operand. |
| `b` | Second 64-limb Montgomery-domain operand. |
| `dst` | Output 64-limb result buffer. |

### PopulateDbModulusBytes

```csharp
private static void PopulateDbModulusBytes()
```

Populates the 256-byte big-endian RSA-2048 modulus N pinned to Basalt OS Release DB 2026.

### PopulateSha256Prefix

```csharp
private static void PopulateSha256Prefix()
```

Populates the 19-byte ASN.1 DER DigestInfo prefix for SHA-256 PKCS#1 v1.5 verification.

### ReadDerTlv

```csharp
private static bool ReadDerTlv(
    ulong baseAddr,
    ulong pos,
    ulong end,
    out byte outTag,
    out ulong outValOff,
    out ulong outValLen,
    out ulong outNextPos
)
```

Reads one ASN.1 DER Tag-Length-Value element within `[pos, end)`.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Buffer base address. |
| `pos` | Starting offset. |
| `end` | Exclusive buffer end offset. |
| `outTag` | Receives DER tag byte. |
| `outValOff` | Receives starting offset of content octets. |
| `outValLen` | Receives byte length of content octets. |
| `outNextPos` | Receives offset immediately following this TLV. |

**Returns** True when the TLV fits cleanly inside `[pos, end)`.

### StoreLimbsToBigEndian

```csharp
private static void StoreLimbsToBigEndian(uint[] src64, byte[] dst256)
```

Converts 64 little-endian 32-bit limbs into a 256-byte big-endian unsigned integer.

| Parameter | Description |
| --- | --- |
| `src64` | Source 64-limb array. |
| `dst256` | Destination 256-byte big-endian buffer. |

### VerifyAuthenticatedAttributes

```csharp
private static bool VerifyAuthenticatedAttributes(
    ulong baseAddr,
    ulong start,
    ulong end
)
```

Scans SignerInfo authenticatedAttributes and verifies the messageDigest attribute matches &lt;see cref="_spcHash"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | PKCS#7 base address. |
| `start` | Start offset of attributes inside `[0] IMPLICIT`. |
| `end` | Exclusive end offset. |

**Returns** True when a valid messageDigest attribute matches &lt;see cref="_spcHash"/&gt;.

### VerifyPkcs7SignedData

```csharp
private static bool VerifyPkcs7SignedData(ulong baseAddr, ulong len)
```

Parses DER PKCS#7 Authenticode SignedData and verifies embedded PE digest, messageDigest attribute, and RSA-2048 signature.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Virtual address of the DER ContentInfo structure. |
| `len` | Available byte length inside WIN_CERTIFICATE. |

**Returns** True when the full Authenticode cryptographic chain verifies.

### VerifyRsa2048Pkcs1Sha256

```csharp
private static bool VerifyRsa2048Pkcs1Sha256(byte[] hash32, byte[] sig256)
```

Verifies a 256-byte RSA-2048 PKCS#1 v1.5 SHA-256 signature with public exponent e = 65537 against &lt;see cref="_modN"/&gt;.

| Parameter | Description |
| --- | --- |
| `hash32` | Expected 32-byte SHA-256 digest. |
| `sig256` | 256-byte big-endian RSA signature bytes. |

**Returns** True when `sig^65537 mod N` matches the exact PKCS#1 v1.5 SHA-256 DigestInfo block.

### VerifySpcIndirectData

```csharp
private static bool VerifySpcIndirectData(ulong baseAddr, ulong start, ulong end)
```

Parses EncapsulatedContentInfo (SPC_INDIRECT_DATA_CONTENT), checks embedded SHA-256 against &lt;see cref="_peDigest"/&gt;, and hashes SpcIndirectDataContent value octets into &lt;see cref="_spcHash"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | PKCS#7 base address. |
| `start` | Start offset inside PKCS#7 buffer. |
| `end` | Exclusive end offset. |

**Returns** True when the embedded Authenticode digest matches &lt;see cref="_peDigest"/&gt;.

### WriteMod16

```csharp
private static void WriteMod16(int off, ulong hi, ulong lo)
```

Writes 16 big-endian bytes into &lt;see cref="_dbModBytes"/&gt; starting at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `off` | Starting byte index (0..240, multiple of 16). |
| `hi` | First 8 big-endian bytes packed as a 64-bit word. |
| `lo` | Next 8 big-endian bytes packed as a 64-bit word. |
