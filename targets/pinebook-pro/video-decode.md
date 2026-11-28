# Video decoding acceleration on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399), 1920x1080 eDP panel
Sources consulted:
- RK3399 TRM V1.1 Part 3, Chapter 5 (Multi-format Video Decoder And Encoder):
  the two processing cores, codec profiles, frame formats, register map and
  the decoder enable/interrupt model.
- Pinebook Pro / RK3399 device tree (GPL-2.0): the `vpu` and `vdec` nodes,
  interrupts, clocks, IOMMUs and power domains. Factual values only.
- Linux mainline: `drivers/media/platform/verisilicon/` (Hantro VPU, GPL-2.0)
  and `drivers/media/platform/rockchip/rkvdec/` (GPL-2.0). The register
  layouts, the stateless decode model, output formats and the RK3399 variant
  differences. Reference only; facts that rest on this code are marked
  **[GPL]**.
- RenkuOS/Haiku source: `headers/private/media/DecoderPlugin.h`,
  `src/kits/media/MediaDecoder.cpp` and
  `src/add-ons/media/plugins/ffmpeg/AVCodecDecoder.cpp` (MIT). The media
  decoder plugin interface and the existing FFmpeg-based software decoder.
- `vop-rk3399.md` in this repository: the VOP's YUV formats and IOMMU.
- `3d-stack.md`: the shared buffer contract and the GPU buffer interface.
- Observation: Debian 13, kernel 6.12.115, 2026-11-26. The board runs its
  display on VOPL; the video blocks were not exercised.

Related: `vop-rk3399.md`, `3d-stack.md`, `cru-clocks.md`, `audio-es8316.md`.

## Hardware overview

The RK3399 has two separate video processing blocks, both fed by the same
TRM chapter but driven by different Linux drivers:

| Block | Node | Core | Decode | Encode |
|---|---|---|---|---|
| VPU | `video-codec@ff650000` | Hantro/Verisilicon VPU2, encoder at `+0x000`, decoder at `+0x400` | MPEG-2, VP8, H.264 (hardware capable, disabled in Linux) | JPEG baseline |
| VDEC | `video-codec@ff660000` | Rockchip VDEC | H.264, HEVC, VP9 | none |

The TRM describes the pair as the multi-format video codec: H.264, HEVC and
VP9 decoding up to 4K, MPEG-1/2/4 and JPEG decoding, H.264 and JPEG encoding,
an embedded MMU on each core, and separate frame-timeout, frame-finish, bus
error and bitstream-error interrupts. The two cores are independent: the VPU
has a 1080p encode/decode core and the VDEC has the 4K HEVC/VP9/H.264 core.

For this board the split that matters is:

