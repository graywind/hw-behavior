# RK3399 eDP TX and panel on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399), BOE NV140FHM-N49 panel
Sources consulted:
- NetBSD current: `sys/arch/arm/rockchip/rk_anxdp.c`,
  `sys/dev/ic/anx_dp.c`, `anx_dp.h` (BSD-2-Clause). The RK3399 eDP glue,
  register map, AUX transactions and link training.
- OpenBSD current: `sys/dev/fdt/rkanxdp.c`, `sys/dev/ic/anxdp.c`,
  `anxdp.h` (ISC). Independent confirmation of the eDP and Type-C DP blocks.
- Linux mainline: `drivers/gpu/drm/rockchip/analogix_dp-rockchip.c`,
  `drivers/gpu/drm/bridge/analogix/analogix_dp_core.c`,
  `drivers/gpu/drm/panel/panel-edp.c`, and the RK3399/Pinebook Pro device
  trees (GPL-2.0). Reference only; facts that rest on this code are marked
  **[GPL]**.
- RK3399 TRM V1.3 Part 2: Chapter 6, eDP TX Controller. The controller's
  feature list (eDP 1.3 / DisplayPort 1.2a), block diagram and full register
  map.
- BOE NV140FHM-N49 Preliminary Product Specification, Rev P0, 2016-08-04
  (Pine64 mirror): eDP 1.2, 2 lanes at 2.7 Gbps, on-board EDID, panel timing
  and the power-sequence timing.
- Pinebook Pro mainboard schematic v2.1a (2022-04-19, Pine64): the panel
  connector nets, enable/PWM/rails and the eDP lane count.
- Observation: Pinebook Pro Debian 6.12, 2026-11-26: the panel runs at
  1920x1080, 60 Hz, 148.5 MHz; the eDP node has `force-hpd`.

Related: `vop-rk3399.md`, `cru-clocks.md`, `graphics-driver.md`.

## Hardware overview

The RK3399 contains an Analogix eDP transmitter for the internal panel. It is
**not** the USB-C DisplayPort path: the USB-C DP uses the separate CDN DP
block at `0xfec00000` with the Type-C PHY. The internal panel is wired to the
eDP TX.

| Property | Value |
|---|---|
| Controller | `0xff970000`, 32 KiB, IRQ 10 |
| Clocks | `PCLK_EDP`, `PCLK_EDP_CTRL`, `PCLK_VIO_GRF` |
| Reset | `SRST_P_EDP_CTRL` |
| Power domain | `RK3399_PD_EDP` |
| GRF | `0xff770000`; input select `SOC_CON20` bit 5 |
| Output | internal eDP; the panel uses 2 lanes at 2.7 Gbps |
| Panel | BOE NV140FHM-N49, 1920x1080, 6 bits per component, 148.5 MHz |
| Panel EDID | the datasheet lists an on-board EDID chip; Debian exposes no EDID for the connector |
| Panel enable | `LCD_EN` on the connector, GPIO1 A0, active high |
| Panel supply | `VCC3V3_S0` (`vcc3v3_panel`), GPIO1 C6, 3.3 V |
| Backlight | `LCD_BL_PWM` on the connector, PWM0 at `0xff420000`, period 125 µs (8 kHz); panel allows 200 Hz-10 kHz |
| Backlight power | `VCC_12V` |
| HPD | `EDP_HOTPLUG` on GPIO4 C7 (line 151), claimed by the eDP controller; the device tree sets `force-hpd` |

Debian's reference drives the eDP from VOPL with `SOC_CON20` bit 5 set. The
TRM defines bit 5 as `edp_lcdc_sel`: 1 = VOPL, 0 = VOPB, which matches the
observation. The NetBSD driver's comment reverses this; ignore it.
The panel timing and the eDP link are independent: the VOP produces the pixel
stream at 148.5 MHz, and the eDP TX serialises it at the link rate negotiated
with the panel. The datasheet fixes that link at 2 lanes and 2.7 Gbps; the
controller is eDP 1.3 / DisplayPort 1.2a capable.

The schematic's panel connector confirms the same wiring: two eDP lanes
(`EDP_TX0P/N`, `EDP_TX1P/N`), AUX (`EDP_AUXP/N`), `LCD_EN`, `LCD_BL_PWM`,
`VCC3V3_S0` and `VCC_12V`. The SoC's `EDP_HOTPLUG` is on GPIO4 C7 (line 151)
and is claimed by the eDP controller (pinctrl group `edp-hpd`); the device
tree still sets `force-hpd`, so the driver treats the panel as always
connected.

