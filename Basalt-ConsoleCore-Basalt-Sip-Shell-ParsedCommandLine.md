[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ParsedCommandLine`

**Declared access** `public`

Complete parsed command line containing a primary `<noun> <verb>` command and up to 4 piped table transform stages.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `HasSyntaxError` | `bool` | True when tokenization encountered an unclosed quote or empty pipe segment. |
| `MaxStages` | `int` | Maximum stages supported in one command line (1 primary + 4 pipe stages). |
| `StageCount` | `int` | Number of valid stages parsed (0 for blank input). |
| `Stages` | `ParsedCommandStage[]` | Array of parsed stages in left-to-right execution order. |

### Constructor

```csharp
public ParsedCommandLine()
```

Initializes the parsed command line container and pre-allocates its stage slots.

### Reset

```csharp
public void Reset()
```

Resets all stages and error state prior to parsing a new command line.
