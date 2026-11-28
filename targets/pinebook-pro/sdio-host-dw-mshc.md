# SDIO on the RK3399 DesignWare host

Status: draft
Board: Pinebook Pro (RK3399), AP6256 Wi-Fi on `sdio0`
Sources consulted:
- NetBSD current: `sys/dev/sdmmc/sdmmc_io.c`, `sdmmc_ioreg.h`,
  `sdmmcreg.h`, `sdmmc_cis.c`, `sdmmc.c` (BSD-2-Clause). SDIO command
  encoding, CCCR/FBR access and the function-init order.
- Linux mainline: `drivers/mmc/core/sdio*.c`, `sdio_ops.c` and the RK3399
  device trees (GPL-2.0). Reference only; facts that rest on this code are
  marked **[GPL]**.
- FreeBSD main: `sys/dev/mmc` (BSD-2-Clause), for the host-controller side.
- RK3399 TRM V1.3 Part 2: Chapter 1 (SDMMC/SDIO), including the single
  `sdio_interrupt` status bit at bit 24.
- Observation: Pinebook Pro Debian 6.12, 2026-11-26 (`mmc0:0001`, SDIO
  vendor `0x02d0`, device `0xa9bf`, 4-bit, SDR104 at 148.5 MHz); RenkuOS
  `designware_mmc` returns unsupported for CMD5 in
  `pinebook/arm64-designware-mmc`.

Related: `mmc-dw-mshc-rk3399.md` (clock model, IDMAC, errors),
`wifi-ap6256.md` (board power and firmware), `wifi-brcmfmac-transport.md`;
RenkuOS `design/sdio-wifi.md`.

## Hardware overview

The Wi-Fi module is an SDIO card on the second DesignWare controller:

| Property | Value |
|---|---|
| Node | `sdio0` at `0xfe310000`, IRQ 64 |
| Bus width | 4-bit |
| Card type | non-removable |
| Power sequence | `mmc-pwrseq-simple` on GPIO0 B2 (line 10) |
| Supply | no `vmmc`/`vqmmc` on the node; the module is powered by the pwrseq |
| Speed | SDR104 on Linux (148.5 MHz, 1.8 V); high speed (50 MHz) is the safe starting point |
| SDIO IDs | vendor `0x02d0` (Broadcom), device `0xa9bf`, functions 0 (CCCR), 1, 2, 3 (BCM43456) |

Debian 13, kernel 6.12.115, 2026-11-26, on this board: `mmc0` runs SDR104 at
148.5 MHz, 4-bit, 1.8 V; `clk_sdio` is 297 MHz (2x the card clock); the SDIO
core exposes three function devices (`mmc0:0001:1`, `:2`, `:3`); the
`brcmfmac` platform device binds function 1; the controller's `INTMASK` reads
`0x0100b7cf`, with bit 24 set; and `CTRL` reads `0x02000030` (interrupt and
DMA enable, IDMAC).

An SDIO card is a different command set from an SD memory card. It has no CID
or CSD, it is initialized with CMD5 instead of ACMD41, and function registers
are reached with CMD52 (one byte) and CMD53 (a block or byte stream). The
controller's command and data machinery is the same; what changes is the
command arguments, the response types, the register model and the interrupt
path.

## Command set

| Command | Response | Purpose |
|---|---|---|
| CMD5 (`IO_SEND_OP_COND`) | R4, 48-bit, no CRC | negotiate voltage and read the function count |
| CMD3 (`SEND_RELATIVE_ADDR`) | R6, 48-bit with CRC | assign the RCA; SDIO uses the same command as SD memory |
| CMD7 (`SELECT_CARD`) | R1b | select the card |
| CMD52 (`IO_RW_DIRECT`) | R5, 48-bit with CRC | read or write one byte of CCCR, FBR or a function register |
| CMD53 (`IO_RW_EXTENDED`) | R5, 48-bit with CRC | transfer a byte stream or blocks to or from a function |
| CMD8 | R7 | voltage check, same as SD memory |

CMD5's response carries the memory-ready bit (31), the function count
(bits 30:28), the memory-present bit (27) and the voltage window. A card that
does not answer CMD5 is not an SDIO card; the timeout is expected while
probing.

CMD52's argument: write flag (bit 31), function number (bits 30:28), register
address (bits 25:9), data (bits 7:0). The response returns the byte read in
bits 7:0 and flags in the upper bits. CMD53 adds a block-mode flag (bit 27),
an incrementing-address flag (bit 26) and a 9-bit length (bits 8:0); in block
mode the length is in blocks, otherwise in bytes.

## Register model

### CCCR (function 0, `0x000`-`0x0ff`)

