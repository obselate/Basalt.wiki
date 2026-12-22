[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltApp`

**Declared access** `public`

High-level foreground `KindApp` bootstrap context exposing argv, stdin, stdout, `SUP.DIR`, scoped `/apps/<id>` storage, and clean exit status reporting.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `GrantedCapabilities` | `PackageCapability` | `get` | Gets the granted package capability bitmask stamped by Supervisor. |
| `TscHz` | `ulong` | `get` | Gets the calibrated platform hardware cycle frequency in Hertz. |
| `ArgCount` | `int` | `get` | Gets the number of CLI arguments passed to this `KindApp` invocation. |
| `StdinLength` | `int` | `get` | Gets the byte length of the standard input payload supplied to this `KindApp`. |
| `Directory` | `ServiceSession` | `get` | Gets the connected capability-pinned `SUP.DIR` directory session. |
| `AppFs` | `BasaltFs` | `get` | Gets the optional scoped `/apps/<id>` filesystem client when `storage.app` is granted, or null. |

[TryAttachCurrent](#tryattachcurrent) / [TryAttach](#tryattach) / [TryGetArg](#trygetarg) / [ArgEquals](#argequals) / [ReadStdin](#readstdin) / [Write](#write) / [Write (2)](#write-2) / [WriteLine](#writeline) / [WriteUInt64](#writeuint64) / [OpenPackageRootFs](#openpackagerootfs) / [Exit](#exit) / [Dispose](#dispose)

### TryAttachCurrent

```csharp
public static bool TryAttachCurrent(out BasaltApp app)
```

Performs the standard Supervisor `KindApp` bootstrap handshake on the current task's initial bootstrap endpoint.

| Parameter | Description |
| --- | --- |
| `app` | Receives the initialized [`BasaltApp`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltApp) instance on success, or null on failure. |

**Returns** True when the bootstrap handshake succeeded and the 8 KB `KindAppStdio` magic matched.

### TryAttach

```csharp
public static bool TryAttach(ulong ctrlEp, out BasaltApp app)
```

Performs the standard Supervisor `KindApp` bootstrap handshake on `ctrlEp`.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Bootstrap control endpoint handle passed to `SipMain`. |
| `app` | Receives the initialized [`BasaltApp`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltApp) instance on success, or null on failure. |

**Returns** True when the bootstrap handshake succeeded and the 8 KB `KindAppStdio` magic matched.

### TryGetArg

```csharp
public bool TryGetArg(int index, Span<byte> destination, out int bytesWritten)
```

Copies the UTF-8 bytes of CLI argument `index` into `destination`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based argument index. |
| `destination` | Target span receiving argument bytes. |
| `bytesWritten` | Receives the exact byte length written. |

**Returns** True when the argument exists and fit inside `destination`.

### ArgEquals

```csharp
public bool ArgEquals(int index, string expected)
```

Compares CLI argument `index` against an exact ASCII string literal.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based argument index. |
| `expected` | Expected ASCII literal. |

**Returns** True when the argument exists and matches `expected`.

### ReadStdin

```csharp
public int ReadStdin(Span<byte> destination)
```

Copies standard input bytes into `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable byte span. |

**Returns** Exact number of stdin bytes copied.

### Write

```csharp
public void Write(string text)
```

Appends an ASCII string literal to standard output.

| Parameter | Description |
| --- | --- |
| `text` | ASCII text to write. |

### Write (2)

```csharp
public void Write(ReadOnlySpan<byte> utf8)
```

Appends a UTF-8 byte span to standard output.

| Parameter | Description |
| --- | --- |
| `utf8` | UTF-8 bytes to write. |

### WriteLine

```csharp
public void WriteLine(string text)
```

Appends an ASCII string literal followed by a newline (`\n`) to standard output.

| Parameter | Description |
| --- | --- |
| `text` | ASCII line text. |

### WriteUInt64

```csharp
public void WriteUInt64(ulong value)
```

Appends an unsigned 64-bit decimal integer to standard output.

| Parameter | Description |
| --- | --- |
| `value` | Unsigned value to format. |

### OpenPackageRootFs

```csharp
public int OpenPackageRootFs(out BasaltFs packageFs)
```

Opens a read-only `FS.ROOT` client rooted at this package's `/pkgs/<id>/` installation directory.

| Parameter | Description |
| --- | --- |
| `packageFs` | Receives the connected read-only [`BasaltFs`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltFs) client on success, or null. |

**Returns** Signed RPC status code (0 on success).

### Exit

```csharp
public void Exit(int exitCode)
```

Stamps `exitCode` into the shared stdio VMO and signals completion.

| Parameter | Description |
| --- | --- |
| `exitCode` | Signed process exit code (0 indicates success). |

### Dispose

```csharp
public void Dispose()
```

Ensures an exit status is recorded, closes all owned sessions, and unmaps/revokes bootstrap VMOs.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_ctrlEp` | `ulong` | Bootstrap control endpoint handle in child slot 0. |
| `_stdioVmo` | `ulong` | Owned 8 KB shared `KindAppStdio` VMO handle. |
| `_stdioAddr` | `ulong` | Mapped virtual address of the 8 KB `KindAppStdio` VMO. |
| `_dirRingVmo` | `ulong` | Owned 4 KB `SUP.DIR` ring VMO handle. |
| `_dirRingAddr` | `ulong` | Mapped virtual address of the 4 KB `SUP.DIR` session ring. |
| `_appFsRingVmo` | `ulong` | Owned 4 KB scoped `/apps/<id>` ring VMO handle, or 0. |
| `_appFsRingAddr` | `ulong` | Mapped virtual address of the 4 KB scoped `/apps/<id>` session ring, or 0. |
| `_directory` | `ServiceSession` | Connected `SUP.DIR` service session. |
| `_appFs` | `BasaltFs` | Optional connected scoped `/apps/<id>` filesystem client. |
| `_exited` | `bool` | True once [`BasaltApp.Exit`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltApp#exit) has stamped the exit code into the stdio VMO. |

### Constructor

```csharp
private BasaltApp(
    ulong ctrlEp,
    ulong stdioVmo,
    ulong stdioAddr,
    ulong dirRingVmo,
    ulong dirRingAddr,
    ServiceSession directory,
    ulong appFsRingVmo,
    ulong appFsRingAddr,
    BasaltFs appFs,
    PackageCapability grantedCaps,
    ulong tscHz
)
```

Initializes an attached `KindApp` runtime instance.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Bootstrap control endpoint handle. |
| `stdioVmo` | Mapped 8 KB `KindAppStdio` VMO handle. |
| `stdioAddr` | Mapped virtual base of `stdioVmo`. |
| `dirRingVmo` | Mapped 4 KB `SUP.DIR` ring VMO handle. |
| `dirRingAddr` | Mapped virtual base of `dirRingVmo`. |
| `directory` | Attached `SUP.DIR` service session. |
| `appFsRingVmo` | Optional mapped 4 KB `/apps/<id>` ring VMO handle. |
| `appFsRingAddr` | Optional mapped virtual base of `appFsRingVmo`. |
| `appFs` | Optional scoped `/apps/<id>` filesystem facade. |
| `grantedCaps` | Granted package capability bitmask. |
| `tscHz` | Calibrated platform TSC frequency in Hertz. |

### CleanupBootstrapHandles

```csharp
private static void CleanupBootstrapHandles(
    ulong stdioVmo,
    ulong stdioAddr,
    ulong dirEp,
    ulong dirRingVmo,
    ulong dirAddr,
    ulong appFsEp,
    ulong appFsRingVmo,
    ulong appFsAddr
)
```

Cleans up partial bootstrap handles if [`BasaltApp.TryAttach`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltApp#tryattach) fails partway through.

| Parameter | Description |
| --- | --- |
| `stdioVmo` | Stdio VMO handle. |
| `stdioAddr` | Mapped stdio virtual address, or 0. |
| `dirEp` | Directory endpoint handle. |
| `dirRingVmo` | Directory ring VMO handle. |
| `dirAddr` | Mapped directory ring address, or 0. |
| `appFsEp` | App FS endpoint handle, or 0. |
| `appFsRingVmo` | App FS ring VMO handle, or 0. |
| `appFsAddr` | Mapped App FS ring address, or 0. |
