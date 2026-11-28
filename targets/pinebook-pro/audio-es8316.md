# Audio: RK3399 I2S1 and ES8316 on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- RK3399 TRM V1.4 Part 1, Chapter 22 (I2S/PCM Controller), Chapter 2 (CRU)
  and the PMU power-domain chapter. The I2S register map, FIFO depths, clock
  dividers and the three controllers' differences.
- ES8316 product brief, Revision 12.0, February 2022 (Everest
  Semiconductor). Package, supplies, clock modes, I2C address, serial audio
  formats and pin functions. The public document is a product brief; it does
  not contain the full register map.
- Pinebook Pro device tree (GPL-2.0): I2S1, ES8316, speaker amplifier, jack
  detect, supplies and pinctrl. Factual values only.
- Pinebook Pro mainboard schematic v2.1a (2022-04-19, Pine64): the codec,
  amplifier, jack, microphone and MCLK nets.
- Linux mainline: `sound/soc/codecs/es8316.c`, `sound/soc/codecs/es8316.h`,
  `sound/soc/rockchip/rockchip_i2s.c` and the RK3399 clock table (GPL-2.0).
  Reference for the codec register values and the I2S clock arithmetic; facts
  that rest on this code are marked **[GPL]**.
- RenkuOS/Haiku source: `headers/private/audio/hmulti_audio.h` and
  `src/add-ons/kernel/drivers/audio/jh7110_i2stx` (MIT). The OS audio driver
  interface and an in-tree I2S transmitter as a template.
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-26 (the
  device tree is enabled and the codec is on I2C1; the display work did not
  exercise audio).

Related: `pmic-rk808.md`, `gpio-rk3399.md`, `cru-clocks.md`, `3d-stack.md`,
`video-decode.md`.

## Hardware overview

The Pinebook Pro's audio path is one I2S controller and one codec:

- **I2S1** in the RK3399 is a stereo I2S/PCM controller at `0xff890000`. It
  has one 32-entry transmit FIFO and one 32-entry receive FIFO, supports
  16-32-bit samples, master or slave mode, I2S/left-justified/right-justified
  and PCM formats, and sample rates up to 192 kHz. It is the controller wired
  to the codec; I2S0 and I2S2 are not used for the internal codec on this
  board. The SoC's SPDIF and HDMI/DP audio paths are separate blocks and are
  not part of the speaker, headphone or microphone path described here.
- **ES8316** is a stereo 24-bit audio codec with a ground-centred headphone
  driver, a stereo ADC with PGA/ALC and microphone bias, two differential
  analogue input pairs, and an I2S/PCM serial port that can be master or
  slave. It is controlled over I2C at address `0x11`. Its internal charge
  pump generates the headphone supply, so the headphone outputs do not need a
  coupling capacitor.
- **Speaker amplifier**: two XA9108 Class-D amplifiers, one per channel,
  take the codec's headphone outputs (`HPOL`/`HPOR`) as their inputs and drive
  the left and right speakers. Their shutdown pins are tied together and
  controlled by `SPK_CTL_H` (GPIO4 D3, active high). They are powered from
  `PA_5V`, the same 5 V rail as the USB ports (`vcc5v0_usb`, enabled by GPIO1
  B5 and marked always-on).

The data flow:

    playback:  memory -> DMA or CPU -> I2S1 TX FIFO -> SCLK/LRCK/SDO0
               -> ES8316 DSDIN -> DAC -> HPOL/HPOR
               -> headphone jack and XA9108 amplifiers -> speakers

    capture:   microphone -> ES8316 LIN/RIN -> ADC -> ASDOUT
               -> I2S1 SDI0 -> RX FIFO -> memory

`MCLK` comes from the SoC, not from the codec: the I2S1 MCLK pin (GPIO4 A0,
function 1) carries `SCLK_I2S_8CH_OUT` through a 33 ohm series resistor to the
codec's MCLK pin. The codec derives its internal clocks from that MCLK and,
in slave mode, from the I2S bit and frame clocks.

The device tree sets `mclk-fs = <256>`, so the codec expects MCLK = 256 x
sample rate: 12.288 MHz at 48 kHz, 11.2896 MHz at 44.1 kHz. The I2S controller
runs as master: it generates SCLK and LRCK, and the codec is the slave. This
last point is inferred from the device tree (no `bitclock-master` or
`frame-master` property, and the RK3399 I2S driver defaults to master); confirm
it by checking the pin directions and the codec's serial-port master bit.