- **Use VDEC for H.264, HEVC and VP9.** The Linux RK3399 variant deliberately
  disables H.264 decoding on the VPU ("this ensures userspace applications use
  the Rockchip VDEC core, which has better performance") **[GPL]**. The VDEC
  is the 4K-capable core and the one to implement first.
- **Use the VPU for MPEG-2 and VP8 decoding and for JPEG encoding.** The
  RK3399 VPU variant exposes those, and its H.264 decoder is left off. If a
  later driver wants the VPU's H.264 path, it exists, but it is not the
  performance path.

Neither block has a firmware blob. They are register-driven: the driver writes
a frame's parameters and buffer addresses, sets the decoder-enable bit, and
waits for an interrupt. The hard part is not firmware but the **stateless**
model: the hardware does not parse a whole elementary stream, so the caller
must supply the parsed parameter sets, slice/frame headers and reference-frame
addresses for every frame. On Linux this is the V4L2 stateless decoder API
(`V4L2_CID_STATELESS_H264_*`, `_HEVC_*`, `_VP9_*`) **[GPL]**. RenkuOS has no
V4L2, so the same information has to cross a native interface.

Both cores sit behind their own IOMMU and write decoded frames to memory; the
display is a separate consumer. A decoded NV12 frame can be scanned out by the
VOP directly (the VOP supports YUV420SP/YUV420P up to 10-bit), or sampled by
the GPU for composition. No conversion is mandatory for simple playback.

## How this board integrates the blocks

| Resource | VPU (`ff650000`) | VDEC (`ff660000`) |
|---|---|---|
| Register window | 2 KiB (`0x800`) | `0x480` bytes |
| Interrupts | 114 `vepu`, 113 `vdpu` | 116 `vdec` |
| IOMMU | `0xff650800`, IRQ 115 | `0xff660480` (read) and `0xff6604c0` (write), IRQ 117 |
| Clocks | `ACLK_VCODEC`, `HCLK_VCODEC` | `ACLK_VDU`, `HCLK_VDU`, `SCLK_VDU_CA`, `SCLK_VDU_CORE` |
| Power domain | `PD_VCODEC`, ID 31, power/status bit 16 | `PD_VDU`, ID 32, power/status bit 17 |
| Firmware | none | none |

The VPU's 2 KiB window covers the encoder at `+0x000` and the decoder at
`+0x400`; its IOMMU is at `+0x800` and its cache-control registers at `+0xc00`.
The VDEC's window is `0x480` bytes; its two IOMMU register sets are at `+0x480`
(read) and `+0x4c0` (write), and its luma/chroma prefetch cache registers are
at `+0x400` and `+0x440` **[GPL]**.

The IOMMU is the same Rockchip two-level, 4 KiB-page design as the VOP's,
described in `vop-rk3399.md`; the VDEC has two masters (read and write) and
therefore two register sets. The VOP's paging rules and fault handling apply.

### Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-27:

- `rkvdec` binds `ff660000.video-codec` and registers `/dev/video3` as
  `rkvdec`; it joins IOMMU group 2.
- `hantro_vpu` binds `ff650000.video-codec`, joins IOMMU group 3, and
  registers `/dev/video4` as `rockchip,rk3399-vpu-enc` and `/dev/video5` as
  `rockchip,rk3399-vpu-dec`.
- The loaded format helpers are `v4l2_h264`, `v4l2_vp9` and `v4l2_jpeg`, which
  confirms the stateless H.264/VP9 controls and the JPEG encoder path.
- The VDEC module prints the kernel's "module is from the staging directory"
  warning; that is a Linux staging-tree status, not a hardware limitation.
- No firmware is requested or loaded by either block.
- The two codec nodes sit in **distinct power domains**: `video-codec@ff650000`
  (Hantro VPU) is in domain 31 and `video-codec@ff660000` (VDEC) in domain 32,
  and each is in its own IOMMU group (3 and 2). They can be powered and reset
  independently.
- The RGA is a separate device, `/dev/video0`, documented in
  `rga-rk3399.md`.

The Debian VDEC input formats are H.264, HEVC and VP9 slice/frame formats,
with NV12/NV15 (and, for H.264 4:2:2, NV16/NV20) output. The VPU exposes
MPEG-2 and VP8 decode plus JPEG encode; its H.264 decoder is not enabled in
the Linux RK3399 variant.

## VDEC register map

Offsets from `0xff660000`. All registers are 32-bit.

| Offset | Name | Purpose |
|---|---|---|
| `0x000` | ID | read-only: product number, level, decoder support, profile, codec flags; reset `0x68761f00` |
| `0x004` | INT | interrupt status and decoder enable |
| `0x008` | SYSCTRL | endian/swap, H.264 stream mode, decode mode |
| `0x00c` | PICPAR | luma and chroma horizontal strides in 16-byte units, and the slice count |
| `0x010` | STRM_RLC_BASE | bitstream (or RLC) base address |
| `0x014` | STREAM_LEN | bitstream length in bytes |
| `0x018` | CABAC_TBL_BASE | CABAC table base address |
| `0x01c` | DECOUT_BASE | output picture base address |
| `0x020` | Y_VIRSTRIDE | luma plane size in 16-byte units |
| `0x024` | YUV_VIRSTRIDE | luma + chroma plane size in 16-byte units |
| `0x028` onward | REF_BASE | reference picture bases: HEVC 15, H.264 15, VP9 3 |
| after the reference bases | REF_POC | reference picture order counts |
| later | COLMV_BASE, ERROR_INFO_BASE, scan list | motion-vector and error-report buffers |
| `0x18c` | QOS_CTRL | bus QoS |
| `0x400`/`0x410` | luma prefetch cache block/command | luma cache control |
| `0x440`/`0x450` | chroma prefetch cache block/command | chroma cache control |

The register layout is format-specific after the common block: H.264 uses the
reference/POC list, HEVC uses 15 reference slots and its own parameter
buffers, VP9 uses three reference slots and segment-id buffers. The TRM's
register summary and the Linux variant's register struct are the detailed
references; a driver should define the common block first and add each
codec's parameter block as it is implemented.

### INT (`0x004`)

| Bit | Name | Meaning |
|---|---|---|
| 0 | DEC_E | write 1 to start; hardware clears it on completion, bus error or timeout |
| 1 | DEC_CLKGATE_E | dynamic clock gating enable |
| 2 | STRMD_CLKGATE_DIS | disable stream-decoder clock gating |
| 3 | TIMEOUT_MODE | timeout period select |
| 4 | IRQ_DIS | disable decoder interrupts; polling only |
| 5 | TIMEOUT_E | timeout interrupt enable; reset value is 1 |
| 6 | BUF_EMPTY_E | buffer-empty interrupt enable |
| 7 | STMERR_WAITDECFIFO_EMPTY | stream-error handling waits for the decode FIFO to empty |
| 8 | IRQ | decoder interrupt (masked) |
| 9 | IRQ_RAW | raw decoder interrupt; write 1 to clear |
| 10 | DEC_E_REWRITE_VALID | allow rewriting DEC_E while the decoder is running |
| 11 | COMMONIRQ_MODE | common interrupt mode |
| 12 | RDY_STA | a picture is decoded and the loop filter has finished |
| 13 | BUS_STA | AXI bus error; hardware self-resets |
| 14 | ERR_STA | bitstream error; hardware self-resets for HEVC/VP9 and for H.264 in the default error mode |
| 15 | TIMEOUT_STA | decoder idle too long; hardware self-resets |
| 16 | BUF_EMPTY_STA | input buffer empty |
| 17 | COLMV_REF_ERR_STA | a reference frame's motion-vector buffer was invalid |
| 18 | CABU_END_STA | CABAC or stream-decoder end status |
| 19 | H264ORVP9_ERR_MODE | error handling mode |
| 20 | SOFTRST_EN_P | write 1 to soft-reset the decoder |
| 21 | FORCE_SOFTRESET_VALID | force the soft reset |
| 22 | SOFTRESET_RDY | soft reset finished |
| 23 | WR_DDR_ALIGN_EN | align write bursts to DDR |

The normal completion path is: `RDY_STA` set and `DEC_E` cleared. A non-ready
interrupt with `ERR_STA`, `TIMEOUT_STA`, `BUS_STA` or `COLMV_REF_ERR_STA` is a
failed frame. The Linux handler treats any interrupt without `RDY_STA` as an
error and restores the IOMMU if the hardware self-reset **[GPL]**.

### SYSCTRL (`0x008`)

| Field | Bits | Meaning |
|---|---|---|
| DEC_MODE | 21:20 | 0 HEVC, 1 H.264, 2 VP9 |
| STREAM_START_BIT | 18:12 | exact bit in the start word where decoding begins |
| RLC_MODE | 11 | 1 = input is RLC data, 0 = normal bitstream |
| RLC_MODE_DIRECT_WRITE | 10 | CABAC output direct write |
| OUT_CBCR_SWAP | 8 | swap Cb/Cr in the output |
| OUT_SWAP32 / OUT_ENDIAN | 7:6 | output word swap and endianness |
| STR_SWAP64 / STR_SWAP32 / STR_ENDIAN | 5:3 | bitstream word swap and endianness |
| H264_RPS_MODE | 24 | 0 hardware-parsed RPS, 1 software-parsed |
| H264_STREAM_MODE | 25 | 1 = random/stream packets |
| H264_STREAM_LASTPACKET | 26 | last packet of a frame |
| H264_FIRSTSLICE_FLAG | 27 | first packet of a frame |
| H264_FRAME_ORSLICE | 28 | 0 frame, 1 slice |

For normal playback set `DEC_MODE` to the codec, little-endian with no swaps,
`RLC_MODE = 0`, and the H.264 flags to "frame" mode when the whole frame is
submitted at once. The board's memory is little-endian; the swap bits are for
big-endian or 64/128-bit bus environments and should stay clear.

## VPU register map

The VPU encoder is at `0xff650000`; the decoder is at `0xff650400`. The
decoder's register names are the VPU2 layout, not the older Hantro G1 offsets:
the interrupt register is at decoder offset `0xdc`, not `0x004`.

| Decoder offset | Name | Purpose |
|---|---|---|
| `0x0c8` | DEC_CTRL0 | decode mode, output disable, filter disable, stream-endian bits |
| `0x0d0` | ERROR_CONCEALMENT | error concealment threshold |
| `0x0dc` | INTERRUPT | status and enable |
| `0x0e4` | EN_FLAGS | block enables and cache enable |
| `0x0e8` | SOFT_RESET | write 1 to reset |
| `0x0fc` | ADDR_DST | output frame address |
| `0x100` | ADDR_STR | bitstream address |
| `0x104` | REFBUF_RELATED | reference buffer control |
| `0x150`+ | H264_ADDR_REF(n) | reference frame addresses |
| `0x1b8` | H264_PIC_MB_SIZE | picture width/height in macroblocks |
| `0x1bc` | H264_CTRL | reference count and control |
| `0x1c0` | CURRENT_FRAME | current frame number |
| `0x1c4` | REF_FRAME | reference frame number |

The interrupt register is at decoder offset `0x0dc`: bit 0 is `DEC_E` on a
write and the decoder IRQ on a read; bit 1 disables the IRQ; bit 4 is decoder
ready; bit 5 is a bus error; bit 6 is buffer; bit 8 ASO; bit 9 slice; bit 10
picture-info; bit 12 error; bit 13 timeout. The exact bit assignment differs
between the VPU2 and the older G1; read the variant's map before writing it.

The encoder block at `0xff650000` supports H.264 and JPEG encoding according
to the TRM; the Linux RK3399 variant exposes JPEG baseline only **[GPL]**. It
is not needed for playback and is out of scope here.

## Decode model

A frame is decoded in one pass, but the driver does not parse the stream. The
caller supplies, per frame:

- the bitstream buffer and its length, plus the start bit if the frame does
  not begin on a byte boundary;
- the codec and profile parameters parsed from the SPS/PPS (or the VP9
  frame header): dimensions, bit depth, chroma format, reference counts,
  scaling matrices, tile/segment parameters;
- the slice/frame header fields the hardware needs: quantization offsets,
  loop-filter parameters, reference lists, POC values;
- the addresses of the reference frames and of the output frame, in GPU
  (IOMMU) address space;
- workspace buffers: CABAC table, column motion vectors, error info, scan
  list, depending on the codec.

The hardware writes the decoded picture in NV12 (8-bit) or NV15 (10-bit) for
4:2:0, and NV16/NV20 for 4:2:2 on H.264 **[GPL]**. The output addresses,
strides and reference bases all go through the block's IOMMU; the physical
pages can be scattered, but the frame layout is linear.

The Linux drivers are **stateless**: every frame is a separate `QBUF` with the
parsed controls attached, and the driver writes the whole register set for
that frame. There is no firmware holding decoder state between frames. A
RenkuOS driver should follow the same model: one submit per frame, explicit
reference addresses, no hidden state in the kernel other than the allocated
buffers.

### Frame layout

- `DECOUT_BASE` points at the luma plane. The chroma plane follows it at the
  luma plane size; the driver does not supply a separate chroma address for
  the common 4:2:0 case.
- The **row strides** are in `PICPAR` (`0x00c`): luma and chroma horizontal
  strides divided by 16. They are not in the `*_VIRSTRIDE` registers.
- `Y_VIRSTRIDE` (`0x020`) is not a row stride: it is the **luma plane size**
  in 16-byte units. `YUV_VIRSTRIDE` (`0x024`) is the luma plus chroma plane
  size, also in 16-byte units. The Linux driver computes
  `y_size = aligned_width * aligned_height`,
  `yuv_size = y_size * 3 / 2` for 4:2:0 (or `2 * y_size` for 4:2:2), and
  writes `size / 16` **[GPL]**. A driver that puts a row stride in these
  registers will produce a corrupted picture.
- Width alignment is 16 pixels for H.264/VP8 and 64 pixels for HEVC; height
  alignment is 16 pixels. The visible rectangle can be smaller than the
  aligned buffer; the VOP's window can display the visible part.
- 10-bit output uses 16-bit samples in NV15 layout; 4:2:2 uses NV16/NV20.
  The output endianness and Cb/Cr order are controlled in `SYSCTRL`.

### H.264

The VDEC path needs the reference list (up to 15 frames), their POCs, the
current POC, the scaling matrices, the CABAC table, and the slice header
fields. The hardware can parse the reference picture set itself or take a
software-parsed RPS; the Linux driver uses the hardware mode on RK3399
**[GPL]**. The VPU's H.264 decoder is the same model but is not the preferred
core on this SoC.

### HEVC

HEVC uses up to 15 reference frames, its own parameter buffers (SPS/PPS,
scaling list, slice parameters), and column motion-vector buffers. Main and
Main10 profiles are supported up to 4K; the output is NV12 or NV15. The
register block is larger than H.264's and includes CTU/CABAC parameters that
the caller must supply.

### VP9

VP9 uses three reference frames (last, golden, altref), per-segment
parameters, a compressed-header offset, and segment-id buffers. The output is
NV12 or NV15. VP9 has no separate POC list; the frame header supplies the
reference indices and sizes.

### MPEG-2 and VP8 (VPU only)

The VPU decodes MPEG-2 and VP8. The register map is the "other format" map at
`vpu_base + 0x400`, with format-specific control registers and the reference
frame addresses. These are lower priority than H.264/HEVC/VP9 because the
board's media files and the panel are 1080p; the VPU handles 1080p MPEG-2 and
VP8 comfortably.

## Initialisation sequence

1. **Power.** Enable `PD_VCODEC` (domain 31, bit 16) for the VPU and/or
   `PD_VDU` (domain 32, bit 17) for the VDEC. The domains are independent.
2. **Clocks.** Enable `ACLK_VCODEC`/`HCLK_VCODEC` or
   `ACLK_VDU`/`HCLK_VDU` and the VDEC's `SCLK_VDU_CA`/`SCLK_VDU_CORE`.
   Read the rates back; the media clock may be shared with other blocks.
3. **Reset.** Software-reset the core through its own reset bit (VDEC
   `INT` bit 20/21, VPU `SOFT_RESET` at decoder `0x0e8`) and poll for the
   ready bit. The CRU also has resets, but the block's own reset is enough
   for a warm restart.
4. **IOMMU.** Build the page tables, attach the device, enable paging. For
   the VDEC, program both the read and write register sets. Without the
   IOMMU, the core uses physical addresses and must be given physically
   contiguous buffers; the IOMMU path is the flexible one.
5. **Clear interrupts.** Write the status register to clear any stale bits,
   then enable the ready/error/timeout interrupts.
6. **Allocate buffers.** Bitstream input, reference frames, output frames,
   CABAC table, column motion vectors, error info. All must be reachable by
   the core through the IOMMU and mapped read/write as the core requires.
7. **Submit the first frame.** Write the parameter block, the buffer
   addresses and lengths, then set `DEC_E`. The first frame is usually an
   IDR/key frame; reference frames are not valid before it.
8. **Wait.** Poll or take the interrupt. A ready interrupt with no error
   means the output buffer holds a frame. A timeout or bus error means the
   frame failed; reset the core and the IOMMU before the next submit.
9. **Present.** Hand the output buffer to the display or the GPU. Do not
   reuse it as a reference until the display has finished with it.

## Runtime operations

### Submitting a frame

1. Validate the input buffer and every reference/output address against the
   buffers mapped in the current IOMMU domain. A user-supplied address that
   is not mapped must be rejected before it reaches the hardware.
2. Write the common block: `SYSCTRL` (codec mode, endianness), `PICPAR`,
   `STRM_RLC_BASE`, `STREAM_LEN`, `CABAC_TBL_BASE`, `DECOUT_BASE`,
   `Y_VIRSTRIDE`, `YUV_VIRSTRIDE`.
3. Write the codec-specific block: reference bases and POCs, scaling
   matrices, slice/frame parameters, column motion-vector buffers, segment
   data.
4. Clear stale status, then write `INT` with `DEC_E` set (and the timeout
   enable). The write to `DEC_E` is the commit point.
5. Wait for the interrupt or poll `RDY_STA`. On success, the output buffer is
   complete and the next frame can be queued.
6. Signal the output fence and return the buffer to the caller. If the CPU
   will read the frame, invalidate the CPU cache for the buffer range; the
   decoder is not coherent with the CPU.

### Reference management

- Keep every reference frame mapped and alive until no queued frame can
  reference it. The hardware reads reference pixels and motion vectors; a
  freed buffer is a use-after-free that the IOMMU reports as a fault.
- A frame can be both an output and a future reference. The driver needs a
  small DPB (decoded picture buffer) allocator with reference counts, not a
  simple two-buffer swap chain.
- On a seek or a stream discontinuity, flush all queued frames, drop the DPB,
  reset the core, and start again from the next key frame. Do not try to
  carry references across a seek.

### Interrupts and watchdog

- The ready interrupt is the normal completion. Read the status once, clear
  it by writing the same value back (or zero, as the Linux handler does), and
  decide success from `RDY_STA`.
- A frame that never completes is a hang. The Linux driver arms a delayed
  watchdog and, on expiry, resets the core and fails the frame **[GPL]**. A
  RenkuOS driver should do the same: the hardware timeout is enabled by
  default, but a stuck bus or a bad descriptor can still hang the core.
- On any error, restore the IOMMU after the core's self-reset. The Linux
  RK3399 handler reattaches an empty domain to clear stale translations
  **[GPL]**; the equivalent is to disable paging, flush, and re-enable with a
  clean table.

### Power management

- The two blocks have separate power domains. Power down the one not in use;
  the VDEC and VPU are not needed for audio or display.
- Runtime power-down: stop the queue, wait for the current frame, reset the
  core, disable the IOMMU, gate the clocks, disable the domain.
- Resume reverses the sequence and reinitialises the core; the register state
  does not survive a domain power-off.
- Decoding at 1080p is well below the 4K capability of the VDEC; the clock
  can be lowered for 1080p to save power, but the rate must still cover the
  frame's macroblock throughput. Measure before fixing a rate.

## RenkuOS integration

RenkuOS has no V4L2, no DRM and no libva. The Linux hantro/rkvdec drivers
cannot be linked in as they are (GPL) and would not fit the OS even if the
licence allowed it. The stack has to be built from the hardware document and
the MIT-licensed userspace pieces.

The pieces:

| Layer | Choice | Notes |
|---|---|---|
| Bitstream parsing | FFmpeg's H.264/HEVC/VP9 parsers (LGPL) | Already used by the in-tree FFmpeg decoder plugin |
| Decoder driver | native RenkuOS kernel driver | One driver for VDEC, optionally a second for VPU; registers, IOMMU, buffers, fences |
| Userspace decoder | Haiku `Decoder` plugin or FFmpeg hwaccel | The plugin interface takes encoded chunks and returns decoded frames |
| Presentation | VOP YUV420SP plane, or GPU sampling | The VOP supports YUV420SP up to 10-bit; no conversion needed for playback |
| Buffer sharing | the same kernel buffer object as the 3D stack | `3d-stack.md` defines the contract; video reuses it |

There are three plausible integration paths:

1. **Native decoder plugin (recommended).** A `Decoder` plugin that uses
   FFmpeg's parsers and libavcodec's headers, but calls the native hardware
   driver for the decode. The plugin owns the DPB and the frame queue; the
   media kit sees ordinary decoded frames. This avoids inventing a V4L2
   compatibility layer and keeps the hardware API small.
2. **FFmpeg hwaccel.** Add a custom `AVHWDeviceContext`/`AVHWFramesContext`
   backend to the FFmpeg build and let `avcodec` drive it. This reuses
   FFmpeg's decode loop but requires patching or configuring FFmpeg for a
   non-Linux device, and the FFmpeg version must support the hwaccel API the
   plugin uses.
3. **V4L2 stateless shim.** Implement the subset of V4L2 request API that
   the Linux hantro/rkvdec drivers and FFmpeg's `v4l2request` hwaccel expect.
   This maximises compatibility but adds a large kernel surface (V4L2
   ioctls, media controller, request API) that RenkuOS does not otherwise
   need.

Recommendation: path 1. It matches the OS's existing media kit, keeps the
kernel interface native and small, and reuses the parsers that are already
present in the FFmpeg plugin. Path 2 is the fallback if the FFmpeg decode
loop turns out to provide something the plugin cannot.

The native kernel interface needs only:

- open/close, query capabilities (codecs, profiles, 8/10-bit, 4:2:0/4:2:2);
- buffer create/map/free for bitstream, reference, output and workspace
  buffers, shared with the GPU/VOP allocator;
- submit a frame with the parsed parameter block and buffer handles, plus an
  input and output fence;
- wait, reset, and error reporting (the frame's error status and the faulting
  address);
- a way to allocate and free the DPB, or let userspace manage it through
  buffer handles.

The kernel does not parse the stream and does not know about codecs beyond
the register block it writes. The parser and the DPB policy stay in
userspace. That keeps the trust boundary clear: the hardware can only reach
buffers mapped in the submitting context's IOMMU domain.

### Presentation

- The VOP's YUV420SP format can scan out the decoder's NV12 output directly.
  The VOP window has its own IOMMU, so the same physical pages must be mapped
  in both the video and VOP domains, or the buffer must be physically
  contiguous. `3d-stack.md`'s shared-buffer contract covers this.
- The VOP's YUV420 virtual stride must be 8-byte aligned (16-byte for
  10-bit); the decoder's aligned width and the visible width may differ, so
  the window's active area is the visible rectangle.
