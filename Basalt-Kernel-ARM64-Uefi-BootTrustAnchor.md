[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.BootTrustAnchor`

**Declared access** `internal`

Provides the pinned 256-byte big-endian RSA-2048 DB modulus used for pre-execution boot-set authentication.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `RequireStrictBootSetAuth` | `bool` | Indicates whether unsigned verification boot sets are forbidden even when UEFI Secure Boot is disabled (false in development builds, true in release builds). |

### PopulateDbModulusBytes

```csharp
internal static void PopulateDbModulusBytes(byte* dst)
```

Populates the pinned 256-byte big-endian RSA-2048 modulus matching `PeAuthenticodeVerifier.gs`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination 256-byte buffer. |

## Private members

### WriteMod16

```csharp
private static void WriteMod16(byte* dst, int off, ulong hi, ulong lo)
```

Writes 16 big-endian bytes into `dst` starting at `off`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination buffer. |
| `off` | Starting byte offset. |
| `hi` | First 8 big-endian bytes. |
| `lo` | Second 8 big-endian bytes. |
