[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sip.Common.InputNetworkProtocol`

**Declared access** `public`

Shared session-ring RPC opcodes, image tags, service tags, and networking constants for Ring-3 USB HID input and multi-NIC TLS 1.3 networking services.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ImageTagXhci` | `ulong` | 8-byte little-endian uppercase ASCII image tag identifying XHCI.EXE in BasaltBootInfo. |
| `ImageTagNet` | `ulong` | 8-byte little-endian uppercase ASCII image tag identifying NET.EXE in BasaltBootInfo. |
| `ServiceTagHidIn` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 USB xHCI HID input service ("HID.IN"). |
| `ServiceTagNetIp` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 IPv4/IPv6 UDP/TCP/TLS service ("NET.IP"). |
| `ServiceTagSvcWifi` | `ulong` | 8-byte little-endian ASCII service tag for the optional Ring-3 Wi-Fi station service ("SVC.WIFI"). |
| `HidOpQueryStatus` | `uint` | HID.IN RPC querying enumerated USB devices, cursor coordinates, and cumulative event counters. |
| `HidOpAwaitInput` | `uint` | HID.IN RPC waiting asynchronously until at least arg0 keyboard events and arg1 pointer button presses arrive. |
| `HidOpSetBounds` | `uint` | HID.IN RPC configuring the active desktop cursor clamp bounds (arg0 = width, arg1 = height) and centering the cursor. |
| `HidOpAwaitEvents` | `uint` | HID.IN RPC popping up to two keyboard events plus latest cursor and button state, optionally blocking ticklessly when arg0 != 0. |
| `HidOpInjectEvent` | `uint` | HID.IN RPC injecting keyboard, relative motion, or button events from an external Ring-3 input package (flags: 1=key, 2=motion, 4=buttons). |
| `HidOpSetKeymap` | `uint` | HID.IN RPC querying (flags=0) or selecting (flags=1, arg0=layoutId) the active keyboard layout table. |
| `KeyDelete` | `uint` | Special non-ASCII key code for forward Delete. |
| `KeyHome` | `uint` | Special non-ASCII key code for Home. |
| `KeyEnd` | `uint` | Special non-ASCII key code for End. |
| `KeyPageUp` | `uint` | Special non-ASCII key code for Page Up. |
| `KeyPageDown` | `uint` | Special non-ASCII key code for Page Down. |
| `KeyRight` | `uint` | Special non-ASCII key code for Right Arrow. |
| `KeyLeft` | `uint` | Special non-ASCII key code for Left Arrow. |
| `KeyDown` | `uint` | Special non-ASCII key code for Down Arrow. |
| `KeyUp` | `uint` | Special non-ASCII key code for Up Arrow. |
| `KeyF1` | `uint` | Special non-ASCII key code for function key F1. |
| `KeyF2` | `uint` | Special non-ASCII key code for function key F2. |
| `KeyF3` | `uint` | Special non-ASCII key code for function key F3. |
| `KeyF4` | `uint` | Special non-ASCII key code for function key F4. |
| `KeyF5` | `uint` | Special non-ASCII key code for function key F5. |
| `KeyF6` | `uint` | Special non-ASCII key code for function key F6. |
| `KeyF7` | `uint` | Special non-ASCII key code for function key F7. |
| `KeyF8` | `uint` | Special non-ASCII key code for function key F8. |
| `KeyF9` | `uint` | Special non-ASCII key code for function key F9. |
| `KeyF10` | `uint` | Special non-ASCII key code for function key F10. |
| `KeyF11` | `uint` | Special non-ASCII key code for function key F11. |
| `KeyF12` | `uint` | Special non-ASCII key code for function key F12. |
| `KeySuper` | `uint` | Special standalone modifier key code for Super press and release detection. |
| `KeyAlt` | `uint` | Special standalone modifier key code for Alt press and release detection. |
| `ModShift` | `uint` | Keyboard modifier bit indicating Left or Right Shift is held. |
| `ModCtrl` | `uint` | Keyboard modifier bit indicating Left or Right Control is held. |
| `ModAlt` | `uint` | Keyboard modifier bit indicating Left or Right Alt is held. |
| `ModSuper` | `uint` | Keyboard modifier bit indicating Left or Right Super is held. |
| `ModRelease` | `uint` | High modifier bit (bit 15 of the 16-bit modifier field) indicating a key release event in packed HID key words. |
| `HidInjectFlagKey` | `uint` | HidOpInjectEvent flag bit injecting a packed keyboard press or release event in arg0. |
| `HidInjectFlagMotion` | `uint` | HidOpInjectEvent flag bit injecting relative pointer motion (dx, dy) in arg1. |
| `HidInjectFlagButtons` | `uint` | HidOpInjectEvent flag bit injecting pointer button state in arg2. |
| `HidInjectFlagWheel` | `uint` | HidOpInjectEvent flag bit injecting signed scroll wheel deltas (wheelX, wheelY) in arg3. |
| `NetOpQueryNic` | `uint` | NET.IP RPC querying PCI vendor/device ID, 48-bit MAC address, local/gateway IPv4, and RX/TX packet counts. |
| `NetOpPingIpv4` | `uint` | NET.IP RPC resolving ARP if needed and executing an ICMP Echo Request/Reply ping to arg0 with sequence arg1. |
| `NetOpUdpExchange` | `uint` | NET.IP RPC sending an inline up-to-16-byte UDP datagram and awaiting one UDP reply datagram on localPort. |
| `NetOpTcpExchange` | `uint` | NET.IP RPC performing a full 3-way TCP handshake, sending reqLen bytes from a transferred 4 KB VMO, receiving response bytes at +2048, and closing via FIN-ACK. |
| `NetOpResolveDns` | `uint` | NET.IP RPC resolving a UTF-8 hostname stored at RingPathOffset into an IPv4 A record or IPv6 AAAA record (when NetFlagResolveAaaa is set). |
| `NetOpPingIpv6` | `uint` | NET.IP RPC resolving IPv6 Neighbor Discovery if needed and executing an ICMPv6 Echo Request/Reply ping. |
| `NetOpHttpsGet` | `uint` | NET.IP RPC executing a verified TLS 1.3 HTTPS GET request using SNI hostname at RingPathOffset and HTTP path at UrlPathRingOffset, writing the response body into a transferred VMO. |
| `NetOpCryptoSelfTest` | `uint` | NET.IP RPC running deterministic cryptographic, X.509, NCM framing, and Realtek descriptor-ring self-tests inside NET.EXE. |
| `NetOpDhcpConfigure` | `uint` | NET.IP RPC executing a full DHCPv4 DISCOVER/OFFER/REQUEST/ACK exchange and updating local IPv4, subnet mask, gateway, and DNS server state. |
| `NetOpSntpSync` | `uint` | NET.IP RPC executing an RFC 4330 SNTPv4 UDP port 123 clock query and anchoring the monotonic UTC wall clock. |
| `NetOpQueryClock` | `uint` | NET.IP RPC querying the current monotonic Unix UTC seconds, clock source flags, and CSPRNG entropy source flags. |
| `NetOpHttpsStreamOpen` | `uint` | NET.IP RPC opening a streaming HTTPS GET over TLS 1.3 with bounded redirect following and returning status, cipher, content length, and stream ID. |
| `NetOpHttpsStreamRead` | `uint` | NET.IP RPC reading the next decoded response body chunk from an open HTTPS stream into a caller-transferred chunk VMO. |
| `NetOpHttpsStreamClose` | `uint` | NET.IP RPC closing an active streaming HTTPS session and releasing its underlying TCP socket. |
| `NetOpTcpOpen` | `uint` | NET.IP RPC opening a persistent concurrent client TCP socket (IPv4 or IPv6) and returning its socket handle. |
| `NetOpTcpListen` | `uint` | NET.IP RPC binding a concurrent listening TCP socket on a local port and returning its listener handle. |
| `NetOpTcpAccept` | `uint` | NET.IP RPC awaiting and accepting an inbound TCP connection on a listening socket handle. |
| `NetOpTcpSend` | `uint` | NET.IP RPC transmitting bytes from a caller-transferred VMO over an open concurrent TCP socket handle. |
| `NetOpTcpRecv` | `uint` | NET.IP RPC receiving available bytes into a caller-transferred VMO from an open concurrent TCP socket handle. |
| `NetOpTcpClose` | `uint` | NET.IP RPC performing clean FIN-ACK teardown and releasing an open concurrent TCP socket handle. |
| `NetOpIpv6Slaac` | `uint` | NET.IP RPC triggering ICMPv6 Router Solicitation / Router Advertisement SLAAC global prefix configuration. |
| `NetOpLoadCaBundle` | `uint` | NET.IP RPC loading one or more concatenated DER X.509v3 Root CA certificates from a caller-transferred VMO into the WebPKI trust store. |
| `NicKindNone` | `uint` | NIC driver kind constant indicating no active network interface. |
| `NicKindVirtio` | `uint` | NIC driver kind constant identifying a PCIe VirtIO-Net 1.0 interface. |
| `NicKindIntelE1000e` | `uint` | NIC driver kind constant identifying an Intel e1000e (82574L / I217 / I218 / I219) PCIe NIC. |
| `NicKindIntelIgbIgc` | `uint` | NIC driver kind constant identifying an Intel igb/igc (82576 / I210 / I211 / I225 / I226) PCIe NIC. |
| `NicKindRealtekPci` | `uint` | NIC driver kind constant identifying a Realtek PCIe (RTL8111 / RTL8168 / RTL8125) NIC. |
| `NicKindUsbCdcEcm` | `uint` | NIC driver kind constant identifying a USB CDC-ECM Ethernet adapter bridged from XHCI.EXE. |
| `NicKindUsbCdcNcm` | `uint` | NIC driver kind constant identifying a USB CDC-NCM / RTL8153 Ethernet adapter bridged from XHCI.EXE. |
| `NicKindExternalBridge` | `uint` | NIC driver kind constant identifying an external Ring-3 L2 Ethernet packet-ring bridge attached by a packaged network driver. |
| `NetFlagForceAes128Gcm` | `uint` | NET.IP request flag forcing TLS 1.3 ClientHello to offer only TLS_AES_128_GCM_SHA256 (0x1301). |
| `NetFlagForceChaCha20` | `uint` | NET.IP request flag forcing TLS 1.3 ClientHello to offer only TLS_CHACHA20_POLY1305_SHA256 (0x1303). |
| `NetFlagPinnedRootKey` | `uint` | NET.IP request flag supplying an explicit 32-byte Ed25519 trust anchor public key at PinnedKeyRingOffset. |
| `NetFlagResolveAaaa` | `uint` | NET.IP request flag instructing NetOpResolveDns to request an IPv6 AAAA record instead of IPv4 A. |
| `NetFlagUseIpv6` | `uint` | NET.IP request flag instructing TCP and HTTPS operations to connect over IPv6. |
| `NetFlagDhcpRenew` | `uint` | NET.IP request flag instructing NetOpDhcpConfigure to perform a RFC 2131 T1/T2 lease renewal rather than a cold DISCOVER. |
| `NetFlagNoRedirects` | `uint` | NET.IP request flag disabling automatic HTTP 301/302/307/308 redirect following on HTTPS GET requests. |
| `PinnedKeyRingOffset` | `ulong` | Byte offset inside a 4 KB client session ring storing an optional 32-byte pinned Ed25519 root CA public key. |
| `Ipv6AddrRingOffset` | `ulong` | Byte offset inside a 4 KB client session ring storing an optional 16-byte IPv6 destination address (hi64 at +0, lo64 at +8). |
| `UrlPathRingOffset` | `ulong` | Byte offset inside a 4 KB client session ring storing up to 512 bytes of UTF-8 HTTPS request path. |
| `UrlPathMaxBytes` | `uint` | Maximum byte length of a UTF-8 HTTPS request path stored at UrlPathRingOffset. |
| `DefaultRootCaPub0` | `ulong` | Deterministic Ed25519 Root CA public key word 0 derived from SHA-512("Basalt-Root-CA-Ed25519-v1"). |
| `DefaultRootCaPub1` | `ulong` | Deterministic Ed25519 Root CA public key word 1 derived from SHA-512("Basalt-Root-CA-Ed25519-v1"). |
| `DefaultRootCaPub2` | `ulong` | Deterministic Ed25519 Root CA public key word 2 derived from SHA-512("Basalt-Root-CA-Ed25519-v1"). |
| `DefaultRootCaPub3` | `ulong` | Deterministic Ed25519 Root CA public key word 3 derived from SHA-512("Basalt-Root-CA-Ed25519-v1"). |
| `UsbNetRingVmoBytes` | `ulong` | Byte size of the shared NET.USB SPSC Ethernet packet ring VMO (128 KB). |
| `UsbNetRingMagic` | `ulong` | Magic signature validating an initialized NET.USB 128 KB packet ring VMO header. |
| `UsbNetSlotCount` | `uint` | Slot count for both RX and TX Ethernet frame rings inside the NET.USB shared VMO. |
| `UsbNetSlotMask` | `uint` | Slot index bitmask for 16-entry power-of-two NET.USB RX and TX rings. |
| `UsbNetSlotStride` | `ulong` | Byte stride of each NET.USB packet slot (16-byte header + up to 2032-byte Ethernet frame). |
| `UsbNetRxRingOffset` | `ulong` | Byte offset to the 16-slot RX Ethernet ring (XHCI.EXE producer, NET.EXE consumer) inside NET.USB VMO. |
| `UsbNetTxRingOffset` | `ulong` | Byte offset to the 16-slot TX Ethernet ring (NET.EXE producer, XHCI.EXE consumer) inside NET.USB VMO. |
| `GuestIpv4` | `uint` | Default static guest IPv4 address (10.0.2.15) packed in big-endian host order. |
| `GatewayIpv4` | `uint` | Default static gateway/peer IPv4 address (10.0.2.2) packed in big-endian host order. |
| `ExpectedTcpRespFnv` | `ulong` | Expected deterministic 64-bit FNV-1a digest of the 34-byte TCP HTTP response payload. |
| `ExpectedUsbKeyAscii` | `ulong` | Expected packed 3-byte ASCII command received via hardware USB HID keyboard ("ls\\n"). |
| `ExpectedIoDigest` | `ulong` | Combined deterministic 64-bit interactive I/O verification digest validated by QemuStageRunner. |

### IsHidKeyRelease

```csharp
public static bool IsHidKeyRelease(uint packedKey)
```

Returns true when packed 32-bit HID key event `packedKey` represents a key release.

| Parameter | Description |
| --- | --- |
| `packedKey` | Packed 32-bit HID key word (`(mods << 16) \| keyCode`). |

**Returns** True when [`InputNetworkProtocol.ModRelease`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-InputNetworkProtocol) is set.

### PackHidWheelBits

```csharp
public static ulong PackHidWheelBits(int wheelX, int wheelY)
```

Packs signed horizontal and vertical scroll wheel deltas into bits 40..63 of a `HidOpAwaitEvents` Res2 word.

| Parameter | Description |
| --- | --- |
| `wheelX` | Signed horizontal scroll delta clamped to `-127..127`. |
| `wheelY` | Signed vertical scroll delta clamped to `-32767..32767`. |

**Returns** Bitfield shifted into bits 40..63 ready to OR into `Res2`.

### UnpackHidWheelX

```csharp
public static int UnpackHidWheelX(ulong res2)
```

Unpacks the signed horizontal scroll wheel delta from bits 40..47 of a `HidOpAwaitEvents` Res2 word.

| Parameter | Description |
| --- | --- |
| `res2` | Third reply word returned by `HidOpAwaitEvents`. |

**Returns** Signed horizontal wheel delta.

### UnpackHidWheelY

```csharp
public static int UnpackHidWheelY(ulong res2)
```

Unpacks the signed vertical scroll wheel delta from bits 48..63 of a `HidOpAwaitEvents` Res2 word.

| Parameter | Description |
| --- | --- |
| `res2` | Third reply word returned by `HidOpAwaitEvents`. |

**Returns** Signed vertical wheel delta.
