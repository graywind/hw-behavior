# RK3399 VOP (display controller) on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- NetBSD current: `sys/arch/arm/rockchip/rk_vop.c` (BSD-2-Clause). Register
  map, window setup, timing, output routing and vblank.
- OpenBSD current: `sys/dev/fdt/rkvop.c` (ISC). Independent confirmation of
  the RK3399 output and polarity layout.
- Linux mainline: `drivers/gpu/drm/rockchip/rockchip_drm_vop.c`,
  `rockchip_vop_reg.c`, `rockchip_vop_reg.h`, and the RK3399/Pinebook Pro
  device trees (GPL-2.0). Reference only; facts that rest on this code are
  marked **[GPL]**.
- RK3399 TRM V1.1 Part 3 (2016-07-29): Chapter 3, VOP_BIG/VOP_LIT. This is
  the only TRM revision with the VOP chapter; V1.3/V1.4 dropped it. Register
  bit fields, HWC, dither, line-buffer modes and the VOP MMU.
- RK3399 TRM V1.4 Part 1: Chapter 2 (CRU) and Chapter 9 (the shared MMU).
- Observation: Pinebook Pro Debian 6.12, 2026-11-26 (the eDP panel runs at
  1920x1080, 148.5 MHz); RenkuOS boot path shows the firmware framebuffer on
  the panel.

Related: `edp-rk3399.md`, `cru-clocks.md`, `graphics-driver.md`.

## Hardware overview

The RK3399 has two display controllers:

| Controller | Base | Registers | IRQ | Max output |
|---|---|---|---|---|
| VOPB (big) | `0xff900000` | `0x2000` + LUT `0x1000` at `+0x2000` | 118 | 4096x2160 |
| VOPL (little) | `0xff8f0000` | `0x2000` + LUT `0x400` at `+0x2000` | 119 | 2560x1600 |

Each VOP has clocks, resets, a power domain and an IOMMU:

- VOPB: `ACLK_VOP0`, `HCLK_VOP0`, `DCLK_VOP0`; resets `SRST_A_VOP0`,
  `SRST_H_VOP0`, `SRST_D_VOP0`; power domain `RK3399_PD_VOPB`; MMU at
  `0xff903f00`.
- VOPL: `ACLK_VOP1`, `HCLK_VOP1`, `DCLK_VOP1`; resets `SRST_A_VOP1`,
  `SRST_H_VOP1`, `SRST_D_VOP1`; power domain `RK3399_PD_VOPL`; MMU at
  `0xff8f3f00`.

Debian's Linux reference drives the eDP from **VOPL** (VOP1), not VOPB: VOPL's
DCLK is 148.5 MHz and its ACLK/HCLK are enabled, while VOPB's DCLK is 70.7 MHz
and its ACLK/HCLK are off. The GRF `SOC_CON20` at `0xff776250` reads `0x269`
with bit 5 set. The TRM defines bit 5 as `edp_lcdc_sel`: 1 = VOPL, 0 = VOPB.
The observed value therefore selects VOPL, matching the clocks; the NetBSD
driver's comment that bit 5 = 1 selects VOPB is wrong. The board's device tree
enables both VOPs and both MMUs.

The VOP fetches pixels from memory through its AXI master. When the MMU is
enabled, the fetch address is an IOVA; when it is bypassed, it is a physical
address. The window address register is only 32-bit, so the framebuffer must
be reachable in the low 4 GiB either way.

## Register map

Offsets from the controller base. Every register is 32-bit and uses the
Rockchip hiword write mask: the upper 16 bits of the value written select the
lower bits that change. The VOP's `regmap` explicitly treats the upper half as
a mask **[GPL]**; a plain write can clear fields that look unrelated.

### Common and output