The device tree also sets `rockchip,playback-channels = <8>` and
`rockchip,capture-channels = <8>` on I2S1. The TRM says I2S1 has one transmit
FIFO and one receive FIFO and supports two channels; the 8-channel property is
inconsistent with that and with the stereo codec. Treat the TRM as the
hardware description and the property as a device-tree mistake to verify. The
board's codec link is stereo.

## How this board integrates it

| Resource | Value |
|---|---|
| I2S controller | `0xff890000`, 4 KiB, IRQ 40 (SPI) |
| I2S clocks | `SCLK_I2S1_8CH`, `HCLK_I2S1_8CH` |
| I2S power domain | `PD_SDIOAUDIO`, domain 28, power/status bit 31 |
| I2S DMA | `dmac_bus` at `0xff6d0000`, request lines 2 (TX) and 3 (RX) |
| MCLK | `SCLK_I2S_8CH_OUT`, GPIO4 A0 function 1, through 33 ohm |
| Codec | ES8316, I2C1 address `0x11` |
| Codec supplies | AVDD `vcca3v0_codec` (RK808 LDO5, 3.0 V), CPVDD/DVDD `vcca1v8_codec` (LDO7, 1.8 V), PVDD `vcc_3v0` (LDO8, 3.0 V) |
| Jack detect | GPIO0 B0, active high with pull-up, net `HP_DET_H` |
| Speaker amp enable | GPIO4 D3, active high, net `SPK_CTL_H` |
| Speaker amp supply | `PA_5V` (`vcc5v0_usb`), enabled by GPIO1 B5 |
| I2S pins | GPIO4 A3 SCLK, A4 LRCK_RX, A5 LRCK_TX, A6 SDI0, A7 SDO0, all function 1 |

The I2S pins and MCLK are in the 3.3 V GPIO4 IO domain (`audio-supply =
vcc_3v0` in the device tree). The codec's I2C1 bus runs at 100 kHz.

The codec's own headphone/mic detection pins are only optionally wired: the
schematic routes `HP_DET_H` to the codec's GPIO1/GPIO2 through R233 and R234,
both marked not-populated or 10/15 k options, while the SoC's GPIO0 B0 is the
populated path. The device tree uses the SoC GPIO. Do not depend on the
codec's internal detect unless the board population is checked.

### Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-27:

- ALSA card 0 is `rockchipes8316c`, a `simple-card` for
  `pine64-pinebook_pro_rk3399`, with one playback and one capture PCM.
- The `Headphones Jack` control reads **on**, and the `Speaker Switch` control
  also reads **on**. Both cannot be the intended steady state if the jack is
  really plugged; the observed pair may reflect an empty jack whose detect
  polarity is inverted, or a jack plugged while the speaker path was left
  enabled. Treat the control state as the software's view, not proof of the
  physical plug.
- Mixer values at the sample: headphone volume 3/3, DAC volume 169/169 out of
  192, ADC capture 192, ADC PGA gain 10, mic boost on, ALC off, DAC soft ramp
  off, DAC stereo enhancement 0, headphone mixer LLIN/RLIN off and DAC inputs
  on.

There is no `codec#0` register dump under `/proc/asound`, so the observed
values above come from the ALSA controls, not from the codec registers.

A direct read of the codec over `/dev/i2c-1` at address `0x11` (2026-11-27)
does work, and yields the running register state:

| Registers | Values |
|---|---|
| `0x00`-`0x0f` | `80 63 00 32 11 00 11 00 00 02 50 10 ff 3f 00 00` |
| `0x10`-`0x1f` | `01 fc 28 00 88 33 00 00 88 06 22 03 00 00 8a 89` |

The fields the register map in this document defines decode as expected:
`0x03` = `0x32` (the vendor ADC oversampling value), `0x0c` = `0xff` (the
vendor VMID value), and `0x09` = `0x02` with bit 7 clear, i.e. the codec's
serial port is in **slave** mode. `0x01` = `0x63` has the MCLK and BCLK enable
bits set. The SoC's I2S is therefore the clock master on this board.

Two integration facts are also confirmed from the live system:

- The Wi-Fi SDIO host `mmc@fe310000` is in power domain `0x1c` (28), the same
  `PD_SDIOAUDIO` the audio path uses; the device tree lists it in the SDIO
  node's `power-domains`. Powering the domain down for audio also cuts Wi-Fi.
- The speaker amplifier is a `simple-audio-amplifier` node named
  `speaker-amplifier` with `enable-gpios` on GPIO4 D3 (line 155), active high.
  It is driven low in the idle reference, i.e. amplifier off.

## I2S register map

Offsets from `0xff890000`. These are ordinary 32-bit registers with no hiword
write mask; read-modify-write is safe, unlike the CRU and GRF. The controller
must not be running when the control registers are changed: `I2S_XFER` must
have the corresponding start bit clear.

| Offset | Name | Reset | Purpose |
|---|---|---|---|
| `0x00` | `TXCR` | `0x0000000f` | transmit format, data width, channels |
| `0x04` | `RXCR` | `0x0000000f` | receive format, data width, channels |
| `0x08` | `CKR` | `0x00071f1f` | master/slave, polarity, MCLK/SCLK/LRCK dividers |
| `0x0c` | `TXFIFOLR` | 0 | transmit FIFO levels |
| `0x10` | `DMACR` | `0x001f0000` | DMA enables and watermarks |
| `0x14` | `INTCR` | 0 | interrupt enables and thresholds |
| `0x18` | `INTSR` | 0 | interrupt status |
| `0x1c` | `XFER` | 0 | TX/RX start |
| `0x20` | `CLR` | 0 | TX/RX logic clear, self-clearing |
| `0x24` | `TXDR` | 0 | transmit FIFO data |
| `0x28` | `RXDR` | 0 | receive FIFO data |
| `0x2c` | `RXFIFOLR` | 0 | receive FIFO levels |

### TXCR and RXCR

| Field | Bits | Meaning |
|---|---|---|
| `VDW` | 4:0 | valid data width: 0-14 reserved, 15 = 16 bit, 16 = 17 bit, ... 31 = 32 bit |
| `TFS` | 5 | 0 = I2S format, 1 = PCM format |
| `PBM` | 8:7 | PCM mode delay: 0 none, 1-3 delay 1-3 |
| `IBM` | 10:9 | bus mode: 0 I2S normal, 1 left-justified, 2 right-justified |
| `FBM` | 11 | 0 = MSB first, 1 = LSB first |
| `SJM` | 12 | 0 = right-justified in the 32-bit FIFO word, 1 = left-justified |
| `HWT` | 14 | half-word transform for 16-bit data |
| `TCSR` / `RCSR` | 16:15 | channels: 0 = 2, 1 = 4, 2 = 6, 3 = 8 |
| `RCNT` | 22:17 | right-justified counter, transmit only |

`VDW` is "number of bits minus one". For 16-bit stereo I2S, set `VDW = 15`,
`TFS = 0`, `IBM = 0`, `FBM = 0`, channels = 2. The FIFO holds one 32-bit word
per sample; for 16-bit data, two channels can be packed into one word with
`HWT = 0`, or one channel per word with `HWT = 1`.

### CKR

| Field | Bits | Meaning |
|---|---|---|
| `TSD` | 7:0 | transmit SCLK/LRCK divider minus one; reset 31 = 32 fs |
| `RSD` | 15:8 | receive SCLK/LRCK divider minus one |
| `MDIV` | 23:16 | MCLK/SCLK divider minus one; reset 7 = 8x |
| `TLP` | 24 | transmit LRCK polarity, 0 normal |
| `RLP` | 25 | receive LRCK polarity, 0 normal |
| `CKP` | 26 | SCLK polarity, 0 sample on rising edge |
| `MSS` | 27 | 0 = master (SCLK output), 1 = slave |
| `TRCM` | 29:28 | 0/3 separate TX/RX LRCK, 1 use TX LRCK for both, 2 use RX LRCK for both |

For the board's 48 kHz, 16-bit stereo, MCLK = 12.288 MHz and BCLK = 64 fs =
3.072 MHz:

- `MDIV` = 12.288 / 3.072 - 1 = 3.
- `TSD` = `RSD` = 64 - 1 = 63 (`0x3f`).
- `MSS = 0` (I2S master), `CKP = 0`, both LRCK polarities normal.

