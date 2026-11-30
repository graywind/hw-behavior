# MMC/SD signal wiring on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- Pinebook Pro and RK3399 device trees (GPL-2.0): `sdmmc`, `sdio0`, `sdhci`,
  the card-detect and power pins.
- RenkuOS `design/sdio-wifi.md` (board facts from the running Debian install,
  2026-11-26).
- OpenBSD `sys/dev/fdt/rkgpio.c`, `rkpinctrl.c` (ISC) for the GPIO and pin
  mux details.
- RK3399 TRM V1.3 Part 2, Chapter 1 (SDMMC) for the card-detect and
  write-protect inputs.

Related: `mmc-dw-mshc-rk3399.md`, `gpio-rk3399.md`,
`wifi-ap6256.md`, `pmic-rk808.md`.

## Controllers and slots

The slot, pin and power values in this section are from the Pinebook/RK3399
device trees **[GPL]**; the RK3399 TRM and OpenBSD pinctrl are the independent
register references.

| Slot | Controller | Bus | Card detect | Write protect | Power |
|---|---|---|---|---|---|
| microSD | `sdmmc` `0xfe320000` | 4-bit | GPIO0 A7, active low | not wired | `vcc3v0_sd` (GPIO0 A1) |
| Wi-Fi | `sdio0` `0xfe310000` | 4-bit | none (non-removable) | none | pwrseq, GPIO0 B2 reset |
| eMMC | `sdhci` `0xfe330000` | 8-bit | none (non-removable) | none | board rails |

The eMMC is an Arasan SDHCI controller, not a dw-mshc; it is listed here only
to keep the slots distinct.

## SD card signals

The microSD slot carries:

- `SDMMC_CLK`, `SDMMC_CMD`, `SDMMC_DATA0..3`
- `SDMMC_CARD_DETECT` on GPIO0 A7 (global line 7), active low
- no write-protect switch (`disable-wp`)
- `vmmc` = `vcc3v0_sd` (3.0 V, GPIO0 A1, always-on)
- `vqmmc` = `vcc_sdio` (RK808 LDO4, 1.8-3.3 V)

The card-detect switch is **not** connected to the controller's `CDETECT`
input. The controller's own card-detect line is therefore not meaningful on
this board; use the GPIO. The device tree expresses this with `cd-gpios`.

The controller's `CDETECT` register still reads a value; it is not the slot
switch. Do not use it to decide whether a card is present.

### Card detect behaviour

- The GPIO is active low: a card pulls it low.
- The pin must be muxed to GPIO (function 0) and configured as an input with
  the pull the board specifies (the `cd-gpios` node has no explicit pinctrl;
  the default is adequate).
- A scan after power-on can assume a card may be present; later insertions
  are detected by the GPIO edge or by polling.
- Debounce the signal. The GPIO bank has a debounce register; the controller's
  `DEBNCE` register is for the controller's own (unused) CD input. A
  mechanical switch needs a few milliseconds.
- After a removal, the card must be deselected and the published device
  removed; a removal during a transfer can leave the controller in a busy
  state that needs the data-path reset from `mmc-dw-mshc-rk3399.md`.

### Write protect

There is no write-protect switch. `disable-wp` is set, and the driver should
not consult `WRTPRT`. Writes to the card are allowed whenever the card itself
is not read-only.

### Voltage

The slot's `vmmc` is a fixed 3.0 V regulator and is always on. The `vqmmc` is
the RK808 LDO4, which can be set to 1.8 V for the UHS (SDR50) mode. Changing
it is part of the CMD11 voltage switch in `mmc-dw-mshc-rk3399.md`; the card
must be idle, the controller clock stopped, and the rail stable before the
switch.

The device tree only claims SDR50 on this slot. The 1.8 V switch is optional
for the first bring-up; default and high speed work at 3.3 V.

## Wi-Fi slot

The Wi-Fi module is soldered and non-removable:

- `bus-width = 4`
- no `cd-gpios`, no write protect
- `mmc-pwrseq` on GPIO0 B2 (line 10), active low reset
- 32 kHz clock from the RK808
- no `vmmc`/`vqmmc` properties; the module's supply is a board rail

There is no insertion event. The SDIO host scans after the power sequence
completes, not on a card-detect edge. See `wifi-ap6256.md`.

## eMMC slot

The eMMC is non-removable and 8-bit, with HS200 at 1.8 V. It is on the Arasan
SDHCI controller, not the dw-mshc, and has no card detect or write protect.
This document does not cover it beyond that distinction.

## Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-26, on this board: with the SD card
inserted, GPIO0 A7 reads low and the pinctrl shows an internal pull-up on that
input; the controller's own `CDETECT` is not used. The SD card runs at 25 MHz
legacy, 4-bit, 3.3 V in the reference. There is no write-protect signal.

A second look (2026-11-27) with the slot empty confirms the complement: GPIO0
A7 (`cd`, active low) reads high, `mmc1` is powered off with a 0 Hz card clock,
and the gpio debugfs lists the line as an input with an enabled interrupt. The
device tree has no `debounce-delay-ms` property and no `wp-gpios`; the card
detect is handled as a plain GPIO interrupt with whatever debounce the driver
adds in software.

## Test plan

1. **Card present/absent.** Read GPIO0 A7 with the card inserted and removed.
   Success: low with a card, high without.
2. **Scan.** Boot with a card inserted; the controller scans and publishes the
   card. Boot without one; it does not.
3. **Insertion.** Insert a card after boot; the GPIO edge (or the poll) starts
   a scan and the card appears.
4. **Removal.** Remove the card; the device is unpublished, and a removal
   during a transfer is recovered by the data-path reset.
5. **Write protect.** Confirm there is no WP signal and that writes are
   allowed.
6. **Wi-Fi.** With no card-detect line, confirm the SDIO scan starts after the
   pwrseq releases reset and the 32 kHz clock runs.

## Quirks and unknowns

- **quirk (observed):** the SD slot's card detect is a GPIO, not the
  controller input; `CDETECT` is not the slot switch.
- **quirk (observed):** there is no write-protect switch on the SD slot.
- **quirk (observed):** the Wi-Fi slot is non-removable and has no card-detect
  line.
- **unknown:** the exact GPIO debounce value the board needs; it depends on
  the switch.
- **unknown:** whether the SD card-detect GPIO has an external pull; the
  device tree does not specify one.
- **unknown:** the controller's `CDETECT` value with the slot empty and with a
  card inserted; it is not wired, so it may be constant.

## Open questions

1. What debounce interval does the SD switch need? The device tree sets none,
   and the reference detects insertion reliably with software debounce only, so
   start with a few milliseconds and extend if inserts are missed or double
   reported.
2. Is the card-detect GPIO pulled externally, or does the SoC pull apply? The
   pinctrl shows the SoC's internal pull-up enabled and the line reads high
   with the slot empty; an external resistor cannot be distinguished from
   software.
3. Does the board route the SD write-protect pin anywhere? The device tree sets
   `disable-wp` and has no `wp-gpios`; the schematic routing is still the only
   way to confirm.
4. What does `CDETECT` read on this board, and is it stable? It is not the slot
   switch and the reference never interprets it; treat it as constant and do
   not depend on it.
