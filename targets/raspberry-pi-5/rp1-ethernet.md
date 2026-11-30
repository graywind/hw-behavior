# RP1 Ethernet on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (RP1 GEM + BCM54213PE PHY)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of `dmesg`,
  `/proc/iomem`, `/proc/interrupts`, sysfs and the live device tree. The
  link had no carrier at capture.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. Ethernet, PHY, clock,
  GPIO and interrupt values only.
- RP1 Peripherals datasheet RP-008370-DS-1 §7 (CC BY-ND 4.0): Ethernet and
  `eth_cfg` register map.
- `aphor/FreeBSD15-RPi5-modules` `rp1_eth_hw.h`, `rp1_eth_cfg.c` and
  `doc/RP1_ETH_HARDWARE.md` (BSD-2-Clause): GEM register offsets, eth_cfg
  bring-up and RGMII status.
- FreeBSD `sys/dev/cadence/if_cgem.c`, `if_cgem_hw.h` (BSD-2-Clause): GEM
  descriptor, init, RX/TX and error reference.
- Xilinx UG585 and UG1087 (public): Cadence GEM register reference used by
  the BSD header.
- FreeBSD and NetBSD `sys/dev/mii/brgphy.c`, `brgphyreg.h` (BSD-2/BSD-3):
  BCM54213PE identification, shadow registers and RGMII controls.
- The full BCM54213PE datasheet is NDA-only; only the public product
  overview and the BSD PHY driver were used.
- Source hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `rp1-pcie.md`, `rp1-gpio-pinctrl.md`,
`bcm2712-clocks-power.md`.

## Hardware overview

The wired Ethernet controller is the Cadence GEM inside RP1, not a BCM2712
block. It reaches the RJ45 jack through an external Broadcom BCM54213PE PHY
in RGMII-ID mode. The controller uses RP1 clock and reset resources and
raises one RP1 interrupt line.

| Property | Observed value |
|---|---|
| RP1-local address | `0x40100000` |
| CPU address | `0x1f00100000` |
| Window | 16 KiB |
| Compatible | `raspberrypi,rp1-gem`, `cdns,macb` |
| Linux driver | `macb` |
| Interface name | `end0` |
| Controller revision | Cadence GEM `0x00070109` |
| Interrupt | RP1 line 6, Linux IRQ 113 |
| PHY | Broadcom BCM54213PE, MDIO address 1 |
| PHY mode | RGMII-ID |
| PHY interrupt | Polled (`irq=POLL`) |
| PTP | GEM PTP timer registered |

The Ethernet, PHY, clock, GPIO and interrupt values above that come from the
GPL device tree are **[GPL]**; the RP1 datasheet and BSD driver are the
independent references.

The MAC address is programmed from board OTP and is not recorded here.

## Register map

Two blocks are used. `eth_cfg` is the RP1 wrapper; the Cadence GEM core is
behind it. Both are APB windows at RP1-local addresses.

| Block | RP1-local | CPU address | Atomic |
|---|---|---|---|
| `eth` (GEM core) | `0x40100000` | `0x1f00100000` | no |
| `eth_cfg` (RP1 wrapper) | `0x40104000` | `0x1f00104000` | yes |

### ETH_CFG registers

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `CONTROL` | Memory power-down, bus-error passthrough, TSU increment/master |
| `0x04` | `STATUS` | RGMII link, speed and duplex; illegal-AXI-length flags |
| `0x08`–`0x10` | `TSU_TIMER_CNT0/1/2` | 94-bit TSU counter, low/mid/high |
| `0x14` | `CLKGEN` | RGMII TX clock generator enable/kill, duty correction, speed override |
| `0x18` | `CLK2FC` | Routes the TX or RX RGMII clock to the frequency counter |
| `0x1c` | `INTR` | Raw interrupt flags |
| `0x20` | `INTE` | Interrupt enable |
| `0x24` | `INTF` | Interrupt force |
| `0x28` | `INTS` | Masked/forced interrupt status |

`STATUS` fields:

