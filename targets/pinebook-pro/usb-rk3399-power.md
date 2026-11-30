# RK3399 USB power on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- Linux mainline RK3399 and Pinebook Pro device trees (GPL-2.0): regulator
  nodes, GPIO pins, pin muxes.
- Linux `drivers/phy/rockchip/phy-rockchip-inno-usb2.c` for the `phy-supply`
  use (GPL-2.0).
- OpenBSD current: `sys/dev/fdt/rkgpio.c` (ISC), for the GPIO data/direction
  register offsets.
- Observation: RenkuOS `pinebook/arm64-fdt-usb`, hardware run 2026-11-26:
  controller and PHYs healthy, no port reported a device until both regulator
  GPIOs were driven.
- The RK3399 GPIO register layout was also taken from U-Boot's RK3399 GPIO
  definitions (GPL-2.0) and confirmed against the RenkuOS run.

Related: `usb-dwc3-host.md`, `usb-rk3399-phy.md`, `usb-ehci-ohci-fdt.md`;
RenkuOS branches `pinebook/arm64-fdt-usb`.

## Hardware overview

The board has three USB 5 V rails, all switching the same upstream supply
(`vcc_sysin`), each with its own GPIO:

| Rail | GPIO | Line | Polarity | Always on | Supplies |
|---|---|---|---|---|---|
| `vcc5v0_usb` (PA_5V) | GPIO1 B5 | 45 | active high | yes | source for the other two rails |
| `vcc5v0_otg` | GPIO4 D2 | 154 | active high | yes | USB2 host-port `phy-supply`; board's USB-A VBUS |
| `vbus_5vout` (Type-C VBUS) | GPIO1 A3 | 35 | active high | no | Type-C VBUS, gated by the FUSB302 |

The rail, GPIO and pinmux assignments above are from the GPL device trees and
U-Boot GPIO definitions **[GPL]**; the RK3399 TRM and OpenBSD GPIO model are
the independent register references.

The GPIO line numbers are bank * 32 + group * 8 + index, with groups A-H.

The Type-C port's VBUS is not simply "on": a FUSB302 role controller on I2C
address `0x22` (interrupt on GPIO1 A2, line 34) decides the data role and
drives `vbus_5vout`. For a forced host bring-up, the rail can be switched on,
but a correct implementation must let the role controller own it.

`vcc5v0_otg` is the `phy-supply` of both USB2 PHY host ports. The OTG ports
(the DWC3 path) have no `phy-supply` node on this board; their VBUS is the
Type-C rail.

Debian 13, kernel 6.12.115, 2026-11-26, on this board: `vcc5v0_usb`,
`vcc5v0_otg` and `vbus_5vout` all report 5 V; GPIO1 B5 and GPIO4 D2 are
driven high; the Type-C VBUS enable (GPIO1 A3) reads low while the port is
idle. The 3.0 V SD rail and the 3.3 V panel rail are separate.

## GPIO controller

The RK3399 has five GPIO banks. Their windows are 0x100 bytes:

| Bank | Base | Clock |
|---|---|---|
| GPIO0 | `0xff720000` | `PCLK_GPIO0_PMU` |
| GPIO1 | `0xff730000` | `PCLK_GPIO1_PMU` |
| GPIO2 | `0xff780000` | `PCLK_GPIO2` |
| GPIO3 | `0xff788000` | `PCLK_GPIO3` |
| GPIO4 | `0xff790000` | `PCLK_GPIO4` |

Two registers are enough to switch a rail:

| Offset | Name | Meaning |
|---|---|---|
| `0x00` | `SWPORT_DR` | output data, one bit per pin |
| `0x04` | `SWPORT_DDR` | direction, 1 = output |

The pin must first be muxed to the GPIO function in the SoC's pin control
registers. The board does this through the `pinctrl-0` properties on each
regulator: `pwr_5v_pin`, `vcc5v0_host_en_pin`, `vcc5v0_typec0_en_pin`. All
three mux the pin to function 0 (GPIO); the Type-C enable additionally has a
pull-up. A driver that only writes the GPIO data register without setting the
mux can drive a pin that is still owned by another function.

The GPIO banks in the PMU domain (0 and 1) are clocked from the PMUCRU; the
others from the CRU. Both clocks must be running before the registers are
accessible.

## Initialisation sequence

1. **Mux the pins.** Set the three pins to the GPIO function. On this board
   the pin control tables already do this at boot, but a driver that reuses
   the pins must not assume it.
2. **Main rail.** Drive GPIO1 B5 high. This is the 5 V source for the rest of
   the USB power tree.
3. **USB2 rail.** Drive GPIO4 D2 high. This powers the USB2 PHY host ports and
   the USB-A VBUS.
4. **Wait for the rails.** The device tree specifies no ramp delay. Allow at
   least 100 ms between switching a rail and expecting a connection; the
   exact minimum for this board is not measured.
5. **Wake the PHYs.** After the rails are up, take the PHYs out of suspend
   (`PHY_SUS` = 2). See `usb-rk3399-phy.md`.
