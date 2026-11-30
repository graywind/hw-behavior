# Display and HDMI on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 HVS, pixel valves, HDMI)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of the live device
  tree, `dmesg`, `/sys/kernel/debug/dri/axi:gpu`,
  `/sys/class/drm`, `clk_summary`, `/proc/asound` and `/proc/iomem`.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. HVS, pixel-valve, MOP,
  HDMI, clock, DDC and interrupt values only.
- Linux mainline `drivers/gpu/drm/vc4/` — `vc4_regs.h`, `vc4_hvs.c`,
  `vc4_hdmi.c`, `vc4_hdmi_regs.h`, `vc4_crtc.c`, `vc4_txp.c` (GPL-2.0):
  HVS, pixel-valve, HDMI, MOP and DDC behaviour. Facts only, marked
  `[GPL]`.
- No public BCM2712 display datasheet exists. Register-level programming is
  not recorded here. Source hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `bcm2712-v3d-gpu.md`,
`bcm2712-clocks-power.md`, `rp1-pcie.md`.

## Hardware overview

Display is the `vc4-drm` stack: a HVS compositor, two pixel valves, two HDMI
transmitters, and the MOP/MOPLET writeback blocks. The VideoCore VII GPU is
separate and does not scan out. The board has two micro-HDMI outputs; at
capture one was connected to the PocketTerm35 kit's 640×480 panel and the
other was disconnected.

| Block | CPU window | Size | Compatible | Driver |
|---|---|---|---|---|
| HVS | `0x107c580000` | `0x1a000` | `brcm,bcm2712-hvs` | `vc4_hvs` |
| Pixel valve 0 | `0x107c410000` | `0x100` | `brcm,bcm2712-pixelvalve0` | `vc4_crtc` |
| Pixel valve 1 | `0x107c411000` | `0x100` | `brcm,bcm2712-pixelvalve1` | `vc4_crtc` |
| MOP | `0x107c500000` | `0x28` | `brcm,bcm2712-mop` | `vc4_txp` |
| MOPLET | `0x107c501000` | `0x20` | `brcm,bcm2712-moplet` | `vc4_txp` |
| HDMI0 | `0x107c701400` | multiple | `brcm,bcm2712-hdmi0` | `vc4_hdmi` |
| HDMI1 | `0x107c706400` | multiple | `brcm,bcm2712-hdmi1` | `vc4_hdmi` |
| DVP clock/reset | `0x107c700000` | `0x10` | `brcm,brcm2711-dvp` | `brcm2711-dvp` |

The BCM2712 block windows, clock names and IRQ routing above come from the
Linux device tree and are `[GPL]` facts. Connector status, modes and EDID
are observed.

### HDMI windows

Each HDMI node has nine named windows:

| Name | HDMI0 | HDMI1 | Size |
|---|---|---|---|
| `hdmi` | `0x107c701400` | `0x107c706400` | `0x300` |
| `dvp` | `0x107c701000` | `0x107c706000` | `0x200` |
| `phy` | `0x107c701d00` | `0x107c706d00` | `0x300` |
| `rm` | `0x107c702000` | `0x107c707000` | `0x80` |
| `packet` | `0x107c703800` | `0x107c708800` | `0x200` |
| `metadata` | `0x107c704000` | `0x107c709000` | `0x800` |
| `csc` | `0x107c700100` | `0x107c700180` | `0x80` |
| `cec` | `0x107d510800` | `0x107d511000` | `0x100` |
| `hd` | `0x107c720000` | `0x107c720000` | `0x100` |

## Clocks

| Clock | Rate | Consumer |
|---|---|---|
| `fw-clk-disp` | 648 MHz | HVS `disp` |
| `fw-clk-core` | 500 MHz | HVS `core` |
| `fw-clk-pixel-bvb` | 324 MHz | HDMI `bvb` |
| `fw-clk-m2mc` | 120 MHz | HDMI `hdmi` |
| `hdmi0-108MHz` | 108 MHz | HDMI0 audio |
| `hdmi1-108MHz` | 108 MHz | HDMI1 audio (disabled at capture) |
| `27MHz-clock` | 27 MHz | HDMI CEC |
| `clk_dpi` | 200 MHz | DPI output (unused) |