The panel timing from the datasheet:

| Parameter | Min | Typ | Max | Unit |
|---|---|---|---|---|
| Pixel clock | 100 | 148.5 | 160 | MHz |
| Horizontal total | 2080 | 2200 | 2400 | clocks |
| Horizontal active | - | 1920 | - | clocks |
| Vertical total | 1112 | 1125 | 1238 | lines |
| Vertical active | - | 1080 | - | lines |
| Frame rate | - | 60 | - | Hz |

The datasheet gives only the totals; the front-porch/sync/back-porch split is
in `vop-rk3399.md`.

## Register map

Offsets from `0xff970000`. These are the registers the bring-up needs; the
full block is larger.

### Identity, reset and function enables

| Offset | Name | Purpose |
|---|---|---|
| `0x010` | `DP_TX_VERSION` | IP version |
| `0x014` | `SW_RESET` | bit 0 resets the DP TX |
| `0x018` | `FUNC_EN_1` | function enables: master/slave video, Rockchip video capture/FIFO, audio, HDCP, CRC, software |
| `0x01c` | `FUNC_EN_2` | SSC, AUX, SERDES FIFO, LS clock domain |
| `0x020` | `VIDEO_CTL_1` | bit 7 video enable, bit 6 mute |
| `0x044` | `VIDEO_CTL_10` | interlace and sync polarity configuration |
| `0x12c` | `PD` | power-down bits: bandgap, PLL, PHY, AUX, channels |
| `0x720` | `PHY_PD` | PHY power-down (non-Rockchip path) |
| `0x724` | `PHY_TEST` | bit 5 macro reset |
| `0x800` | `SOC_GENERAL_CTL` | audio mode, video slave mode |

### Clock and analog

| Offset | Name | Purpose |
|---|---|---|
| `0x0fc` | `PLL_REG_1` | bit 0 selects the 24 MHz reference |
| `0x370` | `ANALOG_CTL_1` | TX terminal 50 ohm |
| `0x374` | `ANALOG_CTL_2` | 24 MHz select, TX DVDD 1.0625 V |
| `0x378` | `ANALOG_CTL_3` | drive DVDD, VCO setting |
| `0x37c` | `PLL_FILTER_CTL_1` | ring-oscillator power-down, AUX termination, TX current |
| `0x380` | `TX_AMP_TUNING_CTL` | TX amplitude |
| `0x390` | `AUX_HW_RETRY_CTL` | AUX retry interval and count |
| `0x3c4` | `COMMON_INT_STA_1` | PLL lock change |
| `0x3c8`-`0x3d0` | `COMMON_INT_STA_2..4` | common interrupt status |
| `0x3dc` | `DP_INT_STA` | HPD, hardware-training finish, reply received, AUX error |
| `0x6c0` | `DEBUG_CTL` | bit 4 PLL lock |
| `0x71c` | `PLL_CTL` | PLL control |
| `0x9e4`-`0xa00` | `PLL_REG_2..5` | Rockchip PLL calibration values |

### HPD and system

| Offset | Name | Purpose |
|---|---|---|
| `0x600` | `SYS_CTL_1` | detect status, force detect, detect control |
| `0x604` | `SYS_CTL_2` |  |
| `0x608` | `SYS_CTL_3` | HPD status, force HPD, HPD control, stream valid |
| `0x60c` | `SYS_CTL_4` |  |
| `0x640` | `PKT_SEND_CTL` |  |
| `0x648` | `HDCP_CTL` |  |

### Link training

| Offset | Name | Purpose |
|---|---|---|
| `0x680` | `LINK_BW_SET` | link bandwidth code |
| `0x684` | `LANE_COUNT_SET` | lane count, enhanced framing |
| `0x688` | `TRAINING_PTN_SET` | scrambling disable, training pattern 1/2 |
| `0x68c + 4n` | `LN_LINK_TRAINING_CTL(n)` | per-lane pre-emphasis (4:3), drive current (1:0) |
| `0x6e0` | `LINK_DEBUG_CTL` |  |

### AUX

