[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.DescriptorTables`

**Declared access** `internal`

Configures legacy 8259 PIC remapping and masking, per-core GDT/TSS instances, and the shared higher-half 256-entry IDT.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `KernelCodeSelector` | `ushort` | GDT selector for 64-bit Ring-0 kernel code. |
| `KernelDataSelector` | `ushort` | GDT selector for Ring-0 kernel data. |
| `UserDataSelector` | `ushort` | GDT selector for Ring-3 user data (base for SYSRET). |
| `UserCodeSelector` | `ushort` | GDT selector for 64-bit Ring-3 user code. |
| `TssSelector` | `ushort` | GDT selector for the 16-byte 64-bit TSS descriptor. |
| `IdtPhys` | `ulong` | Dedicated 4 KB physical frame storing the shared higher-half 256-entry IDT isolated from kernel .bss globals for KPTI. |

### RemapAndMask8259Pic

```csharp
internal static void RemapAndMask8259Pic()
```

Remaps the legacy dual 8259 PIC to vectors 0x20..0x2F and masks all 16 legacy IRQs so spurious IRQ7 cannot alias CPU exceptions.

### LoadCoreGdtAndTss

```csharp
internal static void LoadCoreGdtAndTss(
    GdtStorage* gdtStorage,
    Tss64* tssPtr,
    ulong rsp0Top,
    ulong ist1Top,
    ulong ist2Top
)
```

Populates a processor's private GDT and 64-bit TSS and loads GDTR, segment selectors, and TR.

| Parameter | Description |
| --- | --- |
| `gdtStorage` | Pointer to this processor's private [`GdtStorage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-GdtStorage). |
| `tssPtr` | Pointer to this processor's private [`Tss64`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-Tss64). |
| `rsp0Top` | 16-byte-aligned top address of this core's Ring-0 transition stack. |
| `ist1Top` | 16-byte-aligned top address of this core's #DF IST1 stack. |
| `ist2Top` | 16-byte-aligned top address of this core's NMI IST2 stack. |

### LoadSharedIdt

```csharp
internal static void LoadSharedIdt()
```

Loads the shared higher-half 256-entry IDT into IDTR on the calling processor.

### InitializeIdt

```csharp
internal static void InitializeIdt()
```

Remaps and masks the legacy 8259 PIC, populates all 256 higher-half IDT gates on a dedicated 4 KB frame, and loads IDTR.