The two HDMI transmitters take `hdmi`, `bvb`, `audio` and `cec` clocks. HDMI1
audio was disabled at capture because that connector was disconnected.

## Interrupts and DDC

- HVS interrupts arrive through the L2 controller at `0x107c502000`, lines
  2, 9 and 16 (`ch0-eof`, `ch1-eof`, `ch2-eof`).
- MOP and MOPLET use the same L2 controller, lines 1 and 0.
- Pixel valve 0 is GIC SPI 101; pixel valve 1 is GIC SPI 110.
- HDMI0 and HDMI1 interrupts arrive through the L2 controller at
  `0x107d510600`: lines 1, 2, 3, 7, 8 for HDMI0 and lines 11–15 for HDMI1.
  The names are `cec-tx`, `cec-rx`, `cec-low`, `hpd-connected`,
  `hpd-removed`.
- HDMI0 DDC is I2C bus 13 (`0x107d508200`); HDMI1 DDC is I2C bus 14
  (`0x107d508280`).

## IOMMU

HVS uses IOMMU `0x1000005200`, the same IOMMU as V3D. At capture the two
devices were in the same IOMMU group. HVS scanout buffers are mapped through
that IOMMU.

## Observed state

At capture:

| Connector | Status | Enabled | Modes |
|---|---|---|---|
| `HDMI-A-1` | connected | enabled | 640×480, 800×600, 640×480 |
| `HDMI-A-2` | disconnected | disabled | none |
| `Writeback-1` | unknown | disabled | none |
| `Writeback-2` | unknown | disabled | none |

The connected panel identifies as YDK model 4230, product name `WS-35-640`,
640×480 at 75 Hz, with a preferred DTD of 640×480 at 31.5 MHz pixel clock.
The framebuffer at capture was `RG16` little-endian, 640×480, pitch 1280,
and the fbcon client was using it. HDMI0 audio exposed 2-channel LPCM at
32, 44.1 and 48 kHz, 16/20/24-bit.

## Register map

The display stack has four register groups: HVS, pixel valve, HDMI and
MOP/MOPLET. The offsets below are `[GPL]` facts from the Linux `vc4`
driver.

### HVS

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `DISPCTRL` | HVS enable and channel configuration |
| `0x04` | `DISPSTAT` | HVS status |
| `0x08` | `DISPID` | HVS identification |
| `0x0c` | `DISPECTRL` | End-of-line and frame control |
| `0x10` | `DISPPROF` | Profile |
| `0x14` | `DISPDITHER` | Dither |
| `0x18` | `DISPEOLN` | End-of-line |
| `0x20`/`0x24`/`0x28` | `DISPLIST0`/`1`/`2` | Display-list base per channel |
| `0x2c` | `DISPLSTAT` | Display-list status |
| `0x30`/`0x34`/`0x38` | `DISPLACT0`/`1`/`2` | Display-list active |
| `0x40` | `DISPCTRL0` | Channel 0 control |
| `0x44` | `DISPBKGND0` | Channel 0 background |
| `0x48` | `DISPSTAT0` | Channel 0 status |
| `0x4c` | `DISPBASE0` | Channel 0 base |
| `0x50`–`0x6c` | Channels 1 and 2 | Same layout, +0x10 per channel |
| `0x70` | `DISPALPHA2` | Channel 2 alpha |
| `0x78` | `GAMADDR` | Gamma address |
| `0x80`–`0x8c` | `OLEDOFFS`/`OLEDCOEF0`–`2` | OLED coefficients |
| `0xc0`/`0xc9`/`0xd0` | `DISPSLAVE0`–`2` | Slave channels |
| `0xe0` | `GAMDATA` | Gamma data |
| `0x2000` | `DLIST_START` | Display-list memory start |
| `0x4000` | `DLIST_SIZE` | Display-list memory size |

