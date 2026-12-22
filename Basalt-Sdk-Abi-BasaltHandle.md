[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.BasaltHandle`

**Declared access** `public`

Opaque value-type wrapper for a packed 64-bit generational Basalt capability handle.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `IsValid` | `bool` | `get` | Gets a value indicating whether this handle is non-zero. |

| Field | Type | Description |
| --- | --- | --- |
| `Invalid` | `BasaltHandle` | Null handle sentinel representing no kernel object. |
| `RawValue` | `ulong` | Packed 64-bit kernel capability handle value. |

### Constructor

```csharp
public BasaltHandle(ulong rawValue)
```

Initializes a capability handle wrapper from its packed 64-bit kernel representation.

| Parameter | Description |
| --- | --- |
| `rawValue` | Packed 64-bit capability handle. |