| Offset | Name | Purpose |
|---|---|---|
| `0x0000` | `CFG_DONE` | write bit 0 to commit shadow registers |
| `0x0008` | `SYS_CTRL` | standby (bit 22), auto gating (bit 23), output enables: MIPI 15, eDP 14, HDMI 13, RGB 12, DP 11 |
| `0x000c` | `SYS_CTRL1` |  |
| `0x0010` | `DSP_CTRL0` | output mode bits 3:0: 0 = P888, 15 = AAAA |
| `0x0014` | `DSP_CTRL1` | output polarity: MIPI 31:28, eDP 27:24, HDMI 23:20, DP 19:16 |
| `0x001c` | `MCU_CTRL` |  |
| `0x02a0` | `LINE_FLAG` | line-flag position |
| `0x02a4` | `VOP_STATUS` |  |
| `0x02a8` | `BLANKING_VALUE` |  |
| `0x02b0`-`0x02bc` | `WIN0..3_DSP_BG` | background colour per window |
| `0x02cc` | `AUTO_GATING_EN` |  |

Polarity fields, in order: DCLK (bit 3), DEN (bit 2), VSYNC (bit 1), HSYNC
(bit 0) of the four-bit field for the output. For eDP the DCLK polarity bit is
set (1); for other outputs the reference driver uses 0 or 1 depending on the
output **[GPL]**.

### Window 0

| Offset | Name | Purpose |
|---|---|---|
| `0x0030` | `WIN0_CTRL0` | enable (bit 0), pixel format (bits 3:1), 10-bit (bit 4), line-buffer mode (bits 7:5), RB swap (12), UV swap (15), mirror X/Y (21, 22) |
| `0x0034` | `WIN0_CTRL1` |  |
| `0x0038` | `WIN0_COLOR_KEY` | colour-key value |
| `0x003c` | `WIN0_VIR` | stride in 32-bit words (bits 13:0); UV stride (bits 31:16) |
| `0x0040` | `WIN0_YRGB_MST` | framebuffer base address |
| `0x0044` | `WIN0_CBR_MST` | UV plane address for YUV |
| `0x0048` | `WIN0_ACT_INFO` | source width-1 (12:0), height-1 (28:16) |
| `0x004c` | `WIN0_DSP_INFO` | destination width-1 (11:0), height-1 (27:16) |
| `0x0050` | `WIN0_DSP_ST` | destination X (12:0), Y (28:16) |
| `0x0060` | `WIN0_SRC_ALPHA_CTRL` | source alpha / blending |
| `0x0064` | `WIN0_DST_ALPHA_CTRL` | destination alpha / blending |
| `0x006c` | `WIN0_CTRL2` | channel / colour-space control |

Window 1 uses the same layout at `+0x40` (`0x0070`-`0x0090`). The big VOP has
four windows; the little VOP exposes two (window 0 and the shared win2/3
block). Windows 2 and 3 use the shared win2/3 block at `0x00b0`-`0x0148`; they
have four sub-window info/position registers. A first driver only needs
window 0.

The line-buffer mode (bits 7:5) must match the active width; the reference
driver selects:

| Active width | Mode value |
|---|---|
| up to 1280 | 5 (1280x8) |
| up to 1920 | 4 (1920x5) |
| up to 2560 | 3 (2560x4) |
| up to 3840 | 2 (3840x2) |

For 1920x1080 use 1920x5 (4). A wrong mode produces corruption, not a black
screen, so it is easy to miss.

### Timing

| Offset | Name | Value |
|---|---|---|
| `0x0170` | `POST_DSP_HACT_INFO` | `(hact_st << 16) | hact_end` |
| `0x0174` | `POST_DSP_VACT_INFO` | `(vact_st << 16) | vact_end` |
| `0x0188` | `DSP_HTOTAL_HS_END` | `(htotal << 16) | hsync_len` |
| `0x018c` | `DSP_HACT_ST_END` | `(hact_st << 16) | hact_end` |
| `0x0190` | `DSP_VTOTAL_VS_END` | `(vtotal << 16) | vsync_len` |
| `0x0194` | `DSP_VACT_ST_END` | `(vact_st << 16) | vact_end` |

Where:

    hsync_len = hsync_end - hsync_start
    htotal    = horizontal total
    hact_st   = htotal - hsync_start
    hact_end  = hact_st + hdisplay

    vsync_len = vsync_end - vsync_start
    vtotal    = vertical total
    vact_st   = vtotal - vsync_start
    vact_end  = vact_st + vdisplay

