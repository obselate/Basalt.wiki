[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.RootSystemConsole`

**Declared access** `public`

Zero-allocation Ring-3 root serial telemetry and kernel audit command client backed by the root control VMO.

## Public members

[BeginEvent](#beginevent) / [EmitCurrentAuditEvent](#emitcurrentauditevent) / [EndEvent](#endevent) / [FieldDec](#fielddec) / [FieldHex](#fieldhex) / [Flush](#flush) / [Init](#init) / [ReadSnapshotSlot](#readsnapshotslot) / [RenderHardwareCompatQrCard](#renderhardwarecompatqrcard) / [RequestAudit](#requestaudit) / [RequestHalt](#requesthalt) / [WriteLine](#writeline)

### BeginEvent

```csharp
public static void BeginEvent(string stage, string gate, string status)
```

Starts a structured @EVENT telemetry record.

| Parameter | Description |
| --- | --- |
| `stage` | Logical check or boot stage identifier. |
| `gate` | Specific gate identifier within the stage. |
| `status` | Gate status token (pass or fail). |

### EmitCurrentAuditEvent

```csharp
public static void EmitCurrentAuditEvent(string stage, string gate)
```

Emits a structured double-entry audit @EVENT record from the latest control VMO snapshot.

| Parameter | Description |
| --- | --- |
| `stage` | Logical stage name. |
| `gate` | Gate name (for example audit or audit_baseline). |

### EndEvent

```csharp
public static void EndEvent()
```

Terminates and flushes the active @EVENT line with CRLF.

### FieldDec

```csharp
public static void FieldDec(string key, ulong val)
```

Appends a space-delimited decimal key=value field to the active @EVENT line.

| Parameter | Description |
| --- | --- |
| `key` | Field name. |
| `val` | Unsigned 64-bit decimal value. |

### FieldHex

```csharp
public static void FieldHex(string key, ulong val)
```

Appends a space-delimited 16-digit uppercase 0x-prefixed hexadecimal key=value field to the active @EVENT line.

| Parameter | Description |
| --- | --- |
| `key` | Field name. |
| `val` | Unsigned 64-bit hexadecimal value. |

### Flush

```csharp
public static void Flush()
```

Flushes any buffered ASCII bytes to COM1 serial through Ring-0 system command 4.

### Init

```csharp
public static void Init(ulong serviceEp, ulong resultVaddr)
```

Initializes the root system console with the kernel service endpoint and control VMO base address.

| Parameter | Description |
| --- | --- |
| `serviceEp` | Root task service channel endpoint handle. |
| `resultVaddr` | Virtual base address of the 4 KB root control VMO. |

### ReadSnapshotSlot

```csharp
public static ulong ReadSnapshotSlot(ulong slotIndex)
```

Reads one 64-bit word from the most recent Ring-0 audit snapshot (slot indices 49 through 66).

| Parameter | Description |
| --- | --- |
| `slotIndex` | Control VMO 64-bit word index (49..66). |

**Returns** Value stored at the requested control VMO word index.

### RenderHardwareCompatQrCard

```csharp
public static void RenderHardwareCompatQrCard(
    ulong compatFlags,
    ulong verifiedImages
)
```

Requests Ring-0 to render the HiDPI Hardware Compatibility Summary card and scannable Version-4 QR code on GOP.

| Parameter | Description |
| --- | --- |
| `compatFlags` | Bitmask of verified hardware probes. |
| `verifiedImages` | Count of verified staged Base OS PE32+ images. |

### RequestAudit

```csharp
public static bool RequestAudit()
```

Requests a live Ring-0 KernelAudit.VerifyAll snapshot into control VMO slots 49 through 66.

**Returns** True when the Ring-0 double-entry audit passed with zero violations and zero frame delta.

### RequestHalt

```csharp
public static void RequestHalt(ulong failCode)
```

Requests a clean or failure Ring-0 system halt (QEMU exit 33 on 0, exit 67 on non-zero) and never returns.

| Parameter | Description |
| --- | --- |
| `failCode` | Zero for clean pass exit, or non-zero for failure exit. |

### WriteLine

```csharp
public static void WriteLine(string line)
```

Emits a plain ASCII line followed by CRLF to COM1 serial.

| Parameter | Description |
| --- | --- |
| `line` | ASCII text line to emit. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxFlushBytes` | `ulong` | Maximum ASCII bytes written per Ring-0 serial command flush. |
| `ScratchDigitsOffset` | `ulong` | Byte offset of the 32-byte temporary decimal digit scratch buffer inside the 4 KB root control VMO. |
| `SerialBufOffset` | `ulong` | Byte offset of the 1024-byte ASCII serial log staging buffer inside the 4 KB root control VMO. |
| `_pos` | `ulong` | Current byte cursor inside the serial staging buffer. |
| `_resultVaddr` | `ulong` | Virtual base address of the 4 KB root control and telemetry VMO. |
| `_serviceEp` | `ulong` | Root task service channel endpoint paired with the Ring-0 BSP service loop. |

### AppendByte

```csharp
private static void AppendByte(byte ch)
```

Appends one ASCII byte into the control VMO serial buffer, auto-flushing if full.

| Parameter | Description |
| --- | --- |
| `ch` | ASCII byte value. |

### AppendDec

```csharp
private static void AppendDec(ulong val)
```

Formats an unsigned 64-bit integer in base 10 into the serial staging buffer.

| Parameter | Description |
| --- | --- |
| `val` | Value to format. |

### AppendHex64

```csharp
private static void AppendHex64(ulong val)
```

Formats an unsigned 64-bit integer as 16 uppercase hexadecimal digits.

| Parameter | Description |
| --- | --- |
| `val` | Value to format. |

### AppendLiteral

```csharp
private static void AppendLiteral(string lit)
```

Appends an ASCII literal string into the control VMO serial buffer without heap allocation.

| Parameter | Description |
| --- | --- |
| `lit` | Literal string to write. |
