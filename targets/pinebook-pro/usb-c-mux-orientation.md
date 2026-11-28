# Type-C orientation and mux support on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399), Type-C port with FUSB302 and the RK3399 Type-C PHY
Sources consulted:
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27, dock
  attached in both plug orientations. Type-C class, USB3 root-port state, PHY
  consumers, device tree and kernel symbols read from the running system.
- Pinebook Pro / RK3399 device tree (GPL-2.0): the connector, Type-C PHY and
  CDN-DP nodes. Facts only.
- Linux Type-C class, TCPM, `phy-rockchip-typec` and `cdn-dp` interfaces
  (GPL-2.0): the switch/mux/role APIs and the extcon model. Facts marked
  **[GPL]**.
- Manjaro/Armbian/megi Type-C patch sets: the `typec-extcon` bridge, the
  `typec_conn_dir_sel` register handling, the DWC3 reset quirk, HPD and the
  newer typec mux/switch model.

Related: `usb-c-dp-altmode.md` (the DP side), `usb-c-dock.md` (the dock and
the observed orientation failure), `usb-dwc3-host.md`, `usb-rk3399-phy.md`,
`graphics-driver.md`, `vop-rk3399.md`.

## Why this matters

A Type-C plug can be inserted either way up. The SuperSpeed pairs swap with
the orientation, so the Type-C PHY must be told which way the plug is in
before it can route TX and RX. The PBP's Type-C controller (FUSB302 + TCPM)
knows the orientation — the port exposes `orientation = normal` or `reverse` —
but nothing passes it to the PHY on stock mainline. The PHY therefore keeps
one fixed lane mapping, and USB3 works only in the orientation that mapping
happens to match.

Observed on the reference host:

| Plug orientation | USB3 root port | Dock SS hub / RTL8153 | USB2 devices | PD / charging |
|---|---|---|---|---|
| `normal` | `configured` | present, 1000 Mbit/s, pings | present | working |
| `reverse` | `not attached` | absent (no `6-1` at all) | present | working |

So the failure is not a dead port or a dead dock: it is a missing orientation
switch. The same switch is part of the DisplayPort alt-mode path, which is why
the two problems share a fix.

## What the host has today

| Piece | State | Consequence |
|---|---|---|
| FUSB302 + TCPM | bound, PD working, `orientation` reported | knows `normal`/`reverse` |
| Type-C class port | `orientation`, roles, partner, alt modes | no switch/mux object |
| `phy-rockchip-typec` | bound; `tcphy_get_mode`, `tcphy_dp_cfg_lane`, `rockchip_dp_phy_ops` | has the lane/DPLL code, no orientation input |
| Type-C PHY node | only `dp-port` and `usb3-port` children | no `extcon`, no `mode-switch`/`orientation-switch` |
| Connector node | roles and PDOs | no `mode-switch`, `orientation-switch`, `altmodes` |
| DWC3 wrapper | `dr_mode = "host"` | no role switch; no reset-on-role-change path |
| CDN-DP | `status = "disabled"` | display blocked; extcon-only driver |
| typec class | `typec_mux_register` etc. present | no provider registered |

The PHY's consumers are the USB3 controller (`phy.1`) and the Type-C port
(graph); the DP half (`phy.0`) has no consumer. The missing provider is the
gap: TCPM would call a switch/mux if one were registered against the port.

The working-state register values for the switch's target are in
`usb-c-phy-rk3399.md`: GRF `0xe580` bit 0 is the connector direction (0
normal, 1 flip; observed normal 0), GRF `0xe5c0` bit 0 is the pipe status
(0 ready), and GRF `0x2434` bit 12 enables the USB3 host port (observed 1).
A driver that implements the switch writes `0xe580` bit 0; the rest of the
sequence is in that document.

## What is required

### The interfaces

