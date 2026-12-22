[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Console](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Console)

# `Basalt.Sip.Console.ConsoleProgram`

**Declared access** `public`

Ring-3 G# Shippable Base text console rendering directly to UEFI GOP (when present) or running headlessly without a window compositor.

## Public members

### Main

```csharp
public static void Main(ulong childBootEp, ulong reserved)
```

Primary SIP entry point invoked by SipStart with the Supervisor bootstrap channel handle in slot 0.

| Parameter | Description |
| --- | --- |
| `childBootEp` | Packed bootstrap channel endpoint handle connected to Supervisor. |
| `reserved` | Unused secondary entry argument. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `BootInfoMapBase` | `ulong` | Virtual base address for the read-only 8 KB BasaltBootInfo handoff VMO. |
| `DirRingBase` | `ulong` | Virtual base address for the 4 KB Supervisor directory ring. |
| `FsRingBase` | `ulong` | Virtual base address for the client-owned 4 KB FS.ROOT session ring. |
| `GopFbBase` | `ulong` | Virtual base address for the mapped UEFI GOP framebuffer VMO when present. |
| `HidRingBase` | `ulong` | Virtual base address for the optional client-owned 4 KB HID.IN session ring. |
| `MaxHistory` | `int` | Maximum stored previous command lines in history. |
| `MaxInputLen` | `int` | Maximum ASCII characters editable on one multi-line wrapping console prompt. |
| `ResultBase` | `ulong` | Virtual base address for the 4 KB console handoff result VMO. |
| `ScratchBase` | `ulong` | Virtual base address for temporary VMO scratch mappings. |
| `ShadowFbBase` | `ulong` | Virtual base address for the cacheable RAM shadow framebuffer VMO when GOP is active. |
| `_caret` | `int` | Current insertion caret index inside &lt;see cref="_inputBuf"/&gt;. |
| `_editor` | `ConsolePagerEditor` | Interactive built-in file pager (`file view`) and text editor (`file edit`) controller. |
| `_fbFormat` | `uint` | Active GOP pixel format (0 = RGBX, 1 = BGRX). |
| `_fbH` | `uint` | Active GOP height in pixels. |
| `_fbStride` | `uint` | Active GOP pixels per scanline. |
| `_fbW` | `uint` | Active GOP width in pixels. |
| `_footTmp` | `byte[]` | Reusable scratch buffer for command duration footer badges. |
| `_hasGop` | `bool` | True when a valid UEFI GOP framebuffer is mapped for direct text output. |
| `_hdrTmp` | `byte[]` | Reusable scratch buffer for header status formatting. |
| `_histBuf` | `byte[]` | Stored command history ring (MaxHistory \* MaxInputLen bytes). |
| `_histCount` | `int` | Total commands pushed into history. |
| `_histCursor` | `int` | Active history navigation cursor (-1 = live edit line). |
| `_histLens` | `int[]` | Valid lengths per command history slot. |
| `_inputBuf` | `byte[]` | Current console input line ASCII bytes (up to 512 chars across wrapped prompt lines). |
| `_inputLen` | `int` | Current valid byte length of &lt;see cref="_inputBuf"/&gt;. |
| `_promptTmp` | `byte[]` | Reusable scratch buffer for echoed console prompt lines. |
| `_scale` | `uint` | Active integer HiDPI scale factor (1 or 2). |
| `_scrollUp` | `int` | Scrollback offset in lines upward from the bottom of the console log. |
| `_sugTmp` | `byte[]` | Reusable scratch buffer for inline Tab completion suffixes. |
| `_uartDecoder` | `UartAnsiDecoder` | Reusable VT100/ANSI escape decoder for headless and fallback UART serial console input. |
| `_uartEchoActive` | `bool` | True once serial UART input has been observed so console output and prompt lines echo back over UART. |
| `_uartEmittedLines` | `int` | Count of console log lines already echoed to the serial UART stream. |
| `_uartTxBuf` | `byte[]` | Reusable 640-byte serial echo scratch buffer. |

