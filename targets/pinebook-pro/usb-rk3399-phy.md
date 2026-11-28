# RK3399 USB2 PHY on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- Linux mainline: `drivers/phy/rockchip/phy-rockchip-inno-usb2.c`, the RK3399
  PHY configuration and power-on/off paths; RK3399 device trees (GPL-2.0).
  Reference only; facts that rest on this code are marked **[GPL]**.
- FreeBSD main: `sys/arm64/rockchip/rk_usb2phy.c` (BSD-2-Clause). Register
  offsets and the 480 MHz clock gate.
- OpenBSD current: `sys/dev/fdt/rkusbphy.c` (ISC). Same RK3399 values,
  independently: clock-enable bit 4 with set value 0, `PHY_SUS` mask 0x3 with
  set value 2 for both port halves.
- RK3399 TRM V1.3 Part 2: Chapters 2-3 (USB2.0 PHY and USB2.0 host), for the
  PHY interface and the controller-side requirements.
- Observation: RenkuOS `pinebook/arm64-fdt-usb`, hardware run 2026-11-26
  (`PHY_SUS` set to 2, still no device until VBUS was switched on).

Related: `usb-dwc3-host.md`, `usb-rk3399-power.md`, `usb-ehci-ohci-fdt.md`;
RenkuOS branches `pinebook/arm64-fdt-usb`.

## Hardware overview

The RK3399 has two USB2 PHYs integrated into the General Register File (GRF)
at `0xff770000`. Each PHY has two ports:

- an **OTG port**, used by a DWC3 controller (USB-C on the first PHY)
- a **host port**, used by the EHCI/OHCI pair (the USB2 host path)

The PHYs are not separate 4 KiB register blocks. Their registers are offsets
inside the GRF, at `0xe450` and `0xe460`:

| PHY | Common | OTG port | Host port |
|---|---|---|---|
| `u2phy0` | `0xff77e450` | `0xff77e454` | `0xff77e458` |
| `u2phy1` | `0xff77e460` | `0xff77e464` | `0xff77e468` |

Each PHY takes a `phyclk` reference (24 MHz on this board; verify the rate
before deriving timings) and produces a 480 MHz UTMI clock for its controller. The 480 MHz output is one of the clocks consumed by the
controller (`clk_usbphy0_480m` / `clk_usbphy1_480m` in the device tree).

A third pair of PHYs, the Type-C PHYs (`tcphy0` at `0xff7c0000`, `tcphy1` at
`0xff800000`), carries USB3 SuperSpeed and DisplayPort. They are separate
blocks with their own clocks and resets and are not needed to bring up a USB2
device. This document covers the USB2 PHYs only.

The Pinebook Pro device tree enables both PHYs, both port halves, and the
host port's `phy-supply` (the board's `vcc5v0_otg` 5 V rail).

Debian 13, kernel 6.12.115, 2026-11-26, on this board: the GRF registers read
`0xe450` = `0x00000000` (480 MHz output enabled), `0xe454` = `0x00001452`
and `0xe458` = `0x000007d2` for `u2phy0`, with the same values at `0xe464` and
`0xe468` for `u2phy1`. Both port halves are out of suspend (`PHY_SUS` = 2).
`u2phy0` serves the USB-C/DWC3 path and the host0 EHCI/OHCI pair; `u2phy1`
serves host1 and the second DWC3 controller.

## Register map

Offsets are within the 0x10-byte window of each port; add the GRF base
`0xff770000`.

### Common register

| Offset | Field | Access | Meaning |
|---|---|---|---|
| `0xe450` / `0xe460` | bit 4 | R/W | 480 MHz clock output. 0 = enabled, 1 = disabled (inverted) |

The inverted polarity is a property of this PHY generation, not a typo: the
reference driver's "enable" value for this field is 0 and its "disable" value
is 1 **[GPL]**, and FreeBSD's clock gate sets the same bit 4 to disable and
uses bit 20 as the enable **[BSD]**.

### OTG port register