The post-processing registers carry the same values as the non-post ones.
The high half is the total/start field and the low half is the sync length/
active end; the names in the register map are counter-intuitive, so use the
formulas rather than the field labels.

For the Pinebook Pro panel (BOE NV140FHM-N49, 1920x1080, 148.5 MHz, 60 Hz):

| Parameter | Value |
|---|---|
| pixel clock | 148.5 MHz |
| hdisplay | 1920 |
| hsync start | 1968 (1920 + 48) |
| hsync end | 2000 (1968 + 32) |
| htotal | 2200 |
| vdisplay | 1080 |
| vsync start | 1083 (1080 + 3) |
| vsync end | 1088 (1083 + 5) |
| vtotal | 1125 |

The panel datasheet (BOE NV140FHM-N49, Rev P0) allows a horizontal total of
2080-2400 (typ 2200), a vertical total of 1112-1238 (typ 1125) and a pixel
clock of 100-160 MHz (typ 148.5). It does not fix the front porch, sync width
or back porch; the 48/32/200 and 3/5/37 split above comes from the Linux
panel table and produces the datasheet's totals at 60 Hz.

The panel is 6 bits per component. On this board the eDP is on VOPL, which
does not have the RGB10 feature, so the output mode is P888 (0), not AAAA; the
VOP dithers P888 down to RGB666 (`DSP_CTRL1` `dither_down_en` = 1,
`dither_down_mode` = RGB666, `dither_down_sel` = Allegro). The pre-dither is
for a 10-bit output and is not used here. AAAA (15) applies only if the eDP is
routed through the big VOPB. Without the RGB666 dither the colours and
gradients are wrong even though the image is stable.

### Commit and shadowing

Most VOP registers are shadowed: a write updates the shadow, and the value
takes effect at the start of the next frame only after `CFG_DONE` bit 0 is
written. The TRM's RGB programming flow is:

1. Initialise the AXI parameters in `SYS_CTRL` and the display timing.
2. For a background display, set the output mode in `DSP_CTRL0/1`, set the
   background colour, disable `dsp_blank`, then write `CFG_DONE`. The
   frame-sync registers take effect at the next frame start.
3. For normal display, change the layer attributes (format, position, size,
   scaling, alpha, overlay), then write `CFG_DONE`; the change appears at the
   next frame.

A second class of registers is effective immediately. The TRM lists them:

| Register | Contents |
|---|---|
| `0x008` bits 23:21 and 15:8 | some display-control and output-enable bits |
| `0x00c` | `SYS_CTRL1` |
| `0x018` | background colour |
| `0x01c` | `MCU_CTRL` |
| `0x038` | window 0 colour key |
| `0x078` | window 1 colour key |
| `0x188`-`0x19c` | display timing |
| `0x1a0`-`0x1a8` | VOP PWM |
| `0x1c8`-`0x1dc` | CABC Gaussian parameters |
| `0x1ec`-`0x1f4` | FRC pattern parameters |

Everything else is frame-sync. Two consequences matter:

- The timing registers are **immediate**, so changing them can take effect
  mid-frame; the `CFG_DONE` write does not gate them.
- The window address/stride/size/position registers are frame-sync, so a page
  flip needs both the register write and `CFG_DONE` to appear at a frame
  boundary.

When a register seems to have no effect, check whether it is in the
immediately-effective list, whether `CFG_DONE` was written, and whether the
write used the hiword mask.

### Hardware cursor

| Offset | Name | Purpose |
|---|---|---|
| `0x0150` | `HWC_CTRL0` | cursor enable, format, size, swap |
| `0x0154` | `HWC_CTRL1` | AXI/LUT/mirror controls |
| `0x0158` | `HWC_MST` | cursor buffer address |
| `0x015c` | `HWC_DSP_ST` | cursor X/Y on the panel |
| `0x0160` | `HWC_SRC_ALPHA_CTRL` | source alpha and blending |
| `0x0164` | `HWC_DST_ALPHA_CTRL` | destination alpha and blending |
| `0x0168` | `HWC_FADING_CTRL` | fading |

