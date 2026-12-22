[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sip.Runtime](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime)

# `Basalt.Sip.Runtime.FreeListHeads12`

**Declared access** `internal`

Static array storage for segregated free-list head pointers across 12 power-of-two size classes.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Heads` | `FreeListHeads12.<Heads>e__FixedBuffer` | Raw pointer slots indexed by size class 0..11 (32 to 65536 bytes). |
