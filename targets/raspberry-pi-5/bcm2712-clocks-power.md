# Clocks, power and thermal on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 + RP1)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of
  `/sys/kernel/debug/clk`, `/sys/kernel/debug/regulator`,
  `/sys/kernel/debug/pm_genpd`, `/sys/class/thermal`, `/sys/class/hwmon`,
  `vcgencmd`, `/proc/device-tree` and `dmesg`. A later raw-register read
  froze the board; no raw register data is used.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. Clock, regulator,
  power-domain and thermal values only.
- RP1 Peripherals datasheet RP-008370-DS-1 §2.5 (CC BY-ND 4.0): RP1 clock
  tree, PLLs and clock controls.
- `aphor/FreeBSD15-RPi5-modules` `bcm2712.c` (BSD-2-Clause): AVS temperature
  register at `0x200`, PWM fan and tachometer registers.
- Linux mainline `drivers/firmware/raspberrypi.c`,
  `include/soc/bcm2835/raspberrypi-firmware.h`,
  `drivers/watchdog/bcm2835_wdt.c` and
  `drivers/pmdomain/bcm/bcm2835-power.c` (GPL-2.0): mailbox property tags,
  watchdog and PM registers. Facts only, marked `[GPL]`.
- No public BCM2712 or PMIC datasheet exists. Source hierarchy:
  [`sources.md`](sources.md).

Related: `platform-overview.md`, `boot-chain.md`, `rp1-pcie.md`,
`bcm2712-v3d-gpu.md`, `bcm2712-display-hdmi.md`.

## Hardware overview

BCM2712 does not expose a single flat clock tree. It mixes fixed oscillators,
a firmware-managed clock tree reached through the VideoCore mailbox, and
RP1's own clock block reached over PCIe. Power is split between the
`bcm2712-pm` block at `0x107d200000`, a set of fixed and GPIO-controlled
regulators, and the PMIC, whose rails are visible through `vcgencmd`.

| Domain | Authority | Notes |
|---|---|---|
| ARM, V3D, HEVC, ISP, display, core clocks | VideoCore firmware | `raspberrypi,firmware-clocks` |
| SDHCI, UART, USB, VPU reference clocks | Fixed device-tree clocks | Rates below |
| RP1 peripheral clocks | RP1 clock block at `0x1f00018000` | `raspberrypi,rp1-clocks` |
| Power domains | `bcm2712-pm` at `0x107d200000` | Also the watchdog block |
| Board rails | Fixed regulators and GPIO regulators | `vcc-sd`, `vdd-sd-io`, `wl-on-regulator`, camera rails |
| PMIC rails | PMIC, sampled through firmware | `vcgencmd pmic_read_adc` |

## Fixed clocks

| Clock | Rate | Consumer |
|---|---|---|
| `osc` | 54 MHz | Device-tree fixed clock |
| `emmc2-clock` | 200 MHz | SDHCI SD and SDIO |
| `uart-clock` | 44.2368 MHz | PL011 UART |
| `otg` | 480 MHz | DWC2 USB |
| `vpu-clock` | 750 MHz | VPU / VideoCore |
| `sdhci_core` | 50 MHz | SDHCI core |
| `sdio_src` | 1 GHz | RP1 SDIO clock source |

The fixed-clock rates and power-domain indices above come from the Linux
device tree and are `[GPL]` facts. The firmware rates, PMIC samples and
thermal readings are observed.

The firmware clock summary reported `xosc` at 50 MHz, while the device tree
`osc` fixed clock is 54 MHz. They are different clock domains or two views
of the same oscillator; do not substitute one for the other without a
measurement.

### RP1 clock tree

RP1 has its own clock block; it is not part of the BCM2712 firmware tree.
The datasheet places the control registers at:

| Block | RP1-local | CPU address |
|---|---|---|
| `clocks_main` | `0x40018000` | `0x1f00018000` |
| `clocks_video` | `0x4001c000` | `0x1f0001c000` |
| `pll_sys` | `0x40020000` | `0x1f00020000` |
| `pll_audio` | `0x40024000` | `0x1f00024000` |
| `pll_video` | `0x40028000` | `0x1f00028000` |