- If the decoder's output is NV15 (10-bit) and the panel path is 8-bit
  RGB666, the VOP or GPU must reduce the depth. The panel's 6-bit output
  already involves dithering; adding 10-bit decode is a colour-pipeline
  decision, not a decode requirement.
- For a player that composites subtitles or UI, the GPU path from
  `3d-stack.md` samples the NV12 planes; for plain full-screen playback, the
  VOP path is cheaper.

## Milestones

1. **Block identity and reset.** Read the VDEC ID, reset it, read it again.
   Test: ID matches the expected product/level fields, the reset-ready bit
   sets, and a second reset still works.
2. **IOMMU mapping.** Map a buffer, decode a frame into it, unmap, and
   confirm faults are reported. Test: correct output; a deliberate unmapped
   address produces a fault and the core recovers.
3. **H.264 1080p.** Decode a known H.264 stream with the VDEC, compare frame
   checksums against the software decoder. Test: bit-exact or within the
   documented tolerance, no timeouts, stable over a long stream.
4. **HEVC and VP9.** Repeat with 8-bit HEVC and VP9, then 10-bit HEVC.
   Test: checksums and no corruption; the 10-bit path produces NV15.
5. **DPB and seeking.** Implement reference management, flush and seek.
   Test: seeking to a key frame, dropping a broken frame, no use-after-free
   under repeated seeks.
