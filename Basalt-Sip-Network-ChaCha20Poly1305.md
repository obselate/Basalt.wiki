[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.ChaCha20Poly1305`

**Declared access** `public`

RFC 8439 ChaCha20-Poly1305 AEAD implementation using constant-time 26-bit radix Poly1305 arithmetic. Poly1305 follows poly1305-donna (public domain). See THIRD-PARTY-NOTICES.txt.

## Public members

### Decrypt

```csharp
public static bool Decrypt(
    byte[] key,
    byte[] nonce,
    byte[] aad,
    int aadLen,
    ulong ctAddr,
    uint ctLen,
    byte[] expectedTag,
    ulong ptAddr
)
```

Authenticates and decrypts &lt;paramref name="ctLen"/&gt; ciphertext bytes at &lt;paramref name="ctAddr"/&gt; into &lt;paramref name="ptAddr"/&gt;, zeroing &lt;paramref name="ptAddr"/&gt; on tag mismatch.

| Parameter | Description |
| --- | --- |
| `key` | 32-byte symmetric key. |
| `nonce` | 12-byte RFC 8439 nonce. |
| `aad` | Additional authenticated data byte array. |
| `aadLen` | Exact byte length of &lt;paramref name="aad"/&gt;. |
| `ctAddr` | Mapped readable virtual address of ciphertext bytes. |
| `ctLen` | Exact byte length of ciphertext. |
| `expectedTag` | 16-byte received authentication tag. |
| `ptAddr` | Mapped writable virtual address for decrypted plaintext. |

**Returns** True when the Poly1305 authentication tag verified in constant time.

### Encrypt

```csharp
public static void Encrypt(
    byte[] key,
    byte[] nonce,
    byte[] aad,
    int aadLen,
    ulong ptAddr,
    uint ptLen,
    ulong ctAddr,
    byte[] tagOut
)
```

Encrypts &lt;paramref name="ptLen"/&gt; bytes at &lt;paramref name="ptAddr"/&gt; into &lt;paramref name="ctAddr"/&gt; and writes the 16-byte Poly1305 tag to &lt;paramref name="tagOut"/&gt;.

| Parameter | Description |
| --- | --- |
| `key` | 32-byte symmetric key. |
| `nonce` | 12-byte RFC 8439 nonce. |
| `aad` | Additional authenticated data byte array. |
| `aadLen` | Exact byte length of &lt;paramref name="aad"/&gt;. |
| `ptAddr` | Mapped readable virtual address of plaintext bytes. |
| `ptLen` | Exact byte length of plaintext. |
| `ctAddr` | Mapped writable virtual address for ciphertext (may alias &lt;paramref name="ptAddr"/&gt;). |
| `tagOut` | 16-byte destination array for the authentication tag. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_block` | `byte[]` | Reusable 64-byte ChaCha20 keystream block. |
| `_calcTag` | `byte[]` | Reusable 16-byte computed Poly1305 authentication tag. |
| `_init` | `uint[]` | Reusable 16-word ChaCha20 initial state. |
| `_polyBuf` | `byte[]` | Reusable 16-byte Poly1305 block staging buffer. |
| `_polyKey` | `byte[]` | Reusable 32-byte Poly1305 one-time key. |
| `_state` | `uint[]` | Reusable 16-word ChaCha20 working state. |

[ChaChaBlock](#chachablock) / [ComputeAeadTag](#computeaeadtag) / [LoadLe32Array](#loadle32array) / [Poly1305Block](#poly1305block) / [QuarterRound](#quarterround) / [Rotl32](#rotl32) / [WriteLe32Array](#writele32array) / [WriteLe64Array](#writele64array) / [XorKeystream](#xorkeystream)

### ChaChaBlock

```csharp
private static void ChaChaBlock(byte[] key, uint counter, byte[] nonce)
```

Generates one 64-byte ChaCha20 block into &lt;see cref="_block"/&gt;.

| Parameter | Description |
| --- | --- |
| `key` | 32-byte key. |
| `counter` | 32-bit block counter. |
| `nonce` | 12-byte nonce. |

### ComputeAeadTag

```csharp
private static void ComputeAeadTag(
    byte[] key32,
    byte[] aad,
    int aadLen,
    ulong ctAddr,
    uint ctLen,
    byte[] tagOut
)
```

Computes the RFC 8439 Section 2.8 Poly1305 AEAD tag over AAD \|\| pad16 \|\| ciphertext \|\| pad16 \|\| le64(aadLen) \|\| le64(ctLen).

| Parameter | Description |
| --- | --- |
| `key32` | 32-byte one-time Poly1305 key (r \|\| s). |
| `aad` | Additional authenticated data byte array. |
| `aadLen` | Exact byte length of AAD. |
| `ctAddr` | Mapped readable virtual address of ciphertext bytes. |
| `ctLen` | Exact byte length of ciphertext. |
| `tagOut` | 16-byte destination array. |

### LoadLe32Array

```csharp
private static uint LoadLe32Array(byte[] buf, int off)
```

Reads a little-endian 32-bit unsigned integer from &lt;paramref name="buf"/&gt; at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Byte offset. |

**Returns** 32-bit integer value.

### Poly1305Block

```csharp
private static void Poly1305Block(
    byte[] blk,
    ulong r0,
    ulong r1,
    ulong r2,
    ulong r3,
    ulong r4,
    ulong s1,
    ulong s2,
    ulong s3,
    ulong s4,
    ref ulong h0,
    ref ulong h1,
    ref ulong h2,
    ref ulong h3,
    ref ulong h4
)
```

Processes one 16-byte padded Poly1305 message block with hibit = 2^128 in 5x26-bit limbs.

| Parameter | Description |
| --- | --- |
| `blk` | 16-byte block buffer. |
| `r0` | Clamped key limb 0. |
| `r1` | Clamped key limb 1. |
| `r2` | Clamped key limb 2. |
| `r3` | Clamped key limb 3. |
| `r4` | Clamped key limb 4. |
| `s1` | Pre-multiplied 5\*r1. |
| `s2` | Pre-multiplied 5\*r2. |
| `s3` | Pre-multiplied 5\*r3. |
| `s4` | Pre-multiplied 5\*r4. |
| `h0` | Accumulator limb 0. |
| `h1` | Accumulator limb 1. |
| `h2` | Accumulator limb 2. |
| `h3` | Accumulator limb 3. |
| `h4` | Accumulator limb 4. |

### QuarterRound

```csharp
private static void QuarterRound(int a, int b, int c, int d)
```

Executes one RFC 8439 ChaCha20 quarter round on four state indices.

| Parameter | Description |
| --- | --- |
| `a` | First state index. |
| `b` | Second state index. |
| `c` | Third state index. |
| `d` | Fourth state index. |

### Rotl32

```csharp
private static uint Rotl32(uint v, int bits)
```

Rotates a 32-bit unsigned integer left by &lt;paramref name="bits"/&gt; bits.

| Parameter | Description |
| --- | --- |
| `v` | Input 32-bit value. |
| `bits` | Rotation count (1..31). |

**Returns** Rotated 32-bit value.

### WriteLe32Array

```csharp
private static void WriteLe32Array(byte[] buf, int off, uint val)
```

Writes a little-endian 32-bit unsigned integer into &lt;paramref name="buf"/&gt; at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Destination byte array. |
| `off` | Byte offset. |
| `val` | 32-bit integer value. |

### WriteLe64Array

```csharp
private static void WriteLe64Array(byte[] buf, int off, ulong val)
```

Writes a little-endian 64-bit unsigned integer into &lt;paramref name="buf"/&gt; at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Destination byte array. |
| `off` | Byte offset. |
| `val` | 64-bit integer value. |

### XorKeystream

```csharp
private static void XorKeystream(
    byte[] key,
    uint initCounter,
    byte[] nonce,
    ulong srcAddr,
    ulong dstAddr,
    uint len
)
```

XORs &lt;paramref name="len"/&gt; bytes from &lt;paramref name="srcAddr"/&gt; into &lt;paramref name="dstAddr"/&gt; with the ChaCha20 keystream starting at &lt;paramref name="initCounter"/&gt;.

| Parameter | Description |
| --- | --- |
| `key` | 32-byte symmetric key. |
| `initCounter` | Initial 32-bit block counter (1 for RFC 8439 AEAD). |
| `nonce` | 12-byte nonce. |
| `srcAddr` | Source mapped virtual address. |
| `dstAddr` | Destination mapped virtual address. |
| `len` | Exact byte length. |
