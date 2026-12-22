[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.FileFormatInspector`

**Declared access** `public`

Deterministic file format classifier inspecting actual magic headers and UTF-8 byte structure rather than trusting filename extensions.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `FormatBinary` | `uint` | Format code for unrecognized non-UTF-8 binary data. |
| `FormatBpkg` | `uint` | Format code for a signed Basalt `.bpkg` bundle ("BSLTBPKG"). |
| `FormatElf64Arm64` | `uint` | Format code for a 64-bit ARM64 ELF executable. |
| `FormatElf64Shared` | `uint` | Format code for a 64-bit ELF shared object library. |
| `FormatElf64X64` | `uint` | Format code for a 64-bit x86_64 ELF executable. |
| `FormatEmpty` | `uint` | Format code for a zero-byte file. |
| `FormatJpeg` | `uint` | Format code for a JPEG image. |
| `FormatPdf` | `uint` | Format code for a PDF document. |
| `FormatPe64Arm64` | `uint` | Format code for a 64-bit ARM64 PE32+ executable. |
| `FormatPe64Dll` | `uint` | Format code for a 64-bit PE32+ dynamic library (DLL). |
| `FormatPe64X64` | `uint` | Format code for a 64-bit x86_64 PE32+ executable. |
| `FormatPng` | `uint` | Format code for a PNG image. |
| `FormatQoi` | `uint` | Format code for a QOI image. |
| `FormatSqlite` | `uint` | Format code for a SQLite 3 database. |
| `FormatUtf8Text` | `uint` | Format code for validated UTF-8 plain text. |
| `FormatWasm` | `uint` | Format code for a WebAssembly binary module. |
| `FormatZip` | `uint` | Format code for a ZIP archive. |
| `FormatZstd` | `uint` | Format code for a Zstandard compressed stream. |

[Classify](#classify) / [DefaultHandler](#defaulthandler) / [FormatLabel](#formatlabel) / [IsTextFormat](#istextformat) / [VerifySelfTest](#verifyselftest)

### Classify

```csharp
public static uint Classify(ulong bufAddr, ulong sampleLen, ulong totalBytes)
```

Classifies a file from its leading mapped bytes (&lt;paramref name="bufAddr"/&gt;, &lt;paramref name="sampleLen"/&gt;) and total size.

| Parameter | Description |
| --- | --- |
| `bufAddr` | Mapped readable virtual base address of the leading file sample (up to 4 KB). |
| `sampleLen` | Valid leading sample byte count mapped at &lt;paramref name="bufAddr"/&gt;. |
| `totalBytes` | Total file size in bytes. |

**Returns** One of the Format\* constants.

### DefaultHandler

```csharp
public static string DefaultHandler(uint code)
```

Returns the Base OS or optional package handler recommendation for &lt;paramref name="code"/&gt;.

| Parameter | Description |
| --- | --- |
| `code` | Format code returned by &lt;see cref="Classify"/&gt;. |

**Returns** Concise handler hint string.

### FormatLabel

```csharp
public static string FormatLabel(uint code)
```

Returns a concise human-readable format label for &lt;paramref name="code"/&gt;.

| Parameter | Description |
| --- | --- |
| `code` | Format code returned by &lt;see cref="Classify"/&gt;. |

**Returns** Descriptive format string.

### IsTextFormat

```csharp
public static bool IsTextFormat(uint code)
```

Returns true when &lt;paramref name="code"/&gt; is human-readable UTF-8 text or empty.

| Parameter | Description |
| --- | --- |
| `code` | Format code returned by &lt;see cref="Classify"/&gt;. |

**Returns** True when safe to display directly as terminal text.

### VerifySelfTest

```csharp
public static bool VerifySelfTest(ulong scratchVaddr)
```

Runs deterministic self-verification across BPKG, ELF64, PE32+, PNG, UTF-8 text, and raw binary headers using &lt;paramref name="scratchVaddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `scratchVaddr` | Mapped writable 4 KB Ring-3 scratch page. |

**Returns** True when every format header classification matches expected outputs.

## Private members

### IsValidUtf8Text

```csharp
private static bool IsValidUtf8Text(ulong bufAddr, ulong sampleLen)
```

Validates that all sampled bytes are well-formed UTF-8 without NUL or binary control bytes.

| Parameter | Description |
| --- | --- |
| `bufAddr` | Readable virtual base address. |
| `sampleLen` | Byte length to inspect. |

**Returns** True when the sample is clean UTF-8 text.
