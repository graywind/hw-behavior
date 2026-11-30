# I2C, SPI, UART, PWM and ADC on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (RP1 peripherals + BCM2712 SoC blocks)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of the live device
  tree, `dmesg`, `/proc/iomem`, `/proc/interrupts`, sysfs and the driver
  binding list.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. Node, clock, pin and
  interrupt values only.
- RP1 Peripherals datasheet RP-008370-DS-1 §3.2, §3.4–3.6 and §3.8
  (CC BY-ND 4.0): UART, PWM, I2C, SPI, I2S and TICKS base addresses,
  register lists and clocking.
- NetBSD `sys/dev/ic/dwiic.c` and OpenBSD `sys/dev/ic/dwiic.c` /
  `dwiicreg.h` (BSD/ISC): DesignWare I2C register model and transfer
  sequence.
- FreeBSD `sys/dev/uart/uart_dev_pl011.c` and NetBSD
  `sys/arch/evbarm/dev/plcom.c` / `plcomreg.h` (BSD-2/BSD-3): PL011
  register model and bring-up.
- ARM PrimeCell UART (PL011) TRM, ARM DDI 0183, is the register-model
  pointer.
- Linux mainline `drivers/spi/spi-dw*` (GPL-2.0) is the only DesignWare SPI
  reference in the available sources; its facts are marked `[GPL]`. The
  Linux DesignWare I2C and RP1 PWM drivers are also `[GPL]`.
- Source hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `rp1-pcie.md`, `rp1-gpio-pinctrl.md`,
`bcm2712-clocks-power.md`.

## Hardware overview

Most serial buses live in RP1: seven DesignWare I2C controllers, up to nine
DesignWare APB SSI SPI controllers, six PL011 AXI UARTs, two PWM channels, a
PIO block and a 3.3 V-referenced ADC. The BCM2712 keeps a small set of its
own buses: two I2C controllers used for HDMI DDC, one SPI controller for the
boot/header bus, the UART10 console and a Broadcom 7271 UART for Bluetooth.

Only a fraction is enabled on this board. Disabled nodes are listed because
they define what the hardware can do and which pins they would claim.

Observed RP1 clock rates at capture:

| RP1 clock | Rate | Consumers |
|---|---|---|
| `clk_sys` | 200 MHz | I2C1, SPI0, GEM `pclk`/`hclk`, RP1 DMA `cfgr-clk` |
| `clk_dma` | 100 MHz | RP1 DMA `core-clk` |
| `clk_eth` | 125 MHz | GEM `tx_clk` |
| `clk_eth_tsu` | 50 MHz | GEM `tsu_clk` |
| `clk_adc` | 50 MHz | RP1 ADC |
| `clk_pwm1` | 50 MHz | Fan PWM |
| `clk_uart` | 50 MHz | RP1 UARTs (all disabled) |
| `clk_i2s` | 50 MHz | RP1 I2S (disabled) |

### Datasheet register facts

| Block | Instances | Base | Notes |
|---|---|---|---|
| UART | 6 | `0x40030000` + `0x4000` steps | PL011 AXI; see the PL011 TRM |
| PWM | 2 | PWM0 `0x40098000`, PWM1 `0x4009c000` | Atomic; clock must be enabled first |
| I2C | 7 | `0x40070000` + `0x4000` steps | DesignWare `DW_apb_i2c` |
| SPI | 9 | `0x4004c000`, then `0x40050000` + `0x4000` steps | DesignWare `DW_apb_ssi` v4.02a |
| I2S | 3 | `0x400a0000`, `0x400a4000`, `0x400a8000` | DesignWare I2S v1.11a |
| ADC | 1 | `0x400c8000` | 5-input SAR, 12-bit, 500 kSPS, 4 external inputs and an internal temperature sensor |
| DMA | 1 | `0x40188000` | 8-channel DesignWare AXI DMA |