1. **Orientation switch.** A `typec_switch` provider whose `set` callback
   receives `TYPEC_ORIENTATION_NORMAL`, `TYPEC_ORIENTATION_REVERSE` or
   `TYPEC_ORIENTATION_NONE`. It must store the orientation and apply the lane
   flip to the Type-C PHY before the USB3 link is trained. The connector
   references it with `orientation-switch = <&provider>` **[GPL]**.
2. **Alt-mode mux.** A `typec_mux` provider whose `set` callback receives the
   mux state (`TYPEC_STATE_USB`, `TYPEC_STATE_SAFE`, or a DP state with the
   SVID/mode/VDO). It chooses USB3 lanes versus DP lanes and publishes the lane
   count. The connector references it with `mode-switch = <&provider>`
   **[GPL]**. This is only needed for alternate modes; the USB3 orientation
   problem is solved by the switch alone.
3. **Role switch.** A `usb_role_switch` lets TCPM change the DWC3 data role.
   The PBP DWC3 is fixed to `host`; device mode needs `dr_mode = "otg"` and a
   role switch **[GPL]**.
4. **Legacy alternative.** The downstream model registers all three as one
   `typec-extcon` bridge that also exposes an extcon with `USB`, `USB_HOST`,
   `DISP_DP` and the SuperSpeed/polarity properties; the PHY, `cdn-dp`, the
   USB2 PHY and DWC3 consume that extcon instead of typec mux/switch
   **[GPL]**.

### Device-tree wiring

Modern (typec mux/switch) shape:

| Node | Property | Value |
|---|---|---|
| connector | `orientation-switch` | switch provider phandle |
| | `mode-switch` | mux provider phandle |
| | `altmodes/displayport/svid` | `0xff01` (DP only) |
| | `altmodes/displayport/vdo` | `0x1c46` (DFP_D, receptacle, pins C/D/E) |
| | PDOs | dual-role and data-swap flags |
| `tcphy0` | `mode-switch; orientation-switch;` | makes the PHY register both providers |
| `cdn_dp` | `status` | `okay`; `phys = <&tcphy0_dp>` |
| `usbdrd_dwc3_0` | `dr_mode` | `otg`; plus `usb-role-switch` |
| | `snps,usb3-phy-reset-quirk;` | power-cycle the USB3 PHY across role/mode changes |

Legacy (extcon) shape: a `typec-extcon` node with `compatible =
"linux,typec-extcon-bridge"` and `usb-role-switch`, `orientation-switch`,
`mode-switch`; `extcon = <&bridge>` on `cdn_dp`, `tcphy0`, `u2phy0`,
`usbdrd_dwc3_0` and the FUSB302; `extcon,ignore-usb` on `u2phy0`;
`dr_mode = "otg"`; the same PDO and `altmodes` additions.

### Driver behaviour

- **Apply orientation at PHY power-on**, after TCPM reports it and before the
  USB3 link trains. A replug with the other orientation must update the switch
  and re-latch the PHY.
- **Program the lane-direction select.** The downstream PHY patch adds a
  `typec_conn_dir_sel` field (PHY/GRF registers around `0xe580`/`0xe58c`,
  bits 8..23) and clears it in `tcphy_phy_init()` so the lane direction
  follows the flip state **[GPL]**.
- **Mux only for alternate modes.** `TYPEC_STATE_USB` keeps four USB3 lanes;
  DP state C/E takes all four for DP; state D keeps two lanes for USB3; SAFE
  leaves no DP. The mux must be updated before the HPD event.
- **Role changes** may need the USB3 PHY reset quirk; the downstream DWC3 patch
  implements `snps,usb3-phy-reset-quirk` and requires `dr_mode = "otg"`.
- **Suspend/resume** must reapply the orientation and mux state: the PHY loses
  its configuration when powered down.
- **Do not attach the role-switch phandle to the FUSB302 blindly.** Armbian
  found it broke PD negotiation and alt mode on 6.18/6.19 and removed it; megi
  keeps it. Test both.

## What it affects

