# RP1 USB controllers on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (two RP1 DWC3 controllers)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of `dmesg`,
  `/proc/iomem`, `/proc/interrupts`, `/sys/bus/usb`, sysfs and the live
  device tree.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. USB, DWC3, GPIO and
  interrupt values only.
- RP1 Peripherals datasheet RP-008370-DS-1 §5 (CC BY-ND 4.0): USB host
  configuration and register base addresses.
- FreeBSD/NetBSD/OpenBSD `xhci.c` and `xhci*reg.h` (BSD-2/BSD-3): xHCI
  capability, operational, runtime and doorbell model.
- Linux mainline `drivers/usb/dwc3/` and the xHCI host code (GPL-2.0),
  facts only, marked [GPL].
- Source hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `rp1-pcie.md`, `bcm2712-usb-dwc2.md`,
`rp1-gpio-pinctrl.md`, `bcm2712-clocks-power.md`.

## Hardware overview

RP1 contains two Synopsys DWC3 controllers. Each presents an xHCI host
interface with a USB2 root hub and a USB3 root hub. They are separate from
the BCM2712 DWC2 controller documented in `bcm2712-usb-dwc2.md`.

| Controller | RP1-local | CPU address | Window | RP1 IRQ | Linux bus |
|---|---|---|---|---|---|
| USB0 | `0x40200000` | `0x1f00200000` | 1 MiB | 31 | 2 (USB2), 3 (USB3) |
| USB1 | `0x40300000` | `0x1f00300000` | 1 MiB | 36 | 4 (USB2), 5 (USB3) |

Both nodes use `snps,dwc3`, `dr_mode = "host"`, and the Linux `dwc3`
driver. The xHCI host controller reports HCI version `0x110` (USB 3.0) and
`hcc params 0x0240fe6d`.

Each controller also has a separate configuration window:

| Controller | Config window | CPU address | Host window | CPU address |
|---|---|---|---|---|
| USB0 | `usbhost0_cfg` `0x40160000` | `0x1f00160000` | `0x40200000` | `0x1f00200000` |
| USB1 | `usbhost1_cfg` `0x40164000` | `0x1f00164000` | `0x40300000` | `0x1f00300000` |

The configuration windows are APB and atomic; the host windows are AXI3
and non-atomic. The datasheet identifies the IP as Synopsys `dwc_usb3`
v3.30b, xHCI 1.2, with two downstream ports per controller: one USB2 PHY
and one USB3 PHY. Each controller has 64 device slots and up to 64 periodic
endpoints, four interrupt vectors, and SuperSpeed/High-Speed FIFOs of eight
and three packets. Battery charging (ACA), the xHCI debug port, PHY VBUS
sensing and device mode are not supported.

USB0 has a pinctrl group `vbus1` on RP1 GPIO 42 and 43, named
`USB_VBUS_EN` and `USB_OC_N`. USB1 has no equivalent pinctrl group in the
captured device tree.

## xHCI host register model

Each controller exposes the standard xHCI capability, operational, runtime
and doorbell blocks. Offsets are from the controller base; the operational
base is `CAPLENGTH`, the runtime base is `RTSOFF`, and the doorbell base is
`DBOFF`.