SPI instance numbering follows the datasheet: `0x4004c000` is `spi8`,
`0x40050000` is `spi0`, and `0x40068000` / `0x4006c000` are `spi6` /
`spi7`. The intermediate instances map in address order.

The PWM register block starts at the base above:

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `GLOBAL_CTRL` | Global enable and update |
| `0x04` | `FIFO_CTRL` | FIFO threshold and status |
| `0x08`/`0x0c` | `COMMON_RANGE`/`COMMON_DUTY` | Shared period and duty |
| `0x10` | `DUTY_FIFO` | Duty-cycle FIFO |
| `0x14`–`0x20` | `CHAN0_CTRL/RANGE/PHASE/DUTY` | Channel 0 |
| `0x24`–`0x30` | `CHAN1_*` | Channel 1 |
| `0x34`–`0x40` | `CHAN2_*` | Channel 2 |
| `0x44`–`0x50` | `CHAN3_*` | Channel 3 |
| `0x54`–`0x60` | `INTR/INTE/INTF/INTS` | Interrupts |

The PWM clock is disabled at reset. The BSD `bcm2712.c` driver enables RP1
clock index 18 and sets a 50 MHz `xosc` divided to 6.144 MHz before writing
the channel registers; without that, PWM writes appear to have no effect.
On this board channel 3 is the fan and the tachometer is read from the
channel-2 phase register at `0x3c` (a hardware reuse noted by the BSD
driver).

## I2C

### RP1 I2C

All RP1 I2C controllers are DesignWare, 100 kHz, and use RP1 clock ID 12.
Only I2C1 is enabled.

| Node | RP1-local | CPU address | Window | IRQ line | Status |
|---|---|---|---|---|---|
| `i2c@70000` | `0x40070000` | `0x1f00070000` | 4 KiB | 7 | disabled |
| `i2c@74000` | `0x40074000` | `0x1f00074000` | 4 KiB | 8 | **enabled** |
| `i2c@78000` | `0x40078000` | `0x1f00078000` | 4 KiB | 9 | disabled |
| `i2c@7c000` | `0x4007c000` | `0x1f0007c000` | 4 KiB | 10 | disabled |
| `i2c@80000` | `0x40080000` | `0x1f00080000` | 4 KiB | 11 | disabled |
| `i2c@84000` | `0x40084000` | `0x1f00084000` | 4 KiB | 12 | disabled |
| `i2c@88000` | `0x40088000` | `0x1f00088000` | 4 KiB | 13 | disabled |

**DesignWare I2C register model.** The RP1 I2C block is the Synopsys
DW_apb_i2c. NetBSD and OpenBSD both carry a `dwiic` driver for it.

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `IC_CON` | Master/slave, speed, 10-bit address, restart, slave disable |
| `0x04` | `IC_TAR` | Target address |
| `0x10` | `IC_DATA_CMD` | TX byte or RX request; read/stop/restart flags |
| `0x14`/`0x18` | `IC_SS_SCL_HCNT/LCNT` | Standard-speed SCL high/low counts |
| `0x1c`/`0x20` | `IC_FS_SCL_HCNT/LCNT` | Fast-speed SCL high/low counts |
| `0x2c` | `IC_INTR_STAT` | Masked interrupt status |
| `0x30` | `IC_INTR_MASK` | Interrupt mask |
| `0x34` | `IC_RAW_INTR_STAT` | Raw interrupt status |
| `0x38`/`0x3c` | `IC_RX_TL`/`IC_TX_TL` | FIFO thresholds |
| `0x40`–`0x68` | `IC_CLR_*` | Read-to-clear interrupt sources |
| `0x6c` | `IC_ENABLE` | Controller enable |
| `0x70` | `IC_STATUS` | Activity and FIFO state |
| `0x74`/`0x78` | `IC_TXFLR`/`IC_RXFLR` | FIFO levels |
| `0x7c` | `IC_SDA_HOLD` | SDA hold time |
| `0x80` | `IC_TX_ABRT_SOURCE` | Abort reason |
| `0x9c` | `IC_ENABLE_STATUS` | Enable readback |
| `0xf4` | `IC_COMP_PARAM_1` | FIFO depths |
| `0xf8` | `IC_COMP_VERSION` | IP version |
| `0xfc` | `IC_COMP_TYPE` | Must read `0x44570140` |

