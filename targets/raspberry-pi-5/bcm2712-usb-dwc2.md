# BCM2712 DWC2 USB controller on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 DWC2 host)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of `dmesg`,
  `/sys/kernel/debug/usb/devices`, `/sys/bus/usb`, `/proc/iomem`,
  `/proc/interrupts`, sysfs and the live device tree.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. USB, PHY, clock, power
  and FIFO values only.
- FreeBSD `sys/dev/usb/controller/dwc_otg.c`; NetBSD/OpenBSD `dwc2`
  (BSD-2-Clause): generic DWC2 host behaviour and register map.
- Linux mainline `drivers/usb/dwc2/` and the BCM2712 device tree (GPL-2.0),
  facts only, marked [GPL].
- No public BCM2712 or Synopsys DWC2 datasheet exists. Source hierarchy:
  [`sources.md`](sources.md).

Related: `platform-overview.md`, `rp1-usb-xhci.md`,
`bcm2712-clocks-power.md`.

## Hardware overview

BCM2712 contains a Synopsys DWC2 controller in addition to the two DWC3
controllers inside RP1. On this board DWC2 is configured as a host
controller and exposes one USB2 root hub. It is not the controller used by
the PocketTerm35 keyboard, which is on the RP1 xHCI path.

| Property | Value |
|---|---|
| CPU window | `0x1000480000`, 64 KiB |
| Compatible | `brcm,bcm2835-usb` |
| Linux driver | `dwc2` |
| Mode | host (`dr_mode = "host"`) |
| Interrupt | GIC SPI 73; Linux IRQ 34 |
| Clock | `otg`, fixed 480 MHz |
| Power domain | USB, index 6 in `bcm2712-pm` |
| PHY | `usb-nop-xceiv` |
| Root hub | bus 1, 480 Mb/s, one port |

The BCM2712 window, IRQ, clock and power-domain values above come from the
Linux device tree and are `[GPL]` facts. The root hub and attached device
are observed.

The device tree also sets the DWC2 FIFO sizes:

- `g-rx-fifo-size = 0x22e` (558).
- `g-np-tx-fifo-size = 0x20` (32).
- `g-tx-fifo-size = <0x200 0x200 0x200 0x200 0x200 0x100 0x100>`.

## Host register map

The DWC2 core has a global register block followed by a host block. Offset
0 is the core base at `0x1000480000`.

| Offset | Register | Purpose |
|---|---|---|
| `0x000` | `GOTGCTL` | OTG control |
| `0x004` | `GOTGINT` | OTG interrupt |
| `0x008` | `GAHBCFG` | AHB configuration and DMA |
| `0x00c` | `GUSBCFG` | PHY selection and USB configuration |
| `0x010` | `GRSTCTL` | Core reset, FIFO flush and AHB idle |
| `0x014` | `GINTSTS` | Global interrupt status |
| `0x018` | `GINTMSK` | Global interrupt mask |
| `0x024` | `GRXFSIZ` | RX FIFO depth |
| `0x028` | `GNPTXFSIZ` | Non-periodic TX FIFO start and depth |
| `0x100` | `HPTXFSIZ` | Periodic TX FIFO start and depth |
| `0x400` | `HCFG` | Host clock select, periodic schedule and frame list |
| `0x408` | `HFNUM` | Frame number and remaining time |
| `0x410` | `HPTXSTS` | Periodic TX status |
| `0x414` | `HAINT` | Host channel interrupt |
| `0x418` | `HAINTMSK` | Host channel interrupt mask |
| `0x440` | `HPRT` | Port control and status |
| `0x500 + 32*n` | `HCCHAR(n)` | Channel characteristics |
| `0x508 + 32*n` | `HCINT(n)` | Channel interrupt |
| `0x50c + 32*n` | `HCINTMSK(n)` | Channel interrupt mask |
| `0x510 + 32*n` | `HCTSIZ(n)` | Transfer size, packet count and PID |
| `0x514 + 32*n` | `HCDMA(n)` | DMA address |

