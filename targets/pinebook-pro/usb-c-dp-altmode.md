# USB-C DisplayPort alternate mode on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399) and the official USB-C dock
Sources consulted:
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27, dock
  attached. Type-C class and PD objects, USB Billboard descriptors, DRM state,
  device tree and kernel configuration read from the running system.
- Pinebook Pro / RK3399 device tree (GPL-2.0): connector, Type-C PHY and
  CDN-DP nodes and the graph between them. Facts only.
- Linux `cdn-dp-core.c`, `phy-rockchip-typec.c`, `fusb302.c`, `tcpm.c`,
  `typec_displayport` (GPL-2.0): the interfaces each part expects. Facts marked
  **[GPL]**.
- Kernel commit `2513fa5c25d4` (2021): "arm64: dts: rockchip: Disable CDN DP on
  Pinebook Pro".
- Manjaro ARM `linux-pinebookpro` packaging history, Armbian build PR #9245
  and its 6.18/6.19 Pinebook Pro patch set, megi's kernel tree, and the
  unmerged upstream Type-C DP series (v13, December 2025).

Related: `usb-c-dock.md`, `usb-dwc3-host.md`, `usb-rk3399-phy.md`,
`usb-c-phy-rk3399.md`, `graphics-driver.md`, `vop-rk3399.md`,
`edp-rk3399.md`.

## Scope

This document is about the DisplayPort side of the USB-C port: the path from
the Type-C connector through the Type-C PHY to the CDN DisplayPort controller
and out to the dock's HDMI/VGA converters. The dock's USB devices are covered
in `usb-c-dock.md`; the internal eDP panel is covered in `edp-rk3399.md`.

It records what a future driver has to reproduce, what the mainline kernel
does and does not provide, and the engineering data gathered from the running
board (device-tree wiring, PD values, Billboard descriptors, driver
interfaces).

## The hardware path

The port is a standard Type-C connector with a FUSB302 controller, an RK3399
USB2 PHY and the RK3399 Type-C PHY, which carries both SuperSpeed and
DisplayPort lanes:

| Part | Node / address | Role |
|---|---|---|
| Type-C connector | `usb-c-connector` under `fusb30x@22` (I2C4 `0x22`) | CC/PD endpoint, roles, PDOs |
| FUSB302 | `4-0022`, interrupt on GPIO1 A2 (line 34) | CC detection, PD messages |
| USB2 PHY | `syscon@ff770000/usb2phy@e450` | USB2 D+/D- for the port |
| Type-C PHY | `phy@ff7c0000` | SuperSpeed and DP lanes; exposes `phy.0` (DP) and `phy.1` (USB3) |
| CDN DP | `dp@fec00000` (`rockchip,rk3399-cdn-dp`) | DP link, 2 or 4 lanes |
| Dock converter | IT6564 in the dock | DP to HDMI and VGA |

The device tree already wires the connector to all three PHY endpoints:

- connector port 0 ↔ `usb2phy@e450` (USB2),
- connector port 1 ↔ Type-C PHY `usb3-port`,
- connector port 2 ↔ Type-C PHY `dp-port`.

The CDN-DP controller has two VOP input endpoints: endpoint 0 is wired to
**VOPB** (`vop@ff900000`) and endpoint 1 to **VOPL** (`vop@ff8f0000`). The
internal panel owns VOPL, so a dock display should use VOPB.

The DP controller also needs the DP TX firmware `rockchip/dptx.bin`; Debian
installs it (98 320 bytes) through `firmware-misc-nonfree`.

## What the running host provides

Debian 13, kernel 6.12.115.

### Kernel configuration and modules