`IC_CON` uses `MASTER`, `SPEED_STD` or `SPEED_FAST`, `RESTART_EN`,
`SLAVE_DISABLE` and the 10-bit address bit. `IC_DATA_CMD` uses bit 8 for
read, bit 9 for stop and bit 10 for restart. The controller type register
at `0xfc` is the identity check.

The bring-up sequence is: disable the controller, program `IC_CON` for
master mode and the bus speed, set the SCL high/low counts for `clk_sys`,
program `IC_TAR`, set the TX/RX thresholds, enable the controller, and
confirm `IC_ENABLE_STATUS` reads back enabled. For a transfer, write the
target address, then write `IC_DATA_CMD` for each byte, using the restart
and stop flags on the first and last command. Poll `IC_TXFLR`/`IC_RXFLR`
or use the interrupt status. On an abort, read `IC_TX_ABRT_SOURCE` and
clear it before the next transfer.

I2C1 carries a Goodix GT911 touch controller. The device tree describes it
at both `0x14` and `0x5d`; Linux bound the `0x5d` instance. The interrupt is
RP1 GPIO 4, active low, and the panel is 640×480 with a 70×53 mm active
area.

### BCM2712 I2C

| Node | Address | Compatible | Rate | Use |
|---|---|---|---|---|
| `i2c@7d508200` | `0x107d508200` | `brcm,brcmstb-i2c` | 97.5 kHz | HDMI0 DDC (`ddc` phandle) |
| `i2c@7d508280` | `0x107d508280` | `brcm,brcmstb-i2c` | 97.5 kHz | HDMI1 DDC (`ddc` phandle) |
| `i2c@7d005600` | `0x107d005600` | `brcm,bcm2711-i2c` | 400 kHz | Disabled |

Both enabled SoC I2C controllers raise through the L2 controller at
`0x107d508380`, lines 1 and 2.

## SPI

**DW APB SSI register model.** The RP1 SPI controllers are Synopsys
`DW_apb_ssi` v4.02a. There is no BSD DW SPI driver in the three trees, so
the register facts below come from the Linux `spi-dw` driver and the RP1
datasheet; they are `[GPL]` facts.

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `CTRL0` | Data-frame size, frame format, clock phase/polarity, transfer mode |
| `0x04` | `CTRL1` | Number of data frames |
| `0x08` | `SSIENR` | Enable the controller |
| `0x10` | `SER` | Slave-enable bitmap |
| `0x14` | `BAUDR` | Clock divider |
| `0x18`/`0x1c` | `TXFTLR`/`RXFTLR` | FIFO thresholds |
| `0x20`/`0x24` | `TXFLR`/`RXFLR` | FIFO levels |
| `0x28` | `SR` | Busy, TX/RX FIFO and error flags |
| `0x2c`/`0x30` | `IMR`/`ISR` | Interrupt mask and status |
| `0x4c`/`0x50`/`0x54` | `DMACR`/`DMATDLR`/`DMARDLR` | DMA control and thresholds |

`SR` bits: busy 0, TX FIFO not full 1, TX FIFO empty 2, RX FIFO not empty 3,
RX FIFO full 4, TX error 5, data collision 6. The bring-up sequence is:
disable `SSIENR`; program `CTRL0` for the frame format, data size and SPI
mode; program `CTRL1` and `BAUDR`; set the FIFO thresholds; clear the
interrupt status; enable `SSIENR`; and set the target slave bit in `SER`.
For a transfer, write the TX FIFO, read the RX FIFO when `SR.RF_NOT_EMPT`
is set, and wait for `SR.BUSY` to clear. Use `DMACR` for DMA.

### RP1 SPI

