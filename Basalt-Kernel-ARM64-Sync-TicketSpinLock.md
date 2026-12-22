[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sync.TicketSpinLock`

**Declared access** `internal`

Represents a zero-initializable fair FIFO ticket spinlock residing in .bss with zero on-disk image bloat.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Raw64` | `ulong` | Packed 64-bit view guaranteeing 8-byte natural alignment. |
| `NextTicket` | `uint` | Next ticket number dispensed to incoming waiters. |
| `NowServing` | `uint` | Ticket number currently holding the lock. |
