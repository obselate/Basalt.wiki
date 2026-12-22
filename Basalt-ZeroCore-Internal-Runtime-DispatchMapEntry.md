[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Internal.Runtime.DispatchMapEntry`

**Declared access** `public`

Packed 6-byte entry mapping one interface slot to an implementation vtable or sealed-vtable slot.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `InterfaceIndex` | `ushort` | Zero-based index into the implementing type's InterfaceMap. |
| `InterfaceMethodSlot` | `ushort` | Zero-based method slot index on the interface type. |
| `ImplMethodSlot` | `ushort` | Target vtable slot index (below NumVtableSlots) or sealed vtable slot index (at or above NumVtableSlots). |
