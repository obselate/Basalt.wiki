[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Internal.Runtime.MethodTable`

**Declared access** `public`

Exact 24-byte NativeAOT x64 runtime MethodTable header structure.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `ComponentSize` | `ushort` | `get` | Gets the element byte size for variable-size types (arrays and strings), or 0 for fixed-size types. |
| `IsCanonical` | `bool` | `get` | Gets whether this MethodTable represents a canonical class, struct, or interface rather than a parameterized type. |
| `HasDispatchMap` | `bool` | `get` | Gets whether this MethodTable has a DispatchMap optional field. |
| `HasFinalizer` | `bool` | `get` | Gets whether this MethodTable has a Finalizer optional field. |
| `HasSealedVTableEntries` | `bool` | `get` | Gets whether this MethodTable has sealed virtual slot entries. |
| `IsValueType` | `bool` | `get` | Gets whether this MethodTable describes a value type. |
| `IsArray` | `bool` | `get` | Gets whether this MethodTable describes a single-dimensional or multi-dimensional array. |
| `ValueTypeSize` | `uint` | `get` | Gets the exact unboxed payload byte size of a value type excluding header and alignment padding. |

| Field | Type | Description |
| --- | --- | --- |
| `HasComponentSizeFlag` | `uint` | Flag indicating low 16 bits hold the variable-size element ComponentSize. |
| `EETypeKindMask` | `uint` | Bitmask isolating the EEType kind (0 = Canonical, 0x10000 = FunctionPointer, 0x20000 = Parameterized, 0x30000 = GenericTypeDef). |
| `HasDispatchMapFlag` | `uint` | Flag indicating a DispatchMap relative pointer follows WritableData after the interface map. |
| `HasFinalizerFlag` | `uint` | Flag indicating a Finalizer relative pointer is present in the optional field list. |
| `HasSealedVTableEntriesFlag` | `uint` | Flag indicating a SealedVirtualSlots relative pointer is present in the optional field list. |
| `Flags` | `uint` | Encoded type attribute, kind, optional-field, and ComponentSize flags. |
| `BaseSize` | `uint` | Base allocation size of an instance in bytes. |
| `RelatedType` | `MethodTable*` | Pointer to the base class MethodTable for canonical classes, or element MethodTable for parameterized arrays. |
| `NumVtableSlots` | `ushort` | Number of virtual dispatch slots immediately following this 24-byte header. |
| `NumInterfaces` | `ushort` | Number of implemented interface MethodTable pointers following the vtable. |
| `HashCode` | `uint` | Stable runtime type hash code. |
