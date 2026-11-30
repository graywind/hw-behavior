# SD and SDIO on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 SDHCI)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of the live device
  tree, `dmesg`, `/sys/kernel/debug/mmc0`, `/sys/kernel/debug/mmc1`,
  `/sys/class/mmc_host`, `/sys/bus/sdio`, `/proc/iomem` and sysfs.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. SDHCI, regulator,
  GPIO, clock and interrupt values only.
- SD Host Controller Simplified Specification, Part A2 v4.20 (SD
  Association): SDHCI register model, ADMA and UHS.
- FreeBSD `sys/dev/sdhci/sdhci.c`; NetBSD/OpenBSD `sys/dev/sdmmc/sdhc.c`
  and `sdhcreg.h` (BSD-2/BSD-3): generic SDHCI and ADMA2 behaviour.
- RP1 Peripherals datasheet RP-008370-DS-1 §4 (CC BY-ND 4.0): RP1 SDIO
  controller base addresses, which are disabled on this board.
- Linux mainline `drivers/mmc/host/sdhci-brcmstb.c` and the BCM2712 device
  tree (GPL-2.0), facts only, marked [GPL].
- Source hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `rp1-gpio-pinctrl.md`,
`bcm2712-clocks-power.md`, `wifi-cyw43455.md`.

## Hardware overview

Both storage controllers are in BCM2712, not RP1. `mmc0` is the microSD
slot; `mmc1` is the non-removable SDIO link to the CYW43455 Wi-Fi/Bluetooth
module. RP1 also contains two MMC controllers, but both are disabled on this
board.

| Controller | CPU window | Driver | Device | IRQ (DT SPI) | IRQ (Linux) |
|---|---|---|---|---|---|
| `mmc0` | `0x1000fff000` | `sdhci-brcmstb` | microSD slot | 273 | 305 |
| `mmc1` | `0x1001100000` | `sdhci-brcmstb` | CYW43455 SDIO | 274 | 306 |

The BCM2712 addresses, IRQs and SDHCI properties above come from the Linux
device tree and are `[GPL]` facts. The `caps`, `ios` and SDIO IDs are
observed.

Both use the fixed `emmc2-clock` at 200 MHz.

## SDHCI register model

BCM2712's controller follows the SD Host Controller Simplified
Specification. The register offsets used by a driver:

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `DMA_ADDRESS` | SDMA system address |
| `0x04` | `BLOCK_SIZE` | Block size and, on some versions, block count |
| `0x06` | `BLOCK_COUNT` | 16-bit block count |
| `0x08` | `ARGUMENT` | Command argument |
| `0x0c` | `TRANSFER_MODE` | DMA enable, block count enable, read/write, multi/single |
| `0x0e` | `COMMAND` | Command index, response type, data-present, CRC/index checks |
| `0x10`–`0x1f` | `RESPONSE` | Response registers |
| `0x20` | `BUFFER` | PIO data port |
| `0x24` | `PRESENT_STATE` | Command/data line state, card inserted, DMA active |
| `0x28` | `HOST_CONTROL` | Bus width, high-speed, DMA select |
| `0x29` | `POWER_CONTROL` | Bus voltage and power on |
| `0x2c` | `CLOCK_CONTROL` | Clock divider, internal clock enable/stable, card clock enable |
| `0x2e` | `TIMEOUT_CONTROL` | Data timeout counter |
| `0x2f` | `SOFTWARE_RESET` | Reset all, command line or data line |
| `0x30` | `NORMAL_INT_STATUS` | Command complete, transfer complete, buffer events |
| `0x32` | `ERROR_INT_STATUS` | Command/data CRC, timeout, end-bit, index, ADMA errors |
| `0x34`/`0x36` | `NORMAL/ERROR_INT_ENABLE` | Status enable |
| `0x38` | `SIGNAL_ENABLE` | Interrupt signal enable |
| `0x3a` | `STATUS` | Error interrupt summary |
| `0x3e` | `HOST_CONTROL2` | UHS mode, 1.8 V signalling, execute tuning |
| `0x40`/`0x44` | `CAPABILITIES`/`CAPABILITIES2` | Supported voltages, bus widths, DMA, UHS, retuning |
| `0x54` | `ADMA_ERROR` | ADMA state and failing descriptor |
| `0x58`/`0x5c` | `ADMA_ADDRESS_LO/HI` | ADMA descriptor table address |
| `0xfc` | `SLOT_INT_STATUS` | Slot interrupt summary |

