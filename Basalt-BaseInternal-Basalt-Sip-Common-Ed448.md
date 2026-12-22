[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.Ed448`

**Declared access** `public`

Pure-G# constant-time RFC 8032 cofactored Ed448 digital signature key generation, signing, and verification over the Goldilocks prime p = 2^448 - 2^224 - 1 and Shake256AndCrypto.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `KeyBytes` | `int` | Ed448 private seed and compressed public key byte length (57 bytes). |
| `SignatureBytes` | `int` | Ed448 signature byte length (114 bytes). |

[Prewarm](#prewarm) / [PublicFromSeed](#publicfromseed) / [RunSelfTest](#runselftest) / [SignWithSeed](#signwithseed) / [Verify](#verify)

### Prewarm

```csharp
public static void Prewarm()
```

Initializes Ed448 Goldilocks curve constants, base point limbs, group order L, and shared Keccak tables once before baseline audits.

### PublicFromSeed

```csharp
public static void PublicFromSeed(
    byte[] seed57,
    int seedOff,
    byte[] outPub57,
    int pubOff
)
```

Derives a 57-byte RFC 8032 compressed Ed448 public key from a 57-byte private seed and wipes secret intermediates.

| Parameter | Description |
| --- | --- |
| `seed57` | Source 57-byte seed array. |
| `seedOff` | Starting offset in &lt;paramref name="seed57"/&gt;. |
| `outPub57` | Destination byte array with at least 57 bytes from &lt;paramref name="pubOff"/&gt;. |
| `pubOff` | Starting offset in &lt;paramref name="outPub57"/&gt;. |

### RunSelfTest

```csharp
public static bool RunSelfTest()
```

Runs the verified RFC 8032 Section 7.4 and OpenSSL 4.1.1 Ed448 KAT vectors plus canonical and tamper rejections.

**Returns** True when keygen, empty and `"abc"` signing, cofactored verification, and tamper rejections all pass.

### SignWithSeed

```csharp
public static bool SignWithSeed(
    byte[] seed57,
    int seedOff,
    byte[] msg,
    int msgOff,
    int msgLen,
    byte[] outSig114,
    int sigOff
)
```

Signs &lt;paramref name="msg"/&gt; using pure RFC 8032 Ed448 (empty context) with a 57-byte seed into a 114-byte signature and wipes secret intermediates.

| Parameter | Description |
| --- | --- |
| `seed57` | Source 57-byte seed array. |
| `seedOff` | Starting offset in &lt;paramref name="seed57"/&gt;. |
| `msg` | Message byte array. |
| `msgOff` | Starting offset in &lt;paramref name="msg"/&gt;. |
| `msgLen` | Message byte length. |
| `outSig114` | Destination byte array with at least 114 bytes from &lt;paramref name="sigOff"/&gt;. |
| `sigOff` | Starting offset in &lt;paramref name="outSig114"/&gt;. |

**Returns** Always true after writing the deterministic 114-byte RFC 8032 Ed448 signature.

### Verify

```csharp
public static bool Verify(
    byte[] pub57,
    int pubOff,
    byte[] msg,
    int msgOff,
    int msgLen,
    byte[] sig114,
    int sigOff
)
```

Verifies a 114-byte RFC 8032 pure Ed448 signature using strict canonical point/scalar decoding and cofactored verification `[4]([S]B - R - [k]A) == O`.

| Parameter | Description |
| --- | --- |
| `pub57` | Public key byte array. |
| `pubOff` | Starting offset of the 57-byte public key. |
| `msg` | Message byte array. |
| `msgOff` | Starting offset in &lt;paramref name="msg"/&gt;. |
| `msgLen` | Message byte length. |
| `sig114` | Signature byte array. |
| `sigOff` | Starting offset of the 114-byte signature. |

**Returns** True when the signature satisfies strict canonical RFC 8032 cofactored Ed448 verification.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_baseX` | `long[]` | Ed448 base point B.X in 16 x 28-bit limbs. |
| `_baseY` | `long[]` | Ed448 base point B.Y in 16 x 28-bit limbs. |
| `_dom4` | `byte[]` | RFC 8032 pure Ed448 empty-context domain separator `"SigEd448\0\0"` (10 bytes). |
| `_feD` | `long[]` | Edwards448 curve parameter d = -39081 mod p in 16 x 28-bit limbs. |
| `_feOne` | `long[]` | Field constant 1 in 16 x 28-bit limbs. |
| `_h114` | `byte[]` | Reusable 114-byte SHAKE256 digest staging buffer. |
| `_mulA` | `uint[]` | Reusable 15-limb operand A for 448-bit scalar multiplication. |
| `_mulB` | `uint[]` | Reusable 15-limb operand B for 448-bit scalar multiplication. |
| `_mulProd` | `uint[]` | Reusable 30-limb product buffer for `r + k * a` before reduction modulo L. |
| `_mulT` | `long[]` | Reusable 32-limb schoolbook multiplication accumulator. |
| `_orderL` | `ulong[]` | Ed448 group order L in 8 little-endian 64-bit words. |
| `_pA` | `long[]` | Reusable field temporary 6 for projective point formulas. |
| `_pB` | `long[]` | Reusable field temporary 7 for projective point formulas. |
| `_pC` | `long[]` | Reusable field temporary 8 for projective point formulas. |
| `_pD` | `long[]` | Reusable field temporary 9 for projective point formulas. |
| `_pE` | `long[]` | Reusable field temporary 10 for projective point formulas. |
| `_pF` | `long[]` | Reusable field temporary 11 for projective point formulas. |
| `_pG` | `long[]` | Reusable field temporary 12 for projective point formulas. |
| `_pH` | `long[]` | Reusable field temporary 13 for projective point formulas. |
| `_pJ` | `long[]` | Reusable field temporary 14 for projective point formulas. |
| `_prodBytes` | `byte[]` | Reusable 120-byte serialized product buffer for reduction modulo L. |
| `_pt1X` | `long[]` | Primary working projective point X. |
| `_pt1Y` | `long[]` | Primary working projective point Y. |
| `_pt1Z` | `long[]` | Primary working projective point Z. |
| `_pt2X` | `long[]` | Secondary working projective point X. |
| `_pt2Y` | `long[]` | Secondary working projective point Y. |
| `_pt2Z` | `long[]` | Secondary working projective point Z. |
| `_pt3X` | `long[]` | Tertiary working projective point X (R or A). |
| `_pt3Y` | `long[]` | Tertiary working projective point Y (R or A). |
| `_pt3Z` | `long[]` | Tertiary working projective point Z (R or A). |
| `_pt4X` | `long[]` | Quaternary working projective point X (A during verify). |
| `_pt4Y` | `long[]` | Quaternary working projective point Y (A during verify). |
| `_pt4Z` | `long[]` | Quaternary working projective point Z (A during verify). |
| `_pubTmp` | `byte[]` | Reusable 57-byte public key staging buffer during signing. |
| `_ready` | `bool` | True once Ed448 curve constants and domain separator are initialized. |
| `_scA` | `byte[]` | Reusable 57-byte scalar buffer A (clamped private scalar or S). |
| `_scAcc` | `ulong[]` | Reusable 8-word accumulator for constant-time modular reduction modulo L. |
| `_scDiff` | `ulong[]` | Reusable 8-word subtraction buffer for constant-time modular reduction modulo L. |
| `_scK` | `byte[]` | Reusable 57-byte scalar buffer K (challenge scalar). |
| `_scR` | `byte[]` | Reusable 57-byte scalar buffer R (ephemeral nonce). |
| `_smTmpX` | `long[]` | Scalar multiplication scratch point X. |
| `_smTmpY` | `long[]` | Scalar multiplication scratch point Y. |
| `_smTmpZ` | `long[]` | Scalar multiplication scratch point Z. |
| `_t0` | `long[]` | Reusable field temporary 0 for arithmetic and inversion. |
| `_t1` | `long[]` | Reusable field temporary 1 for arithmetic and inversion. |
| `_t2` | `long[]` | Reusable field temporary 2 for arithmetic and inversion. |
| `_t3` | `long[]` | Reusable field temporary 3 for arithmetic and inversion. |
| `_t4` | `long[]` | Reusable field temporary 4 for addition chain powers. |
| `_t5` | `long[]` | Reusable field temporary 5 for addition chain powers. |

[ClampScalar](#clampscalar) / [EncodePoint](#encodepoint) / [FeAdd](#feadd) / [FeCMov](#fecmov) / [FeCanonicalize](#fecanonicalize) / [FeCopy](#fecopy) / [FeEquals](#feequals) / [FeFromBytes56](#fefrombytes56) / [FeInv](#feinv) / [FeIsCanonicalLtP](#feiscanonicalltp) / [FeIsZero](#feiszero) / [FeMul](#femul) / [FeNeg](#feneg) / [FePowPMinus3Div4](#fepowpminus3div4) / [FeReduceLimbs](#fereducelimbs) / [FeSetOne](#fesetone) / [FeSetZero](#fesetzero) / [FeSq](#fesq) / [FeSqN](#fesqn) / [FeSub](#fesub) / [FeToBytes56](#fetobytes56) / [IsCanonicalScalarLtL](#iscanonicalscalarltl) / [PointAdd](#pointadd) / [PointDouble](#pointdouble) / [ReadU32Padded57](#readu32padded57) / [ReduceBytesModL](#reducebytesmodl) / [ScalarMulAddModL](#scalarmuladdmodl) / [ScalarMultPoint](#scalarmultpoint) / [TryDecodePoint](#trydecodepoint) / [ZeroSecretState](#zerosecretstate)

### ClampScalar

```csharp
private static void ClampScalar(byte[] h114, byte[] dst57)
```

Clamps the first 57 bytes of a 114-byte SHAKE256 digest per RFC 8032 Section 5.2.5.

| Parameter | Description |
| --- | --- |
| `h114` | Source 114-byte digest. |
| `dst57` | Destination 57-byte clamped scalar. |

### EncodePoint

```csharp
private static void EncodePoint(
    long[] px,
    long[] py,
    long[] pz,
    byte[] dst57,
    int dstOff
)
```

Encodes a projective Edwards448 point into 57 compressed bytes per RFC 8032 Section 5.2.2.

| Parameter | Description |
| --- | --- |
| `px` | Input projective X coordinate. |
| `py` | Input projective Y coordinate. |
| `pz` | Input projective Z coordinate. |
| `dst57` | Destination byte array. |
| `dstOff` | Starting byte offset. |

### FeAdd

```csharp
private static void FeAdd(long[] dst, long[] a, long[] b)
```

Computes `(a + b) mod p` into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |
| `a` | First operand. |
| `b` | Second operand. |

### FeCMov

```csharp
private static void FeCMov(long[] dst, long[] src, long bit)
```

Conditionally replaces &lt;paramref name="dst"/&gt; with &lt;paramref name="src"/&gt; when &lt;paramref name="bit"/&gt; == 1 in constant time.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |
| `src` | Source 16-limb field element. |
| `bit` | Selection bit (0 or 1). |

### FeCanonicalize

```csharp
private static void FeCanonicalize(long[] a)
```

Canonically reduces a `[0, 2^448 - 1]` field element into `[0, p)` in constant time.

| Parameter | Description |
| --- | --- |
| `a` | Field element canonicalized in place. |

### FeCopy

```csharp
private static void FeCopy(long[] dst, long[] src)
```

Copies field element &lt;paramref name="src"/&gt; into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |
| `src` | Source 16-limb field element. |

### FeEquals

```csharp
private static bool FeEquals(long[] a, long[] b)
```

Compares two canonical field elements in constant time.

| Parameter | Description |
| --- | --- |
| `a` | First canonical field element in `[0, p)`. |
| `b` | Second canonical field element in `[0, p)`. |

**Returns** True iff all 16 limbs match.

### FeFromBytes56

```csharp
private static void FeFromBytes56(byte[] src, int off, long[] dst)
```

Deserializes 56 little-endian bytes into 16 x 28-bit field limbs.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `off` | Starting byte offset. |
| `dst` | Destination 16-limb field element. |

### FeInv

```csharp
private static void FeInv(long[] dst, long[] x)
```

Computes the modular multiplicative inverse `x^(p - 2) mod p = (x^((p - 3)/4))^4 * x` in constant time.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |
| `x` | Input field element. |

### FeIsCanonicalLtP

```csharp
private static bool FeIsCanonicalLtP(long[] a)
```

Returns true iff a 16-limb value with limbs in `[0, 2^28)` is strictly less than p.

| Parameter | Description |
| --- | --- |
| `a` | Field element to range-check. |

**Returns** True iff `a < p`.

### FeIsZero

```csharp
private static bool FeIsZero(long[] a)
```

Returns true iff canonical field element &lt;paramref name="a"/&gt; equals 0 in constant time.

| Parameter | Description |
| --- | --- |
| `a` | Canonical field element in `[0, p)`. |

**Returns** True iff every limb is 0.

### FeMul

```csharp
private static void FeMul(long[] dst, long[] a, long[] b)
```

Multiplies two Goldilocks field elements `(a * b) mod p` using 16 x 28-bit signed 64-bit limbs with zero 128-bit arithmetic.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element (may alias operands). |
| `a` | First operand with limbs in `[0, 2^28)`. |
| `b` | Second operand with limbs in `[0, 2^28)`. |

### FeNeg

```csharp
private static void FeNeg(long[] dst, long[] a)
```

Computes `(-a) mod p` into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |
| `a` | Operand. |

### FePowPMinus3Div4

```csharp
private static void FePowPMinus3Div4(long[] dst, long[] x)
```

Computes `x^((p - 3) / 4) mod p = x^(2^446 - 2^222 - 1) mod p` in constant time using a fixed addition chain.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |
| `x` | Input field element. |

### FeReduceLimbs

```csharp
private static void FeReduceLimbs(long[] r)
```

Propagates 28-bit carries with Goldilocks wrap `2^448 == 2^224 + 1 (mod p)` three times so every limb sits strictly in `[0, 2^28)`.

| Parameter | Description |
| --- | --- |
| `r` | 16-limb non-negative field element reduced in place. |

### FeSetOne

```csharp
private static void FeSetOne(long[] dst)
```

Sets field element &lt;paramref name="dst"/&gt; to 1.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |

### FeSetZero

```csharp
private static void FeSetZero(long[] dst)
```

Sets field element &lt;paramref name="dst"/&gt; to 0.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |

### FeSq

```csharp
private static void FeSq(long[] dst, long[] a)
```

Computes `a^2 mod p` into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |
| `a` | Operand. |

### FeSqN

```csharp
private static void FeSqN(long[] dst, int count)
```

Squares &lt;paramref name="dst"/&gt; in place &lt;paramref name="count"/&gt; times modulo p.

| Parameter | Description |
| --- | --- |
| `dst` | Field element updated in place. |
| `count` | Number of squarings to apply. |

### FeSub

```csharp
private static void FeSub(long[] dst, long[] a, long[] b)
```

Computes `(a - b) mod p` into &lt;paramref name="dst"/&gt; by adding `2p` to guarantee non-negative limbs before carry reduction.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 16-limb field element. |
| `a` | Minuend. |
| `b` | Subtrahend. |

### FeToBytes56

```csharp
private static void FeToBytes56(long[] a, byte[] dst, int off)
```

Serializes a canonical 16 x 28-bit field element into 56 little-endian bytes.

| Parameter | Description |
| --- | --- |
| `a` | Canonical field element in `[0, p)`. |
| `dst` | Destination byte array. |
| `off` | Starting byte offset. |

### IsCanonicalScalarLtL

```csharp
private static bool IsCanonicalScalarLtL(byte[] s57, int off)
```

Checks whether a 57-byte little-endian scalar is strictly less than the Ed448 subgroup order L.

| Parameter | Description |
| --- | --- |
| `s57` | Source byte array. |
| `off` | Starting byte offset. |

**Returns** True iff `s57[56] == 0` and `s57[0..55] < L`.

### PointAdd

```csharp
private static void PointAdd(
    long[] ox,
    long[] oy,
    long[] oz,
    long[] x1,
    long[] y1,
    long[] z1,
    long[] x2,
    long[] y2,
    long[] z2
)
```

Adds two projective Edwards448 points using RFC 8032 Section 5.2.4 complete projective addition formulas.

| Parameter | Description |
| --- | --- |
| `ox` | Output X coordinate. |
| `oy` | Output Y coordinate. |
| `oz` | Output Z coordinate. |
| `x1` | First point X coordinate. |
| `y1` | First point Y coordinate. |
| `z1` | First point Z coordinate. |
| `x2` | Second point X coordinate. |
| `y2` | Second point Y coordinate. |
| `z2` | Second point Z coordinate. |

### PointDouble

```csharp
private static void PointDouble(
    long[] ox,
    long[] oy,
    long[] oz,
    long[] x1,
    long[] y1,
    long[] z1
)
```

Doubles one projective Edwards448 point using RFC 8032 Section 5.2.4 projective doubling formulas.

| Parameter | Description |
| --- | --- |
| `ox` | Output X coordinate. |
| `oy` | Output Y coordinate. |
| `oz` | Output Z coordinate. |
| `x1` | Input X coordinate. |
| `y1` | Input Y coordinate. |
| `z1` | Input Z coordinate. |

### ReadU32Padded57

```csharp
private static uint ReadU32Padded57(byte[] src57, int off)
```

Reads one little-endian 32-bit word from a 57-byte scalar array, zero-padding past byte 56.

| Parameter | Description |
| --- | --- |
| `src57` | 57-byte scalar array. |
| `off` | Starting byte offset. |

**Returns** Zero-padded 32-bit unsigned word.

### ReduceBytesModL

```csharp
private static void ReduceBytesModL(byte[] src, int inLen, byte[] dst57)
```

Reduces a little-endian unsigned byte string of length &lt;paramref name="inLen"/&gt; modulo L in strict constant time into 57 bytes.

| Parameter | Description |
| --- | --- |
| `src` | Little-endian unsigned integer bytes. |
| `inLen` | Exact byte length of &lt;paramref name="src"/&gt;. |
| `dst57` | Destination 57-byte reduced scalar in \[0, L). |

### ScalarMulAddModL

```csharp
private static void ScalarMulAddModL(
    byte[] r57,
    byte[] k57,
    byte[] a57,
    byte[] dst,
    int dstOff
)
```

Computes `S = (r + k * a) mod L` in constant time and writes the 57-byte little-endian result into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `r57` | 57-byte nonce scalar r. |
| `k57` | 57-byte challenge scalar k. |
| `a57` | 57-byte clamped private scalar a. |
| `dst` | Destination byte array. |
| `dstOff` | Starting byte offset for the 57-byte result S. |

### ScalarMultPoint

```csharp
private static void ScalarMultPoint(
    byte[] scalar57,
    long[] px,
    long[] py,
    long[] pz,
    long[] rx,
    long[] ry,
    long[] rz
)
```

Computes constant-time projective scalar multiplication `[scalar]P` over bits 447..0.

| Parameter | Description |
| --- | --- |
| `scalar57` | 57-byte little-endian scalar with top byte zero. |
| `px` | Input point X coordinate. |
| `py` | Input point Y coordinate. |
| `pz` | Input point Z coordinate. |
| `rx` | Output point X coordinate (must not alias input coordinates). |
| `ry` | Output point Y coordinate (must not alias input coordinates). |
| `rz` | Output point Z coordinate (must not alias input coordinates). |

### TryDecodePoint

```csharp
private static bool TryDecodePoint(
    byte[] src57,
    int srcOff,
    long[] ox,
    long[] oy,
    long[] oz
)
```

Strictly decodes a 57-byte compressed Edwards448 point into projective coordinates, rejecting non-canonical encodings, non-zero top padding bits, and negative zero.

| Parameter | Description |
| --- | --- |
| `src57` | Source byte array. |
| `srcOff` | Starting byte offset. |
| `ox` | Destination X coordinate. |
| `oy` | Destination Y coordinate. |
| `oz` | Destination Z coordinate (set to 1). |

**Returns** True when the 57-byte encoding represents a canonical Edwards448 point.

### ZeroSecretState

```csharp
private static void ZeroSecretState()
```

Wipes sensitive secret scalar and digest buffers plus the shared Keccak sponge state.