All RP1 SPI controllers are `snps,dw-apb-ssi`, with a 0x130 window and DMA.
Only SPI0 is enabled; it exposes two `spidev` children at 125 MHz maximum.

| Node | RP1-local | CPU address | IRQ line | Status |
|---|---|---|---|---|
| `spi@4c000` | `0x4004c000` | `0x1f0004c000` | 56 | disabled |
| `spi@50000` | `0x40050000` | `0x1f00050000` | 19 | **enabled** |
| `spi@54000` | `0x40054000` | `0x1f00054000` | 20 | disabled |
| `spi@58000` | `0x40058000` | `0x1f00058000` | 21 | disabled |
| `spi@5c000` | `0x4005c000` | `0x1f0005c000` | 22 | disabled |
| `spi@60000` | `0x40060000` | `0x1f00060000` | 23 | disabled |
| `spi@64000` | `0x40064000` | `0x1f00064000` | 24 | disabled |
| `spi@68000` | `0x40068000` | `0x1f00068000` | 54 | disabled |
| `spi@6c000` | `0x4006c000` | `0x1f0006c000` | 55 | disabled |

SPI0 uses RP1 GPIO 7 and 8 as chip selects, active low, and RP1 GPIO
9/10/11 as the data pins. Its DMA channels are 12 and 13 on the RP1 DMA
controller.

### BCM2712 SPI

`spi@7d004000` at `0x107d004000` is a `brcm,bcm2835-spi` controller with one
chip select, BCM2712 GPIO 1 (`2712_BOOT_CS_N`, active low). It uses DMA
channels 3 and 4 from `0x1000010600` and exposes `spidev10.0` at 20 MHz.
The SoC SPI is separate from the RP1 SPI header pins.

## UART

**PL011 register model.** RP1's UARTs and BCM2712 UART10 are ARM PrimeCell
PL011 blocks. FreeBSD `uart_dev_pl011.c` and NetBSD `plcom.c` implement the
same register model.

| Offset | Register | Purpose |
|---|---|---|
| `0x000` | `DR` | Data; bits 8–11 report framing, parity, break and overrun |
| `0x004` | `RSR`/`ECR` | Receive status / error clear |
| `0x018` | `FR` | TX/RX FIFO flags and busy |
| `0x024`/`0x028` | `IBRD`/`FBRD` | Integer and fractional baud divisor |
| `0x02c` | `LCR_H` | Word length, FIFO, stop bits and parity |
| `0x030` | `CR` | UART, TX and RX enable; RTS/CTS flow control |
| `0x034` | `IFLS` | RX/TX FIFO interrupt thresholds |
| `0x038` | `IMSC` | Interrupt mask |
| `0x03c`/`0x040` | `RIS`/`MIS` | Raw and masked interrupt status |
| `0x044` | `ICR` | Interrupt clear |
| `0x048` | `DMACR` | DMA control |
| `0xfe0`–`0xfec` | `PID0`–`PID3` | Peripheral ID |
| `0xff0`–`0xffc` | `CID0`–`CID3` | PrimeCell ID |

`FR` bits: `TXFE` 7, `RXFF` 6, `TXFF` 5, `RXFE` 4, `BUSY` 3, `CTS` 0.
`CR`: `UARTEN` bit 0, `TXE` bit 8, `RXE` bit 9, `RTSEN` bit 14, `CTSEN`
bit 15. `LCR_H`: word length 6:5, `FEN` bit 4, `STP2` bit 3, `EPS` bit 2,
`PEN` bit 1. Interrupt bits: RX 4, TX 5, receive timeout 6, framing 7,
parity 8, break 9, overrun 10.

The bring-up sequence is: disable the UART, wait for `FR.BUSY` to clear,
program `IBRD`/`FBRD` from `uartclk` and the baud rate, set `LCR_H` for the
word format and FIFO, set `IFLS`, set `IMSC`, enable `RXE | TXE | UARTEN`
in `CR`, and enable `RTSEN`/`CTSEN` if hardware flow control is required.
The baud divisor is `uartclk / (16 * baud)`; `IBRD` holds the integer part
and `FBRD` the 6-bit fractional part.