At 44.1 kHz the MCLK must be 11.2896 MHz. That is not an integer division of
24 MHz (24 / 11.2896 is not an integer), so the I2S clock parent must use the
fractional divider (`CLKSEL_CON(97)` and the mux at `CLKSEL_CON(29)`) rather
than the integer divider alone **[GPL]**.

### DMACR, INTCR, INTSR, XFER, CLR

`DMACR`: bit 8 transmit DMA enable, bits 4:0 transmit watermark (request when
the TX FIFO level is at or below this value); bit 24 receive DMA enable, bits
20:16 receive watermark (request when the RX FIFO level is at or above this
value plus one). Reset `0x001f0000`.

`INTCR`: bit 0 TX empty interrupt enable, bit 1 TX underrun enable, bit 2 TX
underrun clear (write 1), bits 8:4 TX FIFO threshold; bit 16 RX full enable,
bit 17 RX overrun enable, bit 18 RX overrun clear, bits 24:20 RX FIFO
threshold.

`INTSR`: bit 0 TX empty, bit 1 TX underrun, bit 16 RX full, bit 17 RX overrun.
The clear bits are write-one-to-clear in `INTCR`, not in `INTSR`.

`XFER`: bit 0 start transmit, bit 1 start receive. Clear both before
reprogramming format or clocks.

`CLR`: bit 0 clear transmit logic, bit 1 clear receive logic. Both are
self-clearing. Use this instead of a CRU reset when a stream must be
restarted; it resets the FIFO and the serialiser state without touching the
clock tree.

## ES8316

### Supplies and pins

| Supply | Board rail | Voltage |
|---|---|---|
| AVDD | `vcca3v0_codec` (LDO5) | 3.0 V |
| CPVDD | `vcca1v8_codec` (LDO7) | 1.8 V |
| DVDD | `vcca1v8_codec` (LDO7) | 1.8 V |
| PVDD | `vcc_3v0` (LDO8) | 3.0 V |

The codec has no reset pin on this board; reset is a register write over I2C.
The I2C address is selected by the CE pin: the 7-bit address is `001000x`,
where `x` is the CE strapping. The board uses `0x11`, so CE selects the upper
address.

The analogue inputs are `MIC1P/N` and `MIC2P/N`; the schematic exposes
`MIC_IN1P/N` and `MIC_IN2P/N` with 100 nF coupling, a microphone bias rail
(`VCC_MICBIAS`), and a cut/jumper for the microphone. The device tree routes
`MIC1` to the "Mic Jack" widget. The codec's ADC is stereo, but the board's
microphone population and which pair is the built-in microphone versus the
headset microphone are not stated in the sources consulted; see the open
questions.

### Register map

The full register map is not in the public product brief. The names and
fields below come from the Linux codec driver **[GPL]**; the values were
confirmed by that driver's initialisation sequence, not by a datasheet.

| Offset | Name | Purpose |
|---|---|---|
| `0x00` | reset | write `0x3f` to reset, then `0x80` to enable the current state machine |
| `0x01` | clock switch | bit 6 MCLK on, bit 5 BCLK on, bit 7 MCLK divide-by-2, bit 3 ADC clock |
| `0x02` | clock select | MCLK source and clock mode |
| `0x03` | ADC oversampling | vendor value `0x32` improves volume/quality on some platforms |
| `0x04`/`0x05` | ADC LRCK divider | 12-bit divider, high nibble and low byte |
| `0x06`/`0x07` | DAC LRCK divider | 12-bit divider, high nibble and low byte |
| `0x08` | charge-pump divider | |
| `0x09` | serial port 1 | bit 7 master, bit 5 BCLK invert, bits 4:0 BCLK divider |
| `0x0a` | ADC serial data | bits 1:0 format (0 I2S), bits 4:2 word length, bit 5 ADC LRCK polarity |
| `0x0b` | DAC serial data | same fields for the DAC |
| `0x0c` | VMID select | write `0xff` after reset |
| `0x0d` | power down | bit 0 DAC Vref, 1 ADC Vref, 2 ADC bias, 3 bias, 4 analogue, 5 mic bias |
| `0x13`/`0x14` | headphone mixer | input select and switches for left/right |
| `0x15`/`0x16` | headphone mixer power/volume | |
| `0x17` | headphone output enable | left/right driver enables |
| `0x18` | headphone volume | |
| `0x19`/`0x1a` | charge pump power | |
| `0x1b` | charge pump LDO | |
| `0x1e`-`0x21` | headphone calibration | |
| `0x22` | ADC power/input select | ADC power bit 6, line input PGA select |
| `0x23` | ADC PGA gain | |
| `0x26` | ADC mute | |
| `0x27` | ADC volume | |
| `0x29`-`0x2e` | ADC ALC | ALC enable, min/max/target, hold/decay/attack, noise gate |
| `0x2f` | DAC power | left bit 4, right bit 0 |
| `0x30` | DAC settings 1 | bit 5 mute, bit 4 soft ramp, source select |
| `0x31`/`0x32` | DAC settings | notch filter, double-rate, stereo enhancement |
| `0x33`/`0x34` | DAC volume left/right | |
| `0x4d`/`0x4e` | GPIO select/debounce | GPIO function, bit 1 interrupt enable |
| `0x4f` | GPIO flag | bit 2 headphone not inserted, bit 1 mic-ground not shorted |

