[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.HidDriverBridge`

**Declared access** `public`

Wraps Basalt `HID.IN` event injection (`HidOpInjectEvent`) so non-USB input drivers emit keyboard and pointer events cleanly.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `IsConnected` | `bool` | `get` | Gets a value indicating whether the bridge holds an active `HID.IN` session. |

[Connect](#connect) / [EmitKey](#emitkey) / [EmitWheel](#emitwheel) / [EmitMotion](#emitmotion) / [EmitButtons](#emitbuttons) / [Dispose](#dispose)

### Connect

```csharp
public static int Connect(ServiceSession directory, out HidDriverBridge bridge)
```

Connects to `HID.IN` via `directory` (requires `usb.hid` package capability).

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `bridge` | Receives the connected [`HidDriverBridge`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-HidDriverBridge) on success, or null. |

**Returns** Signed RPC status code (0 on success).

### EmitKey

```csharp
public int EmitKey(uint keyCode, uint modifiers, bool isRelease)
```

Injects one keyboard press or release event into `HID.IN`.

| Parameter | Description |
| --- | --- |
| `keyCode` | ASCII character or `InputNetworkProtocol.Key*` special key code. |
| `modifiers` | Modifier bitmask (`ModShift`, `ModCtrl`, `ModAlt`, `ModSuper`). |
| `isRelease` | True for key release, false for key press. |

**Returns** Signed RPC status code (0 on success).

### EmitWheel

```csharp
public int EmitWheel(int wheelX, int wheelY)
```

Injects signed pointer scroll wheel deltas `(wheelX, wheelY)` into `HID.IN`.

| Parameter | Description |
| --- | --- |
| `wheelX` | Signed horizontal wheel delta. |
| `wheelY` | Signed vertical wheel delta. |

**Returns** Signed RPC status code (0 on success).

### EmitMotion

```csharp
public int EmitMotion(int dx, int dy)
```

Injects relative pointer motion `(dx, dy)` into `HID.IN`.

| Parameter | Description |
| --- | --- |
| `dx` | Signed horizontal delta. |
| `dy` | Signed vertical delta. |

**Returns** Signed RPC status code (0 on success).

### EmitButtons

```csharp
public int EmitButtons(uint buttonMask)
```

Injects an absolute pointer button state bitmask into `HID.IN`.

| Parameter | Description |
| --- | --- |
| `buttonMask` | Button state bitmask (`bit 0` = primary, `bit 1` = secondary). |

**Returns** Signed RPC status code (0 on success).

### Dispose

```csharp
public void Dispose()
```

Closes the owned `HID.IN` session.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_session` | `ServiceSession` | Connected `HID.IN` client session. |
| `_ownsSession` | `bool` | True when disposing also disposes [`HidDriverBridge._session`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-HidDriverBridge). |

### Constructor

```csharp
private HidDriverBridge(ServiceSession session, bool ownsSession)
```

Initializes a new `HID.IN` event injection bridge.

| Parameter | Description |
| --- | --- |
| `session` | Connected `HID.IN` session. |
| `ownsSession` | True to dispose `session` on teardown. |