The RP1 reference is a 50 MHz crystal. The datasheet notes that UARTs have
an independent baud clock (typically 48 MHz), SPI and I2C are clocked from
`clk_sys` through internal divisors, and the two PWM controllers have an
independent `clk_pwm` of up to 150 MHz. The captured RP1 rates were
`clk_sys` 200 MHz, `clk_eth` 125 MHz, `clk_eth_tsu` 50 MHz, `clk_adc` and
`clk_pwm1` 50 MHz. The PWM clocks are disabled at reset; the BSD
`bcm2712.c` driver enables clock index 18 and programs a 6.144 MHz PWM
clock before touching PWM registers.

## Firmware clocks

Rates observed at capture. All are firmware-managed through the VideoCore
mailbox.

| Clock | clk_summary | `vcgencmd measure_clock` |
|---|---|---|
| ARM | 1.8–1.9 GHz | 1.5 GHz at that sample |
| Core | 500 MHz | 545.56 MHz |
| V3D | 500 MHz | 500.00 MHz |
| HEVC | 500 MHz | 500.00 MHz |
| ISP | 500 MHz | 545.56 MHz |
| Display | 648 MHz | 648.01 MHz |
| Pixel / BVB | 324 MHz | 31.50 MHz (pixel) |
| M2MC | 120 MHz | — |
| eMMC | — | 199.80 MHz |
| UART | — | 43.996 MHz |
| PWM | — | 0 Hz |
| H.264 | — | 0 Hz (block not active) |

The two columns are not expected to match exactly: `clk_summary` is the
kernel's cached rate, `vcgencmd` samples the firmware. The V3D clock had an
enable count of zero at capture while still reporting 500 MHz, so a rate
alone does not prove the block is clocked.

`vcgencmd get_config int` also reported:

- `arm_freq=2400`, `arm_freq_min=1500`, `arm_boost=1`,
  `initial_turbo=60`.
- `core_freq=910`, `core_freq_min=500`.
- `v3d_freq=1150`, `v3d_freq_min=500`.
- `hevc_freq=910`, `isp_freq=910`.
- `gpu_freq_min=500`.
- `over_voltage_avs=0x18ed4`, `avs_temp=18045`, `vpred=8621`,
  `vpred_max=8621`, `pmic_turbo_threshold=1500`.
- `audio_pwm_mode=2`, `force_pwm_open=1`.

These are firmware configuration values for the captured boot, not fixed
hardware limits. The observed CPU range was 1.5–2.4 GHz.

## Firmware mailbox

The VideoCore mailbox is at `0x107c013880`. Property messages are 32-bit
buffers, 16-byte aligned, with a tag chain terminated by a zero tag. Each
tag carries its own value size and a request/response code: bit 31 set means
the firmware returned an error, and the low bit distinguishes a request
from a response.

Property tags used by clocks and power:

| Tag | Value | Purpose |
|---|---|---|
| `GET_FIRMWARE_REVISION` | `0x00000001` | Firmware revision |
| `SET_POWER_STATE` | `0x00028001` | Device power on/off |
| `GET_CLOCK_STATE` | `0x00030001` | Clock enabled state |
| `GET_CLOCK_RATE` | `0x00030002` | Clock rate |
| `GET_DOMAIN_STATE` | `0x00030030` | Power-domain state |
| `GET_THROTTLED` | `0x00030046` | Throttle/under-voltage bits |
| `SET_CLOCK_RATE` | `0x00038002` | Request a clock rate |

The mailbox is shared with the firmware clock provider and the
`vc_mem`/framebuffer interfaces. Serialise access; a mailbox transaction
must not be interleaved with another.

## Board regulators

| Regulator | Type | Control | Observed |
|---|---|---|---|
| `3v3` | fixed | — | 3.3 V |
| `5v0` | fixed | — | 5.0 V |
| `vdd-3v3` | fixed | — | 3.3 V, RP1 supply |
| `vcc-sd` | fixed + GPIO | SoC GPIO 4 (`SD_PWR_ON`) | Disabled at capture |
| `vdd-sd-io` | GPIO regulator | SoC GPIO 3 (`SD_IOVDD_SEL`) | 1.8 V or 3.3 V |
| `wl-on-regulator` | fixed + GPIO | SoC GPIO 28 (`WL_ON`) | Enabled, 150 ms startup |
| `cam0_reg` | fixed + GPIO | RP1 GPIO 34 | Disabled |
| `cam1_reg` | fixed + GPIO | RP1 GPIO 46 | Disabled |
| `cam-dummy-reg` | fixed | — | Dummy |

