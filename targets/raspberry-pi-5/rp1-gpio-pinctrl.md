# GPIO and pinctrl on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (RP1 GPIO + BCM2712 GPIO)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of the live device
  tree, `dmesg`, `/proc/iomem`, `/proc/interrupts`, sysfs and the driver
  binding list.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. GPIO line names, pinctrl
  groups, pins, functions and interrupt values only.
- RP1 Peripherals datasheet RP-008370-DS-1 §3.1 and §3.3 (CC BY-ND 4.0):
  GPIO function table, IO_BANK, RIO and PADS registers.
- `aphor/FreeBSD15-RPi5-modules` `rp1_gpio.c`, `rp1_gpio_var.h`
  (BSD-2-Clause): bank layout, register offsets and field definitions.
- BCM2712 GPIO/pinctrl facts from Linux mainline
  `pinctrl-brcmstb-bcm2712.c` (GPL-2.0), marked [GPL].
- No public BCM2712 GPIO datasheet exists. Runtime pinmux was not captured.
- Source hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `rp1-pcie.md`, `rp1-i2c-spi-uart.md`,
`bcm2712-sd-sdio.md`, `bcm2712-clocks-power.md`.

## Hardware overview

GPIO is split across three controllers:

| Controller | CPU window | Driver | Lines | Notes |
|---|---|---|---|---|
| RP1 GPIO | `0x1f000d0000` | `pinctrl-rp1` | 54 | Three 64 KiB windows: `0x1f000d0000`, `0x1f000e0000`, `0x1f000f0000` |
| BCM2712 GPIO bank 0a | `0x107d508500` | `brcmstb-gpio` | 32 | `gpio-brcmstb@107d508500` |
| BCM2712 GPIO bank 0b | `0x107d508520` | `brcmstb-gpio` | 4 | `gpio-brcmstb@107d508520` |
| BCM2712 GPIO bank 2a | `0x107d517c00` | `brcmstb-gpio` | 15 | `gpio-brcmstb@107d517c00` |
| BCM2712 GPIO bank 2b | `0x107d517c20` | `brcmstb-gpio` | 6 | `gpio-brcmstb@107d517c20` |

The BCM2712 also has two pinctrl blocks, `0x107d504100` and `0x107d510700`
(the latter is the always-on pinctrl). RP1 has one pinctrl block inside the
GPIO controller. `rpi-gpiomem` exposes `gpiomem0` for RP1 and `gpiomem1`
through `gpiomem4` for the SoC banks.

## Register map

RP1 exposes three 0xc000-byte regions, each holding three 0x4000-byte
banks. The datasheet documents the first 28 lines as the 40-pin header;
the controller itself has 54 lines, with lines 28–53 used for board
functions.

| Region | RP1-local | CPU address | Banks |
|---|---|---|---|
| `IO_BANK0..2` | `0x400d0000` | `0x1f000d0000` | 0, 1, 2 |
| `SYS_RIO0..2` | `0x400e0000` | `0x1f000e0000` | 0, 1, 2 |
| `PADS_BANK0..2` | `0x400f0000` | `0x1f000f0000` | 0, 1, 2 |

Bank assignment: bank 0 is GPIO 0–27, bank 1 is GPIO 28–33, bank 2 is GPIO
34–53. The bank base offset is `bank * 0x4000`.

### IO_BANK

Each pin has an 8-byte slot in its bank: `STATUS` at `pin * 8`, `CTRL` at
`pin * 8 + 4`.

`CTRL` fields:

| Bits | Field | Meaning |
|---|---|---|
| 4:0 | `FUNCSEL` | 0–8 = ALT0–ALT8, 5 = software GPIO, 31 = no connect |
| 13:12 | `OUTOVER` | 0 = peripheral, 1 = invert, 2 = force low, 3 = force high |
| 15:14 | `OEOVER` | 0 = peripheral, 1 = invert, 2 = force disable, 3 = force enable |
| 28 | `IRQRESET` | Write 1 to clear the latched interrupt |

`STATUS` latches the interrupt events in bits 27:20: level high, debounced
level high, level low, debounced level low, edge high, filtered edge high,
edge low and filtered edge low. The top-level block is at `0x100`:

| Offset | Register | Purpose |
|---|---|---|
| `0x100` | `INTR` | Raw GPIO interrupt |
| `0x104` | `PROC0_INTE` | Proc 0 enable |
| `0x108` | `PROC0_INTF` | Proc 0 force |
| `0x10c` | `PROC0_INTS` | Proc 0 masked/forced status |
| `0x110`–`0x118` | `PROC1_*` | Proc 1 enable/force/status |
| `0x11c`–`0x124` | `PCIE_*` | PCIe enable/force/status |

### SYS_RIO

The RIO block provides the output and input registers. Each bank has four
alias windows at `+0x0000` (read/write), `+0x1000` (XOR), `+0x2000` (set)
and `+0x3000` (clear), with these registers in each alias:

| Offset | Register | Meaning |
|---|---|---|
| `0x00` | `OUT` | Output level, one bit per pin |
| `0x04` | `OE` | Output enable |
| `0x08` | `IN` | Raw pad input |
| `0x0c` | `IN_SYNC` | Input after the 2-stage synchroniser |

A pin must be set to `FUNCSEL = 5` before the RIO registers drive it.

### PADS

Each bank's first word is `VOLTAGE_SELECT`. Pin N's pad register is at
`(N + 1) * 4` within the bank.

| Bits | Field | Meaning |
|---|---|---|
| 7 | `OD` | Open drain |
| 6:5 | `DRIVE` | 0 = 2 mA, 1 = 4 mA, 2 = 8 mA, 3 = 12 mA |
| 4 | `PUE` | Pull-up enable |
| 3 | `PDE` | Pull-down enable |
| 2 | `SCHMITT` | Schmitt trigger |
| 1 | `SLEWFAST` | Fast slew |
| 0 | `IE` | Input enable |

## RP1 GPIO lines

| Index | Name | Index | Name |
|---|---|---|---|
| 0 | `ID_SDA` | 27 | `GPIO27` |
| 1 | `ID_SCL` | 28 | `PCIE_RP1_WAKE` |
| 2 | `GPIO2` | 29 | `FAN_TACH` |
| 3 | `GPIO3` | 30 | `HOST_SDA` |
| 4 | `GPIO4` | 31 | `HOST_SCL` |
| 5 | `GPIO5` | 32 | `ETH_RST_N` |
| 6 | `GPIO6` | 33 | — |
| 7 | `GPIO7` | 34 | `CD0_IO0_MICCLK` |
| 8 | `GPIO8` | 35 | `CD0_IO0_MICDAT0` |
| 9 | `GPIO9` | 36 | `RP1_PCIE_CLKREQ_N` |
| 10 | `GPIO10` | 37 | — |
| 11 | `GPIO11` | 38 | `CD0_SDA` |
| 12 | `GPIO12` | 39 | `CD0_SCL` |
| 13 | `GPIO13` | 40 | `CD1_SDA` |
| 14 | `GPIO14` | 41 | `CD1_SCL` |
| 15 | `GPIO15` | 42 | `USB_VBUS_EN` |
| 16 | `GPIO16` | 43 | `USB_OC_N` |
| 17 | `GPIO17` | 44 | `RP1_STAT_LED` |
| 18 | `GPIO18` | 45 | `FAN_PWM` |
| 19 | `GPIO19` | 46 | `CD1_IO0_MICCLK` |
| 20 | `GPIO20` | 47 | `2712_WAKE` |
| 21 | `GPIO21` | 48 | `CD1_IO1_MICDAT1` |
| 22 | `GPIO22` | 49 | `EN_MAX_USB_CUR` |
| 23 | `GPIO23` | 50 | — |
| 24 | `GPIO24` | 51 | — |
| 25 | `GPIO25` | 52 | — |
| 26 | `GPIO26` | 53 | — |

The RP1 GPIO node declares three interrupts, on lines 0, 1 and 2, all
level-high. The mapping from those three lines to the 54 GPIOs is not
recorded.

## BCM2712 GPIO line names

Bank 0, `0x107d508500`:

| Index | Name | Index | Name |
|---|---|---|---|
| 0 | — | 18–19 | — |
| 1 | `2712_BOOT_CS_N` | 20 | `PWR_GPIO` |
| 2 | `2712_BOOT_MISO` | 21 | `2712_G21_FS` |
| 3 | `2712_BOOT_MOSI` | 22–23 | — |
| 4 | `2712_BOOT_SCLK` | 24 | `BT_RTS` |
| 5–13 | — | 25 | `BT_CTS` |
| 14 | `PCIE_SDA` | 26 | `BT_TXD` |
| 15 | `PCIE_SCL` | 27 | `BT_RXD` |
| 16–17 | — | 28 | `WL_ON` |
| | | 29 | `BT_ON` |
| | | 30 | `WIFI_SDIO_CLK` |
| | | 31 | `WIFI_SDIO_CMD` |
| | | 32–35 | `WIFI_SDIO_D0`–`D3` |

Bank 2, `0x107d517c00`:

| Index | Name | Index | Name |
|---|---|---|---|
| 0 | `RP1_SDA` | 12 | `PMIC_INT` |
| 1 | `RP1_SCL` | 13 | `UART_TX_FS` |
| 2 | `RP1_RUN` | 14 | `UART_RX_FS` |
| 3 | `SD_IOVDD_SEL` | 15–29 | — |
| 4 | `SD_PWR_ON` | 30 | `HDMI0_SCL` |
| 5 | `SD_CDET_N` | 31 | `HDMI0_SDA` |
| 6 | `SD_FLG_N` | 32 | `HDMI1_SCL` |
| 7 | — | 33 | `HDMI1_SDA` |
| 8 | `2712_WAKE` | 34 | `PMIC_SCL` |
| 9 | `2712_STAT_LED` | 35 | `PMIC_SDA` |
| 10–11 | — | | |

`RP1_RUN` is hogged high at boot by the `rp1_run_hog` node, which releases
RP1 from reset.

## Board wiring

| Signal | Controller | Line | Direction | Notes |
|---|---|---|---|---|
| `WL_ON` | BCM2712 bank 0 | 28 | output | Enables `wl-on-regulator`, 150 ms startup |
| `BT_ON` | BCM2712 bank 0 | 29 | output | Bluetooth shutdown, active high |
| BT UART RTS/CTS/TXD/RXD | BCM2712 bank 0 | 24–27 | — | To the CYW43455 |
| Wi-Fi SDIO CLK/CMD/D0–D3 | BCM2712 bank 0 | 30–35 | — | 4-bit SDIO |
| `SD_IOVDD_SEL` | BCM2712 bank 2 | 3 | output | 1.8 V when high, 3.3 V when low |
| `SD_PWR_ON` | BCM2712 bank 2 | 4 | output | `vcc-sd`, active high |
| `SD_CDET_N` | BCM2712 bank 2 | 5 | input | Card detect, active low |
| `SD_FLG_N` | BCM2712 bank 2 | 6 | input | Card flag |
| `PMIC_INT` | BCM2712 bank 2 | 12 | input | PMIC interrupt |
| `PMIC_SCL/SDA` | BCM2712 bank 2 | 34–35 | — | PMIC I2C |
| `HDMI0_SCL/SDA` | BCM2712 bank 2 | 30–31 | — | HDMI0 DDC |
| `HDMI1_SCL/SDA` | BCM2712 bank 2 | 32–33 | — | HDMI1 DDC |
| `PCIE_SDA/SCL` | BCM2712 bank 0 | 14–15 | — | PCIe I2C |
| `RP1_SDA/SCL` | BCM2712 bank 2 | 0–1 | — | RP1 I2C |
| `RP1_RUN` | BCM2712 bank 2 | 2 | output | Hogged high |
| `ETH_RST_N` | RP1 | 32 | output | PHY reset, active low, 5 ms |
| `USB_VBUS_EN` | RP1 | 42 | output | USB0 VBUS |
| `USB_OC_N` | RP1 | 43 | input | USB0 over-current |
| `EN_MAX_USB_CUR` | RP1 | 49 | output | USB current limit |
| `FAN_PWM` | RP1 | 45 | output | PWM1 channel 3 |
| `FAN_TACH` | RP1 | 29 | input | Fan tachometer |
| `PCIE_RP1_WAKE` | RP1 | 28 | — | RP1 wake |
| `RP1_PCIE_CLKREQ_N` | RP1 | 36 | — | PCIe clock request |
| `RP1_STAT_LED` | RP1 | 44 | output | Status LED |
| Touch interrupt | RP1 | 4 | input | PocketTerm35 Goodix GT911 at I2C1 `0x5d` |