`HWC_CTRL0` bits:

| Bits | Name | Meaning |
|---|---|---|
| 0 | enable | 0 = off, 1 = on |
| 3:1 | data format | 000 ARGB888, 001 RGB888, 010 RGB565, 100 8bpp, 101 4bpp, 110 2bpp, 111 1bpp |
| 4 | colour mode | 0 normal, 1 reversed |
| 6:5 | size | 00 32x32, 01 64x64, 10 96x96, 11 128x128 |
| 8 | interlace read |  |
| 11:10 | colour-space conversion | BT601_L, BT709_L, BT601_F, BT2020 |
| 12 | red/blue swap | 0 RGB, 1 BGR |
| 13 | alpha swap | 0 ARGB, 1 RGBA |
| 14 | endian swap | 0 big-endian, 1 little-endian |

`HWC_CTRL1` carries AXI read-ID and outstanding settings, the cursor LUT
enable (bit 16) and Y mirror (bit 15). `HWC_DSP_ST` holds Y in bits 28:16 and
X in bits 12:0. `HWC_SRC_ALPHA_CTRL` has a fading value (31:24), a global
alpha (23:16), a factor mode (8:6), a blend mode (4:3) and an alpha enable
(bit 0); `HWC_DST_ALPHA_CTRL` mirrors the destination side.

A hardware cursor is usable as soon as the scanout path works: write the
cursor buffer address, the size/format in `HWC_CTRL0`, the position in
`HWC_DSP_ST`, and set the enable bit. The buffer must be reachable by the VOP
(same MMU/physical rule as the framebuffer). A software cursor is a valid
fallback.

### Interrupts

| Offset | Name | Purpose |
|---|---|---|
| `0x0280` | `INTR_EN0` | interrupt enables |
| `0x0284` | `INTR_CLEAR0` | write 1 to clear |
| `0x0288` | `INTR_STATUS0` | masked status |
| `0x028c` | `INTR_RAW_STATUS0` | raw status |
| `0x0290`-`0x029c` | `INTR_*1` | second interrupt group |

Bit map for the first group:

| Bit | Meaning |
|---|---|
| 0 | frame start (`FS`) |
| 1 | frame start new (`FS_NEW`) |
| 2 | address same (`ADDR_SAME`) |
| 3 | line flag 0 |
| 4 | line flag 1 |
| 5 | bus error |
| 6 | window 0 FIFO empty |
| 7 | window 1 FIFO empty |
| 8 | window 2 FIFO empty |
| 9 | window 3 FIFO empty |
| 10 | hardware cursor FIFO empty |
| 11 | post-processing buffer empty |
| 12 | field start |
| 13 | display hold valid |
| 14 | MMU fault |
| 15 | DMA finish |

Vblank is normally the `FS_NEW` interrupt: enable bit 1 in `INTR_EN0`, clear
it by writing 1 to `INTR_CLEAR0`. `FS` is the start of the frame; `FS_NEW`
marks the new frame timing.

### MMU

Each VOP has its own IOMMU, at VOP base + `0x3f00`: `0xff903f00` for VOPB and
`0xff8f3f00` for VOPL. The TRM's shared-MMU chapter lists the base as
"VOP base + 0x300", but the VOP chapter's own register summary puts the block
at `0x3f00`, matching the device tree; use `0x3f00`.

| Offset | Name | Purpose |
|---|---|---|
| `0x3f00` | `MMU_DTE_ADDR` | page-directory base |
| `0x3f04` | `MMU_STATUS` | paging enabled, fault state, idle |
| `0x3f08` | `MMU_COMMAND` | enable/disable paging, stall, zap, reset |
| `0x3f0c` | `MMU_PAGE_FAULT_ADDR` | last faulting address |
| `0x3f10` | `MMU_ZAP_ONE_LINE` | invalidate one page-table line |
| `0x3f14` | `MMU_INT_RAWSTAT` | raw interrupt status |
| `0x3f18` | `MMU_INT_CLEAR` | write 1 to clear |
| `0x3f1c` | `MMU_INT_MASK` | interrupt enables |
| `0x3f20` | `MMU_INT_STATUS` | masked status |
| `0x3f24` | `MMU_AUTO_GATING` | clock auto gating |

