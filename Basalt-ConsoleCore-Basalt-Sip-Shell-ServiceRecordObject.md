[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ServiceRecordObject`

**Declared access** `public`

Typed service registry record emitted by SvcListStage from SUP.DIR.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ActiveSessions` | `uint` | Number of brokered client connections accepted by this service. |
| `IsHealthy` | `bool` | True when the service is currently online and healthy. |
| `LaunchTag` | `ulong` | 64-bit launch correlation tag owned by Supervisor. |
| `RestartCount` | `uint` | Number of supervisor-driven restarts observed for this service. |
| `ServiceTag` | `ulong` | 8-byte little-endian ASCII service tag. |

### Constructor

```csharp
public ServiceRecordObject(
    ulong serviceTag,
    ulong launchTag,
    uint restartCount,
    uint activeSessions,
    bool isHealthy
)
```

Initializes a new structured service record.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte ASCII service tag. |
| `launchTag` | 64-bit launch correlation tag. |
| `restartCount` | Cumulative restart count. |
| `activeSessions` | Active brokered session count. |
| `isHealthy` | True when online and healthy. |