The BCM2712 controller uses ADMA 64-bit on this board, matching the Linux
`sdhci-brcmstb` probe message. The block size, block count, transfer mode,
command and response fields are the standard SDHCI ones; do not reuse the
RP1 MMC register layout.

### ADMA2 descriptors

BCM2712 uses the 64-bit ADMA2 descriptor:

| Offset | Field | Meaning |
|---|---|---|
| 0 | `attribute` | Valid, end, interrupt and action bits |
| 2 | `length` | Transfer length, 16 bits |
| 4 | `address` | Low 32 bits of the data buffer |
| 8 | `address_hi` | High 32 bits |

The 32-bit form is the same without `address_hi` and is 8 bytes long.
Attribute bits: bit 0 `VALID`, bit 1 `END`, bit 2 `INT`, bits 5:4 `ACT`
(0 = NOP, 2 = transfer, 3 = link). The last data descriptor sets `VALID`,
`ACT = transfer` and `END`; a zero attribute terminates the table. Write the
table's physical address to `ADMA_ADDRESS_LO/HI` and select ADMA2 in
`HOST_CONTROL`.

## SD slot (`mmc0`)

| Property | Value |
|---|---|
| Compatible | `brcm,bcm2712-sdhci`, `brcm,sdhci-brcmstb` |
| Registers | host `0x260`, cfg `0x200` |
| Bus width | 4 bits |
| UHS modes | SDR50, SDR104, DDR50 |
| CQE | yes |
| `caps` | `0x411c082f` |
| `caps2` | `0x01820000` |
| `vmmc` | `vcc-sd`, BCM2712 GPIO 4 (`SD_PWR_ON`), active high |
| `vqmmc` | `vdd-sd-io`, BCM2712 GPIO 3 (`SD_IOVDD_SEL`) |
| Card detect | BCM2712 GPIO 5 (`SD_CDET_N`), active low |
| State at capture | clock 0 Hz, power off, no card |

`vdd-sd-io` switches between 1.8 V and 3.3 V: GPIO high selects 1.8 V, low
selects 3.3 V, with a 5 ms settling time. The card-detect line is active low
and is described by `cd-gpios` in the device tree.

## SDIO link (`mmc1`)

| Property | Value |
|---|---|
| Compatible | `brcm,bcm2712-sdhci` |
| Registers | host `0x260`, cfg `0x200` |
| Non-removable | yes |
| Bus width | 4 bits |
| Timing | UHS-I DDR50 |
| Clock | 50 MHz actual |
| Signal voltage | 1.8 V |
| VDD | 3.3–3.4 V |
| CQE | yes |
| `caps` | `0x4110090f` |
| `caps2` | `0x01820000` |
| `vmmc` | `wl-on-regulator`, BCM2712 GPIO 28 (`WL_ON`), 150 ms startup |

The card enumerates as SDIO vendor `0x02d0`, device `0x4345`, revision 0.0,
RCA 1, OCR `0x00300000`, with three functions. Function 1 binds
`brcmfmac`; the other two functions are present but not network interfaces.

At capture `err_state` was 1 and `err_stats` showed two command timeouts.
The link was otherwise up.

## RP1 MMC

| Node | RP1-local | CPU address | Status |
|---|---|---|---|
| `mmc@180000` | `0x40180000` | `0x1f00180000` | disabled |
| `mmc@184000` | `0x40184000` | `0x1f00184000` | disabled |

Both are `raspberrypi,rp1-dwcmshc` with 4-bit buses and RP1 `sdio_clk0` /
`sdio_clk1` sources. They are not wired to the SD slot or the Wi-Fi module
on this board.

## Initialisation sequence

The sequence below follows the SD Host Controller specification and the BSD
SDHCI drivers.

1. **Reset the controller.** Write `SOFTWARE_RESET.ALL`, wait for it to
   clear, then set `TIMEOUT_CONTROL` for the maximum data timeout.