| Offset | Name | Purpose |
|---|---|---|
| `0x780` | `AUX_CH_STA` | AUX busy (bit 4), status (3:0) |
| `0x784` | `AUX_ERR_NUM` | error count |
| `0x788` | `AUX_CH_DEFER_CTL` | defer enable and count |
| `0x78c` | `AUX_RX_COMM` | received command, defer flags |
| `0x790` | `BUFFER_DATA_CTL` | buffer clear, data count |
| `0x794` | `AUX_CH_CTL_1` | length (7:4), command (3:0): MOT, read, native/I2C |
| `0x798`-`0x7a0` | `AUX_ADDR_7_0`, `_15_8`, `_19_16` | 20-bit address |
| `0x7a4` | `AUX_CH_CTL_2` | bit 0 AUX enable, bit 1 address-only |
| `0x7c0 + 4n` | `BUF_DATA(n)` | AUX data buffer |

## AUX transactions

All DPCD reads and writes go through the native AUX channel. The procedure:

1. Clear the AUX buffer.
2. Write `AUX_CH_CTL_1` with the length and command: native or I2C, read or
   write, MOT if the transaction is part of an I2C sequence.
3. Write the 20-bit address in the three address registers.
4. For a write, copy the payload into the data buffer.
5. Write `AUX_CH_CTL_2` with AUX enable, and with address-only when the
   transfer length is zero.
6. Poll `AUX_CH_CTL_2` until the enable bit clears. The reference allows
   20 000 iterations at 25 µs (500 ms).
7. Poll `DP_INT_STA` for the reply-received bit. The reference allows 2 000
   iterations at 10 µs (20 ms).
8. Clear reply-received.
9. If the AUX-error bit is set, or `AUX_CH_STA` reports a non-zero status,
   the transaction failed. Re-initialise AUX before retrying.
10. For a read, copy the data out of the buffer.
11. Check `AUX_RX_COMM`: a defer reply means the panel was busy; retry after
    the defer interval.

A timeout or defer is normal during panel power-up. A persistent error means
the AUX PHY is powered down, the panel is not powered, or the lane wiring is
wrong.

## Link training

The panel's DPCD describes the link:

1. Read `DP_DPCD_REV`, the link-rate byte and the lane-count byte. The link
   rate is one of 1.62, 2.7, 5.4 or 8.1 Gbps; the lane count is 1, 2 or 4.
   Enhanced framing is a capability bit.
2. If the revision is 0x11 or later, set `DP_SET_POWER` to D0 and wait about
   2 ms.
3. Read the receiver capabilities.
4. Write the same link rate and lane count to the controller's
   `LINK_BW_SET`/`LANE_COUNT_SET` and to the panel's DPCD.
5. Set every lane's drive current and pre-emphasis to level 0.
6. Wait for the controller PLL lock (poll `DEBUG_CTL` bit 4; about 2 ms).
7. **Clock recovery**: put the controller and the panel in training pattern 1
   with scrambling disabled; read the link status; if the clock recovery check
   fails, update each lane's voltage swing and pre-emphasis from the panel's
   adjustment requests and retry. The reference allows 10 tries.
8. **Channel equalisation**: switch both sides to training pattern 2; read the
   link status; if the equalisation check fails, update the lane settings and
   retry, again up to 10 times.
9. Disable training (pattern 0), leave scrambling enabled for normal video.

A link training failure is almost always a signal-integrity problem: the
panel is not powered, the lane count/rate is wrong, the AUX path is broken, or
the VOP pixel clock does not match the panel timing.

## Video and panel

After the link trains:

1. Select the VOP input in GRF `SOC_CON20` bit 5 (1 = VOPL, 0 = VOPB).
2. Configure `VIDEO_CTL_10` for progressive/ interlaced and the sync polarity
   from the mode.
3. Set `SOC_GENERAL_CTL` for the video slave mode (and audio if used).
4. Enable the Rockchip video capture/FIFO functions in `FUNC_EN_1`.
5. Set `VIDEO_CTL_1` bit 7 (video enable) and clear the mute bit.
6. Power the panel: enable `vcc3v3_panel` (GPIO1 C6), then drive the panel
   enable (GPIO1 A0) high. The datasheet's power sequence uses T1 0.5-10 ms
   from VDD to the first signal, T2/T3 0-200 ms, T7 0-50 ms, T10 0-500 ms,
   T11 3-10 ms, T12 at least 150 ms, with T3+T4+T5+T6+T8 longer than 200 ms.
   The Linux panel driver's 50 ms enable and 160 ms unprepare delays sit
   inside these bounds; the HPD-reliable delay is 210 ms.
