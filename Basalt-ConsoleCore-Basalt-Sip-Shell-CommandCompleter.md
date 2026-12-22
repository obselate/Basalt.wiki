[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.CommandCompleter`

**Declared access** `public`

Context-aware four-stage inline ghost-text and Tab completion engine for `<noun> <verb> [target] [key:value]` and pipe verbs.

## Public members

### SuggestSuffix

```csharp
public static int SuggestSuffix(
    byte[] line,
    int len,
    byte[] outSuffix,
    int outCap
)
```

Computes the remaining ghost-text suffix for the current prompt line and writes it into &lt;paramref name="outSuffix"/&gt;.

| Parameter | Description |
| --- | --- |
| `line` | Current input ASCII line buffer. |
| `len` | Current valid byte length of &lt;paramref name="line"/&gt;. |
| `outSuffix` | Destination byte array receiving the inline completion suffix. |
| `outCap` | Capacity of &lt;paramref name="outSuffix"/&gt;. |

**Returns** Byte length written into &lt;paramref name="outSuffix"/&gt;, or 0 when no suggestion matches.

### SuggestSuffixWithMode

```csharp
public static int SuggestSuffixWithMode(
    byte[] line,
    int len,
    bool includeWindow,
    byte[] outSuffix,
    int outCap
)
```

Computes the remaining ghost-text suffix for the current prompt line, gating `window` completions on live UI.COMP availability.

| Parameter | Description |
| --- | --- |
| `line` | Current input ASCII line buffer. |
| `len` | Current valid byte length of &lt;paramref name="line"/&gt;. |
| `includeWindow` | True when UI.COMP compositor is connected and `window` commands are active. |
| `outSuffix` | Destination byte array receiving the inline completion suffix. |
| `outCap` | Capacity of &lt;paramref name="outSuffix"/&gt;. |

**Returns** Byte length written into &lt;paramref name="outSuffix"/&gt;, or 0 when no suggestion matches.

### VerifyGrammarAndPipes

```csharp
public static bool VerifyGrammarAndPipes()
```

Runs deterministic self-verification of `<noun> <verb>` parsing, unit suffixes, completion, and 4-verb Table pipe chains.

**Returns** True when all grammar, completion, and pipe assertions pass.

## Private members

[MatchLiteralPrefix](#matchliteralprefix) / [MatchOptionForCommand](#matchoptionforcommand) / [MatchPipeVerb](#matchpipeverb) / [MatchPrimaryNoun](#matchprimarynoun) / [MatchVerbForNoun](#matchverbfornoun)

### MatchLiteralPrefix

```csharp
private static int MatchLiteralPrefix(
    string candidate,
    byte[] buf,
    int off,
    int len,
    byte[] dst,
    int cap
)
```

Emits the untyped suffix of &lt;paramref name="candidate"/&gt; when it strictly extends the prefix slice.

| Parameter | Description |
| --- | --- |
| `candidate` | Candidate literal string. |
| `buf` | Prefix buffer. |
| `off` | Prefix offset. |
| `len` | Prefix length. |
| `dst` | Output suffix buffer. |
| `cap` | Output suffix capacity. |

**Returns** Number of suffix bytes emitted, or 0 if not a strict match.

### MatchOptionForCommand

```csharp
private static int MatchOptionForCommand(
    byte[] buf,
    int nOff,
    int nLen,
    int vOff,
    int vLen,
    int pOff,
    int pLen,
    byte[] dst,
    int cap
)
```

Suggests valid `key:` option prefixes or canonical targets for the active `(noun, verb)` pair.

| Parameter | Description |
| --- | --- |
| `buf` | Source line buffer. |
| `nOff` | Noun offset. |
| `nLen` | Noun length. |
| `vOff` | Verb offset. |
| `vLen` | Verb length. |
| `pOff` | Current trailing token offset. |
| `pLen` | Current trailing token length. |
| `dst` | Output suffix buffer. |
| `cap` | Output suffix capacity. |

**Returns** Suffix length written.

### MatchPipeVerb

```csharp
private static int MatchPipeVerb(
    byte[] buf,
    int off,
    int len,
    byte[] dst,
    int cap
)
```

Matches a prefix against the four universal Table pipe verbs.

| Parameter | Description |
| --- | --- |
| `buf` | Source line buffer. |
| `off` | Prefix offset. |
| `len` | Prefix length. |
| `dst` | Output suffix buffer. |
| `cap` | Output suffix capacity. |

**Returns** Suffix length written.

### MatchPrimaryNoun

```csharp
private static int MatchPrimaryNoun(
    byte[] buf,
    int off,
    int len,
    bool includeWindow,
    byte[] dst,
    int cap
)
```

Matches a prefix against the top-level Basalt nouns plus `help` and `clear`, gating `window` on UI.COMP availability.

| Parameter | Description |
| --- | --- |
| `buf` | Source line buffer. |
| `off` | Token starting offset. |
| `len` | Token byte length. |
| `includeWindow` | True when UI.COMP compositor is online. |
| `dst` | Output suffix buffer. |
| `cap` | Output suffix capacity. |

**Returns** Suffix length written.

### MatchVerbForNoun

```csharp
private static int MatchVerbForNoun(
    byte[] buf,
    int nOff,
    int nLen,
    int vOff,
    int vLen,
    bool includeWindow,
    byte[] dst,
    int cap
)
```

Matches a verb prefix against the valid verbs for the parsed noun.

| Parameter | Description |
| --- | --- |
| `buf` | Source line buffer. |
| `nOff` | Noun offset. |
| `nLen` | Noun length. |
| `vOff` | Verb prefix offset. |
| `vLen` | Verb prefix length. |
| `includeWindow` | True when UI.COMP compositor is online. |
| `dst` | Output suffix buffer. |
| `cap` | Output suffix capacity. |

**Returns** Suffix length written.