`vdd-sd-io` states are `<1800000 1 3300000 0>`: GPIO high selects 1.8 V,
GPIO low selects 3.3 V, with a 5 ms settling time. `vcc-sd` is active-high
on GPIO 4.

The PMIC rails sampled through `vcgencmd pmic_read_adc` included
`3V7_WL_SW`, `3V3_SYS`, `1V8_SYS`, `DDR_VDD2`, `DDR_VDDQ`, `1V1_SYS`,
`0V8_SW`, `VDD_CORE`, `3V3_DAC`, `3V3_ADC`, `0V8_AON`, `HDMI`, `EXT5V` and
`BATT`. At capture the core rail was about 0.765 V and `EXT5V` about 5.17 V.
Those are operating-point samples, not requirements.

## Power domains

`bcm2712-pm` at `0x107d200000` is both the power-management block and the
watchdog node. `pm_genpd_summary` exposed domains including ARM, CCP2RX,
CCP2TX, CDP, CPI, CSI2, DSI0, DSI1, H264, HDMI, I2C0, I2C1, I2C2, ISP,
JPEG, TRANSPOSER, UNICAM0, UNICAM1, USB, V3D, VEC and VIDEO_SCALER. The
device tree uses index 1 for V3D and index 6 for USB. Those are the only
explicit `power-domains` references on this board; the other indices are
internal to `bcm2835-power`/firmware and are not named in the DT.

PM block registers observed in the Linux `bcm2835-power` driver:

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `PM_GNRIC` | General reset/control |
| `0x04` | `PM_AUDIO` | Audio power |
| `0x18` | `PM_STATUS` | Power status |
| `0x1c` | `PM_RSTC` | Reset control |
| `0x20` | `PM_RSTS` | Reset status / halt request |
| `0x24` | `PM_WDOG` | Watchdog timeout |
| `0x44`/`0x48` | `PM_CAM0`/`PM_CAM1` | Camera power |
| `0x4c` | `PM_CCP2TX` | CCP2TX power |
| `0x50`/`0x54` | `PM_DSI0`/`PM_DSI1` | DSI power |
| `0x58` | `PM_HDMI` | HDMI power |
| `0x5c` | `PM_USB` | USB power |
| `0x108` | `PM_IMAGE` | Image power |
| `0x10c` | `PM_GRAFX` | Graphics power |
| `0x110` | `PM_PROC` | Processor power |
| `0x304` | `PM_GRAFX_2712` | BCM2712 graphics power |

`PM_ENAB` is bit 12; `PM_V3DRSTN` bit 6; `PM_ISPRSTN` bit 8;
`PM_H264RSTN` bit 7; `PM_PERIRSTN` bit 6. The V3D node also names a reset
in the same PM block (reset index 0). A driver must power the domain before
touching the V3D registers and must assert/deassert the reset around
power-up.

## Thermal

- AVS monitor at `0x107d542000`, size `0xf00`, compatible
  `brcm,bcm2711-avs-monitor`.
- Thermal sensor: `brcm,bcm2711-thermal`.
- The temperature data register is at AVS offset `0x200`. Bits 9:0 are the
  10-bit code; bits 16 and 10 are validity flags. The conversion used by the
  BSD driver is `code * -550 + 450000` millidegrees Celsius.
- Read the temperature with a targeted 32-bit access to offset `0x200`, as
  the BSD `bcm2712.c` driver does. A whole-window regmap dump of the
  `0xf00` AVS range is what froze the capture board; do not repeat it.
- One zone, `cpu-thermal`. Observed 44.1 °C at first capture, 48.8 °C at a
  later sample.
- Polling delay 1000 ms; passive polling delay 1000 ms.
- Coefficients `<0xfffffdda 0x6ddd0>` (signed -550 and 450000).

Trip points:

| Trip | Temperature | Hysteresis | Type | Fan level |
|---|---|---|---|---|
| `cpu-tepid` | 50 °C | 5 °C | active | 1 |
| `cpu-warm` | 60 °C | 5 °C | active | 2 |
| `cpu-hot` | 67.5 °C | 5 °C | active | 3 |
| `cpu-vhot` | 75 °C | 5 °C | active | 4 |
| `cpu-crit` | 110 °C | 0 °C | critical | 4 |