A display list is a sequence of 32-bit words. The plane control word uses
`VALID` bit 30, `END` bit 31, size 29:24, tiling 21:20, alpha 19, key
18:17, H/V flip 16/15, order 14:13, RGBA expand 12:11, SCL1 10:8, SCL0
7:5, unity 4 and pixel format 3:0. The following words are `POS0` (fixed
alpha 31:24, start Y 23:12, start X 11:0), `POS1` (scale height 27:16,
width 11:0), `POS2` (alpha mode 31:30, premult 29, mix 28, height 27:16,
width 11:0), and `PITCH0` (tile fields and line direction).

### Pixel valve

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `PV_CONTROL` | Format 23:21, FIFO level 20:15, clear-at-start 14, trigger underflow 13, wait HSTART 12, pixel repeat 5:4, clock select 3:2, FIFO clear 1, enable 0 |
| `0x04` | `PV_V_CONTROL` | Interlace 4, DSI 3, command 2, continuous 1, video enable 0 |
| `0x0c` | `PV_HORZA` | HBP 31:16, HSYNC 15:0 |
| `0x10` | `PV_HORZB` | HFP 31:16, HACTIVE 15:0 |
| `0x14` | `PV_VERTA` | VBP 31:16, VSYNC 15:0 |
| `0x18` | `PV_VERTB` | VFP 31:16, VACTIVE 15:0 |
| `0x24`/`0x28` | `PV_INTEN`/`PV_INTSTAT` | Interrupts |
| `0x2c` | `PV_STAT` | Status |
| `0x30` | `PV_HACT_ACT` | Active horizontal timing |
| `0x34` | `PV_MUX_CFG` | Pixel mux |
| `0x94` | `PV_PIPE_INIT_CTRL` | Pipeline init |

Clock select in `PV_CONTROL`: 0 = DSI, 1 = DPI/SMI/HDMI, 2 = VEC.

### HDMI

| Offset | Register | Purpose |
|---|---|---|
| `0x0000` | `CORE_REV` | Core revision |
| `0x0004` | `SW_RESET_CONTROL` | Core reset |
| `0x0008`/`0x000c` | `HOTPLUG_INT`/`HOTPLUG` | HPD status and interrupt |
| `0x005c` | `FIFO_CTL` | Audio/video FIFO |
| `0x0090`–`0x009c` | `MAI_CHANNEL_MAP`/`MAI_CONFIG`/`MAI_FORMAT`/`AUDIO_PACKET_CONFIG` | Audio |
| `0x00a0`/`0x00a4` | `RAM_PACKET_CONFIG`/`STATUS` | Info frames |
| `0x00a8` | `CRP_CFG` | Color depth |
| `0x00ac`/`0x00b0` | `CTS_0`/`CTS_1` | Audio CTS |
| `0x00c0` | `SCHEDULER_CONTROL` | Video scheduler |
| `0x00c4`/`0x00c8` | `HORZA`/`HORZB` | Horizontal timing |
| `0x00cc`/`0x00d0` | `VERTA0`/`VERTB0` | Vertical timing |
| `0x00d4`/`0x00d8` | `VERTA1`/`VERTB1` | Even-field timing |
| `0x00e4` | `MISC_CONTROL` | Misc |
| `0x00e8`–`0x0118` | `CEC_*` | CEC |
| `0x02c0`/`0x02c4` | `TX_PHY_RESET_CTL`/`TX_PHY_CTL_0` | PHY reset and control |
| `0x0340`–`0x0354` | `CEC_CPU_*` | CEC CPU |
| `0x0400` | `RAM_PACKET_START` | Info-frame start |

VC5 PHY window: reset `0x0000`, powerdown `0x0004`, control `0x0008`–
`0x0014`, PLL control `0x001c`/`0x0020`, clock divider `0x0028`, PLL
config `0x0034`, TMDS word select `0x0044`, channel swap `0x004c`, PLL
calibration `0x0050`–`0x005c`.

VC5 CEC window: control `0x0010`–`0x0020`, TX data `0x0028`–`0x0034`,
RX data `0x0038`–`0x0044`. VC5 CSC window: control `0x0000`,
coefficients from `0x0004`. VC5 DVP window: clock stop `0x00bc`, VEC
config `0x00ec`/`0x00f0`. VC5 RM window: control `0x0000`, offset
`0x0018`, format `0x001c`.