The translation is a two-level table with 4 KiB pages:

- The page directory is a 4 KiB, 4 KiB-aligned array of 1024 directory
  entries. Each DTE holds the page-table address in bits 31:12 and a present
  bit 0.
- Each page table is a 4 KiB, 4 KiB-aligned array of 1024 PTEs. A PTE holds
  the page address in bits 31:12, cache attributes in bits 8:3, write
  permission in bit 2, read permission in bit 1 and present in bit 0.
- Translation: DTE index = address bits 31:22, PTE index = bits 21:12, page
  offset = bits 11:0.

Commands written to `MMU_COMMAND` bits 2:0: 0 enable paging, 1 disable
paging, 2 enter stall, 3 leave stall, 4 zap the page-table cache, 5 leave
page-fault mode, 6 force reset. The command is accepted only when the MMU is
idle (or stalled).

`MMU_STATUS` bit 0 is `paging_enabled`. The reset value is 0, but the
firmware may have enabled paging with its own tables. Before using a physical
framebuffer address, write command 1 and poll bit 0 to 0; before using IOVAs,
build the tables, set `MMU_DTE_ADDR`, write command 0 and poll bit 0 to 1.

Debian's reference attaches both VOPs to IOMMU groups (group 0 for VOPL,
group 1 for VOPB) and maps the framebuffer through the IOMMU, so its window
addresses are IOVAs. The observed VOPL `MMU_STATUS` is `0x19` (paging
enabled, idle, no fault), confirming that the reference does not bypass the
MMU. The paging state at handover is still Linux's, not the firmware's; read
`MMU_STATUS`/`MMU_DTE_ADDR` before deciding.

`MMU_INT_RAWSTAT`/`INT_STATUS` bit 0 is a page fault and bit 1 a read bus
error. On a fault, read `MMU_PAGE_FAULT_ADDR`; the low bits of `MMU_STATUS`
say whether the faulting access was a read or write and which master caused
it. Clear the interrupt by writing the bit to `MMU_INT_CLEAR`, fix the
mapping, and resume.

### LUT

The second register range (`+0x2000`) is the gamma/LUT block. The Pinebook
Pro does not need a custom gamma curve for a first driver; ignore it.

## Initialisation sequence

1. **Power, clocks, resets.** Enable the VOP's `ACLK`/`HCLK`, set `DCLK` to
   the pixel clock, release the AXI/AHB/DCLK resets, and ensure the PMU
   domain is on. See `cru-clocks.md`.
2. **Preserve the firmware state.** Read `SYS_CTRL`, `DSP_CTRL0`,
   `DSP_CTRL1`, `DSP_HTOTAL_HS_END`, `DSP_VTOTAL_VS_END`, and the window 0
   registers. The Pinebook Pro's U-Boot display path is already driving the
   panel; those values are a working mode. Do not write blindly over them.
3. **IOMMU.** Read `MMU_STATUS` bit 0. For a physical framebuffer, write
   command 1 (disable paging) and poll bit 0 to 0. To use IOVAs, build the
   two-level tables described above, set `MMU_DTE_ADDR`, write command 0 and
   poll bit 0 to 1. The window address is interpreted as an IOVA only while
   paging is enabled.
4. **Output mode and dither.** On this board the eDP is on VOPL, so set
   `DSP_CTRL0` bits 3:0 to P888 (0), not AAAA. For the 6 bpc panel, set
   `DSP_CTRL1` bit 2 (`dither_down_en` = 1), bit 3 (`dither_down_mode` = 1,
   RGB888 to RGB666) and bit 4 (`dither_down_sel` = 0, Allegro); leave bit 1
   (`pre_dither_down_en`) clear. Use AAAA (15) and the pre-dither only if the
   eDP is routed through VOPB.
5. **Output select and polarity.** Clear the standby bit (22); clear the five
   output-enable bits (15-11) and set the eDP bit (14). Set the eDP polarity in
   `DSP_CTRL1` bits 27:24: DCLK = 1, plus the mode's HSYNC/VSYNC polarity.
   Select the eDP source in GRF `SOC_CON20` bit 5: 1 = VOPL, 0 = VOPB.
   Debian's reference uses VOPL (bit 5 set).
