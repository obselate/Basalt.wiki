[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.PipeEvaluator`

**Declared access** `public`

Evaluates the four universal structured Table pipe verbs (`where`, `sort`, `select`, `take`) over a &lt;see cref="ConsoleTable"/&gt;.

## Public members

### ApplyPipes

```csharp
public static bool ApplyPipes(
    byte[] line,
    ParsedCommandLine cmd,
    ConsoleTable table,
    ConsoleTable scratch
)
```

Applies all pipe stages (indices 1..StageCount-1) in &lt;paramref name="cmd"/&gt; to &lt;paramref name="table"/&gt; using &lt;paramref name="scratch"/&gt;.

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII command line buffer. |
| `cmd` | Parsed command line containing pipe stages. |
| `table` | Active structured result table transformed in place. |
| `scratch` | Reusable temporary table avoiding heap allocations. |

**Returns** True when every pipe stage succeeded, or false after setting an error on &lt;paramref name="table"/&gt;.

## Private members

[ApplySelect](#applyselect) / [ApplySort](#applysort) / [ApplyTake](#applytake) / [ApplyWhere](#applywhere) / [CompareRows](#comparerows) / [CopyRow](#copyrow) / [CopySchema](#copyschema) / [SwapRows](#swaprows)

### ApplySelect

```csharp
private static bool ApplySelect(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable table,
    ConsoleTable scratch
)
```

Evaluates `select <col1,col2,...>` projecting selected columns into a new table schema.

| Parameter | Description |
| --- | --- |
| `line` | Input command buffer. |
| `st` | Parsed pipe stage. |
| `table` | Active table. |
| `scratch` | Temporary table buffer. |

**Returns** True on success.

### ApplySort

```csharp
private static bool ApplySort(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable table
)
```

Evaluates `sort <col> [order:asc\|desc]` stably sorting rows in place.

| Parameter | Description |
| --- | --- |
| `line` | Input command buffer. |
| `st` | Parsed pipe stage. |
| `table` | Active table. |

**Returns** True on success.

### ApplyTake

```csharp
private static bool ApplyTake(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable table
)
```

Evaluates `take <n>` truncating row count to the first N rows.

| Parameter | Description |
| --- | --- |
| `line` | Input command buffer. |
| `st` | Parsed pipe stage. |
| `table` | Active table. |

**Returns** True on success.

### ApplyWhere

```csharp
private static bool ApplyWhere(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable table,
    ConsoleTable scratch
)
```

Evaluates `where <col> <op> <value>` filtering rows in place.

| Parameter | Description |
| --- | --- |
| `line` | Input command buffer. |
| `st` | Parsed pipe stage. |
| `table` | Active table. |
| `scratch` | Temporary table buffer. |

**Returns** True on success.

### CompareRows

```csharp
private static int CompareRows(ConsoleTable table, int rowA, int rowB, int colIdx)
```

Compares two rows on column &lt;paramref name="colIdx"/&gt; using numeric ordering for numeric columns and case-folded ASCII otherwise.

| Parameter | Description |
| --- | --- |
| `table` | Active table. |
| `rowA` | First row index. |
| `rowB` | Second row index. |
| `colIdx` | Column index. |

**Returns** Negative when rowA precedes rowB, 0 when equal, positive otherwise.

### CopyRow

```csharp
private static void CopyRow(
    ConsoleTable src,
    int srcRow,
    ConsoleTable dst,
    int dstRow
)
```

Copies all cells of row &lt;paramref name="srcRow"/&gt; into row &lt;paramref name="dstRow"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Source table. |
| `srcRow` | Source row index. |
| `dst` | Destination table. |
| `dstRow` | Destination row index. |

### CopySchema

```csharp
private static void CopySchema(ConsoleTable src, ConsoleTable dst)
```

Copies column definitions from &lt;paramref name="src"/&gt; to &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Source table. |
| `dst` | Destination table. |

### SwapRows

```csharp
private static void SwapRows(ConsoleTable table, int rowA, int rowB)
```

Swaps all cells between &lt;paramref name="rowA"/&gt; and &lt;paramref name="rowB"/&gt; in place.

| Parameter | Description |
| --- | --- |
| `table` | Active table. |
| `rowA` | First row index. |
| `rowB` | Second row index. |
