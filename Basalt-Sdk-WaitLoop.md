[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.WaitLoop`

**Declared access** `public`

Safe Ring-3 tickless multi-handle wait helper wrapping Call 9 [`BasaltAbi.WaitSetWait`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltAbi#waitsetwait) and its 4 KB handle-array VMO.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Count` | `int` | `get` | Gets the current number of handles registered in this wait set (0..16). |

| Field | Type | Description |
| --- | --- | --- |
| `MaxHandles` | `int` | Maximum simultaneous capability handles permitted in one Ring-0 wait set. |

[Create](#create) / [Clear](#clear) / [AddHandle](#addhandle) / [TryAddHandle](#tryaddhandle) / [WaitAny](#waitany) / [WaitAll](#waitall) / [SleepTicks](#sleepticks) / [SleepMilliseconds](#sleepmilliseconds) / [Dispose](#dispose)

### Create

```csharp
public static BasaltStatus Create(ulong virtualAddressHint, out WaitLoop loop)
```

Creates a new [`WaitLoop`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-WaitLoop) mapping its 4 KB handle-array VMO at `virtualAddressHint`.

| Parameter | Description |
| --- | --- |
| `virtualAddressHint` | 4 KB-aligned Ring-3 virtual address for the wait-set handle array. |
| `loop` | Receives the created [`WaitLoop`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-WaitLoop) on success, or null on failure. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### Clear

```csharp
public void Clear()
```

Clears all handles registered in the active wait set.

### AddHandle

```csharp
public int AddHandle(ulong handle)
```

Appends a capability handle (Channel, IrqEvent, or Thread) to the active wait set. Use [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort) for more than 16 handles.

| Parameter | Description |
| --- | --- |
| `handle` | Non-zero waitable capability handle. |

**Returns** Zero-based index in the wait set, or -1 if invalid or full.

### TryAddHandle

```csharp
public bool TryAddHandle(ulong handle, out int index)
```

Attempts to append a capability handle to the active wait set without silently overflowing past [`WaitLoop.MaxHandles`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-WaitLoop).

| Parameter | Description |
| --- | --- |
| `handle` | Non-zero waitable capability handle. |
| `index` | Receives the zero-based slot index on success, or -1 on failure. |

**Returns** True when the handle was added, or false if invalid or full (use [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort) for larger sets).

### WaitAny

```csharp
public BasaltStatus WaitAny(ulong timeoutTicks, out int signaledIndex)
```

Blocks ticklessly until any registered handle signals or `timeoutTicks` elapses.

| Parameter | Description |
| --- | --- |
| `timeoutTicks` | Relative TSC tick timeout, 0 to poll, or [`BasaltAbi.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltAbi) to wait indefinitely. |
| `signaledIndex` | Receives the zero-based satisfied handle index when [`BasaltStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) is returned. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) returned by Call 9.

### WaitAll

```csharp
public BasaltStatus WaitAll(ulong timeoutTicks, out int signaledIndex)
```

Blocks ticklessly until every registered handle is simultaneously signaled or `timeoutTicks` elapses.

| Parameter | Description |
| --- | --- |
| `timeoutTicks` | Relative TSC tick timeout, 0 to poll, or [`BasaltAbi.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltAbi) to wait indefinitely. |
| `signaledIndex` | Receives 0 when all handles are satisfied. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) returned by Call 9.

### SleepTicks

```csharp
public static void SleepTicks(ulong ticks)
```

Sleeps the calling thread ticklessly for `ticks` hardware counter ticks.

| Parameter | Description |
| --- | --- |
| `ticks` | Relative hardware tick duration. |

### SleepMilliseconds

```csharp
public static void SleepMilliseconds(ulong milliseconds, ulong tscHz)
```

Sleeps the calling thread ticklessly for `milliseconds` using `tscHz`.

| Parameter | Description |
| --- | --- |
| `milliseconds` | Sleep duration in milliseconds. |
| `tscHz` | Calibrated platform TSC frequency in Hertz. |

### Dispose

```csharp
public void Dispose()
```

Unmaps and revokes the backing 4 KB wait-set handle-array VMO.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_arrayVmo` | `VmoBuffer` | 4 KB VMO backing the Ring-0 wait-set handle array. |
| `_count` | `int` | Current count of handles queued in the active wait set. |

### Constructor

```csharp
private WaitLoop(VmoBuffer arrayVmo)
```

Initializes a new wait loop backed by `arrayVmo`.

| Parameter | Description |
| --- | --- |
| `arrayVmo` | Mapped 4 KB handle-array VMO. |

### WaitInternal

```csharp
private BasaltStatus WaitInternal(
    WaitMode mode,
    ulong timeoutTicks,
    out int signaledIndex
)
```

Executes Call 9 WaitSetWait with the active handle set.

| Parameter | Description |
| --- | --- |
| `mode` | WaitAny or WaitAll mode. |
| `timeoutTicks` | Relative tick timeout or NoDeadline. |
| `signaledIndex` | Receives the zero-based satisfied handle index. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.
