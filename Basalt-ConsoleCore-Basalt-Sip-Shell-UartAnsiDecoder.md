[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.UartAnsiDecoder`

**Declared access** `public`

Zero-allocation VT100 and ANSI CSI serial byte decoder translating raw UART RX bytes into packed console key events.

## Public members

### Constructor

```csharp
public UartAnsiDecoder()
```

Initializes a new decoder in the ground state.

### FeedByte

```csharp
public uint FeedByte(byte b)
```

Feeds one raw serial RX byte into the VT100/ANSI state machine and returns a packed `InputNetworkProtocol` key event when complete.

| Parameter | Description |
| --- | --- |
| `b` | Raw byte received from COM1 or PL011 UART. |

**Returns** Packed `(mods << 16) \| keyCode` event matching `HidOpAwaitEvents`, or `0U` when more bytes are needed or ignored.

### Reset

```csharp
public void Reset()
```

Resets the decoder state machine back to ground state.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `StateCsi` | `uint` | Inside `ESC [` CSI sequence accumulating optional numeric parameter digits. |
| `StateEsc` | `uint` | Saw leading `ESC` byte (`0x1B`) awaiting `[` (CSI) or `O` (SS3). |
| `StateGround` | `uint` | Normal ground state awaiting plain ASCII or ESC (`0x1B`). |
| `StateSs3` | `uint` | Inside `ESC O` SS3 sequence awaiting final command byte (`H` or `F`). |
| `_csiLen` | `uint` | Number of parameter/separator bytes consumed inside the active CSI sequence (capped at 16). |
| `_csiParam` | `uint` | Accumulated decimal CSI numeric parameter (for `ESC [ 1~`, `3~`, `4~`, `5~`, `6~`). |
| `_state` | `uint` | Active finite-state-machine parser state. |