### MOP and MOPLET

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `DST_PTR` | Destination address |
| `0x04` | `DST_PITCH` | Destination pitch |
| `0x08` | `DIM` | Width 15:0 and height 31:16 |
| `0x0c` | `DST_CTRL` | Format 11:8, alpha, dither, abort, busy 1, go 0 |
| `0x10` | `PROGRESS` | Capture progress |
| `0x1c` | `DST_PTR_HIGH_MOPLET` | High address bits for MOPLET |
| `0x24` | `DST_PTR_HIGH_MOP` | High address bits for MOP |

Set `DST_PTR`, `DST_PITCH`, `DIM` and `DST_CTRL.GO`; poll `PROGRESS` and
the busy bit. Formats include RGB565, RGB888, ARGB8888 and RGBA8888.

## Initialisation sequence

The sequence below follows the Linux `vc4` driver and the HVS/HDMI register
facts above.

1. **Power and clocks.** Enable the HVS and HDMI power domains and gates,
   the DVP clock/reset block, the display core clock and the pixel/BVB
   clocks. Disable the firmware KMS setup so the OS owns mode setting.
2. **Read the display.** For each connected connector, read EDID over the
   DDC I2C bus and wait for HPD. Choose a mode and compute the pixel clock.
3. **Build the HVS display list.** For each plane, write the control word,
   `POS0` (start), `POS1` (scale size), `POS2` (output size and alpha) and
   `PITCH0`, followed by the plane base pointers. Terminate with `END`.
   Program `DISPLISTn` and `DISPBASE0`; set `DISPEOLN`/`DISPCTRL`.
4. **Program the pixel valve.** Set `PV_CONTROL` for the pixel format, FIFO
   level and clock select (HDMI = 1), then `PV_V_CONTROL` for progressive
   video. Program `PV_HORZA/B` and `PV_VERTA/B` from the mode timing, set
   `PV_MUX_CFG` and `PV_PIPE_INIT_CTRL`, and enable the valve.
5. **Program HDMI.** Reset the core, power up the PHY, configure the PLL
   and TMDS clock divider for the pixel clock, set the color depth and
   video timing, enable the scheduler and scrambler, and load the info
   frames. Configure the DDC/HPD path and CEC if used.
6. **Audio.** Configure the MAI channel map, audio packet config, CTS and
   the RAM packet for the ELD/audio infoframe; enable the audio clock.
7. **Writeback.** For MOP or MOPLET, set `DST_PTR`, `DST_PITCH`, `DIM` and
   `DST_CTRL.GO`, then poll `PROGRESS`/busy.
8. **Hand over the framebuffer.** Stop using the firmware framebuffer and
   let the DRM framebuffer own scanout; preserve the reserved
   `0x3fb00000`/`vc_mem` regions until the display is up.

Observed order: `vc4-drm` binds HVS, HDMI0/1, MOP/MOPLET and the pixel
valves; card1 exposes `HDMI-A-1`/`HDMI-A-2` and two writeback connectors;
the connected panel produced a 640×480 fbdev framebuffer.

## Runtime operations

**HVS composition.** Build a display list for the active planes, write its
address to `DISPLISTn`, and update `DISPBASE0`. Wait for `DISPLSTAT`/`LACT`
before freeing the old list. The plane control word selects format, tiling,
flip, alpha, scaling and pixel order; `POS0`/`POS1`/`POS2` place and scale
the plane; `PITCH0` and the pointer words provide the buffer geometry.

**Pixel valve.** The valve converts the HVS pixel stream to the HDMI timing.
Program the format, clock select (HDMI = 1), FIFO level, horizontal and
vertical timing, and enable the valve only after the HVS list is stable.

**HDMI.** Read EDID over DDC after HPD. Program the PHY power, PLL and TMDS
clock divider for the pixel clock, then the color depth, video timing,
scheduler and scrambler. CEC uses its own control/data registers. Audio
uses the MAI channel map, audio packet config, CTS and RAM packet.

**Writeback.** Set `DST_PTR`, `DST_PITCH`, `DIM` and `DST_CTRL.GO`, then
poll `PROGRESS` and the busy bit. MOP and MOPLET have separate high-address
registers.

