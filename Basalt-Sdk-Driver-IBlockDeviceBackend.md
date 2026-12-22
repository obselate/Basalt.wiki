[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.IBlockDeviceBackend`

**Declared access** `public`

Backend interface implemented by Ring-3 `KindDriver` block device drivers hosted via [`BlockDriverHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-BlockDriverHost).

## Public members

[QueryGeometry](#querygeometry) / [ReadBlocks](#readblocks) / [WriteBlocks](#writeblocks) / [Flush](#flush) / [OnPoll](#onpoll)

### QueryGeometry

```csharp
public BlockDeviceGeometry QueryGeometry()
```

Returns the device's block geometry and serial tag.

**Returns** Current [`BlockDeviceGeometry`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-BlockDeviceGeometry).

### ReadBlocks

```csharp
public int ReadBlocks(ulong startLba, uint blockCount, Span<byte> destination)
```

Reads `blockCount` blocks starting at `startLba` into `destination`.

| Parameter | Description |
| --- | --- |
| `startLba` | Starting logical block address. |
| `blockCount` | Number of logical blocks to read. |
| `destination` | Mapped writable client DMA buffer span. |

**Returns** Signed RPC status code (0 on success).

### WriteBlocks

```csharp
public int WriteBlocks(ulong startLba, uint blockCount, ReadOnlySpan<byte> source)
```

Writes `blockCount` blocks starting at `startLba` from `source`.

| Parameter | Description |
| --- | --- |
| `startLba` | Starting logical block address. |
| `blockCount` | Number of logical blocks to write. |
| `source` | Mapped readable client DMA buffer span. |

**Returns** Signed RPC status code (0 on success).

### Flush

```csharp
public int Flush()
```

Flushes any volatile device write cache to stable media.

**Returns** Signed RPC status code (0 on success).

### OnPoll

```csharp
public bool OnPoll(BasaltServiceHost host)
```

Optional periodic poll callback invoked on each service host loop iteration.

| Parameter | Description |
| --- | --- |
| `host` | Active [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost). |

**Returns** True when background work was performed.
