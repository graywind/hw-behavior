# RGA2 2D raster graphics accelerator on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- RK3399 TRM V1.1 Part 3, Chapter 2 (Raster Graphic Acceleration): the block
  diagram, feature list, command modes, register map and application notes.
- RK3399 / Pinebook Pro device tree (GPL-2.0): the `rga@ff680000` node,
  clocks, resets, interrupt and power domain. Factual values only.
- Linux mainline: `drivers/media/platform/rockchip/rga/` (GPL-2.0). The
  register map, command-mode start sequence, per-buffer MMU tables and the
  format list. Reference only; facts that rest on this code are marked
  **[GPL]**.
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27: the
  `rockchip-rga` driver binds `ff680000.rga`, reports hardware version
  0x03.02 and registers `/dev/video0`.

Related: `vop-rk3399.md`, `graphics-driver.md`, `video-decode.md`,
`3d-stack.md`.

## Hardware overview

The RK3399 has a separate 2D raster graphics accelerator, RGA2, at
`0xff680000`. It is not the GPU and not the VOP: it is a DMA-driven 2D engine
that reads source images and writes destination images while performing one
or more of:

| Operation | Detail |
|---|---|
| Format conversion | RGB and YUV input/output, BT.601/BT.709 colour matrices, 8-bit and 10-bit YUV, dithering |
| Scaling | Arbitrary non-integer ratios from 1/16 to 16; average filter down, bicubic (bilinear above 2048 pixels wide) up |
| Rotation / mirror | 0, 90, 180, 270 degrees, X/Y mirror |
| BitBLT | Block transfer, colour fill, palette, two-source A+B=B and A+B=C modes |
| Alpha | Per-pixel alpha, colour/alpha channels separately, fading |
| Raster operations | ROP2, ROP3, ROP4 |
| Transparency | Colour keying, stencil test, value ranges |

Limits: 8192 x 8192 source, 4096 x 4096 destination, minimum 34 x 34 for
the Linux driver's buffers, 4-byte stride alignment. The block has an
internal MMU with 4 KiB or 64 KiB pages and four channels (source, source1,
destination, command), each with its own base address.

The RGA is useful wherever pixels must be moved or converted without a 3D
pipeline: window blits and fills in a 2D compositor, scaling a video frame to
the panel, converting a decoded NV12 frame to RGB, or converting a camera
frame. On this board it is a better fit for `app_server`-style 2D acceleration
than the Mali GPU, because it has exactly the operations a 2D driver needs.

## How this board integrates it

| Resource | Value |
|---|---|
| Register base | `0xff680000`, 64 KiB |
| Interrupt | SPI 55, level high |
| Clocks | `ACLK_RGA`, `HCLK_RGA`, `SCLK_RGA_CORE` |
| Resets | `SRST_RGA_CORE`, `SRST_A_RGA`, `SRST_H_RGA` |
| Power domain | `PD_RGA`, domain ID 33, power/status bit 18 |
| System IOMMU | none in the device tree; the RGA has its own internal MMU |
| Observed driver | `rockchip-rga`, hardware version 0x03.02, `/dev/video0` |

The RGA clock tree is in the main CRU:

| Clock | Register | Details |
|---|---|---|
| `SCLK_RGA_CORE` | `CLKSEL_CON(12)` bits 6:5 mux, bits 4:0 divider | parent CPLL/GPLL/NPLL/PPLL; gate `CLKGATE_CON(4)` bit 10 |
| `ACLK_RGA_PRE` | `CLKSEL_CON(11)` bits 6:5 mux, bits 4:0 divider | same parents; gate `CLKGATE_CON(4)` bit 8 |
| `HCLK_RGA_PRE` | `CLKSEL_CON(11)` bits 12:8 divider | from `ACLK_RGA_PRE`; gate `CLKGATE_CON(4)` bit 9 |
| `ACLK_RGA` | gate `CLKGATE_CON(16)` bit 8 | AXI |
| `HCLK_RGA` | gate `CLKGATE_CON(16)` bit 10 | AHB |
| NOC variants | gates `CLKGATE_CON(16)` bits 9/11 | keep on if the NOC path is used |

The RGA has no `iommus` property in the device tree. Its internal MMU is
programmed by the driver, not by the system IOMMU framework; a RenkuOS driver
must build the RGA page tables itself if it wants scatter-gather buffers, or
use physically contiguous buffers.

## Register map

The register space has two parts: a small system block at `0x0000` and a
mode/command block from `0x0100` to `0x017c`. The mode block is what a command
line carries.

