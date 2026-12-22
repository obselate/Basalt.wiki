[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ShellServiceConnector`

**Declared access** `public`

Shared brokered service-connection helper for ConsoleCore, Base Console, Desktop Shell, and System Qualification SIPs.

## Public members

### ConnectService

```csharp
public static bool ConnectService(
    ulong dirEp,
    ulong dirRingVaddr,
    ulong serviceTag,
    ulong ringMapVaddr,
    ulong reqId,
    out ulong outClientEp,
    out ulong outRingVmo
)
```

Allocates a client-owned 4 KB session ring VMO and requests a brokered peer-to-peer service channel from SUP.DIR.

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor directory channel endpoint handle. |
| `dirRingVaddr` | Mapped virtual base address of the directory ring. |
| `serviceTag` | Target 8-byte ASCII service tag. |
| `ringMapVaddr` | Virtual address in the caller SIP where the new session ring is mapped. |
| `reqId` | Correlation identifier for DirOpConnect. |
| `outClientEp` | Receives the connected client session endpoint handle. |
| `outRingVmo` | Receives the client-mapped 4 KB derived ring VMO grant handle (server owns root VMO). |

**Returns** True when the brokered connection succeeded.