| Symbol | State | Meaning |
|---|---|---|
| `CONFIG_ROCKCHIP_CDN_DP` | y | the DP controller driver is built in |
| `CONFIG_DRM_ROCKCHIP` | m | the DRM driver is loaded and bound to the VOPs/eDP |
| `CONFIG_PHY_ROCKCHIP_TYPEC` | m | Type-C PHY driver, both PHYs registered |
| `CONFIG_TYPEC`, `CONFIG_TYPEC_TCPM`, `CONFIG_TYPEC_FUSB302` | m | Type-C/PD stack, bound and running |
| `CONFIG_TYPEC_DP_ALTMODE` | m | `typec_displayport` loaded (refcount 0) |
| `CONFIG_USB_ROLE_SWITCH` | y | role switch framework present |
| `CONFIG_EXTCON` | y | extcon present; the only providers built are unrelated chips |
| `CONFIG_TYPEC_EXTCON` | absent | the downstream bridge driver is not upstream |
| Type-C muxes | GPIO-SBU, IT5205, NB7VPQ904M | no RK3399 DP-lane mux |

### Device tree, as observed

- The connector is `usb-c-connector` with `data-role = dual`,
  `power-role = dual`, `try-power-role = sink`, `op-sink-microwatt =
  0x000f4240` (1 W), a sink PDO `0x040190fa` (5 V, 2.5 A) and a source PDO
  `0x0401908c` (5 V, 1.4 A).
- **No `altmodes` child.** There is no DisplayPort SVID/VDO for TCPM to
  advertise, so it cannot answer a partner's Discover Modes.
- The Type-C PHY node has **no `extcon`** property, and the CDN-DP node is
  `status = "disabled"`.
