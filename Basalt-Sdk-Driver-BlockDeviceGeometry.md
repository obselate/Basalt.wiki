[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.BlockDeviceGeometry`

**Declared access** `public`

Geometry descriptor returned by [`IBlockDeviceBackend.QueryGeometry`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-IBlockDeviceBackend#querygeometry).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `BlockCount` | `ulong` | Total addressable logical blocks on this device. |
| `BlockSizeBytes` | `uint` | Logical block size in bytes (typically `512`). |
| `MaxPagesPerBuffer` | `uint` | Maximum 4 KB pages permitted per registered client DMA buffer. |
| `SerialTag` | `ulong` | 8-byte ASCII serial tag reported to callers. |

### Constructor

```csharp
public BlockDeviceGeometry(
    ulong blockCount,
    uint blockSizeBytes,
    uint maxPagesPerBuffer,
    ulong serialTag
)
```

Initializes a new block device geometry descriptor.

| Parameter | Description |
| --- | --- |
| `blockCount` | Total logical blocks. |
| `blockSizeBytes` | Block size in bytes. |
| `maxPagesPerBuffer` | Maximum 4 KB pages per registered buffer. |
| `serialTag` | 8-byte ASCII serial identifier. |
