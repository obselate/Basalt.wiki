[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sip.Runtime](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime)

# `Basalt.Sip.Runtime.LargeVaFreeEntry`

**Declared access** `internal`

Free virtual address interval entry tracked in the 4 KB large-VMO VA reuse table.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Base` | `ulong` | Page-aligned starting virtual address of the free interval. |
| `Length` | `ulong` | Page-aligned byte length of the free interval. |
