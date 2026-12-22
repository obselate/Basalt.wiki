[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sip.Common.PicoLauncherProtocol`

**Declared access** `public`

Shared image tags, control ring offsets, and auxiliary constants for Wave 3D Drawbridge Pico-process sandboxes.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ImageTagPicoHost` | `ulong` | 8-byte little-endian ASCII image tag for PICOHOST.EXE. |
| `ImageTagAppElf` | `ulong` | 8-byte little-endian ASCII image tag for APPELF.ELF. |
| `ImageTagAppPe` | `ulong` | 8-byte little-endian ASCII image tag for APPPE.EXE. |
| `ImageTagAppRust` | `ulong` | 8-byte little-endian ASCII image tag for APPRUST.ELF. |
| `ImageTagAppCElf` | `ulong` | 8-byte little-endian ASCII image tag for APPCELF.ELF. |
| `ImageTagAppCWin` | `ulong` | 8-byte little-endian ASCII image tag for APPCWIN.EXE. |
| `ImageTagSceneDll` | `ulong` | 8-byte little-endian ASCII image tag for SCENEDLL.DLL. |
| `ImageTagQoiconv` | `ulong` | 8-byte little-endian ASCII image tag for QOICONV.ELF. |
| `ImageTagBrotli` | `ulong` | 8-byte little-endian ASCII image tag for BROTLI.ELF. |
| `ImageTagLdBasalt` | `ulong` | 8-byte little-endian ASCII image tag for LDBASALT.SO. |
| `ImageTagLibCpp` | `ulong` | 8-byte little-endian ASCII image tag for LIBCPP.SO. |
| `ImageTagAppCpp` | `ulong` | 8-byte little-endian ASCII image tag for APPCPP.ELF. |
| `ImageTagMathCp` | `ulong` | 8-byte little-endian ASCII image tag for MATHCP.DLL. |
| `ImageTagEngineCp` | `ulong` | 8-byte little-endian ASCII image tag for ENGINECP.DLL. |
| `ImageTagAddonCp` | `ulong` | 8-byte little-endian ASCII image tag for ADDONCP.DLL. |
| `ImageTagAppDx12` | `ulong` | 8-byte little-endian ASCII image tag for APPDX12.EXE. |
| `PicoCtrlMagic` | `ulong` | Magic signature validating a Wave 3D Pico sandbox control VMO. |
| `GuestKindLinuxElf64` | `ulong` | Guest personality selector for unmodified 64-bit Linux ELF64 binaries. |
| `GuestKindWin64Pe` | `ulong` | Guest personality selector for unmodified 64-bit Windows PE32+ GameCore binaries. |
| `AuxvBasaltDlsym` | `ulong` | Auxiliary vector tag supplying the System V AMD64 dlsym entry point to Linux ELF64 guests. |
| `OffStatus` | `ulong` | Control VMO byte offset storing live lifecycle status. |
| `OffGuestKind` | `ulong` | Control VMO byte offset storing the guest personality selector. |
| `OffTscHz` | `ulong` | Control VMO byte offset storing calibrated platform TSC frequency in Hz. |
| `OffGuestImageBytes` | `ulong` | Control VMO byte offset storing exact byte length of the raw guest executable VMO. |
| `OffScopedFsRootInode` | `ulong` | Control VMO byte offset storing the capability-scoped BasaltFS v2 directory inode identifier. |
| `OffWinXY` | `ulong` | Control VMO byte offset storing packed default window origin ((y &lt;&lt; 32) \| x). |
| `OffWinWH` | `ulong` | Control VMO byte offset storing packed default window dimensions ((h &lt;&lt; 32) \| w). |
| `OffWinZOrder` | `ulong` | Control VMO byte offset storing compositor window Z-order priority. |
| `OffQuitGate` | `ulong` | Control VMO byte offset storing the launcher quit gate. |
| `OffGuestExitCode` | `ulong` | Control VMO byte offset storing the guest exit code from exit_group or ExitProcess. |
| `OffReflectedSyscalls` | `ulong` | Control VMO byte offset storing cumulative reflected SYSCALL trap count across all guest threads. |
| `OffSpawnedThreads` | `ulong` | Control VMO byte offset storing count of multi-threaded guest worker threads spawned via clone or CreateThread. |
| `OffDigestLo` | `ulong` | Control VMO byte offset storing first 8-byte stdout completion digest word. |
| `OffDigestHi` | `ulong` | Control VMO byte offset storing second 8-byte stdout completion digest word. |
| `OffPresentedFrames` | `ulong` | Control VMO byte offset storing number of Vulkan frames presented via vkQueuePresentKHR. |
| `OffTraversalDenied` | `ulong` | Control VMO byte offset storing verified count of denied path-traversal attempts. |
| `OffTitle0` | `ulong` | Control VMO byte offset storing first 8-byte inline ASCII window title chunk. |
| `OffTitle1` | `ulong` | Control VMO byte offset storing second 8-byte inline ASCII window title chunk. |
| `OffMagic` | `ulong` | Control VMO byte offset storing magic signature for bootstrap verification. |
| `OffWrittenFiles` | `ulong` | Control VMO byte offset storing count of writable files persisted to BasaltFS v2 by the sandbox. |
| `OffArgc` | `ulong` | Control VMO byte offset storing the System V CLI argument count. |
| `OffStdoutLen` | `ulong` | Control VMO byte offset storing captured plain-text guest stdout and stderr byte count. |
| `OffArgvBlob` | `ulong` | Control VMO byte offset storing consecutive null-terminated ASCII CLI argument strings. |
| `MaxArgvBlobBytes` | `ulong` | Maximum byte size of the null-terminated CLI argument blob in the control VMO. |
| `OffStdoutBlob` | `ulong` | Control VMO byte offset storing captured plain-text guest stdout and stderr output bytes. |
| `MaxStdoutBlobBytes` | `ulong` | Maximum byte capacity of the captured guest stdout and stderr buffer inside the 4 KB control VMO. |
| `TagLinuxVk` | `ulong` | Expected 8-byte ASCII completion tag emitted by APPELF.ELF ("LINUX_VK"). |
| `TagWin64Vk` | `ulong` | Expected 8-byte ASCII completion tag emitted by APPPE.EXE ("WIN64_VK"). |
| `TagRustStd` | `ulong` | Expected 8-byte ASCII completion tag emitted by APPRUST.ELF ("RUST_STD"). |
| `TagClangC` | `ulong` | Expected 8-byte ASCII completion tag emitted by APPCELF.ELF ("CLANG_C"). |
| `TagWin64C` | `ulong` | Expected 8-byte ASCII completion tag emitted by APPCWIN.EXE ("WIN64_C"). |
| `TagCppElf` | `ulong` | Expected 8-byte ASCII completion tag emitted by APPCPP.ELF ("CPP_DYN"). |
| `TagDx12Win` | `ulong` | Expected 8-byte ASCII completion tag emitted by APPDX12.EXE ("DX12_CPP"). |