2. **Set the bus power.** `POWER_CONTROL` selects 3.3 V or 1.8 V, then
   asserts `BUS_POWER`. Poll until the power bit reads back; the BSD drivers
   allow up to about 2 ms.
3. **Set the card clock.** Disable the card clock, program the divider,
   enable the internal clock, wait up to 10 ms for `INTERNAL_CLOCK_STABLE`,
   then enable the card clock.
4. **Set the bus width and mode.** Program 1-bit, 4-bit or 8-bit in
   `HOST_CONTROL`. For UHS, set the mode in `HOST_CONTROL2` and switch the
   signalling voltage to 1.8 V; the card must already be at the matching
   voltage.
5. **Enable interrupts.** Set the command-complete, transfer-complete,
   buffer, DMA, response and error bits in the normal and error enable
   registers, then mirror them in `SIGNAL_ENABLE`.
6. **Card detect.** `mmc0` uses the active-low `SD_CDET_N` on BCM2712 GPIO 5
   and the `vcc-sd` / `vdd-sd-io` rails on GPIO 4/3. `mmc1` is
   non-removable and uses `wl-on-regulator` on GPIO 28 with its 150 ms
   startup delay.
7. **Start a data transfer.** Program block size, block count, argument and
   `TRANSFER_MODE` (DMA enable, block-count enable, read/write, multi/single
   block). For ADMA2, build the descriptor table, write its address to
   `ADMA_ADDRESS_LO/HI`, and select ADMA2 in `HOST_CONTROL`. Write the
   command register last; the command byte write starts the transfer.
8. **Complete and check.** Wait for `NORMAL_INT_STATUS` transfer complete
   and `ERROR_INT_STATUS` clear. Read the response registers and any
   remaining data. For SDIO, enable the function and use CMD52/CMD53.
9. **Tune if required.** For SDR104/SDR50, run the execute-tuning sequence
   and check the tuning error bit before using the card.

Observed order: `emmc2-clock` is available at 200 MHz; `mmc0` powers the SD
rails and reads the card-detect line; `mmc1` powers `wl-on-regulator` and
enumerates the CYW43455; `brcmfmac` then downloads firmware and creates
`wld0`.

## Runtime operations

**Command path.** Write `ARGUMENT`, then `COMMAND` with the command index,
response type (R1/R1b/R2/R3/R5/R6/R7), data-present and CRC/index-check
flags. Wait for `NORMAL_INT_STATUS.COMMAND_COMPLETE`; on a response error,
read `ERROR_INT_STATUS` before issuing the next command.

**Data path.** Program `BLOCK_SIZE`, `BLOCK_COUNT`, `ARGUMENT` and
`TRANSFER_MODE`; build the ADMA2 table for DMA or select PIO; write
`ADMA_ADDRESS_LO/HI` for ADMA2; write the command register last. Wait for
`TRANSFER_COMPLETE` and `DMA_END`, and check `ERROR_INT_STATUS` for data
CRC, timeout, end-bit and ADMA errors.

**Card detect and power.** `mmc0` uses active-low `SD_CDET_N` on BCM2712
GPIO 5. On insertion, enable `vcc-sd`, select `vdd-sd-io`, and reinitialise
the bus. On removal, stop the clock and remove power. `mmc1` is
non-removable and stays powered while the radio is in use.

**UHS.** Switching to 1.8 V requires the card to acknowledge the voltage
switch first. Run execute-tuning for SDR50/SDR104 and require the tuning
error bit to be clear before transferring data.

**SDIO.** Enable the function, read the CIS, program the function block
size, and use CMD52 for single-byte and CMD53 for block transfers. Function
1 of the CYW43455 is the WLAN backplane; function 2 carries the data path.
Route the SDIO interrupt through the controller's normal interrupt status.

