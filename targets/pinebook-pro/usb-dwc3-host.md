# DWC3 host controller on the RK3399

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- FreeBSD main: `sys/dev/usb/controller/dwc3/rk_dwc3.c`, `dwc3.c`, `dwc3.h`
  (BSD-2-Clause). Register offsets, reset order and host-mode setup.
- OpenBSD current: `sys/dev/fdt/rkdwusb.c`, `sys/dev/fdt/xhci_fdt.c`
  (ISC). Independent confirmation of the wrapper order and the host-mode
  register writes.
- Linux mainline: `drivers/usb/dwc3/dwc3-of-simple.c`, `core.c`, `core.h`,
  `host.c`, and the RK3399 device trees (GPL-2.0). Reference only; facts that
  rest on this code are marked **[GPL]**.
- RK3399 TRM V1.3 Part 2: Chapters 3-4 (USB2 host and USB3/DWC3), including
  the DWC3 register map and reset values.
- Observation: RenkuOS `pinebook/arm64-fdt-xhci` and `pinebook/arm64-fdt-usb`,
  hardware runs 2026-11-26 (port status, PHY and power experiments).

Related: `usb-rk3399-phy.md`, `usb-rk3399-power.md`, `usb-ehci-ohci-fdt.md`;
RenkuOS branches `pinebook/arm64-fdt-xhci`, `pinebook/arm64-fdt-usb`.

## Hardware overview

The RK3399 contains two DesignWare USB3 dual-role controllers, each wrapped in
a Rockchip glue node:

| Wrapper | Core window | Core IRQ (SPI) | Board use |
|---|---|---|---|
| `usb@fe800000` | `0xfe800000`, 1 MiB | 105 | USB-C port, with the Type-C/DP PHY |
| `usb@fe900000` | `0xfe900000`, 1 MiB | 110 | second controller |

The wrapper node has no register window of its own (`ranges` maps the child at
the same address). Its job is the clocks and the `usb3-otg` reset for the core.

Each core is a dual-role DWC3. In host mode it presents a standard xHCI
register set in the low part of the 1 MiB window and the DWC3 global/PHY
registers from offset `0xc100` upward. The core is not the EHCI/OHCI USB2 host
controllers described in `usb-ehci-ohci-fdt.md`; it is the USB3-capable host
(and USB2 fallback) path.

The Pinebook Pro device tree enables both wrappers, sets `dr_mode = "host"` on
both cores, and enables the USB2 PHY on both ports. The Type-C connector is
wired to the first controller and its Type-C PHY; a FUSB302 controller on I2C
manages the Type-C role and VBUS.

Debian 13, kernel 6.12.115, 2026-11-26, on this board: both DWC3 controllers
expose xHCI root hubs at 480 Mbps and 5 Gbps (USB buses 5-8) with no devices
attached; the USB2 host path (EHCI/OHCI) carries the keyboard and hub/camera.
The USB2 PHY GRF registers read `0xe450` = 0 (480 MHz output enabled),
`0xe454` = `0x1452` and `0xe458` = `0x7d2` for the first PHY, and the same for
the second, i.e. both port halves are out of suspend (`PHY_SUS` = 2).

## Wrapper resources

Device-tree clocks, in order:

| Name | Purpose |
|---|---|
| `ref_clk` | 24 MHz reference for the core |
| `suspend_clk` | suspend/standby clock |
| `bus_clk` | core register interface clock |
| `aclk_usb3_rksoc_axi_perf` | performance AXI clock, optional |
| `aclk_usb3` | AXI clock, optional |
| `grf_clk` | GRF access clock, optional |

Reset: `usb3-otg` (one per wrapper). Power domain: `RK3399_PD_USB3`.

All of these must be up before the core is touched. The reference glue enables
all clocks first, deasserts the reset, and only then lets the core driver run
**[GPL]**. The RK3399 glue additionally needs the reset deasserted before the
PHY is initialized, or the PHY can time out **[GPL]**. Treat this as a real
ordering requirement, not a preference.

## Register map

Offsets from the core base (`0xfe800000` or `0xfe900000`). All are 32-bit.

### DWC3 global registers

| Offset | Name | Access | Purpose |
|---|---|---|---|
| `0xc110` | `GCTL` | R/W | Global control, including the port-capability direction |
| `0xc11c` | `GUCTL1` | R/W | Miscellaneous control |
| `0xc120` | `GSNPSID` | RO | IP ID and revision |
| `0xc128` | `GUID` | R/W | Software scratch; not hardware |
| `0xc12c` | `GUCTL` | R/W | Host behaviour controls |
| `0xc140` | `GHWPARAMS0` | RO | Hardware parameters, including the mode |
| `0xc200 + 4n` | `GUSB2PHYCFG(n)` | R/W | USB2 PHY interface, one per port |
| `0xc2c0 + 4n` | `GUSB3PIPECTL(n)` | R/W | USB3 PIPE control, one per port |
| `0xc700` | `DCFG` | R/W | Device-side configuration |
| `0xc704` | `DCTL` | R/W | Device-side control |