## Pin groups

The device tree defines the following RP1 pin groups. A group name is the
node name; the function and pins are as listed.

| Function | Pins |
|---|---|
| `i2c0` | 0/1, 8/9 |
| `i2c1` | 2/3, 10/11 |
| `i2c2` | 4/5, 12/13 |
| `i2c3` | 6/7, 14/15, 22/23 |
| `i2c4` | 34/35, 40/41 |
| `i2c5` | 44/45 |
| `i2c6` | 38/39 |
| `spi0` | CS 7/8, data 9/10/11; alternate CS 52/53 |
| `spi1` | 19/20/21 |
| `spi2` | 1/2/3 |
| `spi3` | 5/6/7 |
| `spi4` | 9/10/11 |
| `spi5` | 13/14/15 |
| `spi8` | 49/50/51 |
| `uart0` | TX/RX 14/15, CTS/RTS 16/17 |
| `uart1` | TX/RX 0/1, CTS/RTS 2/3 |
| `uart2` | TX/RX 4/5, CTS/RTS 6/7 |
| `uart3` | TX/RX 8/9, CTS/RTS 10/11 |
| `uart4` | TX/RX 12/13, CTS/RTS 14/15 |
| `sd0` | CLK 22, CMD 23, DAT 24–27 |
| `sd1` | CLK 28, CMD 29, DAT 30–33 |
| `i2s0`, `i2s1` | 18–21 |
| `pwm1` | 45 |
| `gpclk0` | 4 or 20 |
| `gpclk1` | 5, 18 or 21 |
| `vbus1` | 42/43 |
| `aaud` | 12/13 |

DPI groups cover many of pins 0–27 with 16-bit, 18-bit and 24-bit variants.
The exact pin order is in the device tree and should be read from there, not
reconstructed from this table.

The BCM2712 pinctrl groups include the boot SPI (`spi10`), the SDIO bus,
the UART and the HDMI/PMIC I2C groups. Their names follow the same pattern
in the SoC node.

## Initialisation sequence

The sequence below follows the BSD `rp1_gpio` driver and the RP1 datasheet.

1. **Release RP1.** The SoC drives `RP1_RUN` high through the
   `rp1_run_hog` on BCM2712 bank 2 line 2. RP1 must be enumerated before any
   RP1 GPIO register is valid.
2. **Map the three regions.** `IO_BANK` at `0x400d0000`, `SYS_RIO` at
   `0x400e0000`, `PADS_BANK` at `0x400f0000`, each 0xc000 bytes and each
   split into three 0x4000-byte banks.
3. **Build the pin table.** For each of the 54 lines, read `CTRL.FUNCSEL`
   and the bank's `RIO.OE` bit to report the current function and direction.
   Use `gpio-line-names` for the board names; do not infer names from the
   pin number.
4. **Configure an input.** Clear `FUNCSEL` and the `OUTOVER`/`OEOVER` fields,
   set `FUNCSEL = 5` (software GPIO), clear the pin's `OE` bit through the
   `SYS_RIO` clear alias, and set `PADS.IE`. Add pull-up, pull-down,
   Schmitt, drive and slew in the pad register as the board requires.
5. **Configure an output.** Do the same function-select and override work,
   then set the pin's `OE` bit through the `SYS_RIO` set alias and drive the
   initial level through `RIO.OUT`. Set `PADS.IE` if the pad must also be
   readable.
6. **Select an alternate function.** Write the required `FUNCSEL` value
   (0–8) and leave the RIO output and output-enable bits alone; the
   peripheral drives the pad. Configure the pad's pull, drive and slew for
   the peripheral.