6. **Timing.** Write the four timing registers and the two post-processing
   registers with the formulas above.
7. **Window.** Write the source size, destination size/position, stride in
   32-bit words, framebuffer address, format, line-buffer mode and alpha.
   Keep the window disabled while writing the other fields.
8. **Background.** If the window does not cover the screen, set the window's
   background colour so the uncovered area is not undefined.
9. **Commit.** Write `CFG_DONE` bit 0. The frame-sync registers (window
   address, stride, size, position, most control fields) take effect at the
   next frame. The timing registers and the other entries in the
   effective-immediately table do not wait for the commit.
10. **Vblank.** Clear pending `FS_NEW`, enable it if a retrace semaphore is
    needed, and clear `CTRL` interrupt gating as appropriate.
11. **eDP.** The eDP link and panel are separate (`edp-rk3399.md`). The VOP
    can be fully configured before the eDP encoder is enabled; the panel
    stays black until the link trains and the encoder enables video.

For a safe handover from the firmware framebuffer, the sequence is: read the
firmware's VOP settings, program the same mode and the same physical
framebuffer address into the VOP, commit, and only then touch the eDP/panel
path. That keeps the console visible throughout.

## Runtime operations

- **Page flip.** The window address (`YRGB_MST`, and `CBR_MST` for YUV) is
  shadowed. Write the new address and `CFG_DONE`; the VOP switches at the
  next frame boundary. To avoid tearing, keep two buffers and flip on the
  vblank interrupt.
- **Panning.** Move the window's source address and destination position
  together; keep the stride fixed. Changing the source address alone shifts
  the image within the window.
- **Scaling.** `ACT_INFO` is the source rectangle, `DSP_INFO` the destination.
  The VOP's scaler handles the ratio. The line-buffer mode depends on the
  active width, not the scaled width.
- **Cursor.** Use the HWC block (buffer address, position, alpha) or draw the
  cursor in software. A hardware cursor avoids a full-frame redraw on every
  mouse move.
- **DPMS.** The standby bit in `SYS_CTRL` stops scanout; the eDP link and
  panel have their own power states. Blank the panel before stopping the VOP
  if the panel should not show a frozen image.
- **Vblank.** The `FS_NEW` interrupt is the frame boundary. Clear it by
  writing 1; enable it only while a client needs it.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| no image, but the panel is lit | window disabled, wrong address, or output not selected | `WIN0_CTRL0` enable, `YRGB_MST`, `SYS_CTRL` eDP bit |
| image shifted horizontally | `DSP_ST` / `HACT` timing wrong | use `htotal - hsync_start` for `hact_st` |
| image shifted vertically | `VACT` timing wrong | use `vtotal - vsync_start` for `vact_st` |
| tearing | no vblank flip | `FS_NEW` interrupt, double buffer |
| colours wrong / banding | dither missing for the 6 bpc panel | dither-down enabled, mode RGB666, output mode P888 |
| corruption at the right edge | line-buffer mode or stride wrong | width mode, `VIR` = pitch/4 |
| bus error or MMU interrupt | address is physical but the MMU is enabled | `INTR0` bit 14, MMU state |
| FIFO-empty interrupts | memory bandwidth too low, or the clock is too slow | `ACLK`/`DCLK` rates, bus load |
| no image after a plain register write | hiword mask not used, or a frame-sync register written without `CFG_DONE` | re-read the register, check the immediate list and the commit |

A VOP that reads a disabled or wrong window does not necessarily fault: it
scans out the background colour. Always check the window enable and the
address first.

## Quirks and unknowns

- **quirk (observed):** the eDP is on VOPL, which lacks the RGB10 feature, so
  the output mode is P888 with RGB666 dither-down, not AAAA. The AAAA mode and
  pre-dither in the reference drivers apply only to the big VOPB.
- **quirk (observed):** do not read the inactive VOPB's registers through
  `/dev/mem`. Its ACLK/HCLK are gated, and a register read stalled the bus and
  froze the unit during the observation run; read only the active VOP.
