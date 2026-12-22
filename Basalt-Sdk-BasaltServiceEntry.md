[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltServiceEntry`

**Declared access** `public`

Registered service descriptor decoded from a 32-byte `DirOpListServices` wire entry.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `WireRecordBytes` | `ulong` | Byte stride of one serialized `DirOpListServices` entry. |
| `ServiceTag` | `ulong` | 8-byte little-endian ASCII service tag. |
| `LaunchTag` | `ulong` | Supervisor launch generation tag. |
| `RestartCount` | `uint` | Cumulative restart count observed by Supervisor. |
| `ActiveSessions` | `uint` | Active connected client session count. |
| `IsHealthy` | `bool` | True when the service reports healthy ready status. |

### Constructor

```csharp
public BasaltServiceEntry(
    ulong serviceTag,
    ulong launchTag,
    uint restartCount,
    uint activeSessions,
    bool isHealthy
)
```

Initializes a decoded service directory descriptor.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte ASCII service tag. |
| `launchTag` | Supervisor launch generation tag. |
| `restartCount` | Cumulative restart count. |
| `activeSessions` | Active session count. |
| `isHealthy` | True when healthy. |

### ReadFromMemory

```csharp
public static BasaltServiceEntry ReadFromMemory(ulong recordAddr)
```

Decodes one 32-byte `DirOpListServices` record from readable Ring-3 virtual memory.

| Parameter | Description |
| --- | --- |
| `recordAddr` | Virtual base address of the 32-byte record. |

**Returns** Decoded [`BasaltServiceEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceEntry).
