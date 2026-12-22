[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.WaitMode`

**Declared access** `public`

Wait condition or Event Port control mode passed to Call 9 WaitSetWait.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Any` | `WaitMode` | Wake as soon as any single handle in the wait set signals. |
| `All` | `WaitMode` | Wake only when every handle in the wait set is simultaneously signaled. |
| `PortBind` | `WaitMode` | Bind or update a watched handle on a Channel-backed Event Port ring. |
| `PortUnbind` | `WaitMode` | Unbind a watched handle (or all handles when watched handle is 0) from an Event Port. |
