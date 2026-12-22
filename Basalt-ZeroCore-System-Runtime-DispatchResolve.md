[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.DispatchResolve`

**Declared access** `public`

Resolves NativeAOT interface dispatch targets from MethodTable DispatchMaps, vtables, and sealed virtual slots.

## Public members

### FindInterfaceMethodImplementationTarget

```csharp
public static nint FindInterfaceMethodImplementationTarget(
    MethodTable* pTgtType,
    MethodTable* pItfType,
    ushort itfSlotNumber
)
```

Resolves the native method entry address implementing `pItfType` slot `itfSlotNumber` on `pTgtType`.

| Parameter | Description |
| --- | --- |
| `pTgtType` | Runtime MethodTable of the receiver object. |
| `pItfType` | Target interface MethodTable. |
| `itfSlotNumber` | Zero-based method slot index on `pItfType`. |

**Returns** Native code pointer of the target implementation, or 0 if not found.

## Private members

[FindInterfaceIndex](#findinterfaceindex) / [GetOptionalFieldsStart](#getoptionalfieldsstart) / [DerefRelPtr32](#derefrelptr32) / [GetDispatchMap](#getdispatchmap) / [GetSealedVTableSlots](#getsealedvtableslots) / [ResolveImplSlot](#resolveimplslot)

### FindInterfaceIndex

```csharp
private static int FindInterfaceIndex(MethodTable* mt, MethodTable* pItfType)
```

Finds the zero-based index of `pItfType` in `mt`'s InterfaceMap.

| Parameter | Description |
| --- | --- |
| `mt` | Implementing type MethodTable. |
| `pItfType` | Interface MethodTable to search for. |

**Returns** Zero-based interface index, or -1 if absent.

### GetOptionalFieldsStart

```csharp
private static byte* GetOptionalFieldsStart(MethodTable* mt)
```

Returns the pointer to the relative-pointer optional field section immediately following `mt`'s InterfaceMap.

| Parameter | Description |
| --- | --- |
| `mt` | Target MethodTable. |

**Returns** Pointer to the first 4-byte optional field slot (TypeManagerIndirection).

### DerefRelPtr32

```csharp
private static byte* DerefRelPtr32(byte* slot)
```

Resolves a 4-byte signed relative pointer stored at `slot`.

| Parameter | Description |
| --- | --- |
| `slot` | Address of the 4-byte relative offset field. |

**Returns** Absolute target address, or null if the offset is 0.

### GetDispatchMap

```csharp
private static DispatchMap* GetDispatchMap(MethodTable* mt)
```

Retrieves the [`DispatchMap`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-Internal-Runtime-DispatchMap) pointer for `mt`.

| Parameter | Description |
| --- | --- |
| `mt` | MethodTable with [`MethodTable.HasDispatchMap`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-Internal-Runtime-MethodTable) set. |

**Returns** Pointer to the DispatchMap header, or null.

### GetSealedVTableSlots

```csharp
private static byte* GetSealedVTableSlots(MethodTable* mt)
```

Retrieves the sealed virtual slot relative-pointer table for `mt`.

| Parameter | Description |
| --- | --- |
| `mt` | MethodTable with [`MethodTable.HasSealedVTableEntries`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-Internal-Runtime-MethodTable) set. |

**Returns** Pointer to the array of 4-byte relative code pointers, or null.

### ResolveImplSlot

```csharp
private static nint ResolveImplSlot(
    MethodTable* concreteMt,
    MethodTable* declaringMt,
    ushort implSlot
)
```

Resolves an implementation slot index from either `concreteMt`'s vtable or `declaringMt`'s sealed virtual slots.

| Parameter | Description |
| --- | --- |
| `concreteMt` | Runtime MethodTable of the receiver object. |
| `declaringMt` | MethodTable whose DispatchMap supplied `implSlot`. |
| `implSlot` | Target slot index. |

**Returns** Absolute native method entry pointer, or 0 if invalid.