The word-length field values are `0x00` = 24 bit, `0x04` = 20 bit,
`0x08` = 18 bit, `0x0c` = 16 bit, `0x10` = 32 bit.

### Initialisation

The codec's power-on sequence is register-driven:

1. Wait for AVDD, CPVDD/DVDD and PVDD to be within spec; the device tree's
   regulators are always-on/boot-on, but a driver should still claim them.
2. Write `0x00 = 0x3f` (reset), wait at least 5 ms.
3. Write `0x00 = 0x80` (enable the current state machine), wait at least
   30 ms.
4. Write `0x0c = 0xff` (VMID). The Linux driver notes that without this
   value the output can be silent **[GPL]**.
5. Write `0x03 = 0x32` (ADC oversampling); the Linux driver notes this is a
   vendor value that improves volume and quality **[GPL]**.
6. Set `0x01` bits 6 and 5 for MCLK and BCLK in slave mode.
7. Set `0x09` for slave mode (`bit 7 = 0`), normal BCLK polarity, and the
   BCLK divider; set `0x0a`/`0x0b` for I2S format and the sample word length.
8. Program the LRCK dividers in `0x04`-`0x07` if the codec needs them for its
   internal filters. In slave mode the serial clocks come from the SoC, but
   the codec still uses the MCLK/LRCK ratio to select its internal
   single-speed or double-speed mode.
9. Power up the DAC (`0x2f`), the analogue blocks (`0x0d` bits 0-4), and the
   headphone charge pump and drivers (`0x17`, `0x19`, `0x1a`, `0x1b`) in the
   order the codec requires. The exact ordering is inside the codec's
   register write sequence; the Linux DAPM graph is the reference **[GPL]**.

The codec autodetects the sample rate from the MCLK/LRCK ratio. The supported
ratios are 256, 384, 400, 500, 512, 768 and 1024, with the option of halving
MCLK internally **[GPL]**. The board uses 256.

## Initialisation sequence

The order for the whole path:

1. **Rails.** Enable LDO5, LDO7 and LDO8 if the firmware has not, and enable
   the `PA_5V` rail (GPIO1 B5) if the amplifier is to be used. The amplifier
   stays disabled (GPIO4 D3 low) until the codec is producing a stable
   stream.
2. **Power domain and clocks.** Enable `PD_SDIOAUDIO` (domain 28, bit 31).
   Enable `HCLK_I2S1_8CH` (gate `CLKGATE_CON(34)` bit 1) and
   `SCLK_I2S1_8CH` (gate `CLKGATE_CON(8)` bit 8). Configure the I2S1 clock
   path: mux and integer divider at `CLKSEL_CON(29)`, fractional divider at
   `CLKSEL_CON(97)`, to the required MCLK rate. Enable `SCLK_I2S_8CH_OUT`
   (mux `CLKSEL_CON(31)`, gate `CLKGATE_CON(8)` bit 12) and select
   `clk_i2s1` as its source. Read the rates back; do not assume U-Boot's
   values.
3. **Pinmux.** Set GPIO4 A0 (MCLK) and A3-A7 (SCLK, LRCK_RX, LRCK_TX, SDI0,
   SDO0) to function 1. Set GPIO0 B0 as a pulled-up input for jack detect.
   Set GPIO4 D3 low as an output for the amplifier enable.
4. **Codec reset.** Perform the I2C reset sequence above and verify that the
   device acknowledges at `0x11`.