The device-side registers are not part of a host bring-up. The first three
global registers are what matters.

### `GCTL`

- bits 13:12: port-capability direction. 1 = host, 2 = device, 3 = dual role.
  Firmware may have left any value; host-only operation must write 1.
- bit 11: core soft reset. Resets the core logic, not just the host block.
  FreeBSD sets it, holds it for about 1 ms while it also resets the PHY
  interfaces, then clears it **[BSD]**; do not rely on it self-clearing. Do
  not use it while the host block is running.
- bit 0: disable clock gating. Leave at the reset value unless a power
  measurement asks otherwise.

### `GUSB2PHYCFG(n)`

- bit 31: PHY soft reset. Assert during a core reset, then clear.
- bit 30: USB2 free clock exists. The board's device tree has
  `snps,dis-u2-freeclk-exists-quirk`, so clear it.
- bits 14:10: UTMI turnaround time. `utmi_wide` (16-bit UTMI+) uses 5;
  8-bit UTMI uses 9.
- bit 8: enable LPM. The board has `snps,dis_enblslpm_quirk`, so clear it.
- bit 6: suspend USB2 PHY. Clear it before PHY initialization and keep it
  clear for bring-up. The board has `snps,dis_u2_susphy_quirk`, which asks for
  exactly that.
- bit 4: ULPI versus UTMI select. This board uses UTMI, so 0.
- bit 3: UTMI width: 1 = 16-bit, 0 = 8-bit. `phy_type = "utmi_wide"` means 1.

### `GUSB3PIPECTL(n)`

- bit 31: PHY soft reset.
- bit 28: disable receiver detection in P3. Set it only when the board asks
  with `snps,dis_rxdet_inp3_quirk`; the Pinebook Pro does not list it.
- bit 18: delay P1 transition. The board has
  `snps,dis-del-phy-power-chg-quirk`, so clear it.
- bit 17: suspend USB3 PIPE. Clear it before PHY initialization and keep it
  clear for bring-up; the RK3399 has a Type-C/DP PHY on the first controller
  and its state is controlled with the Type-C block.

### `GUCTL`, `GUCTL1`

- `GUCTL` bit 14: host IN auto-retry. Setting it makes the host answer a
  non-terminating retry with more tolerance; FreeBSD's host setup sets it
  **[BSD]**. OpenBSD's host setup does not, so treat it as a robustness
  measure rather than a requirement.
- `GUCTL1` bit 28: disable the Tx IP gap line check. The board has
  `snps,dis-tx-ipgap-linecheck-quirk`, so set it.

### `GHWPARAMS0`

- bits 1:0: core mode. The reference drivers treat 2 as dual-role; read the
  field to know whether the core was built as dual-role. The RK3399 parts are
  dual-role.
- The other fields describe the number of ports, endpoints and the UTMI/ULPI
  capability. Read them for diagnostics; do not derive timing from them without
  the databook.

### `GSNPSID`

The low 16 bits are the IP revision; the upper bits identify the IP
generation. The RK3399 TRM gives the reset value as `0x5533290a`: IP family
`0x5533`, revision `0x290a` (2.90a). A readback that differs means the core is
not in its reset state or the register window is wrong. The revision is at or
below 3.00a, so the reference driver's port-disable quirk applies to the xHCI
side.

The TRM's reset values for the registers in this document are useful for a
readback check: `GCTL` `0x30c12004`, `GUSB2PHYCFG0` `0x40102400`,
`GUSB3PIPECTL0` `0x010c0002`.

## Initialisation sequence

The wrapper and the PHY are separate documents; this is the core's part.

1. **Wrapper up.** Enable `ref_clk`, `suspend_clk`, `bus_clk` and the optional
   AXI/GRF clocks; deassert `usb3-otg`; ensure the USB3 power domain is on.
   Do not touch the core until the reset is deasserted.
2. **Read identity.** `GSNPSID` (IP revision) and `GHWPARAMS0` (mode, port
   count). Read `GCTL` to see what the firmware left.
3. **Core reset if needed.** If the core is in an unknown state after
   firmware handover, set `GCTL` bit 11, hold it for about 1 ms, then clear it.
   A host-only bring-up can skip this: the xHCI reset in step 8 resets the
   host block.
