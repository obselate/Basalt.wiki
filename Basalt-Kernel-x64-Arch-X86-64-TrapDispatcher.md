[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.TrapDispatcher`

**Declared access** `internal`

Dispatches hardware exceptions, Local APIC timer interrupts, and SMP IPIs from IDT stubs.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `ExternalInterruptCount` | `ulong` | Total count of spurious or unclassified external interrupt vectors (&gt;= 32) safely ignored. |
| `NmiCount` | `ulong` | Total count of hardware Non-Maskable Interrupts (vector 2) safely acknowledged via IRETQ. |

### Dispatch

```csharp
internal static void Dispatch(TrapFrame* frame, byte* savedXmm0To5)
```

Native entry point invoked by the common IDT stub in boot_trap.S.

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the saved [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-TrapFrame) on the interrupt stack. |
| `savedXmm0To5` | Pointer to 96 bytes holding caller XMM0..XMM5 lanes saved on ISR entry. |
