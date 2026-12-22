[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.FileEntryObject`

**Declared access** `public`

Typed filesystem directory or regular file record emitted by FsMkdirStage, FsWriteVmoStage, and FsLsStage.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ByteLength` | `ulong` | Exact byte length of the file payload. |
| `ContentHash64` | `ulong` | 64-bit FNV-1a content digest stored in the inode. |
| `InodeId` | `uint` | One-based inode identifier in BasaltFS v2. |
| `Kind` | `uint` | Inode kind (1 directory, 2 regular file). |
| `Name0` | `ulong` | First 8-byte inline ASCII name chunk. |
| `Name1` | `ulong` | Second 8-byte inline ASCII name chunk. |
| `ParentInodeId` | `uint` | Parent directory inode identifier. |

### Constructor

```csharp
public FileEntryObject(
    uint inodeId,
    uint kind,
    uint parentInodeId,
    ulong byteLength,
    ulong contentHash64,
    ulong name0,
    ulong name1
)
```

Initializes a new structured filesystem entry object.

| Parameter | Description |
| --- | --- |
| `inodeId` | One-based inode identifier. |
| `kind` | Inode kind (1 directory, 2 file). |
| `parentInodeId` | Parent directory inode identifier. |
| `byteLength` | Exact byte length. |
| `contentHash64` | 64-bit FNV-1a digest. |
| `name0` | First 8-byte ASCII name chunk. |
| `name1` | Second 8-byte ASCII name chunk. |