| Offset | Name | Purpose |
|---|---|---|
| `0x00` | CCCR/SDIO revision | card capability |
| `0x02` | function enable | one bit per function; function 0 is always enabled |
| `0x03` | function ready | one bit per function |
| `0x04` | interrupt enable | bit 0 is the master interrupt enable; one bit per function |
| `0x05` | interrupt pending | one bit per function |
| `0x06` | bus control | reset, abort, block size |
| `0x07` | bus width | 0 = 1-bit, 2 = 4-bit |
| `0x08` | capability | low-speed, 4-bit interrupt support, multi-block |
| `0x09`-`0x0b` | CIS pointer | 17-bit pointer into the common CIS |
| `0x10`-`0x11` | function 0 block size |  |
| `0x13` | high speed | bit 0 support, bit 1 enable |

The bus-width register must be written before the host changes `CTYPE`; the
card and the controller must agree. 4-bit mode is only legal when the card's
capability register permits it (the AP6256 does).

### FBR (per function, `0x100 + (n - 1) * 0x100`)

| Offset | Name | Purpose |
|---|---|---|
| `0x00` | function basic | standard function interface code |
| `0x09` | CIS pointer | function-specific CIS |
| `0x10`-`0x11` | block size | block length used by CMD53 block mode |

Block size is written per function. There is no CMD16 on SDIO; CMD16 is an SD
memory command and does not apply. The AP6256 datasheet gives the function
limits: function 0 32 bytes, function 1 64 bytes, function 2 512 bytes. The
host must not write a larger block size than the function advertises.

### CIS

The common CIS is at the CCCR pointer (`0x09`-`0x0b`); each function's CIS is
at its FBR pointer. A CIS is a chain of tuples (code, length, body) with an
end tuple. The tuples that matter for binding a driver are the manufacturer,
product and function identifiers; the rest can be skipped. Read the CIS with
CMD52 for short reads or CMD53 for a whole tuple; the card returns the tuples
in order and a zero-length tuple terminates the chain.

## Initialisation sequence

1. **Controller.** The `sdio0` node uses the same dw-mshc core as the SD slot:
   reset, FIFO/DMA reset, IDMAC setup, 400 kHz identification clock, 1-bit
   bus. See `mmc-dw-mshc-rk3399.md` for the register sequence and the clock
   model. The `sdio0` node is non-removable, so no card-detect line is needed.
2. **Power sequence.** Assert the module reset (GPIO0 B2 low), hold it, then
   release it and wait for the post-power-on delay (100 ms in the device
   tree). Enable the 32 kHz `ext_clock`. The module is not on the bus until
   this completes; see `wifi-ap6256.md`.
3. **CMD5.** Send CMD5 with the 3.3 V window. Poll until the memory-ready bit
   is set or the retry budget expires. A timeout means "not an SDIO card", not
   "bus broken".
4. **CMD3.** Assign an RCA. SDIO and SD memory share this command.
5. **CMD7.** Select the card with the RCA.
6. **Read CCCR.** Read revision and capability with CMD52; log them. If the
   card claims 4-bit support, write the bus-width register and only then
   change the controller's `CTYPE` to 4-bit.
7. **High speed.** If the CCCR high-speed support bit is set, write the enable
   bit, wait the required clocks at the identification rate, then raise the
   clock. 25 MHz is a safe first step; 50 MHz is the high-speed mode. SDR50 and
   SDR104 need the 1.8 V switch and, for SDR104, sample-phase tuning.
8. **CIS.** Read the common CIS and the function CIS; log the manufacturer and
   product IDs and the function count.
9. **Block size.** For each function that will use block mode, write its FBR
   block size. Byte mode (CMD53 without the block flag) does not need it.
10. **Enable the function.** Set the function's bit in CCCR `0x02`, then poll
    the ready register `0x03` until the function reports ready.
11. **Interrupts.** If the function uses them, set its bit in CCCR `0x04`
    (master enable is bit 0) and enable the controller's SDIO interrupt. See
    the next section.

The order of 6 and 7 matters: the card must accept the new bus width before
the controller drives four data lines, and the high-speed enable must be
written at the low clock before the clock is raised.

## SDIO interrupts on this controller

The card signals an interrupt by holding DAT1 low. The dw-mshc controller
latches it into the interrupt status. Two enables must both be set:

- the card side: CCCR `0x04` bit 0 (master) and the function's bit; the
  function's own interrupt source must also be enabled in its register space
- the host side: the controller's SDIO interrupt mask.