| Consumer | Impact today | After the fix |
|---|---|---|
| Dock USB3 hub and RTL8153 Ethernet | works only in the `normal` orientation; vanishes in reverse | works both orientations |
| Any USB3 device on the port (SS storage, SS hub, SS capture, SS device mode) | same one-orientation limit | both |
| USB2 devices (dock audio, card reader, USB2 hubs, HID) | unaffected — this is why the reader and audio survived | unchanged |
| PD and charging | unaffected; both orientations | unchanged |
| DisplayPort alt mode (dock HDMI/VGA) | blocked by the missing mux and the disabled controller | requires both the switch and the mux |
| DWC3 role (host/device, OTG) | fixed host | role switch available |
| Suspend/resume | orientation/mode state is lost with the PHY | must be re-applied |
| Internal eDP panel | unaffected (separate eDP controller) | unchanged |
| Driver bring-up and tests | a reverse plug makes a working USB3 driver look broken | always test both orientations |

The practical consequence for the Pinebook Pro dock is that its Ethernet,
and any USB3 device behind its SuperSpeed hub, is orientation-dependent until
the switch exists. The USB2 half of the dock is not.

## Implementation options

1. **Minimal USB3-only fix.** Register a typec switch provider in the Type-C
   PHY (or a small bridge), add `orientation-switch` to the connector, and
   apply the flip in the PHY's power-on path. No alt-mode mux, no `cdn-dp`, no
   DP. This removes the orientation coin flip for every USB3 device on the
   port, including the dock Ethernet, and is the smallest useful step.
2. **Legacy extcon bridge.** The proven downstream route (Armbian 6.18,
   megi ≤ 7.1): the `typec-extcon` bridge plus the HPD relay and the USB3 reset
   quirk, with `dr_mode = "otg"`. This also enables DP through `cdn-dp`.
3. **Modern typec mux/switch.** megi 7.2/7.3 and the unmerged upstream series:
   the PHY registers a typec switch and mux, `cdn-dp` uses the PHY bus width
   and `.hpd_notify`, and no extcon is needed. This is the shape to target
   for a new driver.

For RenkuOS the minimum is option 1: the dock's Ethernet and any USB3 device
must work in either plug orientation. The dock's network function is carried
by `usb_ecm`, so the constraint is the SuperSpeed link, not `ure`. The DP work
in `usb-c-dp-altmode.md` then builds on the same switch.

## Test plan

1. **Both orientations, USB3.** Plug a USB3 device or the dock in each
   orientation. Success: the root port reaches `configured`, the device
   enumerates at SuperSpeed, and the link rate is 5 Gbit/s in both.
2. **Orientation callback.** Trace the switch `set` calls; success is one
   `NORMAL` and one `REVERSE` across two plug-ins, with the PHY flip applied
   before power-on.
3. **USB2 regression.** The reader, audio and HID enumerate in both
   orientations (they do today).
4. **PD regression.** Charging and the PD contract are unchanged in both
   orientations.
5. **Replug/latch.** Replug with the opposite orientation; the SS link comes up
   without a reboot.
6. **Resume.** Suspend and resume with the dock attached; the SS link and
   orientation state recover.
7. **DP (when present).** Enter DP alt mode; check lane count and orientation
   against the dock's VDO `0x0c05`, and HPD.

## Open questions

1. Exact PHY/GRF registers for the USB3 lane flip, and whether USB3-only
   support needs the `typec_conn_dir_sel` change or a simpler flip bit.
2. Whether the DWC3 needs a reset when the orientation changes, or a re-latch
   of the PHY alone is enough.
3. Whether TCPM's orientation is always reliable on the PBP; the observed
   values matched the physical plug in both directions.
4. Whether the FUSB302 `usb-role-switch` phandle helps or breaks PD/alt mode on
   this kernel (Armbian removed it; megi keeps it).
5. Whether the dock's SuperSpeed hub has its own orientation handling, or
   relies entirely on the host's lane routing.
6. Which upstream revision lands the modern typec mux/switch path; the v13/v8
   series is still unmerged as of November 2026.
