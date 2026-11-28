# DesignWare MMC (dw-mshc) on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399). The same controller appears on the RK3288 and other
Rockchip SoCs; differences are called out where known.
Sources consulted:
- FreeBSD main: `sys/dev/mmc/host/dwmmc.c`, `dwmmc_rockchip.c`, `dwmmc_reg.h`
  (BSD-2-Clause). Used for the clock model, the IDMAC ring and register semantics.
- Linux mainline: `drivers/mmc/host/dw_mmc.c`, `dw_mmc.h`, `dw_mmc-rockchip.c`,
  `drivers/clk/rockchip/clk-rk3399.c`,
  `arch/arm64/boot/dts/rockchip/rk3399-base.dtsi`,
  `rk3399-pinebook-pro.dts`, `drivers/mmc/core` (GPL-2.0). Reference only; facts
  that rest on reading this code are marked **[GPL]**.
- U-Boot master: `drivers/mmc/dw_mmc.c`, `drivers/mmc/rockchip_dw_mmc.c`
  (GPL-2.0). Used only to describe the state firmware leaves behind; marked
  **[GPL]**.
- RK3399 TRM V1.3 Part 2: Chapter 1 (SDMMC), including the clock-generation
  table, the CLKDIV definition and the drive/sample phase registers; V1.4
  Part 1 Chapter 2 (CRU). Used to confirm the divider semantics.
- Observation: Pinebook Pro running Debian with kernel 6.12, 2026-11-26
  (`sysfs`, `/proc/interrupts`, DT nodes); RenkuOS `pinebook/arm64-designware-mmc`
  and `pinebook/debug-screen` on the same board, 2026-11-26.

Related: `cru-clocks.md`, `sdio-host-dw-mshc.md`, `wifi-ap6256.md`;
RenkuOS branches `pinebook/arm64-designware-mmc`, `pinebook/debug-screen`;
RenkuOS `design/sdio-wifi.md` for the board facts.

## Hardware overview

The RK3399 uses Synopsys DesignWare MMC controllers for removable storage and
SDIO. This board wires two of them:

| Node | Address | IRQ (SPI) | Use on this board |
|---|---|---|---|
| `sdmmc` | `0xfe320000`, 16 KiB | 65 | microSD slot, 4-bit, card detect on a GPIO |
| `sdio0` | `0xfe310000`, 16 KiB | 64 | AP6256 Wi-Fi, 4-bit, non-removable |

The eMMC is **not** one of these. It is an Arasan SDHCI controller at
`0xfe330000` (IRQ 11) and is outside this document.

Both controllers are the same IP: internal DMA (IDMAC), 256-entry data FIFO,
maximum card clock 150 MHz in the device tree, 4-bit bus on this board. The
controller revision measured on `sdio0` is 2.70a (`VERID` = `0x270a`) with a
32-bit IDMAC. The revision and IDMAC address width of `sdmmc` have not been read
on hardware; assume the same until measured.

The SD slot has an external card-detect switch on GPIO0_A7 (active low) and a
3.0 V fixed regulator on GPIO0_A1 (`vcc3v0_sd`, marked always-on). The board
describes card detect as that GPIO rather than the controller's own input, so
`CDETECT` must not be relied on. The card's
I/O supply (`vqmmc`) is RK808 LDO4, labelled `vcc_sdio`, 1.8-3.4 V; it is at
3.0-3.3 V during normal 3.3 V operation. Write protect is not wired
(`disable-wp`).

## Register map

Offsets from the controller base. All registers are 32-bit. Access is read/write
unless stated. Write-one-to-clear registers ignore written zeros; do not use
read-modify-write on them.

