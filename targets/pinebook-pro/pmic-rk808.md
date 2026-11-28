# RK808 PMIC on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- OpenBSD current: `sys/dev/fdt/rkpmic.c`, `sys/dev/fdt/rkiic.c` (ISC).
  The regulator voltage-select registers and voltage tables, the RTC and the
  RK808 clock-output register.
- Rockchip RK808 Datasheet Rev 1.6 (2019-08): the register summary, the
  enable registers, the interrupt/mask registers and the clock-output
  register.
- Linux mainline: `include/linux/mfd/rk808.h`,
  `drivers/regulator/rk808-regulator.c`, and the RK3399/Pinebook Pro device
  trees (GPL-2.0). Reference only; facts that rest on this code are marked
  **[GPL]**.
- Observation: Pinebook Pro Debian 6.12, 2026-11-26 (`i2c0` at 400 kHz, PMIC
  at `0x1b`); RenkuOS device-tree use of `vcc_sdio` for the SD card.

Related: `mmc-dw-mshc-rk3399.md`, `wifi-ap6256.md`, `gpio-rk3399.md`.

## Hardware overview

The RK808 is the board's main PMIC. It sits on I2C0 at address `0x1b`:

| Property | Value |
|---|---|
| Bus | `i2c0` at `0xff3c0000`, IRQ 57, 400 kHz |
| Address | `0x1b` |
| Interrupt | GPIO3 line 10, active low |
| Inputs | `vcc_sysin` for most rails, `vcc3v3_sys` for two |
| Clock outputs | `xin32k`, `rk808-clkout2` (32.768 kHz) |
| Regulators | DCDC1-4, LDO1-8, two switches |

The PMIC is the source of the SoC's core, DDR, 1.8 V and 3.0/3.3 V rails. It
also supplies the 32 kHz clock the Wi-Fi and Bluetooth modules use. The
firmware configures the rails before the OS starts; the OS normally only reads
them and changes the few rails whose consumers need it.

## Rails

The Pinebook Pro device tree assigns these rails **[GPL]**:

| Rail | Regulator | Range | Consumer |
|---|---|---|---|
| `vdd_center` | DCDC1 | 0.75-1.35 V, 12.5 mV steps | RK3399 center logic |
| `vdd_cpu_l` | DCDC2 | 0.75-1.35 V, 12.5 mV steps | little CPU cluster |
| `vcc_ddr` | DCDC3 | fixed | DDR |
| `vcc_1v8` | DCDC4 | 1.8-3.3 V, 100 mV steps | 1.8 V logic, Wi-Fi |
| LDO1 | LDO1 | 1.8-3.4 V | unused on this board |
| LDO2 | LDO2 | 1.8-3.4 V | unused |
| `vcc1v8_pmupll` | LDO3 | 0.8-2.0 V special table | PMU/PLL 1.8 V |
| `vcc_sdio` | LDO4 | 1.8-3.4 V, 100 mV steps | SD I/O and Wi-Fi I/O |
| `vcca3v0_codec` | LDO5 | 1.8-3.4 V | audio codec 3.0 V |
| `vcc_1v5` | LDO6 | 0.8-2.5 V | 1.5 V logic |
| `vcca1v8_codec` | LDO7 | 0.8-2.5 V | audio codec 1.8 V |
| `vcc_3v0` | LDO8 | 1.8-3.4 V | 3.0 V peripherals |

Most rails are `regulator-always-on` and `regulator-boot-on`; the firmware
leaves them enabled. `vcc_sdio` is the one a driver may legitimately change:
the SD card's UHS voltage switch sets it to 1.8 V before CMD11 (see
`mmc-dw-mshc-rk3399.md`).

## I2C access

The PMIC is a register file on I2C0 at 7-bit address `0x1b`, with the
SYR827/SYR828 bucks on the same bus at `0x40`/`0x41`. A transaction is a
register address byte followed by one or more data bytes; reads use a repeated
start. The controller is the standard DesignWare I2C at `0xff3c0000`, clocked
from the PMUCRU; see `gpio-rk3399.md` for the pin mux.

Do not access the PMIC while another driver is in the middle of a regulator
transaction. A failed read is usually a bus/pin-mux problem, not a PMIC
problem.

## Voltage select registers

The RK808 voltage-select registers, with the voltage tables **[BSD]**:

| Regulator | Register | Field | Voltage table |
|---|---|---|---|
| DCDC1 (BUCK1) | `0x2f` | bits 5:0 | 0.7125 V + 12.5 mV x n, n = 0-63 |
| DCDC2 (BUCK2) | `0x33` | bits 5:0 | same |
| DCDC3 (BUCK3) | `0x36` config only | no ON_VSEL register | fixed DDR rail |
| DCDC4 (BUCK4) | `0x38` | bits 3:0 | 1.8 V + 100 mV x n, n = 0-15 |
| LDO1 | `0x3b` | bits 4:0 | 1.8 V + 100 mV x n, n = 0-16 |
| LDO2 | `0x3d` | bits 4:0 | same |
| LDO3 | `0x3f` | bits 3:0 | 0.8-2.0 V linear, plus 2.2 V and 2.5 V entries |
| LDO4 | `0x41` | bits 4:0 | 1.8 V + 100 mV x n |
| LDO5 | `0x43` | bits 4:0 | 1.8 V + 100 mV x n |
| LDO6 | `0x45` | bits 4:0 | 0.8 V + 100 mV x n, n = 0-17 |
| LDO7 | `0x47` | bits 4:0 | same |
| LDO8 | `0x49` | bits 4:0 | 1.8 V + 100 mV x n |

