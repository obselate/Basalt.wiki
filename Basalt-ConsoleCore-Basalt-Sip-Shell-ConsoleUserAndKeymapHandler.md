[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ConsoleUserAndKeymapHandler`

**Declared access** `public`

Implements `system keymap` keyboard layout selection and `system user` multi-user `/users/<account>` workspace management for Basalt Base OS.

## Public members

### ExecuteKeymap

```csharp
public static void ExecuteKeymap(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `system keymap [list \| set <us\|uk\|de\|fr\|colemak\|dvorak>]`.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor. |
| `line` | Raw ASCII command line buffer. |
| `st` | Parsed primary stage. |
| `result` | Output table populated with keymap status or confirmation. |

### ExecuteUser

```csharp
public static void ExecuteUser(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `system user [list \| create <name> \| switch <name>]`.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor. |
| `line` | Raw ASCII command line buffer. |
| `st` | Parsed primary stage. |
| `result` | Output table populated with account listing or action confirmation. |

### LoadPersistedConfig

```csharp
public static void LoadPersistedConfig(CommandExecutor exec)
```

Loads persisted `/system/config/keymap.cfg` and `/system/config/active_user.cfg` settings on console startup.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor whose keymap and account state are updated in place. |

### PushKeymapToHid

```csharp
public static void PushKeymapToHid(CommandExecutor exec)
```

Pushes &lt;paramref name="exec"/&gt;'s active keyboard layout identifier to `HID.IN` when connected.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor holding optional HID.IN session handles. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_cfgTmp` | `byte[]` | Reusable scratch content buffer for small config files. |
| `_pathTmp` | `byte[]` | Reusable scratch path buffer for reading and persisting `/system/config/` files. |

[AddKvLiteral](#addkvliteral) / [AddKvSlice](#addkvslice) / [EnsureChildDir](#ensurechilddir) / [EnsureSystemConfigDir](#ensuresystemconfigdir) / [IsValidAccountName](#isvalidaccountname) / [PopulateUserList](#populateuserlist) / [ResolveDirInode](#resolvedirinode) / [SetActiveAccountFields](#setactiveaccountfields) / [SlicesEqual](#slicesequal) / [TrimTrailingWhitespace](#trimtrailingwhitespace)

### AddKvLiteral

```csharp
private static void AddKvLiteral(ConsoleTable tbl, string key, string val)
```

Appends one key-value pair with literal value to &lt;paramref name="tbl"/&gt;.

| Parameter | Description |
| --- | --- |
| `tbl` | Destination key-value table. |
| `key` | Key literal. |
| `val` | Value literal. |

### AddKvSlice

```csharp
private static void AddKvSlice(
    ConsoleTable tbl,
    string key,
    byte[] buf,
    int off,
    int len
)
```

Appends one key-value pair with buffer slice value to &lt;paramref name="tbl"/&gt;.

| Parameter | Description |
| --- | --- |
| `tbl` | Destination key-value table. |
| `key` | Key literal. |
| `buf` | Value byte buffer. |
| `off` | Starting offset. |
| `len` | Valid byte length. |

### EnsureChildDir

```csharp
private static uint EnsureChildDir(
    CommandExecutor exec,
    uint parentIno,
    byte[] nameBuf,
    int nameOff,
    int nameLen
)
```

Creates or opens an existing child directory under &lt;paramref name="parentIno"/&gt;.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor. |
| `parentIno` | Parent directory inode identifier. |
| `nameBuf` | Source buffer containing child directory name bytes. |
| `nameOff` | Starting offset in &lt;paramref name="nameBuf"/&gt;. |
| `nameLen` | Byte length of child directory name. |

**Returns** Child directory inode ID, or 0 on failure.

### EnsureSystemConfigDir

```csharp
private static uint EnsureSystemConfigDir(CommandExecutor exec)
```

Ensures `/system/config` exists on BasaltFS v2 and returns its directory inode, or 0 on failure.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor. |

**Returns** Inode ID of `/system/config`, or 0 when unavailable.

### IsValidAccountName

```csharp
private static bool IsValidAccountName(byte[] buf, int off, int len)
```

Validates that an account identifier contains 1..24 lowercase ASCII letters, digits, hyphens, or underscores.

| Parameter | Description |
| --- | --- |
| `buf` | Source buffer. |
| `off` | Starting offset. |
| `len` | Byte length. |

**Returns** True when the account name is safe and valid.

### PopulateUserList

```csharp
private static void PopulateUserList(CommandExecutor exec, ConsoleTable result)
```

Populates a structured table of user workspace directories under `/users`.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor. |
| `result` | Destination table. |

### ResolveDirInode

```csharp
private static uint ResolveDirInode(CommandExecutor exec, string dirLit)
```

Resolves an absolute directory literal path to its inode ID, or returns 0 if absent or not a directory.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor. |
| `dirLit` | Absolute directory path literal. |

**Returns** Directory inode ID, or 0.

### SetActiveAccountFields

```csharp
private static void SetActiveAccountFields(
    CommandExecutor exec,
    byte[] nameBuf,
    int nameOff,
    int nameLen
)
```

Updates &lt;paramref name="exec"/&gt;'s active account name and home path buffers.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor. |
| `nameBuf` | Source account name buffer. |
| `nameOff` | Starting offset. |
| `nameLen` | Valid account name length. |

### SlicesEqual

```csharp
private static bool SlicesEqual(
    byte[] a,
    int aOff,
    int aLen,
    byte[] b,
    int bOff,
    int bLen
)
```

Compares two ASCII byte slices for exact byte equality.

| Parameter | Description |
| --- | --- |
| `a` | First buffer. |
| `aOff` | Offset in first buffer. |
| `aLen` | Length in first buffer. |
| `b` | Second buffer. |
| `bOff` | Offset in second buffer. |
| `bLen` | Length in second buffer. |

**Returns** True when lengths and all bytes match.

### TrimTrailingWhitespace

```csharp
private static int TrimTrailingWhitespace(byte[] buf, int len)
```

Trims trailing CR, LF, tab, and space bytes from a small config buffer length.

| Parameter | Description |
| --- | --- |
| `buf` | Config byte buffer. |
| `len` | Raw byte count. |

**Returns** Trimmed length.
