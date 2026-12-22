[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Basalt.ZeroCore.RuntimeExports`

**Declared access** `internal`

Exports minimal runtime helper symbols referenced by NativeAOT-generated native code.

## Internal members

[RhpReversePInvoke](#rhpreversepinvoke) / [RhpReversePInvokeReturn](#rhpreversepinvokereturn) / [RhpPInvoke](#rhppinvoke) / [RhpPInvokeReturn](#rhppinvokereturn) / [RhpGcPoll](#rhpgcpoll) / [RhpFallbackFailFast](#rhpfallbackfailfast)

### RhpReversePInvoke

```csharp
internal static void RhpReversePInvoke(void* frame)
```

No-op reverse P/Invoke transition entry stub.

| Parameter | Description |
| --- | --- |
| `frame` | Transition frame pointer. |

### RhpReversePInvokeReturn

```csharp
internal static void RhpReversePInvokeReturn(void* frame)
```

No-op reverse P/Invoke transition exit stub.

| Parameter | Description |
| --- | --- |
| `frame` | Transition frame pointer. |

### RhpPInvoke

```csharp
internal static void RhpPInvoke(void* frame)
```

No-op P/Invoke transition entry stub.

| Parameter | Description |
| --- | --- |
| `frame` | Transition frame pointer. |

### RhpPInvokeReturn

```csharp
internal static void RhpPInvokeReturn(void* frame)
```

No-op P/Invoke transition exit stub.

| Parameter | Description |
| --- | --- |
| `frame` | Transition frame pointer. |

### RhpGcPoll

```csharp
internal static void RhpGcPoll()
```

No-op GC poll stub in the allocation-free Ring-0 kernel.

### RhpFallbackFailFast

```csharp
internal static void RhpFallbackFailFast()
```

Traps immediately if NativeAOT fallback fail-fast is triggered.