| Bits | Field | Meaning |
|---|---|---|
| 5 | `AWLEN_ILLEGAL` | AXI write longer than 16 beats; block reset may be needed |
| 4 | `ARLEN_ILLEGAL` | AXI read longer than 16 beats; block reset may be needed |
| 3 | `RGMII_DUPLEX` | 1 = full duplex |
| 2:1 | `RGMII_SPEED` | 0 = 10 Mb/s, 1 = 100 Mb/s, 2 = 1 Gb/s |
| 0 | `RGMII_LINK_STATUS` | PHY link |

`CLKGEN` fields:

| Bits | Field | Meaning |
|---|---|---|
| 9 | `TXCLKDELEN` | Adds delay to `rgmii_tx_clk` |
| 8 | `DC50` | Duty-cycle correction for odd divisors |
| 7 | `ENABLE` | Starts/stops the clock generator cleanly (reset 1) |
| 6 | `KILL` | Asynchronously kills the generator |
| 5:4 | `SPEED_FROM_MAC` | Read-only copy of the MAC speed |
| 3 | `SPEED_OVERRIDE_EN` | Use `SPEED_OVERRIDE` instead of the MAC speed |
| 1:0 | `SPEED_OVERRIDE` | 0 = 10 Mb/s, 1 = 100 Mb/s, 2 = 1 Gb/s |

`INTR`/`INTE` bits: 12 TSU timer compare, 11 SOF RX, 10 Sync RX, 9 Delay
Request RX, 8 PDelay Request RX, 7 PDelay Response RX, 6 SOF TX, 5 Sync TX,
4 Delay Request TX, 3 PDelay Request TX, 2 PDelay Response TX, 1 wake-on-LAN,
0 top-level Ethernet.

### GEM core registers

The GEM register block is the Cadence GEM map. Offsets below are the ones
this board's driver needs; the full map is in the Cadence/Xilinx reference.

| Offset | Register | Purpose |
|---|---|---|
| `0x000` | `NET_CTRL` | RX/TX enable, MDIO enable, loopback, statistics control |
| `0x004` | `NET_CFG` | GbE enable, full duplex, speed, MDC divider, checksum offload, RX buffer offset |
| `0x008` | `NET_STAT` | MDIO idle, PCS link, autonegotiation result |
| `0x00c` | `USRIO` | RGMII selection (write-only on this block) |
| `0x010` | `DMA_CFG` | RX buffer size, checksum generation, burst length, address width |
| `0x014` | `TX_STAT` | TX complete, underrun, retry, collision, AHB error |
| `0x018` | `RX_QBAR` | RX descriptor ring base |
| `0x01c` | `TX_QBAR` | TX descriptor ring base |
| `0x020` | `RX_STAT` | Frame received, overrun, no buffer |
| `0x024` | `INTR_STAT` | Raw interrupt status |
| `0x028` | `INTR_EN` | Interrupt enable |
| `0x02c` | `INTR_DIS` | Interrupt disable |
| `0x030` | `INTR_MASK` | Interrupt mask |
| `0x034` | `PHY_MAINT` | Clause-22 MDIO frame: opcode, PHY address, register, data |
| `0x038` | `RX_PAUSEQ` | Received pause quantum |
| `0x03c` | `TX_PAUSEQ` | Transmit pause quantum |
| `0x080`/`0x084` | `HASH_BOT`/`HASH_TOP` | 64-bit hash filter |
| `0x0a8`–`0x0b0` | `TYPE_ID_MATCH1..3` | Ethernet type filters |

The GEM uses 32-bit descriptors on RP1 because the RP1 PCIe2 inbound DMA
window is 32-bit. The BSD `rp1_eth` driver deliberately does not define the
64-bit descriptor variant.

`NET_CFG` bits needed at bring-up include GbE enable (bit 10), full duplex
(bit 1), speed (bit 0), the MDC divider (bits 20:18: divide by 8, 16, 32,
48, 64, 96, 128 or 224) and the RX buffer offset (bits 15:14). `PHY_MAINT`
uses bit 30 to select clause 22, bits 29:28 for read/write, bits 27:23 for
the PHY address, bits 22:18 for the register address, and bits 15:0 for the
16-bit data.

### Descriptor rings

