[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sip.Common.VulkanCapsuleProtocol`

**Declared access** `public`

Shared zero-copy Vulkan capsule ABI, command-buffer stream encoders, compositor RPC opcodes, and FNV-1a frame hashing helpers.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ImageTagGpuDrv` | `ulong` | 8-byte little-endian ASCII image tag for GPUDRV.EXE. |
| `ImageTagComp` | `ulong` | 8-byte little-endian ASCII image tag for COMP.EXE. |
| `ServiceTagGpuVk` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 Vulkan GPU driver capsule (GPU.VK). |
| `ServiceTagUiComp` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 desktop compositor (UI.COMP). |
| `ServiceTagUiShell` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 desktop shell (UI.SHELL). |
| `ShellOpQueryStatus` | `uint` | UI.SHELL RPC opcode querying active desktop dimensions, active shell window mask, theme preset, and focused window identifier. |
| `ShellOpSetTheme` | `uint` | UI.SHELL RPC opcode updating and persisting the active desktop chrome theme preset. |
| `ShellOpToggleWindow` | `uint` | UI.SHELL RPC opcode opening or focusing a built-in shell window (1=Session, 2=Windows Inspector). |
| `ShellOpVerifyDesktopV1` | `uint` | UI.SHELL RPC opcode running the live Desktop GUI v1 compositor verification suite. |
| `GpuBackendVirtioVtd` | `uint` | GPU backend identifier indicating live hardware virtio-gpu-pci under Intel VT-d DMA and MSI-X. |
| `GpuBackendGopFallback` | `uint` | GPU backend identifier indicating UEFI GOP write-combining physical MMIO framebuffer fallback. |
| `GpuBackendVendorPcie` | `uint` | GPU backend identifier indicating a bare-metal vendor PCIe Class 0x03 GPU hardware backend. |
| `PciVendorVirtio` | `ushort` | PCI Vendor ID for VirtIO PCIe graphics adapters. |
| `PciVendorAmd` | `ushort` | PCI Vendor ID for AMD and ATI Radeon PCIe graphics adapters. |
| `PciVendorIntel` | `ushort` | PCI Vendor ID for Intel PCIe graphics adapters. |
| `PciVendorNvidia` | `ushort` | PCI Vendor ID for NVIDIA PCIe graphics adapters. |
| `VkFormatB8G8R8A8Unorm` | `uint` | Vulkan surface pixel format identifier matching VK_FORMAT_B8G8R8A8_UNORM. |
| `VkFormatR8Unorm` | `uint` | Vulkan single-channel coverage mask format identifier matching VK_FORMAT_R8_UNORM (1 byte per pixel). |
| `VkBlendOpaque` | `uint` | Image blit blend mode performing opaque pixel row copies. |
| `VkBlendSrcOver` | `uint` | Image blit blend mode performing straight-alpha SrcOver compositing. |
| `VkBlendPremultiplied` | `uint` | Image blit blend mode performing premultiplied-alpha SrcOver compositing. |
| `VkFilterNearest` | `uint` | Scaled image blit filter mode selecting nearest-neighbor sampling. |
| `VkFilterBilinear` | `uint` | Scaled image blit filter mode selecting bilinear filtering. |
| `VkGradFlagHorizontal` | `uint` | Linear gradient flag selecting horizontal left-to-right interpolation instead of vertical top-to-bottom. |
| `VkGradFlagAlphaBlend` | `uint` | Linear gradient flag enabling SrcOver alpha blending over existing destination pixels. |
| `PresentFlagForceGopOnly` | `uint` | Present flag forcing the UEFI GOP write-combining fallback scanout path without VirtIO DMA. |
| `PresentFlagMirrorGop` | `uint` | Present flag mirroring presented VirtIO GPU scanout pixels to the UEFI GOP write-combining framebuffer. |
| `PresentFlagSkipHash` | `uint` | Present flag skipping full-frame FNV-1a scanout readback on high-rate animation frames. |
| `SubmitFlagSkipHash` | `uint` | Command-buffer submission flag skipping full-target FNV-1a readback when caller does not consume the intermediate render hash. |
| `DesktopWidth` | `uint` | Default compositor desktop scanout width in pixels. |
| `DesktopHeight` | `uint` | Default compositor desktop scanout height in pixels. |
| `DesktopStrideBytes` | `uint` | Default compositor desktop scanout stride in bytes (640 \* 4). |
| `DesktopByteLength` | `ulong` | Default compositor desktop scanout VMO byte length (640 \* 480 \* 4 = 1,228,800 bytes = 300 pages). |
| `VkOpQueryPhysicalDevice` | `uint` | GPU.VK RPC opcode querying physical adapter identity, backend kind, scanout size, and DMA/IRQ counters. |
| `VkOpRegisterImageVmo` | `uint` | GPU.VK RPC opcode registering a linearly transferred image VMO grant and binding it into hardware IOMMU SLPT. |
| `VkOpUnregisterImageVmo` | `uint` | GPU.VK RPC opcode detaching, unbinding, unmapping, and closing a registered image VMO slot. |
| `VkOpRegisterCommandVmo` | `uint` | GPU.VK RPC opcode registering a per-session read-only Vulkan command buffer VMO grant. |
| `VkOpCreateTimelineSemaphore` | `uint` | GPU.VK RPC opcode registering a 4 KB shared Vulkan timeline semaphore VMO grant. |
| `VkOpDestroyTimelineSemaphore` | `uint` | GPU.VK RPC opcode unmapping and closing a registered Vulkan timeline semaphore VMO slot. |
| `VkOpSubmitCommandBuffer` | `uint` | GPU.VK RPC opcode executing a bounded Vulkan command stream with optional timeline wait and signal values. |
| `VkOpPresentScanout` | `uint` | GPU.VK RPC opcode presenting a registered image VMO over virtio-gpu-pci DMA and/or UEFI GOP WC scanout. |
| `VkOpQueryVendorGpu` | `uint` | GPU.VK RPC opcode querying bare-metal vendor PCIe GPU identity, mapped BAR sizes, hardware blit count, and VRAM scanout digest. |
| `VkOpSignalTimeline` | `uint` | GPU.VK RPC opcode monotonically advancing a writable timeline semaphore and waking satisfied waiters. |
| `VkOpWaitTimeline` | `uint` | GPU.VK RPC opcode blocking until a timeline semaphore reaches or exceeds a target 64-bit value. |
| `VkOpImportTimelineSemaphore` | `uint` | GPU.VK RPC opcode importing an existing 4 KB shared timeline semaphore VMO without overwriting its counter. |
| `VkOpQueryDisplayInfo` | `uint` | GPU.VK RPC opcode querying display geometry, refresh rate, scanout count, scale factor, and last present timestamp. |
| `VkOpWaitVSync` | `uint` | GPU.VK RPC opcode returning current VSync sequence and next vblank TSC, or parking until a target sequence presents. |
| `VkOpUnregisterCommandVmo` | `uint` | GPU.VK RPC opcode unmapping and closing a registered command buffer VMO slot. |
| `VkOpInjectCrashForTest` | `uint` | Controlled fault-injection opcode triggering deterministic GPUDRV.EXE crash for supervised VT-d respawn verification. |
| `CompOpCreateWindow` | `uint` | UI.COMP RPC opcode creating a positioned, Z-ordered compositor client window. |
| `CompOpAttachSwapchainVmo` | `uint` | UI.COMP RPC opcode attaching a client swapchain surface VMO grant to an existing window. |
| `AttachFlagServerAlloc` | `uint` | `CompOpAttachSwapchainVmo` flag requesting `UI.COMP` to allocate the root swapchain VMO and return a derived RW client grant. |
| `CompOpPresentWindow` | `uint` | UI.COMP RPC opcode compositing all active windows and presenting the next double-buffered desktop frame. |
| `CompOpDestroyWindow` | `uint` | UI.COMP RPC opcode destroying a client window and releasing its swapchain VMO grants. |
| `CompOpQueryStats` | `uint` | UI.COMP RPC opcode querying active window count, composited frame count, last frame digest, and GPU reconnect stats. |
| `CompOpPointerInput` | `uint` | UI.COMP RPC opcode delivering pointer coordinates and button state for window hit-testing, focus, and Z-order raise. |
| `WindowFlagChromeless` | `uint` | Window creation flag marking a chromeless pinned surface such as the desktop top telemetry bar. |
| `WindowFlagSharedTitleBar` | `uint` | Window creation flag enabling shared title bar interactive regions drawn by the client. |
| `WindowFlagCustomChrome` | `uint` | Window creation flag designating application-drawn custom chrome without server title bar rendering. |
| `WindowFlagAlwaysOnTop` | `uint` | Window flag pinning a window into the Always on top stacking layer above normal windows. |
| `WindowFlagModal` | `uint` | Window flag marking a parent-blocking modal dialog. |
| `WindowFlagModelessTool` | `uint` | Window flag marking a non-blocking modeless tool window stacked above its owner. |
| `WindowFlagPopupMenu` | `uint` | Window flag marking a transient popup or context menu surface. |
| `WindowFlagTrustedOverlay` | `uint` | Privileged window flag reserving the topmost trusted permission prompt layer. |
| `WindowFlagShellOverlay` | `uint` | Privileged window flag reserving the shell overlay layer such as Open Edge and Start. |
| `WindowFlagBorderlessFullscreen` | `uint` | Window flag marking borderless fullscreen presentation hiding chrome and Open Edge. |
| `WindowFlagTransparent` | `uint` | Window flag enabling SrcOver alpha blending during compositor scanout blitting. |
| `WindowStateFloating` | `uint` | Window state value indicating a free-floating window. |
| `WindowStateMaximized` | `uint` | Window state value indicating a maximized window filling the display. |
| `WindowStateMinimized` | `uint` | Window state value indicating a hidden minimized window. |
| `WindowStateSnapLeft` | `uint` | Window state value indicating a left-half Flush split snap. |
| `WindowStateSnapRight` | `uint` | Window state value indicating a right-half Flush split snap. |
| `WindowStateSnapTopLeft` | `uint` | Window state value indicating a top-left quadrant Flush split snap. |
| `WindowStateSnapTopRight` | `uint` | Window state value indicating a top-right quadrant Flush split snap. |
| `WindowStateSnapBottomLeft` | `uint` | Window state value indicating a bottom-left quadrant Flush split snap. |
| `WindowStateSnapBottomRight` | `uint` | Window state value indicating a bottom-right quadrant Flush split snap. |
| `WindowStateFullscreen` | `uint` | Window state value indicating borderless fullscreen presentation. |
| `WindowActionRestoreStep` | `uint` | Window state action restoring one placement history step backward. |
| `WindowActionMaximize` | `uint` | Window state action maximizing the window to the active display. |
| `WindowActionMinimize` | `uint` | Window state action minimizing the window. |
| `WindowActionSnapLeft` | `uint` | Window state action snapping the window to the left half. |
| `WindowActionSnapRight` | `uint` | Window state action snapping the window to the right half. |
| `WindowActionSnapTopLeft` | `uint` | Window state action snapping the window to the top-left quadrant. |
| `WindowActionSnapTopRight` | `uint` | Window state action snapping the window to the top-right quadrant. |
| `WindowActionSnapBottomLeft` | `uint` | Window state action snapping the window to the bottom-left quadrant. |
| `WindowActionSnapBottomRight` | `uint` | Window state action snapping the window to the bottom-right quadrant. |
| `WindowActionFullscreen` | `uint` | Window state action entering borderless fullscreen presentation. |
| `WindowActionToggleAlwaysOnTop` | `uint` | Window state action toggling the Always on top layer flag. |
| `WindowActionExitFullscreen` | `uint` | Window state action exiting borderless fullscreen back to the prior state. |
| `WorkspaceOpQuery` | `uint` | Workspace management sub-operation querying active workspace metadata. |
| `WorkspaceOpSwitchTo` | `uint` | Workspace management sub-operation switching linked displays to an explicit workspace index. |
| `WorkspaceOpSwitchDelta` | `uint` | Workspace management sub-operation stepping linked displays by a signed delta. |
| `WorkspaceOpCreate` | `uint` | Workspace management sub-operation creating a new linked workspace. |
| `WorkspaceOpRename` | `uint` | Workspace management sub-operation renaming an existing workspace. |
| `WorkspaceOpRemoveEmpty` | `uint` | Workspace management sub-operation removing an empty workspace. |
| `FlushAxisVertical` | `uint` | Flush split axis selecting the shared vertical column divider. |
| `FlushAxisHorizontalLeft` | `uint` | Flush split axis selecting the left column horizontal divider. |
| `FlushAxisHorizontalRight` | `uint` | Flush split axis selecting the right column horizontal divider. |
| `FlushAxisCenterVertical` | `uint` | Flush split axis centering the vertical divider at 50 percent. |
| `FlushAxisCenterHorizontal` | `uint` | Flush split axis centering both horizontal dividers at 50 percent. |
| `FlushAxisCenterAll` | `uint` | Flush split axis centering all dividers into equal quadrants. |
| `DisplayTopoOpQuery` | `uint` | Display topology operation querying configured logical displays. |
| `DisplayTopoOpSetSecondary` | `uint` | Display topology operation configuring or updating the simulated secondary display bounds. |
| `DisplayTopoOpDisconnect` | `uint` | Display topology operation simulating secondary display disconnect and window recovery. |
| `DisplayTopoOpReconnect` | `uint` | Display topology operation simulating secondary display reconnect and placement restore. |
| `WindowRelationOpSet` | `uint` | Relation sub-operation assigning parent window, modal flag, and application group tag. |
| `WindowRelationOpSharedRect` | `uint` | Relation sub-operation defining the interactive application control rectangle inside a shared title bar. |
| `WindowRelationOpAttention` | `uint` | Relation sub-operation updating a window attention request without stealing focus. |
| `WindowMetaFlagAttention` | `uint` | Extended window metadata flag indicating an active attention request. |
| `WindowMetaFlagAlwaysOnTop` | `uint` | Extended window metadata flag indicating Always on top stacking. |
| `WindowMetaFlagMinimized` | `uint` | Extended window metadata flag indicating a minimized window. |
| `WindowMetaFlagDisplaced` | `uint` | Extended window metadata flag indicating temporary display-disconnect displacement. |
| `CompOpQueryPacingStats` | `uint` | UI.COMP RPC opcode querying composited frame count, partial-damage frame count, and recent/max frame cycle pacing counters. |
| `CompOpListWindows` | `uint` | UI.COMP RPC opcode writing 64-byte active window records into a caller-transferred 4 KB output VMO grant. |
| `CompOpFocusWindow` | `uint` | UI.COMP RPC opcode focusing and raising a window by its one-based identifier. |
| `CompOpMoveWindow` | `uint` | UI.COMP RPC opcode moving a window to new screen coordinates ((y &lt;&lt; 32) \| x). |
| `CompOpResizeWindow` | `uint` | UI.COMP RPC opcode updating a window visible extent ((h &lt;&lt; 32) \| w). |
| `CompOpCloseWindow` | `uint` | UI.COMP RPC opcode closing any active window by its one-based identifier. |
| `CompOpPresentDesktop` | `uint` | UI.COMP RPC opcode compositing and presenting any pending desktop, cursor, or window-chrome damage. |
| `CompOpQueryDesktopGeometry` | `uint` | UI.COMP RPC opcode querying active desktop width, height, HiDPI UI scale, cursor coordinates, and focused window identifier. |
| `CompOpKeyInput` | `uint` | UI.COMP RPC opcode delivering a keyboard press or release event to the currently focused client window. |
| `CompOpPollEvent` | `uint` | UI.COMP RPC opcode popping one queued input or window lifecycle event for the calling client session. |
| `CompOpSubscribeEvents` | `uint` | UI.COMP RPC opcode attaching a server-owned 4 KB SPSC event ring VMO and wake channel endpoint for tickless event delivery. |
| `CompOpSetWindowTitle` | `uint` | UI.COMP RPC opcode updating an existing window ASCII title from inline name0 and name1 words. |
| `CompOpSetTheme` | `uint` | UI.COMP RPC opcode selecting the active interactive desktop chrome theme preset. |
| `CompOpQueryDisplayInfo` | `uint` | UI.COMP RPC opcode querying active display dimensions, refresh rate, display count, scale factor, and present sequence. |
| `CompOpSetWindowState` | `uint` | UI.COMP RPC opcode applying a Desktop GUI v1 window state transition or Always on top toggle. |
| `CompOpSetWindowPin` | `uint` | UI.COMP RPC opcode assigning or clearing a lifetime-bound numbered switcher pin (1..9) on a window. |
| `CompOpSetWindowWorkspace` | `uint` | UI.COMP RPC opcode moving a window to another linked workspace without changing the active workspace. |
| `CompOpManageWorkspace` | `uint` | UI.COMP RPC opcode querying, switching, creating, renaming, or removing empty linked workspaces. |
| `CompOpSetWindowRelation` | `uint` | UI.COMP RPC opcode updating window parent/group relations, shared title bar rects, or attention requests. |
| `CompOpAdjustFlushDivider` | `uint` | UI.COMP RPC opcode adjusting or centering Flush split dividers in the active workspace. |
| `CompOpSetShellInsets` | `uint` | UI.COMP RPC opcode configuring Open Edge reserved display insets and registering the shell action subscriber. |
| `CompOpPointerWheel` | `uint` | UI.COMP RPC opcode routing pointer scroll wheel deltas to the window under the cursor without raising or focusing it. |
| `CompOpSimulateDisplayTopology` | `uint` | UI.COMP RPC opcode simulating logical display topology changes for disconnect and reconnect recovery testing. |
| `CompOpSetPointerCapture` | `uint` | UI.COMP RPC opcode enabling or releasing relative pointer capture on a focused window (arg0 = winId, arg1 = 1 enable or 0 release). |
| `CompOpPingClient` | `uint` | UI.COMP RPC opcode sending a liveness ping (flags = 0), owner pong (flags = 1), or querying responsiveness (flags = 2). |
| `CompOpSetBrightness` | `uint` | UI.COMP RPC opcode setting (flags = 0, arg0 = 10..100 percent) or querying (flags = 1) compositor display dimming brightness. |
| `CompThemeSlateDark` | `uint` | Built-in dark slate and sky interactive desktop theme preset. |
| `CompThemeMidnightIndigo` | `uint` | Built-in deep midnight indigo interactive desktop theme preset. |
| `CompThemeGraphiteLight` | `uint` | Built-in crisp light graphite interactive desktop theme preset. |
| `CompKeyFlagRelease` | `uint` | Key input flag indicating a key release event rather than a key press. |
| `CompEventNone` | `uint` | Compositor client event kind indicating no event is pending. |
| `CompEventPointerMove` | `uint` | Compositor client event kind for window-local pointer motion (Param0 = X, Param1 = Y, Param2 = buttons, Param3 = modifiers). |
| `CompEventPointerDown` | `uint` | Compositor client event kind for window-local pointer button press (Param0 = X, Param1 = Y, Param2 = button, Param3 = buttons). |
| `CompEventPointerUp` | `uint` | Compositor client event kind for window-local pointer button release (Param0 = X, Param1 = Y, Param2 = button, Param3 = buttons). |
| `CompEventPointerLeave` | `uint` | Compositor client event kind when the pointer leaves a window surface (Param0 = buttons). |
| `CompEventPointerWheel` | `uint` | Compositor client event kind for pointer scroll wheel input (Param0 = signed deltaX, Param1 = signed deltaY, Param2 = modifiers). |
| `CompEventKeyDown` | `uint` | Compositor client event kind for keyboard key press (Param0 = keyCode, Param1 = modifiers, Param2 = unicodeChar). |
| `CompEventKeyUp` | `uint` | Compositor client event kind for keyboard key release (Param0 = keyCode, Param1 = modifiers, Param2 = unicodeChar). |
| `CompEventFocusChanged` | `uint` | Compositor client event kind when a window gains or loses keyboard focus (Param0 = 1 focused or 0 unfocused). |
| `CompEventMoved` | `uint` | Compositor client event kind when a window position changes (Param0 = x, Param1 = y). |
| `CompEventResized` | `uint` | Compositor client event kind when a window size or DPI scale changes (Param0 = width, Param1 = height, Param2 = uiScale). |
| `CompEventCloseRequested` | `uint` | Compositor client event kind requesting that the owning client close its window. |
| `CompEventWindowMenuRequested` | `uint` | Compositor event kind requesting the window menu for a target window. |
| `CompEventShellAction` | `uint` | Compositor event kind delivering a privileged shell action notification (Param0 = ShellAction\*). |
| `CompEventStateChanged` | `uint` | Compositor event kind notifying a window owner of a state transition (Param0 = state, Param1 = flags). |
| `CompEventPointerRelative` | `uint` | Compositor event kind delivering relative pointer motion while captured (Param0 = signed dx, Param1 = signed dy, Param2 = buttons, Param3 = modifiers). |
| `CompEventCaptureChanged` | `uint` | Compositor event kind notifying a window owner when pointer capture changes (Param0 = 1 captured or 0 released). |
| `CompEventPing` | `uint` | Compositor event kind requesting a liveness pong echo from a window owner (Param0 = nonce). |
| `ShellActionToggleStart` | `uint` | Shell action toggling the Start panel over Open Edge. |
| `ShellActionSwitcherOpen` | `uint` | Shell action opening the Alt + Tab window switcher overlay. |
| `ShellActionSwitcherStep` | `uint` | Shell action stepping selection inside the Alt + Tab switcher (Param1 = signed delta). |
| `ShellActionSwitcherCommit` | `uint` | Shell action committing the active Alt + Tab switcher selection. |
| `ShellActionSwitcherCancel` | `uint` | Shell action cancelling the Alt + Tab switcher without altering focus history. |
| `ShellActionSwitcherPinJump` | `uint` | Shell action jumping to a numbered switcher pin (Param1 = pin 1..9). |
| `ShellActionWorkspaceOverview` | `uint` | Shell action toggling the Super + Tab workspace overview. |
| `ShellActionWorkspaceChanged` | `uint` | Shell action reporting a linked workspace switch (Param1 = active workspace id). |
| `ShellActionAttentionChanged` | `uint` | Shell action reporting a background attention flag change (Param1 = window id, Param2 = active). |
| `ShellActionRevealOpenEdge` | `uint` | Shell action requesting temporary reveal of Open Edge over a maximized window. |
| `ShellActionFullscreenRecovery` | `uint` | Shell action signalling fullscreen recovery and input-capture release (Param1 = targetWinId, Param2 = flags: bit 0 wasFullscreen, bit 1 wasCaptured, bit 2 isStalled). |
| `ShellActionWindowListChanged` | `uint` | Shell action signalling a change to window list membership, state, or pin assignment. |
| `CompEventRingMagic` | `ulong` | Magic signature validating an initialized 4 KB UI.COMP SPSC client event ring VMO. |
| `CompEventRingVersion` | `uint` | Wire version of the 4 KB UI.COMP SPSC client event ring header. |
| `CompEventRingSlots` | `uint` | Slot capacity of the 4 KB UI.COMP SPSC client event ring (64 entries of 32 bytes). |
| `CompEventRingSlotMask` | `uint` | Power-of-two index mask for the 64-slot UI.COMP SPSC client event ring. |
| `CompEventRingSlotsOffset` | `ulong` | Byte offset from the start of a 4 KB event ring VMO to slot 0. |
| `CompEventSlotStride` | `ulong` | Byte stride of one compositor event slot inside the 4 KB event ring VMO. |
| `VkCmdBeginRendering` | `uint` | Vulkan command packet opcode beginning a rendering pass on a registered target image (24 bytes). |
| `VkCmdClearColorRect` | `uint` | Vulkan command packet opcode clearing a clipped axis-aligned rectangle (32 bytes). |
| `VkCmdDrawGradientTriangle` | `uint` | Vulkan command packet opcode rasterizing a deterministic integer-barycentric gradient triangle (48 bytes). |
| `VkCmdBlitImage` | `uint` | Vulkan command packet opcode blitting a clipped source image region into the active render target (40 bytes). |
| `VkCmdComputeXorPattern` | `uint` | Vulkan command packet opcode executing a deterministic compute-style XOR tile fill (32 bytes). |
| `VkCmdPipelineBarrier` | `uint` | Vulkan command packet opcode issuing an explicit memory pipeline barrier (16 bytes). |
| `VkCmdEndRendering` | `uint` | Vulkan command packet opcode ending the active rendering pass (16 bytes). |
| `VkCmdSetScissor` | `uint` | Vulkan command packet opcode configuring the active render-pass scissor clip rectangle (24 bytes). |
| `VkCmdDrawRoundedRect` | `uint` | Vulkan command packet opcode rasterizing an anti-aliased SDF rounded rectangle with optional border (48 bytes). |
| `VkCmdDrawBoxShadow` | `uint` | Vulkan command packet opcode rasterizing an exterior-only soft rounded drop shadow (48 bytes). |
| `VkCmdDrawLinearGradientRect` | `uint` | Vulkan command packet opcode rasterizing a clipped linear-gradient rectangle with optional corner rounding (48 bytes). |
| `VkCmdBlitAlphaMask` | `uint` | Vulkan command packet opcode blitting an R8_UNORM alpha coverage mask or glyph tile with BGRA tint (40 bytes). |
| `VkCmdBlitImageScaled` | `uint` | Vulkan command packet opcode blitting a scaled and optionally tinted BGRA8888 source rectangle with nearest or bilinear filtering (56 bytes). |
| `VkCmdDrawLine` | `uint` | Vulkan command packet opcode rasterizing a scissor-clipped anti-aliased round-cap line segment (40 bytes). |
| `VkCmdPushScissor` | `uint` | Vulkan command packet opcode pushing an intersected child scissor clip rectangle onto the render-pass clip stack (24 bytes). |
| `VkCmdPopScissor` | `uint` | Vulkan command packet opcode popping the top scissor clip rectangle from the render-pass clip stack (16 bytes). |

[WriteCmdBeginRendering](#writecmdbeginrendering) / [WriteCmdClearColorRect](#writecmdclearcolorrect) / [WriteCmdDrawGradientTriangle](#writecmddrawgradienttriangle) / [WriteCmdBlitImage](#writecmdblitimage) / [WriteCmdComputeXorPattern](#writecmdcomputexorpattern) / [WriteCmdPipelineBarrier](#writecmdpipelinebarrier) / [WriteCmdEndRendering](#writecmdendrendering) / [WriteCmdSetScissor](#writecmdsetscissor) / [WriteCmdDrawRoundedRect](#writecmddrawroundedrect) / [WriteCmdDrawBoxShadow](#writecmddrawboxshadow) / [WriteCmdDrawLinearGradientRect](#writecmddrawlineargradientrect) / [WriteCmdBlitAlphaMask](#writecmdblitalphamask) / [WriteCmdBlitImageScaled](#writecmdblitimagescaled) / [WriteCmdDrawLine](#writecmddrawline) / [WriteCmdPushScissor](#writecmdpushscissor) / [WriteCmdPopScissor](#writecmdpopscissor) / [PackU32Pair](#packu32pair) / [UnpackLowU32](#unpacklowu32) / [UnpackHighU32](#unpackhighu32) / [InitEventRing](#initeventring) / [TryPushEvent](#trypushevent) / [TryPopEvent](#trypopevent) / [PackWindowMeta](#packwindowmeta) / [UnpackWindowState](#unpackwindowstate) / [UnpackWindowWorkspace](#unpackwindowworkspace) / [UnpackWindowPin](#unpackwindowpin) / [UnpackWindowParent](#unpackwindowparent) / [UnpackWindowMetaFlags](#unpackwindowmetaflags) / [ComputeFnv1a64Aligned8](#computefnv1a64aligned8)

### WriteCmdBeginRendering

```csharp
public static ulong WriteCmdBeginRendering(
    ulong bufVaddr,
    ulong offset,
    uint targetImageId,
    uint loadOp,
    uint clearColorBgra
)
```

Writes a 24-byte VkCmdBeginRendering packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `targetImageId` | Registered target image identifier. |
| `loadOp` | Zero to preserve existing pixels, or 1 to clear the entire target image. |
| `clearColorBgra` | 32-bit B8G8R8A8 clear color value. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdClearColorRect

```csharp
public static ulong WriteCmdClearColorRect(
    ulong bufVaddr,
    ulong offset,
    uint x,
    uint y,
    uint width,
    uint height,
    uint colorBgra
)
```

Writes a 32-byte VkCmdClearColorRect packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x` | Left pixel coordinate. |
| `y` | Top pixel coordinate. |
| `width` | Rectangle width in pixels. |
| `height` | Rectangle height in pixels. |
| `colorBgra` | 32-bit B8G8R8A8 fill color. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdDrawGradientTriangle

```csharp
public static ulong WriteCmdDrawGradientTriangle(
    ulong bufVaddr,
    ulong offset,
    int x0,
    int y0,
    uint color0Bgra,
    int x1,
    int y1,
    uint color1Bgra,
    int x2,
    int y2,
    uint color2Bgra
)
```

Writes a 48-byte VkCmdDrawGradientTriangle packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x0` | First vertex X coordinate. |
| `y0` | First vertex Y coordinate. |
| `color0Bgra` | First vertex B8G8R8A8 color. |
| `x1` | Second vertex X coordinate. |
| `y1` | Second vertex Y coordinate. |
| `color1Bgra` | Second vertex B8G8R8A8 color. |
| `x2` | Third vertex X coordinate. |
| `y2` | Third vertex Y coordinate. |
| `color2Bgra` | Third vertex B8G8R8A8 color. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdBlitImage

```csharp
public static ulong WriteCmdBlitImage(
    ulong bufVaddr,
    ulong offset,
    uint srcImageId,
    uint blendMode,
    uint srcX,
    uint srcY,
    uint dstX,
    uint dstY,
    uint width,
    uint height
)
```

Writes a 40-byte VkCmdBlitImage packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `srcImageId` | Registered source image identifier. |
| `blendMode` | Zero for opaque row copy, or 1 for SrcOver alpha blending. |
| `srcX` | Source region left X coordinate. |
| `srcY` | Source region top Y coordinate. |
| `dstX` | Destination region left X coordinate. |
| `dstY` | Destination region top Y coordinate. |
| `width` | Blit width in pixels. |
| `height` | Blit height in pixels. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdComputeXorPattern

```csharp
public static ulong WriteCmdComputeXorPattern(
    ulong bufVaddr,
    ulong offset,
    uint x,
    uint y,
    uint width,
    uint height,
    uint seedMask
)
```

Writes a 32-byte VkCmdComputeXorPattern packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x` | Region left X coordinate. |
| `y` | Region top Y coordinate. |
| `width` | Region width in pixels. |
| `height` | Region height in pixels. |
| `seedMask` | Deterministic 32-bit pattern bias. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdPipelineBarrier

```csharp
public static ulong WriteCmdPipelineBarrier(
    ulong bufVaddr,
    ulong offset,
    uint srcStageMask,
    uint dstStageMask
)
```

Writes a 16-byte VkCmdPipelineBarrier packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `srcStageMask` | Source pipeline stage mask. |
| `dstStageMask` | Destination pipeline stage mask. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdEndRendering

```csharp
public static ulong WriteCmdEndRendering(ulong bufVaddr, ulong offset, uint flags)
```

Writes a 16-byte VkCmdEndRendering packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `flags` | Optional end-of-pass flags. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdSetScissor

```csharp
public static ulong WriteCmdSetScissor(
    ulong bufVaddr,
    ulong offset,
    uint x,
    uint y,
    uint width,
    uint height
)
```

Writes a 24-byte VkCmdSetScissor packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x` | Scissor left X coordinate in pixels. |
| `y` | Scissor top Y coordinate in pixels. |
| `width` | Scissor width in pixels (0 resets scissor to full target bounds). |
| `height` | Scissor height in pixels (0 resets scissor to full target bounds). |

**Returns** Updated byte offset after writing the packet.

### WriteCmdDrawRoundedRect

```csharp
public static ulong WriteCmdDrawRoundedRect(
    ulong bufVaddr,
    ulong offset,
    int x,
    int y,
    uint width,
    uint height,
    uint radiusPx,
    uint borderPx,
    uint fillBgra,
    uint borderBgra,
    uint flags
)
```

Writes a 48-byte VkCmdDrawRoundedRect packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x` | Rectangle left X coordinate in pixels. |
| `y` | Rectangle top Y coordinate in pixels. |
| `width` | Rectangle width in pixels. |
| `height` | Rectangle height in pixels. |
| `radiusPx` | Uniform corner radius in pixels. |
| `borderPx` | Inner border thickness in pixels (0 for fill only). |
| `fillBgra` | 32-bit B8G8R8A8 interior fill color. |
| `borderBgra` | 32-bit B8G8R8A8 border stroke color. |
| `flags` | Optional corner bitmask flags (0 = all corners rounded, 1 = top corners only, 2 = bottom corners only). |

**Returns** Updated byte offset after writing the packet.

### WriteCmdDrawBoxShadow

```csharp
public static ulong WriteCmdDrawBoxShadow(
    ulong bufVaddr,
    ulong offset,
    int x,
    int y,
    uint width,
    uint height,
    uint radiusPx,
    uint blurPx,
    int spreadPx,
    uint colorBgra,
    int offsetX,
    int offsetY
)
```

Writes a 48-byte VkCmdDrawBoxShadow packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x` | Casting box left X coordinate in pixels. |
| `y` | Casting box top Y coordinate in pixels. |
| `width` | Casting box width in pixels. |
| `height` | Casting box height in pixels. |
| `radiusPx` | Casting box corner radius in pixels. |
| `blurPx` | Gaussian shadow blur radius in pixels. |
| `spreadPx` | Signed outward shadow spread in pixels. |
| `colorBgra` | 32-bit B8G8R8A8 shadow color including alpha. |
| `offsetX` | Horizontal shadow offset in pixels. |
| `offsetY` | Vertical shadow offset in pixels. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdDrawLinearGradientRect

```csharp
public static ulong WriteCmdDrawLinearGradientRect(
    ulong bufVaddr,
    ulong offset,
    int x,
    int y,
    uint width,
    uint height,
    uint startBgra,
    uint endBgra,
    uint radiusPx,
    uint flags
)
```

Writes a 48-byte VkCmdDrawLinearGradientRect packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x` | Rectangle left X coordinate in pixels. |
| `y` | Rectangle top Y coordinate in pixels. |
| `width` | Rectangle width in pixels. |
| `height` | Rectangle height in pixels. |
| `startBgra` | Start edge B8G8R8A8 color (top or left). |
| `endBgra` | End edge B8G8R8A8 color (bottom or right). |
| `radiusPx` | Optional corner radius in pixels (0 for sharp rectangle). |
| `flags` | Gradient orientation, blend, and corner flags (`VkGradFlag*`). |

**Returns** Updated byte offset after writing the packet.

### WriteCmdBlitAlphaMask

```csharp
public static ulong WriteCmdBlitAlphaMask(
    ulong bufVaddr,
    ulong offset,
    uint srcImageId,
    uint tintBgra,
    uint srcX,
    uint srcY,
    int dstX,
    int dstY,
    uint width,
    uint height
)
```

Writes a 40-byte VkCmdBlitAlphaMask packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `srcImageId` | Registered R8_UNORM coverage mask or glyph atlas image identifier. |
| `tintBgra` | 32-bit B8G8R8A8 foreground tint color including alpha. |
| `srcX` | Source region left X coordinate. |
| `srcY` | Source region top Y coordinate. |
| `dstX` | Destination region left X coordinate. |
| `dstY` | Destination region top Y coordinate. |
| `width` | Blit width in pixels. |
| `height` | Blit height in pixels. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdBlitImageScaled

```csharp
public static ulong WriteCmdBlitImageScaled(
    ulong bufVaddr,
    ulong offset,
    uint srcImageId,
    uint blendMode,
    uint filterMode,
    uint srcX,
    uint srcY,
    uint srcWidth,
    uint srcHeight,
    int dstX,
    int dstY,
    uint dstWidth,
    uint dstHeight,
    uint tintBgra
)
```

Writes a 56-byte VkCmdBlitImageScaled packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `srcImageId` | Registered BGRA8888 source image identifier. |
| `blendMode` | Blend mode (`VkBlendOpaque`, `VkBlendSrcOver`, or `VkBlendPremultiplied`). |
| `filterMode` | Sampling filter (`VkFilterNearest` or `VkFilterBilinear`). |
| `srcX` | Source rectangle left X coordinate in pixels. |
| `srcY` | Source rectangle top Y coordinate in pixels. |
| `srcWidth` | Source rectangle width in pixels. |
| `srcHeight` | Source rectangle height in pixels. |
| `dstX` | Signed destination rectangle left X coordinate in pixels. |
| `dstY` | Signed destination rectangle top Y coordinate in pixels. |
| `dstWidth` | Destination rectangle width in pixels. |
| `dstHeight` | Destination rectangle height in pixels. |
| `tintBgra` | Optional 32-bit B8G8R8A8 modulation tint (`0xFFFFFFFF` for untinted). |

**Returns** Updated byte offset after writing the packet.

### WriteCmdDrawLine

```csharp
public static ulong WriteCmdDrawLine(
    ulong bufVaddr,
    ulong offset,
    int x0,
    int y0,
    int x1,
    int y1,
    uint thickness256,
    uint colorBgra
)
```

Writes a 40-byte VkCmdDrawLine packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x0` | Start endpoint X coordinate in pixels. |
| `y0` | Start endpoint Y coordinate in pixels. |
| `x1` | End endpoint X coordinate in pixels. |
| `y1` | End endpoint Y coordinate in pixels. |
| `thickness256` | Stroke thickness in 1/256-pixel fixed-point units (256 = 1 px). |
| `colorBgra` | 32-bit B8G8R8A8 stroke color including alpha. |

**Returns** Updated byte offset after writing the packet.

### WriteCmdPushScissor

```csharp
public static ulong WriteCmdPushScissor(
    ulong bufVaddr,
    ulong offset,
    uint x,
    uint y,
    uint width,
    uint height
)
```

Writes a 24-byte VkCmdPushScissor packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |
| `x` | Child scissor left X coordinate in pixels. |
| `y` | Child scissor top Y coordinate in pixels. |
| `width` | Child scissor width in pixels (0 yields an empty clip). |
| `height` | Child scissor height in pixels (0 yields an empty clip). |

**Returns** Updated byte offset after writing the packet.

### WriteCmdPopScissor

```csharp
public static ulong WriteCmdPopScissor(ulong bufVaddr, ulong offset)
```

Writes a 16-byte VkCmdPopScissor packet into `bufVaddr` at `offset`.

| Parameter | Description |
| --- | --- |
| `bufVaddr` | Writable command buffer virtual base address. |
| `offset` | Current 8-byte-aligned byte cursor inside the command buffer. |

**Returns** Updated byte offset after writing the packet.

### PackU32Pair

```csharp
public static ulong PackU32Pair(uint low, uint high)
```

Packs two 32-bit unsigned integers into one 64-bit wire word (low in bits 0..31, high in bits 32..63).

| Parameter | Description |
| --- | --- |
| `low` | Low 32-bit value. |
| `high` | High 32-bit value. |

**Returns** Packed 64-bit wire word.

### UnpackLowU32

```csharp
public static uint UnpackLowU32(ulong packed)
```

Unpacks the low 32-bit unsigned integer from a packed 64-bit wire word.

| Parameter | Description |
| --- | --- |
| `packed` | Packed 64-bit wire word. |

**Returns** Low 32-bit value.

### UnpackHighU32

```csharp
public static uint UnpackHighU32(ulong packed)
```

Unpacks the high 32-bit unsigned integer from a packed 64-bit wire word.

| Parameter | Description |
| --- | --- |
| `packed` | Packed 64-bit wire word. |

**Returns** High 32-bit value.

### InitEventRing

```csharp
public static void InitEventRing(ulong ringVaddr)
```

Initializes a 4 KB UI.COMP SPSC client event ring header at `ringVaddr`.

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Writable virtual base address of the 4 KB event ring VMO. |

### TryPushEvent

```csharp
public static bool TryPushEvent(
    ulong ringVaddr,
    uint windowId,
    uint eventKind,
    uint param0,
    uint param1,
    uint param2,
    uint param3,
    ulong timestampTsc
)
```

Pushes one 32-byte compositor event into the 4 KB SPSC event ring at `ringVaddr` without blocking.

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Writable virtual base address of the initialized 4 KB event ring VMO. |
| `windowId` | Target one-based window identifier, or 0 for desktop-level events. |
| `eventKind` | Event kind constant ([`VulkanCapsuleProtocol.CompEventPointerMove`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-VulkanCapsuleProtocol)..). |
| `param0` | First 32-bit event payload word. |
| `param1` | Second 32-bit event payload word. |
| `param2` | Third 32-bit event payload word. |
| `param3` | Fourth 32-bit event payload word. |
| `timestampTsc` | Monotonic TSC timestamp captured when the event was produced. |

**Returns** True when the event was written, or false when the ring header was invalid or full.

### TryPopEvent

```csharp
public static bool TryPopEvent(
    ulong ringVaddr,
    out uint windowId,
    out uint eventKind,
    out uint param0,
    out uint param1,
    out uint param2,
    out uint param3,
    out ulong timestampTsc
)
```

Pops the next pending 32-byte compositor event from the 4 KB SPSC event ring at `ringVaddr`.

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Writable virtual base address of the initialized 4 KB event ring VMO. |
| `windowId` | Receives the one-based target window identifier. |
| `eventKind` | Receives the event kind constant. |
| `param0` | Receives the first 32-bit payload word. |
| `param1` | Receives the second 32-bit payload word. |
| `param2` | Receives the third 32-bit payload word. |
| `param3` | Receives the fourth 32-bit payload word. |
| `timestampTsc` | Receives the producer monotonic TSC timestamp. |

**Returns** True when an event was popped, or false when the ring is empty or uninitialized.

### PackWindowMeta

```csharp
public static uint PackWindowMeta(
    uint state,
    uint workspaceId,
    uint pinNumber,
    uint parentWindowId,
    uint metaFlags
)
```

Packs Desktop GUI v1 window state, workspace, pin, parent, and metadata flags into a 32-bit wire field.

| Parameter | Description |
| --- | --- |
| `state` | Window state constant (`WindowState*`). |
| `workspaceId` | Zero-based linked workspace identifier (`0..15`). |
| `pinNumber` | Numbered switcher pin (`0` or `1..9`). |
| `parentWindowId` | Owning parent window identifier (`0..64`). |
| `metaFlags` | Metadata flag bitmask (`WindowMetaFlag*`). |

**Returns** Packed 32-bit metadata word stored at offset `0x30` in `CompOpListWindows` records.

### UnpackWindowState

```csharp
public static uint UnpackWindowState(uint packedMeta)
```

Extracts the window state constant (`0..15`) from a packed metadata word.

| Parameter | Description |
| --- | --- |
| `packedMeta` | Packed metadata word from record offset `0x30`. |

**Returns** Decoded `WindowState*` value.

### UnpackWindowWorkspace

```csharp
public static uint UnpackWindowWorkspace(uint packedMeta)
```

Extracts the linked workspace identifier (`0..15`) from a packed metadata word.

| Parameter | Description |
| --- | --- |
| `packedMeta` | Packed metadata word from record offset `0x30`. |

**Returns** Zero-based workspace index.

### UnpackWindowPin

```csharp
public static uint UnpackWindowPin(uint packedMeta)
```

Extracts the numbered switcher pin (`0` or `1..9`) from a packed metadata word.

| Parameter | Description |
| --- | --- |
| `packedMeta` | Packed metadata word from record offset `0x30`. |

**Returns** Pin number, or 0 when unpinned.

### UnpackWindowParent

```csharp
public static uint UnpackWindowParent(uint packedMeta)
```

Extracts the parent window identifier (`0..255`) from a packed metadata word.

| Parameter | Description |
| --- | --- |
| `packedMeta` | Packed metadata word from record offset `0x30`. |

**Returns** One-based parent window identifier, or 0 when unowned.

### UnpackWindowMetaFlags

```csharp
public static uint UnpackWindowMetaFlags(uint packedMeta)
```

Extracts the `WindowMetaFlag*` bitmask from a packed metadata word.

| Parameter | Description |
| --- | --- |
| `packedMeta` | Packed metadata word from record offset `0x30`. |

**Returns** Decoded metadata flags.

### ComputeFnv1a64Aligned8

```csharp
public static ulong ComputeFnv1a64Aligned8(ulong vaddr, ulong byteLen)
```

Computes a byte-exact 64-bit FNV-1a digest over `byteLen` bytes using 8-byte aligned reads.

| Parameter | Description |
| --- | --- |
| `vaddr` | 8-byte-aligned readable virtual base address. |
| `byteLen` | Exact number of bytes to hash. |

**Returns** Standard 64-bit FNV-1a digest matching byte-wise hashing.
