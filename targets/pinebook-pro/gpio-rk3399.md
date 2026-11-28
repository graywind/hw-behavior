# RK3399 GPIO on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- OpenBSD current: `sys/dev/fdt/rkgpio.c`, `sys/dev/fdt/rkpinctrl.c` (ISC).
  The 32-bit bank register layout, the pinctrl mux and the RK3399 GRF offsets.
- NetBSD current: `sys/arch/arm/rockchip/rk_gpio.c` (BSD-2-Clause), for the
  interrupt and debounce layout.
- Linux mainline RK3399 and Pinebook Pro device trees, and the pinctrl driver
  (GPL-2.0). Reference only; facts from the trees are marked **[GPL]**.
- RK3399 TRM V1.4 Part 1: Chapter 20 (GPIO) for the bank register map, and
  Chapter 3 (GRF) for the IOMUX register layout.
- Observation: RenkuOS `pinebook/arm64-fdt-usb` (the USB regulator GPIOs) and
  `pinebook/arm64-designware-mmc` (the SD power pin), 2026-11-26.

Related: `usb-rk3399-power.md`, `mmc-dw-mshc-rk3399.md`,
`wifi-ap6256.md`, `edp-rk3399.md`.

## Bank layout

The RK3399 has five GPIO banks of 32 pins each:

| Bank | Base | Clock | IRQ (GIC SPI) | Domain |
|---|---|---|---|---|
| GPIO0 | `0xff720000` | `PCLK_GPIO0_PMU` | 14 | PMU |
| GPIO1 | `0xff730000` | `PCLK_GPIO1_PMU` | 15 | PMU |
| GPIO2 | `0xff780000` | `PCLK_GPIO2` | 16 | CRU |
| GPIO3 | `0xff788000` | `PCLK_GPIO3` | 17 | CRU |
| GPIO4 | `0xff790000` | `PCLK_GPIO4` | 18 | CRU |

Each window is 0x100 bytes. A global line number is:

    line = bank * 32 + group * 8 + index

with groups A-H mapping to 0-7. For example, GPIO1 B5 is line 45, GPIO4 D2 is
line 154, GPIO1 A3 is line 35.

The PMU banks (0 and 1) are clocked from the PMUCRU; the others from the CRU.
Their clocks must be on before the registers are accessible. The PMU banks
survive some SoC power states that the others do not.

## Register map

The RK3399 uses the 32-bit-per-register bank layout (the `_L`/`_H` split is
for a later 64-pin bank design and does not apply here).

| Offset | Name | Purpose |
|---|---|---|
| `0x0000` | `SWPORT_DR` | output data, one bit per pin |
| `0x0004` | `SWPORT_DDR` | direction, 1 = output |
| `0x0030` | `INT_EN` | interrupt enable |
| `0x0034` | `INT_MASK` | interrupt mask |
| `0x0038` | `INT_TYPE` | level (0) or edge (1) |
| `0x003c` | `INT_POLARITY` | polarity for level, edge select for edge |
| `0x0040` | `INT_STATUS` | interrupt status |
| `0x0044` | `INT_RAW` | raw status |
| `0x0048` | `DEBOUNCE` | debounce |
| `0x004c` | `PORTS_EOI` | end of interrupt |
| `0x0050` | `EXT_PORTA` | pin input value |
| `0x0060` | `LS_SYNC` | level-sensitive interrupt synchronization |

The data and direction registers are the only ones needed for the board's
power rails. A pin is an output when its `DDR` bit is 1; the `DR` bit then
drives it. Reading `EXT_PORTA` returns the pin level regardless of direction.

## Pin mux

A GPIO pin is owned by the pin controller until its mux is set to the GPIO
function (function 0). The mux registers are in the GRF (`0xff770000`) for
banks 2-4 and in the PMUGRF (`0xff320000`) for banks 0-1. Each register covers
one 8-pin group: the GRF has `GRF_GPIO2A_IOMUX` at `0xe000`, `2B` at
`0xe004`, `2C` at `0xe008`, `2D` at `0xe00c`, and the same pattern through
`GRF_GPIO4D_IOMUX` at `0xe02c`; the PMUGRF has the GPIO0/1 equivalents.

Each pin has a **2-bit** mux select in its group register, starting at bit 0
for pin 0 (`00` = GPIO, `01`/`10`/`11` = the alternate functions). Bits 31:16
of the register are the write-enable mask: a 1 in bit 16+n allows a write to
the select of pin n. This is the same hiword-mask rule as the rest of the GRF
and CRU.

The device-tree pin entries are the authority for the board's pins. The ones
that matter for power and the display:

| Pin entry | Bank/pin | Function | Pull | Use |
|---|---|---|---|---|
| `sdmmc0_pwr_h_pin` | GPIO0 A1 (1) | GPIO 0 | none | microSD 3.0 V regulator |
| `wifi_enable_h_pin` | GPIO0 B2 (10) | GPIO 0 | none | AP6256 reset / `WL_REG_ON` |
| `vcc5v0_typec0_en_pin` | GPIO1 A3 (3) | GPIO 0 | pull-up | Type-C VBUS enable |
| `pwr_5v_pin` | GPIO1 B5 (13) | GPIO 0 | none | USB 5 V main rail |
| `lcdvcc_en_pin` | GPIO1 C6 (22) | GPIO 0 | none | panel 3.3 V supply |
| `panel_en_pin` | GPIO1 A0 (0) | GPIO 0 | none | panel enable |
| `vcc5v0_host_en_pin` | GPIO4 D2 (26) | GPIO 0 | none | USB host/OTG 5 V rail |

The GPIO numbers in the table are the pin indices within the bank; add the
bank base (32 x bank) to get the global line. The functions are all GPIO
(function 0), so the mux value is 0; the pull is a separate field.

A driver that writes `SWPORT_DR` without first setting the mux owns nothing:
the pin may still be driven by a peripheral. This is the most common cause of
a regulator that "does not respond" to a GPIO write.

## Interrupts

Each bank has one GIC interrupt. Per-pin control is in the bank's interrupt
registers:

- `INT_EN` and `INT_MASK` gate the pin.
- `INT_TYPE` selects level or edge.
- `INT_POLARITY` selects the level polarity or the edge direction.
- `INT_STATUS` is the latched status; `INT_RAW` is before masking.
- `PORTS_EOI` acknowledges an edge-triggered interrupt.
- `DEBOUNCE` filters the input.

The board uses GPIO interrupts for the lid switch and keyboard keys
(`gpio-keys`), the FUSB302 Type-C controller (GPIO1 A2, line 34), and the
RK808 PMIC (GPIO3 line 10). A `gpio-keys` node with `wakeup-source` must also
be configured in the PMU wake logic if it should wake the machine.

## Board pins and their consumers

| Consumer | Pin | Active | Notes |
|---|---|---|---|
| microSD power | GPIO0 A1 | high | `vcc3v0_sd`, always-on |
| microSD card detect | GPIO0 A7 | low | card present when low |
| Wi-Fi reset | GPIO0 B2 | low = reset | deassert high to power |
| Wi-Fi/BT 32 kHz | RK808 clock output | - | not a GPIO |
| Panel supply | GPIO1 C6 | high | `vcc3v3_panel` |
| Panel enable | GPIO1 A0 | high | panel power |
| Type-C VBUS | GPIO1 A3 | high | through the FUSB302 |
| USB main 5 V | GPIO1 B5 | high | source for the other USB rails |
| USB host/OTG 5 V | GPIO4 D2 | high | USB2 host PHY supply |
| PMIC interrupt | GPIO3 line 10 | low | RK808 |
| FUSB302 interrupt | GPIO1 A2 | low | Type-C role |

The pins above are the ones the hardware documents in this repository refer
to. A pin not listed here may still be muxed by U-Boot or the firmware; read
its mux before repurposing it.

### Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-26 (`pinctrl` and GPIO debugfs):

| Pin | Line | Function / group | Pull / drive | Level |
|---|---|---|---|---|
| GPIO0 A1 | 1 | sdcard / `sdmmc0-pwr-h-pin` | none / 5 mA | out high |
| GPIO0 A7 | 7 | GPIO input (card detect) | pull-up / 5 mA | in low (card present) |
| GPIO0 B1 | 9 | wireless-bluetooth / `bt-reset-pin` | none / 5 mA | out high |
| GPIO0 B2 | 10 | sdio-pwrseq / `wifi-enable-h-pin` | none / 5 mA | out high |
| GPIO1 A0 | 32 | edp-panel / `panel-en-pin` | none / 3 mA | out high |
| GPIO1 A2 | 34 | fusb302x / `fusb0-int-pin` | pull-up / 3 mA | in high |
| GPIO1 A3 | 35 | usb-typec / `vcc5v0-typec0-en-pin` | pull-up / 3 mA | out low |
| GPIO1 B5 | 45 | usb2 / `pwr-5v-pin` | none / 3 mA | out high |
| GPIO1 C6 | 54 | lcd-panel / `lcdvcc-en-pin` | none / 6 mA | out high |
| GPIO2 D3 | 91 | wireless-bluetooth / `bt-wake-pin` | none / 5 mA | out low |
| GPIO3 B2 | 106 | pmic / `pmic-int-l-pin` | pull-up / 4 mA | in high |
| GPIO4 C7 | 151 | edp / `edp-hpd` | input |  |
| GPIO4 D0 | 152 | dc-charger / `dc-det-l-pin` | none / 3 mA | in low, active low |
| GPIO4 D2 | 154 | usb2 / `vcc5v0-host-en-pin` | none / 3 mA | out high |
| GPIO4 D3 | 155 | speaker amplifier / `enable` | none / 3 mA | out low (amp off) |
| GPIO0 A5 | 5 | gpio-key-power / `Power` | none / 5 mA | in high, active low |
| GPIO0 B0 | 8 | jack detect | pull-up / 5 mA | in high |
| GPIO1 A1 | 33 | gpio-key-lid / `Lid` | pull-up / 3 mA | in high, active low |