- **quirk (inferred):** the VOP register writes are hiword-masked. A plain
  write can clear the output enables or the timing fields.
- **quirk (inferred):** the eDP DCLK polarity bit is set for eDP, unlike the
  DP output where it is clear **[GPL]**. A wrong polarity can produce a
  stable-looking but shifted image.
- **unknown:** whether the firmware leaves paging enabled on the VOP MMU, and
  with which page tables. Read `MMU_STATUS`/`MMU_DTE_ADDR` at handover.
- **observed (Debian 13, kernel 6.12.115, the reference Debian host, 2026-11-26):** the eDP is
  on VOPL: DCLK 148.5 MHz, ACLK 400 MHz, HCLK 100 MHz; VOPB's DCLK is
  70.7 MHz and its clocks are off. `SOC_CON20` reads `0x269` (bit 5 = 1,
  the TRM's "VOP little"), matching. The active CRTC mode is 148500 kHz,
  1920x1080, hsync 1968/2000, htotal 2200, vsync 1083/1088, vtotal 1125.
  The primary plane is XR24 1920x1080 and a second 64x64 AR24 plane sits at
  (957, 539) as the cursor; the HWC block is therefore not required for the
  reference cursor. The eDP connector reports `output_bpc` maximum 6 and no
  EDID. The firmware framebuffer is an efifb at physical `0xf7817000`,
  1920x1080, 16 bpp, stride 3840; the DRM framebuffer is 32 bpp, stride 7680.
  The VOP MMUs are present as `ff8f3f00.iommu` and `ff903f00.iommu`.
  VOPL's `SYS_CTRL` read `0x20805800`: eDP enable (bit 14), RGB enable
  (bit 12) and DP enable (bit 11) set, auto-gating (bit 23) set, standby
  (bit 22) clear. Linux does not clear the RGB/DP enables; the eDP bit is the
  active output. The VOPL MMU `STATUS` read `0x19`: paging enabled (bit 0),
  idle (bit 3), replay buffer empty (bit 4), no fault; the reference uses
  IOVAs, not a physical bypass.
- **unknown:** the VOP's maximum reliable pixel clock on this board with the
  memory bandwidth available; the panel allows 100-160 MHz, but that is a
  panel limit, not a measured ceiling.

### Observed VOPL register state

Debian 13, kernel 6.12.115, 2026-11-26, eDP on VOPL with a 1920x1080
framebuffer. These are the working reference values:

| Register | Value | Decode |
|---|---|---|
| `CFG_DONE` | `0x00000001` | last commit flag |
| `SYS_CTRL` | `0x20805800` | eDP (14), RGB (12), DP (11) enables; auto-gating (23); standby (22) clear |
| `DSP_CTRL0` | `0x00000000` | output mode P888 (0) |
| `DSP_CTRL1` | `0x0800E40D` | eDP DCLK invert (27); LUT enable (0); dither-down enable (2); RGB666 (3); pre-dither (1) clear |
| `DSP_BG` | `0x00000000` | black background |
| `WIN0_CTRL0` | `0x3A000081` | window enable; line-buffer mode 4 (1920x5) |
| `WIN0_CTRL1` | `0x00400000` |  |
| `WIN0_VIR` | `0x01400780` | YRGB stride `0x780` = 1920 32-bit words (7680 bytes) |
| `WIN0_YRGB_MST` | `0x007E9000` | framebuffer IOVA |
| `WIN0_ACT_INFO` | `0x0437077F` | 1920x1080 source |
| `WIN0_DSP_INFO` | `0x0437077F` | 1920x1080 destination |
| `WIN0_DSP_ST` | `0x002A00E8` | x = 232, y = 42 |
| `DSP_HTOTAL_HS_END` | `0x08980020` | htotal 2200, hsync 32 |
| `DSP_HACT_ST_END` | `0x00E80868` | hact_st 232, hact_end 2152 |
| `DSP_VTOTAL_VS_END` | `0x04650005` | vtotal 1125, vsync 5 |
| `DSP_VACT_ST_END` | `0x002A0462` | vact_st 42, vact_end 1122 |
| `MMU_DTE_ADDR` | `0x01BAF000` | page directory at physical `0x1BAF000` |
| `MMU_STATUS` | `0x00000019` | paging enabled, idle, replay empty, no fault |
| `MMU_CMD` | `0x00000000` |  |

The `DSP_ST` (232, 42) is exactly `htotal - hsync_start` and
`vtotal - vsync_start`, confirming the timing formula. The line-buffer mode
is 4 (1920x5), and the MMU is paging-enabled, so the window address is an
IOVA. Reading the inactive VOPB's `SYS_CTRL` stalled the bus and froze the
unit; its state was not captured and is not needed.

The clock tree confirms the routing without touching VOPB: `dclk_vop1` (the
VOPL pixel clock) runs at 148.5 MHz from the integer divider, `dclk_vop0` (VOPB)
is off, and the VOPB gates `aclk_vop0`/`hclk_vop0` have zero enable counts.
The DRM debugfs state shows X scanning out an XR24 primary and a 64x64 AR24
plane at `+677+135` with a buffer IOVA of `0x00100000`: the hardware cursor
plane is in use and works behind the VOP MMU.

The USB-C DisplayPort controller (`dp@fec00000`) has two VOP input endpoints:
endpoint 0 is wired to VOPB (`vop@ff900000`) and endpoint 1 to VOPL. With the
internal panel on VOPL, an external monitor through the dock should be driven
from VOPB — the currently gated VOP. The controller itself is disabled in the
shipping device tree because mainline `cdn-dp` needs an extcon provider this
board does not have; enabling it alone fails probe and breaks DRM binding. See
`usb-c-dock.md`.

## Test plan

1. **Register readback.** After init, read `SYS_CTRL`, `DSP_CTRL0`,
   `DSP_CTRL1`, the four timing registers and the window registers. Success:
   the eDP output bit is set, the standby bit is clear, out mode is P888, the
   timing matches 1920x1080, and the window address is the intended
   framebuffer.
2. **Colour bars.** Fill the framebuffer with a known pattern (bars, then a
   gradient). Success: the panel shows the pattern, colours match, and there
   is no banding at 6 bpc.
3. **Window geometry.** Move the window destination by 8 pixels in X and Y;
   the image moves and the uncovered area shows the background colour.
4. **Page flip.** Alternate two buffers on the `FS_NEW` interrupt. Success:
   no tearing and no dropped frames over a minute.
5. **Vblank counter.** Count `FS_NEW` interrupts at 60 Hz; the count should
   track wall time within the timing tolerance.
6. **Handover.** Boot with the firmware framebuffer visible, program the VOP
   with the same address and mode, and commit. Success: no blank frame and
   the console remains visible.
7. **Regression minimum.** Read the firmware state, program the same mode,
   fill the screen with a known colour, flip buffers on vblank. That covers
   the output path, the timing, the window and the interrupt.

## Open questions

1. Is the VOP MMU paging enabled after U-Boot on this board, and with which
   page tables? Under Debian it is enabled and the driver owns the page
   directory; the state U-Boot leaves before the OS driver loads is still
   unread (read `MMU_STATUS` at handover without touching VOPB).
2. ~~Does U-Boot leave VOPL as the eDP source?~~ Confirmed at the hardware
   level: the eDP output bit is set in VOPL's `SYS_CTRL`, VOPL's pixel clock
   runs at 148.5 MHz, and VOPB's clocks are gated off. The device tree also
   routes `dp@ff970000` to `vop@ff8f0000`.
3. Does the panel tolerate a VOP DCLK change while the eDP link stays trained,
   or must the link be retrained? Not tested; the panel EDID even advertises a
   different timing (141.40 MHz) from the one the kernel runs (148.5 MHz), so
   the link has at least been established against the DT timing only.
4. Does the VOP's hardware cursor work with the firmware's MMU state, or must
   the driver own a mapping for the cursor buffer? With the driver's own page
   tables it works (X uses the 64x64 AR24 plane). With the firmware's tables it
   is unknown; own the mapping.