- The DWC3 wrapper's port is `dr_mode = "host"`, not `otg`.
- All copies of the board DTB (Debian's `/boot/dtbs`, the ESP copy and
  U-Boot's control FDT that the kernel actually receives) have the DP node
  disabled.

### Negotiation observed with the official dock

After a replug the dock attaches correctly:

| Item | Value |
|---|---|
| partner type | `ama` (alternate-mode adapter) |
| partner PD | supported; identity VDOs `id_header 0x6c0004e8`, `cert_stat 0x000f4246`, `product 0xa0200212` |
| port data role | host |
| port power role | sink; battery charges through the dock |
| PD revision | 3.0 |
| partner alt modes | `ff01` (DisplayPort), mode 1, VDO `0x00000c05`, **active=no**; a second object with SVID `04e8` |
| port alt modes | **none** (no `displayport` object on the port) |
| Billboard | Fresco Logic `1d5c:7102`, class 17, one alternate-mode slot with SVID `0x0000` |

The dock's DP capability VDO `0x0c05` decodes as UFP_D capable, no receptacle
bit (a captive plug), with UFP_D pin assignments C and D (`0x0c` in bits 8-15).
It is exactly what a dock/monitor presents: a sink offering pins C/D. The PBP's
correct source VDO `0x1c46` is DFP_D, receptacle, pins C/D/E, so the two
intersect on pins C and D — that is the pairing a working stack selects.

The second SVID `04e8` matches the low half of the partner identity header
(`id_header 0x6c0004e8`), i.e. the dock's PD controller also offers a vendor
alt mode. It is not display related.

The Billboard's descriptor does not carry a usable DP SVID/VDO: its single
alternate-mode entry is empty. It is only the failure indicator, and the mode
data above comes from the partner alt-mode object instead.

### The three gaps

1. **No port alt-mode.** The dock advertises DisplayPort (SVID `0xff01`, mode
   1, VDO `0x0c05`) and TCPM discovers it, but the connector has no `altmodes`
   child, so the port has no DP alt mode of its own. TCPM therefore never
   sends Enter Mode, the partner alt mode stays inactive, and the dock falls
   back to its Billboard device.
2. **No mux/bridge.** `cdn-dp` needs `EXTCON_DISP_DP`, the lane count and the
   polarity from an extcon; `phy-rockchip-typec` returns `MODE_DFP_USB` when no
   extcon is present. The PBP stack has neither an extcon provider nor a typec
   mux for the DP lanes. Downstream kernels add a typec-to-extcon bridge; the
   upstream direction is a typec mux/switch in the PHY plus an AUX/HPD bridge.
3. **No DP controller.** Because of gap 2, `dp@fec00000` is disabled in the
   board DTS (upstream commit `2513fa5c25d4`, merged for v5.16 and
   backported to 5.15.y).
   Enabling it alone reproduces `missing extcon or phy` / `-EINVAL` and breaks
   DRM component binding, so it must be enabled together with the bridge.

Gap 3 is the reason the display output is dead; gaps 1 and 2 are why the dock
never asks the host to switch its lanes.

The missing switch is not display-only. The Type-C PHY also needs the cable
orientation to route the SuperSpeed lanes. On the observed host the dock's
USB3 hub (VIA `0817`) and the RTL8153 only enumerate in the **normal**
orientation; in reverse the USB3 root port reads `not attached` and the
Ethernet disappears, while USB2, PD, audio and the card reader keep working.
Flipping the plug restores it. A RenkuOS Type-C PHY driver must apply the
orientation to USB3 as well as DP, or the dock's Ethernet only works one way.
`usb-c-mux-orientation.md` records the interfaces, device-tree wiring and the
impact on other devices.

## History and why the Manjaro patch broke

### The 5.7 model

Tobias Schramm wrote the patches in May 2020 and Dan Johansen ("Strit")
combined them as `add-dp-alt-mode-to-PBP` on 2 June 2020. It was never
upstream, and it did not use the Type-C mux/switch/role-switch model:

- **TCPM itself became an extcon provider.** The patch added an extcon device
  on the FUSB302, parsed two private connector properties (`extcon-cables` and
  `typec-altmodes`), mirrored the data role, cable state and CC polarity into
  `EXTCON_USB`, `EXTCON_USB_HOST` and the listed cables, and registered the
  port alt mode manually.
- **The DisplayPort alt-mode driver emitted `EXTCON_DISP_DP`** (and the
  SuperSpeed/polarity properties) from its own state machine.
- **The Type-C PHY advertised extcon property capabilities.**
- **The DTS wired `extcon = <&fusb0>` into `cdn_dp` and `tcphy0`**, with the
  connector property `typec-altmodes = <0xff01 1 0x001c0000 1>`.

`cdn-dp` itself was untouched; it has always been an extcon consumer.

### The invalid VDO

The legacy VDO `0x001c0000` has the receptacle bit clear, the DFP_D pin field
zero and the UFP_D field `0x1c`. It therefore described the PBP as a
sink-style port, not a source receptacle. The pin-assignment check could pass
or fail depending on the adapter, which is why the old stack worked for some
monitors and produced `No compatible pin configuration found` for others —
including on 5.7.19 with a Dell U2720Q. The correct source-receptacle VDO is
`0x1c46` (DFP_D, receptacle, pins C/D/E); interim patches used `0x0c0046`.

### The 5.8 "regression" was packaging, not the kernel

The files the patch touched are byte-identical between v5.7 and v5.8:
`tcpm.c`, `displayport.c`, `bus.c` and `phy-rockchip-typec.c` have no relevant
changes, and the PBP DTS's Type-C nodes are unchanged. The only related v5.8
change is the FUSB302 GPIO-descriptor conversion, which does not affect the
PBP because its device tree uses an `interrupts` property.

What happened is that the generic 5.8 package did not carry the out-of-tree
patch set, while `linux-pinebookpro` stayed on 5.7. Manjaro kept a working
5.7 package until the patches could be rebased; the "5.7.12 fix" (August 2020)
was a rebuild of that package, not a code fix. The December 2020
`linux-5.9.12-4` / `linux-rc-5.10-rc7-2` "fix" was likewise a rebase of the
same hack — the Guix 5.10.14 series still carries it, VDO included. Manjaro
never published a root-cause commit, and Strit's own description was that it
"stopped working, for no apparent reason, in 5.8".

### The real supersession

- **v5.13** added `typec_port_register_altmodes()` (`7b458a4c5d73`) and TCPM
  support for the standard `altmodes` child (`55d8b34772e0`), replacing the
  private `typec-altmodes` property with a real binding.
- **v5.15** made `data-role = "dual"` the PBP default (`d34a2131ab59`),
  stopping TCPM hard resets when a charger forces the device role.
- **v5.16** disabled `cdn_dp` on the PBP (commit `2513fa5c25d4`, backported to
  5.15.y): the mainline DT enabled the controller without an extcon, so probe
  failed with `missing extcon or phy` and broke DRM binding.
- **v6.0** made the pin-assignment macros receptacle-aware
  (`c1e5c2f0cb8a` plus a follow-up), removing one source of flakiness — but
  only if the port's own VDO carries the receptacle bit and a DFP_D field.
- **January 2022** Manjaro rebased onto megi's `typec-extcon` bridge (the
  model now used by Armbian and megi), with the standard `altmodes` node and
  VDO `0x0c0046`, later `0x1c46`.