| Offset | Name | Access | Purpose |
|---|---|---|---|
| `0x000` | `CTRL` | R/W | Controller enables and resets |
| `0x004` | `PWREN` | R/W | Controller-side card power enable |
| `0x008` | `CLKDIV` | R/W | Card clock divider, bits 7:0 |
| `0x00c` | `CLKSRC` | R/W | Clock source select; only one source here, write 0 |
| `0x010` | `CLKENA` | R/W | Card clock enable (bit 0) and low-power gating (bit 16) |
| `0x014` | `TMOUT` | R/W | Response timeout (7:0) and data timeout (31:8) |
| `0x018` | `CTYPE` | R/W | Bus width: 0 = 1-bit, bit 0 = 4-bit, bit 16 = 8-bit |
| `0x01c` | `BLKSIZ` | R/W | Block size in bytes |
| `0x020` | `BYTCNT` | R/W | Remaining bytes of the data transfer |
| `0x024` | `INTMASK` | R/W | Interrupt enables, one bit per `RINTSTS` bit |
| `0x028` | `CMDARG` | R/W | Command argument |
| `0x02c` | `CMD` | R/W | Command and transfer attributes; self-clearing start bit |
| `0x030` | `RESP0` | RO | Response bits 31:0 |
| `0x034` | `RESP1` | RO | Response bits 63:32 |
| `0x038` | `RESP2` | RO | Response bits 95:64 |
| `0x03c` | `RESP3` | RO | Response bits 127:96 |
| `0x040` | `MINTSTS` | RO | Interrupts after masking |
| `0x044` | `RINTSTS` | W1C | Raw interrupt status |
| `0x048` | `STATUS` | RO | Card busy, FIFO count, FIFO flags |
| `0x04c` | `FIFOTH` | R/W | FIFO watermarks and burst size |
| `0x050` | `CDETECT` | RO | Controller card-detect input, bit 0; 0 = card present |
| `0x054` | `WRTPRT` | RO | Write-protect input, not wired on this board |
| `0x05c` | `TCBCNT` | RO | Bytes transferred to/from the card |
| `0x060` | `TBBCNT` | RO | Bytes transferred between host and FIFO |
| `0x06c` | `VERID` | RO | IP revision, low 16 bits, e.g. `0x270a` |
| `0x070` | `HCON` | RO | Hardware configuration |
| `0x074` | `UHS_REG` | R/W | DDR signalling select (bit 16) |
| `0x078` | `RST_N` | R/W | Controller hardware reset, if wired |
| `0x080` | `BMOD` | R/W | IDMAC bus mode |
| `0x084` | `PLDMND` | R/W | IDMAC poll demand |
| `0x088` | `DBADDR` | R/W | IDMAC descriptor list base, 32-bit address mode |
| `0x088` | `DBADDRL` | R/W | Descriptor base, low 32 bits, 64-bit address mode |
| `0x08c` | `DBADDRU` | R/W | Descriptor base, high 32 bits, 64-bit address mode |
| `0x08c` | `IDSTS` | W1C | IDMAC status, 32-bit address mode |
| `0x090` | `IDINTEN` | R/W | IDMAC interrupt enables, 32-bit address mode |
| `0x090` | `IDSTS64` | W1C | IDMAC status, 64-bit address mode |
| `0x094` | `IDINTEN64` | R/W | IDMAC interrupt enables, 64-bit address mode |
| `0x094` | `DSCADDR` | RO | IDMAC current descriptor address, 32-bit mode |
| `0x098` | `BUFADDR` | RO | IDMAC current buffer address, 32-bit mode |
| `0x098` | `DSCADDRL` | RO | Current descriptor address, 64-bit mode |
| `0x09c` | `DSCADDRU` | RO | Current descriptor address, high half |
| `0x0a0` | `BUFADDRL` | RO | Current buffer address, 64-bit mode |
| `0x0a4` | `BUFADDRU` | RO | Current buffer address, high half |
| `0x200` | data FIFO | R/W | Programmed I/O window, revision 2.40a and later |

Whether the IDMAC registers use the 32-bit or 64-bit layout is fixed by `HCON`
bit 27: 0 = 32-bit, 1 = 64-bit. The two layouts move `IDSTS`, `IDINTEN`,
`DSCADDR` and `BUFADDR`, not just widen them.

### `CTRL`

- bit 0: controller reset (self-clearing)
- bit 1: FIFO reset (self-clearing)
- bit 2: DMA interface reset (self-clearing)
- bit 4: interrupt output enable. Without it, no interrupt reaches the CPU even
  when `INTMASK` and `RINTSTS` are set.
- bit 5: DMA enable
- bit 25: select the internal DMA controller instead of the external DMA
  handshake

### `CLKENA`, `TMOUT`, `FIFOTH`

- `CLKENA` bit 0 gates the card clock. Bit 16 is the low-power mode: the
  controller stops the clock while the bus is idle and restarts it for a
  command. Low-power mode is correct for cards; it must be cleared during the
  CMD11 voltage switch, where the clock stop is part of the protocol.
- `TMOUT` 7:0 is the command response timeout in card-clock cycles; 31:8 is the
  data timeout. A value of `0xff` in the low field is the maximum response
  timeout. The data field is 24 bits; `0xffffff` is the maximum. The counter is
  driven by the card clock, so the same value is a different real time at 400 kHz
  and at 25 MHz.
- `FIFOTH` 30:28 select the AHB burst size (2 means 8 transfers). 27:16 is the
  receive watermark, 11:0 the transmit watermark, both in 32-bit words. With a
  256-word FIFO, receive at 127 and transmit at 128 is the usual split. The reset
  value encodes the depth in the receive field, which is how the driver detects
  the FIFO size when the device tree does not say.

### `CMD`

- 31: start. Write the rest of the field first, then this bit.
- 6: response expected; 7: 136-bit response; 8: check response CRC.
- 9: data expected; 10: data direction is write.
- 12: send CMD12 automatically when the data phase ends.
- 13: wait for the previous data transfer to finish before sending.
- 15: send 80 initialization clocks before the command.
- 21: update the clock configuration only. Used as a dummy command after every
  `CLKDIV` or `CLKENA` change.
- 5:0: command index.
- 28: voltage-switch command (CMD11).
- 29: use the hold register. Set it for Rockchip parts; without it output timing
  is not guaranteed.