5. **Codec format and clocks.** Program the codec for I2S slave mode, the
   sample word length, MCLK/BCLK enables, and the DAC/ADC paths. Leave the
   DAC muted until the I2S clocks are running.
6. **Controller format.** Stop `XFER`, clear `CLR`, program `TXCR`/`RXCR`
   (I2S, 16-bit or 24-bit, two channels), `CKR` (master, MDIV, TSD/RSD,
   polarity), `DMACR` and `INTCR`. Clear any stale interrupt bits.
7. **Start clocks and stream.** Set `XFER` TX (and RX for capture). Fill the
   TX FIFO or start the DMA before enabling the codec's DAC output, so the
   first samples are not silence-then-pop.
8. **Unmute and enable.** Unmute the DAC (`0x30` bit 5 clear), enable the
   headphone drivers, and then enable the speaker amplifier if the jack is
   absent and playback is active. Enabling the amplifier last avoids the
   power-on pop.
9. **Jack state.** Read GPIO0 B0. With a jack inserted, keep the amplifier
   disabled and use the headphone path. Without a jack, enable the amplifier
   for speaker playback.

## Runtime operations

### Playback

- The media server supplies a ring of buffers through the `hmulti_audio`
  buffer list. The driver's playback position advances as the I2S consumes
  samples. Either the PL330 DMA controller or the CPU refills the TX FIFO;
  the FIFO interrupt path is simpler and is described below.
- At 48 kHz stereo with 16-bit samples, the data rate is 96 000 samples/s
  per direction (192 KiB/s). A 32-entry FIFO refilled at the half-full
  watermark needs a few thousand interrupts per second if the CPU writes a
  burst each time. This is acceptable for a first driver; DMA is the
  optimisation.
- On underrun (`INTSR` bit 1), stop the stream, clear the FIFO, and restart
  from a buffer boundary. Do not let the codec keep shifting stale samples;
  the audible result is a repeated buffer or a click.
- Volume is the codec's DAC digital volume (`0x33`/`0x34`) and headphone
  volume (`0x18`). Apply changes with the soft-ramp bit where possible to
  avoid zipper noise.

### Capture

- The codec's ADC path must be powered (`0x0d`, `0x22`), the PGA gain set
  (`0x23`), and the ADC unmuted (`0x26`). The I2S receive path is enabled by
  `XFER` bit 1 and drained through `RXDR` or the RX DMA request.
- On overrun (`INTSR` bit 17), clear the overrun bit in `INTCR`, flush the RX
  FIFO with `CLR`, and restart the capture at a buffer boundary.
- The microphone bias is part of the codec (`0x0d` bit 5) and the board's
  `VCC_MICBIAS` rail. Enable it only while capturing; leaving it on wastes
  power and can add noise.

### Jack detect and speaker switching

- GPIO0 B0 is high when a plug is inserted (active-high detect with a
  pull-up). Debounce in software; the codec's own debounce register is only
  useful if the codec's detect pins are populated.
- On insertion while playing: mute the DAC, disable the speaker amplifier,
  wait for the amplifier's shutdown time, then unmute. On removal: mute,
  enable the amplifier, wait for its startup time, unmute. The exact delays
  are not in the public codec brief; measure them or use the Linux
  simple-audio-card/amplifier defaults as a starting point.
- The codec's headphone driver feeds both the jack and the amplifier inputs.
  The amplifier's shutdown pin is the only thing that isolates the speakers,
  so a stuck-high `SPK_CTL_H` means the speakers play even with headphones
  inserted.

### Sample-rate changes

1. Stop `XFER`, mute the DAC and ADC, disable the amplifier.
2. Clear the FIFOs (`CLR`).
3. Reprogram the I2S clock path for the new MCLK, then `CKR` for the new
   dividers.
4. Reprogram the codec's clock enables and dividers for the new rate.
5. Restart the stream, unmute, and re-enable the amplifier.

44.1 kHz and its multiples need the fractional divider; 48 kHz and its
multiples can use the integer divider when the parent PLL divides exactly.
Do not change the MCLK while the codec is running: the codec's sample-rate
autodetect may lose lock and produce a pitch shift.

### Suspend and resume

