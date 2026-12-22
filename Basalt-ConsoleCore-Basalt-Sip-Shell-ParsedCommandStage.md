[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ParsedCommandStage`

**Declared access** `public`

Parsed single command stage representing `<noun> <verb> [target] [key:value ...]` or one pipe stage after `\|`.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `MaxOptions` | `int` | Maximum named key:value options stored per stage. |
| `MaxTokens` | `int` | Maximum tokens stored per pipeline stage. |
| `NounTok` | `int` | Token index of the noun (0) or -1 when empty. |
| `OptKeyLens` | `int[]` | Byte lengths of option keys. |
| `OptKeyOffs` | `int[]` | Starting byte offsets of option keys in the input line buffer. |
| `OptValLens` | `int[]` | Byte lengths of option values. |
| `OptValOffs` | `int[]` | Starting byte offsets of option values in the input line buffer. |
| `OptionCount` | `int` | Number of parsed key:value named options in this stage. |
| `TargetTok` | `int` | Token index of the primary positional target, or -1 when omitted. |
| `TokLens` | `int[]` | Byte lengths for each parsed token. |
| `TokOffs` | `int[]` | Byte offsets into the input line buffer for each token. |
| `TokQuoted` | `byte[]` | Non-zero when the corresponding token was delimited by double quotes. |
| `TokenCount` | `int` | Number of raw tokens parsed in this stage. |
| `VerbTok` | `int` | Token index of the verb, or -1 when implicit default verb applies. |

### Constructor

```csharp
public ParsedCommandStage()
```

Initializes an empty parsed stage.

### Reset

```csharp
public void Reset()
```

Resets all token and option indices to empty.

### TryGetOption

```csharp
public bool TryGetOption(
    byte[] line,
    string keyLit,
    out int outValOff,
    out int outValLen
)
```

Searches parsed key:value options for &lt;paramref name="keyLit"/&gt; case-insensitively.

| Parameter | Description |
| --- | --- |
| `line` | Source input line byte array. |
| `keyLit` | Expected option key literal. |
| `outValOff` | Receives value starting offset in &lt;paramref name="line"/&gt;. |
| `outValLen` | Receives value byte length. |

**Returns** True when the option was provided.