6. **Media integration.** A `Decoder` plugin or FFmpeg hwaccel plays a file
   through the media kit, with the VOP scanning out the NV12 frames. Test:
   smooth playback at 1080p, audio in sync, no tearing or dropped frames.
7. **VPU path.** MPEG-2 and VP8 through the VPU, and JPEG encode if needed.
   Test: checksums and encode output.
8. **Power and performance.** Measure decode power at 1080p, frame time,
   and the effect of clock scaling. Test: playback within the panel's frame
   time, no thermal throttle surprise.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| ID reads 0 or all ones | power domain or clock off | PMU status, gates, reset |
| DEC_E never clears, no interrupt | interrupt masked, clock gated, bad buffer address | `INT`, clocks, IOMMU mapping |
| ready interrupt but corrupted picture | wrong strides, wrong reference base, wrong output format | `PICPAR` row strides, `Y_VIRSTRIDE`/`YUV_VIRSTRIDE` sizes, `DECOUT_BASE`, `SYSCTRL` |
| bus error | unmapped or misaligned buffer, IOMMU disabled with scattered memory | IOMMU tables, buffer alignment |
| timeout | core hung on a malformed parameter block or a stuck bus | watchdog, reset, parameter validation |
| bitstream error | truncated frame, wrong start bit, wrong codec mode | `SYSCTRL`, start bit, input length |
| colmv reference error | freed or wrong reference buffer | DPB reference counts, reference base registers |
| green or shifted chroma | Cb/Cr order, stride, or NV12/NV15 mismatch | `SYSCTRL` swap bit, output format |
| works for one frame then fails | reference buffer freed or output reused too early | DPB lifetime, display fence |
| decode hangs after seek | stale references or stale IOMMU translations | flush, reset, reattach empty IOMMU domain |