### System registers

| Offset | Name | Reset | Purpose |
|---|---|---|---|
| `0x0000` | `SYS_CTRL` | `0x44` | control and reset |
| `0x0004` | `CMD_CTRL` | 0 | command line control |
| `0x0008` | `CMD_BASE` | `0x12345678` | command line base address |
| `0x000c` | `STATUS1` | 0 | command counters and engine busy |
| `0x0010` | `INT` | 0 | interrupt flags, enables and clears |
| `0x0014` | `MMU_CTRL0` | 0 | MMU page size, enable, flush, priorities |
| `0x0018` | `MMU_CMD_BASE` | 0 | command-channel TLB base (word address) |
| `0x001c` | `STATUS2` | 0 | bus error and internal buffer status |
| `0x0020` | `WORK_CNT` | 0 | work counter |
| `0x0028` | `VERSION_INFO` | 0 | major (31:24), minor (23:20), SVN build (19:0) |

`SYS_CTRL` bits:

| Bit | Meaning |
|---|---|
| 0 | start, slave mode only; write 1 to run the loaded command registers |
| 1 | command mode: 0 slave, 1 master |
| 2 | automatic clock gating enable |
| 3 | AXI clock domain soft reset |
| 4 | core clock domain soft reset |
| 5 | auto reset after one frame |

`CMD_CTRL`: bits 12:3 command increment number, bit 2 stop after the current
operation, bit 1 increment valid (auto-cleared), bit 0 command line fetch
start (auto-cleared). `STATUS1` reports the total and current command numbers
and bit 0 engine busy.

`INT`: bit 10 all-commands-finished enable, bit 9 MMU interrupt enable, bit 8
error enable; write-one-to-clear bits 7:4 for current-command-finished,
all-finished, MMU and error; bits 3:0 are the corresponding flags. A driver
normally enables the all-finished interrupt and treats an error flag as a
failed job.

### Mode registers

| Offset | Name | Purpose |
|---|---|---|
| `0x0100` | `MODE_CTRL` | render mode (BitBLT, palette, rectangle fill), BitBLT mode, ROP, alpha mode |
| `0x0104` | `SRC_INFO` | source format, colour swap, rotation, mirror, scaling mode, CSC mode |
| `0x0108` | `SRC_BASE0` | source Y/RGB base address |
| `0x010c` | `SRC_BASE1` | source Cb/Cbr base address |
| `0x0110` | `SRC_BASE2` | source Cr base address |
| `0x0114` | `SRC_BASE3` | second source (A+B=C) base address |
| `0x0118` | `SRC_VIR_INFO` | source virtual stride or tile number |
| `0x011c` | `SRC_ACT_INFO` | source active width/height |
| `0x0120` | `SRC_X_FACTOR` | horizontal scaling factor |
| `0x0124` | `SRC_Y_FACTOR` | vertical scaling factor |
| `0x0138` | `DST_INFO` | destination format and colour swap |
| `0x013c` | `DST_BASE0` | destination Y/RGB base address |
| `0x0140` | `DST_BASE1` | destination Cb/Cbr base address |
| `0x0144` | `DST_BASE2` | destination Cr base address |
| `0x0148` | `DST_VIR_INFO` | destination virtual stride |
| `0x014c` | `DST_ACT_INFO` | destination active width/height |
| `0x0150`/`0x0154` | `ALPHA_CTRL0/1` | alpha blending and fading control |
| `0x0158` | `FADING_CTRL` | fading step |
| `0x015c` | `PAT_CON` | pattern size/offset |
| `0x0160`/`0x0164` | `ROP_CON0/1` | ROP codes; also gradient fill step in colour-fill mode |
| `0x0168` | `MASK_BASE` | mask base address |
| `0x016c` | `MMU_CTRL1` | per-channel MMU enable/flush for the current operation |
| `0x0170`/`0x0174`/`0x0178` | `MMU_SRC_BASE`/`SRC1`/`DST_BASE` | per-channel TLB base addresses |

The mode block is 0x7c bytes; a command line is a contiguous array of the
mode register values, 0x80 bytes in the Linux driver's command buffer
**[GPL]**. The TRM's detailed field descriptions are the reference for the
individual format, rotation, scaling and alpha encodings; do not guess them
from the names.

## Command modes

- **Slave mode** (`SYS_CTRL` bit 1 = 0): the CPU writes every mode register,
  then sets `SYS_CTRL` bit 0 to run one operation.