RP1 uses the 32-bit descriptor format. Each descriptor is two 32-bit words.
The BSD driver uses 256 RX and 256 TX descriptors; that is a software choice,
not a hardware limit.

Receive descriptor:

| Word | Bits | Field | Meaning |
|---|---|---|---|
| 0 | 0 | `OWN` | MAC has written a frame into this buffer |
| 0 | 1 | `WRAP` | Last descriptor in the ring |
| 1 | 12:0 | length | Received frame length |
| 1 | 13 | `BAD_FCS` | Frame had a bad FCS |
| 1 | 14 | `SOF` | Start of frame |
| 1 | 15 | `EOF` | End of frame |
| 1 | 16 | `CFI` | Canonical format indicator |
| 1 | 19:17 | VLAN priority | |
| 1 | 20 | priority detected | |
| 1 | 21 | VLAN detected | |
| 1 | 23:22 | checksum status | 0 none, 1 IP good, 2 TCP good, 3 UDP good |
| 1 | 27:25 | specific address match | |
| 1 | 28 | external address match | |
| 1 | 29 | unicast match | |
| 1 | 30 | multicast match | |
| 1 | 31 | broadcast | |

Software hands a buffer to the MAC by writing the buffer's physical address
with `OWN` clear. The MAC sets `OWN` when it completes the frame. The driver
walks the ring from its tail while `OWN` is set. A frame is delivered only
when `BAD_FCS` is clear and both `SOF` and `EOF` are set.

Transmit descriptor:

| Word | Bits | Field | Meaning |
|---|---|---|---|
| 0 | 31:0 | address | Buffer physical address |
| 1 | 13:0 | length | Segment length |
| 1 | 15 | `LAST_BUF` | Last segment of the frame |
| 1 | 16 | `NO_CRC_APPENDED` | Do not append the FCS |
| 1 | 22:20 | checksum status | Generation result |
| 1 | 26 | `LATE_COLL` | Late collision |
| 1 | 27 | `AHB_ERR` | AHB bus error |
| 1 | 29 | `RETRY_ERR` | Retry limit exceeded |
| 1 | 30 | `WRAP` | Last descriptor in the ring |
| 1 | 31 | `USED` | MAC has finished this descriptor |

A frame may span several descriptors, one per DMA segment. Fill the
descriptors from the last segment backwards, set `LAST_BUF` on the last
segment, set `WRAP` if the chain wraps, and clear `USED` on the first
descriptor last. Then write `NET_CTRL` with `START_TX`. Leave room for at
least twice the maximum segment count; the BSD driver uses eight segments
and defragments a packet that exceeds it.

### PHY

The external PHY is a Broadcom BCM54213PE at MDIO address 1, PHY ID
`0x600d84a2`, in RGMII-ID mode. Its full register map is NDA-only; the
register handling used here is the standard clause-22 set plus the Broadcom
extras recorded by the BSD `brgphy` driver.

The Broadcom shadow-register access uses MII register `0x1C`: bit 15 is the
write enable, bits 14:10 select the shadow, and bits 9:0 carry data. The
RGMII controls are in the AUXCTL shadow `0x07` (`RGMII_SKEW_EN` bit 9) and
the clock-control shadow (`GTXCLK_EN` bit 9, mode control bits 14:10,
`ENA_1000X` bit 0). These are the RGMII delay/clock knobs a driver may need;
the board's actual strap and delay values still require a bench measurement.

## Initialisation sequence

The sequence below is the BSD `rp1_eth` implementation, which forks FreeBSD
`if_cgem`. It is the reference for a RenkuOS driver. Values in brackets are
the observed RP1 clocks and the BSD register choices.

1. **Enable RP1 clocks and map the windows.** `pclk` and `hclk` are
   200 MHz (`clk_sys`), `tx_clk` is 125 MHz (`clk_eth`) and `tsu_clk` is
   50 MHz (`clk_eth_tsu`). If the RP1 clock block has not enabled them, do
   so before touching the GEM.
2. **Reset the PHY.** RP1 GPIO 32 (`ETH_RST_N`) is active low. Drive it low,
   wait at least the 5 ms reset duration from the device tree, then release
   it. Probe the PHY at MDIO address 1 using clause 22.