7. **Configure interrupts.** Each pin's `STATUS` latches the eight interrupt
   events in bits 27:20. Clear a latched event by writing `CTRL.IRQRESET`.
   Enable the source in the top-level `INTR`/`PROC0_INTE`/`PROC1_INTE` or
   `PCIE_INTE` block. Use the TICKS block for debounce and filter timing.
8. **Apply board defaults.** Consumers claim their pin groups through the
   device tree: SDIO, BT UART, HDMI DDC, PMIC I2C, SPI, I2C, PWM and USB
   VBUS. `WL_ON` is then driven high and the rail waits 150 ms before the
   SDIO Wi-Fi device is used.

## Runtime operations

**Read a pin.** Read the bank's `RIO.IN_SYNC` at `+0x0c` for a synchronised
input, or `RIO.IN` at `+0x08` for the raw pad. `IN_SYNC` is two `clk_sys`
stages delayed; use it for normal GPIO input. Do not read the pad register
to get a level.

**Set a pin.** Use the `SYS_RIO` set or clear alias: write the pin's bit to
`RIO_SET.OUT` or `RIO_CLR.OUT`. Toggle with `RIO_XOR.OUT`. The aliases are
at bank base `+0x2000`, `+0x3000` and `+0x1000`; the direct read/write alias
is at `+0x0000`.

**Change direction.** Set or clear the pin's bit in `RIO.OE` through the set
or clear alias. The pin must already have `FUNCSEL = 5`; otherwise the
peripheral owns the pad and the RIO bit has no effect.

**Select a function.** Write `FUNCSEL` in `CTRL` (0–8 for ALT0–ALT8, 5 for
software GPIO, 31 for no connect). `OUTOVER` and `OEOVER` can force or invert
the output independently of the peripheral; keep them at 0 for normal
operation. A peripheral input may be selected on only one pin; selecting it
on several pins ORs the inputs.

**Configure the pad.** Each bank's first word is `VOLTAGE_SELECT`; pin N's
pad is at `(N + 1) * 4`. Set `IE` for inputs, `OD` for open drain, `PUE` or
`PDE` for pulls, `DRIVE` for 2/4/8/12 mA, `SCHMITT` for hysteresis and
`SLEWFAST` for fast edges.

**Interrupts.** A pin's `STATUS` holds the latched events. Clear them with
`CTRL.IRQRESET`. Enable the pin in `PROC0_INTE` (or `PROC1_INTE` /
`PCIE_INTE`) and read `PROC0_INTS` for the masked/forced result. Level
sources remain active while the pin holds the level; edge sources latch in
`STATUS` until `IRQRESET`. Use the TICKS block for debounce and filter
timing.

**gpiomem.** `gpiomem0` gives userspace a direct RP1 register view. It
bypasses the pinctrl ownership model, so a driver must not assume it can
safely share a pin with a userspace gpiomem client.

SoC lines use the separate `brcmstb-gpio` controllers; their register model
is not the RP1 one. Do not assume the RP1 header numbering matches the SoC
numbering.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| A pin reads all ones or floats | No `IE`, no pull, or not muxed to GPIO | Set `PADS.IE`, configure a pull, set `FUNCSEL = 5` |
| GPIO write has no effect | Pin owned by a peripheral or wrong bank | Read back `FUNCSEL` and `RIO.OE`; check the bank |
| Readback differs from write | Wrong alias or another master changed the pin | Use the set/clear alias and retry under the driver lock |
| Interrupt never fires | `INTE` not set, event not latched, or `IRQRESET` left set | Set `INTE`, clear `IRQRESET`, choose edge or level |
| Interrupt storm | Level source still asserted, or `IRQRESET` not written | Clear the latched event and service the source |
| Pad drives the wrong level | `OUTOVER` or `OEOVER` override active | Clear both override fields for peripheral control |
| Pad voltage wrong | `VOLTAGE_SELECT` set for the wrong bank | Reprogram the bank voltage-select word |
| RP1 GPIO unavailable | RP1 not enumerated | See `rp1-pcie.md` |
| SD card not detected | `SD_CDET_N` not muxed or wrong polarity | Check bank 2 line 5 and the active-low flag |
| Wi-Fi not detected | `WL_ON` not high or 150 ms not observed | Check bank 0 line 28 and the regulator delay |
| Fan does not spin | PWM1 not muxed to RP1 GPIO 45 | Check the `pwm1` group and PWM1 enable |