| Block | Offset | Register |
|---|---|---|
| Capability | `0x00` | `CAPLENGTH` (byte) |
| Capability | `0x02` | `HCIVERSION` |
| Capability | `0x04` | `HCSPARAMS1` (slots, interrupters, ports) |
| Capability | `0x08` | `HCSPARAMS2` (ERST max, scratchpads) |
| Capability | `0x0c` | `HCSPARAMS3` |
| Capability | `0x10` | `HCCPARAMS1` (64-bit, context size) |
| Capability | `0x14`/`0x18` | `DBOFF`/`RTSOFF` |
| Operational | `+0x00` | `USBCMD` (run/stop, reset, interrupt enable) |
| Operational | `+0x04` | `USBSTS` (halt, host error, event interrupt, CNR) |
| Operational | `+0x08` | `PAGESIZE` |
| Operational | `+0x14` | `DNCTRL` |
| Operational | `+0x18` | `CRCR` (command ring) |
| Operational | `+0x30` | `DCBAAP` (device context array) |
| Operational | `+0x38` | `CONFIG` (max slots) |
| Operational | `+0x400 + 0x10*n` | `PORTSC(n)` |
| Runtime | `+0x00` | `MFINDEX` |
| Runtime | `+0x20` | `IMAN` (interrupter management) |
| Runtime | `+0x24` | `IMOD` (moderation) |
| Runtime | `+0x28` | `ERSTSZ` |
| Runtime | `+0x30` | `ERSTBA` |
| Runtime | `+0x38` | `ERDP` (event ring dequeue) |
| Doorbell | `+0x04*slot` | Doorbell for slot 0..N |

`PORTSC` carries connect, enable, reset, link state, power and over-current
per port. The controller reports its slot count in `HCSPARAMS1`, its port
count in the same register, and its 64-bit/context-size capability in
`HCCPARAMS1`.

## Initialisation sequence

The sequence below follows the xHCI specification and the BSD xHCI driver.

1. **Bring up the DWC3 core.** Enable the RP1 clocks and resets, configure
   the DWC3 core for host mode in the `usbhost*_cfg` window, and wait for
   the core to report ready before touching the xHCI register set.
2. **Reset the xHCI controller.** Wait for `USBSTS.CNR` to clear, issue
   `USBCMD.HCRST` if required, wait for `USBSTS.HCH` to clear, then wait
   for `CNR` again.
3. **Read the topology.** From `HCSPARAMS1`, take the number of device
   slots, interrupters and ports. From `HCCPARAMS1`, take 64-bit
   capability and context size. From `HCSPARAMS2`, take the maximum ERST
   size and scratchpad count.
4. **Build the rings and contexts.** Allocate the device context base
   array, scratchpads, command ring, event ring and ERST. Write
   `DCBAAP`, `CRCR`, `ERSTSZ`, `ERSTBA` and `ERDP`. Set `CONFIG` to the
   maximum slot count. Program `IMAN`/`IMOD` and start the controller with
   `USBCMD.RS | USBCMD.INTE`.
5. **Power and reset the ports.** If `HCCPARAMS1.PPC` is set, set
   `PORTSC.PP` on each port. For a connected port, set `PORTSC.PR`, wait
   for the reset to complete, and read `PORTSC.PED` and the speed field.
6. **Address and configure a device.** Enable a slot, issue the address
   device command with the input context, read the device descriptor,
   then issue the configure endpoint command for the selected
   configuration.
7. **Run transfers.** Ring the doorbell for the target slot after queuing
   TRBs. Handle command completion, transfer events and port-status-change
   events from the event ring. Advance `ERDP` after consuming events.
8. **Repeat per controller.** USB0 and USB1 are independent controllers
   with their own rings, doorbells and root hubs; each has four interrupt
   vectors.

At capture, a `0624:b020` HID device with three interfaces was present on
USB0's USB2 bus (bus 2). It is the PocketTerm35 kit keyboard, not a bare
board device. Both USB3 buses were empty.

## Runtime operations

**Command ring.** Queue command TRBs on the ring, set `CRCR` cycle state,
and ring the host-controller doorbell. Command completion events return the
command TRB pointer and completion code.

**Event ring.** The controller writes transfer, command-completion and
port-status-change events into the event ring. Read the event TRB, advance
`ERDP`, and write the doorbell for the interrupter when required.

**Slots and endpoints.** A device occupies one slot. The input context
carries the slot and endpoint contexts; the output device context is read
back after the address-device command. Endpoints are configured by the
configure-endpoint command, and streams use the stream context array.

**Ports.** `PORTSC` reports connect, enable, link state and speed. A port
reset must complete before the device is addressed. Port-power control is
used when `HCCPARAMS1.PPC` is set.