3. **Reset the GEM.** Write `NET_CTRL = 0`; set `NET_CFG` to the data-bus
   width read from `DESIGN_CFG1` (32, 64 or 128 bit); write
   `NET_CTRL = CLR_STAT_REGS`; clear `TX_STAT` and `RX_STAT` with their
   all-ones masks; mask all interrupts with `INTR_DIS`; clear both hash
   registers; write `TX_QBAR = 0` and `RX_QBAR = 0`; set the MDC divider to
   divide-by-96 in `NET_CFG`; set `NET_CTRL = MGMT_PORT_EN`; write
   `USRIO = 1` to select RGMII.
4. **Allocate the descriptor rings.** Allocate 256 RX and 256 TX
   descriptors plus the null-priority queues in one coherent DMA
   allocation. The ring physical address must fit in 32 bits because the
   RP1 PCIe2 inbound DMA window is 32-bit. Initialise RX `addr` with `OWN`
   and the last descriptor with `WRAP`; initialise TX `ctl` with `USED` and
   the last descriptor with `WRAP`. Program the null queues from the
   `DESIGN_CFG6` queue mask even when those priority queues are unused.
5. **Configure the GEM.** `NET_CFG` = FCS remove, RX buffer offset
   `ETHER_ALIGN`, GbE enable, 1536-byte RX enable, full duplex, optional RX
   checksum offload. Do **not** set `SPEED100` together with `GIGE_EN` for
   1 Gb/s: the RP1 `eth_cfg` clock generator treats `{GIGE_EN,SPEED100} =
   0b11` as undefined and RGMII breaks. `DMA_CFG` = RX buffer size 2048
   bytes, 8 KiB packet buffer, TX packet buffer, 16-beat fixed AHB burst,
   discard when no AHB, optional TX checksum generation. Write both
   `QBAR` registers, enable `TX_EN | RX_EN` in `NET_CTRL`, restore
   `USRIO = 1`, program the station address in `SPEC_ADDR_LOW(0)` /
   `SPEC_ADDR_HI(0)`, mask all interrupts, then enable
   `RX_COMPLETE | TX_USED_READ | HRESP_NOT_OK | RX_USED_READ |
   RX_OVERRUN`.
6. **Fill the receive ring.** Hand the MAC 2048-byte buffers by writing
   their physical address with `OWN` clear; set `WRAP` on the last
   descriptor.
7. **Bring the link up.** Read `BMSR` twice to latch the link bits, then
   program the negotiated speed and duplex into `NET_CFG`. The PHY interrupt
   is polled, so a 1 Hz link poll is sufficient.
8. **Start transmit.** Fill TX descriptors from the last segment backwards,
   set `LAST_BUF` on the last segment, set `WRAP` when the chain wraps,
   clear `USED` on the first descriptor last, then write `NET_CTRL` with
   `START_TX`.

`eth_cfg` also has a clock generator at `0x14`. Keep `ENABLE = 1` and
`KILL = 0`; use `SPEED_FROM_MAC` by default, or `SPEED_OVERRIDE_EN` with a
valid `SPEED_OVERRIDE` of 0/1/2. `TXCLKDELEN` and `DC50` are board timing
knobs. The GEM resets `USRIO` on every `NET_CTRL` write, so restore
`USRIO = 1` after each such write.

## Runtime operations

**Receive.** On `RX_COMPLETE`, or on the fallback poll, walk the RX ring
from the tail while `OWN` is set. Read `ctl`, reject a descriptor with
`BAD_FCS` or without both `SOF` and `EOF`, take the length from bits 12:0,
and pass the buffer up. Hand a fresh buffer back by writing its address
with `OWN` clear. Replenish the ring before delivering packets so the MAC
does not run dry.

**Transmit.** Build one descriptor per DMA segment, fill the chain from the
last segment backwards, set `LAST_BUF` on the last segment and `WRAP` if the
chain wraps, clear `USED` on the first descriptor last, and kick the
transmitter with `NET_CTRL.START_TX`. On completion, descriptors with
`USED` set are reclaimed. An `AHB_ERR` is a bus error and should be logged;
`RETRY_ERR` and `LATE_COLL` are transmit error counters. Skip intermediate
descriptors until `LAST_BUF` so only the first descriptor of a frame is
accounted.