## Quirks and unknowns

- **quirk (hardware):** the VDEC's `Y_VIRSTRIDE`/`YUV_VIRSTRIDE` registers are
  plane sizes in 16-byte units, not row strides. This is the most common way
  to get a scrambled first frame.
- **quirk (Linux choice):** RK3399's VPU can decode H.264 in hardware, but the
  Linux variant disables it so that H.264 uses the faster VDEC. A RenkuOS
  driver should do the same; there is no benefit to two H.264 paths.
- **quirk (stateless):** the hardware has no stream parser or firmware. Every
  frame's parameter sets, reference list and POC values must come from
  userspace. A driver that expects the hardware to parse an elementary
  stream will not work.
- **quirk (IOMMU):** the VDEC has separate read and write IOMMU register
  sets; both must be programmed. The VPU has one.
- **quirk (formats):** H.264 4:2:2 output is NV16/NV20, not NV12. The
  decoder's output format must match the stream's chroma format.
- **unknown:** the exact output alignment rules for every codec and profile.
  The Linux driver aligns width to 16 (H.264/VP8) or 64 (HEVC) and height to
  16; verify on hardware for 10-bit and 4:2:2.
- **unknown:** the maximum reference count and DPB size the RK3399 VDEC
  variant supports in practice; the TRM and the Linux variant give limits,
  but a stress test with a long GOP is the real check.
