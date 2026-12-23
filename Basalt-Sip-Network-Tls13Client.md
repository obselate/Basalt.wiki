[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.Tls13Client`

**Declared access** `public`

Pure-G# RFC 8446 TLS 1.3 client supporting X25519 key exchange, WebPKI X.509v3 certificate chain verification (Ed25519, ECDSA P-256, ECDSA P-384, RSA-PSS), TLS_CHACHA20_POLY1305_SHA256 (0x1303), and TLS_AES_128_GCM_SHA256 (0x1301).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `NegotiatedCipher` | `ushort` | Negotiated TLS 1.3 cipher suite (0x1303 = ChaCha20-Poly1305, 0x1301 = AES-128-GCM). |

[Close](#close) / [ConnectHandshake](#connecthandshake) / [ConnectHandshakeIpv6](#connecthandshakeipv6) / [EnsureInitialized](#ensureinitialized) / [RecvApplicationData](#recvapplicationdata) / [SendApplicationData](#sendapplicationdata) / [Shutdown](#shutdown)

### Close

```csharp
public static void Close()
```

Sends an encrypted TLS 1.3 close_notify alert and closes the underlying TCP connection.

### ConnectHandshake

```csharp
public static int ConnectHandshake(
    uint dstIp,
    ushort dstPort,
    ulong sniAddr,
    uint sniLen,
    byte[] rootCaPub,
    uint flags
)
```

Connects IPv4 TCP and performs a full authenticated RFC 8446 TLS 1.3 handshake with WebPKI X.509v3 chain and SAN verification.

| Parameter | Description |
| --- | --- |
| `dstIp` | Destination IPv4 address. |
| `dstPort` | Destination TCP port (e.g. 443). |
| `sniAddr` | Mapped readable virtual address of the UTF-8 SNI hostname. |
| `sniLen` | Exact byte length of the SNI hostname (1..253). |
| `rootCaPub` | 32-byte trusted Ed25519 Root CA public key (fallback or explicit pin). |
| `flags` | Optional InputNetworkProtocol.NetFlag\* selection flags. |

**Returns** RpcOk on verified handshake, or RpcErrTlsUntrustedCert / RpcErrTlsHostnameMismatch / RpcErrTlsHandshakeFailed / RpcErrIo.

### ConnectHandshakeIpv6

```csharp
public static int ConnectHandshakeIpv6(
    ulong dstHi,
    ulong dstLo,
    ushort dstPort,
    ulong sniAddr,
    uint sniLen,
    byte[] rootCaPub,
    uint flags
)
```

Connects IPv6 TCP and performs a full authenticated RFC 8446 TLS 1.3 handshake with WebPKI X.509v3 chain and SAN verification.

| Parameter | Description |
| --- | --- |
| `dstHi` | Upper 64 bits of destination IPv6 address. |
| `dstLo` | Lower 64 bits of destination IPv6 address. |
| `dstPort` | Destination TCP port (e.g. 443). |
| `sniAddr` | Mapped readable virtual address of the UTF-8 SNI hostname. |
| `sniLen` | Exact byte length of the SNI hostname (1..253). |
| `rootCaPub` | 32-byte trusted Ed25519 Root CA public key (fallback or explicit pin). |
| `flags` | Optional InputNetworkProtocol.NetFlag\* selection flags. |

**Returns** RpcOk on verified handshake, or an explicit negative RPC error code.

### EnsureInitialized

```csharp
public static bool EnsureInitialized()
```

Ensures the 64 KB TLS working VMO is created and mapped.

**Returns** True when mapped cleanly.

### RecvApplicationData

```csharp
public static int RecvApplicationData(ulong dstAddr, uint maxLen, out uint outLen)
```

Reads the next decrypted TLS 1.3 application-data record into &lt;paramref name="dstAddr"/&gt;, transparently ignoring NewSessionTicket (22) and ChangeCipherSpec (20).

| Parameter | Description |
| --- | --- |
| `dstAddr` | Mapped writable destination buffer. |
| `maxLen` | Maximum capacity of &lt;paramref name="dstAddr"/&gt;. |
| `outLen` | Receives the exact number of decrypted bytes written (0 on clean close_notify or EOF). |

**Returns** RpcOk on data or clean EOF, or RpcErrTlsHandshakeFailed on AEAD/alert failure.

### SendApplicationData

```csharp
public static bool SendApplicationData(ulong srcAddr, uint len)
```

Encrypts and transmits &lt;paramref name="len"/&gt; application-data bytes over the active TLS 1.3 session.

| Parameter | Description |
| --- | --- |
| `srcAddr` | Mapped readable virtual address of application plaintext. |
| `len` | Exact byte length to transmit. |

**Returns** True when all TLS records transmitted cleanly.

### Shutdown

```csharp
public static void Shutdown()
```

Releases the 64 KB TLS working VMO during NET.EXE shutdown.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `HsBufMax` | `uint` | Maximum reassembled server handshake buffer capacity in bytes (16 KB). |
| `OffHsBuf` | `ulong` | Offset inside WorkVaddr for reassembled server handshake messages (16 KB, disjoint from HttpScratchVaddr at 0xE000). |
| `OffRecBuf` | `ulong` | Offset inside WorkVaddr for inbound encrypted/plaintext TLS record staging (20 KB). |
| `OffTxBuf` | `ulong` | Offset inside WorkVaddr for outbound TLS record assembly (20 KB). |
| `WorkVaddr` | `ulong` | Virtual mapping base for the 88 KB TLS record, handshake, and HTTP staging VMO. |
| `WorkVmoBytes` | `ulong` | Total byte length of the TLS working VMO (88 KB, reserving 32 KB at +0xE000 for HttpsClient). |
| `_appUnreadLen` | `uint` | Remaining unread decrypted application data bytes in OffRecBuf. |
| `_appUnreadOff` | `uint` | Byte offset of unread decrypted application data remaining in OffRecBuf. |
| `_cAppTraffic` | `byte[]` | Reusable 32-byte client application traffic secret buffer. |
| `_cFinKey` | `byte[]` | Reusable 32-byte client finished MAC key buffer. |
| `_cFinMac` | `byte[]` | Reusable 32-byte client Finished verify data buffer. |
| `_cHsTraffic` | `byte[]` | Reusable 32-byte client handshake traffic secret buffer. |
| `_clientPriv` | `byte[]` | Reusable 32-byte ephemeral client X25519 private key buffer. |
| `_clientPub` | `byte[]` | Reusable 32-byte ephemeral client X25519 public key buffer. |
| `_clientRandom` | `byte[]` | Reusable 32-byte ClientHello random buffer. |
| `_cvPrefix` | `byte[]` | Reusable 98-byte CertificateVerify signed context prefix buffer. |
| `_derived1` | `byte[]` | Reusable 32-byte TLS 1.3 first derived secret buffer. |
| `_derived2` | `byte[]` | Reusable 32-byte TLS 1.3 second derived secret buffer. |
| `_earlySecret` | `byte[]` | Reusable 32-byte TLS 1.3 early secret buffer. |
| `_emptyHash` | `byte[]` | Reusable 32-byte SHA-256 digest of the empty byte sequence. |
| `_eof` | `bool` | True once close_notify or clean TCP EOF has been observed. |
| `_expFin` | `byte[]` | Reusable 32-byte expected server Finished verify data buffer. |
| `_finKey` | `byte[]` | Reusable 32-byte server finished MAC key buffer. |
| `_gotFinBytes` | `byte[]` | Reusable 32-byte received server Finished verify data buffer. |
| `_hkdfEmpty` | `byte[]` | Immutable 1-byte empty context buffer for HKDF-Expand-Label calls. |
| `_hkdfFinLbl` | `byte[]` | Reusable 8-byte HKDF finished label buffer. |
| `_hkdfIvLbl` | `byte[]` | Reusable 2-byte HKDF IV label buffer. |
| `_hkdfKeyLbl` | `byte[]` | Reusable 3-byte HKDF key label buffer. |
| `_hkdfLbl` | `byte[]` | Reusable 16-byte HKDF secret label buffer. |
| `_hsSecret` | `byte[]` | Reusable 32-byte TLS 1.3 handshake secret buffer. |
| `_keyLen` | `int` | Active symmetric key byte length (32 for 0x1303, 16 for 0x1301). |
| `_masterSecret` | `byte[]` | Reusable 32-byte TLS 1.3 master secret buffer. |
| `_readEncrypted` | `bool` | True once read traffic decryption is active. |
| `_readIv` | `byte[]` | Active server read traffic IV (12 bytes). |
| `_readKey` | `byte[]` | Active server read traffic key (16 or 32 bytes). |
| `_readSeq` | `ulong` | Active server read record sequence counter. |
| `_rxAad` | `byte[]` | Reusable 5-byte inbound TLS record AAD buffer. |
| `_rxNonce` | `byte[]` | Reusable 12-byte inbound TLS record AEAD nonce buffer. |
| `_rxTag` | `byte[]` | Reusable 16-byte inbound TLS record authentication tag buffer. |
| `_sAppTraffic` | `byte[]` | Reusable 32-byte server application traffic secret buffer. |
| `_sHsTraffic` | `byte[]` | Reusable 32-byte server handshake traffic secret buffer. |
| `_serverPub` | `byte[]` | Reusable 32-byte ServerHello X25519 public key share buffer. |
| `_sessionId` | `byte[]` | Reusable 32-byte ClientHello legacy session ID buffer. |
| `_sharedSecret` | `byte[]` | Reusable 32-byte X25519 shared secret buffer. |
| `_thCert` | `byte[]` | Reusable 32-byte SHA-256 transcript hash through Certificate. |
| `_thCv` | `byte[]` | Reusable 32-byte SHA-256 transcript hash through CertificateVerify. |
| `_thSfin` | `byte[]` | Reusable 32-byte SHA-256 transcript hash through server Finished. |
| `_thSh` | `byte[]` | Reusable 32-byte SHA-256 transcript hash through ServerHello. |
| `_txAad` | `byte[]` | Reusable 5-byte outbound TLS record AAD buffer. |
| `_txNonce` | `byte[]` | Reusable 12-byte outbound TLS record AEAD nonce buffer. |
| `_txTag` | `byte[]` | Reusable 16-byte outbound TLS record authentication tag buffer. |
| `_workVmo` | `ulong` | Backing 64 KB TLS working VMO handle. |
| `_writeEncrypted` | `bool` | True once write traffic encryption is active. |
| `_writeIv` | `byte[]` | Active client write traffic IV (12 bytes). |
| `_writeKey` | `byte[]` | Active client write traffic key (16 or 32 bytes). |
| `_writeSeq` | `ulong` | Active client write record sequence counter. |
| `_zero32` | `byte[]` | Immutable all-zero 32-byte secret buffer for TLS 1.3 key schedule derivation. |

[AppendHandshakeRecord](#appendhandshakerecord) / [BuildClientHello](#buildclienthello) / [BuildRecordNonce](#buildrecordnonce) / [DeriveFinishedKey](#derivefinishedkey) / [DeriveSecretLabel](#derivesecretlabel) / [DeriveTrafficKeyIv](#derivetraffickeyiv) / [GenerateEntropy32](#generateentropy32) / [ParseServerHello](#parseserverhello) / [ReadBe24Addr](#readbe24addr) / [ReadNextRecord](#readnextrecord) / [RunConnectedHandshake](#runconnectedhandshake) / [SendEncryptedRecord](#sendencryptedrecord) / [SendPlainRecord](#sendplainrecord) / [VerifyCertificateVerify](#verifycertificateverify)

### AppendHandshakeRecord

```csharp
private static bool AppendHandshakeRecord(ref uint bufOff, ref uint bufLen)
```

Reads one encrypted handshake record and appends it to &lt;see cref="OffHsBuf"/&gt;, skipping ChangeCipherSpec records.

| Parameter | Description |
| --- | --- |
| `bufOff` | Current read offset inside OffHsBuf. |
| `bufLen` | Current valid length inside OffHsBuf. |

**Returns** True when handshake bytes were appended cleanly.

### BuildClientHello

```csharp
private static uint BuildClientHello(
    ulong dst,
    byte[] random32,
    byte[] sessionId32,
    byte[] x25519Pub32,
    ulong sniAddr,
    uint sniLen,
    uint flags
)
```

Builds a standards-compliant RFC 8446 ClientHello handshake message at &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Writable destination virtual address. |
| `random32` | 32-byte client random. |
| `sessionId32` | 32-byte legacy session ID. |
| `x25519Pub32` | 32-byte X25519 public key share. |
| `sniAddr` | SNI hostname virtual address. |
| `sniLen` | SNI hostname byte length. |
| `flags` | Optional cipher suite forcing flags. |

**Returns** Exact byte length of the ClientHello handshake message (including 4-byte header).

### BuildRecordNonce

```csharp
private static void BuildRecordNonce(byte[] iv, ulong seq, byte[] outNonce)
```

Computes per-record TLS 1.3 AEAD nonce = IV XOR zero-padded 64-bit big-endian sequence number.

| Parameter | Description |
| --- | --- |
| `iv` | 12-byte base traffic IV. |
| `seq` | 64-bit record sequence number. |
| `outNonce` | 12-byte output nonce array. |

### DeriveFinishedKey

```csharp
private static void DeriveFinishedKey(byte[] baseSecret, byte[] outKey)
```

Derives TLS 1.3 finished_key = HKDF-Expand-Label(baseSecret, "finished", "", 32).

| Parameter | Description |
| --- | --- |
| `baseSecret` | 32-byte handshake traffic secret. |
| `outKey` | 32-byte finished MAC key. |

### DeriveSecretLabel

```csharp
private static void DeriveSecretLabel(
    byte[] secret,
    uint labelKind,
    byte[] hash32,
    byte[] out32
)
```

Computes HKDF-Expand-Label(secret, namedLabel, hash32, 32) for TLS 1.3 schedule labels (1=derived, 2=c hs traffic, 3=s hs traffic, 4=c ap traffic, 5=s ap traffic).

| Parameter | Description |
| --- | --- |
| `secret` | 32-byte input secret. |
| `labelKind` | Label selector 1..5. |
| `hash32` | 32-byte context hash. |
| `out32` | 32-byte output secret. |

### DeriveTrafficKeyIv

```csharp
private static void DeriveTrafficKeyIv(
    byte[] trafficSecret,
    byte[] outKey,
    byte[] outIv,
    int keyLen
)
```

Derives TLS 1.3 traffic key (16 or 32 bytes) and 12-byte IV from &lt;paramref name="trafficSecret"/&gt;.

| Parameter | Description |
| --- | --- |
| `trafficSecret` | 32-byte TLS 1.3 traffic secret. |
| `outKey` | Destination key array. |
| `outIv` | Destination 12-byte IV array. |
| `keyLen` | Symmetric key byte length (16 or 32). |

### GenerateEntropy32

```csharp
private static bool GenerateEntropy32(ulong domainTag, byte[] out32)
```

Generates 32 cryptographically strong bytes from the hardware-seeded fast-key-erasure ChaCha20 CSPRNG.

| Parameter | Description |
| --- | --- |
| `domainTag` | 64-bit domain separation constant. |
| `out32` | 32-byte output array. |

**Returns** True when 32 random bytes were generated from seeded hardware entropy.

### ParseServerHello

```csharp
private static bool ParseServerHello(
    ulong shAddr,
    uint shLen,
    uint flags,
    out ushort outCipher,
    byte[] outServerPub
)
```

Parses ServerHello, validating TLS 1.3 supported_versions (0x0304), cipher suite compatibility, and extracting the 32-byte X25519 server key_share.

| Parameter | Description |
| --- | --- |
| `shAddr` | ServerHello handshake message virtual address (starting at type byte 0x02). |
| `shLen` | Exact ServerHello message byte length. |
| `flags` | Requested cipher forcing flags. |
| `outCipher` | Receives the negotiated cipher suite (0x1303 or 0x1301). |
| `outServerPub` | 32-byte destination array for the server X25519 key share. |

**Returns** True when ServerHello is valid TLS 1.3 with an X25519 key share.

### ReadBe24Addr

```csharp
private static uint ReadBe24Addr(ulong addr)
```

Reads a 24-bit big-endian integer from mapped memory at &lt;paramref name="addr"/&gt;.

| Parameter | Description |
| --- | --- |
| `addr` | Source virtual address. |

**Returns** 24-bit unsigned integer value.

### ReadNextRecord

```csharp
private static int ReadNextRecord(out byte outType, out uint outLen)
```

Reads one TLS record from TCP into &lt;see cref="OffRecBuf"/&gt;, decrypting AEAD ciphertext and stripping inner padding when encryption is active.

| Parameter | Description |
| --- | --- |
| `outType` | Receives the outer (or decrypted inner) TLS content type. |
| `outLen` | Receives the exact plaintext payload byte length at WorkVaddr + OffRecBuf. |

**Returns** RpcOk on valid record, or RpcErrTlsHandshakeFailed / RpcErrIo.

### RunConnectedHandshake

```csharp
private static int RunConnectedHandshake(
    ulong sniAddr,
    uint sniLen,
    byte[] rootCaPub,
    uint flags
)
```

Executes the RFC 8446 TLS 1.3 handshake over an already-connected slot-0 TCP stream.

| Parameter | Description |
| --- | --- |
| `sniAddr` | Mapped readable virtual address of the UTF-8 SNI hostname. |
| `sniLen` | Exact byte length of the SNI hostname. |
| `rootCaPub` | 32-byte fallback or pinned Ed25519 Root CA public key. |
| `flags` | Request flags controlling cipher suite selection and Root CA pinning. |

**Returns** RpcOk on verified handshake, or an explicit negative RPC error code.

### SendEncryptedRecord

```csharp
private static bool SendEncryptedRecord(
    byte innerType,
    ulong innerAddr,
    uint innerLen
)
```

Wraps &lt;paramref name="innerLen"/&gt; bytes with &lt;paramref name="innerType"/&gt;, encrypts with active client AEAD key, and transmits one TLS 1.3 TLSCiphertext record.

| Parameter | Description |
| --- | --- |
| `innerType` | Inner TLS content type (22=handshake, 23=app data, 21=alert). |
| `innerAddr` | Source plaintext virtual address. |
| `innerLen` | Plaintext byte length (1..16384). |

**Returns** True when transmitted cleanly.

### SendPlainRecord

```csharp
private static bool SendPlainRecord(byte recType, ulong bodyAddr, uint bodyLen)
```

Sends one plaintext TLS record (used only for ClientHello).

| Parameter | Description |
| --- | --- |
| `recType` | TLS record content type (22). |
| `bodyAddr` | Payload virtual address (must have 5 bytes available immediately before or copies into OffTxBuf). |
| `bodyLen` | Payload byte length. |

**Returns** True when transmitted cleanly.

### VerifyCertificateVerify

```csharp
private static bool VerifyCertificateVerify(
    ulong bodyAddr,
    uint bodyLen,
    byte[] thCert
)
```

Verifies the RFC 8446 Section 4.4.3 CertificateVerify signature (Ed25519, ECDSA P-256/P-384, or RSA-PSS) over the handshake transcript hash &lt;paramref name="thCert"/&gt;.

| Parameter | Description |
| --- | --- |
| `bodyAddr` | Virtual address of CertificateVerify body (after 4-byte handshake header). |
| `bodyLen` | Byte length of CertificateVerify body. |
| `thCert` | 32-byte SHA-256 transcript hash through Certificate. |

**Returns** True when the CertificateVerify signature matches the verified leaf certificate key.