### RP1 UART

All five RP1 UART nodes are `arm,pl011-axi` and all are disabled. They would
use RP1 clock IDs 15 (`uartclk`) and 6 (`apb_pclk`).

| Node | RP1-local | CPU address | IRQ line |
|---|---|---|---|
| `serial@30000` | `0x40030000` | `0x1f00030000` | 25 |
| `serial@34000` | `0x40034000` | `0x1f00034000` | 42 |
| `serial@38000` | `0x40038000` | `0x1f00038000` | 43 |
| `serial@3c000` | `0x4003c000` | `0x1f0003c000` | 44 |
| `serial@40000` | `0x40040000` | `0x1f00040000` | 45 |
| `serial@44000` | `0x40044000` | `0x1f00044000` | 46 |

### BCM2712 UART

| Node | Address | Compatible | Use |
|---|---|---|---|
| `serial@7d001000` | `0x107d001000` | `arm,pl011-axi` | UART10, kernel console at 115200 |
| `serial@7d50c000` | `0x107d50c000` | `brcm,bcm7271-uart` | Bluetooth HCI, 96 MHz input, 3 Mb/s maximum, hardware flow control |

UART10's parent clock is the fixed 44.2368 MHz `uart-clock`. The Bluetooth
UART is not a PL011: it is the Broadcom 7271 block, with `reg-shift = 2`,
32-bit registers, auto-flow-control and RTS/CTS.

## PWM

| Node | RP1-local | CPU address | Clock | Status |
|---|---|---|---|---|
| `pwm@98000` | `0x40098000` | `0x1f00098000` | RP1 clock 17, 50 MHz | disabled |
| `pwm@9c000` | `0x4009c000` | `0x1f0009c000` | RP1 clock 18, 50 MHz | **enabled** |

PWM1 is the fan controller. Channel 3 drives RP1 GPIO 45 (`FAN_PWM`) with a
period of 41566 ns; the tachometer is RP1 GPIO 29 and the RPM register map
is PWM1.

**PWM bring-up.** Enable the RP1 PWM clock first (clock index 18; the BSD
`bcm2712.c` driver programs a 50 MHz `xosc` divided to 6.144 MHz). Then
write `GLOBAL_CTRL`, the channel's `CTRL`, `RANGE` and `DUTY`, and set the
global update bit. The channel enable is a bit in `GLOBAL_CTRL`. On this
board channel 3 is the fan; the tachometer is read from the channel-2 phase
register at offset `0x3c`.

## ADC

`adc@c8000` at `0x400c8000` (CPU `0x1f000c8000`) is a
`raspberrypi,rp1-adc` with a 16 KiB window, RP1 clock 30 and a 3.3 V
reference. Linux exposes it as `hwmon` `rp1_adc`.

## PIO

`pio@178000` at `0x40178000` (CPU `0x1f00178000`) is the RP1 PIO block,
enabled, with eight DMA channels (0x138–0x13f). Linux creates `pio0`. It is
not a UART/SPI/I2C controller; it is a programmable I/O engine.

## Initialisation sequence

The sequence below combines the RP1 datasheet, the BSD DesignWare I2C and
PL011 drivers, and the observed Linux binding order.

1. **Enable the RP1 clocks.** `clk_sys` 200 MHz feeds I2C and SPI;
   `clk_uart` 50 MHz feeds the RP1 UARTs; `clk_pwm1` 50 MHz feeds the fan;
   `clk_adc` 50 MHz feeds the ADC. If the RP1 clock block has not enabled
   them, do so before touching a controller.
2. **Claim the pin groups.** I2C1 on RP1 GPIO 10/11, SPI0 on RP1 GPIO
   7–11, the Bluetooth UART on BCM2712 GPIO 24–27, HDMI DDC on BCM2712
   GPIO 30–33, and PMIC I2C on BCM2712 GPIO 34–35.
