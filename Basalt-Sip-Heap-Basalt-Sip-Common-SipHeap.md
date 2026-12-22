[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sip.Heap](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Heap)

# `Basalt.Sip.Common.SipHeap`

**Declared access** `public`

Managed object recycling bridge for Ring-3 G# SIPs backed by the per-SIP VMO heap.

## Public members

### Release

```csharp
public static void Release(object obj)
```

Recycles a managed object or array allocated on the per-SIP heap back to its segregated free list.

| Parameter | Description |
| --- | --- |
| `obj` | Managed object or array reference to recycle. |

## Private members

### ReleaseRaw

```csharp
private static void ReleaseRaw(ulong addr)
```

Direct P/Invoke to the raw heap release export in Basalt.Sip.Runtime.

| Parameter | Description |
| --- | --- |
| `addr` | Raw object header address. |
