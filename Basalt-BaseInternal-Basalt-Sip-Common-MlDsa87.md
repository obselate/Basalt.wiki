[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.MlDsa87`

**Declared access** `public`

Pure-G# NIST FIPS 204 finalized ML-DSA-87 post-quantum digital signature key generation, deterministic signing, and verification over the shared constant-time Shake256AndCrypto engine.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Alpha` | `int` | ML-DSA-87 decomposition step alpha = 2 \* gamma2 = (q - 1) / 16. |
| `Beta` | `int` | ML-DSA-87 rejection bound beta = tau \* eta = 120. |
| `CTildeBytes` | `int` | ML-DSA-87 challenge hash c_tilde byte length (64 bytes). |
| `Eta` | `int` | ML-DSA-87 secret key coefficient bound eta = 2. |
| `Gamma1` | `int` | ML-DSA-87 mask range gamma1 = 2^19. |
| `Gamma2` | `int` | ML-DSA-87 low-order rounding range gamma2 = (q - 1) / 32. |
| `K` | `int` | ML-DSA-87 matrix row dimension K = 8. |
| `L` | `int` | ML-DSA-87 matrix column dimension L = 7. |
| `N` | `int` | Polynomial degree N = 256. |
| `Omega` | `int` | ML-DSA-87 maximum total hint ones omega = 75. |
| `PublicKeyBytes` | `int` | ML-DSA-87 public key byte length (32 + 8 \* 320 = 2,592 bytes). |
| `Q` | `int` | ML-DSA prime modulus q = 2^23 - 2^13 + 1. |
| `SignatureBytes` | `int` | ML-DSA-87 signature byte length (64 + 7 \* 640 + 75 + 8 = 4,627 bytes). |
| `Tau` | `int` | ML-DSA-87 challenge Hamming weight tau = 60. |

[KeyGenFromSeed](#keygenfromseed) / [Prewarm](#prewarm) / [RunSelfTest](#runselftest) / [SignFromSeed](#signfromseed) / [Verify](#verify)

### KeyGenFromSeed

```csharp
public static void KeyGenFromSeed(
    byte[] seed32,
    int seedOff,
    byte[] outPk,
    int pkOff
)
```

Deterministically derives the 2,592-byte FIPS 204 ML-DSA-87 public key from a 32-byte seed &lt;paramref name="seed32"/&gt; and wipes secret intermediates.

| Parameter | Description |
| --- | --- |
| `seed32` | Source 32-byte seed array. |
| `seedOff` | Starting offset in &lt;paramref name="seed32"/&gt;. |
| `outPk` | Destination byte array with at least 2,592 bytes from &lt;paramref name="pkOff"/&gt;. |
| `pkOff` | Starting offset in &lt;paramref name="outPk"/&gt;. |

### Prewarm

```csharp
public static void Prewarm()
```

Initializes the shared Keccak engine and the 256-entry NTT twiddle table once before baseline audits.

### RunSelfTest

```csharp
public static bool RunSelfTest()
```

Runs the verified NIST FIPS 204 ML-DSA-87 OpenSSL 4.1.1 known-answer test and single-bit tamper rejections.

**Returns** True when keygen, deterministic signing, verification, and tamper rejections match FIPS 204 bit-for-bit.

### SignFromSeed

```csharp
public static bool SignFromSeed(
    byte[] seed32,
    int seedOff,
    byte[] msg,
    int msgOff,
    int msgLen,
    byte[] outSig,
    int sigOff
)
```

Deterministically signs &lt;paramref name="msg"/&gt; (pure ML-DSA, empty context, rnd = 0) with a 32-byte seed into a 4,627-byte FIPS 204 ML-DSA-87 signature and wipes secret intermediates.

| Parameter | Description |
| --- | --- |
| `seed32` | Source 32-byte seed array. |
| `seedOff` | Starting offset in &lt;paramref name="seed32"/&gt;. |
| `msg` | Message byte array. |
| `msgOff` | Starting offset in &lt;paramref name="msg"/&gt;. |
| `msgLen` | Message byte length. |
| `outSig` | Destination byte array with at least 4,627 bytes from &lt;paramref name="sigOff"/&gt;. |
| `sigOff` | Starting offset in &lt;paramref name="outSig"/&gt;. |

**Returns** True when signing completed within bounded rejection iterations.

### Verify

```csharp
public static bool Verify(
    byte[] pk2592,
    int pkOff,
    byte[] msg,
    int msgOff,
    int msgLen,
    byte[] sig4627,
    int sigOff
)
```

Verifies a 4,627-byte FIPS 204 ML-DSA-87 signature against a 2,592-byte public key (pure ML-DSA, empty context).

| Parameter | Description |
| --- | --- |
| `pk2592` | Public key byte array. |
| `pkOff` | Starting offset of the 2,592-byte public key. |
| `msg` | Message byte array. |
| `msgOff` | Starting offset in &lt;paramref name="msg"/&gt;. |
| `msgLen` | Message byte length. |
| `sig4627` | Signature byte array. |
| `sigOff` | Starting offset of the 4,627-byte signature. |

**Returns** True when the signature passes every FIPS 204 bound, hint, and challenge-hash check.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `Inv256` | `long` | Modular inverse of 256 modulo q (256^-1 mod 8380417). |
| `RootOfUnity` | `long` | Primitive 512th root of unity modulo q. |
| `W1PackedBytes` | `int` | Packed high-bits w1 byte length (K \* 128 = 1,024 bytes). |
| `ZPackedBytes` | `int` | Packed response vector z byte length (L \* 640 = 4,480 bytes). |
| `_aHat` | `int[]` | Expanded NTT matrix A_hat (K \* L \* N = 14,336 coefficients). |
| `_cHat` | `int[]` | NTT challenge polynomial c_hat (256 coefficients). |
| `_cTilde` | `byte[]` | Candidate challenge hash c_tilde (64 bytes). |
| `_cTildeCheck` | `byte[]` | Verification recomputed challenge hash c_tilde' (64 bytes). |
| `_dom2` | `byte[]` | Scratch 2-byte domain/nonce staging buffer. |
| `_h` | `byte[]` | Hint bit vector h (K \* N = 2,048 bytes, values 0 or 1). |
| `_maskBuf` | `byte[]` | Scratch buffer for 640-byte ExpandMask output. |
| `_mu` | `byte[]` | Message representative mu = SHAKE256(tr \|\| 0x00 \|\| 0x00 \|\| M, 64). |
| `_pkWork` | `byte[]` | Scratch buffer for packed public key inside SignFromSeed (2,592 bytes). |
| `_ready` | `bool` | True once NTT twiddle tables are initialized. |
| `_rhopp` | `byte[]` | Signing derived mask seed rhopp (64 bytes). |
| `_s1` | `int[]` | Secret vector s1 or NTT(s1) (L \* N = 1,792 coefficients). |
| `_s2` | `int[]` | Secret vector s2 or NTT(s2) (K \* N = 2,048 coefficients). |
| `_seedExp` | `byte[]` | Seed expansion output buffer (128 bytes: rho\[32\] \|\| rhop\[64\] \|\| K\[32\]). |
| `_t0` | `int[]` | Low-bit rounded vector t0 or NTT(t0) (K \* N = 2,048 coefficients). |
| `_t1` | `int[]` | High-bit public vector t1 (K \* N = 2,048 coefficients). |
| `_tmpPoly` | `int[]` | Single-polynomial scratch buffer (256 coefficients). |
| `_tmpPoly2` | `int[]` | Secondary single-polynomial scratch buffer (256 coefficients). |
| `_tr` | `byte[]` | Public key hash tr = SHAKE256(pk, 64). |
| `_w` | `int[]` | Commitment vector w / w'_approx (K \* N = 2,048 coefficients). |
| `_w1Packed` | `byte[]` | Packed high-bits w1 buffer (K \* 128 = 1,024 bytes). |
| `_y` | `int[]` | Mask vector y or NTT(y) (L \* N = 1,792 coefficients). |
| `_z` | `int[]` | Response vector z (L \* N = 1,792 coefficients). |
| `_zeroRnd` | `byte[]` | Scratch 32-byte zero deterministic randomness rnd. |
| `_zetas` | `int[]` | Precomputed 256 NTT twiddle factors ZETAS\[i\] = 1753^bitrev8(i) mod q. |

[AbsCentered](#abscentered) / [AbsInt](#absint) / [AddModQ](#addmodq) / [Centered](#centered) / [CopyPoly](#copypoly) / [Decompose](#decompose) / [ExpandMaskPoly](#expandmaskpoly) / [ExpandSeedAndKeys](#expandseedandkeys) / [InitNttZetas](#initnttzetas) / [InvNtt](#invntt) / [MakeHint](#makehint) / [ModQ](#modq) / [Ntt](#ntt) / [PackHint](#packhint) / [PackT1](#packt1) / [PackW1Poly](#packw1poly) / [PackZ](#packz) / [PointwiseMul](#pointwisemul) / [PointwiseMulAccum](#pointwisemulaccum) / [Power2Round](#power2round) / [RejEtaPoly](#rejetapoly) / [RejNttPoly](#rejnttpoly) / [SampleInBall](#sampleinball) / [SubModQ](#submodq) / [UnpackHint](#unpackhint) / [UnpackT1](#unpackt1) / [UnpackZAndCheckNorm](#unpackzandchecknorm) / [UseHint](#usehint) / [ZeroPoly](#zeropoly) / [ZeroSecretState](#zerosecretstate)

### AbsCentered

```csharp
private static int AbsCentered(int v)
```

Returns the absolute value of a centered residue in \[0, q).

| Parameter | Description |
| --- | --- |
| `v` | Residue in \[0, q). |

**Returns** Non-negative distance from 0 modulo q.

### AbsInt

```csharp
private static int AbsInt(int v)
```

Returns the absolute value of a signed 32-bit integer.

| Parameter | Description |
| --- | --- |
| `v` | Signed integer. |

**Returns** Non-negative magnitude.

### AddModQ

```csharp
private static int AddModQ(int a, int b)
```

Adds two residues in \[0, q) modulo q.

| Parameter | Description |
| --- | --- |
| `a` | First residue. |
| `b` | Second residue. |

**Returns** Sum in \[0, q).

### Centered

```csharp
private static int Centered(int v)
```

Converts a residue in \[0, q) to centered representation in \[-(q-1)/2, (q-1)/2\].

| Parameter | Description |
| --- | --- |
| `v` | Residue in \[0, q). |

**Returns** Centered signed integer.

### CopyPoly

```csharp
private static void CopyPoly(int[] dst, int dstOff, int[] src, int srcOff)
```

Copies one 256-coefficient polynomial between arrays.

| Parameter | Description |
| --- | --- |
| `dst` | Destination array. |
| `dstOff` | Destination offset. |
| `src` | Source array. |
| `srcOff` | Source offset. |

### Decompose

```csharp
private static void Decompose(int r, out int r1, out int r0)
```

Decomposes residue &lt;paramref name="r"/&gt; modulo alpha per FIPS 204 Algorithm 36.

| Parameter | Description |
| --- | --- |
| `r` | Input residue. |
| `r1` | Receives high bits in 0..15. |
| `r0` | Receives centered low bits. |

### ExpandMaskPoly

```csharp
private static void ExpandMaskPoly(byte[] rhopp, int nonce, int[] dst, int dstOff)
```

Expands one masking polynomial y\[j\] using SHAKE256(rhopp \|\| uint16_le(nonce)) with 20-bit coefficients in \[-(Gamma1-1), Gamma1\].

| Parameter | Description |
| --- | --- |
| `rhopp` | 64-byte mask seed. |
| `nonce` | 16-bit masking nonce. |
| `dst` | Destination coefficient array. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |

### ExpandSeedAndKeys

```csharp
private static void ExpandSeedAndKeys(
    byte[] seed32,
    int seedOff,
    byte[] outPk,
    int pkOff,
    bool keepMatrix
)
```

Expands a 32-byte seed into A_hat (when signing), s1, s2, t0, t1, and packs the 2,592-byte public key.

| Parameter | Description |
| --- | --- |
| `seed32` | Source 32-byte seed array. |
| `seedOff` | Starting offset in &lt;paramref name="seed32"/&gt;. |
| `outPk` | Destination 2,592-byte public key buffer. |
| `pkOff` | Starting offset in &lt;paramref name="outPk"/&gt;. |
| `keepMatrix` | True to retain expanded A_hat in &lt;see cref="_aHat"/&gt; for signing. |

### InitNttZetas

```csharp
private static void InitNttZetas()
```

Precomputes the 256 NTT twiddle factors ZETAS\[i\] = 1753^bitrev8(i) mod q.

### InvNtt

```csharp
private static void InvNtt(int[] a, int off)
```

Computes inverse 256-point NTT in place over &lt;paramref name="a"/&gt; starting at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `a` | Polynomial coefficient array. |
| `off` | Starting coefficient offset. |

### MakeHint

```csharp
private static byte MakeHint(int z, int r)
```

Computes one FIPS 204 hint bit.

| Parameter | Description |
| --- | --- |
| `z` | Offset residue in \[0, q). |
| `r` | Base residue in \[0, q). |

**Returns** 1 when HighBits differ, else 0.

### ModQ

```csharp
private static int ModQ(int v)
```

Reduces a signed integer canonically into \[0, q).

| Parameter | Description |
| --- | --- |
| `v` | Signed integer. |

**Returns** Canonical residue in \[0, q).

### Ntt

```csharp
private static void Ntt(int[] a, int off)
```

Computes forward 256-point NTT in place over &lt;paramref name="a"/&gt; starting at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `a` | Polynomial coefficient array. |
| `off` | Starting coefficient offset. |

### PackHint

```csharp
private static void PackHint(byte[] h, byte[] dst, int dstOff)
```

Packs the K \* N hint bit vector into the canonical 83-byte FIPS 204 format (Omega + K).

| Parameter | Description |
| --- | --- |
| `h` | Source K \* N hint array. |
| `dst` | Destination signature byte array. |
| `dstOff` | Starting byte offset. |

### PackT1

```csharp
private static void PackT1(int[] t1, byte[] dst, int dstOff)
```

Packs K = 8 10-bit t1 polynomials into 2,560 bytes.

| Parameter | Description |
| --- | --- |
| `t1` | Source K \* N t1 vector. |
| `dst` | Destination byte array. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |

### PackW1Poly

```csharp
private static void PackW1Poly(int[] poly, int polyOff, byte[] dst, int dstOff)
```

Packs HighBits of one polynomial into 128 bytes.

| Parameter | Description |
| --- | --- |
| `poly` | Source polynomial array. |
| `polyOff` | Starting offset. |
| `dst` | Destination packed byte array. |
| `dstOff` | Starting byte offset. |

### PackZ

```csharp
private static void PackZ(int[] z, byte[] dst, int dstOff)
```

Packs L = 7 response polynomials z into 4,480 bytes.

| Parameter | Description |
| --- | --- |
| `z` | Source L \* N response vector. |
| `dst` | Destination byte array. |
| `dstOff` | Starting byte offset. |

### PointwiseMul

```csharp
private static void PointwiseMul(
    int[] dst,
    int dstOff,
    int[] a,
    int aOff,
    int[] b,
    int bOff
)
```

Multiplies two NTT polynomials elementwise into &lt;paramref name="dst"/&gt; modulo q.

| Parameter | Description |
| --- | --- |
| `dst` | Destination array. |
| `dstOff` | Destination offset. |
| `a` | First operand array. |
| `aOff` | First operand offset. |
| `b` | Second operand array. |
| `bOff` | Second operand offset. |

### PointwiseMulAccum

```csharp
private static void PointwiseMulAccum(
    int[] acc,
    int accOff,
    int[] a,
    int aOff,
    int[] b,
    int bOff
)
```

Multiplies two NTT polynomials elementwise and accumulates modulo q.

| Parameter | Description |
| --- | --- |
| `acc` | Accumulator array. |
| `accOff` | Accumulator offset. |
| `a` | First operand array. |
| `aOff` | First operand offset. |
| `b` | Second operand array. |
| `bOff` | Second operand offset. |

### Power2Round

```csharp
private static void Power2Round(int r, out int r1, out int r0)
```

Splits residue &lt;paramref name="r"/&gt; into high 10-bit &lt;paramref name="r1"/&gt; and centered 13-bit &lt;paramref name="r0"/&gt;.

| Parameter | Description |
| --- | --- |
| `r` | Input residue. |
| `r1` | Receives high rounded bits. |
| `r0` | Receives centered low bits. |

### RejEtaPoly

```csharp
private static void RejEtaPoly(
    byte[] rhop,
    int rhopOff,
    int nonce,
    int[] dst,
    int dstOff
)
```

Samples one secret polynomial with coefficients in \[-2, 2\] mod q (eta = 2) using SHAKE256(rhop \|\| uint16_le(nonce)).

| Parameter | Description |
| --- | --- |
| `rhop` | Source array containing the 64-byte seed rhop. |
| `rhopOff` | Starting offset of rhop. |
| `nonce` | 16-bit domain nonce (0..14). |
| `dst` | Destination coefficient array. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |

### RejNttPoly

```csharp
private static void RejNttPoly(
    byte[] rho,
    int rhoOff,
    int col,
    int row,
    int[] dst,
    int dstOff
)
```

Samples one matrix entry A_hat\[i\]\[j\] using SHAKE128(rho \|\| j \|\| i) with 23-bit rejection.

| Parameter | Description |
| --- | --- |
| `rho` | Source array containing the 32-byte seed rho. |
| `rhoOff` | Starting offset of rho. |
| `col` | Matrix column index j (0..6). |
| `row` | Matrix row index i (0..7). |
| `dst` | Destination coefficient array. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |

### SampleInBall

```csharp
private static void SampleInBall(byte[] cTilde, int off, int[] dst)
```

Samples the sparse challenge polynomial c with tau = 60 nonzero +/-1 coefficients from 64-byte c_tilde.

| Parameter | Description |
| --- | --- |
| `cTilde` | Source array containing 64-byte c_tilde. |
| `off` | Starting offset of c_tilde. |
| `dst` | Destination 256-coefficient polynomial. |

### SubModQ

```csharp
private static int SubModQ(int a, int b)
```

Subtracts two residues in \[0, q) modulo q.

| Parameter | Description |
| --- | --- |
| `a` | Minuend. |
| `b` | Subtrahend. |

**Returns** Difference in \[0, q).

### UnpackHint

```csharp
private static bool UnpackHint(byte[] src, int srcOff, byte[] dst)
```

Unpacks the 83-byte FIPS 204 HintBitPack field with strict canonical monotonicity and zero-padding validation.

| Parameter | Description |
| --- | --- |
| `src` | Source signature byte array. |
| `srcOff` | Starting byte offset. |
| `dst` | Destination K \* N hint array. |

**Returns** True when the hint encoding is strictly canonical.

### UnpackT1

```csharp
private static void UnpackT1(byte[] src, int srcOff, int[] dst)
```

Unpacks 2,560 bytes of packed 10-bit t1 polynomials into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `srcOff` | Starting offset in &lt;paramref name="src"/&gt;. |
| `dst` | Destination K \* N t1 vector. |

### UnpackZAndCheckNorm

```csharp
private static bool UnpackZAndCheckNorm(byte[] src, int srcOff, int[] dst)
```

Unpacks 4,480 bytes of response vector z and checks that every coefficient satisfies \|z_i\| less than Gamma1 - Beta.

| Parameter | Description |
| --- | --- |
| `src` | Source signature byte array. |
| `srcOff` | Starting byte offset. |
| `dst` | Destination L \* N vector. |

**Returns** True when all coefficients satisfy the FIPS 204 infinity norm bound.

### UseHint

```csharp
private static int UseHint(byte h, int r)
```

Applies one FIPS 204 hint bit to reconstruct HighBits of &lt;paramref name="r"/&gt;.

| Parameter | Description |
| --- | --- |
| `h` | Hint bit (0 or 1). |
| `r` | Approximate residue in \[0, q). |

**Returns** Corrected high-bits value in 0..15.

### ZeroPoly

```csharp
private static void ZeroPoly(int[] dst, int dstOff)
```

Zeroes one 256-coefficient polynomial slice.

| Parameter | Description |
| --- | --- |
| `dst` | Destination array. |
| `dstOff` | Starting offset. |

### ZeroSecretState

```csharp
private static void ZeroSecretState()
```

Wipes sensitive secret vectors, seed expansion buffers, mask buffers, and the Keccak sponge state.