**Interrupt / poll.** Read `INTR_STAT` and write the same value back to
clear the latched bits. Handle `RX_COMPLETE` (receive), `TX_USED_READ`
(reclaim), `HRESP_NOT_OK` (clear `RX_STAT.HRESP_NOT_OK`), `RX_OVERRUN`
(clear `RX_STAT.OVERRUN`), and `RX_USED_READ` (no free buffers: set
`NET_CTRL.FLUSH_DPRAM_PKT`, refill the RX ring, then restart TX if the
send queue is non-empty). Re-enable the handled sources in `INTR_EN`.

**Link.** Read `BMSR` twice to latch the link and autonegotiation bits, then
program `NET_CFG` speed and duplex from the result. The PHY interrupt is not
used; poll at about 1 Hz.

**PTP.** The GEM TSU counter is readable through the `eth_cfg`
`TSU_TIMER_CNT0/1/2` registers. Event-frame timestamps are in the GEM
`PTP_TX_S/NS`, `PTP_RX_S/NS` and peer timestamp registers at
`0x1e0`–`0x1fc`. The TSU control bits are in `eth_cfg.CONTROL`.

**Shared-interrupt fallback.** The BSD/ACPI path routes the GEM interrupt
through a shared GIC SPI 229 that USB activity can hold asserted; a
write-to-IACK cannot reliably re-fire a per-packet MSI, so the BSD driver
adds a 5 ms poll fallback. On the Linux device-tree path the GEM uses RP1
MSI-X line 6 (Linux IRQ 113). A RenkuOS driver must determine which routing
the platform presents and implement the corresponding re-arm or poll.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| No `end0` device | GEM probe failed, clock missing, or RP1 not enumerated | Check `rp1-pcie.md` and the RP1 clock block |
| `PHY_MAINT` never goes idle | MDIO bus stuck or PHY not powered | Check `NET_STAT.MDIO_IDLE`, PHY reset and MDC |
| PHY not found at MDIO 1 | Reset not released, or MDIO address wrong | Drive `ETH_RST_N` high, wait 5 ms, retry |
| Link never comes up | PHY mode mismatch, cable or PHY fault | Verify `rgmii-id`, read BMSR/BMCR, check the PHY |
| `HRESP_NOT_OK` | DMA bus error; the GEM could not complete an AHB transfer | Clear `RX_STAT.HRESP_NOT_OK`, log, reset the GEM if it repeats |
| `RX_OVERRUN` | Receive FIFO overrun | Clear `RX_STAT.OVERRUN`; check clock and DMA bandwidth |
| `RX_USED_READ` | The MAC ran out of receive buffers | Flush DPRAM, refill the RX ring, restart TX |
| TX `AHB_ERR` | Transmit DMA bus error | Log, reset the GEM, reinitialize the rings |
| TX `RETRY_ERR` / `LATE_COLL` | Collision/retry limit | Count as output errors; check PHY and duplex |
| `BAD_FCS` or missing `SOF`/`EOF` | Corrupt or split frame | Drop the frame and count an input error |
| Descriptor ring above 4 GiB | RP1 PCIe2 inbound DMA cannot reach it | Allocate the rings below 4 GiB |
| TX ring full | Not enough descriptors for a maximum segment chain | Reclaim completed TX; if still full, mark the queue active and retry later |
| `AWLEN_ILLEGAL` / `ARLEN_ILLEGAL` | AXI burst longer than 16 beats | Reset the block; check DMA configuration |
| Stuck shared interrupt | Shared SPI 229 held asserted by another device | Use the fallback poll and the MSI-X IACK sequence |

## Quirks and unknowns

- `quirk (observed)` — RP1 enumerates as PCI class `0x020000` (Ethernet),
  but the GEM is only one of its children.
- `quirk (observed)` — the GEM resets `USRIO` on every `NET_CTRL` write.
  Restore `USRIO = 1` (RGMII) after every `NET_CTRL` write, including the
  reset and the `START_TX` kick.