- **April 2022** Manjaro dropped the patches for 5.18+, calling them
  "sometimes working, but mostly broken" and pointing users at megi's tree.

### Lessons for a 6.12 backport

Do not port the 5.7 TCPM hack. Its hooks (`tcpm_fw_get_caps_late`,
TCPM-owned extcon, private `typec-altmodes` parser) no longer exist in a
usable form, and modern TCPM drives mux/switch/role-switch through
`tcpm_mux_set()`. Port the bridge model instead, and expect:

- `typec_mux_register()`/`typec_switch_register()` descriptor APIs and a
  `void` platform remove (since 6.11);
- the standard `altmodes` node, not `typec-altmodes`;
- a separate HPD relay or the newer `displayport` phandle plus `.hpd_notify`;
- the FUSB302 `usb-role-switch` fwnode trap: Armbian removed it in PR #9245
  because it broke PD negotiation and alt mode on 6.18/6.19;
- the PHY `typec_conn_dir_sel` orientation fix;
- TCPM workarounds for duplicate alt-mode registration and PD capability
  re-registration;
- `rockchip/dptx.bin`, `CONFIG_TYPEC_EXTCON` and the DTS wiring listed above.

## Where support continues

As of 2026-11-27 the support is entirely out of tree, in two families.

### The legacy extcon bridge (works today)

- **Armbian rockchip64** `current` (6.18.44) and `edge` (7.3.3) carry the
  patch set. PR #9245 ("Fix typec on pinebook pro", merged 2026-01-14) says
  "pd negotiation and dp alt mode work on pbp" and was tested on current and
  edge; the official dock is not explicitly named. The patch adds a
  `linux,typec-extcon-bridge` node, enables `cdn_dp` with `extcon`, points the
  FUSB302 at the bridge, adds `mode-switch`/`orientation-switch`, changes DWC3
  to `dr_mode = "otg"`, and declares DP SVID `0xff01` with VDO `0x1c46`.
  Follow-ups rebased it (`#9527`, `#9711`, commit `461f7c8` for 7.2); the PBP
  is a community-supported (`csc`) board with `current,edge` targets.
- **megi's tree**: the prebuilt kernels are `7.0` (2026-05-08) and `7.1`
  (2026-07-14); 7.1 is called "the best tested release … in a while" and
  carries the legacy stack. No prebuilt carries the 2026-08-01 rewrite.
- **Manjaro ARM** worked through `linux-lts` 5.15 and the older
  `linux-pinebookpro` (5.7.19-era). The patches were dropped for 5.18+ in
  April 2022, and moving `linux-lts` from 5.15 to 6.1 in February 2023 ended
  it. There is no DP alt mode in current Manjaro.

### The modern mux/switch model (upstream shape)

- **megi's 2026-08-01 rewrite** (`orange-pi-7.2`/`7.3`, `typec-7.2`/`7.3`;
  the `pb-*` branches are PocketBook, not Pinebook) replaces extcon with
  modern APIs: a Type-C mode mux in `phy-rockchip-typec`, a published DP lane
  count, `cdn-dp` driven by a Type-C PHY, and a displayport altmode update of
  the mux before HPD. Its PBP DTS is the reference wiring:

  | Item | Value |
  |---|---|
  | `&cdn_dp` | `status = "okay"; phys = <&tcphy0_dp>;` |
  | connector | `displayport = <&cdn_dp>;` and `altmodes { displayport { svid = <0xff01>; vdo = <0x1c46>; } }` |
  | `&tcphy0` | `mode-switch; orientation-switch;` |
  | `&usbdrd_dwc3_0` | `dr_mode = "otg"; usb-role-switch;` |
  | PDOs | dual-role and data-swap flags added |

  The release note says the new implementation "needs wider testing before
  the submission upstream"; no official-dock report exists for 7.2/7.3.