## Quirks and unknowns

- `quirk (observed)` — the RP1 controller has 54 lines in three banks, but
  only the first 28 are documented as the 40-pin header. Lines 28–53 are
  board functions.
- `quirk (observed)` — `RP1_RUN` is a hogged output on the SoC GPIO bank 2,
  not an RP1 line.
- `quirk (observed)` — each BCM2712 GPIO node is exposed as two Linux GPIO
  chips: bank 0 is 32 + 4 lines (`0x107d508500` and `0x107d508520`), bank 2
  is 15 + 6 lines (`0x107d517c00` and `0x107d517c20`). The bank-2 line-name
  list has 36 entries for 21 lines, so the upper names do not map onto those
  chips as listed.
- `quirk (observed)` — the SD card-detect line is active low; the SD power
  and IO-voltage lines are active high.
- `quirk (observed)` — `ETH_RST_N` is RP1 line 32, active low; the USB0 VBUS
  and over-current pins are RP1 lines 42 and 43; the fan PWM and tach are
  RP1 lines 45 and 29.
- `quirk (observed)` — the Goodix touch interrupt is RP1 GPIO 4, active low.
- `quirk (documented)` — the three RP1 GPIO interrupt outputs are the
  PROC0, PROC1 and PCIE destinations. Per-pin selection is in the matching
  `INTE` register; there is no one-to-one line per GPIO.
- `bench` — the runtime pinmux and pad state; the DT groups define the
  intended state, and a driver-mediated read is the safe way to confirm it.
- `bench` — the electrical drive strength, pull and slew settings the
  firmware leaves on each pin.

## Test plan

- The GPIO line names for RP1 and both SoC banks must match the tables.
- Read back `CTRL.FUNCSEL` and `RIO.OE` for every claimed pin and confirm the
  expected function and direction.
- Configure one pin as input with pull-up, one with pull-down, and confirm
  `IN_SYNC` follows the pad.
- Drive an output through set, clear and XOR, and confirm the pad with a
  meter or a loopback to another pin.
- Select each enabled peripheral function (I2C, SPI, UART, SDIO) and confirm
  a loopback or device response.
- Configure one edge interrupt and one level interrupt; confirm the event
  latches in `STATUS`, `IRQRESET` clears it, and the top-level `INTS` follows.
- Measure the effect of the four `DRIVE` settings and `SLEWFAST` on a test
  pad if the board exposes one.
- `WL_ON`, `BT_ON`, `SD_PWR_ON`, `SD_IOVDD_SEL` and `ETH_RST_N` must toggle
  under software control.
- `SD_CDET_N` must change with card insertion.
- The fan must respond to PWM1 channel 3, and `FAN_TACH` must produce a
  readable count.
- The touch controller must interrupt on RP1 GPIO 4.

Failure modes: an input that reads all ones (no `IE` or pull), an output
that does not move (`FUNCSEL` not 5), an interrupt that never latches
(`INTE` or `IRQRESET`), and a pin that changes state unexpectedly because
another function still owns it.

The minimum regression check is reading the line names, toggling one output
on each controller, and passing one interrupt through `IRQRESET`.

## Open questions

- The register offsets for function, pull, drive and slew are in RP1
  datasheet §3.1.4 and the BSD `rp1_gpio_var.h`. Which electrical settings
  the firmware leaves on each pin is a bench check.
- The three RP1 GPIO interrupts in the DT are the three top-level
  destinations (PROC0, PROC1, PCIE), not one line per GPIO. Individual
  pins are selected in `PROC0_INTE`/`PROC1_INTE`/`PCIE_INTE`.
- The bank-2 line-name list is longer than the 15+6 Linux chips; the upper
  names still need mapping confirmation.
- The datasheet documents 28 header GPIOs, while the controller has 54
  lines. They are the same controller; lines 28–53 are board functions.
- The runtime pinmux and pad state at capture are a bench read; the DT
  groups define the intended state.
