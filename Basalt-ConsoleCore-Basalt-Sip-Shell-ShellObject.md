[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ShellObject`

**Declared access** `public`

Base type for typed records and live capability objects flowing through Basalt structured shell pipelines.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ObjectKindId` | `uint` | Numeric kind identifier for this shell record. |

### Constructor

```csharp
public ShellObject(uint kindId)
```

Initializes a new shell pipeline object with its kind identifier.

| Parameter | Description |
| --- | --- |
| `kindId` | Numeric object kind identifier. |