The cooling device is `pwm-fan`, driven by RP1 PWM1 channel 3. Cooling
levels are 0, 75, 125, 175 and 250. The fan tachometer is on RP1 GPIO 29
(`FAN_TACH`), and the fan RPM register map is RP1 PWM1. `hwmon` also
exposes `cpu_thermal`, `nvme`, `rp1_adc`, `pwmfan` and `rpi_volt`.

## Watchdog

The watchdog is `bcm2835-wdt` at `0x107d200000`, part of the same
`brcm,bcm2712-pm` node. Its registers are `PM_RSTC` `0x1c`, `PM_RSTS`
`0x20` and `PM_WDOG` `0x24`, all written with password `0x5a000000` in the
upper bits.

`PM_WDOG` holds a 20-bit tick count in bits 19:0; one second is `1 << 16`
ticks. The maximum hardware timeout is `0xfffff` ticks, about 15 seconds.
The Linux driver exposes a 1-second minimum, a 15-second maximum and a
`heartbeat` module parameter for the initial timeout. `nowayout` controls
whether the watchdog can be stopped once started. `PM_RSTS` bit 10 marks a
requested halt.

The kernel log noted that `bcm2835-pm` sync state was waiting for the V3D
device, which is an ordering fact: the PM block is not quiescent until V3D
has probed.

## Firmware memory

The captured command line and device tree reserve:

- `vc_mem.mem_base=0x3fc00000`, `vc_mem.mem_size=0x40000000`.
- A 5 MiB reservation at `0x3fb00000`.
- A firmware framebuffer at `0x3fb00000`.

An OS must treat these as firmware-owned until it takes over the display
and receives the memory back.

## Initialisation sequence

The sequence below combines the firmware behaviour, the RP1 datasheet and
the BSD `bcm2712.c` thermal/fan driver.

1. **Firmware clocks.** The firmware applies `config.txt` and starts the
   ARM cores. Read the firmware clock tree through the mailbox and confirm
   the ARM, display, V3D, HEVC, ISP and core rates before relying on them.
2. **RP1 clocks.** RP1 has its own 50 MHz crystal and clock block at
   `0x40018000`. Enable the clocks a consumer needs; the PWM clock is
   disabled at reset. The BSD fan driver enables clock index 18 and programs
   a 6.144 MHz PWM clock before touching PWM registers.
3. **Power domains.** `bcm2712-pm` at `0x107d200000` is both the
   power-domain provider and the watchdog. V3D uses domain 1 and reset 0;
   USB uses domain 6. Enable the domain before probing the device and
   release the matching reset.
4. **Board regulators.** `vcc-sd` is GPIO 4 active high; `vdd-sd-io` is
   GPIO 3 (1.8 V high, 3.3 V low, 5 ms settling); `wl-on-regulator` is
   GPIO 28 with a 150 ms startup; camera rails are RP1 GPIO 34/46.
5. **AVS temperature.** Map the AVS monitor at `0x107d542000` and read the
   32-bit register at offset `0x200`. Bits 9:0 are the 10-bit code; bits 16
   and 10 are validity flags. Convert with `code * -550 + 450000`
   millidegrees Celsius. Do not dump the whole `0xf00` range.
6. **Fan.** RP1 PWM1 is at `0x1f0009c000`. Enable its clock, mux RP1 GPIO 45
   to the PWM1 alternate function, program channel 3 `CTRL`/`RANGE`/`DUTY`,
   set the global update bit and enable the channel. Read the tachometer
   from the channel-2 phase register at `0x3c`.
7. **Watchdog and vc_mem.** Service or disable the watchdog before long
   probes, and preserve the firmware `vc_mem` and framebuffer reservations.

## Runtime operations

**Clocks.** Change a firmware clock through the mailbox, then read it back
with `clk_summary` or `vcgencmd`; do not assume the requested rate was
applied. RP1 clocks are programmed in the RP1 clock block, not the BCM2712
mailbox tree.

**Power domains.** Power a domain through `bcm2712-pm`; the V3D (1) and USB
(6) indices are known. Release the matching reset before probing. A device
that faults immediately after power-up usually has the domain on but the
reset still asserted.

**Thermal.** Read the AVS `0x200` register, check the validity bits, and
convert the 10-bit code. The trip points above are the active cooling
policy; the fan steps through 1–4 and the critical trip is 110 °C.