- **Master mode** (`SYS_CTRL` bit 1 = 1): the CPU writes the command line to
  memory, sets `CMD_BASE` and the command count in `CMD_CTRL`, then sets
  `CMD_CTRL` bit 0. The RGA fetches the command line and runs the commands
  back-to-back. Additional commands can be appended with the increment
  number and the increment-valid bit, and the interrupt can be raised at the
  end of each command or at the end of the line.

The Linux driver uses master mode: it builds a 0x80-byte command buffer in
coherent memory, writes `CMD_BASE`, sets `SYS_CTRL` to 0 and then to `0x22`
(auto-reset plus master mode), clears and enables the interrupts, and writes
`CMD_CTRL = 1` to start **[GPL]**. That sequence is a useful starting point,
but the mode-register values are the part that must follow the TRM.

## Formats and scaling

The format field is four bits, with the same encoding for source and
destination **[GPL]**:

| Value | Format |
|---|---|
| 0 | ABGR8888 |
| 1 | XBGR8888 |
| 2 | RGB888 |
| 4 | BGR565 |
| 5 | ABGR1555 |
| 6 | ABGR4444 |
| 8 | YUV422 semi-planar |
| 9 | YUV422 planar |
| 10 | YUV420 semi-planar |
| 11 | YUV420 planar |
| 12-15 | 1/2/4/8 bpp palette |

Colour swap bits select no swap, R/B swap, alpha swap or UV swap. The CSC
mode selects bypass, BT.601 or BT.709 with two coefficient variants. The
rotation field selects 0/90/180/270 degrees and the mirror field selects none,
X, Y or both. The horizontal and vertical scaling fields select no scaling,
down-scaling or up-scaling; the actual ratios are in `SRC_X_FACTOR` and
`SRC_Y_FACTOR`.

Constraints from the TRM's application notes:

- Vertical up-scaling must use bicubic for sources up to 2K and bilinear above
  2K.
