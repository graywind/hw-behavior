# EHCI and OHCI from device tree on the RK3399

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- Linux mainline: `drivers/usb/host/ehci-*.c`, `ohci-*.c` and the RK3399 and
  Pinebook Pro device trees (GPL-2.0). Reference only; facts that rest on this
  code are marked **[GPL]**.
- OpenBSD current: `sys/dev/fdt/ehci_fdt.c`, `sys/dev/fdt/ohci_fdt.c` (ISC).
  The FDT attach path: map `reg`, enable clocks, deassert resets, establish the
  IRQ, and no PCI legacy handover.
- RK3399 TRM V1.3 Part 2: Chapter 3 (USB2.0 host), for the host-controller
  integration and the UTMI interface.
- Observation: RenkuOS `pinebook/arm64-fdt-usb`, hardware run 2026-11-26: with
  only xHCI attached the desktop had no keyboard; the internal keyboard is on
  an OHCI controller and the hub and webcam on EHCI.
- EHCI and OHCI register semantics are published specifications; the offsets
  below are from those specifications, not from a driver.

Related: `usb-rk3399-phy.md`, `usb-rk3399-power.md`, `usb-dwc3-host.md`;
RenkuOS branch `pinebook/arm64-fdt-usb`.

## Hardware overview

The RK3399 has two USB2 host controller pairs, separate from the DWC3 blocks:

| Pair | EHCI | OHCI | IRQs (EHCI/OHCI) | PHY |
|---|---|---|---|---|
| host0 | `0xfe380000` | `0xfe3a0000` | 26 / 28 | `u2phy0_host` |
| host1 | `0xfe3c0000` | `0xfe3e0000` | 30 / 32 | `u2phy1_host` |

Each window is 128 KiB. The controllers are plain EHCI and OHCI cores; there
is no PCI function behind them. They share a USB2 PHY host port per pair, and
that PHY must be out of suspend and powered before either controller can see a
device.

The Pinebook Pro device tree enables all four nodes. The Type-C port is on the
DWC3 path, not here; these controllers carry the USB-A ports and the internal
USB2 devices.

Debian 13, kernel 6.12.115, 2026-11-26, on this board: the pair at
`0xfe380000`/`0xfe3a0000` (host0) has the internal keyboard on its OHCI
controller; the pair at `0xfe3c0000`/`0xfe3e0000` (host1) has a USB2 hub and
a UVC camera on its EHCI controller. Each root hub has one port. The DWC3
controllers expose separate 480 Mbps / 5 Gbps root hubs with no devices.

## Register map

### EHCI

The EHCI capability registers start at the base. `CAPLENGTH` at `0x00` gives
the offset of the operational registers; the values in this table assume the
usual `0x20`-byte capability block and must be shifted by `CAPLENGTH` if it is
different.

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `CAPLENGTH` | capability block length, low byte |
| `0x04` | `HCSPARAMS` | port count and port routing |
| `0x08` | `HCCPARAMS` | capabilities |
| `0x20` | `USBCMD` | run/stop, host controller reset (bit 1) |
| `0x24` | `USBSTS` | status; halt (bit 12), interrupt (bit 0) |
| `0x28` | `USBINTR` | interrupt enables |
| `0x2c` | `FRINDEX` | frame index |
| `0x30` | `CTRLDSSEGMENT` | 64-bit addressing segment |
| `0x34` | `PERIODICLISTBASE` | periodic frame list |
| `0x38` | `ASYNCLISTADDR` | asynchronous list head |
| `0x40` | `CONFIGFLAG` | bit 0 routes all ports to the companion |
| `0x44 + 4n` | `PORTSC(n)` | per-port status/control; bit 13 is port owner |

The reset is `USBCMD` bit 1; it self-clears. `USBSTS` bit 12 (HCHalted) must
be clear for the controller to run.

### OHCI

| Offset | Register | Purpose |
|---|---|---|
| `0x00` | `HcRevision` | revision |
| `0x04` | `HcControl` | functional state (bits 7:6), list enables |
| `0x08` | `HcCommandStatus` | host controller reset (bit 0) |
| `0x0c` | `HcInterruptStatus` | interrupt status |
| `0x10` | `HcInterruptEnable` | interrupt enables |
| `0x18` | `HcHCCA` | host controller communication area |
| `0x48` | `HcRhDescriptorA` | root hub descriptor |
| `0x50` | `HcRhStatus` | root hub status |
| `0x54 + 4n` | `HcRhPortStatus(n)` | per-port status/control |