3. **Bring up I2C1.** Disable the controller, check `IC_COMP_TYPE` for
   `0x44570140`, program `IC_CON` for master mode and 100 kHz, set the SCL
   high/low counts from `clk_sys`, set the FIFO thresholds, enable the
   controller and verify `IC_ENABLE_STATUS`. Probe the GT911 at `0x5d`
   (`0x14` is the alternate node); its interrupt is RP1 GPIO 4.
4. **Bring up SPI0.** Disable `SSIENR`, program `CTRL0` for the frame
   format/data size/SPI mode, `CTRL1` and `BAUDR`, set the FIFO
   thresholds, enable `SSIENR`, and set the target bit in `SER`. Chip
   selects are RP1 GPIO 7 and 8, active low.
5. **Bring up UART10.** Disable the PL011, wait for `FR.BUSY` to clear,
   program `IBRD`/`FBRD` for 115200 from 44.2368 MHz, set `LCR_H` for 8N1
   with FIFO, set `IFLS`/`IMSC`, and enable `RXE | TXE | UARTEN`.
6. **Bring up the Bluetooth UART.** Open the Broadcom 7271 block at 96 MHz
   input, up to 3 Mb/s, with hardware flow control, then load the HCD patch.
7. **Bring up PWM1.** Enable clock index 18 and the 6.144 MHz PWM clock,
   program channel 3 `CTRL`/`RANGE`/`DUTY`, set the global update bit, and
   enable the channel. The tachometer is the channel-2 phase register at
   `0x3c`.
8. **Bring up the ADC.** Select the 3.3 V reference and configure the
   channel; `rp1_adc` exposes the result through hwmon.

## Runtime operations

**I2C transfer.** Write the target address to `IC_TAR`, then write
`IC_DATA_CMD` for each byte. Set the restart bit on the first command and
the stop bit on the last. For a read, set the read bit and read the byte
from `IC_DATA_CMD`. Poll `IC_TXFLR`/`IC_RXFLR` or use the interrupt status.
On an abort, read `IC_TX_ABRT_SOURCE`, clear it, and report the reason.

**SPI transfer.** Write the TX FIFO and read the RX FIFO; wait for
`SR.BUSY` to clear before deasserting the chip select. Use `DMACR` and the
DMA thresholds for larger transfers. The SoC SPI10 uses BCM2712 GPIO 1 as
its chip select.

**UART.** Poll `FR.TXFF`/`FR.RXFE` for PIO, or use `IMSC`/`RIS`/`ICR` for
interrupts. The data register's bits 8–11 report framing, parity, break and
overrun errors. The Bluetooth UART uses hardware flow control and the 3 Mb/s
maximum; UART10 runs at 115200 with no hardware flow control.

**PWM.** Use the three-cell specifier (channel, period, polarity). PWM1
channel 3 is the fan; the tachometer is the channel-2 phase register at
`0x3c`. The PWM clock must be enabled before any channel write has effect.

**ADC.** Read channels through `rp1_adc`; the reference is 3.3 V. The ADC
has four external inputs and an internal temperature sensor.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| I2C transfer times out | Bus not muxed, no pull-up, or device absent | Check the pinctrl group, then probe the address |
| I2C abort, 7-bit address no-ACK | No device at that address | Check the address and power |
| I2C abort, data no-ACK | Device rejected a data byte | Check the device protocol and clock stretching |
| I2C arbitration lost | Another master owns the bus | Release the bus and retry |
| I2C `IC_COMP_TYPE` wrong | Wrong block or mapping | Recheck the RP1 window |
| Touch not detected | I2C1 not enabled or wrong address | Probe `0x5d`; check RP1 GPIO 4 interrupt |
| SPI transfer fails | Chip select or pin group wrong | Check RP1 GPIO 7/8 and the spidev node |
| SPI `TX_ERR` / `DCOL` | TX FIFO overrun or data collision | Reset the SSI and retry |
| SPI RX overrun | RX FIFO not drained | Read the RX FIFO faster or enlarge the threshold |
| UART console silent | Wrong baud, UART not muxed, or `stdout-path` wrong | Check 115200 and UART10 |
| UART overrun/break/parity/framing | Line error or wrong format | Read `RSR`, clear `ICR`, check the baud and format |
| Bluetooth not detected | Flow control or `BT_ON` not asserted | Check BCM2712 GPIO 29 and the 7271 UART |
| Fan does not spin | PWM1 disabled, clock off, or GPIO 45 not muxed | Enable the PWM clock and channel 3 |
| ADC reads rail values | Input floating or reference wrong | Check the 3.3 V reference and the channel |

