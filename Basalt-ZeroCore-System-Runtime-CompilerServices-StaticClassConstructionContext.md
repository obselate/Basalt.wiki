[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.StaticClassConstructionContext`

**Declared access** `public`

Tracks lazy one-time execution state of a NativeAOT static class constructor (.cctor).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `cctorMethodAddress` | `nint` | Native entry pointer of the static constructor, cleared to 0 once initialization finishes. |