The reset is `HcCommandStatus` bit 0; it self-clears. `HcControl` bits 7:6
select the functional state: 2 = operational. The controller must be in the
operational state before its root hub reports ports.

## Initialisation sequence

1. **Clocks and PHY.** Enable `HCLK_HOSTn` and `HCLK_HOSTn_ARB`, take the
   corresponding USB2 PHY host port out of suspend, and enable its
   `phy-supply`. See `usb-rk3399-phy.md` and `usb-rk3399-power.md`.
2. **Do not touch PCI.** These nodes have no config space, no BARs and no
   legacy handover. Any PCI read in the attach path is wrong for this bus.
3. **EHCI reset.** Clear `USBCMD` run/stop, set `USBCMD` bit 1, poll until it
   clears. Wait for `USBSTS` HCHalted to clear before programming lists.
4. **EHCI configuration.** Set `CTRLDSSEGMENT` if the controller supports
   64-bit addressing, build the periodic and asynchronous lists, and program
   `PERIODICLISTBASE` and `ASYNCLISTADDR`.
5. **Enable the companion route.** The EBCI `CONFIGFLAG` bit 0 routes all
   ports to the companion controller at initialization. With an OHCI pair,
   this is how low- and full-speed devices reach OHCI. The EHCI driver then
   takes a port back for a high-speed device by setting `PORTSC` bit 13
   (port owner) to 0.
6. **OHCI reset.** Set `HcCommandStatus` bit 0, poll until it clears.
7. **OHCI configuration.** Program `HcHCCA`, `HcFmInterval` and the interrupt
   enables, then set `HcControl` functional state to operational.
8. **Interrupts.** Both controllers use level-high GIC SPI interrupts. The
   device tree gives them as four-cell specifiers; the fourth cell is zero on
   this platform.
9. **Start.** Set `USBCMD` run/stop on EHCI and let OHCI run. A port with VBUS
   and a device reports a connection; a low- or full-speed device lands on
   OHCI, a high-speed device on EHCI.

The two controllers of a pair are independent device-tree nodes; there is no
`companion` phandle in these nodes. The pairing is physical: they share the
same USB2 PHY host port. Software must not reset the PHY from either
controller driver; the PHY has its own owner.

## Runtime operations

- **Port ownership.** EHCI `PORTSC` bit 13 = 1 means the companion owns the
  port. The EHCI driver sets it when a low/full-speed device is attached and
  the OHCI driver then handles the port. Clearing it takes the port back for a
  high-speed device.
- **Root hub.** OHCI's root hub is in `HcRhDescriptorA`/`HcRhStatus`; EHCI's
  port status is in `PORTSC`. Both must reflect the same physical port, so a
  reset of one controller must not leave the other with a stale ownership bit.
- **Suspend/resume.** The PHY's `PHY_SUS` and the controllers' suspend bits
  must be changed together. Powering down the PHY under a running controller
  produces a port that looks connected but never transfers.
- **No PCI legacy support.** There is no SMI/legacy handover and no
  `USBLEGSUP` capability. Do not wait for a BIOS to release ownership.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| EHCI reset never clears | PHY asleep or clock gated | `PHY_SUS` = 2, `HCLK_HOSTn` enabled |
| port connects but no transfers | PHY suspended after enumeration, or VBUS off | `PHY_SUS`, 5 V rail |
| low/full-speed device not seen | port not routed to OHCI | EHCI `CONFIGFLAG` bit 0, `PORTSC` bit 13 |
| high-speed device not seen | port still owned by OHCI | `PORTSC` bit 13 must be 0 for EHCI |
| no interrupt | GIC specifier or level trigger mismatch | tree `interrupts`, GIC configuration |
| OHCI reset never completes | PHY/clock not up, or the controller is held in reset | `HcCommandStatus`, PHY state |

A controller reset does not reset the PHY. If a controller is reset, re-read
the port state and the PHY suspend field before assuming the port is usable.

## Observed devices

Debian 13, kernel 6.12.115, 2026-11-27. The USB bus numbers change with probe
order between boots, so identify controllers by address:

| Controller | What is attached | Speed |
|---|---|---|
| OHCI `fe3a0000` (host0 companion) | HAILUCK `258a:001e` keyboard/touchpad | 1.5 Mbit/s |
| OHCI `fe3e0000` (host1 companion) | root hub only | 12 Mbit/s |
| EHCI `fe380000` (host0) | root hub only | 480 Mbit/s |
| EHCI `fe3c0000` (host1) | Genesys Logic `05e3:0608` hub, then Microdia `0c45:6321` webcam | 480 Mbit/s |
| xHCI `fe800000` | USB2 and USB3 root hubs | 480 Mbit/s / 5 Gbit/s |
| xHCI `fe900000` | USB2 and USB3 root hubs | 480 Mbit/s / 5 Gbit/s |

