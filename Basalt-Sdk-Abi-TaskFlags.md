[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.TaskFlags`

**Declared access** `public`

Child task creation flags passed to Call 10 TaskCreate.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `TaskFlags` | Standard isolated Ring-3 SIP task. |
| `FreezeOnFault` | `TaskFlags` | Suspend the task on fault so a supervisor can inspect its frozen snapshot. |
| `PicoProcess` | `TaskFlags` | Create a Pico-process foreign ABI container. |
| `BootstrapChannel` | `TaskFlags` | Atomically move a bootstrap channel endpoint into slot 0 of the new child task. |
| `FaultTag` | `TaskFlags` | Bind a caller-supplied 64-bit launch correlation tag to child fault records. |
| `ResourceQuota` | `TaskFlags` | Apply inescapable hierarchical subtree frame, handle, and thread quotas. |
