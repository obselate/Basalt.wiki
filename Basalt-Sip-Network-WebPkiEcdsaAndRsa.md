[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.WebPkiEcdsaAndRsa`

**Declared access** `public`

Pure-G# WebPKI digital signature verifiers supporting NIST ECDSA P-256 (SHA-256), NIST ECDSA P-384 (SHA-384), RSA-PSS (SHA-256/SHA-384, 2048..4096-bit), and RSA PKCS#1 v1.5 (SHA-256/SHA-384, 2048..4096-bit).

## Public members

[EnsureInitialized](#ensureinitialized) / [RunSelfTest](#runselftest) / [VerifyEcdsaP256](#verifyecdsap256) / [VerifyEcdsaP384](#verifyecdsap384) / [VerifyRsaPkcs1v15](#verifyrsapkcs1v15) / [VerifyRsaPss](#verifyrsapss)

### EnsureInitialized

```csharp
public static void EnsureInitialized()
```

Initializes NIST P-256 and P-384 field, order, Montgomery, and generator constants once.

### RunSelfTest

```csharp
public static bool RunSelfTest()
```

Runs OpenSSL 4.1.1 known-answer verification and 1-bit tamper rejection self-tests for ECDSA P-256, ECDSA P-384, and RSA-PSS-2048.

**Returns** True when every WebPKI KAT passes and every tampered signature is rejected.

### VerifyEcdsaP256

```csharp
public static bool VerifyEcdsaP256(
    byte[] pub65,
    int pubOff,
    byte[] hash32,
    byte[] derSig,
    int sigOff,
    int sigLen
)
```

Verifies an ASN.1 DER ECDSA P-256 signature over 32-byte digest &lt;paramref name="hash32"/&gt; using uncompressed 65-byte SEC1 public key &lt;paramref name="pub65"/&gt;.

| Parameter | Description |
| --- | --- |
| `pub65` | 65-byte uncompressed SEC1 point (`0x04 \|\| X[32] \|\| Y[32]`). |
| `pubOff` | Starting offset in &lt;paramref name="pub65"/&gt;. |
| `hash32` | 32-byte SHA-256 digest of the signed message. |
| `derSig` | ASN.1 DER `SEQUENCE { INTEGER r, INTEGER s }` signature bytes. |
| `sigOff` | Starting offset in &lt;paramref name="derSig"/&gt;. |
| `sigLen` | Exact byte length of &lt;paramref name="derSig"/&gt;. |

**Returns** True when the public key is on P-256 and the signature satisfies ECDSA verification.

### VerifyEcdsaP384

```csharp
public static bool VerifyEcdsaP384(
    byte[] pub97,
    int pubOff,
    byte[] hash48,
    byte[] derSig,
    int sigOff,
    int sigLen
)
```

Verifies an ASN.1 DER ECDSA P-384 signature over 48-byte digest &lt;paramref name="hash48"/&gt; using uncompressed 97-byte SEC1 public key &lt;paramref name="pub97"/&gt;.

| Parameter | Description |
| --- | --- |
| `pub97` | 97-byte uncompressed SEC1 point (`0x04 \|\| X[48] \|\| Y[48]`). |
| `pubOff` | Starting offset in &lt;paramref name="pub97"/&gt;. |
| `hash48` | 48-byte SHA-384 digest of the signed message. |
| `derSig` | ASN.1 DER `SEQUENCE { INTEGER r, INTEGER s }` signature bytes. |
| `sigOff` | Starting offset in &lt;paramref name="derSig"/&gt;. |
| `sigLen` | Exact byte length of &lt;paramref name="derSig"/&gt;. |

**Returns** True when the public key is on P-384 and the signature satisfies ECDSA verification.

### VerifyRsaPkcs1v15

```csharp
public static bool VerifyRsaPkcs1v15(
    byte[] modBe,
    int modOff,
    int modLen,
    uint exp,
    byte[] mHash,
    bool isSha384,
    byte[] sigBe,
    int sigOff,
    int sigLen
)
```

Verifies an RFC 8017 RSASSA-PKCS1-v1_5 signature (SHA-256 or SHA-384) used by public WebPKI X.509v3 Root and Intermediate CAs.

| Parameter | Description |
| --- | --- |
| `modBe` | Big-endian RSA modulus bytes (256..512 bytes). |
| `modOff` | Starting offset in &lt;paramref name="modBe"/&gt;. |
| `modLen` | Exact byte length of modulus. |
| `exp` | Public RSA exponent (odd &gt;= 3). |
| `mHash` | 32-byte SHA-256 or 48-byte SHA-384 digest of the TBS certificate. |
| `isSha384` | True for SHA-384, false for SHA-256. |
| `sigBe` | Big-endian RSA signature bytes of length &lt;paramref name="modLen"/&gt;. |
| `sigOff` | Starting offset in &lt;paramref name="sigBe"/&gt;. |
| `sigLen` | Byte length of &lt;paramref name="sigBe"/&gt;. |

**Returns** True when the PKCS#1 v1.5 signature and DigestInfo match exactly.

### VerifyRsaPss

```csharp
public static bool VerifyRsaPss(
    byte[] modBe,
    int modOff,
    int modLen,
    uint exp,
    byte[] mHash,
    bool isSha384,
    byte[] sigBe,
    int sigOff,
    int sigLen
)
```

Verifies an RFC 8017 RSASSA-PSS signature (SHA-256 when &lt;paramref name="isSha384"/&gt; is false, SHA-384 when true, saltLen == hLen) for a 2048..4096-bit RSA public key.

| Parameter | Description |
| --- | --- |
| `modBe` | Big-endian RSA modulus bytes (256..512 bytes, odd, MSB non-zero). |
| `modOff` | Starting offset in &lt;paramref name="modBe"/&gt;. |
| `modLen` | Exact byte length of modulus. |
| `exp` | Public RSA exponent (odd &gt;= 3, typically 65537). |
| `mHash` | 32-byte SHA-256 or 48-byte SHA-384 digest of the message. |
| `isSha384` | True for SHA-384 / MGF1-SHA384 (hLen=48), false for SHA-256 / MGF1-SHA256 (hLen=32). |
| `sigBe` | Big-endian RSA signature bytes of length &lt;paramref name="modLen"/&gt;. |
| `sigOff` | Starting offset in &lt;paramref name="sigBe"/&gt;. |
| `sigLen` | Byte length of &lt;paramref name="sigBe"/&gt;. |

**Returns** True when the RSA-PSS signature is valid.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_e0` | `uint[]` | Reusable ECC temporary 0..8 (12 words each). |
| `_e1` | `uint[]` | Reusable ECC temporary 1. |
| `_e2` | `uint[]` | Reusable ECC temporary 2. |
| `_e3` | `uint[]` | Reusable ECC temporary 3. |
| `_e4` | `uint[]` | Reusable ECC temporary 4. |
| `_e5` | `uint[]` | Reusable ECC temporary 5. |
| `_e6` | `uint[]` | Reusable ECC temporary 6. |
| `_e7` | `uint[]` | Reusable ECC temporary 7. |
| `_ecPlainOne` | `uint[]` | Reusable ECC constant 1 (12 words). |
| `_ecQxM` | `uint[]` | Active ECDSA public key Q.x in Montgomery form (12 words). |
| `_ecQyM` | `uint[]` | Active ECDSA public key Q.y in Montgomery form (12 words). |
| `_ecR` | `uint[]` | Active curve modulus p pointer scratch (12 words). |
| `_ecS` | `uint[]` | Active ECDSA signature scalar s (12 words). |
| `_ecU1` | `uint[]` | Active ECDSA scalar u1 = z \* w mod n (12 words). |
| `_ecU2` | `uint[]` | Active ECDSA scalar u2 = r \* w mod n (12 words). |
| `_ecW` | `uint[]` | Active ECDSA inverse scalar w = s^(-1) mod n (12 words). |
| `_ecZ` | `uint[]` | Active ECDSA message hash integer z (12 words). |
| `_feOneM` | `uint[]` | Montgomery 1 mod p for active curve (up to 12 words). |
| `_j1X` | `uint[]` | Reusable Jacobian point 1 coordinates. |
| `_j1Y` | `uint[]` | Reusable Jacobian point 1 Y coordinate. |
| `_j1Z` | `uint[]` | Reusable Jacobian point 1 Z coordinate. |
| `_j2X` | `uint[]` | Reusable Jacobian point 2 coordinates. |
| `_j2Y` | `uint[]` | Reusable Jacobian point 2 Y coordinate. |
| `_j2Z` | `uint[]` | Reusable Jacobian point 2 Z coordinate. |
| `_mgfIn` | `byte[]` | Reusable 64-byte MGF1 input buffer (`seed[48] \|\| counter[4]`). |
| `_mgfOut` | `byte[]` | Reusable 48-byte MGF1 hash output block. |
| `_p256BM` | `uint[]` | NIST P-256 curve parameter b in Montgomery form (8 words). |
| `_p256GxM` | `uint[]` | NIST P-256 generator G.x in Montgomery form (8 words). |
| `_p256GyM` | `uint[]` | NIST P-256 generator G.y in Montgomery form (8 words). |
| `_p256N` | `uint[]` | NIST P-256 order n (8 words). |
| `_p256NMinus2` | `uint[]` | NIST P-256 Fermat exponent n - 2 (8 words). |
| `_p256NR2` | `uint[]` | NIST P-256 R^2 mod n (8 words). |
| `_p256P` | `uint[]` | NIST P-256 prime p (8 words). |
| `_p256PMinus2` | `uint[]` | NIST P-256 Fermat exponent p - 2 (8 words). |
| `_p256PR2` | `uint[]` | NIST P-256 R^2 mod p (8 words). |
| `_p384BM` | `uint[]` | NIST P-384 curve parameter b in Montgomery form (12 words). |
| `_p384GxM` | `uint[]` | NIST P-384 generator G.x in Montgomery form (12 words). |
| `_p384GyM` | `uint[]` | NIST P-384 generator G.y in Montgomery form (12 words). |
| `_p384N` | `uint[]` | NIST P-384 order n (12 words). |
| `_p384NMinus2` | `uint[]` | NIST P-384 Fermat exponent n - 2 (12 words). |
| `_p384NR2` | `uint[]` | NIST P-384 R^2 mod n (12 words). |
| `_p384P` | `uint[]` | NIST P-384 prime p (12 words). |
| `_p384PMinus2` | `uint[]` | NIST P-384 Fermat exponent p - 2 (12 words). |
| `_p384PR2` | `uint[]` | NIST P-384 R^2 mod p (12 words). |
| `_pssDb` | `byte[]` | Reusable 512-byte RSA-PSS DB unmasking buffer. |
| `_pssHPrime` | `byte[]` | Reusable 48-byte PSS recomputed H' digest buffer. |
| `_pssMPrime` | `byte[]` | Reusable 112-byte PSS M' staging buffer (`0x00*8 \|\| mHash[48] \|\| salt[48]`). |
| `_ready` | `bool` | True once P-256 and P-384 constants have been initialized. |
| `_rsaEm` | `byte[]` | Reusable 512-byte RSA encoded message byte buffer. |
| `_rsaEmW` | `uint[]` | Reusable RSA recovered encoded message integer em (up to 128 words). |
| `_rsaMod` | `uint[]` | Reusable RSA modulus n (up to 128 words = 4,096 bits). |
| `_rsaR2` | `uint[]` | Reusable RSA Montgomery R^2 mod n (up to 128 words). |
| `_rsaSig` | `uint[]` | Reusable RSA signature integer s (up to 128 words). |

[ComputeModBits](#computemodbits) / [DecodeHex](#decodehex) / [EcJacAdd](#ecjacadd) / [EcJacAddAffine](#ecjacaddaffine) / [EcJacDouble](#ecjacdouble) / [EcScalarMult](#ecscalarmult) / [HexNib](#hexnib) / [MatchesDigestInfoPrefix](#matchesdigestinfoprefix) / [Mgf1Xor](#mgf1xor) / [ParseDerEcdsaSig](#parsederecdsasig) / [ReadDerLenArr](#readderlenarr) / [ReadDerPosIntArr](#readderposintarr) / [RsaRecoverEm](#rsarecoverem) / [VerifyEcdsaCurve](#verifyecdsacurve)

### ComputeModBits

```csharp
private static int ComputeModBits(byte[] modBe, int modOff, int modLen)
```

Computes exact bit length of a big-endian modulus byte slice with non-zero leading byte.

| Parameter | Description |
| --- | --- |
| `modBe` | Big-endian modulus bytes. |
| `modOff` | Starting offset. |
| `modLen` | Byte length. |

**Returns** Bit length of modulus.

### DecodeHex

```csharp
private static void DecodeHex(string hex, byte[] dst)
```

Decodes a lowercase hex ASCII literal string into &lt;paramref name="dst"/&gt; for KAT self-testing.

| Parameter | Description |
| --- | --- |
| `hex` | Even-length lowercase hex string. |
| `dst` | Destination byte array. |

### EcJacAdd

```csharp
private static void EcJacAdd(
    int k,
    uint[] p,
    uint pN0Inv,
    uint[] x1,
    uint[] y1,
    uint[] z1,
    uint[] x2,
    uint[] y2,
    uint[] z2
)
```

Adds general Jacobian point `(x2, y2, z2)` into `(x1, y1, z1)` in place.

| Parameter | Description |
| --- | --- |
| `k` | Limb count. |
| `p` | Field prime modulus. |
| `pN0Inv` | Montgomery reduction parameter. |
| `x1` | First Jacobian X updated in place. |
| `y1` | First Jacobian Y updated in place. |
| `z1` | First Jacobian Z updated in place. |
| `x2` | Second Jacobian X. |
| `y2` | Second Jacobian Y. |
| `z2` | Second Jacobian Z. |

### EcJacAddAffine

```csharp
private static void EcJacAddAffine(
    int k,
    uint[] p,
    uint pN0Inv,
    uint[] x1,
    uint[] y1,
    uint[] z1,
    uint[] qx,
    uint[] qy
)
```

Adds affine point `(qx, qy)` to Jacobian point `(x1, y1, z1)` in place.

| Parameter | Description |
| --- | --- |
| `k` | Limb count. |
| `p` | Field prime modulus. |
| `pN0Inv` | Montgomery reduction parameter. |
| `x1` | First Jacobian X updated in place. |
| `y1` | First Jacobian Y updated in place. |
| `z1` | First Jacobian Z updated in place. |
| `qx` | Affine X in Montgomery form. |
| `qy` | Affine Y in Montgomery form. |

### EcJacDouble

```csharp
private static void EcJacDouble(
    int k,
    uint[] p,
    uint pN0Inv,
    uint[] x,
    uint[] y,
    uint[] z
)
```

Doubles Jacobian point `(x, y, z)` in place for `a = -3` (EFD `dbl-2001-b`).

| Parameter | Description |
| --- | --- |
| `k` | Limb count. |
| `p` | Field prime modulus. |
| `pN0Inv` | Montgomery reduction parameter. |
| `x` | Jacobian X updated in place. |
| `y` | Jacobian Y updated in place. |
| `z` | Jacobian Z updated in place. |

### EcScalarMult

```csharp
private static void EcScalarMult(
    int k,
    uint[] p,
    uint pN0Inv,
    uint[] scalar,
    uint[] pxM,
    uint[] pyM,
    uint[] rx,
    uint[] ry,
    uint[] rz
)
```

Computes `[scalar]P` on a short-Weierstrass curve (`a = -3`) in Montgomery Jacobian coordinates.

| Parameter | Description |
| --- | --- |
| `k` | Limb count (8 or 12). |
| `p` | Field prime modulus. |
| `pN0Inv` | Montgomery reduction parameter for &lt;paramref name="p"/&gt;. |
| `scalar` | Little-endian scalar in `[0, n)`. |
| `pxM` | Affine base point X in Montgomery form. |
| `pyM` | Affine base point Y in Montgomery form. |
| `rx` | Destination Jacobian X coordinate. |
| `ry` | Destination Jacobian Y coordinate. |
| `rz` | Destination Jacobian Z coordinate. |

### HexNib

```csharp
private static uint HexNib(byte c)
```

Decodes one lowercase hex ASCII character into 0..15.

| Parameter | Description |
| --- | --- |
| `c` | ASCII byte. |

**Returns** Nibble value 0..15.

### MatchesDigestInfoPrefix

```csharp
private static bool MatchesDigestInfoPrefix(byte[] buf, int off, bool isSha384)
```

Checks the 19-byte RFC 8017 DER DigestInfo prefix for SHA-256 or SHA-384 at &lt;paramref name="off"/&gt; inside &lt;paramref name="buf"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Decoded EM byte buffer. |
| `off` | Starting offset of DigestInfo. |
| `isSha384` | True for SHA-384, false for SHA-256. |

**Returns** True when all 19 prefix bytes match.

### Mgf1Xor

```csharp
private static void Mgf1Xor(
    byte[] seed,
    int seedOff,
    int hLen,
    bool isSha384,
    byte[] src,
    int srcOff,
    int len,
    byte[] dst
)
```

Computes MGF1(seed, maskLen) using SHA-256 or SHA-384 and XORs it with &lt;paramref name="src"/&gt; into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `seed` | Seed byte array. |
| `seedOff` | Starting offset of seed. |
| `hLen` | Digest length (32 or 48). |
| `isSha384` | True for SHA-384, false for SHA-256. |
| `src` | Masked DB byte array. |
| `srcOff` | Starting offset in &lt;paramref name="src"/&gt;. |
| `len` | Exact byte length to unmask. |
| `dst` | Destination unmasked DB buffer. |

### ParseDerEcdsaSig

```csharp
private static bool ParseDerEcdsaSig(
    byte[] der,
    int off,
    int len,
    int maxCoordBytes,
    int k,
    uint[] outR,
    uint[] outS
)
```

Parses an ASN.1 DER `SEQUENCE { INTEGER r, INTEGER s }` ECDSA signature into two unsigned big integers.

| Parameter | Description |
| --- | --- |
| `der` | Source DER byte array. |
| `off` | Starting offset. |
| `len` | Exact DER byte length. |
| `maxCoordBytes` | Maximum coordinate byte length (32 or 48). |
| `k` | Limb count (8 or 12). |
| `outR` | Destination word array for r. |
| `outS` | Destination word array for s. |

**Returns** True when the DER structure and positive integer encodings are valid.

### ReadDerLenArr

```csharp
private static bool ReadDerLenArr(
    byte[] buf,
    int end,
    ref int pos,
    out int outLen
)
```

Reads one ASN.1 DER length field from a byte array.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `end` | End boundary offset. |
| `pos` | Cursor advanced past length bytes. |
| `outLen` | Receives decoded length. |

**Returns** True on valid short or 1-byte long DER length.

### ReadDerPosIntArr

```csharp
private static bool ReadDerPosIntArr(
    byte[] buf,
    int end,
    ref int pos,
    int maxBytes,
    int k,
    uint[] dst
)
```

Reads one positive ASN.1 DER INTEGER element into &lt;paramref name="dst"/&gt; (up to &lt;paramref name="maxBytes"/&gt; significant bytes).

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `end` | End boundary offset. |
| `pos` | Cursor advanced past INTEGER bytes. |
| `maxBytes` | Maximum unsigned byte length. |
| `k` | Limb count. |
| `dst` | Destination word array. |

**Returns** True when a valid non-negative DER INTEGER was parsed.

### RsaRecoverEm

```csharp
private static bool RsaRecoverEm(
    byte[] modBe,
    int modOff,
    int modLen,
    uint exp,
    byte[] sigBe,
    int sigOff,
    int sigLen
)
```

Computes RSA public verification `em = sig^exp mod modBe` into &lt;see cref="_rsaEm"/&gt; for 2048..4096-bit odd moduli.

| Parameter | Description |
| --- | --- |
| `modBe` | Big-endian RSA modulus bytes (256..512 bytes). |
| `modOff` | Starting offset in &lt;paramref name="modBe"/&gt;. |
| `modLen` | Modulus byte length. |
| `exp` | Public exponent (odd &gt;= 3). |
| `sigBe` | Big-endian signature bytes. |
| `sigOff` | Starting offset in &lt;paramref name="sigBe"/&gt;. |
| `sigLen` | Signature byte length. |

**Returns** True when inputs are valid and `_rsaEm[0..modLen-1]` holds the recovered encoded message.

### VerifyEcdsaCurve

```csharp
private static bool VerifyEcdsaCurve(
    int k,
    int coordBytes,
    uint[] p,
    uint[] pR2,
    uint pN0Inv,
    uint[] n,
    uint[] nR2,
    uint nN0Inv,
    uint[] bM,
    uint[] gxM,
    uint[] gyM,
    uint[] pMinus2,
    uint[] nMinus2,
    byte[] pub,
    int pubOff,
    byte[] hash,
    byte[] derSig,
    int sigOff,
    int sigLen
)
```

Verifies an ASN.1 DER ECDSA signature over a short-Weierstrass NIST curve (`a = -3`) using Montgomery Jacobian arithmetic.

| Parameter | Description |
| --- | --- |
| `k` | Limb count (8 for P-256, 12 for P-384). |
| `coordBytes` | Coordinate byte length (32 for P-256, 48 for P-384). |
| `p` | Field prime modulus. |
| `pR2` | Precomputed `R^2 mod p`. |
| `pN0Inv` | Precomputed `-p[0]^(-1) mod 2^32`. |
| `n` | Subgroup order. |
| `nR2` | Precomputed `R^2 mod n`. |
| `nN0Inv` | Precomputed `-n[0]^(-1) mod 2^32`. |
| `bM` | Curve parameter b in Montgomery form mod p. |
| `gxM` | Generator G.x in Montgomery form mod p. |
| `gyM` | Generator G.y in Montgomery form mod p. |
| `pMinus2` | Field inversion exponent p - 2. |
| `nMinus2` | Scalar inversion exponent n - 2. |
| `pub` | Uncompressed SEC1 public key buffer. |
| `pubOff` | Starting offset in &lt;paramref name="pub"/&gt;. |
| `hash` | Message digest bytes of length &lt;paramref name="coordBytes"/&gt;. |
| `derSig` | ASN.1 DER ECDSA signature bytes. |
| `sigOff` | Starting offset in &lt;paramref name="derSig"/&gt;. |
| `sigLen` | Byte length of &lt;paramref name="derSig"/&gt;. |

**Returns** True when Q is a valid on-curve point and the ECDSA equation holds.