### `RINTSTS` / `INTMASK`

| Bit | Meaning |
|---|---|
| 0 | card detect change |
| 1 | response error (no response end bit or malformed) |
| 2 | command done |
| 3 | data transfer over |
| 4 | transmit FIFO request (PIO) |
| 5 | receive FIFO request (PIO) |
| 6 | response CRC error |
| 7 | data CRC error |
| 8 | response timeout |
| 9 | data read timeout |
| 10 | host data starvation (write path), or voltage-switch done during CMD11 |
| 11 | FIFO underrun/overrun |
| 12 | hardware locked write error |
| 13 | start-bit error |
| 14 | auto CMD12 done |
| 15 | end-bit error |
| 16 | data no-busy (the card left the busy state) |
| 24 | SDIO interrupt (single bit for the card) |

Bits 9-15 are the data errors; bits 1, 6, 8 and 12 are the command errors.
`MINTSTS` shows only bits enabled in `INTMASK`; `RINTSTS` is the raw source.
Clear a bit by writing 1 to it. Bit 24 is the controller's one SDIO interrupt
input, not a per-function bit; the card's function interrupts are multiplexed
in its CCCR (see `sdio-host-dw-mshc.md`).

### `STATUS`

- bit 9: card data line 0 is busy (used after R1b commands)
- bits 29:17: FIFO word count
- bits 3, 2: FIFO full, FIFO empty

### `HCON`

- bits 17:16: transfer mode. 0 = IDMAC, 1 = external DMA, 2 = generic DMA,
  3 = no DMA. This board's nodes use IDMAC.
- bit 27: IDMAC address width (0 = 32-bit, 1 = 64-bit).
- bits 7:4, 3:1: data width and slot count. Not needed to drive the controller.

### IDMAC status (`IDSTS` / `IDSTS64`)

| Bit | Meaning |
|---|---|
| 0 | transmit interrupt (a write buffer was consumed) |
| 1 | receive interrupt (a read buffer was filled) |
| 2 | fatal bus error |
| 4 | descriptor unavailable |
| 5 | card error summary |
| 8 | normal interrupt summary |
| 9 | abnormal interrupt summary |

Bit 4 means the IDMAC reached a descriptor whose ownership bit is clear. It is
a useful confirmation, but a clear bit does not prove the ring was read: an
IDMAC that never fetched the first descriptor stays silent.

## Clocking

This is the part that differs most between a generic dw-mshc and a Rockchip one,
and the part most likely to produce a transfer that never starts.

### The SoC path

The device-tree node names four clocks:

- `biu` - register interface clock (`HCLK_SDMMC`)
- `ciu` - card interface unit clock (`SCLK_SDMMC`)
- `ciu-drive` - output (drive) phase branch of `ciu` (`SCLK_SDMMC_DRV`)
- `ciu-sample` - input (sample) phase branch of `ciu` (`SCLK_SDMMC_SAMPLE`)

`ciu` is a mux and divider on the CRU; `ciu-drive` and `ciu-sample` are branch
clocks on the same parent and carry the phase/delay programming in the GRF
registers `SDMMC_CON0` / `SDMMC_CON1` (the SDIO controller uses `SDIO_CON0` /
`SDIO_CON1`). Enabling `ciu` alone is not enough for data: the drive and sample
branches must also be running with a valid phase. On this board the firmware
leaves all three enabled, but software that reprograms the CRU must preserve
that.

The RK3399 integrates a **fixed divide-by-2** between `ciu` and the controller's
internal clock. The controller sees:

    controller clock = ciu / 2

This is independent of `CLKDIV`. It is stated explicitly in both reference
driver families **[GPL]** and is the reason they program `ciu` to twice the
wanted card frequency. `CLKDIV` then divides further:

| `CLKDIV` | Card clock |
|---|---|
| 0 | controller clock (bypass) = `ciu` / 2 |
| N, 1..255 | controller clock / (2 * N) = `ciu` / (4 * N) |

The TRM's SDMMC chapter defines the controller-side half of this table: 0 is
bypass, 1 is divide by 2, N is divide by 2N. The extra divide-by-2 between
`ciu` and the controller's `cclk_in` is the SoC clock integration, and is why
the reference drivers program `ciu` to twice the wanted frequency.

Consequences:

- The common way to get a card clock F is to set `ciu` to 2F and leave
  `CLKDIV` = 0. This is what the reference drivers do at every speed; the CRU
  rounds 2F down and the result is at most F, never above it.
- If `ciu` cannot be changed because the board has no CRU driver yet, the card
  clock is whatever the firmware left, divided by `2` or `4 * CLKDIV`. **It
  cannot be computed without knowing the actual `ciu` rate.**
- `CLKDIV` = 0 does not mean "`ciu` / 2"; it means "controller clock", which is
  already `ciu` / 2. Treating `ciu` as if it were the controller clock and then
  dividing by 2 again halves the card clock.