The enable bits are separate from the voltage selects:

| Register | Bits |
|---|---|
| `0x23` DCDC_EN | 0-3 = BUCK1-4 enable; 5-6 = SWITCH1/2 enable |
| `0x24` LDO_EN | 0-7 = LDO1-8 enable |
| `0x25` SLEEP_SET_OFF1 | 0-3 = BUCK1-4 off in sleep; 5-6 = SWITCH1/2 |
| `0x26` SLEEP_SET_OFF2 | LDO1-8 off in sleep |

A voltage write does not enable a rail. Do not disable a rail the SoC is
using.

## RTC and power key

The RK808 contains the board's RTC and the power-key logic:

| Register | Name | Purpose |
|---|---|---|
| `0x00`-`0x06` | seconds, minutes, hours, days, months, years, weeks | RTC (BCD) |
| `0x08`-`0x0d` | alarm seconds, minutes, hours, days, months, years | RTC alarm |
| `0x10` | RTC control | bit 0 stops the RTC; bit 6 latches the time; bit 7 selects the shadowed read |
| `0x11` | RTC status | bit 7 is power-up |
| `0x12` | RTC interrupt | RTC alarm/period enables |
| `0x13`-`0x14` | RTC compensation LSB/MSB | 32 kHz trim |
| `0x20` | clock output | bit 0 enables `rk808-clkout2` |
| `0x4b` | device control | bit 3 is device-off reset |

The RTC registers are BCD. The power key and the PMIC interrupt arrive on
GPIO3 line 10, active low (`IO_POL` bit 0 defaults to 0).

The RK808's own interrupt registers:

| Register | Bits |
|---|---|
| `0x4c` INT_STS_REG1 | 0 VOUT_LO, 1 VB_LO, 2 PWRON, 3 PWRON_LP, 4 HOTDIE, 5 RTC_ALARM, 6 RTC_PERIOD; write 1 to clear |
| `0x4d` INT_STS_MSK_REG1 | one mask bit per status bit; 1 = masked |
| `0x4e` INT_STS_REG2 | 0 PLUG_IN, 1 PLUG_OUT; write 1 to clear |
| `0x4f` INT_STS_MSK_REG2 | one mask bit per status bit; 1 = masked |
| `0x50` IO_POL | bit 0 INT polarity (0 low, 1 high); bits 1/2 DVS1/2 polarity |

The interrupt line is level-sensitive; the handler reads the status, services
the cause, and writes 1 back to clear. The mask registers default to 0 (all
interrupts unmasked) on a reset, but the firmware may have changed them.

## 32 kHz clock

The PMIC provides two 32.768 kHz outputs:

- `xin32k` (`CLK32KOUT1`): the always-on reference; no enable bit.
- `rk808-clkout2` (`CLK32KOUT2`): the switched output used by the
  Wi-Fi/Bluetooth power sequence (`clocks = <&rk808 1>` in the `sdio-pwrseq`
  node).

Enable `rk808-clkout2` by setting bit 0 of register `0x20`. The module expects
this clock before it finishes initialization (see `wifi-ap6256.md`). The clock
continues while the PMIC has its reference supply; a full PMIC power-down stops
it.

## Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-26, via the PMIC's regmap debugfs. The
registers below are Linux's running state:

| Register | Value | Meaning |
|---|---|---|
| `0x20` | `0x01` | `CLK32KOUT2_EN` set |
| `0x23` | `0x6f` | BUCK1-4 and SWITCH1/2 enabled |
| `0x24` | `0xfc` | LDO3-8 enabled; LDO1/2 off |
| `0x25` | `0x63` | BUCK1/2 and SWITCH1/2 off in sleep |
| `0x2f` | `0x0f` | BUCK1 = 0.9 V (vdd_center) |
| `0x33` | `0x11` | BUCK2 = 0.925 V (vdd_cpu_l) |
| `0x38` | `0x00` | BUCK4 = 1.8 V (vcc_1v8) |
| `0x3f` | `0x0a` | LDO3 = 1.8 V (vcc1v8_pmupll) |
| `0x41` | `0x0c` | LDO4 = 3.0 V (vcc_sdio) |
| `0x43` | `0x0c` | LDO5 = 3.0 V (vcca3v0_codec) |
| `0x45` | `0x07` | LDO6 = 1.5 V (vcc_1v5) |
| `0x47` | `0x0a` | LDO7 = 1.8 V (vcca1v8_codec) |
| `0x49` | `0x0c` | LDO8 = 3.0 V (vcc_3v0) |
| `0x4c` | `0x00` | no pending interrupt |
| `0x4d` | `0x5f` | all interrupts except RTC_ALARM masked |
| `0x4e` | `0x00` | no pending interrupt |
| `0x4f` | `0x03` | both plug interrupts masked |
| `0x50` | `0x06` | INT active low; DVS1/2 high |

