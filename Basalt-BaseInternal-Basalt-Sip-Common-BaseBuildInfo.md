[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.BaseBuildInfo`

**Declared access** `public`

Provides the build-time Base OS release version, commit identity, and anti-rollback floor stamp stamped into Base OS images.

## Public members

### GetOsCommit

```csharp
public static string GetOsCommit()
```

Returns the short build commit identifier, or dev when unspecified.

**Returns** ASCII commit identifier literal.

### GetOsVersion

```csharp
public static string GetOsVersion()
```

Returns the Base OS release version string (1..32 ASCII semver characters).

**Returns** ASCII release version literal.

### GetReleaseStamp

```csharp
public static ulong GetReleaseStamp()
```

Returns the deterministic version-derived OTA anti-rollback floor stamp for this Base OS build.

**Returns** Monotonic unsigned 64-bit release stamp.