- **unknown:** whether the VDEC can decode 4K on this board's memory
  bandwidth while the display is active. The panel is 1080p, so 4K decode is
  a stress case, not a requirement.
- **unknown:** the VPU's H.264 decoder quality and speed versus the VDEC on
  this specific revision; Linux's choice is a strong hint but not a
  measurement.

## Test plan

1. **Identity.** Read the VDEC ID; for the VPU, reset it and decode a known
   MPEG-2 or VP8 frame as the functional check (the VPU2 has no readable ID
   register in the map). Success: plausible VDEC product/level fields, not 0
   or all ones, and a correct VPU frame.
2. **Reset.** Soft-reset each core and poll the ready bit. Success: the bit
   sets within the timeout and the ID still reads correctly.
3. **IOMMU.** Decode one frame through a mapped buffer; then submit an
   unmapped address. Success: the first frame is correct, the second raises a
   fault, and a reset makes the core usable again.
4. **H.264.** Decode a 1080p H.264 stream with B-frames and multiple
   references; compare every frame's checksum with the software decoder.
   Success: exact match and no drift over at least 300 frames.
5. **HEVC.** Repeat with 8-bit and 10-bit HEVC. Success: exact match; the
   10-bit output is NV15 and the VOP can display it or the GPU can convert
   it.
