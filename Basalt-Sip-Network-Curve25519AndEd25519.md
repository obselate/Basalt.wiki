[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.Curve25519AndEd25519`

**Declared access** `public`

RFC 7748 X25519 key exchange and RFC 8032 Ed25519 signature verification over GF(2^255 - 19) using 16-limb signed integer arithmetic. Field and curve arithmetic follows TweetNaCl (public domain). See THIRD-PARTY-NOTICES.txt.

## Public members

[Ed25519VerifyAddr](#ed25519verifyaddr) / [Ed25519VerifyTwoParts](#ed25519verifytwoparts) / [EnsureConstants](#ensureconstants) / [X25519](#x25519) / [X25519Base](#x25519base)

### Ed25519VerifyAddr

```csharp
public static bool Ed25519VerifyAddr(
    byte[] pubKey,
    ulong msgAddr,
    uint msgLen,
    byte[] sig
)
```

Verifies an RFC 8032 Ed25519 signature over &lt;paramref name="msgLen"/&gt; bytes at mapped virtual address &lt;paramref name="msgAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `pubKey` | 32-byte Ed25519 public key. |
| `msgAddr` | Mapped readable virtual address of the signed message. |
| `msgLen` | Exact byte length of the signed message. |
| `sig` | 64-byte Ed25519 signature (R \|\| S). |

**Returns** True when the signature is strictly canonical (S &amp;lt; L) and cryptographically valid.

### Ed25519VerifyTwoParts

```csharp
public static bool Ed25519VerifyTwoParts(
    byte[] pubKey,
    byte[] part1,
    int len1,
    byte[] part2,
    int len2,
    byte[] sig
)
```

Verifies an RFC 8032 Ed25519 signature over the concatenation of two byte arrays (&lt;paramref name="part1"/&gt; \|\| &lt;paramref name="part2"/&gt;).

| Parameter | Description |
| --- | --- |
| `pubKey` | 32-byte Ed25519 public key. |
| `part1` | First message array. |
| `len1` | Byte length of &lt;paramref name="part1"/&gt;. |
| `part2` | Second message array. |
| `len2` | Byte length of &lt;paramref name="part2"/&gt;. |
| `sig` | 64-byte Ed25519 signature (R \|\| S). |

**Returns** True when the signature is strictly canonical and cryptographically valid.

### EnsureConstants

```csharp
public static void EnsureConstants()
```

Initializes Curve25519 and Ed25519 field and curve constants once.

### X25519

```csharp
public static bool X25519(byte[] scalar, byte[] uCoord, byte[] outShared)
```

Computes RFC 7748 X25519 scalar multiplication &lt;paramref name="scalar"/&gt; \* &lt;paramref name="uCoord"/&gt; into &lt;paramref name="outShared"/&gt; and rejects all-zero low-order outputs.

| Parameter | Description |
| --- | --- |
| `scalar` | 32-byte private scalar. |
| `uCoord` | 32-byte peer public u-coordinate. |
| `outShared` | 32-byte destination shared secret. |

**Returns** True when the computed shared secret is non-zero.

### X25519Base

```csharp
public static bool X25519Base(byte[] scalar, byte[] outPub)
```

Computes RFC 7748 X25519 public key &lt;paramref name="scalar"/&gt; \* 9 into &lt;paramref name="outPub"/&gt;.

| Parameter | Description |
| --- | --- |
| `scalar` | 32-byte private scalar. |
| `outPub` | 32-byte destination public key. |

**Returns** True when the computed public key is non-zero.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_constReady` | `bool` | True once curve constants have been initialized. |
| `_edBt` | `long[]` | Reusable 16-limb base point T workspace for Ed25519 verification. |
| `_edBx` | `long[]` | Reusable 16-limb base point X workspace for Ed25519 verification. |
| `_edBy` | `long[]` | Reusable 16-limb base point Y workspace for Ed25519 verification. |
| `_edBz` | `long[]` | Reusable 16-limb base point Z workspace for Ed25519 verification. |
| `_edCheckR` | `byte[]` | Reusable 32-byte recomputed R encoding workspace for Ed25519 verification. |
| `_edExpR` | `byte[]` | Reusable 32-byte expected R encoding workspace for Ed25519 verification. |
| `_edH` | `byte[]` | Reusable 64-byte SHA-512 challenge digest workspace for Ed25519 verification. |
| `_edHRed` | `byte[]` | Reusable 32-byte reduced challenge scalar workspace for Ed25519 verification. |
| `_edPat` | `long[]` | Reusable 16-limb unpacked public key T coordinate for Ed25519 verification. |
| `_edPax` | `long[]` | Reusable 16-limb unpacked public key X coordinate for Ed25519 verification. |
| `_edPay` | `long[]` | Reusable 16-limb unpacked public key Y coordinate for Ed25519 verification. |
| `_edPaz` | `long[]` | Reusable 16-limb unpacked public key Z coordinate for Ed25519 verification. |
| `_edPrefix` | `byte[]` | Reusable 64-byte R concatenated with A prefix workspace for Ed25519 verification. |
| `_edPrt` | `long[]` | Reusable 16-limb accumulated check point T coordinate for Ed25519 verification. |
| `_edPrx` | `long[]` | Reusable 16-limb accumulated check point X coordinate for Ed25519 verification. |
| `_edPry` | `long[]` | Reusable 16-limb accumulated check point Y coordinate for Ed25519 verification. |
| `_edPrz` | `long[]` | Reusable 16-limb accumulated check point Z coordinate for Ed25519 verification. |
| `_edSBytes` | `byte[]` | Reusable 32-byte signature scalar S workspace for Ed25519 verification. |
| `_edSbt` | `long[]` | Reusable 16-limb base multiple T coordinate for Ed25519 verification. |
| `_edSbx` | `long[]` | Reusable 16-limb base multiple X coordinate for Ed25519 verification. |
| `_edSby` | `long[]` | Reusable 16-limb base multiple Y coordinate for Ed25519 verification. |
| `_edSbz` | `long[]` | Reusable 16-limb base multiple Z coordinate for Ed25519 verification. |
| `_fe121665` | `long[]` | Constant 121665 (a24 = (486662 - 2)/4) in 16-limb form. |
| `_feBx` | `long[]` | Ed25519 base point X coordinate in 16-limb form. |
| `_feBy` | `long[]` | Ed25519 base point Y coordinate (4/5 mod p) in 16-limb form. |
| `_feD` | `long[]` | Constant d = -121665/121666 mod (2^255 - 19) in 16-limb radix-2^16 form. |
| `_feD2` | `long[]` | Constant 2\*d mod (2^255 - 19) in 16-limb radix-2^16 form. |
| `_feI` | `long[]` | Constant sqrt(-1) = 2^((p-1)/4) mod p in 16-limb form. |
| `_feOne` | `long[]` | Constant 1 in 16-limb form. |
| `_invC` | `long[]` | Reusable 16-limb accumulator for field inversion. |
| `_mulT` | `long[]` | Reusable 31-limb accumulator for field multiplication. |
| `_neqC` | `byte[]` | Reusable 32-byte first operand workspace for field inequality checks. |
| `_neqD` | `byte[]` | Reusable 32-byte second operand workspace for field inequality checks. |
| `_orderL` | `byte[]` | Ed25519 group order L bytes in little-endian order (32 bytes). |
| `_paA` | `long[]` | Reusable 16-limb point-addition scratch register A. |
| `_paB` | `long[]` | Reusable 16-limb point-addition scratch register B. |
| `_paC` | `long[]` | Reusable 16-limb point-addition scratch register C. |
| `_paD` | `long[]` | Reusable 16-limb point-addition scratch register D. |
| `_paE` | `long[]` | Reusable 16-limb point-addition scratch register E. |
| `_paF` | `long[]` | Reusable 16-limb point-addition scratch register F. |
| `_paG` | `long[]` | Reusable 16-limb point-addition scratch register G. |
| `_paH` | `long[]` | Reusable 16-limb point-addition scratch register H. |
| `_paT` | `long[]` | Reusable 16-limb point-addition scratch register T. |
| `_packM` | `long[]` | Reusable 16-limb reduction workspace M for field packing. |
| `_packT` | `long[]` | Reusable 16-limb reduction workspace T for field packing. |
| `_parD` | `byte[]` | Reusable 32-byte parity packing workspace. |
| `_powC` | `long[]` | Reusable 16-limb accumulator for 2^252 - 3 exponentiation. |
| `_ppTx` | `long[]` | Reusable 16-limb affine X workspace for point encoding. |
| `_ppTy` | `long[]` | Reusable 16-limb affine Y workspace for point encoding. |
| `_ppZi` | `long[]` | Reusable 16-limb Z-inverse workspace for point encoding. |
| `_redX` | `long[]` | Reusable 64-limb signed accumulator for Ed25519 modulo-L scalar reduction. |
| `_smAt` | `long[]` | Reusable 16-limb scalar-multiplication point T workspace. |
| `_smAx` | `long[]` | Reusable 16-limb scalar-multiplication point X workspace. |
| `_smAy` | `long[]` | Reusable 16-limb scalar-multiplication point Y workspace. |
| `_smAz` | `long[]` | Reusable 16-limb scalar-multiplication point Z workspace. |
| `_unpChk` | `long[]` | Reusable 16-limb square-root check workspace for point unpacking. |
| `_unpDen` | `long[]` | Reusable 16-limb denominator workspace for point unpacking. |
| `_unpDen2` | `long[]` | Reusable 16-limb squared denominator workspace for point unpacking. |
| `_unpDen4` | `long[]` | Reusable 16-limb fourth-power denominator workspace for point unpacking. |
| `_unpDen6` | `long[]` | Reusable 16-limb sixth-power denominator workspace for point unpacking. |
| `_unpNum` | `long[]` | Reusable 16-limb numerator workspace for point unpacking. |
| `_unpT` | `long[]` | Reusable 16-limb candidate root workspace for point unpacking. |
| `_unpZero` | `long[]` | Immutable all-zero 16-limb field element used for point negation. |
| `_xA` | `long[]` | Reusable 16-limb X25519 ladder register A. |
| `_xB` | `long[]` | Reusable 16-limb X25519 ladder register B. |
| `_xBasePt` | `byte[]` | Reusable 32-byte X25519 base point u-coordinate buffer. |
| `_xC` | `long[]` | Reusable 16-limb X25519 ladder register C. |
| `_xD` | `long[]` | Reusable 16-limb X25519 ladder register D. |
| `_xE` | `long[]` | Reusable 16-limb X25519 ladder register E. |
| `_xF` | `long[]` | Reusable 16-limb X25519 ladder register F. |
| `_xX` | `long[]` | Reusable 16-limb X25519 ladder u-coordinate workspace. |
| `_xZ` | `byte[]` | Reusable 32-byte clamped X25519 scalar workspace. |

[CSwapPoint](#cswappoint) / [Car25519](#car25519) / [FeAdd](#feadd) / [FeCopy](#fecopy) / [FeInv](#feinv) / [FeMul](#femul) / [FePow2523](#fepow2523) / [FeSqr](#fesqr) / [FeSub](#fesub) / [FinishEd25519Verify](#finished25519verify) / [IsCanonicalScalarS](#iscanonicalscalars) / [Neq25519](#neq25519) / [Pack25519](#pack25519) / [PackPoint](#packpoint) / [Par25519](#par25519) / [PointAdd](#pointadd) / [ReduceModL](#reducemodl) / [ScalarMultPoint](#scalarmultpoint) / [Sel25519](#sel25519) / [Unpack25519](#unpack25519) / [UnpackNegPoint](#unpacknegpoint)

### CSwapPoint

```csharp
private static void CSwapPoint(
    long[] px,
    long[] py,
    long[] pz,
    long[] pt,
    long[] qx,
    long[] qy,
    long[] qz,
    long[] qt,
    long b
)
```

Conditionally swaps two extended twisted Edwards points when &lt;paramref name="b"/&gt; == 1.

| Parameter | Description |
| --- | --- |
| `px` | First X coordinate. |
| `py` | First Y coordinate. |
| `pz` | First Z coordinate. |
| `pt` | First T coordinate. |
| `qx` | Second X coordinate. |
| `qy` | Second Y coordinate. |
| `qz` | Second Z coordinate. |
| `qt` | Second T coordinate. |
| `b` | Selector bit (0 or 1). |

### Car25519

```csharp
private static void Car25519(long[] o)
```

Propagates carries across 16 field limbs modulo 2^255 - 19.

| Parameter | Description |
| --- | --- |
| `o` | 16-limb field element. |

### FeAdd

```csharp
private static void FeAdd(long[] o, long[] a, long[] b)
```

Adds two 16-limb field elements: o = a + b.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | First operand. |
| `b` | Second operand. |

### FeCopy

```csharp
private static void FeCopy(long[] dst, long[] src)
```

Copies a 16-limb field element from &lt;paramref name="src"/&gt; to &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination field element. |
| `src` | Source field element. |

### FeInv

```csharp
private static void FeInv(long[] o, long[] a)
```

Computes the multiplicative inverse in GF(2^255 - 19): o = a^(p-2).

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | Input operand. |

### FeMul

```csharp
private static void FeMul(long[] o, long[] a, long[] b)
```

Multiplies two 16-limb field elements modulo 2^255 - 19: o = a \* b.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | First operand. |
| `b` | Second operand. |

### FePow2523

```csharp
private static void FePow2523(long[] o, long[] a)
```

Raises &lt;paramref name="a"/&gt; to the power (p-5)/8 = 2^252 - 3 in GF(2^255 - 19).

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | Input operand. |

### FeSqr

```csharp
private static void FeSqr(long[] o, long[] a)
```

Squares a 16-limb field element modulo 2^255 - 19: o = a^2.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | Input operand. |

### FeSub

```csharp
private static void FeSub(long[] o, long[] a, long[] b)
```

Subtracts two 16-limb field elements: o = a - b.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | First operand. |
| `b` | Second operand. |

### FinishEd25519Verify

```csharp
private static bool FinishEd25519Verify(byte[] pubKey, byte[] sig, byte[] h64)
```

Completes Ed25519 verification \[S\]B - \[h\]A == R given the precomputed 64-byte SHA-512 challenge &lt;paramref name="h64"/&gt;.

| Parameter | Description |
| --- | --- |
| `pubKey` | 32-byte public key A. |
| `sig` | 64-byte signature (R \|\| S). |
| `h64` | 64-byte SHA-512(R \|\| A \|\| M) challenge digest. |

**Returns** True when the group equation holds and A/R are valid curve points.

### IsCanonicalScalarS

```csharp
private static bool IsCanonicalScalarS(byte[] sig)
```

Checks strictly that the 32-byte little-endian scalar S in &lt;paramref name="sig"/&gt;\[32..63\] satisfies S &amp;lt; L.

| Parameter | Description |
| --- | --- |
| `sig` | 64-byte Ed25519 signature. |

**Returns** True when S &amp;lt; L.

### Neq25519

```csharp
private static bool Neq25519(long[] a, long[] b)
```

Returns true when two field elements &lt;paramref name="a"/&gt; and &lt;paramref name="b"/&gt; are unequal in GF(2^255 - 19).

| Parameter | Description |
| --- | --- |
| `a` | First field element. |
| `b` | Second field element. |

**Returns** True when &lt;paramref name="a"/&gt; != &lt;paramref name="b"/&gt;.

### Pack25519

```csharp
private static void Pack25519(byte[] o, long[] n)
```

Reduces and packs a 16-limb field element canonically modulo 2^255 - 19 into 32 bytes.

| Parameter | Description |
| --- | --- |
| `o` | Destination 32-byte array. |
| `n` | Source 16-limb field element. |

### PackPoint

```csharp
private static void PackPoint(byte[] out32, long[] px, long[] py, long[] pz)
```

Encodes an extended twisted Edwards point (X, Y, Z) into its 32-byte RFC 8032 compressed form.

| Parameter | Description |
| --- | --- |
| `out32` | 32-byte destination array. |
| `px` | X coordinate. |
| `py` | Y coordinate. |
| `pz` | Z coordinate. |

### Par25519

```csharp
private static int Par25519(long[] a)
```

Returns the least-significant parity bit (0 or 1) of canonical field element &lt;paramref name="a"/&gt;.

| Parameter | Description |
| --- | --- |
| `a` | Input field element. |

**Returns** 0 or 1.

### PointAdd

```csharp
private static void PointAdd(
    long[] px,
    long[] py,
    long[] pz,
    long[] pt,
    long[] qx,
    long[] qy,
    long[] qz,
    long[] qt
)
```

Adds extended twisted Edwards point Q into P in place.

| Parameter | Description |
| --- | --- |
| `px` | P.X coordinate. |
| `py` | P.Y coordinate. |
| `pz` | P.Z coordinate. |
| `pt` | P.T coordinate. |
| `qx` | Q.X coordinate. |
| `qy` | Q.Y coordinate. |
| `qz` | Q.Z coordinate. |
| `qt` | Q.T coordinate. |

### ReduceModL

```csharp
private static void ReduceModL(byte[] out32, byte[] in64)
```

Reduces a 64-byte little-endian integer modulo the Ed25519 group order L into &lt;paramref name="out32"/&gt;.

| Parameter | Description |
| --- | --- |
| `out32` | 32-byte reduced scalar output. |
| `in64` | 64-byte input integer. |

### ScalarMultPoint

```csharp
private static void ScalarMultPoint(
    long[] ox,
    long[] oy,
    long[] oz,
    long[] ot,
    long[] qx,
    long[] qy,
    long[] qz,
    long[] qt,
    byte[] s
)
```

Computes scalar multiplication \[s\]Q in extended twisted Edwards coordinates into (ox, oy, oz, ot).

| Parameter | Description |
| --- | --- |
| `ox` | Result X coordinate. |
| `oy` | Result Y coordinate. |
| `oz` | Result Z coordinate. |
| `ot` | Result T coordinate. |
| `qx` | Base point X coordinate. |
| `qy` | Base point Y coordinate. |
| `qz` | Base point Z coordinate. |
| `qt` | Base point T coordinate. |
| `s` | 32-byte little-endian scalar. |

### Sel25519

```csharp
private static void Sel25519(long[] p, long[] q, long b)
```

Conditionally swaps two 16-limb field elements when &lt;paramref name="b"/&gt; == 1.

| Parameter | Description |
| --- | --- |
| `p` | First field element. |
| `q` | Second field element. |
| `b` | Swap selector bit (0 or 1). |

### Unpack25519

```csharp
private static void Unpack25519(long[] o, byte[] n)
```

Unpacks a 32-byte little-endian integer into 16 16-bit limbs (masking bit 255).

| Parameter | Description |
| --- | --- |
| `o` | Destination 16-limb field element. |
| `n` | Source 32-byte array. |

### UnpackNegPoint

```csharp
private static bool UnpackNegPoint(
    long[] ox,
    long[] oy,
    long[] oz,
    long[] ot,
    byte[] enc
)
```

Unpacks a 32-byte compressed Ed25519 point into negated extended coordinates (-X, Y, Z=1, T=-X\*Y).

| Parameter | Description |
| --- | --- |
| `ox` | Destination X coordinate (negated). |
| `oy` | Destination Y coordinate. |
| `oz` | Destination Z coordinate. |
| `ot` | Destination T coordinate. |
| `enc` | 32-byte compressed point encoding. |

**Returns** True when the encoding is a valid point on the twisted Edwards curve.
