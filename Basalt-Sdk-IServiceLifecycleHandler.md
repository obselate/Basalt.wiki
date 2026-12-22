[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.IServiceLifecycleHandler`

**Declared access** `public`

Optional lifecycle extension interface invoked by [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) on shutdown and extra handle closure.

## Public members

### OnShutdown

```csharp
public ulong OnShutdown(BasaltServiceHost host)
```

Invoked right before replying to `CtrlOpShutdown`, allowing hardware reset and telemetry return.

| Parameter | Description |
| --- | --- |
| `host` | Active [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) instance. |

**Returns** 64-bit telemetry word returned in `CtrlOpShutdown` reply `Res0`.

### OnExtraHandleClosed

```csharp
public void OnExtraHandleClosed(BasaltServiceHost host, ulong handle)
```

Invoked when a registered extra wait handle reports `PeerClosed`, `Revoked`, or `HandleMoved`.

| Parameter | Description |
| --- | --- |
| `host` | Active [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) instance. |
| `handle` | Closed capability handle already removed from the host. |