- On suspend: mute and disable the amplifier, mute the DAC/ADC, disable the
  headphone drivers and charge pump, gate the I2S clocks, and power down
  `PD_SDIOAUDIO` if nothing else in the domain needs it. Save the codec
  register values; the codec loses them when its rails drop.
- On resume: restore the rails and clocks, reset and reinitialise the codec,
  restore the mixer/volume state, restart the stream, and re-enable the
  amplifier only after the stream is stable.
- `PD_SDIOAUDIO` is shared by name with the SDIO controller. Check whether
  the Wi-Fi SDIO path is in the same domain before powering it down; if it
  is, keep the domain on and gate only the I2S clocks.

## RenkuOS integration

RenkuOS has no ALSA/ASoC. The OS audio model is `hmulti_audio`: a kernel
driver publishes a playback (and optionally record) interface through
`/dev/audio/hmulti/...`, the media server opens it, and the driver exchanges
buffers and reports the playback position. The in-tree
`jh7110_i2stx` driver is a recent, MIT-licensed example of a simple I2S
transmitter built on that interface; it uses a DMA channel and a two-buffer
ring.

For this board the smallest complete driver is one kernel driver that owns
both the I2S controller and the ES8316:

- a `hmulti_audio` device with `B_MULTI_INTERFACE_PLAYBACK` and
  `B_MULTI_INTERFACE_RECORD`;
- one playback stream and one record stream, stereo 16-bit at 48 kHz to
  start, with 44.1 kHz and 24-bit as follow-ups;
- mix controls for DAC volume, headphone volume and capture gain;
- a jack event when GPIO0 B0 changes, reported through the media kit's jack
  notification mechanism;
- the speaker amplifier as an output switch tied to the jack state.

The codec is not a separate driver in this model. A single driver avoids
inventing an ASoC-like machine/codec split that the OS does not have; the
codec's I2C access goes through the Haiku I2C bus manager, and the register
sequence is a table in the driver.

For DMA, RenkuOS has no PL330 driver. Two options:

| Option | Cost | When |
|---|---|---|
| FIFO interrupts | CPU writes `TXDR` on the FIFO watermark; no DMA programming | first version, stereo 48 kHz |
| PL330 DMA | Program `dmac_bus` at `0xff6d0000`, request lines 2/3; a generic PL330 driver would also serve MMC and other peripherals | after the FIFO path works |

The FIFO path is the recommended first step: it proves the clocks, codec and
jack logic with much less code, and the I2S FIFO is deep enough for stereo
playback.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| no I2C acknowledge at `0x11` | codec rails off, CE strapping wrong, I2C bus not enabled | LDO5/LDO7/LDO8, I2C1 pins, CE |
| codec resets but is silent | MCLK/BCLK not running, DAC muted, VMID not set | `0x01`, `0x30`, `0x0c`, MCLK pin |
| distorted or pitched audio | wrong MCLK/LRCK ratio or wrong word length | MCLK rate, `CKR`, `0x0a`/`0x0b` |
| one channel only | I2S channel count or FIFO packing wrong | `TXCR` `TCSR`/`HWT`, `RXCR` |
| clicks at start/stop | amplifier enabled before/after the stream, DAC not muted | enable order, `0x30` mute |
| speakers play with headphones inserted | `SPK_CTL_H` stuck high or jack detect not read | GPIO4 D3, GPIO0 B0 |
| capture silent | ADC path unpowered, PGA at zero, mic bias off | `0x0d`, `0x22`, `0x23`, `0x26` |
| underrun/overrun under load | FIFO watermark too aggressive or interrupts delayed | `DMACR`, `INTCR`, buffer size |
| 44.1 kHz plays at the wrong pitch | integer clock path used instead of fractional | `CLKSEL_CON(29)`/`(97)`, MCLK |
| noise on the speaker path | amplifier input floating or codec HP disabled | `0x17`, `0x19`, `0x1a` |

## Quirks and unknowns

- **quirk (datasheet/DTS conflict):** the device tree asks for 8 playback and
  capture channels on I2S1, but the TRM gives I2S1 one TX and one RX FIFO and
  two channels. The codec is stereo. Treat the property as a template error
  and verify with a two-channel stream.
- **quirk (schematic):** jack detect is the SoC's GPIO0 B0. The codec's own
  GPIO1/GPIO2 detect inputs are connected through not-populated/optional
  resistors, so the codec's internal detect registers are not the board's
  primary path.
