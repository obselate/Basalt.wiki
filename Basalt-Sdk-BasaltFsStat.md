[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltFsStat`

**Declared access** `public`

Metadata snapshot returned by `BasaltFs.Lookup` and `BasaltFs.Stat`.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `IsFile` | `bool` | `get` | Gets a value indicating whether this entry is a regular file. |
| `IsDirectory` | `bool` | `get` | Gets a value indicating whether this entry is a directory. |

| Field | Type | Description |
| --- | --- | --- |
| `Inode` | `uint` | Inode identifier inside the active filesystem session. |
| `Kind` | `uint` | Entry kind (`1` = directory, `2` = regular file). |
| `Length` | `ulong` | Byte length for regular files, or entry count for directories. |
| `ContentHash` | `ulong` | 64-bit content hash for regular files, or 0 for directories. |
| `ParentInode` | `uint` | Parent directory inode identifier. |

### Constructor

```csharp
public BasaltFsStat(
    uint inode,
    uint kind,
    ulong length,
    ulong contentHash,
    uint parentInode
)
```

Initializes a new filesystem stat snapshot.

| Parameter | Description |
| --- | --- |
| `inode` | Inode identifier. |
| `kind` | Entry kind (`1` = directory, `2` = file). |
| `length` | Byte length or entry count. |
| `contentHash` | Content hash. |
| `parentInode` | Parent directory inode. |
