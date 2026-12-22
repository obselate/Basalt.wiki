[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ShellPipeline`

**Declared access** `public`

Helper utilities for running multi-stage typed pipelines and recycling intermediate ShellObject allocations cleanly.

## Public members

### ReleaseItems

```csharp
public static void ReleaseItems(ShellObject[] items, int count)
```

Releases all &lt;see cref="ShellObject"/&gt; instances inside &lt;paramref name="items"/&gt; up to &lt;paramref name="count"/&gt; back to the per-SIP heap.

| Parameter | Description |
| --- | --- |
| `items` | Object buffer to clear. |
| `count` | Number of active entries to release. |

### RunChain

```csharp
public static bool RunChain(
    ShellContext ctx,
    IShellStage[] stages,
    int stageCount,
    ShellObject[] finalOutput,
    out int outFinalCount
)
```

Runs an ordered array of &lt;see cref="IShellStage"/&gt; stages through ping-pong typed object buffers, releasing all intermediate objects.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `stages` | Ordered pipeline stages to compose. |
| `stageCount` | Number of stages in &lt;paramref name="stages"/&gt;. |
| `finalOutput` | Destination buffer receiving the final stage's typed objects. |
| `outFinalCount` | Receives count of objects emitted by the last stage. |

**Returns** True when every stage in the pipeline succeeded.
