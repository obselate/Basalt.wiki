[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.Aes128Gcm`

**Declared access** `public`

Constant-time FIPS 197 AES-128 and NIST SP 800-38D AES-128-GCM AEAD implementation with read-only CPU feature dispatch and immediate state zeroization for TLS_AES_128_GCM_SHA256 (0x1301).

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

Authenticates and decrypts &lt;paramref name="ctLen"/&gt; ciphertext bytes at &lt;paramref name="ctAddr"/&gt; using AES-128-GCM, zeroing &lt;paramref name="ptAddr"/&gt; on tag failure.

| Parameter | Description |
| --- | --- |
| `key` | 16-byte AES-128 key. |
| `nonce` | 12-byte GCM IV/nonce. |
| `aad` | Additional authenticated data array. |
| `aadLen` | Exact byte length of &lt;paramref name="aad"/&gt;. |
| `ctAddr` | Mapped readable virtual address of ciphertext bytes. |
| `ctLen` | Exact byte length of ciphertext. |
| `expectedTag` | 16-byte received authentication tag. |
| `ptAddr` | Mapped writable virtual address for decrypted plaintext. |

**Returns** True when the GCM authentication tag verified in constant time.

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

Encrypts &lt;paramref name="ptLen"/&gt; bytes at &lt;paramref name="ptAddr"/&gt; using AES-128-GCM and writes the 16-byte GMAC tag to &lt;paramref name="tagOut"/&gt;.

| Parameter | Description |
| --- | --- |
| `key` | 16-byte AES-128 key. |
| `nonce` | 12-byte GCM IV/nonce. |
| `aad` | Additional authenticated data array. |
| `aadLen` | Exact byte length of &lt;paramref name="aad"/&gt;. |
| `ptAddr` | Mapped readable virtual address of plaintext bytes. |
| `ptLen` | Exact byte length of plaintext. |
| `ctAddr` | Mapped writable virtual address for ciphertext. |
| `tagOut` | 16-byte destination array for authentication tag. |

### EnsureTables

```csharp
public static void EnsureTables()
```

Ensures shared constant-time crypto tables are initialized without creating secret-indexed AES lookup tables.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_calcTag` | `byte[]` | Reusable 16-byte computed authentication tag. |
| `_ctr` | `byte[]` | Reusable 16-byte GCTR counter block. |
| `_ej0` | `byte[]` | Reusable 16-byte E(K, J0) mask block. |
| `_ghashBlk` | `byte[]` | Reusable 16-byte GHASH block staging buffer. |
| `_ghashH` | `byte[]` | Reusable 16-byte GHASH subkey H = AES(K, 0^128). |
| `_ghashY` | `byte[]` | Reusable 16-byte GHASH accumulator Y. |
| `_j0` | `byte[]` | Reusable 16-byte J0 initial counter block. |
| `_ks` | `byte[]` | Reusable 16-byte GCTR keystream output block. |
| `_rk` | `byte[]` | Expanded AES-128 round keys (11 rounds x 16 bytes = 176 bytes). |

[ComputeGcmTag](#computegcmtag) / [EncryptBlock](#encryptblock) / [GhashUpdate](#ghashupdate) / [IncrementCtr32](#incrementctr32) / [InitGcmContext](#initgcmcontext) / [LoadBe64Array](#loadbe64array) / [RunGctr](#rungctr) / [WriteBe64Array](#writebe64array) / [ZeroWorkingState](#zeroworkingstate)

### ComputeGcmTag

```csharp
private static void ComputeGcmTag(
    byte[] aad,
    int aadLen,
    ulong ctAddr,
    uint ctLen,
    byte[] tagOut
)
```

Computes the 16-byte AES-GCM authentication tag over AAD and ciphertext bytes.

| Parameter | Description |
| --- | --- |
| `aad` | Additional authenticated data array. |
| `aadLen` | Exact AAD byte length. |
| `ctAddr` | Mapped virtual address of ciphertext bytes. |
| `ctLen` | Exact ciphertext byte length. |
| `tagOut` | 16-byte output array. |

### EncryptBlock

```csharp
private static void EncryptBlock(byte[] inBlk, byte[] outBlk)
```

Encrypts one 16-byte block &lt;paramref name="inBlk"/&gt; into &lt;paramref name="outBlk"/&gt; via read-only CPU-feature-dispatched hardware AES or constant-time software AES.

| Parameter | Description |
| --- | --- |
| `inBlk` | 16-byte input block. |
| `outBlk` | 16-byte output block (may alias &lt;paramref name="inBlk"/&gt;). |

### GhashUpdate

```csharp
private static void GhashUpdate(byte[] blk)
```

XORs one 16-byte block into &lt;see cref="_ghashY"/&gt; and multiplies by H in GF(2^128).

| Parameter | Description |
| --- | --- |
| `blk` | 16-byte block to fold into GHASH. |

### IncrementCtr32

```csharp
private static void IncrementCtr32(byte[] ctr)
```

Increments the 32-bit big-endian counter in bytes 12..15 of a 16-byte GCM counter block.

| Parameter | Description |
| --- | --- |
| `ctr` | 16-byte counter block. |

### InitGcmContext

```csharp
private static void InitGcmContext(byte[] nonce)
```

Computes H = E(K, 0), J0 = nonce \|\| 1, and E(K, J0) for the active AES-128 key and 12-byte nonce.

| Parameter | Description |
| --- | --- |
| `nonce` | 12-byte GCM nonce. |

### LoadBe64Array

```csharp
private static ulong LoadBe64Array(byte[] buf, int off)
```

Reads a 64-bit big-endian integer from &lt;paramref name="buf"/&gt; at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Byte offset. |

**Returns** 64-bit integer value.

### RunGctr

```csharp
private static void RunGctr(ulong srcAddr, ulong dstAddr, uint len)
```

Runs NIST SP 800-38D GCTR mode XORing &lt;paramref name="len"/&gt; bytes from &lt;paramref name="srcAddr"/&gt; into &lt;paramref name="dstAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `srcAddr` | Source mapped virtual address. |
| `dstAddr` | Destination mapped virtual address. |
| `len` | Exact byte length. |

### WriteBe64Array

```csharp
private static void WriteBe64Array(byte[] buf, int off, ulong val)
```

Writes a 64-bit big-endian integer into &lt;paramref name="buf"/&gt; at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Destination byte array. |
| `off` | Byte offset. |
| `val` | 64-bit integer value. |

### ZeroWorkingState

```csharp
private static void ZeroWorkingState()
```

Immediately zeroes all AES-128-GCM round keys, GHASH subkeys, keystream blocks, and volatile vector registers.