4. **Configure the USB2 PHY interface.** For each port:
   `GUSB2PHYCFG` bit 3 = 1 and bits 14:10 = 5 for 16-bit UTMI+; clear bit 4
   (UTMI); clear bit 6 (suspend); clear bit 8 (LPM); clear bit 30 (free
   clock). Apply the board's quirk list.
5. **Configure the USB3 PIPE.** For each port: clear bit 17 (suspend); set
   bit 28 (receiver detection off in P3) only if the board's quirk asks for
   it; clear bit 18 (P1 delay) because the board does. The Type-C PHY must
   already be out of reset and powered; see `usb-rk3399-phy.md`.
6. **Host behaviour.** Set `GUCTL` bit 14 (host auto-retry). Set `GUCTL1`
   bit 28 (skip the Tx IP-gap line check) because the board asks for it.
7. **Select host mode.** Read `GCTL`, clear bits 13:12, write 1 (host). Do this
   once, before the host block is initialized. Do not toggle it while xHCI is
   running.
8. **Reset and start the host block.** The xHCI register set starts at the
   core base with the standard capability registers. Read `CAPLENGTH`, reset
   with `USBCMD.HCRST`, wait for it to clear, then program the standard xHCI
   registers and set `USBCMD.RUN`. This reset is the host-block reset; it is
   what the reference driver does in host mode instead of the device-side
   soft reset **[GPL]**.
9. **Power the port.** The USB2 PHY must be out of suspend (`PHY_SUS` = 2 in
   the GRF), the PHY supply must be on, and VBUS must be present. See the PHY
   and power documents. A healthy controller with no VBUS reports no
   connection on any port.

## Runtime operations

- **Port status.** xHCI `PORTSC` is the only place a connection shows up.
  After a successful reset, a port with a device has `CCS` (bit 0) set and,
  after the port reset, `PED` (bit 1). A port with no device can read a
  non-zero value: the observed run had one port read `0x2a0` with nothing
  attached. Record the empty-port value before attaching a device.
- **Mode changes.** This board is host-only. Do not attempt a device-mode
  switch; the DCTL device registers are not initialized and the Type-C role
  controller is not being driven.
- **Suspend.** For bring-up keep both PHY suspend bits clear. Once enumeration
  works, the standard xHCI suspend/resume can be used; the DWC3 core's suspend
  behaviour is then managed through `GUSB2PHYCFG`/`GUSB3PIPECTL` and the xHCI
  port state.
- **Type-C role.** The Type-C port's VBUS and data role are decided by the
  FUSB302 over I2C. A host-only bring-up can force the port on; a correct
  implementation must not drive VBUS against the role controller.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| no port ever reports connection | VBUS off, PHY suspended, or host mode not set | `PORTSC`, `GCTL` bits 13:12, PHY `PHY_SUS` = 2, VBUS GPIO |
| `GCTL` reads back dual-role after writing host | the wrapper reset is still asserted or the core is unclocked | wrapper clocks and reset |
| xHCI reset never clears `HCRST` | core not out of reset, clock missing, or PHY PLL not locked | `GSNPSID` readable, `GUSB2PHYCFG` suspend bits, PHY 480 MHz output |
| port connects then disconnects repeatedly | VBUS droop or PHY suspend | VBUS regulator, `GUSB2PHYCFG` bit 6 |
| USB3 device falls back to USB2 | Type-C PHY not trained or PIPE suspended | Type-C PHY state, `GUSB3PIPECTL` bit 17 |
| xHCI works but no interrupt | GIC SPI mapping or the core IRQ | `interrupts` from the tree, IRQ 105/110 |

A core reset (`GCTL` bit 11) wipes the PHY interface configuration, so
re-apply steps 4-7 after it. An xHCI reset does not wipe the DWC3 global
registers.

## Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-27, both wrappers probed:

- Both `usb@fe800000` and `usb@fe900000` bind the `rockchip,rk3399-dwc3`
  wrapper and enumerate an xHCI controller (HCI version 1.1, `HCCPARAMS`
  `0x0220fe64`), each with a USB2 root hub (one port, 480 Mbit/s) and a USB3
  root hub (one port, 5 Gbit/s).
- The wrappers' device trees list the full clock set (`ref_clk`,
  `suspend_clk`, `bus_clk`, `aclk_usb3_rksoc_axi_perf`, `aclk_usb3`,
  `grf_clk`), a `usb3-otg` reset, and **no `vbus-supply`**. VBUS is board
  logic, not a wrapper rail.