| Offset | Field | Access | Meaning |
|---|---|---|---|
| `0xe454` / `0xe464` | bits 1:0 | R/W | `PHY_SUS`: 0b10 = PHY on, 0b01 = PHY suspended |
| `0xe454` / `0xe464` | bits 3:0 | R/W | `OPMODE`: charger/OTG operating mode |

`PHY_SUS` is the field that matters first. The reset/handover state seen on
this board is suspended; writing 0b10 brings the port up. Writing 0b01 puts it
back to sleep. The values are not a simple 0/1.

`OPMODE` is used by the charger-detection logic. For a host-only port it can
be left at the value a host-mode setup uses (5 in the reference configuration
**[GPL]**), but it does not gate enumeration.

### Host port register

| Offset | Field | Access | Meaning |
|---|---|---|---|
| `0xe458` / `0xe468` | bits 1:0 | R/W | `PHY_SUS`: 0b10 = PHY on, 0b01 = PHY suspended |

The host port is the dedicated USB2 host path used by EHCI/OHCI. It has no
OTG role logic, but it still has its own suspend field, and the same 0b10
value brings it up.

### Detection and status registers

The OTG port exposes VBUS-valid, ID and linestate detection. These are used
for role switching, not for a host-only bring-up:

| Offset | Purpose |
|---|---|
| `0xe2ac` | UTMI VBUS/ID/linestate status |
| `0xe3c0` | detection enable |
| `0xe3d0` | detection clear |
| `0xe3e0` | detection status |

The host port has linestate and host-disconnect detection in the same block.
The xHCI or EHCI controller reports the port state; these registers are only
needed for OTG role changes and for debugging a port that never sees a device.

## Initialisation sequence

1. **GRF access.** Map the GRF (`0xff770000`), enable its bus clock, and make
   sure the PHY's `phyclk` (24 MHz) is enabled. Without the GRF clock the PHY
   registers are not accessible.
2. **480 MHz output.** Read the common register and clear bit 4. This turns
   the 480 MHz output on. The controller needs it before its host block will
   reset reliably.
3. **Port power.** Enable the host port's `phy-supply` (`vcc5v0_otg` on this
   board). The OTG port has no `phy-supply` property on this board; its 5 V is
   the Type-C VBUS path.
4. **Wake the ports.** For each port used by the board, write `PHY_SUS` =
   0b10 (2) at its offset. This is the step the first RenkuOS bring-up needed:
   the firmware leaves both PHYs suspended.
5. **Wait for the UTMI clock.** The reference driver waits 1.5-2 ms after
   power-on before using the port **[GPL]**. Do that; the controller sees a
   stable 480 MHz only after the PLL locks.
6. **Then start the controller.** The DWC3 or EHCI/OHCI reset follows. See
   `usb-dwc3-host.md` and `usb-ehci-ohci-fdt.md`.

Order matters: the PHY must be out of suspend and its 480 MHz output running
before the controller's host block is reset. Reversing the order can leave the
xHCI block unable to complete its reset, or the port reporting a permanently
disconnected state.

## Runtime operations

- **Host-only use.** Keep `PHY_SUS` = 2. Do not run the OTG role state machine.
- **Power management.** Putting a port to sleep is `PHY_SUS` = 1 plus disabling
  the 480 MHz output if no port of that PHY is active. On this board both
  ports are used, so the output stays on.
- **Type-C role.** The OTG port's VBUS and ID signals are wired to the Type-C
  controller and the FUSB302. A host-only bring-up forces the port on; a
  complete implementation must coordinate with that controller instead of
  driving VBUS blindly.
- **EHCI/OHCI host port.** The host port is not shared with the DWC3; it has
  its own controller pair and its own `PHY_SUS` bit. Waking only the OTG port
  leaves the USB-A path dead.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| controller reset never completes | 480 MHz output off or PHY suspended | common bit 4 = 0; `PHY_SUS` = 2 |
| port never sees a device | VBUS off, `PHY_SUS` still 1 | `PHY_SUS`, `phy-supply`, VBUS GPIO |
| device connects then drops | PHY goes back to suspend, or VBUS droops | `PHY_SUS` after enumeration, 5 V rail |
| both PHY ports dead | GRF clock or `phyclk` missing | GRF access, `phyclk` enable |
| OTG port works, USB-A dead | host port `PHY_SUS` not set | `0xe458` / `0xe468` bits 1:0 |