`GRSTCTL` provides `AHBIDLE`, `CSFTRST`, `RXFFLSH` and `TXFFLSH` with a TX
FIFO number. `HPRT` carries connect, enable, reset, speed, power and
over-current bits. `HCCHAR` carries the device address, endpoint number,
direction, endpoint type, maximum packet size and split-transaction fields.

## Initialisation sequence

The sequence below follows the BSD DWC OTG/DWC2 drivers.

1. **Power and clock.** Enable BCM2712 USB power domain 6, enable the fixed
   480 MHz `otg` clock, and attach the PHY.
2. **Reset the core.** Wait for `GRSTCTL.AHBIDLE`, assert
   `GRSTCTL.CSFTRST`, wait for it to clear, then wait for `AHBIDLE` again.
3. **Configure the PHY and AHB.** Program `GUSBCFG` for the selected PHY
   interface and turnaround time; enable DMA and the required AHB burst in
   `GAHBCFG`.
4. **Size the FIFOs.** Program `GRXFSIZ` for the RX FIFO, `GNPTXFSIZ` for
   the non-periodic TX FIFO and `HPTXFSIZ` for the periodic TX FIFO. Flush
   the RX FIFO and the TX FIFOs with `GRSTCTL`.
5. **Host configuration.** In `HCFG`, select the FS/LS clock (30–60 MHz,
   48 MHz or 6 MHz), enable the periodic schedule if periodic transfers are
   used, and set the frame-list size. Select host mode in `GUSBCFG`.
6. **Interrupts.** Enable `HCHINT`, `PRTINT`, `ENUMDONE`, `USBRST`, `SOF`,
   `RXFLVL` and `NPTXFEMP` in `GINTMSK`, then enable the per-channel masks
   in `HAINTMSK` and `HCINTMSK` as channels are used.
7. **Power and reset the port.** Set `HPRT.PRTPWR`, wait for the port to
   settle, assert `HPRT.PRTRST`, wait, clear it, and poll until
   `HPRT.PRTENA` is set. Read `HPRT.PRTCONNSTS` and the speed bits.
8. **Run a transfer.** For a free channel, program `HCCHAR` with the device
   address, endpoint number, direction, endpoint type, maximum packet size
   and split fields; program `HCTSIZ` with the transfer size, packet count
   and PID; program `HCDMA` with the buffer address; set `HCCHAR.CHEN`.
9. **Complete the transfer.** Wait for `HAINT`/`HCINT`, check
   `HCINT.XFERCOMPL`, `HCINT.CHHLTD`, `HCINT.STALL`, `HCINT.NAK` and the
   error bits, clear the channel interrupt, and free the channel.
10. **Data FIFO.** On `RXFLVL`, read the receive status word and the data.
    On a TX FIFO-empty interrupt, refill the channel FIFO.

At capture bus 1 carried one full-speed device: `1209:0001`, a composite
CDC ACM + HID + USB-audio device. The root hub reports one port.

## Runtime operations

**Port and root hub.** `HPRT` reports connect, enable, speed, power and
over-current. A port reset must leave `PRTENA` set before enumeration.
The root hub has one port; its physical socket mapping is not established.

**Channels.** A channel is the unit of transfer. Periodic endpoints
(interrupt and isochronous) use the periodic frame list and `HPTXFSIZ`;
control and bulk endpoints use the non-periodic path and `GNPTXFSIZ`.
Allocate a free channel, program `HCCHAR`, `HCTSIZ` and `HCDMA`, set
`CHEN`, and release the channel after `CHHLTD`.

**FIFOs.** The RX FIFO receives all traffic. The non-periodic and periodic
TX FIFOs are sized separately at init. A channel that is not serviced before
its FIFO drains produces an underrun; a channel that is not drained produces
an overrun.