- There is no DWC3 debugfs in this kernel, so `GSNPSID` and `GHWPARAMS0` are
  not readable from userspace; they need a register access the reference does
  not expose.
- No device has been attached to either xHCI controller unless the official
  USB-C dock is used: with the dock attached, `fe800000` carries the whole dock
  tree (VIA Labs hubs, RTL8153 Ethernet, USB audio) on both its USB2 and USB3
  root hubs, and `fe900000` stays empty. See `usb-c-dock.md`.
- The Type-C port is the dock's uplink. With no partner it reports
  `data_role=host`, `power_role=source`, and it can show a passive partner
  (`type=not_dfp`, no identity, no USB-PD). With the official dock attached
  (after a replug) it registers an AMA partner, switches to
  `power_role=sink` and charges the battery through the dock; no DisplayPort
  alt mode is negotiated, and the dock exposes a USB Billboard device. See
  `usb-c-dock.md`.

## Quirks and unknowns

- **quirk (observed):** firmware resets the controllers on handover and leaves
  both USB2 PHYs suspended. The RenkuOS runs saw `GCTL` come back in its
  power-on state; host mode and the PHY wake have to be re-applied.
- **quirk (observed):** with the controller and PHYs healthy, no port reported
  a device until the board's two USB 5 V regulator GPIOs were driven. The
  firmware can leave them off even though the device tree marks them
  always-on.
- **quirk (inferred):** the wrapper reset must be deasserted before the PHY is
  initialized; the reference glue carries an explicit comment about the PHY
  timing out otherwise **[GPL]**.
- **unknown:** whether the core actually reads back `0x5533290a` on this
  board; the TRM value is the reset value, not a measurement.
- **unknown:** the exact Type-C role behaviour when the FUSB302 is not driven.
  A forced host mode may work for a cable in the right orientation but is not a
  correct implementation.
- **unknown:** whether both controllers are wired to physical ports. The board
  enables both; the Type-C connector is on the first. The second controller's
  connector assignment has not been verified.

## Test plan

1. **Identity and clocks.** Read `GSNPSID`, `GHWPARAMS0`, `GCTL`,
   `GUSB2PHYCFG(0)`, `GUSB3PIPECTL(0)` after the wrapper is up. Success:
   `GSNPSID` is a plausible DWC3 ID, `GCTL` bits 13:12 read 1 (host), and the
   PHY interface fields match the board's `utmi_wide` property.
2. **PHY awake.** Read the GRF PHY registers: `PHY_SUS` = 2 for the OTG and
   host ports, and the 480 MHz clock output enabled. See
   `usb-rk3399-phy.md`.
3. **Host reset.** Read `CAPLENGTH` at the core base; issue `USBCMD.HCRST`;
   poll until it clears. Success: the reset completes within a few
   milliseconds and `CAPLENGTH` is a sane value (not 0 or all ones).
4. **Port power.** Drive both 5 V regulator GPIOs high; wait for the rail.
   With a USB2 device attached, `PORTSC.CCS` must become 1 and `PED` 1 after
   the port reset. Without a device, record the disconnected value.
5. **Enumeration.** The xHCI driver must see the device, read its descriptor
   and publish it. The first device to test should be a USB2 stick, not a
   USB3 device, so a Type-C PHY problem cannot mask a core problem.
6. **Regression minimum.** After a reset, host mode and PHY wake must be
   re-applied; then a known USB2 device must enumerate. That catches a
   firmware handover, a PHY re-suspend and a VBUS GPIO that was never driven.

## Open questions

1. What `GSNPSID` and `GHWPARAMS0` does each wrapper report on this board? Not
   exposed: this kernel registers no DWC3 debugfs, so neither value can be
   read without a driver-side register access. The xHCI side does report HCI
   1.1 with `HCCPARAMS 0x0220fe64` on both.
2. Does the wrapper reset need an assert/deassert toggle, or is deassert
   enough after firmware handover? Unchanged; the reference glue deasserts
   before PHY init.
3. Which physical connector is on the second controller? Still unverified. Both
   wrappers are enabled and clocked, each exposes one USB2 and one USB3 port,
   and neither had a device attached during the observation.
4. Does the Type-C port enumerate a USB2 device with the FUSB302 left alone?
   Unresolved: the port is currently host/source with a passive partner and no
   device, so the only evidence is that TCPM drives the role.
5. Does the USB3 path need the Type-C PHY at all for a USB2 device, or can the
   USB2 PHY alone carry the connection? Both root hubs exist per controller;
   a USB2 device uses the USB2 PHY and does not need the SuperSpeed lanes, but
   a Type-C device also needs the orientation/role switch, which is the
   FUSB302's job.