- **Upstream** (Chaoyi Chen): the RK3399 Type-C DP series went v13
  (2025-12-08) → v14 (2026-01-19) → v15 (2026-03-04). The USB Type-C core
  patches were merged into `usb-next` (`67ab45426215`, `4dee13db29de`); the
  DRM/PHY/DT parts were split, with the DRM/bridge half at v8 (2026-10-20)
  adding `aux-hpd-typec-dp-bridge` and cdn-dp multi-bridge support, and the
  PHY half last seen at v11. Still unmerged. Sebastian Reichel's RK3588/RK3576
  DT series (2026-11) describes the modern connector altmodes but does not
  cover RK3399/PBP.
- **Reference boards**: the Gru Chromebooks are the mainline RK3399 example,
  but they use the ChromeOS EC as the Type-C controller (`google,extcon-usbc-
  cros-ec`) instead of a FUSB302. The ROCKPro64 has the same FUSB302 topology
  as the PBP and was tested with the v14 series in both cable orientations
  (hotplug works; audio untested) — the closest functional reference.

### Distributions

Only the two stacks above work. Stock Debian, Fedora, Gentoo, Arch Linux ARM
and both BSDs have no working DP alt mode; postmarketOS dropped its patches in
2021; NixOS only ever worked with an abandoned 5.16 custom kernel; the one
Arch ARM datapoint is a third-party 6.7.9 package with an older Dell dock.
The official Docking Deck itself has not been explicitly confirmed on the
2026 Armbian or megi stacks — PINE64 tested video on Manjaro.

## Anatomy of a working stack

This is the behavioural content of the working patch sets, extracted from the
patch files and the drivers they touch **[GPL]**. No code is reproduced.

### Device-tree wiring

The base `rk3399-base.dtsi` already gives `cdn_dp` its `rockchip,grf`, clocks
and a two-PHY list, and the PBP already has the connector's `ports` graph. A
working DT therefore only adds the bridge and the links:

| Node | Property | Value | Purpose |
|---|---|---|---|
| new bridge | `compatible` | `linux,typec-extcon-bridge` | Platform driver `typec-extcon` |
| `fusb30x@22` | `extcon` | bridge phandle | Lets the HPD relay find the bridge |
| | `usb-role-switch` | bridge phandle | Megi keeps it; Armbian removed it (it broke PD/DP) |
| connector | `sink-pdos` / `source-pdos` | dual-role and data-swap flags added | Allows role swap |
| | `mode-switch` | bridge phandle | TCPM's typec-mux lookup |
| | `orientation-switch` | bridge phandle | TCPM's typec-switch lookup |
| | `altmodes/dp/svid` | `0xff01` | Registers the port's DP alt mode |
| | `altmodes/dp/vdo` | `0x1c46` | DFP_D, receptacle, pin assignments C/D/E |
| | `displayport` (newer binding) | `&cdn_dp` | Tells the DP alt-mode driver which connector gets OOB HPD |
| `cdn_dp` | `status` | `okay` | Re-enables the controller |
| | `extcon` | bridge phandle | Lane count, orientation, DP notifier |
| | `phys` | `tcphy0_dp` | The single Type-C PHY used on this board |
| `tcphy0` | `extcon` | bridge phandle | USB/DP mode and plug orientation |
| | `mode-switch; orientation-switch;` | booleans | Newer model: PHY registers mux/switch instead |
| `u2phy0` | `extcon` | bridge phandle | Shares the bridge's charger/role state |
| | `extcon,ignore-usb;` | boolean | Stops BC1.2 from asserting USB role |
| `usbdrd_dwc3_0` | `dr_mode` | `otg` | Required for the USB3 PHY reset path |
| | `extcon` | bridge phandle | DRD role source |
| | `snps,usb3-phy-reset-quirk;` | boolean | Power-cycles the USB3 PHY across mode changes |
| `emmc_phy` | unchanged | already `okay` | No series touches it |

