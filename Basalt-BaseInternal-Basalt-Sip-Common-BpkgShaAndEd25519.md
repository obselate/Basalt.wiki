[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.BpkgShaAndEd25519`

**Declared access** `public`

FIPS 180-4 SHA-256, SHA-512, and RFC 8032 Ed25519 key generation, signing, and strict verification for `.bpkg` bundles. Ed25519 arithmetic follows TweetNaCl (public domain). See THIRD-PARTY-NOTICES.txt.

## Public members

[ConstantTimeEquals](#constanttimeequals) / [Ed25519PublicFromSeed](#ed25519publicfromseed) / [Ed25519SignWithSeed](#ed25519signwithseed) / [Ed25519Verify](#ed25519verify) / [Prewarm](#prewarm) / [RunSelfTest](#runselftest) / [Sha256Array](#sha256array) / [Sha256Final](#sha256final) / [Sha256Mem](#sha256mem) / [Sha256Reset](#sha256reset) / [Sha256UpdateArray](#sha256updatearray) / [Sha256UpdateMem](#sha256updatemem) / [Sha512Array](#sha512array)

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

Compares two byte slices in constant time.

| Parameter | Description |
| --- | --- |
| `a` | First byte array. |
| `aOff` | Starting offset in &lt;paramref name="a"/&gt;. |
| `b` | Second byte array. |
| `bOff` | Starting offset in &lt;paramref name="b"/&gt;. |
| `len` | Byte length to compare. |

**Returns** True when all &lt;paramref name="len"/&gt; bytes match.

### Ed25519PublicFromSeed

```csharp
public static void Ed25519PublicFromSeed(
    byte[] seed,
    int seedOff,
    byte[] outPub,
    int pubOff
)
```

Derives the 32-byte RFC 8032 Ed25519 public key from a 32-byte private seed.

| Parameter | Description |
| --- | --- |
| `seed` | Source 32-byte private seed array. |
| `seedOff` | Starting offset in &lt;paramref name="seed"/&gt;. |
| `outPub` | Destination 32-byte public key array. |
| `pubOff` | Starting offset in &lt;paramref name="outPub"/&gt;. |

### Ed25519SignWithSeed

```csharp
public static bool Ed25519SignWithSeed(
    byte[] seed,
    int seedOff,
    byte[] msg,
    int msgOff,
    int msgLen,
    byte[] outSig,
    int sigOff
)
```

Signs a message of up to 2,112 bytes with a 32-byte RFC 8032 Ed25519 private seed.

| Parameter | Description |
| --- | --- |
| `seed` | Source 32-byte private seed array. |
| `seedOff` | Starting offset in &lt;paramref name="seed"/&gt;. |
| `msg` | Message byte array. |
| `msgOff` | Starting offset in &lt;paramref name="msg"/&gt;. |
| `msgLen` | Message byte length (0..2112). |
| `outSig` | Destination 64-byte signature array. |
| `sigOff` | Starting offset in &lt;paramref name="outSig"/&gt;. |

**Returns** True when the signature was generated cleanly.

### Ed25519Verify

```csharp
public static bool Ed25519Verify(
    byte[] pub32,
    int pubOff,
    byte[] msg,
    int msgOff,
    int msgLen,
    byte[] sig64,
    int sigOff
)
```

Verifies an RFC 8032 Ed25519 signature over a message slice (0..2112 bytes) with strict S &lt; L canonicality.

| Parameter | Description |
| --- | --- |
| `pub32` | Public key byte array. |
| `pubOff` | Starting offset of 32-byte public key. |
| `msg` | Message byte array. |
| `msgOff` | Starting offset in &lt;paramref name="msg"/&gt;. |
| `msgLen` | Message byte length (0..2112). |
| `sig64` | Signature byte array. |
| `sigOff` | Starting offset of 64-byte signature. |

**Returns** True when the signature is valid under RFC 8032.

### Prewarm

```csharp
public static void Prewarm()
```

Initializes all SHA-256, SHA-512, and Ed25519 constant tables and static workspaces before baseline audits.

### RunSelfTest

```csharp
public static bool RunSelfTest()
```

Runs deterministic SHA-256 and RFC 8032 Ed25519 keygen, sign, verify, and tamper-rejection self-tests.

**Returns** True when all self-tests pass.

### Sha256Array

```csharp
public static void Sha256Array(
    byte[] src,
    int off,
    int len,
    byte[] dst,
    int dstOff
)
```

Computes SHA-256 over a byte array slice in one call.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `off` | Starting offset in &lt;paramref name="src"/&gt;. |
| `len` | Byte length to hash. |
| `dst` | Destination byte array. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |

### Sha256Final

```csharp
public static void Sha256Final(byte[] dst, int dstOff)
```

Finalizes the streaming SHA-256 context and writes the 32-byte digest into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `dstOff` | Starting byte offset in &lt;paramref name="dst"/&gt;. |

### Sha256Mem

```csharp
public static void Sha256Mem(ulong baseAddr, ulong len, byte[] dst, int dstOff)
```

Computes SHA-256 over a mapped virtual memory range in one call.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped readable virtual base address. |
| `len` | Byte length to hash. |
| `dst` | Destination byte array. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |

### Sha256Reset

```csharp
public static void Sha256Reset()
```

Resets the streaming SHA-256 context to the FIPS 180-4 initial hash vector.

### Sha256UpdateArray

```csharp
public static void Sha256UpdateArray(byte[] src, int off, int len)
```

Feeds bytes from a managed array slice into the streaming SHA-256 context.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `off` | Starting byte offset. |
| `len` | Number of bytes to absorb. |

### Sha256UpdateMem

```csharp
public static void Sha256UpdateMem(ulong baseAddr, ulong len)
```

Feeds bytes from mapped Ring-3 virtual memory into the streaming SHA-256 context.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped readable virtual base address. |
| `len` | Number of bytes to absorb. |

### Sha512Array

```csharp
public static void Sha512Array(
    byte[] src,
    int off,
    int len,
    byte[] dst,
    int dstOff
)
```

Computes FIPS 180-4 SHA-512 over a byte array slice into a 64-byte destination buffer.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `off` | Starting offset in &lt;paramref name="src"/&gt;. |
| `len` | Byte length to hash. |
| `dst` | Destination byte array with at least 64 bytes from &lt;paramref name="dstOff"/&gt;. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_cmpA` | `byte[]` | Reusable 32-byte field comparison workspace A. |
| `_cmpB` | `byte[]` | Reusable 32-byte field comparison workspace B. |
| `_edAz` | `byte[]` | Reusable 64-byte SHA-512 seed expansion buffer. |
| `_edCheck` | `byte[]` | Reusable 32-byte encoded check point buffer. |
| `_edHash` | `byte[]` | Reusable 64-byte SHA-512 scratch digest buffer. |
| `_edMsgBuf` | `byte[]` | Reusable 2,176-byte staging buffer for Ed25519 SHA-512 hash inputs (prefix/R/A + message). |
| `_edPubTmp` | `byte[]` | Reusable 32-byte encoded public key buffer. |
| `_edRTmp` | `byte[]` | Reusable 32-byte encoded R point buffer. |
| `_edScalarA` | `byte[]` | Reusable 32-byte clamped secret scalar buffer. |
| `_edScalarK` | `byte[]` | Reusable 32-byte challenge scalar k buffer. |
| `_edScalarR` | `byte[]` | Reusable 32-byte nonce scalar r buffer. |
| `_fA` | `long[]` | Reusable field scratch register A. |
| `_fB` | `long[]` | Reusable field scratch register B. |
| `_fC` | `long[]` | Reusable field scratch register C. |
| `_fD` | `long[]` | Reusable field scratch register D. |
| `_fE` | `long[]` | Reusable field scratch register E. |
| `_fF` | `long[]` | Reusable field scratch register F. |
| `_fG` | `long[]` | Reusable field scratch register G. |
| `_fH` | `long[]` | Reusable field scratch register H. |
| `_fT` | `long[]` | Reusable field scratch register T. |
| `_feBx` | `long[]` | Ed25519 base point X coordinate in 16-limb form. |
| `_feBy` | `long[]` | Ed25519 base point Y coordinate (4/5 mod p) in 16-limb form. |
| `_feD` | `long[]` | Constant d = -121665/121666 mod (2^255 - 19) in 16-limb radix-2^16 form. |
| `_feD2` | `long[]` | Constant 2\*d mod (2^255 - 19) in 16-limb radix-2^16 form. |
| `_feI` | `long[]` | Constant sqrt(-1) = 2^((p-1)/4) mod p in 16-limb form. |
| `_feOne` | `long[]` | Constant 1 in 16-limb form. |
| `_invC` | `long[]` | Reusable inversion workspace. |
| `_k256` | `uint[]` | FIPS 180-4 SHA-256 round constants K\[0..63\]. |
| `_k512` | `ulong[]` | FIPS 180-4 SHA-512 round constants K\[0..79\]. |
| `_modX` | `long[]` | Reusable 64-limb signed accumulator for Ed25519 modulo-L scalar reduction. |
| `_mulTmp` | `long[]` | Reusable 31-limb multiplication workspace. |
| `_orderL` | `byte[]` | Ed25519 group order L bytes in little-endian order. |
| `_packM` | `long[]` | Reusable pack field workspace M. |
| `_packT` | `long[]` | Reusable pack field workspace T. |
| `_padBlock` | `byte[]` | Reusable 128-byte final padding block for SHA-256 and SHA-512. |
| `_ptPt` | `long[]` | Reusable extended point T coordinate P. |
| `_ptPx` | `long[]` | Reusable extended point coordinates for scalar multiplication and point addition. |
| `_ptPy` | `long[]` | Reusable extended point Y coordinate P. |
| `_ptPz` | `long[]` | Reusable extended point Z coordinate P. |
| `_ptQt` | `long[]` | Reusable extended point T coordinate Q. |
| `_ptQx` | `long[]` | Reusable extended point X coordinate Q. |
| `_ptQy` | `long[]` | Reusable extended point Y coordinate Q. |
| `_ptQz` | `long[]` | Reusable extended point Z coordinate Q. |
| `_ptRt` | `long[]` | Reusable extended point T coordinate R. |
| `_ptRx` | `long[]` | Reusable extended point X coordinate R. |
| `_ptRy` | `long[]` | Reusable extended point Y coordinate R. |
| `_ptRz` | `long[]` | Reusable extended point Z coordinate R. |
| `_ready` | `bool` | True once SHA and Ed25519 constant tables are initialized. |
| `_s256` | `uint[]` | Streaming SHA-256 8-word state. |
| `_s256Buf` | `byte[]` | Streaming SHA-256 64-byte partial block buffer. |
| `_s256BufLen` | `uint` | Streaming SHA-256 buffered byte count. |
| `_s256Total` | `ulong` | Streaming SHA-256 cumulative byte count. |
| `_w256` | `uint[]` | Reusable 64-word SHA-256 message schedule. |
| `_w512` | `ulong[]` | Reusable 80-word SHA-512 message schedule. |

[Car25519](#car25519) / [Compress256Array](#compress256array) / [Compress256Loaded](#compress256loaded) / [Compress256Mem](#compress256mem) / [Compress512Block](#compress512block) / [CswapPoint](#cswappoint) / [FeAdd](#feadd) / [FeCopy](#fecopy) / [FeInv](#feinv) / [FeMul](#femul) / [FePow2523](#fepow2523) / [FeSqr](#fesqr) / [FeSub](#fesub) / [FeZero](#fezero) / [InitEdConstants](#initedconstants) / [InitShaTables](#initshatables) / [IsCanonicalScalar](#iscanonicalscalar) / [ModLFromWork](#modlfromwork) / [Neq25519](#neq25519) / [Pack25519](#pack25519) / [PackPoint](#packpoint) / [Par25519](#par25519) / [PointAdd](#pointadd) / [ReduceModL64](#reducemodl64) / [Rotr32](#rotr32) / [Rotr64](#rotr64) / [ScalarMult](#scalarmult) / [ScalarMultBase](#scalarmultbase) / [Sel25519](#sel25519) / [Unpack25519](#unpack25519) / [UnpackNegPoint](#unpacknegpoint) / [WriteBeU32](#writebeu32) / [WriteBeU64](#writebeu64)

### Car25519

```csharp
private static void Car25519(long[] o)
```

Propagates carries across 16 field limbs modulo 2^255 - 19.

| Parameter | Description |
| --- | --- |
| `o` | Field element updated in place. |

### Compress256Array

```csharp
private static void Compress256Array(uint[] st, byte[] src, int off)
```

Compresses one 64-byte SHA-256 block from a byte array into &lt;paramref name="st"/&gt;.

| Parameter | Description |
| --- | --- |
| `st` | 8-word SHA-256 state. |
| `src` | Source byte array. |
| `off` | Starting offset of the 64-byte block. |

### Compress256Loaded

```csharp
private static void Compress256Loaded(uint[] st)
```

Runs the 64-round FIPS 180-4 SHA-256 compression over preloaded &lt;see cref="_w256"/&gt; words 0..15.

| Parameter | Description |
| --- | --- |
| `st` | 8-word SHA-256 state updated in place. |

### Compress256Mem

```csharp
private static void Compress256Mem(uint[] st, ulong addr)
```

Compresses one 64-byte SHA-256 block from mapped virtual memory into &lt;paramref name="st"/&gt;.

| Parameter | Description |
| --- | --- |
| `st` | 8-word SHA-256 state. |
| `addr` | Mapped readable virtual address of the 64-byte block. |

### Compress512Block

```csharp
private static void Compress512Block(
    ref ulong h0,
    ref ulong h1,
    ref ulong h2,
    ref ulong h3,
    ref ulong h4,
    ref ulong h5,
    ref ulong h6,
    ref ulong h7,
    byte[] src,
    int off
)
```

Compresses one 128-byte SHA-512 block into state words &lt;paramref name="h0"/&gt;..&lt;paramref name="h7"/&gt;.

| Parameter | Description |
| --- | --- |
| `h0` | State word 0. |
| `h1` | State word 1. |
| `h2` | State word 2. |
| `h3` | State word 3. |
| `h4` | State word 4. |
| `h5` | State word 5. |
| `h6` | State word 6. |
| `h7` | State word 7. |
| `src` | Source byte array. |
| `off` | Starting byte offset of the 128-byte block. |

### CswapPoint

```csharp
private static void CswapPoint(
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

Conditionally swaps extended points P and Q when &lt;paramref name="b"/&gt; == 1.

| Parameter | Description |
| --- | --- |
| `px` | Point P X coordinate. |
| `py` | Point P Y coordinate. |
| `pz` | Point P Z coordinate. |
| `pt` | Point P T coordinate. |
| `qx` | Point Q X coordinate. |
| `qy` | Point Q Y coordinate. |
| `qz` | Point Q Z coordinate. |
| `qt` | Point Q T coordinate. |
| `b` | Selector bit (0 or 1). |

### FeAdd

```csharp
private static void FeAdd(long[] o, long[] a, long[] b)
```

Adds two 16-limb field elements.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | First operand. |
| `b` | Second operand. |

### FeCopy

```csharp
private static void FeCopy(long[] dst, long[] src)
```

Copies a 16-limb field element.

| Parameter | Description |
| --- | --- |
| `dst` | Destination field element. |
| `src` | Source field element. |

### FeInv

```csharp
private static void FeInv(long[] o, long[] a)
```

Computes multiplicative inverse in GF(2^255 - 19).

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | Input operand. |

### FeMul

```csharp
private static void FeMul(long[] o, long[] a, long[] b)
```

Multiplies two 16-limb field elements modulo 2^255 - 19 using static workspace &lt;see cref="_mulTmp"/&gt;.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | First operand. |
| `b` | Second operand. |

### FePow2523

```csharp
private static void FePow2523(long[] o, long[] a)
```

Raises &lt;paramref name="a"/&gt; to 2^252 - 3 in GF(2^255 - 19).

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | Input operand. |

### FeSqr

```csharp
private static void FeSqr(long[] o, long[] a)
```

Squares a 16-limb field element modulo 2^255 - 19.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | Input operand. |

### FeSub

```csharp
private static void FeSub(long[] o, long[] a, long[] b)
```

Subtracts two 16-limb field elements.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `a` | First operand. |
| `b` | Second operand. |

### FeZero

```csharp
private static void FeZero(long[] o)
```

Sets all 16 limbs of field element &lt;paramref name="o"/&gt; to zero.

| Parameter | Description |
| --- | --- |
| `o` | Target 16-limb field element. |

### InitEdConstants

```csharp
private static void InitEdConstants()
```

Populates Ed25519 twisted Edwards field constants and group order L.

### InitShaTables

```csharp
private static void InitShaTables()
```

Populates FIPS 180-4 SHA-256 and SHA-512 round constant tables.

### IsCanonicalScalar

```csharp
private static bool IsCanonicalScalar(byte[] s, int off)
```

Returns true when the 32-byte little-endian scalar at &lt;paramref name="s"/&gt; is strictly less than L.

| Parameter | Description |
| --- | --- |
| `s` | Source byte array. |
| `off` | Starting byte offset of the 32-byte scalar. |

**Returns** True when scalar &lt; L.

### ModLFromWork

```csharp
private static void ModLFromWork(byte[] out32)
```

Reduces the 64-limb signed accumulator &lt;see cref="_modX"/&gt; modulo L into &lt;paramref name="out32"/&gt;.

| Parameter | Description |
| --- | --- |
| `out32` | Destination 32-byte canonical scalar. |

### Neq25519

```csharp
private static bool Neq25519(long[] a, long[] b)
```

Returns true when two field elements are unequal in GF(2^255 - 19).

| Parameter | Description |
| --- | --- |
| `a` | First field element. |
| `b` | Second field element. |

**Returns** True when unequal.

### Pack25519

```csharp
private static void Pack25519(byte[] o, long[] n)
```

Packs a 16-limb field element canonically modulo 2^255 - 19 into 32 bytes.

| Parameter | Description |
| --- | --- |
| `o` | Destination 32-byte array. |
| `n` | Source field element. |

### PackPoint

```csharp
private static void PackPoint(byte[] out32, long[] px, long[] py, long[] pz)
```

Packs an extended Edwards25519 point into its canonical 32-byte compressed representation.

| Parameter | Description |
| --- | --- |
| `out32` | Destination 32-byte buffer. |
| `px` | Point X coordinate. |
| `py` | Point Y coordinate. |
| `pz` | Point Z coordinate. |

### Par25519

```csharp
private static int Par25519(long[] a)
```

Returns the canonical parity bit of field element &lt;paramref name="a"/&gt;.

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

Adds extended Edwards25519 point Q into P in place: P = P + Q.

| Parameter | Description |
| --- | --- |
| `px` | Point P X coordinate. |
| `py` | Point P Y coordinate. |
| `pz` | Point P Z coordinate. |
| `pt` | Point P T coordinate. |
| `qx` | Point Q X coordinate. |
| `qy` | Point Q Y coordinate. |
| `qz` | Point Q Z coordinate. |
| `qt` | Point Q T coordinate. |

### ReduceModL64

```csharp
private static void ReduceModL64(byte[] out32, byte[] in64)
```

Reduces a 64-byte little-endian hash digest modulo the Ed25519 group order L into 32 bytes.

| Parameter | Description |
| --- | --- |
| `out32` | Destination 32-byte reduced scalar. |
| `in64` | Source 64-byte little-endian integer. |

### Rotr32

```csharp
private static uint Rotr32(uint v, int n)
```

Rotates a 32-bit word right by &lt;paramref name="n"/&gt; bits.

| Parameter | Description |
| --- | --- |
| `v` | Input 32-bit word. |
| `n` | Shift amount (1..31). |

**Returns** Rotated 32-bit word.

### Rotr64

```csharp
private static ulong Rotr64(ulong v, int n)
```

Rotates a 64-bit word right by &lt;paramref name="n"/&gt; bits.

| Parameter | Description |
| --- | --- |
| `v` | Input 64-bit word. |
| `n` | Shift amount (1..63). |

**Returns** Rotated 64-bit word.

### ScalarMult

```csharp
private static void ScalarMult(
    long[] px,
    long[] py,
    long[] pz,
    long[] pt,
    long[] qx,
    long[] qy,
    long[] qz,
    long[] qt,
    byte[] s32
)
```

Computes scalar multiplication P = s \* Q on Edwards25519.

| Parameter | Description |
| --- | --- |
| `px` | Destination X coordinate. |
| `py` | Destination Y coordinate. |
| `pz` | Destination Z coordinate. |
| `pt` | Destination T coordinate. |
| `qx` | Input base X coordinate (overwritten as working copy). |
| `qy` | Input base Y coordinate (overwritten as working copy). |
| `qz` | Input base Z coordinate (overwritten as working copy). |
| `qt` | Input base T coordinate (overwritten as working copy). |
| `s32` | 32-byte little-endian scalar. |

### ScalarMultBase

```csharp
private static void ScalarMultBase(
    long[] px,
    long[] py,
    long[] pz,
    long[] pt,
    byte[] s32
)
```

Computes scalar multiplication P = s \* B with the Edwards25519 base point B.

| Parameter | Description |
| --- | --- |
| `px` | Destination X coordinate. |
| `py` | Destination Y coordinate. |
| `pz` | Destination Z coordinate. |
| `pt` | Destination T coordinate. |
| `s32` | 32-byte little-endian scalar. |

### Sel25519

```csharp
private static void Sel25519(long[] p, long[] q, long b)
```

Conditionally swaps two 16-limb field elements when &lt;paramref name="b"/&gt; == 1.

| Parameter | Description |
| --- | --- |
| `p` | First field element. |
| `q` | Second field element. |
| `b` | Selector bit (0 or 1). |

### Unpack25519

```csharp
private static void Unpack25519(long[] o, byte[] n)
```

Unpacks 32 little-endian bytes into 16 16-bit limbs masking bit 255.

| Parameter | Description |
| --- | --- |
| `o` | Destination field element. |
| `n` | Source 32-byte array. |

### UnpackNegPoint

```csharp
private static bool UnpackNegPoint(
    long[] rx,
    long[] ry,
    long[] rz,
    long[] rt,
    byte[] p32
)
```

Unpacks a 32-byte compressed Ed25519 point and negates its X coordinate for verification.

| Parameter | Description |
| --- | --- |
| `rx` | Destination X coordinate. |
| `ry` | Destination Y coordinate. |
| `rz` | Destination Z coordinate. |
| `rt` | Destination T coordinate. |
| `p32` | Source 32-byte compressed point. |

**Returns** True when the point is valid on the Edwards25519 curve.

### WriteBeU32

```csharp
private static void WriteBeU32(byte[] dst, int off, uint v)
```

Writes a 32-bit unsigned integer in big-endian byte order.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `off` | Starting byte offset. |
| `v` | 32-bit unsigned value. |

### WriteBeU64

```csharp
private static void WriteBeU64(byte[] dst, int off, ulong v)
```

Writes a 64-bit unsigned integer in big-endian byte order.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `off` | Starting byte offset. |
| `v` | 64-bit unsigned value. |