**Fan.** PWM1 channel 3 controls the fan. The PWM clock must be enabled
before any channel write has effect. The tachometer is the channel-2 phase
register at `0x3c`; a stalled fan reads as zero or a fixed value.

**PMIC.** Read the rails through `vcgencmd pmic_read_adc` during bring-up;
the values are operating-point samples, not requirements.

**Watchdog.** `bcm2835-wdt` is in the PM block. It may already be armed by
firmware; service it or disable it before long register probes.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| Clock reads back at a different rate | Firmware rejected or clamped the request | Re-request; check the parent and the consumer count |
| V3D accesses fault after power-up | Domain not on, or reset still asserted | Power domain 1, release reset 0, then probe |
| USB probe fails | USB power domain 6 not on, or `otg` clock missing | Enable domain 6 and the 480 MHz clock |
| SDIO probe fails | `wl-on-regulator` not enabled or 150 ms delay not observed | Enable GPIO 28, wait, then probe |
| Thermal zone reads 0 or absurd values | AVS monitor not mapped or clocked | Check `0x107d542000` and the thermal node |
| AVS validity bits clear | Conversion still in progress or block unpowered | Re-read `0x200`; check the AVS power/clock |
| Fan does not move | PWM clock disabled, GPIO 45 not muxed, or channel off | Enable clock index 18, mux GPIO 45, enable channel 3 |
| Tachometer reads zero | Fan stopped or tach register wrong | Check the fan, GPIO 29 and offset `0x3c` |
| Watchdog fires during bring-up | Watchdog left running by firmware | Service or disable it before long probes |

## Quirks and unknowns

- `quirk (observed)` — the firmware `xosc` is 50 MHz while the device-tree
  `osc` is 54 MHz; they are not interchangeable without measurement.
- `quirk (observed)` — `clk_summary` and `vcgencmd measure_clock` disagree by
  a few percent on core and ISP; use one source consistently.
- `quirk (observed)` — the V3D clock can report a rate while its enable count
  is zero.
- `quirk (observed)` — `bcm2712-pm` is both the power-domain provider and the
  watchdog node.
- `bench` — the internal power-domain indices beyond the explicit V3D (1)
  and USB (6) DT references.
- `bench` — whether firmware arms the watchdog at boot; the timeout range
  and registers are known.
- `bench` — the PMIC register map; only the firmware-sampled rails were
  observed.
- `bench` — the full mailbox response-code set and tag-specific alignment
  rules; the tag IDs and buffer format are known.

## Test plan

- `clk_summary` must show the fixed and firmware clocks at plausible rates.
- `regulator_summary` must show `vcc-sd`, `vdd-sd-io`, `wl-on-regulator`
  and the camera rails in the expected states.
- `pm_genpd_summary` must show V3D and USB domains on when their drivers are
  active, and off when idle.
- Read the AVS `0x200` register and confirm the validity bits are set; the
  converted value must agree with `thermal_zone0` within a few degrees.
- Apply a known load and confirm the temperature rises and the fan steps
  through levels 1–4 at the trip points.
- Read the tachometer while the fan runs and while it is stopped.
- `vcgencmd pmic_read_adc` must show the core and 5 V rails within their
  expected windows.
- Confirm the watchdog is either serviced or disabled before a long probe,
  and that a deliberate overrun resets the board.
- Confirm the `vc_mem` and framebuffer reservations survive a kernel that
  does not touch them.

Failure modes: a clock that reads 0 (wrong parent or disabled), a domain
that reports on but the device still faults (reset asserted), an AVS
temperature stuck at a rail (invalid code or unpowered block), and a fan
that ignores duty changes (PWM clock off).

The minimum regression check is a boot that brings up V3D and USB power
domains, reads a valid AVS temperature, and moves the fan.

## Open questions

- The mailbox property-tag IDs and buffer rules are documented; the full
  response-code set and any tag-specific alignment rules still need a
  complete firmware interface document.
- V3D (1) and USB (6) are the only explicit DT power-domain indices. The
  internal indices used by `bcm2835-power`/firmware are not named in the DT.
- The watchdog timeout range is 1–15 seconds with a `heartbeat` initial
  value; whether the firmware arms it at boot is still a bench check.
- Which PMIC is fitted, and is its register map public?