7. Turn on the backlight: program PWM0 and enable it. The panel has separate
   `BL_EN`, `BL_PWM` and `BL_PWR` pins; the Pinebook Pro device tree drives
   the PWM and the 12 V supply, and does not list a BL_EN GPIO, so that pin
   is tied or driven by the panel's own logic. The panel shows a black image
   until the backlight is on.

The panel's HPD is on GPIO4 C7 but the device tree sets `force-hpd`; Debian
treats the connector as always connected. Do not require an HPD edge before
enabling the panel.

Debian's reference observations (kernel 6.12.115, 2026-11-26): the eDP
connector is connected/enabled/On at 1920x1080; the active VOP is VOPL with a
148.5 MHz DCLK and a P888 output dithered down to RGB666; `output_bpc` reports
a maximum of 6; the sysfs EDID is empty,
so the mode comes from the panel table, not the datasheet's EDID chip. The
panel enable (GPIO1 A0) is high, the panel supply (GPIO1 C6) is 3.3 V, and the
backlight 12 V rail is on. A forced retrain logs clock-recovery and link
success, **final bandwidth `0x0a` (2.7 Gbps) and final lane count 2**, and
reports that fast link training is supported; the controller's `LINK_BW_SET`
register reads `0x0a`. The backlight PWM is period
125000 ns, duty 125000 ns at full brightness, polarity normal; the sysfs
brightness range is 0-4095.

## Backlight

The backlight is a simple PWM, not an I2C backlight controller:

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `CNTR` | current counter |
| `0x04` | `PERIOD` | period in PWM clock cycles |
| `0x08` | `DUTY` | active time in PWM clock cycles |
| `0x0c` | `CTRL` | enable (0), continuous (1), duty positive (3), inactive positive (4) |

The device tree gives a period of 125 000 ns (8 kHz) and normal polarity.
The datasheet allows 200 Hz to 10 kHz; it notes that a 1% duty cycle is
achievable only below 1 kHz, so at the board's 8 kHz the minimum usable duty
is higher than 1%. Compute the period and duty cycles from the PWM clock rate
(read `PCLK_RKPWM`), enable continuous mode, and set `DUTY_POSITIVE` for
normal polarity. Brightness is the duty/period ratio; a linear mapping is
enough for bring-up, but a perceptual curve is better for the final driver.

The panel's backlight section names `BL_EN`, `BL_PWM` and `BL_PWR`; the
schematic exposes `LCD_EN` (GPIO1 A0), `LCD_BL_PWM` (PWM0/GPIO4 C2),
`VCC3V3_S0` and `VCC_12V` on the panel connector. The `pwm-backlight` node
supplies the PWM and the 12 V rail; `LCD_EN` is the panel-enable line the
device tree drives, and is the likely backlight-enable net. If the panel stays
dark at a non-zero duty, check that line and the `VCC_12V` rail before
suspecting the PWM.

The panel supply `vcc3v3_panel` has a 100 ms enable ramp in the device tree.
Do not enable the backlight before the panel supply and the video stream are
stable; a white flash on an uninitialised panel is a sign of that order being
wrong.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| AUX timeout | panel unpowered, AUX PHY down, or wrong address | panel supply, `PD`/`FUNC_EN_2`, AUX re-init |
| AUX defer forever | panel busy or link not ready | DPCD power state, retry delay |
| PLL never locks | 24 MHz reference off, or analog power sequence wrong | `PLL_REG_1`, `PD` sequence, `DEBUG_CTL` |
| link training clock recovery fails | wrong rate/lane count, or signal integrity | DPCD values, lane settings, panel power |
| link training equalisation fails | pre-emphasis/drive adjustment loop exhausted | lane status, PCB/lane wiring |
| link trains, no image | VOP not selected, video disabled, or VOP timing wrong | GRF input select, `VIDEO_CTL_1`, VOP timing |
| image but no backlight | PWM not enabled or panel supply off | PWM `CTRL`, `vcc3v3_panel` |
| wrong colours/banding | 6 bpc panel without VOP dithering | VOP dither-down enabled, RGB666, P888 |
| panel flickers | link retraining or backlight PWM too low | link status, PWM period |

## Quirks and unknowns

- **quirk (observed):** the HPD pin is wired to GPIO4 C7 and claimed by the
  eDP controller, but the device tree sets `force-hpd`; the connector is
  treated as always connected.
- **quirk (observed):** the panel is 6 bits per component while the VOP uses
  P888 and the eDP link uses its wider framing. The VOP's RGB666 dither-down
  is part of the display path, not an optional polish.