The Pinebook Pro device tree gives no `clock-frequency` for `ciu`; it sets
`assigned-clock-rates` for `HCLK_SD` (200 MHz), which is the bus clock, not the
card clock. The value U-Boot leaves in `SCLK_SDMMC` has not been measured. The
U-Boot Rockchip glue sets `ciu` to the requested card frequency and then uses
bypass when the two compare equal **[GPL]**, so with the fixed divide in place
the card runs at half of what U-Boot asked for. That is harmless for boot but
means the rate RenkuOS inherits is neither the card rate nor necessarily a
round number.

Until a CRU driver can report or set `ciu`, the safe sequence is:

1. Read the CRU divider and mux for the node's `ciu` clock, or measure the
   actual card clock.
2. Compute `CLKDIV` from the measured controller clock, using the table above.
3. Never write `CLKDIV` from an assumed 50 MHz.

The current RenkuOS driver assumes 50 MHz when the device tree gives no rate.
That assumption is not a hardware fact, and every divider derived from it is
wrong by the ratio between the real rate and 50 MHz.

### Clock changes

Change the clock only while no transfer is active:

1. Clear `CLKENA` bit 0.
2. Write `CLKSRC` = 0.
3. Issue the dummy clock-update command (start, update-clock, wait-for-previous
   data) and poll until its start bit clears.
4. Write `CLKDIV`.
5. Issue the dummy update command again.
6. Set `CLKENA` bit 0 (and bit 16 if using low-power mode).
7. Issue the dummy update command a third time.

The controller needs the update command after each step; writing `CLKDIV` alone
does not take effect. A timeout waiting for the start bit to clear means the
controller did not accept the update.

### Drive and sample phase

At default and high speed (up to 50 MHz) the firmware phases are adequate. For
SDR50 (up to 100 MHz) and above, the sample phase must be chosen for the board:
RK3288-generation parts keep a fixed 180-degree drive phase and tune the sample
phase. The SD node only claims SDR50; the Wi-Fi node claims SDR104 and needs
tuning. Neither is required for the first working SD card, but a document for
SDIO must define it.

The TRM's clock-generation table gives the fields. `SDMMC_CON0`: initial-state
bit 0, drive phase bits 2:1 (0, 90, 180, 270 degrees), drive delay-line
element bits 10:3, drive source select bit 11. `SDMMC_CON1` has the same shape
for the sample side. The SDIO controller uses `SDIO_CON0`/`SDIO_CON1`.

## Initialisation sequence

The order matters. Steps 1-3 are the SoC plumbing that may not exist yet in
RenkuOS; the rest is the controller itself.

1. **Power and reset the block.** Enable `HCLK_SDMMC` (register access needs it),
   release the power domain (`RK3399_PD_SD` for the SD controller,
   `RK3399_PD_SDIOAUDIO` for SDIO), and deassert `SRST_SDMMC` (or `SRST_SDIO0`).
   The CRU gates and reset live in the CRU; see `cru-clocks.md`. Reading or
   writing the controller while `HCLK` is off can stall the bus.