This confirms the board's internal pull-up on the SD card-detect input, the
BT/Wi-Fi reset lines, the PMIC interrupt pull-up, and the HPD pin being
claimed by the eDP controller.

Re-reading the same debugfs on 2026-11-27 with the SD slot empty shows line 7
high (no card), the USB rails still high, the Type-C VBUS enable (line 35)
low, and the speaker amplifier enable (line 155) low. The line labels are the
driver con_ids, not board net names: `shutdown` on line 9 is the Broadcom
Bluetooth driver's name for `BT_REG_ON`, and `enable` on line 155 is the
amplifier driver's.

## Initialisation and runtime

1. Enable the bank's clock (PMUCRU for banks 0/1, CRU for 2-4).
2. For each pin, set the mux to GPIO and the pull as the board requires.
3. Set the direction bit in `SWPORT_DDR`; set or clear the data bit in
   `SWPORT_DR`.
4. For an input, leave `DDR` clear and read `EXT_PORTA`.
5. For an interrupt, configure type/polarity, clear the status, unmask it,
   and route the bank IRQ in the GIC.

Do not drive a pin high before the mux is set. Do not change a rail's GPIO
while a device on that rail is in use unless the rail is meant to be toggled.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| GPIO write has no effect | pin not muxed to GPIO, or bank clock off | mux register, bank clock |
| pin reads the wrong level | pull or external driver conflicts | `EXT_PORTA`, pull setting |
| interrupt never fires | mask/type/polarity wrong, or bank IRQ not routed | `INT_EN`, `INT_STATUS`, GIC |
| interrupt fires forever | edge not acknowledged | `PORTS_EOI` |
| PMU pin works but CRU pin does not | wrong clock domain | PMUCRU vs CRU gate |

## Quirks and unknowns

- **quirk (observed):** the RenkuOS USB and SD work had to write the data and
  direction registers directly because no GPIO driver was present; the
  register layout is `DR` at 0x00 and `DDR` at 0x04 on this SoC.
- **quirk (inferred):** the pins are in two clock domains; a driver that maps
  only the CRU cannot reach GPIO0/1.
- **observed (Debian):** the pull and drive settings for the board's pins are
  in the table above: SD card detect pull-up, BT/Wi-Fi reset no pull, PMIC
  interrupt pull-up, panel and Type-C pins as listed. These are Linux's state;
  U-Boot's state is not readable from the running system.
- **unknown:** the wake configuration for the lid and power keys; it lives in
  the PMU, not the GPIO bank.
- **unknown:** whether any of the power pins are also driven by U-Boot in a
  way that conflicts with a later driver.

## Test plan

1. **Register access.** Read `SWPORT_DR` and `SWPORT_DDR` on all five banks.
   Success: the banks respond and the values match the firmware's state.
2. **Output toggle.** Set a spare pin to output and toggle it; read
   `EXT_PORTA`. Success: the input follows the output.
3. **Input.** Read the lid switch and the SD card-detect pin with the lid open
   and closed / card inserted and removed. Success: the levels change.
4. **Rail.** Drive the USB host rail GPIO high; measure 5 V at the connector.
5. **Interrupt.** Trigger the PMIC or FUSB302 interrupt and confirm the bank
   status bit and the GIC line.
6. **Regression minimum.** Mux, direction, output, input readback and one
   interrupt. That covers the pin ownership, the data path and the IRQ path.

## Open questions

1. Which IOMUX values does U-Boot leave on the power and panel pins? Only pins
   no Linux driver claims still carry the boot-loader's mux; the claimed ones
   have been overwritten. A U-Boot serial dump or a read before probe is the
   only way to recover the handover state.
2. Which pins does U-Boot leave muxed or driven? Same limitation: the running
   system shows Linux's choices. The unclaimed lines in the debugfs table are
   the closest available proxy.
3. ~~Does the PMU wake logic need a separate configuration for the lid key?~~
   No separate configuration is needed beyond the GPIO interrupt: the lid is a
   `gpio-key-lid` device on GPIO1 A1, already registered as a wakeup source
   (`wakeup7`). Arm it with the standard per-device wakeup enable.
4. Are the panel supply and enable pins safe to toggle after the firmware has
   already powered the panel? The reference drives `vcc3v3_panel` (GPIO1 C6)
   and the panel enable (GPIO1 A0) high, and the backlight is separately
   enabled; toggling them is the normal modeset path, but the panel needs its
   supply stable before DE and the backlight. Do not drop the supply while
   the eDP link is trained.