6. **VP9.** Repeat with a VP9 profile-0 stream. Success: exact match.
7. **Seek and error.** Seek repeatedly, truncate a frame, and feed a
   corrupted NAL. Success: the driver drops the bad frame, resets if needed,
   and resumes at the next key frame.
8. **End-to-end.** Play a 1080p file through the media kit with audio.
   Success: smooth video, audio in sync, no visible corruption, CPU load low
   enough that the fanless board stays responsive.
9. **Regression minimum.** Identity, one H.264 frame, one seek, one corrupted
   frame. Those cover the core, the IOMMU, the DPB and the error path.

## Open questions

1. Which userspace path is chosen: a native `Decoder` plugin, an FFmpeg
   hwaccel, or a V4L2 shim? (Recommendation: the native plugin.)
2. Which FFmpeg version and licence configuration does RenkuOSPorts ship, and
   does its H.264/HEVC/VP9 parser expose the fields the hardware needs?
3. Who owns the decoded frames between the decoder, the VOP and the GPU?
   The shared-buffer contract in `3d-stack.md` must be settled first.
4. Is 10-bit output required? The panel is 8-bit RGB666; 10-bit decode is
   only useful if a later colour pipeline preserves it.
5. Does the VPU's JPEG encoder matter for the product (thumbnails, camera),
   or can it stay unimplemented?
6. What is the real 1080p decode power and clock floor on this board? Measure
   before choosing a DVFS policy; the reference runs no decode at idle, so
   there is no observation to reuse.
7. ~~Are the two video power domains shared with other blocks?~~ Closed: no.
   The Hantro VPU and the VDEC are in separate power domains (31 and 32) with
   separate IOMMU groups, so each can be powered down on its own.