- `quirk (observed)` — the RP1 `eth_cfg` clock generator treats
  `{GIGE_EN, SPEED100} = 0b11` as undefined. For 1 Gb/s set `GIGE_EN = 1`
  and `SPEED100 = 0`; for 100 Mb/s set `SPEED100 = 1` and `GIGE_EN = 0`.
- `quirk (observed)` — the BSD RP1 driver uses MDC divide-by-96, not the
  generic FreeBSD divide-by-48.
- `quirk (observed)` — descriptors and buffer addresses are 32-bit because
  the RP1 PCIe2 inbound DMA window is 32-bit. The descriptor ring must be
  below 4 GiB.
- `quirk (observed)` — GEM_GXL has priority queues that cannot all be
  disabled; program the null RX/TX queues from the `DESIGN_CFG6` queue mask
  even if only queue 0 is used.
- `quirk (observed)` — the BSD/ACPI path shares GIC SPI 229 with USB and
  uses a 5 ms poll fallback because the MSI cannot re-fire reliably. The
  Linux device-tree path uses RP1 MSI-X line 6. Confirm the platform path.
- `quirk (observed)` — the PHY interrupt is polled, not wired as an IRQ.
- `quirk (observed)` — the PHY reset is RP1 GPIO 32, named `ETH_RST_N`,
  active low, with a 5 ms reset duration in the device tree.
- `quirk (observed)` — the device tree sets `cdns,use-aw2b-fill` and limits
  the AXI read/write pipes to 8.
- `bench` — the PHY's actual RGMII delay values; the shadow controls are in
  the PHY section above.
- `bench` — whether the board routes the PHY interrupt pin.
- `bench` — whether the observed 200/125/50 MHz GEM clocks stay stable under
  sustained load.
- `bench` — wake-on-LAN and power-management behaviour.

## Test plan

- `lspci -nn` must show the RP1 endpoint, and the GEM child must bind.
- `end0` must exist with a MAC from OTP.
- The PHY must identify as BCM54213PE at MDIO address 1, PHY ID
  `0x600d84a2`.
- Read back `NET_CTRL`, `NET_CFG` and `USRIO`: `USRIO` must be 1 after every
  `NET_CTRL` write, and 1 Gb/s must not have `SPEED100` set with `GIGE_EN`.
- Both `QBAR` registers must hold a descriptor-ring address below 4 GiB.
- With a cable, the link must train at the expected speed and duplex; then
  remove and reinsert it and confirm the link state and `NET_CFG` change.
- A ping and a sustained transfer must complete without `HRESP_NOT_OK`,
  `RX_OVERRUN`, `RX_USED_READ`, `TX AHB_ERR` or `RETRY_ERR`.
- Send more than 256 frames so both RX and TX rings wrap at least once.
- Confirm the GEM interrupt path in use: RP1 MSI-X line 6 on the DT path, or
  the shared SPI 229 plus fallback poll on the BSD/ACPI path.
- Read a PTP event timestamp and confirm the TSU counter advances.

Failure modes to look for: no link with a valid PHY ID (RGMII mode or strap),
immediate `RX_USED_READ` (ring not replenished), `HRESP_NOT_OK` (DMA address
above 32 bits or bad descriptor), and a stalled receive after 256 frames
(missing `WRAP` bit).

The minimum regression check is PHY identification, link, a ping, and a
transfer that wraps both descriptor rings.

## Open questions

- `eth_cfg` is documented in RP1 datasheet §7. The GEM core map is in the
  Xilinx UG585/UG1087 reference and the BSD `rp1_eth_hw.h`.
- The observed GEM clocks are `pclk`/`hclk` 200 MHz, `tx_clk` 125 MHz and
  `tsu_clk` 50 MHz. The GEM reset line and the divider values are still not
  documented.
- The RGMII delay/clock controls are in the PHY shadow registers above; the
  board's actual strap and delay values need a scope or a link-margin test.
- The PHY has an interrupt capability, but the current driver polls link
  state. Whether the board routes the PHY interrupt is a bench check.
- Wake-on-LAN is a bench check; the PHY and the `eth_cfg` interrupt block
  both mention wake support, but it was not tested.