- The result quality degrades when the vertical side is scaled up and the
  horizontal side is scaled down by about 2% in the same operation (the
  TRM's example is 2048x32 to 2008x64).
- The 10-bit YUV input path is present in the enhanced version; do not assume
  it on a plain RGA2 without checking the version or a test pattern.

## Initialisation and operation

1. **Power and clocks.** Enable `PD_RGA` (domain 33, bit 18), then the RGA
   clocks and release the three resets. The block is idle out of reset.
2. **Reset.** Pulse the core and AXI resets if the block was previously used;
   clear all interrupt flags.
3. **Command buffer.** Allocate a coherent 0x80-byte command line. Its
   physical address goes into `CMD_BASE`.
4. **MMU.** For each source and destination buffer, build the RGA page table
   (or use physically contiguous memory), write the per-channel TLB base
   registers, enable the channel in `MMU_CTRL1`, and set the page size and
   enable in `MMU_CTRL0`. Flush the TLB after changing a table.
5. **Mode.** Fill the command line with the source/destination format,
   addresses, strides, active sizes, scaling factors and alpha/ROP settings.
6. **Start.** `SYS_CTRL = 0x22`, clear/enable interrupts, `CMD_CTRL = 1`.
7. **Wait.** The all-commands-finished interrupt (or `STATUS1` bit 0 going
   idle) means the destination buffer is complete. Clear the interrupt.
8. **Fence.** Make the destination visible to its next consumer: clean the
   CPU cache if the CPU will read it, or signal the buffer's fence. The RGA is
   not coherent with the CPU.

## RenkuOS integration

The RGA is the natural 2D engine for this board:

- **`app_server` accelerant.** The accelerant hooks (`B_SCREEN_TO_SCREEN_BLIT`,
  `B_FILL_RECTANGLE`, `B_INVERT_RECTANGLE`, `B_FILL_SPAN`) map onto RGA BitBLT,
  colour fill and ROP operations. A VOP accelerant that uses the RGA for
  copies and fills would remove most CPU copies from the desktop. The first
  version can keep the framebuffer path and add RGA only for blits.
- **Video and camera.** RGA can convert NV12/NV15 to RGB or scale a decoded
  frame to the panel, either as a cheaper alternative to a GPU pass or as the
  path for a player that does not use the GPU. It reads and writes the same
  buffer objects as the decoder and VOP, so the shared-buffer contract from
  `3d-stack.md` applies.
- **Composition.** RGA can alpha-blend a cursor or overlay into a scanout
  buffer without the GPU. The VOP's own HWC is simpler for a cursor; RGA is
  better for scaled overlays and format conversion.
- **Driver shape.** One kernel driver with a job queue, a coherent command
  buffer per job, per-buffer RGA page tables, and fences. The Linux driver is
  a V4L2 mem2mem device; RenkuOS can expose a simpler ioctl or a kernel-side
  service for the accelerant and media stack. Do not port the V4L2 layer.

The block has one engine, so jobs serialize. That is fine for 2D and video
conversion; it is not a second GPU.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| version reads 0 or all ones | clock, power domain or reset | PMU/gates, resets, `VERSION_INFO` |
| engine never goes idle | bad command line or a stuck bus | `STATUS1`, `STATUS2` bus error, reset |
| error interrupt | invalid format/stride/address, MMU fault | `STATUS2`, MMU tables, buffer addresses |
| picture shifted or wrapped | wrong virtual stride | `SRC_VIR_INFO`, `DST_VIR_INFO` |
| wrong colours | format, colour swap, or CSC mode | `SRC_INFO`, `DST_INFO`, CSC selection |
| scaled image distorted | wrong scaling factor or filter mode | `SRC_X_FACTOR`, `SRC_Y_FACTOR`, scaling mode |
| MMU fault on a valid buffer | TLB not flushed, wrong page size, table not built | `MMU_CTRL0/1`, TLB bases, page tables |
| engine hangs after a reset | clocks/reset sequence wrong | clock readback, reset deassert order |

## Quirks and unknowns

- **quirk (observed):** the RK3399 reports RGA version 0x03.02 and the Linux
  driver calls it RGA2. The TRM describes an enhanced RGA2E variant with
  10-bit YUV input and YVYU output; do not assume the enhanced features
  without checking.
- **quirk (hardware):** the RGA has its own MMU and no system IOMMU. Its page
  tables are per-job/per-buffer and must be built by the driver; the system
  IOMMU framework does not see them.
- **quirk (hardware):** the command line is a block of mode-register values,
  not a generic instruction stream. The first word is the mode control and the
  rest follow the mode-register offsets.
- **quirk (TRM):** the vertical up-scale filter changes at 2K source width
  (bicubic below, bilinear above). A driver that always selects one filter
  will be wrong on one side of that boundary.
- **unknown:** the exact maximum throughput and the effect of the AXI QoS
  priorities on display latency. Measure with a blit loop while the VOP scans
  out.
- **unknown:** whether the RGA's 10-bit YUV input/output is usable on this
  RK3399 revision. The version 0x03.02 and the TRM's "enhanced version" note
  are not conclusive.
- **unknown:** the interaction between RGA writes and the VOP's fetch of the
  same buffer. A fence or a VOP vblank handoff is needed; the hardware has no
  implicit ordering between the two masters.

## Test plan

1. **Identity.** Read `VERSION_INFO`. Success: major 3, minor 2 (the observed
   values), not 0 or all ones.
2. **Reset.** Pulse the resets and read the version again. Success: the same
   value and the engine idle bit clear.
3. **Copy.** Copy a known RGB image from one buffer to another with a 1:1
   BitBLT. Success: byte-identical destination and the all-finished
   interrupt.
4. **Scaling.** Scale the same image up and down by non-integer ratios.
   Success: the expected geometry and no wrapping; compare against a software
   scaler for gross errors.
5. **Format conversion.** Convert NV12 to RGB and RGB to NV12. Success:
   correct colours and no channel swap.
6. **Rotation/mirror.** Rotate 90/180/270 and mirror. Success: the expected
   orientation.
7. **Alpha/ROP.** Blend a semi-transparent overlay and run a ROP operation.
   Success: the expected pixel values.
8. **MMU.** Use a scatter-gather buffer through the internal MMU, then unmap
   it. Success: correct output and a reported fault on the unmapped access.
9. **End-to-end.** Use the RGA for window blits in the desktop and for video
   frame conversion. Success: no tearing, no corruption, and lower CPU load
   than the software path.
10. **Regression minimum.** Identity, one copy, one scale, one NV12-to-RGB
    conversion.

## Open questions

1. Does this RK3399 support the RGA2E 10-bit YUV path, or only the plain RGA2
   formats?
2. What is the real 2D throughput for 1920x1080 blits and for NV12-to-RGB
   conversion, and does it leave enough AXI bandwidth for the VOP?
3. Should the RGA be exposed through the VOP accelerant, a separate 2D
   service, or both?
4. How should RGA and VOP buffer ownership be synchronized: a fence per job,
   a vblank handoff, or both?
5. Is the internal MMU's 64 KiB page mode useful for large video frames, or
   does the driver stay on 4 KiB pages?