- **quirk (schematic):** the speaker amplifiers take the codec's headphone
  outputs as inputs. There is no separate speaker DAC path; the amplifier
  shutdown pin is the only speaker isolation.
- **quirk (observed in Linux):** the codec needs the vendor VMID value
  `0x0c = 0xff` and the ADC oversampling value `0x03 = 0x32`; without them the
  output can be silent or quiet.
- **quirk (clocking):** 44.1 kHz cannot be derived from 24 MHz with integer
  dividers at 256 fs; use the fractional divider.
- **unknown:** which of `MIC1`/`MIC2` is the built-in microphone and which is
  the headset microphone. The schematic shows both pairs with coupling and a
  bias rail; the device tree routes only `MIC1` to the jack widget. Probe the
  board or check the population options.
- **unknown:** the exact amplifier enable/disable delays and whether the
  XA9108 has a pop-suppression sequence beyond the shutdown pin. Measure the
  output or use the Linux simple-amplifier defaults.
- **observed:** `PD_SDIOAUDIO` is shared with the Wi-Fi SDIO controller; the
  SDIO node is in the same domain 28. Do not power the domain down while Wi-Fi
  is in use.
- **unknown:** the public ES8316 document is a product brief, not the full
  register map. The field meanings above are from the Linux driver and are
  sufficient for the board's stereo path, but not for every mixer feature.

## Test plan

1. **I2C identity.** Read a known register (for example `0x00`) at `0x11`.
   Success: an acknowledge and a plausible value; after a write of `0x3f` and
   `0x80`, the codec is out of reset.
2. **Clocks.** Measure MCLK, SCLK and LRCK at the codec pins. Success:
   12.288 MHz, 3.072 MHz and 48 kHz for a 48 kHz stream; the codec's
   MCLK/LRCK ratio is 256.
3. **Playback.** Play a 1 kHz stereo tone through the headphone jack.
   Success: correct pitch, both channels, no clicks at start or stop.
4. **Speaker path.** With no jack inserted, play the same tone. Success: the
   amplifier enables, sound comes from both speakers, and the level is
   reasonable. Insert a jack: the speakers mute and the headphones play.
5. **Capture.** Record from the microphone input and inspect the spectrum.
   Success: the tone or voice is present at the expected level, no DC offset
   or excessive noise.
6. **Sample rates.** Repeat playback at 44.1 kHz, 48 kHz and 96 kHz.
   Success: correct pitch at each rate, no reconfiguration clicks.
7. **Underrun/overrun.** Stall the consumer or producer deliberately.
   Success: the driver reports the error, recovers at a buffer boundary, and
   does not hang the codec.
8. **Suspend/resume.** Suspend and resume during playback and while idle.
   Success: the codec reinitialises, the mixer state is restored, and the
   first samples after resume are clean.
9. **Regression minimum.** I2C identity, 48 kHz playback, jack switching and
   one capture. Those cover the codec, the I2S clocks, the amplifier and the
   capture path.

## Open questions

1. Are `MIC1` and `MIC2` the headset and built-in microphones respectively, or
   the reverse? Which pair is populated on this board? The device tree routes
   only `MIC1`; population needs the schematic or a probe.
2. What are the measured XA9108 enable and disable times, and does the
   amplifier need a mute-before-shutdown sequence to avoid a pop? Untested; the
   node is a plain `simple-audio-amplifier` with an active-high enable.
3. ~~Does `PD_SDIOAUDIO` also supply the Wi-Fi SDIO controller?~~ Closed: yes.
   The Wi-Fi host `mmc@fe310000` is in the same domain 28. Do not power the
   domain down while Wi-Fi is in use.
4. ~~Is the codec the I2S slave?~~ Closed: yes. Codec register `0x09` reads
   `0x02`, bit 7 clear, so the codec is the slave and the SoC I2S is master.
5. Can the I2S1 clock produce exact 44.1 kHz family rates from the available
   PLLs with the fractional divider, and what jitter results? The clock tree
   shows only the integer path in use at the reference rate; the fractional
   divider is still the mechanism for 44.1 kHz families, and jitter is unmeasured.
6. Is the ES8316's internal jack detect usable on this board's population, or
   is the SoC GPIO the only reliable path? The codec's detect inputs are behind
   unpopulated resistors per the schematic; the SoC GPIO0 B0 is the path the
   reference uses.
