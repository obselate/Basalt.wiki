[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ConsoleLineLog`

**Declared access** `public`

Ring buffer of rendered console output lines with color tags for smooth HiDPI scrolling without heap churn.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Chars` | `byte[]` | Packed ASCII character ring (MaxLines \* LineCols bytes). |
| `Colors` | `uint[]` | Packed 0xAARRGGBB foreground color per line slot. |
| `Lens` | `int[]` | Valid character length per line slot. |
| `LineCols` | `int` | Maximum ASCII characters stored per console line. |
| `MaxLines` | `int` | Maximum stored output lines in the scrollback ring. |
| `TotalLines` | `int` | Total lines appended since startup or last clear. |

[Constructor](#constructor) / [AppendResult](#appendresult) / [Clear](#clear) / [Count](#count) / [PushLiteral](#pushliteral) / [PushSlice](#pushslice)

### Constructor

```csharp
public ConsoleLineLog()
```

Initializes an empty scrollback line log.

### AppendResult

```csharp
public void AppendResult(ConsoleTable result)
```

Formats a structured &lt;see cref="ConsoleTable"/&gt; result into aligned visual lines appended to this scrollback log.

| Parameter | Description |
| --- | --- |
| `result` | Structured command result to format. |

### Clear

```csharp
public void Clear()
```

Clears all stored scrollback lines.

### Count

```csharp
public int Count()
```

Returns the number of currently readable lines in the scrollback ring.

**Returns** Line count between 0 and MaxLines.

### PushLiteral

```csharp
public void PushLiteral(string lit, uint color)
```

Appends a literal string line with the specified foreground color.

| Parameter | Description |
| --- | --- |
| `lit` | Literal text line. |
| `color` | Foreground 0xAARRGGBB color. |

### PushSlice

```csharp
public void PushSlice(byte[] buf, int off, int length, uint color)
```

Appends an ASCII byte slice line with the specified foreground color.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Starting offset in &lt;paramref name="buf"/&gt;. |
| `length` | Byte length to copy. |
| `color` | Foreground 0xAARRGGBB color. |

## Private members

### AppendWrappedText

```csharp
private void AppendWrappedText(byte[] src, int length, uint color)
```

Splits a multi-line ASCII buffer on newline bytes and pushes each line to the log.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `length` | Valid byte length in &lt;paramref name="src"/&gt;. |
| `color` | Foreground 0xAARRGGBB color. |
