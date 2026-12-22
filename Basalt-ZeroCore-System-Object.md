[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Object`

**Declared access** `public`

Root base class of all managed and value types in the minimal Ring-0 core library.

## Public members

### Constructor

```csharp
public Object()
```

Initializes a new instance of the [`Object`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Object) class.

### Equals

```csharp
public bool Equals(object obj)
```

Determines whether the specified object reference equals this instance.

| Parameter | Description |
| --- | --- |
| `obj` | Object to compare against. |

**Returns** True when both references point to the same object.

### GetHashCode

```csharp
public int GetHashCode()
```

Returns a deterministic hash code for this instance.

**Returns** Default zero hash code unless overridden by a derived type.

### ToString

```csharp
public string ToString()
```

Returns a string representation of this instance.

**Returns** Empty string unless overridden by a derived type.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `m_pEEType` | `MethodTable*` | Runtime MethodTable header pointer stored at offset 0 of every NativeAOT heap object. |

### GetMethodTable

```csharp
internal MethodTable* GetMethodTable()
```

Returns the runtime MethodTable pointer stored in this object's header slot.

**Returns** Pointer to the object's MethodTable header.

### SetMethodTable

```csharp
internal void SetMethodTable(MethodTable* mt)
```

Initializes the runtime MethodTable pointer in this object's header slot.

| Parameter | Description |
| --- | --- |
| `mt` | Target MethodTable pointer. |