The DP capability VDO `0x1c46` decodes as: capability bits 0-1 = 2 (DFP_D),
receptacle bit 6, and DFP_D pin assignments C, D and E in bits 8-15. The
legacy 2020 Manjaro patch used the plug-form `0x001c0000` instead, with a
`typec-altmodes` array and `extcon-cables` list on the connector.

### The typec-to-extcon bridge

The bridge is a platform driver that registers three Type-C consumers and one
extcon provider:

- **Consumers:** a typec switch (orientation), a typec mux (alt mode) and a
  USB role switch. TCPM calls them; the bridge caches role, orientation, mux
  state and the active alt mode.
- **Provider:** an extcon with `DISP_DP`, `USB`, `USB_HOST` and the charger
  cables, advertising the SuperSpeed (`USB_SS`) and Type-C polarity properties.

On every change it re-syncs: no orientation means disconnected; polarity is
normal or reverse; a DP alt mode with SVID `0xff01` maps as follows:

| Alt-mode state | DP cable | USB_SS | Result |
|---|---|---|---|
| C or E | on | 0 | DP with 4 lanes |
| D | on | 1 | DP with 2 lanes plus USB3 |
| SAFE or USB | off | 1 | no DP, USB3 only |

The PHY reads `EXTCON_USB`/`EXTCON_DISP_DP` and the properties at
`power_on()` to choose UFP-USB, DFP-DP, or DFP-DP plus DFP-USB, and to set the
lane-flip bit. `cdn-dp` reads the same extcon for lanes and polarity and
registers a `DISP_DP` notifier. Megi's newer model replaces this with a typec
mux/switch in the PHY and `phy_set_bus_width()` for the lane count.

### HPD

The dock reports HPD over PD, so the DP alt-mode driver is the only source of
hot-plug events. In the 6.18 stack the mainline DRM out-of-band path does not
reach `cdn-dp` for two reasons: the DRM connector's fwnode is the `cdn_dp`
node, not the USB-C connector, so the OOB event cannot match it; and
`cdn-dp`'s bridge functions have no `.hpd_notify`, so the event would be
dropped anyway. Armbian adds a relay in the displayport driver that walks up
from the alt mode to the FUSB302's `extcon` phandle, sets the `DISP_DP` cable
and calls `extcon_sync()`. `cdn-dp` never reads the HPD property — the sync
is what schedules its event work. Megi's newer model fixes the two root
causes instead: the connector's `displayport` phandle and a real
`.hpd_notify`, with the mux updated before the event.

### Receptacle matching

The DP capability VDO's receptacle bit changes which pin-assignment field is
meaningful. The downstream fix builds both pin masks after applying the
receptacle swap, rejects a plug-to-plug connection, rejects a zero
intersection, and logs both VDOs. The upstream driver only checks the
receptacle bit; a naive cross-AND mis-handles real docks.

### What `cdn-dp` needs

- One `extcon` phandle and one PHY per port, paired by index. The PBP supplies
  one extcon and `tcphy0_dp`, so only port 0 exists; probe fails with
  "missing extcon or phy" if neither is found.
- `rockchip,grf`, the `grf` clock, and `rockchip/dptx.bin` (a 64-second
  firmware wait and a 5-second DPCD timeout).
- On enable: PHY power-on, the GRF HPD-select write, the firmware mailbox HPD
  read, the polarity and lane properties, then `set_host_cap(lanes, flip)`.
- The newer model makes the extcon optional: lanes come from
  `phy_get_bus_width()`, flip is false, and the PHY's mux/switch handles the
  rest.

### Why `dr_mode = "otg"` matters

The downstream DWC3 patch powers the USB3 PHY around role and connection
changes; that only works when the controller is in OTG mode. On the PBP the
upstream `host` mode prevents the PHY from being re-latched when the cable or
alt mode changes. The property `snps,usb3-phy-reset-quirk` is what the patch
implements.

### The four variants at a glance

