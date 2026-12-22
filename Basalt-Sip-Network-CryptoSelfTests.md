[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.CryptoSelfTests`

**Declared access** `public`

Deterministic RFC and NIST known-answer cryptographic, framing, and descriptor-ring self-tests executed by NET.EXE on NetOpCryptoSelfTest.

## Public members

### RunAll

```csharp
public static ulong RunAll(ulong scratchAddr)
```

Runs all eleven cryptographic and driver framing self-tests and returns an 11-bit pass mask (0x7FF when every vector and tamper check passes).

| Parameter | Description |
| --- | --- |
| `scratchAddr` | Mapped writable 4 KB scratch buffer. |

**Returns** 11-bit bitmask of passed suites (expected 0x7FF).

## Private members

[TestAes128Gcm](#testaes128gcm) / [TestChaCha20Poly1305](#testchacha20poly1305) / [TestEd25519](#tested25519) / [TestHkdfSha256](#testhkdfsha256) / [TestSha256](#testsha256) / [TestSha384And512](#testsha384and512) / [TestX25519](#testx25519)

### TestAes128Gcm

```csharp
private static bool TestAes128Gcm(ulong scratchAddr)
```

Verifies NIST SP 800-38D AES-128-GCM Test Case 2 (all-zero key/IV/16-byte plaintext) plus 1-bit tag tamper rejection.

| Parameter | Description |
| --- | --- |
| `scratchAddr` | Mapped writable 4 KB scratch buffer. |

**Returns** True when ciphertext, GMAC tag, decrypt, and tamper rejection match NIST exact bytes.

### TestChaCha20Poly1305

```csharp
private static bool TestChaCha20Poly1305(ulong scratchAddr)
```

Verifies RFC 8439 ChaCha20-Poly1305 round-trip encryption, decryption, known tag prefix, and 1-bit tamper rejection.

| Parameter | Description |
| --- | --- |
| `scratchAddr` | Mapped writable 4 KB scratch buffer. |

**Returns** True when round-trip and tamper rejection pass.

### TestEd25519

```csharp
private static bool TestEd25519(ulong scratchAddr)
```

Verifies RFC 8032 Section 7.1 Ed25519 Test Vector 1 (empty message) plus 1-bit signature tamper and S &gt;= L rejections.

| Parameter | Description |
| --- | --- |
| `scratchAddr` | Mapped readable scratch address. |

**Returns** True when valid vector verifies and both tampered cases fail.

### TestHkdfSha256

```csharp
private static bool TestHkdfSha256()
```

Verifies RFC 5869 Appendix A.1 HKDF-SHA256 Test Case 1.

**Returns** True when PRK and OKM match RFC 5869 bytes.

### TestSha256

```csharp
private static bool TestSha256()
```

Verifies FIPS 180-4 SHA-256("abc") = ba7816bf...15ad.

**Returns** True when digest matches exactly.

### TestSha384And512

```csharp
private static bool TestSha384And512()
```

Verifies FIPS 180-4 SHA-384("abc") and SHA-512("abc").

**Returns** True when both digests match exactly.

### TestX25519

```csharp
private static bool TestX25519()
```

Verifies RFC 7748 Section 6.1 X25519 key agreement vector and low-order all-zero public point rejection.

**Returns** True when Alice/Bob shared secrets match RFC 7748 and zero-point input is rejected.