The RK3399 controller has **one** SDIO interrupt bit, bit 24 of
`INTMASK`/`RINTSTS` (the TRM's `sdio_interrupt`). It is not a per-function
bit; the card's CCCR interrupt-pending register (`0x05`) says which function
raised it. Linux's Rockchip glue reaches this bit with its SDIO-IRQ index 8,
which its generic `BIT(16 + n)` formula turns into bit 24 **[GPL]**.

The interrupt is level-sensitive and is not automatically cleared by reading
the controller status. The handler must read the card's pending register,
service the function, clear the function's interrupt source in the card
(usually a CMD52 write), and only then clear the controller's latched bit.
If the card's source is not cleared, DAT1 stays low and the interrupt fires
again immediately.

For the first bring-up, polling the function's interrupt status with CMD52 is
acceptable; the interrupt path can follow once enumeration and firmware
download work.

## Differences from SD memory

- No CID/CSD; CMD2/CMD9 do not apply.
- CMD5 instead of ACMD41; CMD5's response is R4 with no CRC.
- Function registers are accessed through CMD52/CMD53, not through block
  reads at a linear address.
- The block size is per function in the FBR, not a controller-wide `BLKSIZ`
  set by CMD16.
- The interrupt source is a function register plus a DAT1 signal, not a
  controller-only event.
- There is no write-protect switch and no erase/trim command.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| CMD5 timeout | not an SDIO card, or the module is not powered | check pwrseq and the 32 kHz clock; otherwise stop probing |
| CMD5 answers but the ready bit never sets | module held in reset or clock not running | check reset GPIO and `ext_clock` |
| CMD3/CMD7 response timeout | card not initialized, or CMD5 did not complete | repeat from CMD5 |
| CMD52 returns an error flag | function not enabled, address invalid, or card busy | check CCCR enable/ready bits |
| CMD53 data CRC | clock too fast, phase wrong, or bus width mismatch | lower the clock, verify the bus-width handshake |
| function never reports ready | function enable written too early, or firmware not loaded | re-read CCCR `0x02`/`0x03`; see the module document |
| interrupt storm | card interrupt source not cleared | CMD52 the function's interrupt status, then the controller bit |

A CMD52 error is reported in the R5 flags, not as a controller error. Decode
the response; a command that completes with `CMD_DONE` can still have failed
inside the card.

## Quirks and unknowns

- **quirk (observed):** the board's Wi-Fi is non-removable and has no
  card-detect line; a scan must be triggered by the power sequence, not by a
  card-detect interrupt.
- **quirk (observed):** the current RenkuOS MMC stack rejects CMD5 with
  `B_UNSUPPORTED`, so the SDIO path has never enumerated on this board.
- **quirk (observed by the TRM):** the RK3399 controller has a single SDIO
  interrupt bit, bit 24, not a per-function bit field. The card's CCCR
  interrupt-pending register (function 0, offset `0x05`) says which function
  raised it.
- **quirk (observed):** the module exposes three SDIO functions on this board:
  `1` and `2` to the Wi-Fi driver, `3` (class `0x02`) for Bluetooth, which the
  reference leaves unbound because Bluetooth uses UART. A driver that assumes
  two functions will still work; one that assumes function 3 is data will not.
- **unknown:** whether this controller needs the card's DAT1 interrupt
  disabled during the initial high-speed switch. The reference stacks do not
  do anything special, but they also do not enable interrupts that early.
- **unknown:** the maximum CMD53 length the controller accepts in block mode.
  The card advertises its own limit; start with one block.
- **observed:** the working reference runs the bus at SDR104 (148.5 MHz,
  4-bit, 1.8 V) with drive phase 180° and sample phase 0°, so the controller,
  the 1.8 V switch and the phase tuning are all proven at the top speed the
  module supports.

## Test plan

1. **Powered module.** With the pwrseq released and the 32 kHz clock running,
   CMD5 must return a response with the memory-ready bit set. Log the
   function count and the voltage window.
2. **Identity.** CMD3/CMD7 succeed; CMD52 reads of CCCR `0x00`, `0x08` and
   the CIS return the Broadcom vendor and the function count.
3. **Bus width.** Read the capability register; write 4-bit; read it back;
   change `CTYPE`; then issue a CMD52 and confirm it still succeeds. A CRC
   error here means the card and controller disagree on the width.
4. **CIS.** Dump the tuple chain. Success: manufacturer `0x02d0`, the expected
   device ID, and function 1 and function 2 entries.
5. **Block transfer.** Write the function block size, enable function 2, and
   perform a one-block CMD53 read. Success: the data matches the card's
   reply and the controller reports data-over, not a CRC error.
6. **Interrupt.** Trigger a function interrupt (the firmware download or a
   mailbox event), service it with CMD52, and confirm the controller bit
   clears and does not immediately re-fire.
7. **Regression minimum.** CMD5, CMD3/CMD7, CCCR read, 4-bit switch, CIS read
   and one CMD53 transfer. That covers the command set, the register model,
   the width handshake and the data path.

## Open questions

1. Does the card's interrupt source clear from a function register write
   alone, or must the CCCR pending register be read as well? The reference
   services it without a special sequence, but that is not a controlled
   experiment.
2. Does the card tolerate leaving the interrupt enabled while the clock is
   changed, or must it be masked? Not tested; mask it during clock changes.
3. What is the largest CMD53 block count the controller's IDMAC handles
   cleanly on this board? Unknown; the reference's working traffic does not
   establish the ceiling.
4. Is the 32 kHz `ext_clock` required for CMD5, or only after function enable?
   The clock is running throughout the working enumeration, so the two cases
   cannot be separated by observation; supply it from the start.