There is no interrupt required to bring a host port up. Detection interrupts
belong to the OTG role path.

Observed on Debian (2026-11-27): both `usb2phy@e450` and `usb2phy@e460` are
`status = okay`, each exposing an `otg-port` and a `host-port` child, with a
24 MHz `phyclk` and a clock output named `clk_usbphy0_480m` /
`clk_usbphy1_480m`. Both host paths are working in the reference: the internal
keyboard enumerates on `fe3a0000` (host0 OHCI) and an external hub plus webcam
on `fe3c0000` (host1 EHCI). The OTG port's PHY is not separable from the
Type-C role controller in that state.

The Type-C PHY (`phy@ff7c0000`) also has no typec switch/mux provider on the
reference kernel, so the cable orientation that TCPM reports (`normal` or
`reverse`) is never applied to its SuperSpeed lanes. In the reverse
orientation the USB3 root port reports `not attached` and USB3 devices vanish,
while USB2 and PD continue. See `usb-c-mux-orientation.md`. The Type-C PHY's
own registers, clocks, resets and the observed working state are in
`usb-c-phy-rk3399.md`.

## Quirks and unknowns

- **quirk (observed):** the firmware leaves both USB2 PHYs suspended. The
  RenkuOS runs read the PHY state back and had to write `PHY_SUS` = 2.
- **quirk (documented by both driver families):** the 480 MHz clock-output
  field has inverted polarity: 0 enables, 1 disables.
- **quirk (inferred):** the PHY registers are in the GRF, not in the
  controller's 1 MiB window. A driver that only maps the DWC3 core cannot wake
  the PHY.
- **unknown:** whether the host port also needs `OPMODE` set for host use. The
  reference configuration sets it for charger detection on the OTG port; the
  host port does not have the field.
- **unknown:** the exact 480 MHz lock time on this board. The 1.5-2 ms figure
  is the reference driver's, not a measurement here.
- **unknown:** whether the Type-C PHY must be out of reset for the USB2 OTG
  port to work, or whether the USB2 path is independent. The USB3 PHY is
  definitely required for SuperSpeed; USB2 should not need it.

## Test plan

1. **Register readback.** Read `0xff77e450`, `0xff77e454`, `0xff77e458` and
   `0xff77e460`, `0xff77e464`, `0xff77e468`. Success after init: common bit 4
   = 0, both `PHY_SUS` fields = 0b10.
2. **Controller sees the clock.** The DWC3 or EHCI host reset completes and
   `GCTL`/`CAPLENGTH` read back sanely. If the reset hangs, the PHY is the
   first suspect.
3. **VBUS.** With a USB2 device on the port and the 5 V rail on,
   `PORTSC.CCS` becomes 1, then `PED` after the port reset.
4. **Both paths.** Test the OTG port (USB-C, USB2 device) and the host port
   (USB-A) separately. They have independent `PHY_SUS` bits; a pass on one
   says nothing about the other.
5. **Regression minimum.** After a firmware handover, re-apply the PHY wake
   and the port power, then enumerate. That catches a PHY left suspended and
   a VBUS rail left off.

## Open questions

1. Does the USB2 OTG port enumerate with the Type-C PHY held in reset? Not
   tested; no device was attached to the Type-C port, and the role controller
   is active. The USB2 path should not need the SuperSpeed PHY, but the
   Type-C orientation/role switch does.
2. Is `OPMODE` relevant to host-only operation at all? The host ports have no
   `OPMODE` field; it belongs to the OTG port register and is used for charger
   detection there. Treat it as OTG-only.
3. What does the host port's linestate detection report with no device, and
   does the EHCI/OHCI driver need it? The EHCI/OHCI stack reads port status
   from its own registers, not the PHY; the PHY linestate is for OTG role
   detection. Not needed by a host-only driver.
4. Does the 480 MHz output have to be enabled before the controller's clock
   gate, or can the controller clock gate be enabled first? The reference
   sequence is PHY first; the reverse order is not tested and the PHY timeout
   makes it a poor first experiment.
