[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.WebPkiBigInt`

**Declared access** `public`

Constant-time multi-precision unsigned Montgomery arithmetic supporting NIST P-256 (8 words), NIST P-384 (12 words), and RSA-2048/4096 (64..128 words).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `MaxWords` | `int` | Maximum supported limb count (128 x 32-bit words = 4,096 bits). |

[Compare](#compare) / [ComputeMontN0Inv](#computemontn0inv) / [ComputeMontR2](#computemontr2) / [Copy](#copy) / [Equals](#equals) / [FromBeBytes](#frombebytes) / [IsZero](#iszero) / [ModAdd](#modadd) / [ModSub](#modsub) / [MontMul](#montmul) / [MontPowBigExp](#montpowbigexp) / [MontPowSmallExp](#montpowsmallexp) / [ToBeBytes](#tobebytes) / [Zero](#zero)

### Compare

```csharp
public static int Compare(uint[] a, uint[] b, int k)
```

Compares two &lt;paramref name="k"/&gt;-word little-endian integers.

| Parameter | Description |
| --- | --- |
| `a` | First operand. |
| `b` | Second operand. |
| `k` | Active limb count. |

**Returns** -1 if a &lt; b, 0 if a == b, 1 if a &gt; b.

### ComputeMontN0Inv

```csharp
public static uint ComputeMontN0Inv(uint m0)
```

Computes the Montgomery parameter `-m0^(-1) mod 2^32` for any odd 32-bit low word &lt;paramref name="m0"/&gt;.

| Parameter | Description |
| --- | --- |
| `m0` | Least-significant 32-bit word of an odd modulus. |

**Returns** 32-bit Montgomery reduction factor `n0inv`.

### ComputeMontR2

```csharp
public static void ComputeMontR2(uint[] m, int k, uint[] outR2)
```

Computes `R^2 mod m = 2^(64 * k) mod m` by modular doubling for any odd &lt;paramref name="k"/&gt;-word modulus &lt;paramref name="m"/&gt;.

| Parameter | Description |
| --- | --- |
| `m` | Odd modulus. |
| `k` | Active limb count. |
| `outR2` | Destination word array receiving `R^2 mod m`. |

### Copy

```csharp
public static void Copy(uint[] dst, uint[] src, int k)
```

Copies &lt;paramref name="k"/&gt; words from &lt;paramref name="src"/&gt; into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination word array. |
| `src` | Source word array. |
| `k` | Active limb count. |

### Equals

```csharp
public static bool Equals(uint[] a, uint[] b, int k)
```

Compares two &lt;paramref name="k"/&gt;-word integers in constant time.

| Parameter | Description |
| --- | --- |
| `a` | First operand. |
| `b` | Second operand. |
| `k` | Active limb count. |

**Returns** True when all &lt;paramref name="k"/&gt; words match.

### FromBeBytes

```csharp
public static void FromBeBytes(
    byte[] src,
    int off,
    int byteLen,
    uint[] dst,
    int k
)
```

Loads a big-endian byte slice of length &lt;paramref name="byteLen"/&gt; into &lt;paramref name="k"/&gt; little-endian 32-bit words.

| Parameter | Description |
| --- | --- |
| `src` | Source big-endian byte array. |
| `off` | Starting offset in &lt;paramref name="src"/&gt;. |
| `byteLen` | Exact byte length (must be &lt;= 4 \* k). |
| `dst` | Destination little-endian word array. |
| `k` | Active limb count. |

### IsZero

```csharp
public static bool IsZero(uint[] a, int k)
```

Returns true when all &lt;paramref name="k"/&gt; words of &lt;paramref name="a"/&gt; are zero.

| Parameter | Description |
| --- | --- |
| `a` | Source word array. |
| `k` | Active limb count. |

**Returns** True when &lt;paramref name="a"/&gt; equals 0.

### ModAdd

```csharp
public static void ModAdd(uint[] dst, uint[] a, uint[] b, uint[] m, int k)
```

Computes `(a + b) mod m` in constant time for operands in `[0, m)`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination word array (may alias operands). |
| `a` | First operand. |
| `b` | Second operand. |
| `m` | Odd modulus. |
| `k` | Active limb count. |

### ModSub

```csharp
public static void ModSub(uint[] dst, uint[] a, uint[] b, uint[] m, int k)
```

Computes `(a - b) mod m` in constant time for operands in `[0, m)`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination word array (may alias operands). |
| `a` | Minuend. |
| `b` | Subtrahend. |
| `m` | Odd modulus. |
| `k` | Active limb count. |

### MontMul

```csharp
public static void MontMul(
    uint[] dst,
    uint[] a,
    uint[] b,
    uint[] m,
    int k,
    uint n0inv
)
```

Computes constant-time CIOS Montgomery multiplication `(a * b * R^(-1)) mod m` into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination word array (may alias &lt;paramref name="a"/&gt; or &lt;paramref name="b"/&gt;). |
| `a` | First operand in `[0, m)`. |
| `b` | Second operand in `[0, m)`. |
| `m` | Odd modulus. |
| `k` | Active limb count. |
| `n0inv` | Precomputed `-m[0]^(-1) mod 2^32`. |

### MontPowBigExp

```csharp
public static void MontPowBigExp(
    uint[] dst,
    uint[] baseVal,
    uint[] exp,
    uint[] m,
    uint[] r2,
    int k,
    uint n0inv
)
```

Computes `base^exp mod m` for a multi-word public exponent (such as `p - 2` or `n - 2` Fermat inversion) using Montgomery exponentiation.

| Parameter | Description |
| --- | --- |
| `dst` | Destination word array receiving `base^exp mod m`. |
| `baseVal` | Input operand in `[0, m)`. |
| `exp` | Multi-word little-endian exponent. |
| `m` | Odd modulus. |
| `r2` | Precomputed `R^2 mod m`. |
| `k` | Active limb count. |
| `n0inv` | Precomputed `-m[0]^(-1) mod 2^32`. |

### MontPowSmallExp

```csharp
public static void MontPowSmallExp(
    uint[] dst,
    uint[] baseVal,
    uint exp,
    uint[] m,
    uint[] r2,
    int k,
    uint n0inv
)
```

Computes `base^exp mod m` for a public 32-bit RSA exponent (e.g. 65537) using Montgomery exponentiation.

| Parameter | Description |
| --- | --- |
| `dst` | Destination word array receiving `base^exp mod m`. |
| `baseVal` | Input operand in `[0, m)`. |
| `exp` | Public 32-bit exponent (&gt;= 3). |
| `m` | Odd modulus. |
| `r2` | Precomputed `R^2 mod m`. |
| `k` | Active limb count. |
| `n0inv` | Precomputed `-m[0]^(-1) mod 2^32`. |

### ToBeBytes

```csharp
public static void ToBeBytes(uint[] src, int k, byte[] dst, int off, int byteLen)
```

Serializes a &lt;paramref name="k"/&gt;-word little-endian integer into &lt;paramref name="byteLen"/&gt; big-endian bytes.

| Parameter | Description |
| --- | --- |
| `src` | Source little-endian word array. |
| `k` | Active limb count. |
| `dst` | Destination byte array. |
| `off` | Starting offset in &lt;paramref name="dst"/&gt;. |
| `byteLen` | Exact big-endian output byte length. |

### Zero

```csharp
public static void Zero(uint[] dst, int k)
```

Sets &lt;paramref name="dst"/&gt;\[0..k-1\] to zero.

| Parameter | Description |
| --- | --- |
| `dst` | Destination word array. |
| `k` | Active limb count. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_one` | `uint[]` | Reusable Montgomery constant-1 operand buffer (up to 128 words). |
| `_powAcc` | `uint[]` | Reusable Montgomery exponentiation accumulator buffer (up to 128 words). |
| `_powBase` | `uint[]` | Reusable Montgomery exponentiation base buffer (up to 128 words). |
| `_sub` | `uint[]` | Reusable conditional-subtraction scratch buffer (up to 128 words). |
| `_t` | `uint[]` | Reusable CIOS Montgomery product accumulator (up to 130 words). |
