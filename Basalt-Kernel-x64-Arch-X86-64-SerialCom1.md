[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.SerialCom1`

**Declared access** `internal`

Provides polled 115200 8N1 diagnostic serial output over PC COM1 (0x3F8) serialized by a rank-5 spinlock.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `IsPresent` | `bool` | True when a responsive 16550-compatible COM1 UART was detected during early initialization. |
| `SerialLock` | `TicketSpinLock` | Innermost rank-5 IRQ-safe ticket spinlock serializing COM1 and telemetry lines across cores. |

[Initialize](#initialize) / [WriteByteUnlocked](#writebyteunlocked) / [WriteUnlocked](#writeunlocked) / [WriteHexUnlocked](#writehexunlocked) / [WriteDecUnlocked](#writedecunlocked) / [WriteByte](#writebyte) / [Write](#write) / [WriteLine](#writeline) / [WriteLineUnlocked](#writelineunlocked) / [WriteHex](#writehex) / [WriteAsciiBuffer](#writeasciibuffer) / [TryReadByte](#tryreadbyte) / [WriteDec](#writedec)

### Initialize

```csharp
internal static void Initialize()
```

Detects COM1 UART presence and configures 115200 baud, 8 data bits, no parity, 1 stop bit, with FIFO enabled.

### WriteByteUnlocked

```csharp
internal static void WriteByteUnlocked(byte value)
```

Waits until the UART transmit holding register is empty and writes one byte without acquiring [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `value` | Raw byte to transmit. |

### WriteUnlocked

```csharp
internal static void WriteUnlocked(string text)
```

Writes an ASCII-compatible string to COM1 without acquiring [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1), expanding LF to CRLF.

| Parameter | Description |
| --- | --- |
| `text` | The text string to emit. |

### WriteHexUnlocked

```csharp
internal static void WriteHexUnlocked(ulong value)
```

Writes a 64-bit unsigned integer as 0x followed by 16 uppercase hex digits without acquiring [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `value` | The value to format. |

### WriteDecUnlocked

```csharp
internal static void WriteDecUnlocked(ulong value)
```

Writes a 64-bit unsigned integer formatted in base 10 without acquiring [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `value` | The value to format. |

### WriteByte

```csharp
internal static void WriteByte(byte value)
```

Writes a single byte to COM1 under [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `value` | Raw byte to transmit. |

### Write

```csharp
internal static void Write(string text)
```

Writes an ASCII-compatible string to COM1 under [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `text` | The text string to emit. |

### WriteLine

```csharp
internal static void WriteLine(string text)
```

Writes a string followed by CRLF to COM1 atomically under [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `text` | The line text to emit. |

### WriteLineUnlocked

```csharp
internal static void WriteLineUnlocked(string text)
```

Writes a string followed by CRLF to COM1 without locking, reserved for panic paths.

| Parameter | Description |
| --- | --- |
| `text` | The line text to emit. |

### WriteHex

```csharp
internal static void WriteHex(ulong value)
```

Writes a 64-bit unsigned integer formatted as 0x followed by 16 uppercase hex digits under [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `value` | The value to format. |

### WriteAsciiBuffer

```csharp
internal static void WriteAsciiBuffer(byte* data, int length)
```

Writes a raw ASCII byte buffer to COM1 atomically under [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1), expanding LF to CRLF.

| Parameter | Description |
| --- | --- |
| `data` | Pointer to the ASCII byte buffer. |
| `length` | Number of bytes to emit. |

### TryReadByte

```csharp
internal static bool TryReadByte(out byte value)
```

Attempts a non-blocking single-byte read from COM1 under [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `value` | Receives the received byte on success, or 0 when the RX FIFO is empty. |

**Returns** True when a byte was dequeued from COM1.

### WriteDec

```csharp
internal static void WriteDec(ulong value)
```

Writes a 64-bit unsigned integer formatted in base 10 under [`SerialCom1.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-SerialCom1).

| Parameter | Description |
| --- | --- |
| `value` | The value to format. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `Com1Base` | `ushort` | Base I/O port address for COM1 UART. |
| `MaxTxPollSpins` | `uint` | Maximum LSR transmit-ready spin iterations before abandoning a stalled UART. |