| Aspect | Armbian 6.18 | megi 6.19 | Manjaro 2020 | megi 7.3 topic |
|---|---|---|---|---|
| Mechanism | dedicated bridge | same bridge | TCPM itself as extcon | PHY mux/switch |
| Alt modes | connector child | connector child | `typec-altmodes` array | connector child |
| HPD | extcon relay | none (controller HPD only) | configure/exit only | `.hpd_notify` |
| Lanes | `USB_SS` property | same | pin assignment | `phy_set_bus_width` |
| Orientation | switch → extcon | same | CC2 polarity | PHY switch |
| Role | dwc3 otg + extcon | same, plus fusb302 phandle | not wired | otg/host per board |
| PBP DT in branch | yes | yes | yes (`&cdn_dp`) | topic branch alone: no |

Armbian's 7.3/7.4 tree has already diverged from the 6.18 semantics: the
receptacle patch is disabled and the TCPM alt-mode-unregister patch is gone,
so the 6.18 set is the safer reference.

## What a driver has to reproduce

A clean-room implementation needs, in order:

1. **Re-enable `cdn_dp` with a PHY.** Either the extcon model (extcon on the
   controller and PHY) or the newer PHY bus-width plus `.hpd_notify` model.
   Keep `rockchip,grf`, the `grf` clock and `rockchip/dptx.bin` available.
2. **Register the port's DP alt mode** from the connector `altmodes` child:
   SVID `0xff01`, VDO `0x1c46` (DFP_D, receptacle, pin assignments C/D/E).
   This is the *port* alt mode, not the partner's; it is what lets TCPM answer
   the dock's Discover Modes.
3. **Map DP states to lanes and orientation:** C/E = 4 lanes, D = 2 lanes plus
   USB3, SAFE/USB = no DP; polarity normal/reverse from the cable.
4. **Deliver HPD.** Prefer the connector `displayport` phandle plus a real
   `.hpd_notify`, updating the mux before the event. If using extcon, declare
   `EXTCON_PROP_DISP_HPD` on the provider and treat the `extcon_sync()` as the
   kick — `cdn-dp` does not read the property.
5. **Respect the receptacle bit** when matching pin assignments and reject
   plug-to-plug connections.
6. **Keep `cdn-dp`'s index pairing** (extcon phandle *i* with PHY index *i*),
   and supply only the ports the board has; the PBP has one.
7. **Keep `dr_mode = "otg"`** and the USB3 PHY reset quirk if the PHY must be
   re-latched on role or cable changes.
8. **Do not treat the bridge's `svid` and role/mode booleans as inputs.** The
   functional links are the connector's `mode-switch` and `orientation-switch`
   phandles (and optionally `usb-role-switch`).
9. **Test both with and without the FUSB302 role-switch phandle.** Armbian
   removed it because it broke PD negotiation and alt mode; megi keeps it.
10. **No eMMC PHY work:** `&emmc_phy` is already enabled upstream.

## Data collected for a future driver

| Item | Value |
|---|---|
| FUSB302 I2C | bus 4, address `0x22`; IRQ GPIO1 A2 (line 34) |
| Connector PDOs | sink `0x040190fa` (5 V 2.5 A), source `0x0401908c` (5 V 1.4 A) |
| `op-sink-microwatt` | `0x000f4240` (1 W) |
| Partner PD identity | `id_header 0x6c0004e8`, `cert_stat 0x000f4246`, `product 0xa0200212` |
| Partner DP alt mode | SVID `0xff01`, mode 1, VDO `0x00000c05` (UFP_D plug, pins C/D), active `no` |
| Port alt mode | none (no `altmodes` child) |
| Billboard | `1d5c:7102`, class 17, one slot, SVID `0x0000`, URL www.frescologic.com |
| DP VOP inputs | endpoint 0 = VOPB (`ff900000`), endpoint 1 = VOPL (`ff8f0000`) |
| Type-C PHYs | `phy-ff7c0000.phy.0` = DP (no consumer), `phy.1` = USB3 (consumed by `fe800000.usb`) |
| DP firmware | `rockchip/dptx.bin`, 98 320 bytes |
| Connector graph | port 0 = usb2phy, port 1 = usb3 PHY, port 2 = dp PHY |
| DWC3 mode | `host` |

## PD trace captured