6. **Start the controller.** Reset and start xHCI or EHCI/OHCI. VBUS is
   present before the port can report a connection, so this order is not
   optional.

For the Type-C port, step 3 is replaced by the role controller: power
`vcc5v0_usb`, then let the FUSB302 decide whether to drive `vbus_5vout`
(GPIO1 A3). A host-only bring-up that forces the rail on will work for a cable
in the right orientation, but it bypasses the role logic.

## Runtime operations

- **Keep the rails on.** All three regulators are described as always-on
  (except the Type-C one, which is role-controlled). Powering them down
  disconnects every device on the bus.
- **Do not drive the Type-C VBUS against the role controller.** If the FUSB302
  says the port is a device or is unoriented, forcing VBUS can damage the
  attached device or the board.
- **Power sequencing on shutdown.** The reverse of the bring-up: stop the
  controllers, suspend the PHYs, then drop the 5 V rails. The board's
  regulator-state entries power the USB rails off in suspend, so a resume must
  repeat the bring-up.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| no connection on any USB port | main 5 V rail off | GPIO1 B5 data and direction; measure the rail |
| USB-A dead, USB-C works (or reverse) | the per-rail GPIO not driven | GPIO4 D2 for USB-A; Type-C role for USB-C |
| device enumerates then drops under load | 5 V droop or a rail switched off | measure the rail under load; check the always-on state |
| Type-C device not seen | role controller not driving VBUS | FUSB302 state, GPIO1 A3 |
| no GPIO response | pin not muxed to GPIO, or bank clock off | pin control register, PMUCRU/CRU gate |

## Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-27, from the device tree and the GPIO
debugfs:

- `vcc5v0-otg` and `vcc5v0-usb-regulator` are `regulator-fixed` nodes with
  `enable-active-high` and **`regulator-always-on`**. Neither has a
  `regulator-ramp-delay`. Their GPIOs are driven high (lines 154 and 45).
  They are not switched at runtime, so the per-port power control a host
  driver might expect does not exist on the USB-A path.
- `vbus-5vout` is the same kind of fixed regulator but is **not** always-on;
  its GPIO (line 35) is driven low in the idle reference. This is the rail the
  Type-C path can switch.
- Neither DWC3 wrapper has a `vbus-supply`; VBUS is board logic.
- The Type-C port is in `data_role=host`, `power_role=source`, partner
  `type=not_dfp` (passive, no identity).

## Quirks and unknowns

- **quirk (observed):** the firmware can leave the USB rails off even though
  the device tree marks them always-on. The RenkuOS run saw no port connection
  with a healthy controller and PHYs, and a connection only became possible
  after both GPIOs were driven.
- **quirk (inferred):** the regulator GPIOs are in different banks (1 and 4),
  one in the PMU domain and one in the CRU domain. A driver that handles only
  one clock domain will switch one rail and not the other.
- **unknown:** the actual 5 V ramp time and the minimum wait before a port can
  detect a device.
- **unknown:** whether the second DWC3 controller has a separate VBUS path or
  shares `vcc5v0_otg`.
- **unknown:** the FUSB302 behaviour if the Type-C rail is forced on before
  the controller is initialized.

## Test plan

1. **Register state.** Read the data and direction registers for GPIO1 and
   GPIO4. Success: the three enable bits are outputs and driven high (after
   the bring-up), and the pins are muxed to GPIO.
2. **Rail voltage.** Measure 5 V at the USB-A and Type-C connectors. A data
   register that says "high" is not proof the rail is up.
3. **Connection.** Attach a USB2 device. `PORTSC.CCS` becomes 1 and `PED`
   becomes 1 after the port reset; the device enumerates.
4. **Per-port check.** Test USB-A and USB-C separately; they use different
   rails and different controllers.
5. **Regression minimum.** After a power cycle, the rails, PHY wake and
   controller start must all happen in that order before enumerating. That
   catches a rail left off by firmware and a PHY left suspended.

## Open questions

1. What is the measured ramp time of `vcc5v0_otg` and `vcc5v0_usb`? Nothing is
   configured: both are `regulator-fixed` with no `regulator-ramp-delay`, and
   both are always-on, so there is no software-visible ramp event at all.
2. ~~Does the second DWC3 share `vcc5v0_otg`?~~ It has no `vbus-supply` at all;
   like the first wrapper it relies on board logic. The two always-on rails are
   the only 5 V regulators the device tree describes.
3. Does the FUSB302 need to be configured before `vbus_5vout` is enabled? The
   rail is off while TCPM reports host/source with a passive partner, so TCPM
   is not simply forcing it on; the ordering is still the TCPM implementation's
   business.
4. Which rail powers the USB2 PHY host port vs. the OTG port? The device tree
   gives `phy-supply` only to the host port; both `usb2phy@e450` and
   `usb2phy@e460` expose an `otg-port` and a `host-port`, and the PHY clocks
   are separate (`clk_usbphy0_480m`/`clk_usbphy1_480m`). The board wiring of the
   supplies is otherwise unchanged.
