[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sip.Runtime](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime)

# `Basalt.Sip.Runtime.StaticDispatchCell`

**Declared access** `internal`

16-byte static AOT interface dispatch cache cell passed in R11 to RhpInterfaceDispatch.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `CachedMethodTable` | `MethodTable*` | Cached concrete receiver MethodTable pointer. |
| `CachedCodePointer` | `nint` | Cached resolved target code pointer matching [`StaticDispatchCell.CachedMethodTable`](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime-StaticDispatchCell). |
