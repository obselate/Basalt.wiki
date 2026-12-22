[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.ObsoleteAttribute`

**Declared access** `public`

Marks a program element as obsolete.

## Public members

### Constructor

```csharp
public ObsoleteAttribute()
```

Initializes a new instance of [`ObsoleteAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-ObsoleteAttribute) with default settings.

### Constructor (2)

```csharp
public ObsoleteAttribute(string message)
```

Initializes a new instance of [`ObsoleteAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-ObsoleteAttribute) with a diagnostic message.

| Parameter | Description |
| --- | --- |
| `message` | The diagnostic message describing the deprecation. |

### Constructor (3)

```csharp
public ObsoleteAttribute(string message, bool error)
```

Initializes a new instance of [`ObsoleteAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-ObsoleteAttribute) with a message and error flag.

| Parameter | Description |
| --- | --- |
| `message` | The diagnostic message describing the deprecation. |
| `error` | True to treat usage as a compilation error. |
