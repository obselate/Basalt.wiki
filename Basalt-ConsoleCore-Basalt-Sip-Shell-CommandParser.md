[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.CommandParser`

**Declared access** `public`

Stateless tokenizer and `<noun> <verb> [target] [key:value ...]` grammar parser with pipe splitting and quoted value support.

## Public members

### Parse

```csharp
public static bool Parse(byte[] line, int length, ParsedCommandLine dst)
```

Parses &lt;paramref name="line"/&gt; into primary and piped stages inside &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII byte buffer. |
| `length` | Valid byte length of &lt;paramref name="line"/&gt;. |
| `dst` | Pre-allocated parsed command structure populated in place. |

**Returns** True when syntax is valid (including empty lines).

## Private members

### ClassifyStage

```csharp
private static void ClassifyStage(
    byte[] line,
    ParsedCommandStage stage,
    bool isPrimary
)
```

Classifies tokens in &lt;paramref name="stage"/&gt; into noun, verb, positional target, and named key:value options.

| Parameter | Description |
| --- | --- |
| `line` | Source input ASCII byte buffer. |
| `stage` | Stage structure to classify in place. |
| `isPrimary` | True for the leading `<noun> <verb>` command, false for a pipe stage. |

### FindOptionColon

```csharp
private static int FindOptionColon(byte[] line, int off, int len)
```

Finds the delimiter colon index of an alphabetic option key (e.g. `size:64kb`, `text:"hi"`), rejecting PCI BDF tokens (`00:02.0`), URIs (`https://...`), GitHub package refs (`gh:...`, `github:...`), and IPv6 literals (`feaa::1`).

| Parameter | Description |
| --- | --- |
| `line` | Source input line. |
| `off` | Token starting offset. |
| `len` | Token byte length. |

**Returns** Relative colon index inside the token, or -1 if not an option.

### IsKeyValueToken

```csharp
private static bool IsKeyValueToken(byte[] line, int off, int len, byte quoted)
```

Tests whether a token has the unquoted `key:value` named option form without mistaking PCI BDFs or paths.

| Parameter | Description |
| --- | --- |
| `line` | Source input line. |
| `off` | Token starting offset. |
| `len` | Token byte length. |
| `quoted` | Non-zero when token was quoted. |

**Returns** True when the token is a named option.
