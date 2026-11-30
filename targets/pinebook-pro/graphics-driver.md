# Graphics driver and accelerant for the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399), VOP + eDP panel
Sources consulted:
- RenkuOS/Haiku source: `framebuffer` driver and `framebuffer.accelerant`
  (`src/add-ons/kernel/drivers/graphics/framebuffer`,
  `src/add-ons/accelerants/framebuffer`); `Accelerant.h`,
  `vesa_info.h`, `frame_buffer_console.h`; `AccelerantHWInterface.cpp`.
  These are the OS's own code and interfaces.
- `vop-rk3399.md`, `edp-rk3399.md`, `cru-clocks.md` in this repository.
- Pinebook Pro device tree (GPL-2.0): panel, backlight, eDP and VOP nodes.

Related: `vop-rk3399.md`, `edp-rk3399.md`, `cru-clocks.md`,
[`decisions/0001-accelerant-model-and-hardware-3d.md`](../../decisions/0001-accelerant-model-and-hardware-3d.md).

Device-tree-derived panel, timing and backlight values are **[GPL]**; the
panel datasheet and the observed mode are the independent references.

## What exists today

On an ARM64 UEFI machine, the boot loader leaves a linear framebuffer from the
firmware and publishes `frame_buffer/v1`:

| Field | Meaning |
|---|---|
| `area` | kernel area already mapped by the boot loader |
| `physical_frame_buffer` | physical base |
| `frame_buffer` | virtual base |
| `width`, `height` | pixels |
| `depth` | bits per pixel |
| `bytes_per_row` | stride |

The `framebuffer` driver (`/dev/graphics/framebuffer`) maps that memory again,
publishes a `vesa_shared_info` structure and returns the
`framebuffer.accelerant` signature. The accelerant exposes exactly one mode
(the current one), reports the frame buffer and cannot change the mode.

The app_server's `AccelerantHWInterface` prefers any graphics device under
`/dev/graphics/` that is **not** named `vesa` or `framebuffer`; if none opens,
it falls back to `/dev/graphics/vesa` then `/dev/graphics/framebuffer`. That is
the hook for a real VOP driver: publish a differently named device, return its
own accelerant signature, and the app_server will choose it over the dumb
framebuffer.

## Debian reference state

Debian 13, kernel 6.12.115, 2026-11-26, on this board:

- The eDP connector is connected, enabled and in DPMS On; its mode is
  1920x1080 at 148.5 MHz with hsync 1968/2000, htotal 2200, vsync 1083/1088,
  vtotal 1125.
- The active CRTC has a 1920x1080 XR24 primary plane and a 64x64 AR24 plane
  at (957, 539) used as the cursor.
- The connector's EDID is empty; the mode comes from the panel driver's fixed
  table, not from EDID.
- `output_bpc` reports a maximum of 6.
- The active VOP is VOPL (VOP1); VOPB is not enabled. VOPL lacks the RGB10
  feature, so the output is P888 with RGB666 dither-down, not AAAA; the
  primary plane's framebuffer IOVA is `0x7E9000`.
- The firmware framebuffer is visible as efifb at physical `0xf7817000`,
  1920x1080, 16 bpp, stride 3840 (about 4052 KiB). The DRM framebuffer
  `rockchipdrmfb` is 32 bpp, stride 7680. A VOP takeover can adopt the
  firmware buffer (16 bpp) or allocate its own 32 bpp buffer.
- The VOP MMUs are present as `ff8f3f00.iommu` (VOPL) and `ff903f00.iommu`
  (VOPB); no IOMMU debugfs is exposed.
- The DRM log says "Not using firmware configuration" and allocates a new
  32 bpp buffer; the reference does not adopt the efifb buffer.
- The unit used for these observations freezes shortly after the graphical
  session starts (the mouse stops), with and without the DRM debug boot
  parameters. Capture register state in the first minute after boot; this is
  a host/kernel stability issue, not a display-hardware requirement. Reading
  the inactive VOPB's registers through `/dev/mem` also stalled the bus; read
  only the active VOP.

For RenkuOS this means a fixed 1920x1080 mode list is sufficient, EDID must
not be required, the cursor can be a small plane or a software cursor, and the
VOPL path is the reference to match.

A second look (2026-11-27) adds four facts:

- The active scanout is VOPL beyond doubt: `dclk_vop1` runs at 148.5 MHz from
  the integer divider, while `dclk_vop0` is off and the VOPB clocks
  (`aclk_vop0`, `hclk_vop0`) have an enable count of zero.
- The DRM state shows the primary plane as 1920x1080 XR24 (`fb` start `0`,
  8 364 032 bytes, not imported) and a second plane as a 64x64 AR24 buffer at
  `+677+135`, i.e. the cursor is a real VOP plane, not a software cursor.
  The cursor buffer's `start` is `0x00100000`. The window address read from
  the VOP earlier (`0x7E9000`) and these `start` fields are different views of
  the same IOMMU mapping; treat the IOVA as opaque.
- The connector still reports a 0-byte EDID, but the panel does carry one:
  reading the internal eDP AUX/DDC at address `0x50` returns a valid 128-byte
  EDID 1.4 (checksum 0, BOE vendor, 1920x1080 at 141.40 MHz). The kernel simply
  does not expose it through the connector.
- The firmware framebuffer is 1920x1080 RGB565 at `0xf7817000` (stride 3840),
  so the EFI GOP buffer is 16 bpp while the OS scans out 32 bpp.

External display over the USB-C dock is a separate path and is **not** working
in the reference: the CDN DisplayPort controller `dp@fec00000` is present but
`status = disabled` in the device tree, the driver is built in
(`CONFIG_ROCKCHIP_CDN_DP=y`), and the dock's DisplayPort alt mode is never
entered (no alt-mode object; the dock falls back to a Billboard device). The
controller has two VOP inputs (endpoint 0 from VOPB, endpoint 1 from VOPL); the
internal panel owns VOPL, so a dock display should be driven from VOPB. The
dock's HDMI and VGA are both converted from that one DP link inside the dock.
Do not simply enable the node: mainline `cdn-dp` requires an extcon that this
board's FUSB302/TCPM stack does not provide, and enabling it alone fails probe
and breaks DRM binding (the reason it was disabled upstream in 2021). See
`usb-c-dock.md` for the history and the downstream patch sets that work.

## Target shape

The smallest complete graphics stack for this board is:

1. **`rockchip_vop` kernel driver** attached to the VOP FDT node. It maps the
   VOP, eDP, PWM and GRF registers, takes over scanout, programs the
   firmware's existing mode, and exposes a frame buffer + shared info.
2. **`rockchip_vop.accelerant`** that returns the panel mode list, the frame
   buffer config, the panel EDID if present (Debian exposes none), pixel
   clock limits, DPMS and brightness.
3. The app_server's existing `AccelerantHWInterface` uses it without changes.

The first version should **not** attempt a mode change. The panel and eDP are
already running at 1920x1080 from the firmware; taking over the VOP with the
same timing and the same framebuffer address is the low-risk path. Mode
setting, cursor, blitting and DPMS come after that works.

## Driver and accelerant split

### Kernel driver

The driver owns the hardware:

- maps the VOP register window, the eDP register window, the PWM and the GRF;
- enables the display clocks, resets and power domain (or verifies the
  firmware left them on);
