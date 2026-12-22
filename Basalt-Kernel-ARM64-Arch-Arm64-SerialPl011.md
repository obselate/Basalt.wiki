[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.SerialPl011`

**Declared access** `internal`

Provides lock-ordered PL011 and SBSA UART serial telemetry output for ARM64 systems.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `DefaultPl011BasePhys` | `ulong` | Default PL011 physical base address on QEMU virt when ACPI SPCR is not yet parsed. |
| `SerialLock` | `TicketSpinLock` | SMP-safe ticket spinlock serializing telemetry lines across ARM64 cores. |
| `IsPresent` | `bool` | True when a valid PL011/SBSA UART base address is active. |
| `UartBasePhys` | `ulong` | 4 KB-aligned physical base address of the active PL011 UART. |

[Initialize](#initialize) / [AdoptSpcrBase](#adoptspcrbase) / [WriteByteUnlocked](#writebyteunlocked) / [WriteUnlocked](#writeunlocked) / [WriteLineUnlocked](#writelineunlocked) / [WriteHexUnlocked](#writehexunlocked) / [WriteDecUnlocked](#writedecunlocked) / [Write](#write) / [WriteLine](#writeline) / [WriteHex](#writehex) / [WriteDec](#writedec) / [WriteAsciiBuffer](#writeasciibuffer) / [TryReadByte](#tryreadbyte)

### Initialize

```csharp
internal static void Initialize()
```

Initializes the default PL011 UART for early boot telemetry.

### AdoptSpcrBase

```csharp
internal static void AdoptSpcrBase(ulong basePhys)
```

Switches the active PL011 UART base address after ACPI SPCR discovery.

| Parameter | Description |
| --- | --- |
| `basePhys` | 4 KB-aligned physical base address reported by ACPI SPCR. |

### WriteByteUnlocked

```csharp
internal static void WriteByteUnlocked(byte value)
```

Writes one byte directly to the PL011 TX FIFO while holding [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011).

| Parameter | Description |
| --- | --- |
| `value` | Byte to transmit. |

### WriteUnlocked

```csharp
internal static void WriteUnlocked(string text)
```

Writes an ASCII string without acquiring [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011).

| Parameter | Description |
| --- | --- |
| `text` | ASCII string to transmit. |

### WriteLineUnlocked

```csharp
internal static void WriteLineUnlocked(string text)
```

Writes an ASCII line terminated by CRLF without acquiring [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011).

| Parameter | Description |
| --- | --- |
| `text` | ASCII line to transmit. |

### WriteHexUnlocked

```csharp
internal static void WriteHexUnlocked(ulong value)
```

Writes a 64-bit unsigned integer in uppercase hexadecimal with 0x prefix without acquiring [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011).

| Parameter | Description |
| --- | --- |
| `value` | 64-bit unsigned integer. |

### WriteDecUnlocked

```csharp
internal static void WriteDecUnlocked(ulong value)
```

Writes a 64-bit unsigned integer in base 10 without acquiring [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011).

| Parameter | Description |
| --- | --- |
| `value` | 64-bit unsigned integer. |

### Write

```csharp
internal static void Write(string text)
```

Acquires [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011) and writes an ASCII string.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string to transmit. |

### WriteLine

```csharp
internal static void WriteLine(string text)
```

Acquires [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011) and writes an ASCII line terminated by CRLF.

| Parameter | Description |
| --- | --- |
| `text` | ASCII string line. |

### WriteHex

```csharp
internal static void WriteHex(ulong value)
```

Acquires [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011) and writes a 64-bit unsigned hexadecimal integer.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit unsigned integer. |

### WriteDec

```csharp
internal static void WriteDec(ulong value)
```

Acquires [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011) and writes a 64-bit unsigned decimal integer.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit unsigned integer. |

### WriteAsciiBuffer

```csharp
internal static void WriteAsciiBuffer(byte* buffer, int length)
```

Acquires [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011) and writes a raw ASCII byte buffer.

| Parameter | Description |
| --- | --- |
| `buffer` | Pointer to ASCII bytes. |
| `length` | Number of bytes to transmit. |

### TryReadByte

```csharp
internal static bool TryReadByte(out byte value)
```

Attempts a non-blocking single-byte read from the PL011 RX FIFO under [`SerialPl011.SerialLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-SerialPl011).

| Parameter | Description |
| --- | --- |
| `value` | Receives the dequeued byte on success, or 0 when the RX FIFO is empty. |

**Returns** True when a byte was dequeued from the PL011 UART.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `RegDr` | `ulong` | PL011 Data Register offset. |
| `RegFr` | `ulong` | PL011 Flag Register offset. |
| `RegCr` | `ulong` | PL011 Control Register offset. |
| `FlagRxEmpty` | `uint` | PL011 Flag Register bit 4 indicating RX FIFO empty. |
| `FlagTxFull` | `uint` | PL011 Flag Register bit 5 indicating TX FIFO full. |