**DWC3 glue.** The xHCI register set is only part of the 1 MiB window. The
DWC3 core must be clocked, out of reset and in host mode before xHCI
access. USB0 muxes RP1 GPIO 42/43 (`USB_VBUS_EN`/`USB_OC_N`) for VBUS and
over-current; USB1 has no named VBUS group. `EN_MAX_USB_CUR` is RP1 GPIO 49.

**Suspend and resume.** Stop the command ring, quiesce the ports, and
follow the DWC3/xHCI suspend sequence. Resume reinitialises the rings and
re-powers the ports.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| No xHCI buses | DWC3 core not released from reset, or clock missing | Check RP1 clocks and the DWC3 reset |
| `USBSTS.CNR` never clears | Controller not ready or clock missing | Reset the core; check the DWC3 configuration |
| `USBSTS.HCE` | Host controller error | Reset the controller and rebuild the rings |
| Command timeout | Command ring or doorbell not serviced | Stop the ring, reset the controller, retry |
| Event ring full | Events not consumed | Advance `ERDP`, enlarge the ring |
| Only USB2 bus appears | USB3 PHY or SuperSpeed port not initialised | Check the DWC3 core and port configuration |
| Device does not enumerate | VBUS not enabled or over-current asserted | Check RP1 GPIO 42/43 |
| Port resets repeatedly | Signal integrity, power, or a DWC3 port-configuration error | Reduce speed, check VBUS and the port mux |
| Slot or endpoint error | Context or TRB malformed | Disable the slot, rebuild the context, retry |
| xHCI interrupt missing | RP1 line 31/36 not routed or not acknowledged | Check the RP1 interrupt controller and MSI-X |

## Quirks and unknowns

- `quirk (observed)` — the RP1 USB blocks are DWC3 controllers, not plain
  xHCI controllers; the xHCI register set is only part of the window.
- `quirk (observed)` — only USB0 has a `vbus1` pinctrl group on GPIO 42/43.
- `quirk (observed)` — both controllers expose separate USB2 and USB3 root
  hubs, giving four Linux buses from two controllers.
- `bench` — which physical Type-A ports belong to USB0 and USB1.
- `bench` — VBUS switch type, polarity, current limit and over-current
  behaviour.
- `bench` — whether both controllers share a PHY or have independent
  USB2/USB3 PHYs.
- `[GPL]` — the DWC3 core register layout and reset/clock sequence are not
  in the RP1 datasheet; Linux `drivers/usb/dwc3/` is the reference.

## Test plan

- Both `xhci-hcd.0` and `xhci-hcd.1` must register, each with a USB2 and a
  USB3 root hub.
- A USB2 device on each controller must enumerate at 480 Mb/s.
- A USB3 device must enumerate at 5 Gb/s on the corresponding USB3 bus.
- Exercise control, bulk, interrupt and isochronous transfers; confirm the
  slot and endpoint contexts and the doorbell path.
- Hot-plug and remove a device on each port; confirm the port-status-change
  event and slot reclamation.
- Force a command abort and an event-ring-full condition; confirm the
  controller recovers without a reset loop.
- Over-current must be observable by shorting VBUS through a protected
  load; the resulting port state must match the driver's report.
- Suspend and resume must not lose the root hub.

Failure modes: a controller that never leaves `CNR`, a root hub with no
ports (wrong `HCSPARAMS1`), a device that enumerates but cannot configure
(bad input context), and an event ring that fills because `ERDP` is not
advanced.

The minimum regression check is four root hubs, one device per controller,
and one bulk and one interrupt transfer.

## Open questions

- Which external ports map to USB0 and USB1 is a board-wiring check; the DT
  only names the controllers, not the sockets.
- The VBUS switch and over-current polarity on each port need a schematic
  or a bench check; only USB0 names the `vbus1` pinctrl group.
- The DWC3 core must be clocked, out of reset and in host mode before xHCI
  access; the exact PHY/mode register values are board-specific and need a
  bench check.
- `EN_MAX_USB_CUR` is RP1 GPIO 49; whether it limits port current and at
  what threshold is a bench check.
