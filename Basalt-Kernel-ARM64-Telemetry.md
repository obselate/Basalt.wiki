[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Telemetry`

**Declared access** `internal`

Emits atomic machine-parseable key-value telemetry records over the active architecture serial UART.

## Internal members

[Begin](#begin) / [FieldDec](#fielddec) / [FieldHex](#fieldhex) / [FieldStr](#fieldstr) / [End](#end) / [EmitAudit](#emitaudit)

### Begin

```csharp
internal static void Begin(string stage, string gate, string status)
```

Acquires the serial telemetry spinlock and starts a structured telemetry line.

| Parameter | Description |
| --- | --- |
| `stage` | Logical stage identifier such as boot, early_boot, or memory_caps. |
| `gate` | Specific verification gate or checkpoint name. |
| `status` | Outcome tag, normally pass or fail. |

### FieldDec

```csharp
internal static void FieldDec(string key, ulong value)
```

Appends a decimal key-value field to the currently locked telemetry line.

| Parameter | Description |
| --- | --- |
| `key` | Field name. |
| `value` | Unsigned 64-bit decimal value. |

### FieldHex

```csharp
internal static void FieldHex(string key, ulong value)
```

Appends a hexadecimal key-value field to the currently locked telemetry line.

| Parameter | Description |
| --- | --- |
| `key` | Field name. |
| `value` | Unsigned 64-bit hexadecimal value. |

### FieldStr

```csharp
internal static void FieldStr(string key, string value)
```

Appends a string key-value field to the currently locked telemetry line.

| Parameter | Description |
| --- | --- |
| `key` | Field name. |
| `value` | String field value without spaces. |

### End

```csharp
internal static void End()
```

Terminates the telemetry line with CRLF and releases the serial telemetry spinlock.

### EmitAudit

```csharp
internal static void EmitAudit(string stage, string gate, in AuditReport report)
```

Emits a complete structured event for a double-entry kernel audit report.

| Parameter | Description |
| --- | --- |
| `stage` | Logical stage name. |
| `gate` | Audit checkpoint name. |
| `report` | Audit report produced by [`KernelAudit.VerifyAll`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-KernelAudit#verifyall). |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_activeToken` | `SpinLockToken` | Lock token held between [`Telemetry.Begin`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Telemetry#begin) and [`Telemetry.End`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Telemetry#end) for atomic line output. |
| `_activeLocked` | `bool` | True while the serial telemetry spinlock is held for the current telemetry line. |
