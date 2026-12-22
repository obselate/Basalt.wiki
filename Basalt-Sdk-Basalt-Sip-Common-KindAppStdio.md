[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sip.Common.KindAppStdio`

**Declared access** `public`

Shared 8 KB zero-copy argv, stdin, stdout, and exit-status VMO protocol for foreground native `KindApp` CLI packages (`pkg run`).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `AppStdioMagic` | `ulong` | Leading 8-byte magic validating an initialized 8 KB `KindApp` stdio VMO ("BSLTAPIO"). |
| `StdioVmoBytes` | `ulong` | Fixed byte size of the shared `KindApp` stdio VMO (2 pages = 8 KB). |
| `OffArgc` | `ulong` | Byte offset of the 32-bit argument count inside the stdio VMO header. |
| `OffArgsLen` | `ulong` | Byte offset of the 32-bit serialized argv byte length inside the stdio VMO header. |
| `OffStdinLen` | `ulong` | Byte offset of the 32-bit stdin payload byte length inside the stdio VMO header. |
| `OffStdoutLen` | `ulong` | Byte offset of the 32-bit stdout payload byte length inside the stdio VMO header. |
| `OffExitCode` | `ulong` | Byte offset of the signed 32-bit process exit code inside the stdio VMO header. |
| `OffStatusFlags` | `ulong` | Byte offset of the 32-bit completion status bitmask (bit 0 = clean exit recorded). |
| `OffGrantedCaps` | `ulong` | Byte offset of the 64-bit granted capability bitmask stamped by Supervisor prior to launch. |
| `OffTscHz` | `ulong` | Byte offset of the calibrated 64-bit hardware cycle frequency in Hertz stamped by Supervisor. |
| `OffBootUtcSec` | `ulong` | Byte offset of the initial Unix UTC epoch seconds stamped by Supervisor at app launch. |
| `OffBootUtcTsc` | `ulong` | Byte offset of the monotonic TSC timestamp paired with [`KindAppStdio.OffBootUtcSec`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio). |
| `OffUtcFlags` | `ulong` | Byte offset of the UTC wall-clock source flags bitmask stamped by Supervisor. |
| `OffPlatformExt` | `ulong` | Byte offset of the 128-byte BasaltBootPlatformExt entropy and CPU-feature block stamped by Supervisor. |
| `ArgsOffset` | `ulong` | Byte offset where NUL-separated UTF-8 CLI argument tokens begin (1,024 bytes max). |
| `ArgsMaxBytes` | `uint` | Maximum total bytes of NUL-separated CLI arguments stored at [`KindAppStdio.ArgsOffset`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio). |
| `StdinOffset` | `ulong` | Byte offset where UTF-8 standard input bytes begin (1,792 bytes max). |
| `StdinMaxBytes` | `uint` | Maximum standard input bytes stored at [`KindAppStdio.StdinOffset`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio). |
| `StdoutOffset` | `ulong` | Byte offset where UTF-8 standard output bytes begin (5,120 bytes max). |
| `StdoutMaxBytes` | `uint` | Maximum standard output bytes stored at [`KindAppStdio.StdoutOffset`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio). |
| `StatusFlagExited` | `uint` | Status flag bit indicating the foreground `KindApp` explicitly wrote its exit code before terminating. |

[InitBuffer](#initbuffer) / [AppendArgSlice](#appendargslice) / [AppendArgLiteral](#appendargliteral) / [WriteStdinSlice](#writestdinslice) / [TryGetArg](#trygetarg) / [AppendStdoutByte](#appendstdoutbyte) / [AppendStdoutLiteral](#appendstdoutliteral) / [AppendStdoutMem](#appendstdoutmem) / [ArgEqualsLiteral](#argequalsliteral) / [MarkExited](#markexited)

### InitBuffer

```csharp
public static void InitBuffer(ulong vaddr)
```

Zeroes an 8 KB mapped stdio VMO and writes [`KindAppStdio.AppStdioMagic`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio).

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped writable virtual base address of the 8 KB stdio VMO. |

### AppendArgSlice

```csharp
public static bool AppendArgSlice(ulong vaddr, byte[] src, int off, int len)
```

Appends one UTF-8 argument slice followed by a NUL terminator into the stdio argv region.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped writable virtual base address of the 8 KB stdio VMO. |
| `src` | Source ASCII/UTF-8 byte array. |
| `off` | Starting offset inside `src`. |
| `len` | Byte length of the argument token. |

**Returns** True when the argument fit within [`KindAppStdio.ArgsMaxBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio).

### AppendArgLiteral

```csharp
public static bool AppendArgLiteral(ulong vaddr, string arg)
```

Appends one string literal argument followed by a NUL terminator into the stdio argv region.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped writable virtual base address of the 8 KB stdio VMO. |
| `arg` | Literal argument token. |

**Returns** True when the argument fit within [`KindAppStdio.ArgsMaxBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio).

### WriteStdinSlice

```csharp
public static void WriteStdinSlice(ulong vaddr, byte[] src, int off, int len)
```

Copies up to [`KindAppStdio.StdinMaxBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio) from `src` into the stdio stdin buffer.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped writable virtual base address of the 8 KB stdio VMO. |
| `src` | Source stdin byte array. |
| `off` | Starting offset inside `src`. |
| `len` | Byte length to copy (clamped to [`KindAppStdio.StdinMaxBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-KindAppStdio)). |

### TryGetArg

```csharp
public static bool TryGetArg(
    ulong vaddr,
    uint argIndex,
    out ulong outAddr,
    out uint outLen
)
```

Resolves the mapped address and byte length of zero-based CLI argument `argIndex`.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped readable virtual base address of the 8 KB stdio VMO. |
| `argIndex` | Zero-based argument index. |
| `outAddr` | Receives the mapped virtual address of the argument bytes. |
| `outLen` | Receives the byte length of the argument excluding its NUL terminator. |

**Returns** True when `argIndex` exists within the serialized argv region.

### AppendStdoutByte

```csharp
public static void AppendStdoutByte(ulong vaddr, byte b)
```

Appends one byte to the stdout buffer inside `vaddr` if space remains.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped writable virtual base address of the 8 KB stdio VMO. |
| `b` | Byte to append. |

### AppendStdoutLiteral

```csharp
public static void AppendStdoutLiteral(ulong vaddr, string text)
```

Appends an ASCII string literal to the stdout buffer inside `vaddr`.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped writable virtual base address of the 8 KB stdio VMO. |
| `text` | ASCII string literal to append. |

### AppendStdoutMem

```csharp
public static void AppendStdoutMem(ulong vaddr, ulong srcAddr, uint len)
```

Appends `len` bytes from mapped virtual memory `srcAddr` to stdout.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped writable virtual base address of the 8 KB stdio VMO. |
| `srcAddr` | Readable virtual source address. |
| `len` | Byte length to append. |

### ArgEqualsLiteral

```csharp
public static bool ArgEqualsLiteral(ulong argAddr, uint argLen, string lit)
```

Compares a mapped argument byte range against an ASCII string literal for exact byte equality.

| Parameter | Description |
| --- | --- |
| `argAddr` | Mapped virtual address of the argument bytes. |
| `argLen` | Byte length of the argument. |
| `lit` | Expected ASCII string literal. |

**Returns** True when lengths and all bytes match.

### MarkExited

```csharp
public static void MarkExited(ulong vaddr, int exitCode)
```

Records the `KindApp` exit code and completion flag and issues a full memory fence.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped writable virtual base address of the 8 KB stdio VMO. |
| `exitCode` | Signed 32-bit process exit code (0 indicates success). |
