[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.VmoCapabilityObject`

**Declared access** `public`

Typed pipeline object carrying a live Basalt VMO capability handle across shell stages without copying payload text.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ByteLength` | `ulong` | Exact valid payload byte length inside the VMO. |
| `ContentHash64` | `ulong` | Expected 64-bit FNV-1a content hash of the payload. |
| `IsReadOnly` | `bool` | True when the carried VMO handle is strictly read-only attenuated. |
| `SourceInodeId` | `uint` | Source inode identifier when opened from BasaltFS v2, or 0 for newly emitted VMOs. |
| `VmoHandle` | `ulong` | Live packed 64-bit Basalt VMO capability handle. |

### Constructor

```csharp
public VmoCapabilityObject(
    ulong vmoHandle,
    ulong byteLength,
    ulong contentHash64,
    uint sourceInodeId,
    bool isReadOnly
)
```

Initializes a new live VMO capability stream object.

| Parameter | Description |
| --- | --- |
| `vmoHandle` | Live 64-bit Basalt VMO handle. |
| `byteLength` | Exact payload byte length. |
| `contentHash64` | Expected 64-bit FNV-1a digest. |
| `sourceInodeId` | Source filesystem inode identifier, or 0. |
| `isReadOnly` | True when attenuated read-only without Write rights. |
