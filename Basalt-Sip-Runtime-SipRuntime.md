[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sip.Runtime](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime)

# `Basalt.Sip.Runtime.SipRuntime`

**Declared access** `internal`

Provides Ring-3 .NET 11 NativeAOT allocation, boxing, interface dispatch, and heap lifecycle exports for G# SIPs.

## Internal members

[SipRuntimeInitialize](#sipruntimeinitialize) / [RhpNewFast](#rhpnewfast) / [RhpNewFinalizable](#rhpnewfinalizable) / [RhpNewObject](#rhpnewobject) / [RhNewObject](#rhnewobject) / [RhpNewArrayFast](#rhpnewarrayfast) / [RhpNewPtrArrayFast](#rhpnewptrarrayfast) / [RhpNewVariableSizeObject](#rhpnewvariablesizeobject) / [RhNewArray](#rhnewarray) / [RhNewString](#rhnewstring) / [RhBox](#rhbox) / [RhBoxAny](#rhboxany) / [RhUnbox](#rhunbox) / [RhUnbox2](#rhunbox2) / [SipCidResolve](#sipcidresolve) / [SipHeapReleaseObj](#sipheapreleaseobj) / [SipHeapReleaseRaw](#sipheapreleaseraw)

### SipRuntimeInitialize

```csharp
internal static void SipRuntimeInitialize(void* modulesStart, void* modulesEnd)
```

Initializes the per-SIP runtime and discovers ReadyToRun dispatch tables before SipMain executes.

| Parameter | Description |
| --- | --- |
| `modulesStart` | Start pointer of the .modules$A ready-to-run module section bookend. |
| `modulesEnd` | End pointer of the .modules$Z ready-to-run module section bookend. |

### RhpNewFast

```csharp
internal static object RhpNewFast(MethodTable* mt)
```

Allocates a zero-initialized managed object instance on the per-SIP VMO heap.

| Parameter | Description |
| --- | --- |
| `mt` | Target class MethodTable pointer. |

**Returns** Allocated managed object reference.

### RhpNewFinalizable

```csharp
internal static object RhpNewFinalizable(MethodTable* mt)
```

Allocates a zero-initialized finalizable object instance on the per-SIP VMO heap.

| Parameter | Description |
| --- | --- |
| `mt` | Target class MethodTable pointer. |

**Returns** Allocated managed object reference.

### RhpNewObject

```csharp
internal static object RhpNewObject(MethodTable* mt)
```

Allocates a zero-initialized object instance for NativeAOT generic allocation sites.

| Parameter | Description |
| --- | --- |
| `mt` | Target class MethodTable pointer. |

**Returns** Allocated managed object reference.

### RhNewObject

```csharp
internal static object RhNewObject(MethodTable* mt)
```

Allocates a zero-initialized object instance for CoreLib RhNewObject sites.

| Parameter | Description |
| --- | --- |
| `mt` | Target class MethodTable pointer. |

**Returns** Allocated managed object reference.

### RhpNewArrayFast

```csharp
internal static object RhpNewArrayFast(MethodTable* mt, nint numElements)
```

Allocates a zero-initialized single-dimensional value-type array on the per-SIP VMO heap.

| Parameter | Description |
| --- | --- |
| `mt` | Array MethodTable pointer. |
| `numElements` | Non-negative element count. |

**Returns** Allocated array object reference.

### RhpNewPtrArrayFast

```csharp
internal static object RhpNewPtrArrayFast(MethodTable* mt, nint numElements)
```

Allocates a zero-initialized single-dimensional reference-type array on the per-SIP VMO heap.

| Parameter | Description |
| --- | --- |
| `mt` | Reference array MethodTable pointer. |
| `numElements` | Non-negative element count. |

**Returns** Allocated array object reference.

### RhpNewVariableSizeObject

```csharp
internal static object RhpNewVariableSizeObject(MethodTable* mt, nint numElements)
```

Allocates a zero-initialized variable-size object (array or string) on the per-SIP VMO heap.

| Parameter | Description |
| --- | --- |
| `mt` | Variable-size MethodTable pointer. |
| `numElements` | Non-negative element count. |

**Returns** Allocated object reference.

### RhNewArray

```csharp
internal static object RhNewArray(MethodTable* mt, nint numElements)
```

Allocates a zero-initialized single-dimensional array for CoreLib RhNewArray sites.

| Parameter | Description |
| --- | --- |
| `mt` | Array MethodTable pointer. |
| `numElements` | Non-negative element count. |

**Returns** Allocated array object reference.

### RhNewString

```csharp
internal static object RhNewString(MethodTable* mt, nint numChars)
```

Allocates a zero-initialized UTF-16 string instance of `numChars` code units.

| Parameter | Description |
| --- | --- |
| `mt` | String MethodTable pointer. |
| `numChars` | Non-negative UTF-16 character length. |

**Returns** Allocated string object reference.

### RhBox

```csharp
internal static object RhBox(MethodTable* mt, byte* data)
```

Boxes a value type instance from `data` into a newly allocated managed object.

| Parameter | Description |
| --- | --- |
| `mt` | Value type MethodTable pointer. |
| `data` | Pointer to raw value-type bytes. |

**Returns** Boxed object reference.

### RhBoxAny

```csharp
internal static object RhBoxAny(byte* data, MethodTable* mt)
```

Boxes an arbitrary value or reference payload from `data` according to `mt`.

| Parameter | Description |
| --- | --- |
| `data` | Pointer to raw payload bytes. |
| `mt` | Type MethodTable pointer. |

**Returns** Boxed object reference.

### RhUnbox

```csharp
internal static void RhUnbox(object obj, byte* data, MethodTable* mt)
```

Copies the unboxed value-type payload from `obj` into `data` after checking `mt`.

| Parameter | Description |
| --- | --- |
| `obj` | Boxed object instance. |
| `data` | Destination value-type buffer. |
| `mt` | Expected value-type MethodTable pointer. |

### RhUnbox2

```csharp
internal static byte* RhUnbox2(MethodTable* mt, object obj)
```

Validates that `obj` is a boxed instance of `mt` and returns a pointer to its unboxed value payload.

| Parameter | Description |
| --- | --- |
| `mt` | Expected value-type MethodTable pointer. |
| `obj` | Boxed object reference. |

**Returns** Pointer to the unboxed payload at offset +8.

### SipCidResolve

```csharp
internal static nint SipCidResolve(object obj, StaticDispatchCell* cell)
```

Resolves a static AOT interface dispatch cache miss via ReadyToRun dispatch cell tables and populates the 1-entry inline cache once.

| Parameter | Description |
| --- | --- |
| `obj` | Receiver object instance. |
| `cell` | 16-byte static interface dispatch cell passed from R11. |

**Returns** Native target method code pointer.

### SipHeapReleaseObj

```csharp
internal static void SipHeapReleaseObj(object obj)
```

Explicitly recycles a managed object or array back to the per-SIP heap free list.

| Parameter | Description |
| --- | --- |
| `obj` | Managed object or array reference to release. |

### SipHeapReleaseRaw

```csharp
internal static void SipHeapReleaseRaw(ulong addr)
```

Explicitly recycles a managed object or array given its raw object address.

| Parameter | Description |
| --- | --- |
| `addr` | Raw object header address cast from a managed reference. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ReadyToRunMagic` | `uint` | ReadyToRun module header magic signature ("RTR\\0"). |
| `SectionGcStaticRegion` | `uint` | ReadyToRun section identifier for the 4-byte relative pointer GCStaticRegion fixup table. |
| `SectionEagerCctor` | `uint` | ReadyToRun section identifier for the 4-byte relative pointer EagerCctor table. |
| `SectionInterfaceDispatchCellInfo` | `uint` | ReadyToRun section identifier for the compact NativeArray of interface dispatch cell descriptors. |
| `SectionInterfaceDispatchCell` | `uint` | ReadyToRun section identifier for the 16-byte static interface dispatch cell table in writable data. |
| `SectionNativeReferences` | `uint` | ReadyToRun section identifier for the 4-byte relative pointer NativeReferences table. |
| `_dispatchCellsStart` | `byte*` | Start address of the ReadyToRun static interface dispatch cell array. |
| `_dispatchCellsBytes` | `uint` | Byte length of the ReadyToRun static interface dispatch cell array. |
| `_dispatchCellInfoStart` | `byte*` | Start address of the ReadyToRun interface dispatch cell NativeArray metadata. |
| `_dispatchCellInfoBytes` | `uint` | Byte length of the ReadyToRun interface dispatch cell NativeArray metadata. |
| `_nativeRefsStart` | `byte*` | Start address of the ReadyToRun 4-byte relative pointer NativeReferences table. |
| `_nativeRefsBytes` | `uint` | Byte length of the ReadyToRun NativeReferences table. |

[RunEagerCctors](#runeagercctors) / [InitializeGcStaticRegion](#initializegcstaticregion) / [ResolveNativeArrayEntry](#resolvenativearrayentry) / [DecodeUnsigned](#decodeunsigned) / [AllocObjectCore](#allocobjectcore) / [AllocArrayCore](#allocarraycore) / [ReinterpretAsObject](#reinterpretasobject) / [ReinterpretAsBytePtr](#reinterpretasbyteptr)

### RunEagerCctors

```csharp
private static void RunEagerCctors(byte* tableStart, uint tableBytes)
```

Executes all ReadyToRun EagerCctor static constructors recorded in the 4-byte relative pointer table.

| Parameter | Description |
| --- | --- |
| `tableStart` | Start pointer of the 4-byte relative pointer EagerCctor table. |
| `tableBytes` | Byte length of the EagerCctor table. |

### InitializeGcStaticRegion

```csharp
private static void InitializeGcStaticRegion(byte* regionStart, uint regionBytes)
```

Allocates and pre-initializes static reference-type holder objects for all ReadyToRun GCStaticRegion cells.

| Parameter | Description |
| --- | --- |
| `regionStart` | Start pointer of the 4-byte relative pointer GCStaticRegion table. |
| `regionBytes` | Byte length of the GCStaticRegion table. |

### ResolveNativeArrayEntry

```csharp
private static byte* ResolveNativeArrayEntry(
    byte* tableStart,
    uint tableBytes,
    uint index
)
```

Resolves element `index` inside a ReadyToRun NativeArray (16-element binary-tree blocks).

| Parameter | Description |
| --- | --- |
| `tableStart` | Start pointer of the serialized NativeArray section. |
| `tableBytes` | Byte length of the serialized NativeArray section. |
| `index` | Zero-based logical element index to locate. |

**Returns** Pointer to the element payload bytes, or null when absent or out of bounds.

### DecodeUnsigned

```csharp
private static uint DecodeUnsigned(ref byte* p)
```

Decodes one variable-length unsigned NativeFormat integer and advances `p`.

| Parameter | Description |
| --- | --- |
| `p` | Cursor pointing to the encoded integer stream. |

**Returns** Decoded 32-bit unsigned integer value.

### AllocObjectCore

```csharp
private static object AllocObjectCore(MethodTable* mt)
```

Allocates a fixed-size managed object for `mt`.

| Parameter | Description |
| --- | --- |
| `mt` | Target MethodTable pointer. |

**Returns** Allocated managed object reference.

### AllocArrayCore

```csharp
private static object AllocArrayCore(MethodTable* mt, nint numElements)
```

Allocates a single-dimensional array for `mt` with `numElements` items.

| Parameter | Description |
| --- | --- |
| `mt` | Array MethodTable pointer. |
| `numElements` | Non-negative element count. |

**Returns** Allocated array object reference.

### ReinterpretAsObject

```csharp
private static object ReinterpretAsObject(byte* ptr)
```

Reinterprets a raw heap object pointer as a managed [`Object`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Object) reference.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to the object's MethodTable header slot. |

**Returns** Managed object reference.

### ReinterpretAsBytePtr

```csharp
private static byte* ReinterpretAsBytePtr(object obj)
```

Reinterprets a managed [`Object`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Object) reference as a raw byte pointer.

| Parameter | Description |
| --- | --- |
| `obj` | Managed object reference. |

**Returns** Pointer to the object's MethodTable header slot.
