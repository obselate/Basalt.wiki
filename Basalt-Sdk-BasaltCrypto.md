[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltCrypto`

**Declared access** `public`

Public Ring-3 cryptographic primitives (zero-allocation SHA-256, HMAC-SHA256, constant-time equality, and hardware-seeded CSPRNG).

## Public members

[Sha256](#sha256) / [Sha256 (2)](#sha256-2) / [HmacSha256](#hmacsha256) / [ConstantTimeEquals](#constanttimeequals) / [ConstantTimeEquals (2)](#constanttimeequals-2) / [FillRandomBytes](#fillrandombytes) / [NextRandomUInt64](#nextrandomuint64)

### Sha256

```csharp
public static void Sha256(ReadOnlySpan<byte> data, Span<byte> destination)
```

Computes a zero-allocation 32-byte RFC 6234 SHA-256 digest over `data`.

| Parameter | Description |
| --- | --- |
| `data` | Input message bytes. |
| `destination` | Target mutable span (at least 32 bytes). |

### Sha256 (2)

```csharp
public static void Sha256(
    byte[] data,
    int offset,
    int count,
    byte[] destination,
    int destOffset
)
```

Computes a zero-allocation 32-byte RFC 6234 SHA-256 digest over a slice of `data`.

| Parameter | Description |
| --- | --- |
| `data` | Input byte array. |
| `offset` | Starting offset inside `data`. |
| `count` | Number of bytes to hash. |
| `destination` | Target 32-byte destination array. |
| `destOffset` | Starting offset inside `destination`. |

### HmacSha256

```csharp
public static void HmacSha256(
    ReadOnlySpan<byte> key,
    ReadOnlySpan<byte> message,
    Span<byte> destination
)
```

Computes a zero-allocation RFC 2104 32-byte HMAC-SHA256 authentication tag over `message` with `key`.

| Parameter | Description |
| --- | --- |
| `key` | Secret key bytes. |
| `message` | Message bytes to authenticate. |
| `destination` | Target mutable span (at least 32 bytes). |

### ConstantTimeEquals

```csharp
public static bool ConstantTimeEquals(ReadOnlySpan<byte> a, ReadOnlySpan<byte> b)
```

Compares two byte spans in constant time without secret-dependent branching.

| Parameter | Description |
| --- | --- |
| `a` | First byte span. |
| `b` | Second byte span. |

**Returns** True when lengths and all byte values match identically.

### ConstantTimeEquals (2)

```csharp
public static bool ConstantTimeEquals(
    byte[] a,
    int aOffset,
    byte[] b,
    int bOffset,
    int length
)
```

Compares two byte-array slices of equal `length` in constant time.

| Parameter | Description |
| --- | --- |
| `a` | First byte array. |
| `aOffset` | Starting offset inside `a`. |
| `b` | Second byte array. |
| `bOffset` | Starting offset inside `b`. |
| `length` | Exact number of bytes to compare. |

**Returns** True when all compared bytes match identically.

### FillRandomBytes

```csharp
public static void FillRandomBytes(Span<byte> destination, ulong domainTag)
```

Fills `destination` with cryptographically strong random bytes from the hardware-seeded ChaCha20 CSPRNG.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable byte span. |
| `domainTag` | Optional caller domain separation tag. |

### NextRandomUInt64

```csharp
public static ulong NextRandomUInt64(ulong domainTag)
```

Generates one 64-bit cryptographically strong random unsigned integer.

| Parameter | Description |
| --- | --- |
| `domainTag` | Optional caller domain separation tag. |

**Returns** 64-bit random value.