[AppendPromptPrefix](#appendpromptprefix) / [BlitShadowToGop](#blitshadowtogop) / [CleanupEarly](#cleanupearly) / [FlushUartLogAndPrompt](#flushuartlogandprompt) / [HandleKeyEvent](#handlekeyevent) / [LoadHistoryOffset](#loadhistoryoffset) / [PollUartSerialInput](#polluartserialinput) / [PushHistory](#pushhistory) / [RenderAndBlit](#renderandblit) / [SendUartTxSlice](#senduarttxslice)

### AppendPromptPrefix

```csharp
private static void AppendPromptPrefix(
    CommandExecutor exec,
    byte[] dst,
    ref int len,
    int cap
)
```

Appends the formatted `<user>:<cwd> > ` or `<cwd> > ` console prompt prefix into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor. |
| `dst` | Destination ASCII buffer. |
| `len` | Current length updated in place. |
| `cap` | Maximum capacity of &lt;paramref name="dst"/&gt;. |

### BlitShadowToGop

```csharp
private static void BlitShadowToGop()
```

Blits the cacheable BGRA8888 shadow buffer into the UEFI GOP scanout framebuffer honoring stride and pixel format.

### CleanupEarly

```csharp
private static void CleanupEarly(ulong dirEp, ulong dirRingVmo, ulong resVmo)
```

Unmaps and closes bootstrap handles on early CONSOLE.EXE startup failure.

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor directory endpoint handle. |
| `dirRingVmo` | Derived directory ring VMO handle. |
| `resVmo` | Derived console result VMO handle. |

### FlushUartLogAndPrompt

```csharp
private static void FlushUartLogAndPrompt(
    ShellContext ctx,
    CommandExecutor exec,
    ConsoleLineLog log
)
```

Emits newly appended console log lines and the current prompt line over UART when serial console echo is active.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell IPC context. |
| `exec` | Active command executor. |
| `log` | Console output line log. |

### HandleKeyEvent

```csharp
private static void HandleKeyEvent(
    uint packedEvent,
    ulong tscHz,
    CommandExecutor exec,
    ConsoleLineLog log,
    ParsedCommandLine parsed,
    ConsoleTable cmdResult,
    ref bool dirty
)
```

Processes one packed USB HID key event (low 16 bits key code, high 16 bits modifier bitmask).

| Parameter | Description |
| --- | --- |
| `packedEvent` | Packed key event from HidOpAwaitEvents. |
| `tscHz` | Platform calibrated TSC frequency in Hz. |
| `exec` | Active command executor. |
| `log` | Console output line log. |
| `parsed` | Reusable parsed command line buffer. |
| `cmdResult` | Reusable command output table. |
| `dirty` | Set true when the console screen needs repaint. |

### LoadHistoryOffset

```csharp
private static void LoadHistoryOffset(int backOffset)
```

Loads command history at offset &lt;paramref name="backOffset"/&gt; (0 = most recent) into the active edit line.

| Parameter | Description |
| --- | --- |
| `backOffset` | Zero-based reverse history offset. |

### PollUartSerialInput

```csharp
private static bool PollUartSerialInput(
    ShellContext ctx,
    ulong tscHz,
    CommandExecutor exec,
    ConsoleLineLog log,
    ParsedCommandLine parsed,
    ConsoleTable cmdResult,
    ref bool dirty
)
```

Drains non-blocking serial UART RX bytes through Supervisor's privileged `DirOpConsoleSerialIo` RPC and dispatches decoded VT100/ANSI key events.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell IPC context. |
| `tscHz` | Platform calibrated TSC frequency in Hz. |
| `exec` | Active command executor. |
| `log` | Console output line log. |
| `parsed` | Reusable parsed command line buffer. |
| `cmdResult` | Reusable command output table. |
| `dirty` | Set true when console display or UART echo requires refresh. |

**Returns** True when at least one UART byte was received.

### PushHistory

```csharp
private static void PushHistory(byte[] line, int len)
```

Pushes one executed command line into the ring history buffer.

| Parameter | Description |
| --- | --- |
| `line` | Source ASCII line buffer. |
| `len` | Valid byte length. |

### RenderAndBlit

```csharp
private static void RenderAndBlit(CommandExecutor exec, ConsoleLineLog log)
```

Renders the minimal `BASALT` header, scrollable log, and inline prompt immediately following output into the shadow VMO and blits to the UEFI GOP framebuffer.

| Parameter | Description |
| --- | --- |
| `exec` | Active command executor supplying cwd and prompt identity. |
| `log` | Console output line log. |

### SendUartTxSlice

```csharp
private static void SendUartTxSlice(ShellContext ctx, byte[] buf, int len)
```

Transmits ASCII bytes in up-to-256-byte chunks over Supervisor's privileged `DirOpConsoleSerialIo` channel.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell IPC context. |
| `buf` | Source ASCII buffer. |
| `len` | Valid byte count to transmit. |
