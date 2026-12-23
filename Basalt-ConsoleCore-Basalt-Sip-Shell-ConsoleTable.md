[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ConsoleTable`

**Declared access** `public`

Zero-allocation structured console result holding a typed Table, KeyValue list, Bytes dump, Text block, or Error message.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `CellLens` | `int[]` | Valid byte length per cell indexed by row \* MaxCols + col. |
| `CellNums` | `ulong[]` | Numeric value per cell indexed by row \* MaxCols + col for numeric filtering and sorting. |
| `CellStride` | `int` | Fixed byte stride per table cell text buffer. |
| `CellText` | `byte[]` | Packed ASCII cell text (MaxRows \* MaxCols \* CellStride = 24,576 bytes). |
| `ColCount` | `int` | Number of active columns (0..MaxCols). |
| `ColIsNumeric` | `byte[]` | Non-zero when a column stores numeric values in CellNums for numeric pipe comparisons and sorting. |
| `ColNameLens` | `int[]` | Valid byte lengths for each column header. |
| `ColNameStride` | `int` | Fixed byte stride per column header label. |
| `ColNames` | `byte[]` | Packed ASCII header names (ColCount \* ColNameStride bytes). |
| `Kind` | `uint` | Active structured result kind. |
| `KindEmpty` | `uint` | Result kind indicating an empty or cleared block. |
| `KindError` | `uint` | Result kind indicating an execution or syntax error with an actionable hint. |
| `KindKeyValue` | `uint` | Result kind indicating key-value metadata rows. |
| `KindTable` | `uint` | Result kind indicating a multi-column structured table supporting universal pipes. |
| `KindText` | `uint` | Result kind indicating plain multi-line text output. |
| `MaxCols` | `int` | Maximum columns supported in one structured table. |
| `MaxRows` | `int` | Maximum rows supported in one structured table. |
| `RowCount` | `int` | Number of active rows (0..MaxRows). |
| `TextLen` | `int` | Valid byte length in &lt;see cref="TextPool"/&gt;. |
| `TextPool` | `byte[]` | Free-form text or error message buffer for KindText and KindError results. |

[Constructor](#constructor) / [AddColumn](#addcolumn) / [AddRow](#addrow) / [CopyFrom](#copyfrom) / [FindColumn](#findcolumn) / [Reset](#reset) / [SetCellLiteral](#setcellliteral) / [SetCellSlice](#setcellslice) / [SetCellU64](#setcellu64) / [SetError](#seterror) / [SetText](#settext)

### Constructor

```csharp
public ConsoleTable()
```

Initializes a new empty structured console table.

### AddColumn

```csharp
public int AddColumn(string name, bool isNumeric)
```

Defines a new column header on this table.

| Parameter | Description |
| --- | --- |
| `name` | Column name literal. |
| `isNumeric` | True when cells in this column carry numeric sort and filter values. |

**Returns** Zero-based column index, or -1 if full.

### AddRow

```csharp
public int AddRow()
```

Allocates and clears the next row index in this table.

**Returns** Zero-based row index, or -1 if full.

### CopyFrom

```csharp
public void CopyFrom(ConsoleTable src)
```

Copies the complete schema, rows, and text buffer from &lt;paramref name="src"/&gt; into this table.

| Parameter | Description |
| --- | --- |
| `src` | Source table to copy from. |

### FindColumn

```csharp
public int FindColumn(byte[] nameBuf, int off, int length)
```

Finds a column index matching &lt;paramref name="nameBuf"/&gt; case-insensitively.

| Parameter | Description |
| --- | --- |
| `nameBuf` | Source ASCII byte array. |
| `off` | Starting offset. |
| `length` | Byte length. |

**Returns** Zero-based column index, or -1 if not found.

### Reset

```csharp
public void Reset(uint kind)
```

Clears all columns, rows, and text content in place.

| Parameter | Description |
| --- | --- |
| `kind` | New result kind identifier. |

### SetCellLiteral

```csharp
public void SetCellLiteral(int row, int col, string text, ulong numVal)
```

Sets one cell from a frozen literal string with optional numeric sort key.

| Parameter | Description |
| --- | --- |
| `row` | Zero-based row index. |
| `col` | Zero-based column index. |
| `text` | Cell display literal. |
| `numVal` | Numeric sort and filter value. |

### SetCellSlice

```csharp
public void SetCellSlice(
    int row,
    int col,
    byte[] src,
    int srcOff,
    int srcLen,
    ulong numVal
)
```

Sets one cell from an ASCII byte slice with optional numeric sort key.

| Parameter | Description |
| --- | --- |
| `row` | Zero-based row index. |
| `col` | Zero-based column index. |
| `src` | Source byte array. |
| `srcOff` | Starting offset in &lt;paramref name="src"/&gt;. |
| `srcLen` | Number of bytes to copy. |
| `numVal` | Numeric sort and filter value. |

### SetCellU64

```csharp
public void SetCellU64(int row, int col, ulong value)
```

Sets one cell to a base-10 formatted unsigned 64-bit integer.

| Parameter | Description |
| --- | --- |
| `row` | Zero-based row index. |
| `col` | Zero-based column index. |
| `value` | Unsigned integer to display and store numerically. |

### SetError

```csharp
public void SetError(string msg)
```

Sets this result to an actionable error message.

| Parameter | Description |
| --- | --- |
| `msg` | Error message literal. |

### SetText

```csharp
public void SetText(string msg)
```

Sets this result to a plain text message.

| Parameter | Description |
| --- | --- |
| `msg` | Text literal. |