- reads the firmware's VOP/eDP/panel state before writing;
- programs the VOP window and timing (or preserves the firmware's values);
- allocates or adopts a physical framebuffer below 4 GiB;
- exposes a `vesa_shared_info` area, a cloneable frame buffer area and the
  register/state area the accelerant needs;
- implements the ioctl interface: clone private data, clone frame buffer,
  get/set mode, get/set DPMS, set indexed colours, and a brightness ioctl;
- handles the VOP `FS_NEW` interrupt and publishes a retrace semaphore;
- implements `B_GET_ACCELERANT_SIGNATURE` returning the accelerant name.

The existing `framebuffer` driver is the template for the shared info, clone
areas and ioctls. The VOP driver should keep the same `vesa_shared_info`
layout so the accelerant helpers and the app_server's assumptions still hold.

### Accelerant

The accelerant runs in userland and owns the policy:

| Hook | Required | Role |
|---|---|---|
| `B_INIT_ACCELERANT` | yes | open the device, clone the shared info and frame buffer |
| `B_ACCELERANT_CLONE_INFO_SIZE` / `B_GET_ACCELERANT_CLONE_INFO` | yes | clone areas for a second screen |
| `B_CLONE_ACCELERANT` / `B_UNINIT_ACCELERANT` | yes | lifecycle |
| `B_GET_ACCELERANT_DEVICE_INFO` | yes | name, chipset, memory |
| `B_ACCELERANT_MODE_COUNT` / `B_GET_MODE_LIST` | yes | the panel mode list |
| `B_SET_DISPLAY_MODE` / `B_GET_DISPLAY_MODE` | yes | call the kernel mode ioctl or return `B_UNSUPPORTED` in the first version |
| `B_GET_FRAME_BUFFER_CONFIG` | yes | user frame buffer pointer and stride |
| `B_GET_PIXEL_CLOCK_LIMITS` | yes | the panel's pixel clock range |
| `B_GET_EDID_INFO` | optional | the panel EDID if present; the datasheet lists an on-board chip, but Debian exposes none for this connector |
| `B_DPMS_CAPABILITIES` / `B_DPMS_MODE` / `B_SET_DPMS_MODE` | if DPMS | VOP standby and panel/backlight |
| `B_SET_BRIGHTNESS` / `B_GET_BRIGHTNESS` | optional | PWM duty |
| `B_ACCELERANT_RETRACE_SEMAPHORE` | optional | vblank semaphore |
| `B_ACCELERANT_ENGINE_COUNT`, `B_ACQUIRE_ENGINE`, `B_RELEASE_ENGINE`, `B_WAIT_ENGINE_IDLE`, `B_GET_SYNC_TOKEN`, `B_SYNC_TO_TOKEN` | required by the API | synchronization stubs are enough for the normal desktop; `BWindowScreen` direct mode acquires a 2D engine and needs them to work |
| `B_MOVE_CURSOR`, `B_SET_CURSOR_SHAPE`, `B_SHOW_CURSOR` | optional | hardware or software cursor |
| `B_SCREEN_TO_SCREEN_BLIT`, `B_FILL_RECTANGLE`, `B_INVERT_RECTANGLE`, `B_FILL_SPAN` | optional | direct-screen 2D only; the normal `app_server` drawing path does not call them |

Two paths use these hooks, and they are not the same:

- **Normal desktop.** `AccelerantHWInterface` uses modes, the frame buffer,
  cursor, DPMS, retrace, overlays and page flipping. It draws with its own
  software rasteriser and copies the result to the front buffer. The engine
  and 2D hooks are not required.
- **Direct screen.** `BWindowScreen` clones the accelerant, sets a mode,
  obtains the frame buffer, acquires a `B_2D_ACCELERATION` engine and exposes
  the 2D hooks to the application through `CardHookAt()`. `app_server`'s
  `DWindowHWInterface` supports this path.

Hardware 3D is neither of these. It is a separate GPU device driver and a Mesa
renderer, documented in
[`decisions/0001`](../../decisions/0001-accelerant-model-and-hardware-3d.md).
Do not add Mali job submission to the accelerant.

The accelerant gets the device fd in `B_INIT_ACCELERANT`. It asks the driver
for the clone info, clones the shared info and frame buffer areas, and keeps
the pointers. `B_GET_FRAME_BUFFER_CONFIG` returns the user-space frame buffer
pointer and the stride; `frame_buffer_dma` can be the driver's physical
address for diagnostics.

## Shared information

The existing `vesa_shared_info` carries:

| Field | Use |
|---|---|
| `mode_list_area`, `mode_count` | cloneable mode list |
| `current_mode` | 1920x1080, B_RGB32 |
| `bytes_per_row` | 7680 for 1920x1080 at 32 bpp |
| `edid_info`, `has_edid` | panel EDID if present; Debian exposes none |
| `dpms_capabilities` | which DPMS states are supported |
| `name[32]`, `vram_size` | identification |

The VOP driver can keep the same struct and add private fields in a
driver-private area; the accelerant should not depend on the private layout
unless both are built together.

## Mode and timing

A `display_mode` is a `display_timing` plus the colour space and virtual size.
The panel timing (from the device tree/Linux panel table) is:

| Field | Value |
|---|---|
| `pixel_clock` | 148500 kHz |
| `h_display` | 1920 |
| `h_sync_start` | 1968 |
| `h_sync_end` | 2000 |
| `h_total` | 2200 |
| `v_display` | 1080 |
| `v_sync_start` | 1083 |
| `v_sync_end` | 1088 |
| `v_total` | 1125 |
| `space` | `B_RGB32` |
| `virtual_width` / `virtual_height` | 1920 / 1080 |
| `h_display_start` / `v_display_start` | 0 |

The sync polarity flags (`B_POSITIVE_HSYNC`, `B_POSITIVE_VSYNC`) must match
the panel. The Linux panel table has no positive-sync flags for this panel, so
the defaults (negative) are the starting point; confirm on hardware.

If an exact 148.5 MHz cannot be produced by the VOP DCLK divider from the
chosen PLL, use the fractional divider or pick a PLL rate that divides
exactly. See `cru-clocks.md`.

## Frame buffer memory

- The VOP window address register is 32-bit. Use physical memory below 4 GiB.
- The buffer must be contiguous for the VOP's linear fetch, or mapped through
  the VOP's IOMMU. The VOP MMU has an explicit paging enable/disable: write
  command 1 to disable paging for a physical framebuffer, or build the
  two-level tables and write command 0 to enable it. See `vop-rk3399.md`.
- 1920x1080 at 32 bpp is 8 294 400 bytes; the stride is 7680 bytes. Two
  buffers need about 15.8 MiB (16.6 MB).
- The existing framebuffer driver maps the area with
  `B_WRITE_COMBINING_MEMORY`. Keep that: a write-back cached mapping
  can leave the VOP reading stale pixels. If a new buffer is cacheable, clean
  it before the VOP fetches it.
- The VOP fetches continuously. Writing the frame buffer while it scans out
  tears; use two buffers and flip on the `FS_NEW` vblank, or accept tearing in
  the first version.
- The VOP's stride register is in 32-bit words: 7680 / 4 = 1920.

## Taking over from the firmware framebuffer

The firmware is already scanning out the panel. The handover must not blank
it. On this board Debian exposes the firmware buffer as efifb at physical
`0xf7817000`, 1920x1080, 16 bpp, stride 3840; the DRM path uses a separate
32 bpp buffer.

1. Read the VOP's `SYS_CTRL`, `DSP_CTRL0`, `DSP_CTRL1`, the timing registers
   and the window registers. Record the firmware's mode and framebuffer
   address.
2. Read the VOP clocks and the GRF eDP input-select bit to learn which VOP is
   active; Debian's reference has VOPL at 148.5 MHz active.
3. Verify the firmware's framebuffer is the boot-info physical address. If it
   is, the VOP already points at the memory the app_server will draw into.
4. Program the VOP window with that same address, stride, size and line-buffer
   mode, and the same timing. Do not change the eDP link or the panel power.
5. Commit with `CFG_DONE` and confirm the image is stable.
6. Only then let the app_server use the device. Keep the `framebuffer` driver
   and the serial console as the fallback until the VOP path has survived a
   reboot and a mode readback.

If the firmware's timing or address differs from what the driver computes,
prefer preserving the firmware values for the first takeover; a mismatch is a
sign that the driver's panel timing or GRF input select is wrong.

## Cursor and 2D

- **Hardware cursor**: the VOP has a HWC block with a small ARGB buffer,
  address, position and alpha. The buffer must be reachable by the VOP. The
  accelerant implements `B_MOVE_CURSOR`, `B_SET_CURSOR_SHAPE` and
  `B_SHOW_CURSOR`; the kernel driver can provide an ioctl to set the cursor
  buffer address or the accelerant can share a small clone area.
- **Software cursor**: draw the cursor into the frame buffer. It is simpler
  and slower; it causes a redraw of the old and new cursor rectangles on every
  move.
- **2D acceleration**: the VOP can scale and position windows. The
  `B_SCREEN_TO_SCREEN_BLIT`, `B_FILL_RECTANGLE`, `B_INVERT_RECTANGLE` and
  `B_FILL_SPAN` hooks can be implemented by CPU copies first; the window
  scaler is a later optimization. The normal `app_server` drawing path does
  not call these hooks; they are exposed to direct-screen applications through
  `BWindowScreen`. Implement them only if direct-screen 2D is wanted, and do
  not make them a prerequisite for the 3D driver.

## DPMS and brightness

- DPMS maps naturally: on = VOP enabled, standby/suspend = VOP standby, off =
  VOP standby plus eDP video off, panel off and backlight off. The panel and
  backlight must be restored in the reverse order.
- Brightness is the PWM0 duty cycle. The period is 125 µs; the clock rate
  comes from `PCLK_RKPWM`. A `B_SET_BRIGHTNESS` hook that writes the duty
  register is enough; a gamma/perceptual curve is optional.
- The eDP link can stay trained across VOP DPMS; retrain only if the panel
  loses sync.

## Test plan

1. **Device selection.** The VOP driver publishes a device that is not
   `vesa`/`framebuffer`; the app_server's scan finds it and loads the matching
   accelerant. Success: the app_server log names the VOP accelerant, not
   `framebuffer.accelerant`.
2. **Takeover.** Boot with the firmware image visible; the driver reads and
   reprograms the same mode/address; the image remains visible with no blank
   frame.
3. **Mode list.** `screen`/`B_GET_MODE_LIST` returns 1920x1080 B_RGB32 with
   the panel timing; `B_GET_FRAME_BUFFER_CONFIG` returns a valid pointer and a
   7680-byte stride.
4. **Drawing.** The app_server draws the desktop; a gradient and a moving
   window show no tearing beyond the expected first-version behaviour.
5. **Vblank.** The retrace semaphore fires at 60 Hz; a page-flip loop sees
   roughly 60 events per second.
6. **DPMS.** Each state blanks and restores the panel and backlight; the link
   does not need retraining.
7. **Fallback.** Remove or fail the VOP driver; the framebuffer driver still
   brings the desktop up. That preserves the console when the VOP path is
   wrong.
8. **Regression minimum.** Device selection, takeover, a known pattern, the
   mode readback and the fallback.

## Quirks and unknowns

- **quirk (observed):** the app_server skips devices named `vesa` and
  `framebuffer` when scanning `/dev/graphics/`; a VOP device must use another
  name to be preferred.
- **quirk (inferred):** the existing framebuffer driver maps the frame buffer
  write-combining. A VOP driver that keeps the buffer cacheable can show stale
  pixels after a draw.
- **unknown:** whether the boot loader's frame buffer is contiguous and below
  4 GiB on this board. The boot info gives a physical address and stride, not
  a contiguity guarantee.
- **unknown:** the VOP MMU's state at handover (paging on or off); read
  `MMU_STATUS` before choosing a physical framebuffer or an IOVA.
- **observed:** the connector EDID is empty under Debian; the fixed
  device-tree/panel mode list is the reference, and `B_GET_EDID_INFO` can
  return `B_ERROR`.
- **unknown:** the exact app_server behaviour when the accelerant's
  `B_SET_DISPLAY_MODE` returns `B_UNSUPPORTED`; the first version should
  return `B_OK` for the current mode and `B_UNSUPPORTED` for others.

## Open questions

1. Does the boot loader's frame buffer match the VOP's current window address?
   At the U-Boot handover the VOP window should point at the EFI GOP buffer
   (`0xf7817000`, RGB565). Once the OS stack initialises, Debian allocates its
   own 32 bpp buffer and explicitly does not adopt the firmware one, so the
   two addresses differ after takeover. A RenkuOS driver must read the window
   register before deciding whether to adopt or replace it.
2. Can the app_server tolerate a single fixed mode while the VOP driver is
   being brought up? Debian exposes only 1920x1080 and X runs at it, but that
   says nothing about the app_server's mode negotiation; still open.
3. Is the VOP MMU paging enabled at handover, and with which tables? Debian's
   DRM stack does run the VOP behind its IOMMU (framebuffers carry IOVAs, the
   cursor buffer at `0x00100000`). Whether U-Boot leaves paging enabled before
   the OS driver runs has to be read from `MMU_STATUS` at handover.
4. ~~Is an EDID available through any path?~~ Closed: yes, over the internal
   eDP AUX/DDC at address `0x50`; the panel's EDID is valid but the kernel does
   not publish it on the connector. A fixed mode list is still the safe
   primary source.
5. What is the smallest accelerant that satisfies the app_server for a fixed
   mode?