**Interrupts.** `GINTSTS.HCHINT` points at `HAINT`; read `HCINT` for the
specific channel. `PRTINT` covers port changes, `USBRST` covers bus reset,
`ENUMDONE` covers speed enumeration, `RXFLVL` covers received data, and
`NPTXFEMP`/`PTXFEMP` cover TX FIFO space.

**PIO and DMA.** Small transfers can use the channel FIFO directly; larger
transfers use `HCDMA`. The DMA address must be reachable by the controller.

**Suspend and resume.** Stop the periodic schedule, quiesce the channels,
and follow the PHY suspend sequence. Resume reverses it and re-powers the
port.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| Root hub missing | Power domain, clock or core reset failed | Enable domain 6, enable `otg`, reset the core |
| Port connect but no enable | VBUS, reset or PHY fault | Check `HPRT`, re-power and reset the port |
| Device does not enumerate | No VBUS, port not powered, or signal fault | Check the port power and the PHY |
| Port over-current | VBUS fault or excessive load | Clear the condition and re-power the port |
| Channel halted with `STALL` | Endpoint refused the request | Clear the halt and report to the class driver |
| Channel halted with `NAK` | Endpoint busy | Retry later; do not spin |
| `BABBLE` / frame overrun | Device sent too much data or the frame overran | Reset the channel and retry |
| Transaction / data-toggle error | Signal integrity or lost handshake | Reset the channel and retry |
| FIFO overrun | RX FIFO not drained | Service `RXFLVL` faster or enlarge the RX FIFO |
| FIFO underrun | TX FIFO drained before service | Refill on `NPTXFEMP`/`PTXFEMP` |
| Periodic allocation failure | Periodic schedule over-committed | Reduce the periodic bandwidth |

## Quirks and unknowns

- `quirk (observed)` — DWC2 is a separate USB2 host from the two RP1 DWC3
  controllers; it is not the keyboard path.
- `quirk (observed)` — the device tree uses `usb-nop-xceiv` as the PHY and
  does not describe VBUS or over-current control.
- `quirk (observed)` — Linux reports missing `vusb_d` and `vusb_a` supplies
  and falls back to dummy regulators.
- `bench` — which physical socket, if any, is wired to the DWC2 port.
- `bench` — VBUS switch, over-current detection and polarity.
- `bench` — the real PHY configuration and whether it is shared with the
  RP1 controllers.
- `bench` — the optimal FIFO split between RX, non-periodic TX and periodic
  TX for this board's traffic.

## Test plan

- The DWC2 root hub must appear as bus 1 at 480 Mb/s.
- A full-speed device must enumerate on the port.
- A high-speed device must enumerate at 480 Mb/s if the port and PHY support
  it.
- Control, bulk and interrupt transfers must complete through separate
  channels; exercise a periodic and a non-periodic endpoint.
- Force a channel `STALL` and a `NAK` and confirm the channel is reclaimed
  and the transfer can be retried.
- Fill and drain both TX FIFOs and confirm no overrun/underrun under load.
- Over-current must be observable by loading VBUS through a protected load.
- Suspend and resume must preserve the root hub.

Failure modes: a port that connects but never enables (reset or VBUS), a
channel that halts with no `HCINT` (interrupt mask), a transfer that stalls
after the first packet (wrong `HCTSIZ` packet count), and a FIFO overrun
under a burst.

The minimum regression check is the bus-1 root hub, one enumerated device,
and one bulk and one interrupt transfer.

## Open questions

- Which external socket is connected to DWC2 is a board-wiring check; the
  DT describes the controller but not the socket.
- VBUS and over-current control on that socket need a schematic or a bench
  check; the DT supplies only dummy regulators.
- Whether the DWC2 PHY is independent of the RP1 USB PHYs is a bench check.
- There is no public DWC2 datasheet; the FreeBSD `dwc_otg` and Linux DWC2
  drivers are the references. What the real PHY needs beyond
  `usb-nop-xceiv` is a bench check.
