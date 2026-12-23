[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.X509WebPkiVerifier`

**Declared access** `public`

Pure-G# WebPKI X.509v3 certificate chain parser, `/system/keys/` Root CA trust store, and Ed25519 / ECDSA P-256 / ECDSA P-384 / RSA-2048..4096 verifier.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `KeyTypeEcdsaP256` | `uint` | Public key type code for NIST ECDSA P-256 (65-byte uncompressed SEC1 point). |
| `KeyTypeEcdsaP384` | `uint` | Public key type code for NIST ECDSA P-384 (97-byte uncompressed SEC1 point). |
| `KeyTypeEd25519` | `uint` | Public key type code for Ed25519 (32-byte key). |
| `KeyTypeRsa` | `uint` | Public key type code for RSA-2048..4096 (big-endian modulus + public exponent). |
| `LeafKeyBytes` | `byte[]` | Verified leaf certificate public key bytes (32B Ed25519, 65B P-256, 97B P-384, or 256..512B RSA modulus). |
| `LeafKeyLen` | `int` | Valid byte length of &lt;see cref="LeafKeyBytes"/&gt;. |
| `LeafKeyType` | `uint` | Verified leaf certificate public key type (`KeyType*`). |
| `LeafRsaExp` | `uint` | Verified leaf RSA public exponent when &lt;see cref="LeafKeyType"/&gt; == `KeyTypeRsa`. |
| `MaxRootCas` | `int` | Maximum number of Root CA trust anchors cached in the WebPKI trust store. |
| `RootCaCount` | `int` | Number of loaded Root CA trust anchors currently in the WebPKI trust store. |

[AddRootCaAnchor](#addrootcaanchor) / [AddRootCaDer](#addrootcader) / [LoadCaBundleFromMem](#loadcabundlefrommem) / [ResetTrustStore](#resettruststore) / [VerifyLeafTlsCertificateVerify](#verifyleaftlscertificateverify) / [VerifyTlsCertificateList](#verifytlscertificatelist)

### AddRootCaAnchor

```csharp
public static bool AddRootCaAnchor(
    uint keyType,
    uint rsaExp,
    byte[] subjHash32,
    byte[] keyBytes,
    int keyLen
)
```

Registers a pre-parsed Root CA trust anchor into the WebPKI trust store, deduplicating identical anchors idempotently.

| Parameter | Description |
| --- | --- |
| `keyType` | Public key type code (`KeyType*`). |
| `rsaExp` | RSA public exponent (0 for non-RSA keys). |
| `subjHash32` | 32-byte SHA-256 digest of the Root CA Subject DN DER bytes. |
| `keyBytes` | Public key byte buffer. |
| `keyLen` | Valid public key byte length (1..512). |

**Returns** True when the anchor was registered or already present in the trust store.

### AddRootCaDer

```csharp
public static bool AddRootCaDer(ulong certAddr, uint certLen)
```

Extracts the Subject DN hash and public key from one DER X.509v3 Root CA certificate and registers it in the WebPKI trust store.

| Parameter | Description |
| --- | --- |
| `certAddr` | Mapped readable virtual address of one DER X.509v3 Root CA certificate. |
| `certLen` | Exact byte length of the DER certificate. |

**Returns** True when the Root CA certificate was parsed and added (or already present).

### LoadCaBundleFromMem

```csharp
public static int LoadCaBundleFromMem(
    ulong bundleAddr,
    uint bundleLen,
    bool replaceExisting
)
```

Parses one or more concatenated DER X.509v3 Root CA certificates from mapped memory at &lt;paramref name="bundleAddr"/&gt; and adds each valid CA public key to the trust store.

| Parameter | Description |
| --- | --- |
| `bundleAddr` | Mapped readable virtual base address of concatenated DER Root CA certificates. |
| `bundleLen` | Total byte length of the DER bundle. |
| `replaceExisting` | True to clear previously loaded Root CAs before loading. |

**Returns** Number of valid Root CA certificates added (or negative `RpcErrInvalid` on parse failure).

### ResetTrustStore

```csharp
public static void ResetTrustStore()
```

Clears all dynamically loaded Root CA trust anchors from the WebPKI trust store.

### VerifyLeafTlsCertificateVerify

```csharp
public static bool VerifyLeafTlsCertificateVerify(
    ushort scheme,
    byte[] prefix98,
    byte[] thCert,
    ulong sigAddr,
    uint sigLen
)
```

Verifies a TLS 1.3 `CertificateVerify` signature using the verified leaf certificate public key extracted by &lt;see cref="VerifyTlsCertificateList"/&gt;.

| Parameter | Description |
| --- | --- |
| `scheme` | TLS 1.3 SignatureScheme code (`0x0807`, `0x0403`, `0x0503`, `0x0804`, or `0x0805`). |
| `prefix98` | 98-byte RFC 8446 Section 4.4.3 server CertificateVerify context prefix. |
| `thCert` | 32-byte SHA-256 transcript hash through Certificate. |
| `sigAddr` | Mapped readable virtual address of the signature bytes. |
| `sigLen` | Exact byte length of the signature bytes. |

**Returns** True when &lt;paramref name="scheme"/&gt; matches the leaf key type and the signature is cryptographically valid.

### VerifyTlsCertificateList

```csharp
public static int VerifyTlsCertificateList(
    ulong bodyAddr,
    uint bodyLen,
    byte[] pinnedEd25519Pub,
    bool forcePinnedOnly,
    ulong hostAddr,
    uint hostLen
)
```

Verifies a TLS 1.3 Certificate message chain (up to 4 certificates) against the WebPKI Root CA trust store or pinned Ed25519 anchor and validates leaf SAN dNSName.

| Parameter | Description |
| --- | --- |
| `bodyAddr` | Virtual address of the TLS 1.3 Certificate message body (after 4-byte handshake header). |
| `bodyLen` | Byte length of the Certificate message body. |
| `pinnedEd25519Pub` | 32-byte fallback or pinned Ed25519 Root CA public key. |
| `forcePinnedOnly` | True when the caller explicitly pinned &lt;paramref name="pinnedEd25519Pub"/&gt; via `NetFlagPinnedRootKey`. |
| `hostAddr` | Expected SNI hostname virtual address. |
| `hostLen` | Expected SNI hostname byte length. |

**Returns** RpcOk when the full chain, validity windows, BasicConstraints, and leaf SAN verified, or an explicit `RpcErrTls*` error.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxChainDepth` | `int` | Maximum certificate chain depth verified in one TLS Certificate message. |
| `RootKeyStride` | `int` | Maximum key byte length stored per trust anchor (512 bytes for RSA-4096). |
| `SigAlgEcdsaSha256` | `uint` | Signature algorithm code for ECDSA with SHA-256. |
| `SigAlgEcdsaSha384` | `uint` | Signature algorithm code for ECDSA with SHA-384. |
| `SigAlgEd25519` | `uint` | Signature algorithm code for Ed25519. |
| `SigAlgRsaPkcs1Sha256` | `uint` | Signature algorithm code for RSASSA-PKCS1-v1_5 with SHA-256. |
| `SigAlgRsaPkcs1Sha384` | `uint` | Signature algorithm code for RSASSA-PKCS1-v1_5 with SHA-384. |
| `SigAlgRsaPssSha256` | `uint` | Signature algorithm code for RSASSA-PSS with SHA-256. |
| `SigAlgRsaPssSha384` | `uint` | Signature algorithm code for RSASSA-PSS with SHA-384. |
| `_cIsCa` | `uint[]` | Per-chain-cert BasicConstraints cA flags (1 if cA=true). |
| `_cIssHash` | `byte[]` | Per-chain-cert Issuer DN SHA-256 hashes (4 \* 32 = 128 bytes). |
| `_cKeyLen` | `int[]` | Per-chain-cert public key byte lengths. |
| `_cKeyPool` | `byte[]` | Per-chain-cert public key pool (4 \* 512 = 2,048 bytes). |
| `_cKeyType` | `uint[]` | Per-chain-cert public key types. |
| `_cRsaExp` | `uint[]` | Per-chain-cert RSA exponents. |
| `_cSigAlg` | `uint[]` | Per-chain-cert signature algorithm codes. |
| `_cSigLen` | `uint[]` | Per-chain-cert signature value byte lengths. |
| `_cSigOff` | `uint[]` | Per-chain-cert signature value byte offsets (skipping BIT STRING unused-bits byte). |
| `_cSubjHash` | `byte[]` | Per-chain-cert Subject DN SHA-256 hashes (4 \* 32 = 128 bytes). |
| `_cTbsLen` | `uint[]` | Per-chain-cert TBS byte lengths. |
| `_cTbsOff` | `uint[]` | Per-chain-cert TBS start offsets. |
| `_chainAddrs` | `ulong[]` | Per-chain-cert virtual base addresses. |
| `_chainLens` | `uint[]` | Per-chain-cert DER byte lengths. |
| `_issuerKey` | `byte[]` | Reusable 512-byte issuer public key staging buffer. |
| `_rootKeyLens` | `int[]` | Per-root-CA key byte lengths. |
| `_rootKeyPool` | `byte[]` | Flattened root CA public key byte pool (48 \* 512 = 24,576 bytes). |
| `_rootKeyTypes` | `uint[]` | Per-root-CA key type codes. |
| `_rootRsaExps` | `uint[]` | Per-root-CA RSA exponents. |
| `_rootSubjHashes` | `byte[]` | Per-root-CA Subject DN SHA-256 hashes (48 \* 32 = 1,536 bytes). |
| `_sigBuf` | `byte[]` | Reusable 512-byte certificate signature value buffer. |
| `_tbsHash` | `byte[]` | Reusable 48-byte SHA-256 / SHA-384 TBS digest buffer. |

[Copy32](#copy32) / [CopyAddrToArr](#copyaddrtoarr) / [ExtractSpki](#extractspki) / [MatchSanGeneralNames](#matchsangeneralnames) / [MatchesOid3](#matchesoid3) / [MatchesOid5](#matchesoid5) / [MatchesOid7](#matchesoid7) / [MatchesOid8](#matchesoid8) / [MatchesOid9](#matchesoid9) / [ParseAsn1Time](#parseasn1time) / [ParseExtensions](#parseextensions) / [ParseSigAlgId](#parsesigalgid) / [ParseSingleCert](#parsesinglecert) / [ParseValidityWindow](#parsevaliditywindow) / [ReadBe24Addr](#readbe24addr) / [ReadDerElement](#readderelement) / [ReadTwoDigits](#readtwodigits) / [VerifyCertSigWithKey](#verifycertsigwithkey) / [VerifyCertSignedByAnyRoot](#verifycertsignedbyanyroot)

### Copy32

```csharp
private static void Copy32(byte[] dst, int dstOff, byte[] src)
```

Copies 32 bytes from &lt;paramref name="src"/&gt; into &lt;paramref name="dst"/&gt; at &lt;paramref name="dstOff"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `dstOff` | Starting offset. |
| `src` | Source 32-byte array. |

### CopyAddrToArr

```csharp
private static void CopyAddrToArr(ulong srcAddr, byte[] dst, int dstOff, int len)
```

Copies &lt;paramref name="len"/&gt; bytes from mapped memory into a byte array.

| Parameter | Description |
| --- | --- |
| `srcAddr` | Mapped readable virtual address. |
| `dst` | Destination byte array. |
| `dstOff` | Starting offset. |
| `len` | Byte count. |

### ExtractSpki

```csharp
private static bool ExtractSpki(
    ulong baseAddr,
    uint off,
    uint len,
    out uint outKeyType,
    byte[] dst,
    int dstOff,
    out int outKeyLen,
    out uint outRsaExp
)
```

Parses an X.509v3 `SubjectPublicKeyInfo` SEQUENCE for Ed25519, ECDSA P-256, ECDSA P-384, or RSA-2048..4096.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Body offset of SPKI SEQUENCE. |
| `len` | Body byte length of SPKI SEQUENCE. |
| `outKeyType` | Receives `KeyType*`. |
| `dst` | Destination public key byte buffer. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |
| `outKeyLen` | Receives public key byte length. |
| `outRsaExp` | Receives RSA public exponent (0 for non-RSA). |

**Returns** True when a supported WebPKI public key was extracted.

### MatchSanGeneralNames

```csharp
private static bool MatchSanGeneralNames(
    ulong baseAddr,
    uint off,
    uint end,
    ulong hostAddr,
    uint hostLen
)
```

Parses a subjectAltName GeneralNames SEQUENCE and checks each dNSName (tag 0x82) against &lt;paramref name="hostAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Offset of GeneralNames SEQUENCE. |
| `end` | End offset of OCTET STRING value. |
| `hostAddr` | Expected hostname virtual address. |
| `hostLen` | Expected hostname byte length. |

**Returns** True when a dNSName matches &lt;paramref name="hostAddr"/&gt;.

### MatchesOid3

```csharp
private static bool MatchesOid3(
    ulong baseAddr,
    uint off,
    uint len,
    byte b0,
    byte b1,
    byte b2
)
```

Matches a 3-byte DER OID value.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Base virtual address. |
| `off` | OID value offset. |
| `len` | OID value length. |
| `b0` | Byte 0. |
| `b1` | Byte 1. |
| `b2` | Byte 2. |

**Returns** True on exact match.

### MatchesOid5

```csharp
private static bool MatchesOid5(
    ulong baseAddr,
    uint off,
    uint len,
    byte b0,
    byte b1,
    byte b2,
    byte b3,
    byte b4
)
```

Matches a 5-byte DER OID value.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Base virtual address. |
| `off` | OID value offset. |
| `len` | OID value length. |
| `b0` | Byte 0. |
| `b1` | Byte 1. |
| `b2` | Byte 2. |
| `b3` | Byte 3. |
| `b4` | Byte 4. |

**Returns** True on exact match.

### MatchesOid7

```csharp
private static bool MatchesOid7(
    ulong baseAddr,
    uint off,
    uint len,
    byte b0,
    byte b1,
    byte b2,
    byte b3,
    byte b4,
    byte b5,
    byte b6
)
```

Matches a 7-byte DER OID value.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Base virtual address. |
| `off` | OID value offset. |
| `len` | OID value length. |
| `b0` | Byte 0. |
| `b1` | Byte 1. |
| `b2` | Byte 2. |
| `b3` | Byte 3. |
| `b4` | Byte 4. |
| `b5` | Byte 5. |
| `b6` | Byte 6. |

**Returns** True on exact match.

### MatchesOid8

```csharp
private static bool MatchesOid8(
    ulong baseAddr,
    uint off,
    uint len,
    byte b0,
    byte b1,
    byte b2,
    byte b3,
    byte b4,
    byte b5,
    byte b6,
    byte b7
)
```

Matches an 8-byte DER OID value.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Base virtual address. |
| `off` | OID value offset. |
| `len` | OID value length. |
| `b0` | Byte 0. |
| `b1` | Byte 1. |
| `b2` | Byte 2. |
| `b3` | Byte 3. |
| `b4` | Byte 4. |
| `b5` | Byte 5. |
| `b6` | Byte 6. |
| `b7` | Byte 7. |

**Returns** True on exact match.

### MatchesOid9

```csharp
private static bool MatchesOid9(
    ulong baseAddr,
    uint off,
    uint len,
    byte b0,
    byte b1,
    byte b2,
    byte b3,
    byte b4,
    byte b5,
    byte b6,
    byte b7,
    byte b8
)
```

Matches a 9-byte DER OID value.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Base virtual address. |
| `off` | OID value offset. |
| `len` | OID value length. |
| `b0` | Byte 0. |
| `b1` | Byte 1. |
| `b2` | Byte 2. |
| `b3` | Byte 3. |
| `b4` | Byte 4. |
| `b5` | Byte 5. |
| `b6` | Byte 6. |
| `b7` | Byte 7. |
| `b8` | Byte 8. |

**Returns** True on exact match.

### ParseAsn1Time

```csharp
private static bool ParseAsn1Time(
    ulong baseAddr,
    uint limit,
    ref uint pos,
    out ulong outUnixSec
)
```

Parses one ASN.1 UTCTime (0x17) or GeneralizedTime (0x18) into Unix UTC seconds.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `limit` | End offset inside &lt;paramref name="baseAddr"/&gt;. |
| `pos` | Cursor advanced past the element. |
| `outUnixSec` | Receives parsed Unix UTC seconds. |

**Returns** True on valid ASN.1 time element.

### ParseExtensions

```csharp
private static void ParseExtensions(
    ulong baseAddr,
    uint off,
    uint end,
    ulong hostAddr,
    uint hostLen,
    bool checkSan,
    out uint outIsCa,
    out bool outSanMatched
)
```

Walks X.509v3 extensions inside `[3] EXPLICIT`, reading BasicConstraints (`2.5.29.19`) and optionally matching subjectAltName (`2.5.29.17`).

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Body offset inside `[3] EXPLICIT`. |
| `end` | End offset of `[3] EXPLICIT`. |
| `hostAddr` | Expected hostname virtual address. |
| `hostLen` | Expected hostname byte length. |
| `checkSan` | True to evaluate SAN dNSName matching. |
| `outIsCa` | Receives 1 if BasicConstraints `cA == true`, else 0. |
| `outSanMatched` | Receives true when SAN matched &lt;paramref name="hostAddr"/&gt;. |

### ParseSigAlgId

```csharp
private static uint ParseSigAlgId(ulong baseAddr, uint off, uint len)
```

Identifies an X.509v3 signature AlgorithmIdentifier (Ed25519, ECDSA-SHA256/384, RSASSA-PSS SHA256/384, or RSA-PKCS1-SHA256/384).

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Body offset of AlgorithmIdentifier SEQUENCE. |
| `len` | Body byte length. |

**Returns** Recognized `SigAlg*` constant, or 0 if unsupported.

### ParseSingleCert

```csharp
private static int ParseSingleCert(
    ulong certAddr,
    uint certLen,
    ulong hostAddr,
    uint hostLen,
    bool checkSan,
    out uint outTbsOff,
    out uint outTbsLen,
    out uint outSigAlg,
    out uint outSigOff,
    out uint outSigLen,
    out uint outKeyType,
    byte[] outKeyBuf,
    int outKeyOff,
    out int outKeyLen,
    out uint outRsaExp,
    out uint outIsCa,
    byte[] outIssHashBuf,
    int outIssOff,
    byte[] outSubjHashBuf,
    int outSubjOff,
    out bool outSanMatched
)
```

Parses one DER X.509v3 certificate, validating its UTC validity window and extracting TBS bounds, signature algorithm, public key, DN hashes, BasicConstraints, and optional SAN match.

| Parameter | Description |
| --- | --- |
| `certAddr` | Mapped readable virtual address of the DER certificate. |
| `certLen` | Exact DER byte length. |
| `hostAddr` | Expected SNI hostname virtual address (when &lt;paramref name="checkSan"/&gt; is true). |
| `hostLen` | Expected SNI hostname byte length. |
| `checkSan` | True for the leaf certificate to evaluate SAN dNSName matching. |
| `outTbsOff` | Receives TBS start offset. |
| `outTbsLen` | Receives TBS total DER byte length. |
| `outSigAlg` | Receives parsed `SigAlg*` code. |
| `outSigOff` | Receives signature value byte offset. |
| `outSigLen` | Receives signature value byte length. |
| `outKeyType` | Receives parsed `KeyType*` code. |
| `outKeyBuf` | Destination buffer receiving extracted public key bytes. |
| `outKeyOff` | Starting offset in &lt;paramref name="outKeyBuf"/&gt;. |
| `outKeyLen` | Receives extracted public key byte length. |
| `outRsaExp` | Receives extracted RSA public exponent. |
| `outIsCa` | Receives 1 if BasicConstraints marks `cA == true`, else 0. |
| `outIssHashBuf` | Destination buffer for 32-byte SHA-256 of Issuer DN. |
| `outIssOff` | Starting offset in &lt;paramref name="outIssHashBuf"/&gt;. |
| `outSubjHashBuf` | Destination buffer for 32-byte SHA-256 of Subject DN. |
| `outSubjOff` | Starting offset in &lt;paramref name="outSubjHashBuf"/&gt;. |
| `outSanMatched` | Receives true when &lt;paramref name="checkSan"/&gt; is true and SAN dNSName matched. |

**Returns** RpcOk, RpcErrTlsCertExpired, or RpcErrTlsUntrustedCert.

### ParseValidityWindow

```csharp
private static bool ParseValidityWindow(
    ulong baseAddr,
    uint off,
    uint len,
    out ulong outNotBefore,
    out ulong outNotAfter
)
```

Parses X.509 Validity SEQUENCE `{ notBefore Time, notAfter Time }` into Unix UTC seconds.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Body offset of the Validity SEQUENCE. |
| `len` | Body byte length of the Validity SEQUENCE. |
| `outNotBefore` | Receives notBefore Unix UTC timestamp. |
| `outNotAfter` | Receives notAfter Unix UTC timestamp. |

**Returns** True when both timestamps are valid and `notBefore <= notAfter`.

### ReadBe24Addr

```csharp
private static uint ReadBe24Addr(ulong addr)
```

Reads an unsigned 24-bit big-endian integer from mapped virtual memory.

| Parameter | Description |
| --- | --- |
| `addr` | Mapped readable address. |

**Returns** Decoded 24-bit integer.

### ReadDerElement

```csharp
private static bool ReadDerElement(
    ulong baseAddr,
    uint limit,
    ref uint pos,
    byte expectedTag,
    out uint outValOff,
    out uint outValLen
)
```

Parses one DER TLV element expecting &lt;paramref name="expectedTag"/&gt;, advancing &lt;paramref name="pos"/&gt; past the value bytes.

| Parameter | Description |
| --- | --- |
| `baseAddr` | DER buffer base address. |
| `limit` | End boundary offset. |
| `pos` | Cursor advanced past the element. |
| `expectedTag` | Expected ASN.1 tag byte. |
| `outValOff` | Receives value start offset. |
| `outValLen` | Receives value byte length. |

**Returns** True when a well-formed DER TLV matched &lt;paramref name="expectedTag"/&gt;.

### ReadTwoDigits

```csharp
private static bool ReadTwoDigits(ulong addr, out uint outVal)
```

Reads two ASCII decimal digits from &lt;paramref name="addr"/&gt; into &lt;paramref name="outVal"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Readable virtual address. |
| `outVal` | Receives decimal 0..99. |

**Returns** True when both bytes are ASCII digits.

### VerifyCertSigWithKey

```csharp
private static bool VerifyCertSigWithKey(
    ulong certAddr,
    uint tbsOff,
    uint tbsLen,
    uint sigAlg,
    uint sigOff,
    uint sigLen,
    uint issuerKeyType,
    byte[] keyBuf,
    int keyOff,
    int keyLen,
    uint rsaExp
)
```

Verifies one certificate's signature over its TBS bytes using the specified issuer public key.

| Parameter | Description |
| --- | --- |
| `certAddr` | Mapped readable virtual base address of the signed certificate. |
| `tbsOff` | Byte offset of TBS SEQUENCE inside &lt;paramref name="certAddr"/&gt;. |
| `tbsLen` | Total DER byte length of TBS SEQUENCE. |
| `sigAlg` | Parsed certificate signature algorithm code (`SigAlg*`). |
| `sigOff` | Byte offset of signature bytes inside &lt;paramref name="certAddr"/&gt;. |
| `sigLen` | Exact byte length of signature bytes. |
| `issuerKeyType` | Issuer key type (`KeyType*`). |
| `keyBuf` | Array containing issuer public key bytes. |
| `keyOff` | Starting offset of issuer public key in &lt;paramref name="keyBuf"/&gt;. |
| `keyLen` | Exact byte length of issuer public key. |
| `rsaExp` | Issuer RSA public exponent when &lt;paramref name="issuerKeyType"/&gt; == `KeyTypeRsa`. |

**Returns** True when the issuer key verified the certificate TBS signature.

### VerifyCertSignedByAnyRoot

```csharp
private static bool VerifyCertSignedByAnyRoot(int certIdx)
```

Checks whether parsed chain certificate &lt;paramref name="certIdx"/&gt; is directly signed by any trusted Root CA in the WebPKI trust store.

| Parameter | Description |
| --- | --- |
| `certIdx` | Zero-based index into the parsed server certificate chain arrays. |

**Returns** True when a matching trusted Root CA verified the certificate signature.
