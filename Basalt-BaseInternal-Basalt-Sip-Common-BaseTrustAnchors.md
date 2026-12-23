[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.BaseTrustAnchors`

**Declared access** `public`

Provides the pinned DB RSA-2048 modulus and Tier-1 Offline Root SHAKE256-512 trust anchor for Base OS verification.

## Public members

### PopulateDbModulusBytes

```csharp
public static void PopulateDbModulusBytes(byte[] dst)
```

Populates the 256-byte big-endian RSA-2048 modulus N pinned to the active Basalt DB signing key.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array with at least 256 bytes. |

### WriteTier1RootAnchor

```csharp
public static void WriteTier1RootAnchor(byte[] dst)
```

Writes the 64-byte Tier-1 Offline Root SHAKE256-512 trust anchor into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array with at least 64 bytes. |

## Private members

### WriteMod16

```csharp
private static void WriteMod16(byte[] dst, int off, ulong hi, ulong lo)
```

Writes 16 big-endian bytes into &lt;paramref name="dst"/&gt; starting at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array with at least 256 bytes. |
| `off` | Starting byte index (0..240, multiple of 16). |
| `hi` | First 8 big-endian bytes packed as a 64-bit word. |
| `lo` | Next 8 big-endian bytes packed as a 64-bit word. |