2. **Map the register window** (`0xfe320000`, 16 KiB).
3. **Read the configuration**: `VERID` (IP revision), `HCON` (IDMAC address
   width), `FIFOTH` (reset value gives the FIFO depth), `CDETECT` (only useful
   if the board uses the controller's card-detect input; this board does not).
4. **Reset the controller**: set `CTRL` bits 0, 1 and 2 together, then poll
   until all three clear. Allow 500 ms. Also reset the IDMAC (`BMOD` bit 0).
5. **Clear status**: write all ones to `RINTSTS` and to `IDSTS`/`IDSTS64`.
   Mask every interrupt in `INTMASK` and `IDINTEN` for now, and clear
   `CTRL` bit 4 while doing so.
6. **Set timeouts**: `TMOUT` response field to its maximum (`0xff`); data field
   to the maximum (`0xffffff`) or computed from the real card clock and the
   transfer size.
7. **Set `FIFOTH`**: burst size 2 (8 transfers), receive watermark
   `depth / 2 - 1`, transmit `depth / 2`. With the 256-word reset value that is
   127 and 128.
8. **Prepare the IDMAC**: software-reset `BMOD`, clear `IDSTS`, mask IDMAC
   interrupts (completion is observable through `RINTSTS` bit 3), and build the
   descriptor ring. Write its physical base to `DBADDR` (or `DBADDRL`/`DBADDRU`
   when `HCON` bit 27 is set).
9. **Select the IDMAC**: set `CTRL` bit 25. Do not set `CTRL` bit 5 (DMA enable)
   until a transfer starts.
10. **Enable the card clock at identification speed**: 400 kHz. Follow the
    clock-change sequence above. `CLKENA` = 1 (and 16).
11. **Enable interrupts**: `INTMASK` = card-detect (only if used), command done,
    data over, command errors, data errors. Then set `CTRL` bit 4.
12. **Power the slot**: set `PWREN` bit 0. On this board the actual slot supply
    is an always-on 3.0 V regulator, so this is a controller-side enable rather
    than a switch. Wait at least 1 ms after power is stable.
13. **Send 80 initialization clocks** with the command line high. The controller
    can generate them with `CMD` bit 15 on the first command; software can also
    issue clock-only updates. Then send CMD0.
14. **Keep the bus at 1-bit** (`CTYPE` = 0) until the card has been identified
    and selected. Change width only after the card has acknowledged the width
    change, and never during a transfer.

Card detect on this board is GPIO0_A7, active low, not `CDETECT`. A scan after
power-on can simply assume the slot may contain a card; later insertions need
the GPIO (or polling).

## Runtime operations

### Commands

| Response | Examples on this bus | Handling |
|---|---|---|
| none | CMD0 | no response bits |
| R1, 48-bit with CRC | CMD7, CMD13, CMD16, CMD17, CMD18, CMD24, CMD25, ACMD6 | response in `RESP0` |
| R1b, R1 plus busy | CMD12, CMD6 (switch), CMD28, CMD29, CMD38 | response in `RESP0`; then poll the busy line |
| R2, 136-bit | CMD2, CMD9 | response in `RESP0`-`RESP3` |
| R3, 48-bit no CRC | ACMD41, CMD1 | response in `RESP0`, CRC check off |
| R4, 48-bit no CRC | CMD5 (SDIO) | response in `RESP0` |
| R6, 48-bit with CRC | CMD3 | response in `RESP0` |
| R7, 48-bit with CRC | CMD8 | response in `RESP0` |

For a long response the controller returns all 128 bits including the CRC byte.
A card expects the 120-bit payload in the standard layout; the driver must drop
the CRC byte before presenting the response to the generic MMC stack.

R1 responses are **not decoded by the controller**. A command can complete with
`CMD_DONE` and no error while the card has set an error bit in its status word.
A data command rejected this way sends no data at all, and the failure appears
only as a data timeout. Decode the R1 word (out-of-range, address error,
illegal command, card ECC, etc.) when a data transfer fails.

### Data transfers

A data command needs, in this order:

1. Descriptor ring built and visible to the IDMAC (see below).
2. `BLKSIZ` = 512 for the block-addressed cards on this board.
3. `BYTCNT` = total bytes to move.
4. Descriptor base in `DBADDR`.
5. `CTRL` bits 25 and 5 set.
6. `BMOD` bits 7 and 1 set (IDMAC enable, fixed burst).
7. `PLDMND` = 1 to start fetching descriptors.
8. The command with `CMD` bit 9 (data expected), bit 10 for writes, and bit 12
   for open-ended multi-block commands so the controller sends CMD12 at the
   end. Bit 13 (wait for previous data) belongs on every command.

Completion is `RINTSTS` bit 3 (data over) or an error bit. The IDMAC also
reports completion in `IDSTS`, but the IDMAC interrupt is optional; the data-over
bit is the simpler signal and is the one the current driver uses.

`BYTCNT` counts down as the transfer proceeds. `TCBCNT` counts bytes that
crossed the card interface; `TBBCNT` counts bytes that crossed the host/FIFO
interface. A transfer can be stuck at either boundary, and the two counters say
which.

### IDMAC descriptors

The IDMAC reads a linked list of descriptors from memory. Two layouts exist,
selected by `HCON` bit 27:

**32-bit addresses** (4 words per descriptor):

| Word | Content |
|---|---|
| 0 | control and status |
| 1 | buffer 1 size, bits 12:0 |
| 2 | buffer 1 physical address |
| 3 | next descriptor physical address |

**64-bit addresses** (8 words per descriptor):

| Word | Content |
|---|---|
| 0 | control and status |
| 1 | reserved |
| 2 | buffer 1 size, bits 12:0 |
| 3 | reserved |
| 4, 5 | buffer 1 physical address, low then high |
| 6, 7 | next descriptor physical address, low then high |

Control word bits:

| Bit | Name | Meaning |
|---|---|---|
| 1 | DIC | disable completion interrupt for this descriptor |
| 2 | LD | last descriptor |
| 3 | FD | first descriptor |
| 4 | CH | word 3 (or words 6/7) is a valid next pointer |
| 5 | ER | end of ring; only used when the ring wraps |
| 30 | CES | card error summary, written by the IDMAC |
| 31 | OWN | the IDMAC owns this descriptor |

Rules the hardware requires:

- The first descriptor has FD; the last has LD and must not have CH or DIC.
  Intermediate descriptors have CH and DIC.
- Set OWN last, after the size, address and next pointer, so the IDMAC cannot
  fetch a half-written descriptor.
- A descriptor moves at most the number of bytes that fit in the 13-bit size
  field. Keep each buffer to 4096 bytes, which is the largest the reference
  drivers use and well below the field limit.
- Before reusing a descriptor, wait until the IDMAC has cleared its OWN bit.
  The clear is asynchronous. Overwriting a descriptor that is still owned
  corrupts the transfer.
- The descriptor list and every buffer it points at must be physically
  contiguous as seen by the IDMAC and reachable with the address width from
  `HCON`.
- A ring can wrap with ER; a linear chain is simpler and is enough for a fixed
  maximum transfer size.

### Memory visibility

The IDMAC is a bus master and does not snoop the CPU caches on this SoC: the
device tree marks neither controller `dma-coherent`, and the reference drivers
perform cache maintenance on the descriptor ring and data buffers **[GPL]**.
Consequences for a port:

- A descriptor written into a write-back cached page can still be only in the
  cache when the IDMAC fetches it. The IDMAC then sees OWN = 0 and stops without
  transferring anything, without setting the descriptor-unavailable bit, and
  without an interrupt. The transfer looks exactly like a card that never
  answered.
- The descriptor ring should be mapped uncached (the kernel has
  `vm_set_area_memory_type` for this; the USB stack has an aarch64 helper that
  cleans the lines first and then remaps the area non-cacheable), or cleaned
  before every `PLDMND` write.
- Read buffers must be invalidated before the IDMAC writes them (or be mapped
  non-cacheable), and write buffers cleaned before the command. Otherwise the
  CPU can read stale data after a successful transfer.
- The same applies to the descriptor ring on `sdio0`.

This is the highest-value thing to verify first when a data transfer hangs: if
`DSCADDR` stays at the ring base and `TCBCNT` stays 0, the IDMAC never consumed
a descriptor.

## Error handling

| Condition | Source | Meaning | Recovery |
|---|---|---|---|
| response timeout | `RINTSTS` bit 8 | no response within the programmed time. Normal while probing an empty slot. | command-specific; ignore during probe |
| response CRC | bit 6 | response CRC mismatch or corrupted response | retry once, then reset the card |
| response error | bit 1 | malformed response end bit | retry, then reset |
| command done | bit 2 | command accepted; does not mean the card accepted the command | decode R1 for R1 responses |
| data over | bit 3 | `BYTCNT` reached 0 | success |
| data read timeout | bit 9 | the card did not deliver data within the data timeout | stop, reset data path, re-init card |
| data CRC | bit 7 | corrupted data block | retry; repeated CRC errors at speed mean the clock or phase is wrong |
| start/end bit error | bits 13, 15 | signal integrity or sampling error | lower the clock, check phase |
| FIFO under/overrun | bit 11 | the DMA could not keep up with the FIFO | check watermarks, DMA enable, descriptor chain |
| host starvation | bit 10 | write path waited too long for data from the host | same as above |
| hardware locked write | bit 12 | write to a locked register | software bug; do not retry blindly |
| auto CMD12 done | bit 14 | the controller's stop command completed | check the card state with CMD13 |
| descriptor unavailable | `IDSTS` bit 4 | the IDMAC reached an unowned descriptor after starting | rebuild the ring, clear status, retry |
| fatal bus error | `IDSTS` bit 2 | the IDMAC could not access memory | check addresses and the address width, reset the IDMAC |

Recovery after a data error should be, in order: clear `CTRL` bits 5 and 25,
software-reset `BMOD`, reset FIFO and DMA (`CTRL` bits 1 and 2), clear
`RINTSTS` and `IDSTS`, rebuild the descriptors, then retry. If the card itself
was left in a data state, send CMD12 or CMD13 before the next data command; a
card stuck in the data state rejects the next transfer, and that rejection is
again visible only in R1, not in the controller status.

A response timeout while probing an empty slot is expected and must not reset
the controller.

## Observed behaviour on this board

Measured 2026-11-26 on the Pinebook Pro with RenkuOS built from
`pinebook/debug-screen`:

- The controller is found from the FDT node, resets, and runs at the 400 kHz
  identification clock. CMD0/CMD8/ACMD41/CMD2/CMD3 complete, the card is
  identified and published. So the command path, the card clock and the
  response path all work at 400 kHz.
- The first multi-block read (CMD18) then never raises data-over and never
  raises any data-error bit within the driver's 5 s software timeout. The card
  clock at that point was derived from an assumed 50 MHz `ciu`, not a measured
  one.
- On `sdio0` (same controller, different node) Debian reports IP revision
  `0x270a`, a 32-bit IDMAC and a 256-word FIFO.

The hang has two leading explanations, and the counters above distinguish them:

1. **The card rejected the command.** If the R1 word has an error bit set, the
   card sends no data; the controller stays quiet and the software timeout is
   the only symptom. Likely causes are an address outside the card, the wrong
   addressing mode (byte versus sector), or a card left in the wrong state.
2. **The IDMAC never consumed a descriptor.** If the descriptor ring is cached
   and the IDMAC reads stale memory, or the ring was overwritten while owned,
   the controller waits for a DMA that never comes. No card-side error appears
   because the card did what it was asked.

A third possibility, a card clock far outside the expected range, is less
likely because CMD18 was answered; it would more often produce CRC or
start/end-bit errors once data starts.

### Debian reference on the same board

Debian 13, kernel 6.12.115, 2026-11-26, with the SD card in the slot and the
AP6256 on `sdio0`:

| Node | Card clock | Bus | Timing | `ciu` (clk_summary) |
|---|---|---|---|---|
| `mmc1` (`sdmmc`) | 25 MHz | 4-bit | legacy, 3.3 V | `clk_sdmmc` 50 MHz |
| `mmc0` (`sdio0`) | 148.5 MHz | 4-bit | SDR104, 1.8 V | `clk_sdio` 297 MHz |

Both `ciu` clocks are exactly twice the card clock, which confirms the fixed
divide-by-2 model. The working divider is bypass (`CLKDIV` = 0): the
controller clock is `ciu` / 2 and the card sees the requested rate. The
controller register snapshot (from the kernel's MMC debugfs) shows
`CTRL` = `0x02000030` (interrupt enable, DMA enable, IDMAC), `CLKENA` =
`0x00000001` on the SDIO function and `0x00010001` (low-power bit set) on the
SD function, and `INTMASK` = `0x0100b7cf` on the SDIO function — bit 24 is the
SDIO interrupt.

The SD card is in legacy 25 MHz timing in the reference (the card does not
negotiate high speed), so this observation does not prove 50 MHz. The
RenkuOS driver's divider formula (N = ceil(`ciu` / (2F))) with `ciu` = 50 MHz
gives N = 1 for a 25 MHz request, which the model above makes 12.5 MHz: half
the reference card clock. The correct value for `ciu` = 2F is N = 0.

The controller's raw registers are best read through the kernel's MMC debugfs
(`ios`, `regs`). A `/dev/mem` read of the controller window stalled this
Debian unit during the observation run, so the raw `CLKDIV`/`CTYPE`/phase
values were not captured; the clock/width/timing above come from `ios` and
`clk_summary`.

A second sample (2026-11-27) with the SD slot empty and the same WiFi module
adds the controller revision and the phase settings:

- Both DW-MMC instances report `Version ID is 270a` (DW MMC 2.70a):
  `fe310000` (`sdio0`) and `fe320000` (`sdmmc`). The eMMC is a different
  controller (`rockchip,rk3399-sdhci-5.1`, `arasan,sdhci-5.1`) using ADMA, so
  `VERID` there is the Arasan IP's, not DW-MMC's.
- With the SD slot empty, `mmc1` sits at 0 Hz and `clk_sdmmc` idles at 800 kHz;
  `clk_sdio` stays at 297 MHz with `sdio_drv`/`sdio_sample` at 148.5 MHz.
- The drive/sample branches are enabled and their phase values are visible in
  `clk_summary`: `sdio_drv` 180°, `sdio_sample` 0° at SDR104; `sdmmc_drv` 90°,
  `sdmmc_sample` 0° while the slot is idle. Treat the phase numbers as the
  reference tuning for this board, not as constants for every card.
- The eMMC runs HS200 at a 200 MHz card clock (`clk_emmc`), with
  `aclk_emmc` at 198 MHz.

### Card identity and health

Debian 13, kernel 6.12.115, 2026-11-27, from the MMC device sysfs:

| Device | Field | Value |
|---|---|---|
| eMMC `mmcblk2` | name / manufacturer | `DA4128` / `0x45` (SanDisk) |
| eMMC | OEM / serial | `0x0100` / omitted |
| eMMC | firmware / hardware rev | `0x3536323330613137` ASCII "56230a17" / `0x0` |
| eMMC | manufacturing date | 02/2019 |
| eMMC | `life_time` | `0x01 0x01` |
| eMMC | `pre_eol_info` | `0x01` |
| SD `mmcblk1` | name / manufacturer | `SU32G` / `0x03` (SD) |
| SD | OEM / serial | `0x5344` "SD" / omitted |
| SD | hardware rev / date | `0x8` / 11/2011 |
| SD | capacity | 29.7 GiB (32 GB class) |

Both `life_time` bytes are `0x01`, the first wear bucket in the eMMC
specification's encoding, and `pre_eol_info` is `0x01` (normal). The raw
values are what the kernel exposes; treat the first bucket as low wear, not
as a precise percentage. The eMMC is a 116.5 GiB device carrying the Debian
root; the SD card is a separate 32 GB card.

## Quirks and unknowns

- **quirk (observed):** the controller's card-detect input is not connected to
  the SD slot; card detect is GPIO0_A7, active low. `CDETECT` reading 0 means
  "card present" for the controller, but on this board it says nothing useful.
- **quirk (observed):** the `ciu` rate is not described by the device tree. The
  `assigned-clock-rates` in the `sdmmc` node is for `HCLK_SD`, not for `ciu`.
  Any divider computed from an assumed rate is a guess.
- **quirk (inferred, both driver families agree):** the fixed divide-by-2
  between `ciu` and the controller. `CLKDIV` = 0 is bypass of the controller
  clock, not of `ciu`.
- **quirk (inferred):** the IDMAC is not cache-coherent. See "Memory
  visibility". This is the first thing to test after reading the counters.
- **quirk (inferred):** an R1 error is invisible to the controller. A rejected
  read produces no controller error, only a timeout.
- **observed:** both DW-MMC hosts report revision `270a`; the eMMC is an Arasan
  SDHCI 5.1 controller with ADMA, outside the DW-MMC register model.
- **observed:** the drive/sample phases in use are SD 90°/0° and SDIO 180°/0°.
- **unknown:** the rate U-Boot leaves in `SCLK_SDMMC`, and therefore the real
  card clock at 400 kHz and at the transfer speed. Linux's final rates are
  known; the handover rates are not.
- **unknown:** whether the SD card in use is byte- or sector-addressed; the
  stack decides from the OCR CCS bit, but the R1 word from a failed read would
  confirm it.
- **not attempted:** the CMD11 voltage switch and 1.8 V signalling. The SD node
  claims SDR50 and the Wi-Fi node SDR104, but both need the RK808 LDO4 set to
  1.8 V and, for SDR104, sample-phase tuning. Bring-up can stay at 3.3 V.

## Test plan

The goal is to distinguish "the card sent nothing" from "the controller never
asked the IDMAC", in one boot.

### Before any data command

Read and log: `VERID`, `HCON` (IDMAC width), `FIFOTH`, `CLKDIV`, `CLKENA`,
`CTYPE`, `PWREN`, `TMOUT`. Compute the real card clock from the measured `ciu`
rate, not the assumed one. Success: the values match the configuration the
driver intended, and the computed clock is at or below the request.

### The single-block read

Read one 512-byte block from LBA 0 with CMD17 into a buffer whose physical
address is known. Immediately after issuing the command, and again after the
timeout, read:

- `RINTSTS` and `MINTSTS`
- `IDSTS` / `IDSTS64`
- `STATUS` (card busy, FIFO count)
- `BYTCNT`, `TCBCNT`, `TBBCNT`
- `DSCADDR`, `BUFADDR`
- `RESP0` (the R1 word)

Interpretation:

| Observations | Conclusion |
|---|---|
| `TCBCNT` = 512, `BYTCNT` = 0, data-over set, data matches | correct |
| `TCBCNT` = 0, `DSCADDR` = ring base, `BUFADDR` = 0 | IDMAC never consumed a descriptor: coherency/OWN/ring problem |
| `TCBCNT` = 0, `DSCADDR` advanced, no data-over | controller fetched descriptors but the card sent nothing: decode R1 |
| `TCBCNT` > 0 but `TBBCNT` = 0 | data crossed the card interface but not the host interface: DMA/FIFO problem |
| `TCBCNT` = 0, R1 has an error bit | the card rejected the command: fix addressing or card state |
| CRC or start/end-bit errors | clock too fast, phase wrong, or signal integrity |

A correct single-block read is the gate. Do not move to multi-block until it
passes.

### Coherency check

If the descriptor base never advances, repeat the same read with the descriptor
ring mapped non-cacheable (or cleaned immediately before `PLDMND`). If the
transfer then works, the problem is memory visibility, not the card or the
clock.

### Multi-block and clock sweep

Once CMD17 passes, repeat with CMD18 and auto CMD12. Then repeat at each speed
the card supports in this order: 400 kHz, 25 MHz, 50 MHz, and only after that
the UHS modes. At each step record the derived card clock and any CRC errors.
A speed at which CRC or start/end-bit errors appear marks the limit; do not
raise the clock past it.

### Regression minimum

The smallest test worth keeping: identify the card, read LBA 0 with CMD17, read
several blocks with CMD18, and compare the data with what the same card holds.
That catches a stale descriptor, a wrong clock, a broken chain and an
addressing-mode error.

## Open questions

1. What is the real `ciu` rate after U-Boot, and how can RenkuOS read it before
   the CRU driver exists? The reference rates are `clk_sdio` 297 MHz and
   `clk_sdmmc` 50 MHz (card present) / 800 kHz (slot empty), read from the CRU.
   A RenkuOS driver has to read the same registers; there is no cached value to
   inherit.
2. Is the IDMAC on the RK3399 coherent? The absence of `dma-coherent` and the
   reference drivers' cache maintenance say no; a boot with an uncached ring
   proves it.
3. Does the SD card in use report sector addressing (OCR CCS = 1)? The R1 word
   of a failed read will show it.
4. ~~Are `SCLK_SDMMC_DRV` and `SCLK_SDMMC_SAMPLE` running?~~ Closed: yes, and
   enabled for both hosts. Phases: SD `drv` 90° / `sample` 0°; SDIO `drv` 180° /
   `sample` 0°.
5. ~~Is `sdmmc` the same revision as `sdio0`?~~ Closed: both report DW-MMC
   2.70a (`270a`). The eMMC is a separate Arasan SDHCI 5.1 controller.
6. Is `PWREN` bit 0 required at all on this board, given that the slot supply is
   a fixed always-on regulator? It should be set anyway, but the answer matters
   if the controller ever needs to be powered down.