**CQE.** Both controllers advertise command queuing. If the CQE
configuration or task queue fails, fall back to the non-CQE path rather
than retrying the same command forever.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| No card detected | `SD_CDET_N` wrong or `vcc-sd` not enabled | Check GPIO 5 and GPIO 4 |
| Card enumeration fails | `vdd-sd-io` at the wrong voltage or tuning failed | Re-select the voltage and retry tuning |
| Command timeout | Bus clock, signal integrity or card fault | Reset the command line and retry |
| Command CRC / index / end-bit error | Response corrupted or wrong command | Reset the command line, reissue |
| Data timeout | Card did not complete the transfer | Reset the data line, retry at a lower clock |
| Data CRC / end-bit error | Data corrupted | Reset the data line, retry |
| ADMA error | Descriptor table malformed or address invalid | Read `ADMA_ERROR`, rebuild the table |
| ACMD12 error | Auto-CMD12 failed | Disable auto-CMD12 and retry |
| Bus power failed | `POWER_CONTROL.BUS_POWER` did not read back | Re-program power, check the rail |
| Tuning error | UHS tuning failed | Retry tuning; fall back to a lower speed |
| Card removed mid-transfer | Card detect changed | Abort, stop the clock, remove power |
| SDIO function not enabled | `wl-on-regulator` not up or 150 ms not observed | Check GPIO 28 and the delay |
| Firmware download fails | SDIO transfer error or wrong firmware | Reset `mmc1` and retry the download |
| CQE errors | Command queue misconfiguration | Fall back to non-CQE operation |

`mmc1` showed two command timeouts at capture; treat a low but non-zero
timeout count as normal for this module until a failure threshold is
established.

## Quirks and unknowns

- `quirk (observed)` — both the SD slot and the Wi-Fi SDIO link are BCM2712
  SDHCI controllers; RP1's MMC controllers are disabled.
- `quirk (observed)` — the SD IO voltage is controlled by GPIO 3, and the SD
  power by GPIO 4; the card detect is GPIO 5, active low.
- `quirk (observed)` — `mmc1` is fixed at 50 MHz, 4-bit DDR50, 1.8 V
  signalling.
- `bench` — the SDHCI register map and ADMA2 are documented; FIFO depths and
  the CQE descriptor layout still need a driver/datasheet check.
- `bench` — whether SDR104 is reachable on this board's SD slot; no card was
  inserted at capture.
- `bench` — the exact SDIO function-interrupt enable sequence; the path is
  the SDHCI normal interrupt, with no separate GPIO in the DT.
- `bench` — the cause of the two `mmc1` command timeouts; needs a longer run
  or a scope.

## Test plan

- Insert an SD card and confirm detection, enumeration, identification and
  block I/O.
- Exercise 1-bit, 4-bit and (where supported) 8-bit modes.
- Exercise UHS SDR50/SDR104 and verify the selected timing and tuning.
- Verify `vdd-sd-io` switches to 1.8 V for UHS and back to 3.3 V.
- Run ADMA2 64-bit with a multi-descriptor transfer and confirm the `END`
  attribute and `ADMA_ADDRESS_HI` are handled.
- Remove and reinsert the card during idle and during a transfer; confirm
  the controller recovers.
- Confirm the SDIO card enumerates with three functions and `brcmfmac`
  binds function 1.
- Run a sustained SD write and an SDIO firmware reload without command
  timeouts beyond the observed baseline.
- Inject a bad command index and confirm the command-error path resets the
  command line without hanging.

Failure modes: no card but `PRESENT_STATE` says inserted (wrong `CDET`
polarity), enumeration but no data (clock or bus width), a transfer that
never completes (missing `DMA_END`/`TRANSFER_COMPLETE`), and a tuning
failure that still allows a transfer at the wrong speed.

The minimum regression check is SD card block I/O and SDIO enumeration with
`wld0` creation.

## Open questions

- The controller follows the SD Host Controller Simplified Specification
  v4.20; the BCM2712 glue is visible only in the Linux `sdhci-brcmstb`
  driver (GPL facts).
- The actual maximum SD mode needs a known-good card and a bench test; the
  DT advertises SDR50, SDR104 and DDR50.
- SDIO function 1 interrupts are delivered through the SDHCI controller's
  normal interrupt path; the DT describes no separate GPIO. The exact
  function-interrupt enable sequence is still a bench check.
- The two `mmc1` command timeouts need a scope or a longer run to decide
  whether they are startup artefacts or signal integrity.