- **quirk (inferred):** the eDP TX PLL uses a 24 MHz reference and is
  independent of the VOP pixel clock. Changing the VOP DCLK does not retrain
  the link.
- **quirk (datasheet):** the panel's link is fixed at 2 lanes and 2.7 Gbps.
  The controller's DPCD read should report the same values; a different
  reading means the AUX path or the DPCD access is wrong.
- **quirk (observed):** Debian logs `rockchip-dp ff970000.dp: no DP phy
  configured` even though the internal panel works. The message comes from the
  generic DP bridge looking for a separate PHY; the internal eDP path does not
  need one. Do not treat it as a failure on this board.
- **quirk (observed):** the panel does carry an EDID, but Debian exposes an
  empty one on the connector. Reading the internal eDP AUX adapter
  (`/dev/i2c-9`, `ff970000.dp`) at address `0x50` returns a valid 128-byte
  EDID: header and checksum valid, version 1.4, vendor BOE (manufacturer ID
  `0x09E5`), product `0x0799`, week 1 of 2018. Its detailed timing is
  1920x1080 at 141.40 MHz with 222-pixel horizontal and 20-line vertical
  blanking (2142x1100 total, i.e. reduced blanking); the same timing appears
  twice, followed by an ASCII name descriptor whose text reads
  `RHRX0<0x80>NV14N4H`. The kernel ignores this and runs 148.5 MHz
  (2200x1125) from the panel/device-tree timing. Do not require EDID for
  bring-up, but do not assume the panel is EDID-less either.
- **quirk (observed):** the AUX adapter exposed to userspace behaves as the
  panel's DDC channel; a DPCD address read comes back as EDID bytes, so DPCD
  cannot be read from userspace on this kernel. Read DPCD through the display
  driver, not `/dev/i2c-*`.
- **unknown:** the precise panel power and backlight delays for this unit; the
  datasheet's bounds are wide and the Linux panel-edp defaults are not
  measurements.
- **unknown:** whether `LCD_EN` is also the panel's `BL_EN`, or whether the
  panel ties `BL_EN` high internally. The connector names only `LCD_EN`.

## Test plan

1. **DPCD read.** Read revision, link rate and lane count over AUX. Success:
   a plausible DPCD revision and a link the panel and controller both support.
2. **PLL and training.** PLL locks; clock recovery and equalisation both pass
   within the retry budget. Log the final lane settings.
3. **Video.** The VOP is configured at 1920x1080, 148.5 MHz; video enable is
   set; the panel displays a stable image.
4. **Panel power.** Measure `vcc3v3_panel`, the panel enable GPIO, and the
   backlight PWM. Success: the supply is 3.3 V, the enable is high, and the
   PWM period is 125 µs.
5. **Colour.** Display a gradient and solid bars. Success: no banding beyond
   the 6 bpc panel's own limits; the dithering is active.
6. **Backlight.** Sweep the duty from 0 to 100%; the panel goes dark to
   bright without flicker.
7. **Regression minimum.** Power the panel, read DPCD, train the link, enable
   video and backlight, and show a known pattern. That covers the AUX path,
   the link, the panel power and the PWM.

## Open questions

1. Does the panel's DPCD report exactly 2 lanes and 2.7 Gbps, as the datasheet
   says? The controller side reports `0x0a` (2.7 Gbps) and two lanes; the
   panel's own DPCD is not reachable from userspace (the AUX i2c adapter
   serves DDC/EDID), so this needs a driver-side read.
2. ~~Does the panel's EDID exist on this board?~~ Closed: yes. A valid EDID 1.4
   is readable over the internal eDP AUX/DDC; Debian simply does not expose it
   on the connector.
3. What are the measured panel power-on and backlight delays? The panel node
   carries no delay properties; only `vcc3v3_panel`'s 100 ms ramp is in the
   device tree, and that is a configured value, not a measurement.
4. ~~Is the backlight PWM polarity inverted?~~ Closed: normal polarity. The
   PWM debugfs shows `ff420000.pwm` period 125 000 ns, duty 125 000 ns at full
   brightness, polarity normal. (`ff420020.pwm` drives `vdd-log` with inverse
   polarity and is unrelated.)
5. Does the panel need the eDP link retrained after a VOP DCLK change, or does
   the TX tolerate the asynchronous pixel clock? Untested.
6. Is `LCD_EN` also the panel's `BL_EN`, or is `BL_EN` tied high inside the
   panel? Still unverified; the connector names only `LCD_EN`.
