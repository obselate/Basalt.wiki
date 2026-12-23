[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.BuiltInWebPkiRoots`

**Declared access** `public`

Curated public WebPKI Root CA trust anchors extracted from the Mozilla NSS root store (strictly excluding test CAs).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `RootCount` | `int` | Number of built-in public WebPKI Root CA trust anchors loaded at NET.IP startup. |

### LoadIntoTrustStore

```csharp
public static int LoadIntoTrustStore()
```

Loads all curated public WebPKI Root CA trust anchors into &lt;see cref="X509WebPkiVerifier"/&gt;.

**Returns** Number of trust anchors successfully registered.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_keyBuf` | `byte[]` | Reusable 512-byte public key staging buffer. |
| `_subjHash` | `byte[]` | Reusable 32-byte Subject DN SHA-256 staging buffer. |

[LoadAmazonRootCa1](#loadamazonrootca1) / [LoadAmazonRootCa4](#loadamazonrootca4) / [LoadDigiCertGlobalRootG2](#loaddigicertglobalrootg2) / [LoadDigiCertGlobalRootG3](#loaddigicertglobalrootg3) / [LoadDigiCertTlsEccG5](#loaddigicerttlseccg5) / [LoadDigiCertTlsRsaG5](#loaddigicerttlsrsag5) / [LoadGlobalSignRootE46](#loadglobalsignroote46) / [LoadGlobalSignRootR46](#loadglobalsignrootr46) / [LoadGtsRootR1](#loadgtsrootr1) / [LoadGtsRootR4](#loadgtsrootr4) / [LoadIsrgRootX1](#loadisrgrootx1) / [LoadIsrgRootX2](#loadisrgrootx2) / [LoadMicrosoftEccRoot2017](#loadmicrosofteccroot2017) / [LoadMicrosoftRsaRoot2017](#loadmicrosoftrsaroot2017) / [LoadSectigoRootE46](#loadsectigoroote46) / [LoadSectigoRootR46](#loadsectigorootr46) / [LoadUserTrustEcc](#loadusertrustecc) / [LoadUserTrustRsa](#loadusertrustrsa) / [Put16](#put16)

### LoadAmazonRootCa1

```csharp
private static bool LoadAmazonRootCa1()
```

Registers Amazon Root CA 1 (DER SHA-256 prefix 8ecde6884f3d87b1).

**Returns** True when registered in the trust store.

### LoadAmazonRootCa4

```csharp
private static bool LoadAmazonRootCa4()
```

Registers Amazon Root CA 4 (DER SHA-256 prefix e35d28419ed02025).

**Returns** True when registered in the trust store.

### LoadDigiCertGlobalRootG2

```csharp
private static bool LoadDigiCertGlobalRootG2()
```

Registers DigiCert Global Root G2 (DER SHA-256 prefix cb3ccbb76031e5e0).

**Returns** True when registered in the trust store.

### LoadDigiCertGlobalRootG3

```csharp
private static bool LoadDigiCertGlobalRootG3()
```

Registers DigiCert Global Root G3 (DER SHA-256 prefix 31ad6648f8104138).

**Returns** True when registered in the trust store.

### LoadDigiCertTlsEccG5

```csharp
private static bool LoadDigiCertTlsEccG5()
```

Registers DigiCert TLS ECC P384 Root G5 (DER SHA-256 prefix 018e13f0772532cf).

**Returns** True when registered in the trust store.

### LoadDigiCertTlsRsaG5

```csharp
private static bool LoadDigiCertTlsRsaG5()
```

Registers DigiCert TLS RSA4096 Root G5 (DER SHA-256 prefix 371a00dc0533b372).

**Returns** True when registered in the trust store.

### LoadGlobalSignRootE46

```csharp
private static bool LoadGlobalSignRootE46()
```

Registers GlobalSign Root E46 (DER SHA-256 prefix cbb9c44d84b8043e).

**Returns** True when registered in the trust store.

### LoadGlobalSignRootR46

```csharp
private static bool LoadGlobalSignRootR46()
```

Registers GlobalSign Root R46 (DER SHA-256 prefix 4fa3126d8d3a11d1).

**Returns** True when registered in the trust store.

### LoadGtsRootR1

```csharp
private static bool LoadGtsRootR1()
```

Registers GTS Root R1 (DER SHA-256 prefix d947432abde7b7fa).

**Returns** True when registered in the trust store.

### LoadGtsRootR4

```csharp
private static bool LoadGtsRootR4()
```

Registers GTS Root R4 (DER SHA-256 prefix 349dfa4058c5e263).

**Returns** True when registered in the trust store.

### LoadIsrgRootX1

```csharp
private static bool LoadIsrgRootX1()
```

Registers ISRG Root X1 (DER SHA-256 prefix 96bcec06264976f3).

**Returns** True when registered in the trust store.

### LoadIsrgRootX2

```csharp
private static bool LoadIsrgRootX2()
```

Registers ISRG Root X2 (DER SHA-256 prefix 69729b8e15a86efc).

**Returns** True when registered in the trust store.

### LoadMicrosoftEccRoot2017

```csharp
private static bool LoadMicrosoftEccRoot2017()
```

Registers Microsoft ECC Root Certificate Authority 2017 (DER SHA-256 prefix 358df39d764af9e1).

**Returns** True when registered in the trust store.

### LoadMicrosoftRsaRoot2017

```csharp
private static bool LoadMicrosoftRsaRoot2017()
```

Registers Microsoft RSA Root Certificate Authority 2017 (DER SHA-256 prefix c741f70f4b2a8d88).

**Returns** True when registered in the trust store.

### LoadSectigoRootE46

```csharp
private static bool LoadSectigoRootE46()
```

Registers Sectigo Public Server Authentication Root E46 (DER SHA-256 prefix c90f26f0fb1b4018).

**Returns** True when registered in the trust store.

### LoadSectigoRootR46

```csharp
private static bool LoadSectigoRootR46()
```

Registers Sectigo Public Server Authentication Root R46 (DER SHA-256 prefix 7bb647a62aeeac88).

**Returns** True when registered in the trust store.

### LoadUserTrustEcc

```csharp
private static bool LoadUserTrustEcc()
```

Registers USERTrust ECC Certification Authority (DER SHA-256 prefix 4ff460d54b9c86da).

**Returns** True when registered in the trust store.

### LoadUserTrustRsa

```csharp
private static bool LoadUserTrustRsa()
```

Registers USERTrust RSA Certification Authority (DER SHA-256 prefix e793c9b02fd8aa13).

**Returns** True when registered in the trust store.

### Put16

```csharp
private static void Put16(byte[] dst, int off, ulong hi, ulong lo)
```

Writes 16 big-endian bytes into &lt;paramref name="dst"/&gt; starting at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `off` | Starting byte index. |
| `hi` | First 8 big-endian bytes. |
| `lo` | Next 8 big-endian bytes. |