## Quirks and unknowns

- `quirk (observed)` — only a small subset of the RP1 buses is enabled; the
  rest are present in the device tree but `status = "disabled"`.
- `quirk (observed)` — the two SoC I2C controllers are the HDMI DDC buses,
  not general-purpose I2C.
- `quirk (observed)` — the Bluetooth UART is a Broadcom 7271 block, not a
  PL011, and it runs at up to 3 Mb/s with hardware flow control.
- `quirk (observed)` — the touch controller is described at two I2C
  addresses; Linux used `0x5d`.
- `bench` — the FIFO depths for each enabled RP1 instance; the register maps
  are documented above.
- `bench` — the per-instance divider values; the observed bus rates are
  `clk_sys` 200 MHz, `clk_uart` 50 MHz and `clk_pwm1` 50 MHz.
- `bench` — the DMA descriptor format and channel arbitration for RP1 SPI0
  and the RP1 UARTs.
- `bench` — whether the SoC SPI chip-select GPIO is shared with the boot
  process after boot.

## Test plan

- I2C1 `IC_COMP_TYPE` must read `0x44570140`.
- I2C1 must detect the GT911 at `0x5d`, and the touch interrupt must fire on
  RP1 GPIO 4.
- Exercise a repeated-start read and a write, then a missing-address access;
  confirm the abort source is reported and cleared.
- SPI0 must transfer to both `spidev0.0` and `spidev0.1`, with the chip
  select driven by RP1 GPIO 7/8 and `SR.BUSY` clear before deassertion.
- Exercise the SPI FIFO thresholds and a DMA transfer.
- The SoC SPI must transfer to `spidev10.0`.
- UART10 must print at 115200 and loop back a byte with 8N1.
- The Bluetooth UART must bring up `hci0` and complete a firmware patch.
- PWM1 channel 3 must change the fan speed, and the tachometer must read.
- The ADC must return a plausible value on each enabled channel.

Failure modes: an I2C controller that reports `IC_COMP_TYPE` wrong or
aborts every transfer (clock counts or pin mux), an SPI transfer that starts
but never drains (FIFO threshold or `SER`), a UART that echoes but corrupts
data (baud divisor or format), a fan that ignores duty writes (PWM clock
off), and an ADC stuck at a rail (input or reference).

The minimum regression check is an I2C probe of the touch controller, a
SPI0 loopback, and a UART10 console.

## Open questions

- RP1 datasheet §3.2/§3.5/§3.6 gives the base addresses. The DesignWare I2C
  and PL011 maps are available from the BSD `dwiic` and `plcom` drivers; the
  DesignWare SSI map is only from the Linux `spi-dw` driver (GPL facts)
  unless Synopsys documentation is available.
- The observed rates are `clk_sys` 200 MHz, `clk_uart` 50 MHz and
  `clk_pwm1` 50 MHz; reading the per-instance divider from the RP1 clock
  block is a bench check.
- The DT describes the touch controller at both `0x14` and `0x5d`; Linux
  bound `0x5d`. Whether `0x14` matters on another panel is a panel check.
- Which RP1 DMA channels are wired to which peripheral request lines is a
  bench check against the RP1 DMA controller.