The Debian kernel exposes no dynamic-debug callsites for `tcpm`, `fusb302` or
`typec_displayport` (only the `typec` class has some), so the trace was taken
with the function tracer plus a kprobe on `tcpm_queue_vdm` to read the 32-bit
VDM header TCPM queues.

A detach/replug produced (detach at t=2106.9, attach at 2112.6, a second
renegotiation at 2114.1). The VDM headers TCPM sent decode as:

| Header | SVID | Command | Meaning |
|---|---|---|---|
| `0xff00a001` | `0xff00` | 1 | Discover Identity (host request, after connect) |
| `0xff00a002` | `0xff00` | 2 | Discover SVIDs |
| `0xff01a003` | `0xff01` | 3 | Discover Modes for **DisplayPort** |
| `0x04e8a003` | `0x04e8` | 3 | Discover Modes for the vendor SVID |

The low half `0xa0xx` is the standard structured-VDM header (SVID-valid bit,
version 1, command in bits 4:0). The sequence is TCPM running its normal
partner discovery: identity, SVIDs, then a mode query for each SVID the dock
advertises. The function trace adds `tcpm_typec_connect`, `tcpm_mux_set` and
`tcpm_unregister_altmodes` around the attach, and `tcpm_pd_receive` /
`tcpm_pd_rx_handler` for every message.

There is **no** Enter Mode VDM (command 4), and no `tcpm_altmode_enter`,
`typec_altmode_enter` or `dp_altmode_*` call. The dock advertises DP alt mode
and TCPM discovers it — the partner alt mode object exists with SVID `0xff01`,
mode 1, VDO `0x0c05` — but the port has no DP alt mode of its own, so TCPM
cannot select it, `active` stays `no`, and the dock falls back to its Billboard
device (which enumerates about 1.5 s later).

This is direct evidence that the missing connector `altmodes` node is the
first blocker, independent of the PHY and `cdn-dp` work. The dock is not
refusing to offer DP; the host never gives it a mode to enter.

## Data still to capture

- Whether the dock drives HDMI and VGA together or switches between them.
- The DPCD link rate/lane count the dock reports once a working stack trains
  the link (the capability VDO only gives pin assignments).
- The exact behaviour of the second SVID `04e8` vendor mode.

## Test plan

1. **Alt-mode registration.** With the connector publishing DP alt mode, the
   dock's Discover Modes is answered and a `displayport` alt-mode object with
   SVID `0xff01` appears; the Billboard device disappears.
2. **Lane switch.** On Enter Mode, the Type-C PHY `phy.0` is powered in DP
   mode, `phy.1` keeps USB3, and the lane count/orientation match the VDO.
3. **Link training.** `cdn-dp` loads `dptx.bin`, reads the dock's DPCD and
   trains at the rate/lane count the dock reports.
4. **Scanout.** A connector appears, a 1920x1080 mode sets on VOPB, and the
   dock's HDMI and VGA show the image.
5. **HPD.** Unplugging the dock produces a disconnect; replugging retrains.
6. **Power.** Charging continues through the dock during and after alt mode.
7. **Regression.** Internal eDP keeps scanning out on VOPL throughout.

## Open questions

1. ~~Which VDO does the dock accept?~~ Answered: the dock offers SVID `0xff01`,
   mode 1, VDO `0x0c05` — UFP_D, plug, pin assignments C/D. The port VDO
   `0x1c46` (DFP_D, receptacle, C/D/E) intersects it on C/D; `0x0c0046` also
   matches. The old `0x001c0000` has no capability bits and was simply wrong.
2. Which model should RenkuOS implement: the extcon bridge (proven on 6.18
   Armbian) or the typec mux/switch model (megi 7.2/7.3 and the upstream
   direction)? The mux model is the future; the bridge is the tested present.
3. Does the upstream DRM/bridge v8 series plus the PHY series work on the PBP
   with a small DT addition, or is the EVB IND/ROCKPro64 wiring required?
4. How does the dock behave if alt mode is refused but HPD/DPCD is asserted
   anyway (the "always-on DP" case)?
5. Does the dock switch between HDMI and VGA, or drive both at once?