The regulator summary confirms `vcc_sdio` at 3.0 V (not the 1.8 V UHS value),
`vcc_1v8` at 1.8 V, `vcc3v3_panel` at 3.3 V, and the 5 V USB rails at 5 V.

A direct register read over `/dev/i2c-0` (2026-11-27, address `0x1b`) returns
the same mask values: `0x4d` = `0x5f` and `0x4f` = `0x03`, with `0x4c`/`0x4e`
clear. The mainline PMIC driver does not program these masks at probe
**[GPL]**, so the values are most likely the firmware/OTP defaults; treating
them as firmware state is the safe reading. The same read shows the RTC
counting in UTC and no alarm set.

The power key is delivered as `gpio-key-power` on GPIO0 A5 (line 5, active
low) and is exposed as a wakeup source. The PMIC's own `PWRON` status bit is
masked in `0x4d`, and `/proc/interrupts` shows no PMIC power-key interrupt, so
under Debian the key path is the SoC GPIO, not the PMIC interrupt.

## Power sequencing

The board's power tree is:

    DC input -> vcc_sysin / vcc3v3_sys -> RK808 rails -> SoC and peripherals

The RK808 is the first PMIC to come up; it supplies the PMU and the always-on
rails. The 5 V USB and panel rails are separate fixed regulators or switched
from the system supply (see the USB and display documents). The PMIC does not
switch those.

At boot, the firmware sets the CPU, DDR and 1.8 V rails and leaves the
always-on rails enabled. The OS should:

1. Read the voltage-select registers and the enable state, not assume them.
2. Change only the rails whose consumers ask (the SD I/O rail for UHS, the
   codec rails if audio needs them).
3. Never change a CPU/DDR/PMU rail while the SoC is running.
4. After a change, read the register back and, for a rail with a consumer,
   verify the consumer still works.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| PMIC not responding on I2C | I2C0 clock or pin mux off, or wrong address | I2C transaction, pinctrl, `0x1b` |
| rail voltage wrong | wrong voltage table entry or wrong register | read back the select field |
| rail drops when a consumer starts | rail disabled or current limit | enable bits, supply |
| RTC does not advance | RTC stop bit set, or the PMIC lost its reference | `0x10` bit 0, supply |
| Wi-Fi firmware dies early | `rk808-clkout2` off | `0x20` bit 0 |
| PMIC interrupt storms | status not cleared | PMIC status registers, GPIO3 line 10 |

## Quirks and unknowns

- **quirk (datasheet):** the RK808 voltage tables are not linear across the
  whole range; LDO3 has two non-linear entries above 2.0 V. Use the table, not
  a formula.
- **quirk (datasheet):** the enable bits are separate from the voltage-select
  bits. A voltage write does not enable a rail.
- **quirk (datasheet):** the interrupt line defaults to active low; the board
  wires it that way.
- **observed (Debian):** `CLK32KOUT2` is enabled (`0x20` = `0x01`), the
  interrupt masks are `0x5f`/`0x03`, and `IO_POL` selects active-low INT.
- **unknown:** whether the power key is meant to wake through the PMIC or the
  SoC's PMU, and what debounce/wake configuration the firmware leaves.

## Test plan

1. **I2C identity.** Read the RTC seconds register and the DCDC1 select
   register over I2C0. Success: plausible BCD and a voltage index consistent
   with the rail.
2. **Rail readback.** Read every voltage-select register and convert with the
   table. Compare with the device-tree ranges. Success: all rails are inside
   their declared range.
3. **SD I/O switch.** Read `vcc_sdio`, set it to the 1.8 V index, read it back,
   and run the SD UHS switch. Restore 3.3 V if the switch fails.
4. **32 kHz.** Enable `rk808-clkout2` and confirm the Wi-Fi module sees it
   (the module's power sequence completes).
5. **RTC.** Read the time twice a few seconds apart; it advances.
6. **Regression minimum.** Read the rails, read the RTC, enable the 32 kHz
   output. That covers the I2C path, the voltage tables and the clock output.

## Open questions

1. Does the power key wake through the PMIC or the SoC's PMU, and with what
   debounce and mask? Under Debian it wakes as the GPIO key on GPIO0 A5; the
   PMIC `PWRON` interrupt is masked, so there is no PMIC-side debounce to read.
   Whether the key is also wired to the PMIC's `PWRON` input is a schematic
   question.
2. What is the PMIC's power-key long-press timing on this board? Not exposed in
   any register this driver reads; it is an OTP/board setting.
3. ~~Does the firmware leave the interrupt masks at `0x5f`/`0x03`?~~ Closed as
   far as software can tell: the masks read `0x5f`/`0x03` on a direct
   `/dev/i2c-0` read, and the reference driver does not program them, so they
   are firmware/OTP state rather than Linux state.
