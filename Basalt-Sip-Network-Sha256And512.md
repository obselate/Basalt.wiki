[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.Sha256And512`

**Declared access** `public`

Pure-G# FIPS 180-4 SHA-256, SHA-384, SHA-512, RFC 2104 HMAC-SHA256, RFC 5869 HKDF-SHA256, and RFC 8446 HKDF-Expand-Label primitives.

## Public members

[ConstantTimeEquals](#constanttimeequals) / [EnsureTables](#ensuretables) / [HkdfExpandLabelSha256](#hkdfexpandlabelsha256) / [HkdfExpandSha256](#hkdfexpandsha256) / [HkdfExtractSha256](#hkdfextractsha256) / [HmacSha256](#hmacsha256) / [Sha256Addr](#sha256addr) / [Sha256Array](#sha256array) / [Sha256TwoParts](#sha256twoparts) / [Sha384Addr](#sha384addr) / [Sha384Array](#sha384array) / [Sha384TwoParts](#sha384twoparts) / [Sha512Array](#sha512array) / [Sha512Prefix64AndAddr](#sha512prefix64andaddr) / [Sha512ThreeParts](#sha512threeparts) / [TranscriptInit](#transcriptinit) / [TranscriptSnapshot](#transcriptsnapshot) / [TranscriptUpdateAddr](#transcriptupdateaddr) / [TranscriptUpdateArray](#transcriptupdatearray)

### ConstantTimeEquals

```csharp
public static bool ConstantTimeEquals(byte[] a, byte[] b, int len)
```

Performs a constant-time byte equality comparison over &lt;paramref name="len"/&gt; bytes of two arrays.

| Parameter | Description |
| --- | --- |
| `a` | First byte array. |
| `b` | Second byte array. |
| `len` | Number of bytes to compare. |

**Returns** True when every byte matches.

### EnsureTables

```csharp
public static void EnsureTables()
```

Initializes FIPS 180-4 SHA-256 and SHA-512 round constant tables once.

### HkdfExpandLabelSha256

```csharp
public static void HkdfExpandLabelSha256(
    byte[] secret,
    byte[] label,
    int labelLen,
    byte[] context,
    int contextLen,
    byte[] outBuf,
    int outLen
)
```

Computes RFC 8446 Section 7.1 HKDF-Expand-Label(Secret, Label, Context, Length) using SHA-256.

| Parameter | Description |
| --- | --- |
| `secret` | 32-byte TLS 1.3 secret. |
| `label` | ASCII label bytes without the "tls13 " prefix. |
| `labelLen` | Exact byte length of &lt;paramref name="label"/&gt;. |
| `context` | Transcript hash or empty context array. |
| `contextLen` | Byte length of &lt;paramref name="context"/&gt; (0 or 32). |
| `outBuf` | Destination output array. |
| `outLen` | Required output byte length (1..64). |

### HkdfExpandSha256

```csharp
public static void HkdfExpandSha256(
    byte[] prk,
    byte[] info,
    int infoLen,
    byte[] outBuf,
    int outLen
)
```

Computes RFC 5869 HKDF-Expand(prk, info, outLen) using HMAC-SHA256 for outputs up to 64 bytes.

| Parameter | Description |
| --- | --- |
| `prk` | 32-byte pseudorandom key. |
| `info` | Context info array. |
| `infoLen` | Byte length of &lt;paramref name="info"/&gt; (0..128). |
| `outBuf` | Destination output keying material array. |
| `outLen` | Required output byte length (1..64). |

### HkdfExtractSha256

```csharp
public static void HkdfExtractSha256(
    byte[] salt,
    int saltLen,
    byte[] ikm,
    int ikmLen,
    byte[] outPrk
)
```

Computes RFC 5869 HKDF-Extract(salt, ikm) using HMAC-SHA256.

| Parameter | Description |
| --- | --- |
| `salt` | Salt byte array (ignored when &lt;paramref name="saltLen"/&gt; == 0). |
| `saltLen` | Salt byte length (0 uses 32 zero bytes). |
| `ikm` | Input keying material array. |
| `ikmLen` | Input keying material byte length. |
| `outPrk` | 32-byte pseudorandom key output array. |

### HmacSha256

```csharp
public static void HmacSha256(
    byte[] key,
    int keyLen,
    byte[] data,
    int dataOff,
    int dataLen,
    byte[] outMac
)
```

Computes RFC 2104 HMAC-SHA256 over &lt;paramref name="data"/&gt; using &lt;paramref name="key"/&gt; into &lt;paramref name="outMac"/&gt; (32 bytes).

| Parameter | Description |
| --- | --- |
| `key` | Key byte array. |
| `keyLen` | Byte length of key. |
| `data` | Input data byte array. |
| `dataOff` | Starting offset inside &lt;paramref name="data"/&gt;. |
| `dataLen` | Byte length of input data. |
| `outMac` | 32-byte destination array. |

### Sha256Addr

```csharp
public static void Sha256Addr(ulong addr, uint len, byte[] outDigest)
```

Computes SHA-256 over &lt;paramref name="len"/&gt; bytes at mapped virtual address &lt;paramref name="addr"/&gt; into &lt;paramref name="outDigest"/&gt; (32 bytes).

| Parameter | Description |
| --- | --- |
| `addr` | Mapped readable virtual address. |
| `len` | Exact byte length to hash. |
| `outDigest` | 32-byte destination array. |

### Sha256Array

```csharp
public static void Sha256Array(byte[] msg, int off, int len, byte[] outDigest)
```

Computes SHA-256 over &lt;paramref name="len"/&gt; bytes in &lt;paramref name="msg"/&gt; into &lt;paramref name="outDigest"/&gt; (32 bytes).

| Parameter | Description |
| --- | --- |
| `msg` | Source byte array. |
| `off` | Starting offset inside &lt;paramref name="msg"/&gt;. |
| `len` | Byte length to hash. |
| `outDigest` | 32-byte destination array. |

### Sha256TwoParts

```csharp
public static void Sha256TwoParts(
    byte[] part1,
    int len1,
    byte[] part2,
    int len2,
    byte[] outDigest
)
```

Computes SHA-256 over two contiguous byte arrays &lt;paramref name="part1"/&gt; and &lt;paramref name="part2"/&gt; into &lt;paramref name="outDigest"/&gt; (32 bytes).

| Parameter | Description |
| --- | --- |
| `part1` | First source byte array. |
| `len1` | Byte length of &lt;paramref name="part1"/&gt;. |
| `part2` | Second source byte array. |
| `len2` | Byte length of &lt;paramref name="part2"/&gt;. |
| `outDigest` | 32-byte destination array. |

### Sha384Addr

```csharp
public static void Sha384Addr(ulong addr, uint len, byte[] outDigest)
```

Computes SHA-384 over &lt;paramref name="len"/&gt; bytes at mapped virtual address &lt;paramref name="addr"/&gt; into &lt;paramref name="outDigest"/&gt; (48 bytes).

| Parameter | Description |
| --- | --- |
| `addr` | Mapped readable virtual address. |
| `len` | Exact byte length to hash. |
| `outDigest` | 48-byte destination array. |

### Sha384Array

```csharp
public static void Sha384Array(byte[] msg, int off, int len, byte[] outDigest)
```

Computes SHA-384 over &lt;paramref name="len"/&gt; bytes in &lt;paramref name="msg"/&gt; into &lt;paramref name="outDigest"/&gt; (48 bytes).

| Parameter | Description |
| --- | --- |
| `msg` | Source byte array. |
| `off` | Starting offset inside &lt;paramref name="msg"/&gt;. |
| `len` | Byte length to hash. |
| `outDigest` | 48-byte destination array. |

### Sha384TwoParts

```csharp
public static void Sha384TwoParts(
    byte[] part1,
    int len1,
    byte[] part2,
    int len2,
    byte[] outDigest
)
```

Computes SHA-384 over two byte arrays &lt;paramref name="part1"/&gt; and &lt;paramref name="part2"/&gt; into &lt;paramref name="outDigest"/&gt; (48 bytes).

| Parameter | Description |
| --- | --- |
| `part1` | First source byte array. |
| `len1` | Byte length of &lt;paramref name="part1"/&gt;. |
| `part2` | Second source byte array. |
| `len2` | Byte length of &lt;paramref name="part2"/&gt;. |
| `outDigest` | 48-byte destination array. |

### Sha512Array

```csharp
public static void Sha512Array(byte[] msg, int off, int len, byte[] outDigest)
```

Computes SHA-512 over &lt;paramref name="len"/&gt; bytes in &lt;paramref name="msg"/&gt; into &lt;paramref name="outDigest"/&gt; (64 bytes).

| Parameter | Description |
| --- | --- |
| `msg` | Source byte array. |
| `off` | Starting offset inside &lt;paramref name="msg"/&gt;. |
| `len` | Byte length to hash. |
| `outDigest` | 64-byte destination array. |

### Sha512Prefix64AndAddr

```csharp
public static void Sha512Prefix64AndAddr(
    byte[] prefix64,
    ulong addr,
    uint len,
    byte[] outDigest
)
```

Computes SHA-512 over a 64-byte prefix (&lt;paramref name="prefix"/&gt;) followed by &lt;paramref name="len"/&gt; bytes at mapped virtual address &lt;paramref name="addr"/&gt; (used by Ed25519 verification).

| Parameter | Description |
| --- | --- |
| `prefix64` | 64-byte prefix array (R \|\| A). |
| `addr` | Mapped readable virtual address of the message bytes. |
| `len` | Exact byte length of the message at &lt;paramref name="addr"/&gt;. |
| `outDigest` | 64-byte destination array. |

### Sha512ThreeParts

```csharp
public static void Sha512ThreeParts(
    byte[] prefix64,
    byte[] part1,
    int len1,
    byte[] part2,
    int len2,
    byte[] outDigest
)
```

Computes SHA-512 over a 64-byte prefix (&lt;paramref name="prefix64"/&gt;), a second array (&lt;paramref name="part1"/&gt;), and a third array (&lt;paramref name="part2"/&gt;).

| Parameter | Description |
| --- | --- |
| `prefix64` | 64-byte prefix array (R \|\| A). |
| `part1` | First message array. |
| `len1` | Byte length of &lt;paramref name="part1"/&gt;. |
| `part2` | Second message array. |
| `len2` | Byte length of &lt;paramref name="part2"/&gt;. |
| `outDigest` | 64-byte destination array. |

### TranscriptInit

```csharp
public static void TranscriptInit()
```

Resets the incremental TLS SHA-256 transcript hasher to the FIPS 180-4 initial vector.

### TranscriptSnapshot

```csharp
public static void TranscriptSnapshot(byte[] outDigest)
```

Snapshots the current incremental SHA-256 transcript digest into &lt;paramref name="outDigest"/&gt; without mutating the running transcript state.

| Parameter | Description |
| --- | --- |
| `outDigest` | 32-byte destination array. |

### TranscriptUpdateAddr

```csharp
public static void TranscriptUpdateAddr(ulong addr, uint len)
```

Feeds &lt;paramref name="len"/&gt; bytes from mapped memory at &lt;paramref name="addr"/&gt; into the incremental SHA-256 transcript.

| Parameter | Description |
| --- | --- |
| `addr` | Mapped readable virtual address. |
| `len` | Byte length to absorb. |

### TranscriptUpdateArray

```csharp
public static void TranscriptUpdateArray(byte[] buf, int off, int len)
```

Feeds &lt;paramref name="len"/&gt; bytes from &lt;paramref name="buf"/&gt; into the incremental SHA-256 transcript.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Starting offset inside &lt;paramref name="buf"/&gt;. |
| `len` | Byte length to absorb. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_hkdfInfo` | `byte[]` | Reusable 160-byte HKDF-Expand-Label info staging buffer. |
| `_hkdfPrev` | `byte[]` | Reusable 32-byte previous block buffer for HKDF-Expand-SHA256. |
| `_hkdfStep` | `byte[]` | Reusable 192-byte HKDF-Expand T(i)\|\|info\|\|counter staging buffer. |
| `_hmacInnerHash` | `byte[]` | Reusable 32-byte HMAC inner digest buffer. |
| `_hmacIpad` | `byte[]` | Reusable 64-byte HMAC inner pad buffer. |
| `_hmacKeyBlock` | `byte[]` | Reusable 64-byte HMAC key block buffer. |
| `_hmacOpad` | `byte[]` | Reusable 64-byte HMAC outer pad buffer. |
| `_hmacStIn` | `uint[]` | Reusable 8-word inner SHA-256 state workspace for HMAC-SHA256. |
| `_hmacStOut` | `uint[]` | Reusable 8-word outer SHA-256 state workspace for HMAC-SHA256. |
| `_k256` | `uint[]` | FIPS 180-4 SHA-256 round constants K\[0..63\]. |
| `_k512` | `ulong[]` | FIPS 180-4 SHA-512/SHA-384 round constants K\[0..79\]. |
| `_padBlock` | `byte[]` | Reusable 128-byte final padding block buffer for SHA-256 and SHA-512. |
| `_sha256AddrSt` | `uint[]` | Reusable 8-word state workspace for address-backed SHA-256 digests. |
| `_sha256ArrSt` | `uint[]` | Reusable 8-word state workspace for array-backed SHA-256 digests. |
| `_sha512St` | `ulong[]` | Reusable 8-word 64-bit state workspace for SHA-384 and SHA-512 digests. |
| `_snapSt` | `uint[]` | Reusable 8-word state workspace for SHA-256 transcript snapshots. |
| `_tablesReady` | `bool` | True once round constant tables have been populated. |
| `_trBuf` | `byte[]` | Buffered tail bytes for incremental SHA-256 transcript hashing. |
| `_trBufLen` | `uint` | Count of buffered bytes in &lt;see cref="_trBuf"/&gt;. |
| `_trState` | `uint[]` | Reusable 8-word streaming SHA-256 state for incremental TLS transcript hashing. |
| `_trTotalBytes` | `ulong` | Cumulative byte count hashed into the incremental SHA-256 transcript. |
| `_w256` | `uint[]` | Reusable 64-word message schedule buffer for SHA-256 block compression. |
| `_w512` | `ulong[]` | Reusable 80-word message schedule buffer for SHA-512 block compression. |
| `_zeroSalt` | `byte[]` | Reusable 32-byte HKDF zero-salt buffer. |

[CompressSha256Array](#compresssha256array) / [CompressSha512Array](#compresssha512array) / [FinalizeSha384State](#finalizesha384state) / [FinalizeSha512State](#finalizesha512state) / [HashSha512Core](#hashsha512core) / [InitSha256State](#initsha256state) / [InitSha384State](#initsha384state) / [InitSha512State](#initsha512state) / [Rotr32](#rotr32) / [Rotr64](#rotr64) / [WriteBe64Array](#writebe64array) / [WriteDigest256Array](#writedigest256array)

### CompressSha256Array

```csharp
private static void CompressSha256Array(uint[] st, byte[] block, int off)
```

Compresses one 64-byte block into SHA-256 state &lt;paramref name="st"/&gt;.

| Parameter | Description |
| --- | --- |
| `st` | 8-word SHA-256 state array. |
| `block` | Source byte array. |
| `off` | Starting offset of the 64-byte block. |

### CompressSha512Array

```csharp
private static void CompressSha512Array(ulong[] st, byte[] block, int off)
```

Compresses one 128-byte block into SHA-512/SHA-384 state &lt;paramref name="st"/&gt;.

| Parameter | Description |
| --- | --- |
| `st` | 8-word 64-bit hash state. |
| `block` | Source byte array. |
| `off` | Starting offset of the 128-byte block. |

### FinalizeSha384State

```csharp
private static void FinalizeSha384State(
    ulong[] st,
    int bufLen,
    ulong totalBytes,
    byte[] outDigest
)
```

Finalizes a streaming SHA-384 state into a 48-byte big-endian digest.

| Parameter | Description |
| --- | --- |
| `st` | 8-word SHA-384 state array. |
| `bufLen` | Number of buffered bytes in &lt;see cref="_padBlock"/&gt;. |
| `totalBytes` | Cumulative input message length in bytes. |
| `outDigest` | 48-byte destination array. |

### FinalizeSha512State

```csharp
private static void FinalizeSha512State(
    ulong[] st,
    int bufLen,
    ulong totalBytes,
    byte[] outDigest
)
```

Pads and finalizes a streaming SHA-512 block buffered in &lt;see cref="_padBlock"/&gt; and writes the 64-byte digest.

| Parameter | Description |
| --- | --- |
| `st` | 8-word SHA-512 state. |
| `bufLen` | Number of valid tail bytes in &lt;see cref="_padBlock"/&gt; (0..127). |
| `totalBytes` | Total message byte length absorbed. |
| `outDigest` | 64-byte destination array. |

### HashSha512Core

```csharp
private static void HashSha512Core(ulong[] st, byte[] msg, int off, int len)
```

Absorbs and pads a byte slice into a SHA-512/SHA-384 state array.

| Parameter | Description |
| --- | --- |
| `st` | 8-word 64-bit hash state. |
| `msg` | Source byte array. |
| `off` | Starting offset inside &lt;paramref name="msg"/&gt;. |
| `len` | Byte length to hash. |

### InitSha256State

```csharp
private static void InitSha256State(uint[] st)
```

Initializes an 8-word SHA-256 state array to the FIPS 180-4 IV.

| Parameter | Description |
| --- | --- |
| `st` | 8-word state array. |

### InitSha384State

```csharp
private static void InitSha384State(ulong[] st)
```

Initializes a 64-bit state array with the FIPS 180-4 SHA-384 initial vector.

| Parameter | Description |
| --- | --- |
| `st` | 8-word SHA-384 state array. |

### InitSha512State

```csharp
private static void InitSha512State(ulong[] st)
```

Initializes an 8-word SHA-512 state array to the FIPS 180-4 IV.

| Parameter | Description |
| --- | --- |
| `st` | 8-word state array. |

### Rotr32

```csharp
private static uint Rotr32(uint v, int bits)
```

Rotates a 32-bit unsigned integer right by &lt;paramref name="bits"/&gt; bits.

| Parameter | Description |
| --- | --- |
| `v` | Input 32-bit value. |
| `bits` | Rotation amount (1..31). |

**Returns** Rotated 32-bit value.

### Rotr64

```csharp
private static ulong Rotr64(ulong v, int bits)
```

Rotates a 64-bit unsigned integer right by &lt;paramref name="bits"/&gt; bits.

| Parameter | Description |
| --- | --- |
| `v` | Input 64-bit value. |
| `bits` | Rotation amount (1..63). |

**Returns** Rotated 64-bit value.

### WriteBe64Array

```csharp
private static void WriteBe64Array(byte[] dst, int off, ulong val)
```

Writes a 64-bit big-endian integer into &lt;paramref name="dst"/&gt; at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `off` | Byte offset inside &lt;paramref name="dst"/&gt;. |
| `val` | 64-bit integer value. |

### WriteDigest256Array

```csharp
private static void WriteDigest256Array(uint[] st, byte[] dst)
```

Serializes an 8-word SHA-256 state in big-endian order into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `st` | 8-word SHA-256 state. |
| `dst` | 32-byte output array. |
