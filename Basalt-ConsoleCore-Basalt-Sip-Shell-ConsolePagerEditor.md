[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ConsolePagerEditor`

**Declared access** `public`

Interactive full-screen file pager (`file view`) and text editor (`file edit`) supporting both UEFI GOP and headless UART serial consoles.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `FilePath` | `byte[]` | Target file path ASCII buffer. |
| `FilePathLen` | `int` | Valid byte length of &lt;see cref="FilePath"/&gt;. |
| `IsOpen` | `bool` | True while either the pager or editor owns console input and rendering. |
| `MaxBufferBytes` | `int` | Maximum editable or viewable UTF-8/ASCII file size in bytes (64 KB). |
| `Mode` | `uint` | Current active modal state (`ModeNone`, `ModeView`, or `ModeEdit`). |
| `ModeEdit` | `uint` | Interactive text editor mode (`file edit`). |
| `ModeNone` | `uint` | Inactive mode indicating the console is at the normal command prompt. |
| `ModeView` | `uint` | Read-only interactive pager mode (`file view`). |
| `Modified` | `bool` | True when the editor buffer has unsaved modifications. |
| `StatusLen` | `int` | Valid byte length of &lt;see cref="StatusMsg"/&gt;. |
| `StatusMsg` | `byte[]` | Latest status message shown in the bottom bar and echoed on close. |

[Constructor](#constructor) / [FormatUartStatusLine](#formatuartstatusline) / [HandleKeyEvent](#handlekeyevent) / [Open](#open) / [RenderGop](#rendergop)

### Constructor

```csharp
public ConsolePagerEditor()
```

Initializes an idle console pager and editor instance.

### FormatUartStatusLine

```csharp
public int FormatUartStatusLine(byte[] dst, int cap)
```

Formats a compact single-line UART status banner representing the active pager or editor view.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `cap` | Capacity of &lt;paramref name="dst"/&gt;. |

**Returns** Byte length written into &lt;paramref name="dst"/&gt;.

### HandleKeyEvent

```csharp
public bool HandleKeyEvent(uint packedEvent, CommandExecutor exec, ref bool dirty)
```

Processes one packed key event while the pager or editor is open.

| Parameter | Description |
| --- | --- |
| `packedEvent` | Packed `(mods << 16) \| keyCode` key event. |
| `exec` | Active command executor for saving edits to BasaltFS v2. |
| `dirty` | Set true when the display or UART view should refresh. |

**Returns** True while the modal session remains open, or false once closed.

### Open

```csharp
public bool Open(CommandExecutor exec, uint mode, byte[] pathBuf, int pathLen)
```

Opens &lt;paramref name="pathBuf"/&gt; in read-only pager (`ModeView`) or read-write editor (`ModeEdit`) mode.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor providing BasaltFS v2 file I/O. |
| `mode` | Requested modal mode (`ModeView` or `ModeEdit`). |
| `pathBuf` | Normalized target path bytes. |
| `pathLen` | Valid byte length of &lt;paramref name="pathBuf"/&gt;. |

**Returns** True when the pager or editor opened successfully.

### RenderGop

```csharp
public void RenderGop(ulong shadowFbBase, uint fbW, uint fbH, uint scale)
```

Renders the active pager or editor screen into the shadow framebuffer.

| Parameter | Description |
| --- | --- |
| `shadowFbBase` | Mapped virtual base address of the shadow BGRA framebuffer. |
| `fbW` | Framebuffer width in pixels. |
| `fbH` | Framebuffer height in pixels. |
| `scale` | Integer HiDPI scaling factor (`1` or `2`). |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxLineEntries` | `int` | Maximum indexed visual line entries for navigation. |
| `_buf` | `byte[]` | Full file text contents buffer. |
| `_caret` | `int` | Byte offset of the insertion caret inside &lt;see cref="_buf"/&gt; during edit mode. |
| `_caretCol` | `int` | Zero-based column offset of &lt;see cref="_caret"/&gt; within &lt;see cref="_caretLine"/&gt;. |
| `_caretLine` | `int` | Zero-based line index of &lt;see cref="_caret"/&gt;. |
| `_hdrTmp` | `byte[]` | Reusable header bar formatting buffer. |
| `_len` | `int` | Valid byte count inside &lt;see cref="_buf"/&gt;. |
| `_lineCount` | `int` | Total indexed line count in the active buffer (at least 1). |
| `_lineLens` | `int[]` | Byte length (excluding trailing LF) of each indexed line inside &lt;see cref="_buf"/&gt;. |
| `_lineOffs` | `int[]` | Starting byte offset of each indexed line inside &lt;see cref="_buf"/&gt;. |
| `_numTmp` | `byte[]` | Reusable line number prefix buffer. |
| `_pageLines` | `int` | Last visible page height in lines used for PageUp/PageDown scrolling. |
| `_topLine` | `int` | Zero-based first visible line index in the viewport. |

[CloseModal](#closemodal) / [EnsureCaretVisible](#ensurecaretvisible) / [HandleEditKey](#handleeditkey) / [HandleViewKey](#handleviewkey) / [InsertByte](#insertbyte) / [RebuildLineIndex](#rebuildlineindex) / [SanitizeCrLf](#sanitizecrlf) / [SaveActiveFile](#saveactivefile) / [SetStatusLiteral](#setstatusliteral) / [UpdateCaretLineCol](#updatecaretlinecol)

### CloseModal

```csharp
private void CloseModal()
```

Closes the active pager or editor and clears modal state.

### EnsureCaretVisible

```csharp
private void EnsureCaretVisible()
```

Adjusts &lt;see cref="_topLine"/&gt; so &lt;see cref="_caretLine"/&gt; remains inside the visible viewport.

### HandleEditKey

```csharp
private bool HandleEditKey(
    uint code,
    bool ctrlHeld,
    CommandExecutor exec,
    ref bool dirty
)
```

Processes one key event in interactive text editor mode.

| Parameter | Description |
| --- | --- |
| `code` | Low 16-bit ASCII or special key code. |
| `ctrlHeld` | True when Control is held. |
| `exec` | Active command executor for BasaltFS v2 persistence. |
| `dirty` | Set true when repaint is required. |

**Returns** True while the editor remains open, or false on quit.

### HandleViewKey

```csharp
private bool HandleViewKey(uint code, bool ctrlHeld, ref bool dirty)
```

Processes one key event in read-only pager mode.

| Parameter | Description |
| --- | --- |
| `code` | Low 16-bit ASCII or special key code. |
| `ctrlHeld` | True when Control is held. |
| `dirty` | Set true when repaint is required. |

**Returns** True while the pager remains open, or false on quit.

### InsertByte

```csharp
private bool InsertByte(byte ch)
```

Inserts a single byte at &lt;see cref="_caret"/&gt;, shifting trailing bytes right.

| Parameter | Description |
| --- | --- |
| `ch` | Byte value to insert. |

**Returns** True when inserted, or false when the 64 KB buffer is full.

### RebuildLineIndex

```csharp
private void RebuildLineIndex()
```

Recomputes line offsets, line lengths, and caret line/column coordinates from &lt;see cref="_buf"/&gt;.

### SanitizeCrLf

```csharp
private int SanitizeCrLf(byte[] buf, int rawLen)
```

Normalizes CR+LF pairs in-place into single LF bytes so line navigation stays consistent.

| Parameter | Description |
| --- | --- |
| `buf` | Target text buffer. |
| `rawLen` | Initial byte count. |

**Returns** Normalized byte count.

### SaveActiveFile

```csharp
private void SaveActiveFile(CommandExecutor exec)
```

Persists the active editor buffer to BasaltFS v2 using &lt;paramref name="exec"/&gt;.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor owning FS.ROOT IPC. |

### SetStatusLiteral

```csharp
private void SetStatusLiteral(string msg)
```

Sets the bottom status bar text to &lt;paramref name="msg"/&gt;.

| Parameter | Description |
| --- | --- |
| `msg` | Static status literal. |

### UpdateCaretLineCol

```csharp
private void UpdateCaretLineCol()
```

Updates &lt;see cref="_caretLine"/&gt; and &lt;see cref="_caretCol"/&gt; from byte offset &lt;see cref="_caret"/&gt;.
