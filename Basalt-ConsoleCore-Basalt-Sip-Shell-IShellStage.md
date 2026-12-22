[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.IShellStage`

**Declared access** `public`

Composable structured shell pipeline stage transforming a typed array of &lt;see cref="ShellObject"/&gt; items.

## Public members

### Execute

```csharp
public bool Execute(
    ShellContext ctx,
    ShellObject[] input,
    int inCount,
    ShellObject[] output,
    out int outCount
)
```

Executes this stage against &lt;paramref name="input"/&gt; and writes resulting objects into &lt;paramref name="output"/&gt;.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `input` | Upstream typed object array. |
| `inCount` | Number of valid items in &lt;paramref name="input"/&gt;. |
| `output` | Destination typed object array (capacity MaxBatchItems). |
| `outCount` | Receives number of valid items written to &lt;paramref name="output"/&gt;. |

**Returns** True when the stage succeeded without RPC or invariant errors.
