[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.X509Ed25519Verifier`

**Declared access** `public`

Pure-G# ASN.1 DER X.509v3 certificate parser and Ed25519 trust-anchor and SAN dNSName verifier.

## Public members

### MatchDnsPattern

```csharp
public static bool MatchDnsPattern(
    ulong patAddr,
    uint patLen,
    ulong hostAddr,
    uint hostLen
)
```

Performs RFC 6125 case-insensitive exact or single-label left-most wildcard DNS matching.

| Parameter | Description |
| --- | --- |
| `patAddr` | Certificate SAN dNSName virtual address. |
| `patLen` | Certificate SAN dNSName byte length. |
| `hostAddr` | Expected hostname virtual address. |
| `hostLen` | Expected hostname byte length. |

**Returns** True when &lt;paramref name="hostAddr"/&gt; matches &lt;paramref name="patAddr"/&gt;.

### VerifyLeafCert

```csharp
public static int VerifyLeafCert(
    ulong certAddr,
    uint certLen,
    byte[] rootCaPub,
    ulong hostAddr,
    uint hostLen,
    byte[] outLeafPub
)
```

Verifies a DER-encoded X.509v3 leaf certificate against &lt;paramref name="rootCaPub"/&gt; and &lt;paramref name="hostAddr"/&gt;, extracting the leaf Ed25519 public key.

| Parameter | Description |
| --- | --- |
| `certAddr` | Mapped readable virtual address of the DER leaf certificate. |
| `certLen` | Exact byte length of the DER leaf certificate. |
| `rootCaPub` | 32-byte trusted Ed25519 Root CA public key. |
| `hostAddr` | Mapped readable virtual address of the expected UTF-8 hostname (SNI). |
| `hostLen` | Exact byte length of the expected hostname. |
| `outLeafPub` | 32-byte destination array receiving the verified leaf Ed25519 public key. |

**Returns** RpcOk on valid chain and SAN match, RpcErrTlsUntrustedCert on signature/format failure, or RpcErrTlsHostnameMismatch on SAN mismatch.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_sigBytes` | `byte[]` | Reusable 64-byte X.509 certificate Ed25519 signature buffer. |

[CheckExtensionsForSan](#checkextensionsforsan) / [ExtractEd25519Spki](#extracted25519spki) / [IsEd25519AlgId](#ised25519algid) / [MatchSanGeneralNames](#matchsangeneralnames) / [ParseAsn1Time](#parseasn1time) / [ParseValidityWindow](#parsevaliditywindow) / [ReadDerElement](#readderelement) / [ReadTwoDigits](#readtwodigits) / [ToLowerAscii](#tolowerascii)

### CheckExtensionsForSan

```csharp
private static bool CheckExtensionsForSan(
    ulong baseAddr,
    uint off,
    uint end,
    ulong hostAddr,
    uint hostLen
)
```

Walks an X.509v3 \[3\] EXPLICIT extensions container to locate OID 2.5.29.17 (subjectAltName) and match any dNSName entry against &lt;paramref name="hostAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Body offset inside \[3\] EXPLICIT. |
| `end` | End offset of \[3\] EXPLICIT. |
| `hostAddr` | Expected hostname virtual address. |
| `hostLen` | Expected hostname byte length. |

**Returns** True when at least one SAN dNSName matched &lt;paramref name="hostAddr"/&gt;.

### ExtractEd25519Spki

```csharp
private static bool ExtractEd25519Spki(
    ulong baseAddr,
    uint off,
    uint len,
    byte[] outPub
)
```

Parses SubjectPublicKeyInfo and extracts a 32-byte Ed25519 public key into &lt;paramref name="outPub"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Body offset of SubjectPublicKeyInfo SEQUENCE. |
| `len` | Body byte length of SubjectPublicKeyInfo SEQUENCE. |
| `outPub` | 32-byte destination array. |

**Returns** True when the SPKI contains an Ed25519 OID and a 32-byte BIT STRING public key.

### IsEd25519AlgId

```csharp
private static bool IsEd25519AlgId(ulong baseAddr, uint off, uint len)
```

Checks whether an AlgorithmIdentifier body contains OID 1.3.101.112 (Ed25519: 06 03 2B 65 70).

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Body offset of AlgorithmIdentifier SEQUENCE. |
| `len` | Body byte length. |

**Returns** True when the OID is Ed25519.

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

### ParseAsn1Time

```csharp
private static bool ParseAsn1Time(
    ulong baseAddr,
    uint limit,
    ref uint pos,
    out ulong outUnixSec
)
```

Parses one ASN.1 UTCTime (tag 0x17, YYMMDDHHMMSSZ) or GeneralizedTime (tag 0x18, YYYYMMDDHHMMSSZ) element into Unix UTC seconds.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `limit` | End offset inside &lt;paramref name="baseAddr"/&gt;. |
| `pos` | In/out cursor offset advanced past the element. |
| `outUnixSec` | Receives parsed Unix UTC seconds. |

**Returns** True when the time element was valid.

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

Parses X.509 Validity SEQUENCE { notBefore Time, notAfter Time } into Unix UTC seconds.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Certificate DER base address. |
| `off` | Body offset of the Validity SEQUENCE. |
| `len` | Body byte length of the Validity SEQUENCE. |
| `outNotBefore` | Receives the notBefore Unix UTC timestamp. |
| `outNotAfter` | Receives the notAfter Unix UTC timestamp. |

**Returns** True when both timestamps are valid UTCTime or GeneralizedTime values and notBefore &lt;= notAfter.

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
| `limit` | End boundary offset inside &lt;paramref name="baseAddr"/&gt;. |
| `pos` | In/out offset cursor. |
| `expectedTag` | Expected ASN.1 tag byte. |
| `outValOff` | Receives value start offset inside &lt;paramref name="baseAddr"/&gt;. |
| `outValLen` | Receives value byte length. |

**Returns** True when a well-formed DER TLV matched &lt;paramref name="expectedTag"/&gt; within bounds.

### ReadTwoDigits

```csharp
private static bool ReadTwoDigits(ulong addr, out uint outVal)
```

Reads two ASCII decimal digits from &lt;paramref name="addr"/&gt; into &lt;paramref name="outVal"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Readable virtual address of two ASCII bytes. |
| `outVal` | Receives decimal value 0..99. |

**Returns** True when both bytes are ASCII digits '0'..'9'.

### ToLowerAscii

```csharp
private static byte ToLowerAscii(byte ch)
```

Converts an ASCII uppercase letter to lowercase.

| Parameter | Description |
| --- | --- |
| `ch` | Input byte. |

**Returns** Lowercased byte.
