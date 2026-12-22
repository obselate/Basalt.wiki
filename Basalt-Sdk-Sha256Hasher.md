[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Sha256Hasher`

**Declared access** `public`

Incremental RFC 6234 SHA-256 streaming hasher with zero allocations per update.

## Public members

[Create](#create) / [Reset](#reset) / [Update](#update) / [Update (2)](#update-2) / [Finish](#finish) / [Finish (2)](#finish-2)

### Create

```csharp
public static Sha256Hasher Create()
```

Creates an initialized stack-allocated SHA-256 streaming hasher.

**Returns** Initialized [`Sha256Hasher`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Sha256Hasher) value.

### Reset

```csharp
public void Reset()
```

Resets chaining state and buffered bytes to the initial SHA-256 IV.

### Update

```csharp
public void Update(ReadOnlySpan<byte> data)
```

Appends a read-only byte span into the running SHA-256 digest.

| Parameter | Description |
| --- | --- |
| `data` | Input bytes to hash. |

### Update (2)

```csharp
public void Update(byte[] data, int offset, int count)
```

Appends a slice from `data` into the running SHA-256 digest.

| Parameter | Description |
| --- | --- |
| `data` | Source byte array. |
| `offset` | Starting offset inside `data`. |
| `count` | Number of bytes to hash. |

### Finish

```csharp
public void Finish(Span<byte> destination)
```

Finalizes SHA-256 padding and writes the 32-byte digest into `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable span (must be at least 32 bytes). |

### Finish (2)

```csharp
public void Finish(byte[] destination, int offset)
```

Finalizes SHA-256 padding and writes the 32-byte digest into `destination` at `offset`.

| Parameter | Description |
| --- | --- |
| `destination` | Target byte array. |
| `offset` | Starting write offset (must have at least 32 bytes available). |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_h` | `Sha256Hasher.<_h>e__FixedBuffer` | Eight 32-bit SHA-256 chaining state registers. |
| `_block` | `Sha256Hasher.<_block>e__FixedBuffer` | 64-byte message block accumulation buffer. |
| `_blockLen` | `int` | Current buffered byte count inside the active 64-byte block (0..63). |
| `_totalBytes` | `ulong` | Cumulative hashed message byte count. |

### GetRoundConstant

```csharp
private static uint GetRoundConstant(int round)
```

Returns the RFC 6234 SHA-256 round constant for `round` (0..63).

| Parameter | Description |
| --- | --- |
| `round` | Round index in the range 0..63. |

**Returns** 32-bit SHA-256 round constant.

### PadAndCompress

```csharp
private void PadAndCompress()
```

Applies RFC 6234 bit-length padding and compresses the final one or two blocks.

### CompressBlock

```csharp
private void CompressBlock()
```

Compresses the active 64-byte message block into the chaining state using stack workspace.

### Rotr32

```csharp
private static uint Rotr32(uint x, int bits)
```

Rotates a 32-bit unsigned integer right by `bits` positions.

| Parameter | Description |
| --- | --- |
| `x` | Input 32-bit word. |
| `bits` | Right rotation count. |

**Returns** Rotated 32-bit word.
