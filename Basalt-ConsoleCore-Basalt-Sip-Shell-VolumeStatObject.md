[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.VolumeStatObject`

**Declared access** `public`

Typed volume statistics object emitted by FsStatStage.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `CommitGeneration` | `ulong` | Current committed A/B superblock generation. |
| `LiveInodes` | `ulong` | Count of active directory and file inodes. |
| `TotalBlocks4K` | `ulong` | Total 4 KB blocks in the mounted volume. |
| `UsedBlocks4K` | `ulong` | Allocated 4 KB blocks in the mounted volume. |

### Constructor

```csharp
public VolumeStatObject(
    ulong totalBlocks,
    ulong usedBlocks,
    ulong liveInodes,
    ulong commitGeneration
)
```

Initializes a new volume statistics object.

| Parameter | Description |
| --- | --- |
| `totalBlocks` | Total 4 KB blocks. |
| `usedBlocks` | Allocated 4 KB blocks. |
| `liveInodes` | Active inode count. |
| `commitGeneration` | Committed superblock generation. |
