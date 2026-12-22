[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.CapRights`

**Declared access** `public`

Capability right bitmask governing Ring-0 handle operations and monotonic attenuation.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `CapRights` | No capability rights. |
| `Read` | `CapRights` | Permits reading object data or state. |
| `Write` | `CapRights` | Permits mutating object data or state. |
| `Execute` | `CapRights` | Permits mapping VMO pages executable (subject to W^X). |
| `Map` | `CapRights` | Permits mapping VMO or device memory into virtual or IOVA space. |
| `Grant` | `CapRights` | Permits deriving monotonically attenuated child grants. |
| `Transfer` | `CapRights` | Permits linear IPC handle transfer over a channel. |
| `Manage` | `CapRights` | Permits authoritative revocation and device/task administration. |