**Underrun.** HVS underrun and FIFO state are exposed through `hvs_underrun`
and related debugfs files. A steady underrun means the scanout buffer is
not mapped or the HVS/display clock is too low.

**Framebuffer handover.** While the firmware framebuffer is still active,
do not overwrite `0x3fb00000` or `vc_mem`. Take over scanout only after the
HVS list, pixel valve and HDMI are programmed.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| No connector status | HPD not wired or HDMI block unpowered | Check the HDMI power domain, HPD line and DDC |
| EDID read fails | DDC bus not muxed, display absent, or NAK | Check the I2C bus, DDC pins and address |
| Mode set fails | Pixel clock or HVS configuration invalid | Re-check the mode, pixel clock and pixel-valve routing |
| HVS underrun | Scanout starved by memory or clock | Increase the HVS clock or fix the buffer mapping |
| HVS FIFO overflow | Display list or plane geometry wrong | Check the control word and plane size |
| Pixel-valve FIFO error | Timing or clock mismatch | Re-check `PV_CONTROL` and the pixel clock |
| HDMI PLL unlocked | PHY/PLL configuration wrong for the pixel clock | Recompute the divider and reset the PHY |
| No HDMI audio | Audio clock disabled, CTS wrong, or ELD absent | Enable the audio clock and re-read ELD |
| CEC no response | CEC not enabled or address wrong | Check the CEC registers and the HDMI connection |
| Writeback capture empty | MOP/MOPLET not routed or no active CRTC | Check `DST_CTRL.GO` and the connector routing |
| Hotplug lost | HPD interrupt not cleared | Clear `HOTPLUG_INT` and re-read EDID |

## Quirks and unknowns

- `quirk (observed)` — HVS shares IOMMU `0x1000005200` with V3D.
- `quirk (observed)` — only one HDMI output was connected; HDMI1 audio was
  therefore disabled.
- `quirk (observed)` — the two HDMI nodes share the `hd` window at
  `0x107c720000` and have separate `csc` and `cec` windows.
- `bench` — which physical micro-HDMI socket is HDMI0 and which is HDMI1.
- `bench` — whether both HDMI outputs can run simultaneously at full
  resolution, and what the shared `hd` window requires.
- `bench` — whether MOP/MOPLET can capture while both HDMI outputs are
  active, and the achievable memory bandwidth.

## Test plan

- Both connectors must report their status and EDID independently.
- A mode set on HDMI0 must produce a stable picture at 640×480 and at a
  larger mode if the display supports it.
- Compose two planes with alpha, scaling and a flip; confirm the HVS
  control/POS/PITCH words and the final image.
- Exercise RGB565, RGB888, ARGB8888 and RGBA8888 formats.
- HDMI audio must enumerate as an ASoC card and play 2-channel LPCM.
- Send a CEC message and confirm the CEC registers and response path.
- The writeback connector must capture a frame from an active CRTC with a
  known format and pitch.
- HVS underrun counters must stay at zero under a static image and a
  scrolling workload.
- Hotplug and unplug each connector and confirm EDID re-read and mode
  recovery.
- Suspend and resume with an active display and confirm the HVS/HDMI state
  is restored.

Failure modes: a connector that never reports HPD (DDC/HPD wiring), a mode
that sets but shows a blank screen (pixel-valve clock select or HDMI PLL),
a picture that tears or underruns (HVS list or memory mapping), and a
writeback that stays busy (GO not set or destination invalid).

The minimum regression check is a connected HDMI output with a valid EDID,
a stable framebuffer, and one HVS underrun-free modeset.

## Open questions

- Which micro-HDMI socket maps to HDMI0 and which to HDMI1 is a board-wiring
  check.
- There is no public BCM2712 display datasheet. The Linux `vc4` driver
  (GPL facts) is the de facto HVS, pixel-valve and HDMI reference.
- The HVS FIFO and underrun thresholds are a bench measurement under load.
- Whether both HDMI outputs and both writeback blocks can run at once, and
  the memory bandwidth they need, is a bench check.
