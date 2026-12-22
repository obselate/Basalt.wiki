[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.FilesystemVolumeInfo`

**Declared access** `public`

Volume summary returned by [`IFilesystemBackend.StatVolume`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-IFilesystemBackend#statvolume).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `TotalBlocks` | `ulong` | Total volume blocks. |
| `UsedBlocks` | `ulong` | Used volume blocks. |
| `LiveInodes` | `ulong` | Active live inode count. |
| `Generation` | `ulong` | Monotonic committed superblock generation. |

### Constructor

```csharp
public FilesystemVolumeInfo(
    ulong totalBlocks,
    ulong usedBlocks,
    ulong liveInodes,
    ulong generation
)
```

Initializes a new filesystem volume info summary.

| Parameter | Description |
| --- | --- |
| `totalBlocks` | Total blocks. |
| `usedBlocks` | Used blocks. |
| `liveInodes` | Live inode count. |
| `generation` | Superblock generation. |
