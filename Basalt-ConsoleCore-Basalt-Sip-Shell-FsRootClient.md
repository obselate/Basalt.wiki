[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.FsRootClient`

**Declared access** `public`

Shared BasaltFS helper routines for creating directories, writing files from VMOs, and opening zero-copy read-only file VMOs.

## Public members

### FsMkdir

```csharp
public static bool FsMkdir(
    ShellContext ctx,
    uint parentInode,
    ulong name0,
    ulong name1,
    out uint outInode
)
```

Ensures one BasaltFS directory exists under &lt;paramref name="parentInode"/&gt; and returns its inode ID.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `parentInode` | Parent directory inode identifier. |
| `name0` | First 8-byte ASCII name chunk. |
| `name1` | Second 8-byte ASCII name chunk. |
| `outInode` | Receives the created or existing directory inode identifier. |

**Returns** True when the directory exists or was created via FsOpMkdir.

### FsReadRoVmo

```csharp
public static bool FsReadRoVmo(
    ShellContext ctx,
    uint inodeId,
    out ulong outRoVmo,
    out ulong outByteLen
)
```

Re-opens a persisted BasaltFS file as a zero-copy attenuated read-only VMO grant via FsOpReadFileRoVmo.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `inodeId` | Persisted file inode identifier. |
| `outRoVmo` | Receives the zero-copy read-only VMO grant handle. |
| `outByteLen` | Receives the exact file byte length. |

**Returns** True when the file opened cleanly.

### FsWriteConfig16

```csharp
public static bool FsWriteConfig16(
    ShellContext ctx,
    uint dirInode,
    ulong name0,
    ulong name1,
    uint w0,
    uint w1,
    uint w2,
    uint w3,
    out uint outInode
)
```

Writes a 16-byte four-word binary configuration file into BasaltFS under &lt;paramref name="dirInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `dirInode` | Target directory inode identifier. |
| `name0` | First 8-byte ASCII filename chunk. |
| `name1` | Second 8-byte ASCII filename chunk. |
| `w0` | First 32-bit word stored at offset 0. |
| `w1` | Second 32-bit word stored at offset 4. |
| `w2` | Third 32-bit word stored at offset 8. |
| `w3` | Fourth 32-bit word stored at offset 12. |
| `outInode` | Receives the created file inode identifier. |

**Returns** True when the file persisted cleanly.

### FsWriteFromExistingVmo

```csharp
public static bool FsWriteFromExistingVmo(
    ShellContext ctx,
    uint dirInode,
    ulong name0,
    ulong name1,
    ulong srcVmo,
    ulong byteLen,
    out uint outInode
)
```

Persists an existing read-only VMO image into BasaltFS under &lt;paramref name="dirInode"/&gt; via FsOpWriteFile.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `dirInode` | Target parent directory inode identifier. |
| `name0` | First 8-byte ASCII filename chunk. |
| `name1` | Second 8-byte ASCII filename chunk. |
| `srcVmo` | Readable VMO handle with RightsGrant. |
| `byteLen` | Exact valid file byte length. |
| `outInode` | Receives the created file inode identifier. |

**Returns** True when FsOpWriteFile succeeded.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `SmallScratchBase` | `ulong` | Virtual mapping base for the 4 KB scratch VMO used to stage small 16-byte binary configuration files. |