On an earlier boot the same devices appeared on buses 1-4 in a different
order, with the EHCI pair numbered first; do not key anything on the bus
number.

The internal keyboard and touchpad are a **single USB device** on OHCI
(`258a:001e`), not I2C HID. It exposes several HID interfaces: keyboard,
mouse, touchpad, system control, consumer control and a wireless-radio
control. A RenkuOS input stack only needs the USB HID drivers; there is no
separate I2C touchpad driver to write.

The webcam is a Microdia "HP Integrated Webcam" (`0c45:6321`) behind a
Genesys Logic hub on EHCI. It is a standard USB Video Class device; the Linux
kernel binds `uvcvideo`. RenkuOS has a UVC webcam media add-on under
`src/add-ons/media/media-add-ons/usb_webcam/addons/uvc`, so no board-specific
camera driver is needed.

Both xHCI controllers expose USB2 and USB3 root hubs, but no device was
attached to them during the observation. The USB-C port's data role is
managed by the FUSB302 (see `battery-charger.md`); this observation does not
cover a USB-C device. The device trees for the four EHCI/OHCI nodes carry
`phys`/`phy-names` but **no `resets` property**, so there is no per-controller
reset line described for them.

## Quirks and unknowns

- **quirk (observed):** the internal keyboard is on OHCI, while the hub and
  webcam are on EHCI. Attaching only xHCI leaves the machine without input.
  Both drivers must attach for the board to be usable.
- **quirk (inferred):** the EHCI and OHCI nodes have no `companion` link, so
  the port-owner handshake is the only routing mechanism. Software that
  assumes the companion is described in the device tree will not find it.
- **observed:** the internal keyboard is a USB device on host0's OHCI and an
  external hub plus webcam sit on host1's EHCI; the physical USB-A mapping
  still needs a plug test.
- **observed:** none of the four EHCI/OHCI nodes has a `resets` property; only
  the CRU resets exist for the whole block.
- **unknown:** whether either controller needs a board-specific PHY tuning
  value. The device tree gives no tuning properties.
- **unknown:** whether the EHCI controller has the Synopsys port-power quirk
  that some RK3399 revisions need. Both report EHCI 1.00 with no board quirk;
  test with a bus-powered device before relying on port power control.

## Test plan

1. **Attach both.** With a USB keyboard or the internal keyboard, the OHCI
   controller must publish a device; with a hub or webcam, EHCI must. If only
   one attaches, the missing one is usually a clock or PHY problem.
2. **Register sanity.** Read EHCI `CAPLENGTH`, `HCSPARAMS` and `PORTSC`, and
   OHCI `HcRevision`, `HcControl` and `HcRhPortStatus`. Success: `CAPLENGTH`
   is a plausible offset, the port count matches the board, and the root hub
   reports the connected port.
3. **Speed split.** Attach a low-speed device (keyboard) and a high-speed
   device (stick) to the same pair. The low-speed device must appear on OHCI
   and the high-speed device on EHCI; both must enumerate.
4. **Power cycle.** After a cold boot, the PHY wake and the rails must precede
   the controller resets. Enumerate again.
5. **Regression minimum.** Both controllers attach, a low-speed and a
   high-speed device enumerate, and the internal keyboard works. That catches
   a missing clock, a PHY left suspended, a wrong port-owner bit and a
   PCI-only attach path.

## Open questions

1. Which USB-A connector is host0 and which is host1? On the observed boot the
   internal keyboard sat on host0's OHCI and an external hub plus webcam on
   host1's EHCI. The keyboard is an internal device, so host0's port is at
   least partly internal; the two external USB-A ports still need a plug test
   to map.
2. Does the RK3399 EHCI need the Synopsys port-power workaround? Both EHCI
   blocks report version 1.00 under `ehci-platform` and have no board quirk in
   the device tree; the workaround is keyed to a specific `HCCPARAMS` pattern
   that sysfs does not expose, so a bus-powered device test decides.
3. Is `CONFIGFLAG` = 1 required before the OHCI sees ports, or does the
   hardware default already route them? The reference writes it during EHCI
   init; the hardware default is not observable from the running system.
4. Do the two controllers share a reset line, or can one be reset while the
   other runs? The device-tree nodes have no `resets` property, so no
   per-controller reset is described. If a reset is needed, take the CRU's USB
   resets and expect to disturb the companion controller.
