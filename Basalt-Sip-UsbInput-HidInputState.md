[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.UsbInput](https://github.com/obselate/Basalt/wiki/Basalt-Sip-UsbInput)

# `Basalt.Sip.UsbInput.HidInputState`

**Declared access** `public`

Shared unified keyboard and pointer event state aggregated across all PCIe xHCI controllers, USB hubs, and injected Ring-3 input driver packages.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ActiveKeymap` | `uint` | Active keyboard layout identifier (`KeyboardLayouts.LayoutUs`..`LayoutDvorak`). |
| `CurrentButtons` | `uint` | Latest aggregated pointer button bitmask. |
| `CursorX` | `uint` | Current clamped pointer X coordinate in desktop pixels. |
| `CursorY` | `uint` | Current clamped pointer Y coordinate in desktop pixels. |
| `EnumeratedMask` | `uint` | Bitmask of enumerated USB device classes (bit 0 = keyboard, bit 1 = mouse, bit 2 = USB mass storage, bit 3 = USB hub). |
| `IrqCount` | `ulong` | Cumulative hardware MSI-X interrupts processed across all active xHCI controllers. |
| `KbdSlot` | `uint` | First active keyboard xHCI Slot ID reported in HidOpQueryStatus diagnostics. |
| `MaxCursorX` | `uint` | Maximum inclusive desktop X coordinate for pointer clamping. |
| `MaxCursorY` | `uint` | Maximum inclusive desktop Y coordinate for pointer clamping. |
| `MouseSlot` | `uint` | First active mouse xHCI Slot ID reported in HidOpQueryStatus diagnostics. |
| `PackedAscii` | `ulong` | Packed ASCII bytes of the first eight keyboard presses for automated qualification checks. |
| `PointerDirty` | `uint` | Non-zero when cursor coordinates or button state changed since the last HidOpAwaitEvents response. |
| `TotalButtonDowns` | `ulong` | Cumulative left-button press transitions decoded across all active input sources. |
| `TotalKeys` | `ulong` | Cumulative keyboard key press events decoded across all active input sources. |
| `TotalPointerMoves` | `ulong` | Cumulative pointer motion reports decoded across all active input sources. |

[ConsumeWheelDeltas](#consumewheeldeltas) / [DecodeKeyboardReport](#decodekeyboardreport) / [DecodeMouseReport](#decodemousereport) / [InjectExternalEvent](#injectexternalevent) / [PendingKeyEventCount](#pendingkeyeventcount) / [PopKeyEvent](#popkeyevent) / [PushKeyEvent](#pushkeyevent) / [Reset](#reset) / [SetCursorBounds](#setcursorbounds) / [TranslateHidUsage](#translatehidusage)

### ConsumeWheelDeltas

```csharp
public static void ConsumeWheelDeltas(out int outDx, out int outDy)
```

Reads and clears accumulated pending horizontal and vertical pointer scroll wheel deltas.

| Parameter | Description |
| --- | --- |
| `outDx` | Receives accumulated horizontal scroll delta. |
| `outDy` | Receives accumulated vertical scroll delta. |

### DecodeKeyboardReport

```csharp
public static bool DecodeKeyboardReport(
    ulong bufAddr,
    uint actualLen,
    HidPipeFormat fmt,
    uint[] prevKeyBits,
    int prevBitBase
)
```

Decodes a USB Keyboard HID report (Boot 6KRO, Report-ID-prefixed, or NKRO bitmap) into edge-triggered key events using &lt;paramref name="fmt"/&gt;.

| Parameter | Description |
| --- | --- |
| `bufAddr` | Mapped DMA virtual address of the HID report buffer. |
| `actualLen` | Valid transferred byte length of the HID report. |
| `fmt` | Parsed or boot-configured bit layout for this keyboard pipe. |
| `prevKeyBits` | Shared 256-bit per-pipe previous usage bitmap array (pipeIndex \* 8 words). |
| `prevBitBase` | Starting word index into &lt;paramref name="prevKeyBits"/&gt; (pipeIndex \* 8). |

**Returns** True when at least one new key press was decoded.

### DecodeMouseReport

```csharp
public static bool DecodeMouseReport(
    ulong bufAddr,
    uint actualLen,
    HidPipeFormat fmt,
    ref uint prevButtons
)
```

Decodes a USB Mouse HID report (Boot 8-bit or Report-Descriptor 12/16-bit signed relative) into clamped screen cursor coordinates and button transitions.

| Parameter | Description |
| --- | --- |
| `bufAddr` | Mapped DMA virtual address of the HID report buffer. |
| `actualLen` | Valid transferred byte length of the HID report. |
| `fmt` | Parsed or boot-configured bit layout for this mouse pipe. |
| `prevButtons` | Per-pipe previous button bitmask updated in place. |

**Returns** True when pointer coordinates or button state changed.

### InjectExternalEvent

```csharp
public static bool InjectExternalEvent(
    uint flags,
    ulong packedKey,
    ulong packedDeltaXY,
    ulong buttons,
    ulong packedWheel
)
```

Injects keyboard, relative pointer motion, buttons, or wheel deltas from an external Ring-3 input package.

| Parameter | Description |
| --- | --- |
| `flags` | Bitmask selecting active payloads (1=key, 2=motion, 4=buttons, 8=wheel). |
| `packedKey` | Packed ((mods &lt;&lt; 16) \| keyCode) event when bit 0 is set. |
| `packedDeltaXY` | Packed signed 32-bit deltas ((dy &lt;&lt; 32) \| dx) when bit 1 is set. |
| `buttons` | New pointer button bitmask when bit 2 is set. |
| `packedWheel` | Packed signed 32-bit scroll wheel deltas ((wheelY &lt;&lt; 32) \| wheelX) when bit 3 is set. |

**Returns** True when at least one input event was enqueued or changed state.

### PendingKeyEventCount

```csharp
public static uint PendingKeyEventCount()
```

Returns the number of unread keyboard events queued in the circular event ring.

**Returns** Count of pending keyboard events (0..63).

### PopKeyEvent

```csharp
public static uint PopKeyEvent()
```

Pops the next queued packed keyboard event ((mods &lt;&lt; 16) \| keyCode), or returns 0 when empty.

**Returns** Packed 32-bit keyboard event, or 0 when empty.

### PushKeyEvent

```csharp
public static void PushKeyEvent(uint mods, uint keyCode)
```

Enqueues a single translated keyboard press or release event into the shared ring and updates diagnostic counters.

| Parameter | Description |
| --- | --- |
| `mods` | Modifier bitmask (`ModShift \| ModCtrl \| ModAlt \| ModSuper \| ModRelease`). |
| `keyCode` | ASCII byte or InputNetworkProtocol special key code. |

### Reset

```csharp
public static void Reset()
```

Resets all aggregated HID counters, cursor bounds, and queued events on service startup.

### SetCursorBounds

```csharp
public static void SetCursorBounds(uint width, uint height)
```

Configures desktop cursor clamping bounds and centers the cursor for interactive HiDPI sessions.

| Parameter | Description |
| --- | --- |
| `width` | Active desktop width in pixels. |
| `height` | Active desktop height in pixels. |

### TranslateHidUsage

```csharp
public static uint TranslateHidUsage(uint usage, bool shifted)
```

Translates a standard USB HID Keyboard Usage ID (Page 0x07) using the active keyboard layout into an ASCII byte or special navigation key code.

| Parameter | Description |
| --- | --- |
| `usage` | USB HID usage code (Page 0x07). |
| `shifted` | True when Left or Right Shift is held. |

**Returns** Printable ASCII byte, control key, special key code (0x101..0x109), or 0 for unmapped usages.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_keyEvtHead` | `uint` | Read head index into &lt;see cref="_keyEvtRing"/&gt;. |
| `_keyEvtRing` | `uint[]` | Circular 64-entry keyboard event ring storing packed ((mods &lt;&lt; 16) \| keyCode) words. |
| `_keyEvtTail` | `uint` | Write tail index into &lt;see cref="_keyEvtRing"/&gt;. |
| `_pendingWheelX` | `int` | Accumulated pending horizontal pointer scroll wheel delta. |
| `_pendingWheelY` | `int` | Accumulated pending vertical pointer scroll wheel delta. |
| `_prevModBits` | `uint[]` | Per-pipe previous 8-bit raw USB HID keyboard modifier byte for press and release transitions. |

### ApplyMotionDelta

```csharp
private static bool ApplyMotionDelta(int dx, int dy)
```

Applies relative signed pointer deltas to the shared cursor with desktop bounds clamping.

| Parameter | Description |
| --- | --- |
| `dx` | Signed horizontal delta in pixels. |
| `dy` | Signed vertical delta in pixels. |

**Returns** True when cursor moved.
