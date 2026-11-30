# Pinebook Pro USB-C docking station

Status: draft
Board: Pinebook Pro (RK3399), official USB-C dock (HDMI, VGA, USB-C, SD reader)
Sources consulted:
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27, dock
  attached and replugged. Type-C class, USB device tree, DRM state, ALSA,
  network, power supply and the device tree read from the running system.
- Pinebook Pro / RK3399 device tree (GPL-2.0): the `usb-c-connector` node, the
  `rockchip,rk3399-cdn-dp` node and its endpoints, the Type-C PHY. Facts only.
- Linux mainline `cdn-dp-core.c`, `phy-rockchip-typec.c`, `fusb302.c` and
  `tcpm.c` (GPL-2.0): the extcon/PHY requirement, the lane/polarity properties
  and the absence of a Type-C mux. Facts marked **[GPL]**.
- Kernel commit `2513fa5c25d4` (2021, GPL-2.0): "Disable CDN DP on Pinebook
  Pro", the reason the node is off.
- PINE64 dock documentation and wiki (third-party): DP alt mode only, IT6564
  DP-to-HDMI/VGA converter, PDFL7102 PD controller, flip-the-cable advice.
- Manjaro ARM packaging history: the `linux-pinebookpro` DP-alt-mode patch,
  its removal in 2022 (MR !3), and the 2021 stable-update note.
- Armbian build PR #9245 (2026) and its 6.18/6.19 Pinebook Pro patch set,
  megi's kernel tree, and the unmerged upstream Type-C DP series (v13, 2025).

Related: `usb-c-dp-altmode.md` (the DP path in depth, history and driver
data), `usb-c-mux-orientation.md` (the orientation switch and mux
requirements), `usb-dwc3-host.md`, `usb-rk3399-phy.md`, `usb-rk3399-power.md`,
`graphics-driver.md`, `vop-rk3399.md`, `edp-rk3399.md`, `battery-charger.md`.

## What the dock is

A single USB-C uplink that fans out to USB 2.0/3.0 ports, gigabit Ethernet,
USB audio and an SD card reader, plus HDMI and VGA video carried over
DisplayPort alternate mode. Everything except the video is a plain USB device
behind hubs; the video is a DP alt-mode link that the dock converts to HDMI
and VGA on its side.

The dock is therefore three separate driver problems on the host:

1. Type-C role and alternate-mode negotiation (FUSB302 + TCPM + the Type-C
   PHY), which decides whether a DP link is established at all;
2. the CDN DisplayPort controller (`rockchip,rk3399-cdn-dp`), which takes a
   VOP output and drives the DP link;
3. ordinary USB class drivers for the hub tree, Ethernet, audio and mass
   storage.

## Observed on Debian

Dock attached at boot, then unplugged and replugged during the session; the
replug changed the Type-C state (partner and charging). DC charger connected,
eDP panel active.

### Type-C port

State after the replug.

| Attribute | Value |
|---|---|
| `data_role` | `[host] device` |
| `power_role` | `source [sink]` |
| `preferred_role` / `try-power-role` | sink |
| `power_operation_mode` | `usb_power_delivery` |
| partner `type` | `ama` (alternate-mode adapter) |
| partner `supports_usb_power_delivery` | yes |
| `usb_typec_revision` | 1.2 |
| `usb_power_delivery_revision` | 3.0 |
| `vconn_source` | no |

The FUSB302 is bound (`typec_fusb302` on `4-0022`), its interrupt is alive
(IRQ 74, `fsc_interrupt_int_n`), and the dock registers as a partner. The
connector node is a `usb-c-connector` with `data-role = dual`,
`power-role = dual`, `try-power-role = sink`, and both sink and source PDO
lists, but **no `altmodes` child**. The port is host on the data side and
**sink** on power: with the dock attached the battery charges through the hub
(`cw2015-battery` shows `Charging`, about 4.08 V, 93%), and `tcpm-source-psy`
reports `ONLINE=1`. An earlier plug attempt left the port with no partner and
no charging; a replug produced the AMA partner, which is consistent with
PINE64's guidance to flip the cable when the dock misbehaves.

Despite the AMA partner, there is **no alternate-mode object** under
`/sys/class/typec` (no `displayport` directory, no SVID/VDO attributes), and
the dock exposes a USB Billboard device — the standard fallback when an
alt-mode request fails.

### USB tree

Everything below sits on the first DWC3/xHCI controller (`fe800000`), i.e. the
USB-C port's own controller. The other controller (`fe900000`) is empty.

| Path | Device | Role |
|---|---|---|
| 5-1 | VIA Labs `2109:2817` | USB 2.0 hub, 4 ports, TT per port, per-port power switching |
| 6-1 | VIA Labs `2109:0817` | USB 3.0 hub, 4 ports |
| 5-1.4 | Terminus `1a40:0801` | USB 2.0 hub, 4 ports |
| 5-1.4.4 | Terminus `1a40:0801` | USB 2.0 hub, 4 ports |
| 5-1.4.4.1 | Genesys Logic `05e3:0751` | microSD reader, only with media |
| 5-1.4.4.3 | Fresco Logic `1d5c:7102` | USB Billboard, full speed, unbound |
| 5-1.4.4.4 | CMX/C&T `2000:dd00` | USB audio + HID, full speed |
| 6-1.3 | Realtek `0bda:8153` | RTL8153 gigabit Ethernet, SuperSpeed |

The Billboard device is the dock telling the host that an alternate mode it
offered was not entered. It was not present on the first attach and appeared
after the replug that also produced the AMA partner and charging.

Working in the reference:

- **Ethernet.** `r8152` binds the RTL8153 at 5 Gbit/s, link carrier is up at
  1000 Mbit/s full duplex, and the interface (the kernel's `enx…` name
  derived from the adapter's MAC; the MAC is omitted here) got a DHCP
  address on the LAN. This is the fastest network path on the board by a
  wide margin.
- **Audio.** ALSA card 1 is `C&T12L5V USB PnP Audio Device`: stereo
  `S24_3LE` playback at 48 kHz (adaptive OUT endpoint) and mono `S16_LE`
  capture at 48 kHz (async IN endpoint). A third interface is HID (likely
  volume/mute buttons), enumerated as a generic input device.
- **Hubs.** Both SuperSpeed and HighSpeed trees enumerate and bind `hub`;
  the two Terminus hubs are the dock's internal USB 2.0 fan-out for the audio
  device (and, presumably, the card reader).

### Video: not working

There is no dock display output in the reference:

- The only DRM connector is `card0-eDP-1` (the internal panel). `card1` is the
  Mali render node (panfrost), not a display card.
- The dock attaches as an AMA partner with USB-PD and charging works, but no
  DisplayPort alt-mode object appears, and the dock exposes a Fresco Logic USB
  Billboard device.
- The USB-C DP controller node `dp@fec00000` (`rockchip,rk3399-cdn-dp`) is
  present with its clocks, resets, GRF, PHY and two VOP input endpoints, but
  its `status` is **`disabled`** in this device tree.
- The driver is built in (`CONFIG_ROCKCHIP_CDN_DP=y`), the DP TX firmware
  `rockchip/dptx.bin` is installed, and the Type-C PHY `phy@ff7c0000` is
  `okay`. The blockers are the missing alt-mode advertisement and the missing
  extcon/mux bridge described below, not missing code or firmware.
- The DP controller has two inputs: endpoint 0 is wired to **VOPB**
  (`vop@ff900000`) and endpoint 1 to **VOPL** (`vop@ff8f0000`). The internal
  panel already owns VOPL, so a dock display should be driven from VOPB, which
  is currently gated off.

The dock's HDMI and VGA are produced from that one DP link inside the dock, so
both are blocked by the same gaps.

### SD card reader

With no card inserted, no storage device appears. With a card inserted the
reader enumerates as a **Genesys Logic microSD card reader**
(`05e3:0751`) at `5-1.4.4.1` (Terminus hub port 1), binds `usb-storage`, and
exposes a 15.9 GB card as `sda` with a FAT32 `sda1` that automounts. The reader
is therefore present all along but only enumerates when media is inserted; the
earlier observation without a card was not a missing device.

### Power

The port is **sink** on power and host on data, and the battery charges through
the dock (`cw2015-battery` reports `Charging`, about 4.08 V, 93%;
`tcpm-source-psy` reports `ONLINE=1`). This answers the USB-C charging question
for the dock path: a dock that offers PD source power can charge the Pinebook
Pro. A bare USB-C charger without a dock has not been tested. The first attach
left the port without a partner and not charging until the cable was replugged;
treat the attach as orientation/PD sensitive.

## Why alt mode does not come up

The dock now attaches correctly (AMA partner, USB-PD, charging), so the failure
is not the cable or the role. It is that the host never offers or enters
DisplayPort alternate mode, and mainline could not drive the DP output even if
it did:

1. **No alt-mode advertisement.** The `usb-c-connector` node has no `altmodes`
   child (no SVID/VDO for DisplayPort), so TCPM has nothing with which to answer
   the dock's Discover Modes. No `displayport` alt-mode object appears, and the
   dock falls back to its USB Billboard device (Fresco Logic `1d5c:7102`). This
   alone explains the Billboard and the dead HDMI/VGA.
2. **No extcon bridge.** Mainline `cdn-dp` requires, per port, an extcon
   (indexed `extcon` phandle) and a PHY, and it consumes the DisplayPort cable state, the
   lane count (2 or 4, from the SuperSpeed property) and the Type-C
   polarity property. The Pinebook Pro stack is FUSB302 +
   TCPM, which neither provides an extcon nor registers a typec mux for the DP
   lanes. This is exactly why the node is disabled: the 2020 enable produced
   `missing extcon or phy` / `-EINVAL` and broke all DRM component binding, so
   it was disabled in 2021 (commit `2513fa5c25d4`, merged for v5.16 and
   backported to 5.15.y) and never re-enabled. **Enabling `dp@fec00000` alone on this
   kernel reproduces that failure and can leave the machine without DRM** — it
   is not a useful test.
3. **No HPD path.** `cdn-dp` expects hot-plug events through extcon. Mainline
   Type-C DP publishes HPD through the DRM AUX bridge, which `cdn-dp` does not
   consume, so a downstream HPD relay is part of every working patch set.
4. **PHY stays in USB mode.** Without an extcon, `phy-rockchip-typec` returns
   the DFP-USB mode; the DP PHY (`phy-ff7c0000.phy.0`) has no consumer and the
   SuperSpeed lanes are never switched to the DP converter.

The firmware is not a blocker: `rockchip/dptx.bin` is installed (Debian's
`firmware-misc-nonfree`), and the DP PHY driver carries the lane/DPLL code.

### History and the working stacks

`usb-c-dp-altmode.md` carries the full version: the patch anatomy, the
device-tree values, the HPD path and the current landscape. In brief:

- Manjaro ARM carried Dan Johansen's "add DP alt mode to PBP" patch
  (`linux-pinebookpro`): a TCPM-to-extcon hack with `extcon = <&fusb0>` on the
  Type-C PHY and `typec-altmodes` on the connector. It worked on 5.7, broke on
  5.8, was fixed, and was **dropped in April 2022** as "sometimes working, but
  mostly broken"; users needing it were pointed at megi's tree. Manjaro ≤ 5.15
  was the last Manjaro kernel reported working.
- The Rockchip vendor BSP kernels (4.4/4.9) had working DP alt mode.
- Today the working routes are downstream: **megi's tree**
  (`codeberg.org/megi/linux`, `pbp-*` branches; prebuilt at `xff.cz/kernels`)
  and **Armbian 6.18-current / 6.19-edge** with PR #9245 (January 2026). Both
  carry the `typec-extcon` bridge driver (`CONFIG_TYPEC_EXTCON`, not upstream),
  the DT wiring (`altmodes` SVID/VDO, `extcon` on `cdn_dp` and the Type-C PHY,
  `mode-switch`/`orientation-switch`, `dr_mode = "otg"`), an HPD-through-extcon
  relay, and the `DP_CAP_RECEPT` fix.
- An upstream series adding typec mux/switch support to `phy-rockchip-typec`
  and a DP AUX/HPD bridge (letting `cdn-dp` work without extcon) was at v13 in
  December 2025 and is **not merged** as of November 2026; it targets the
  RK3399 EVB IND board, not the Pinebook Pro.

**Conclusion for this host.** Stock Debian 6.12 cannot drive the dock's video
by any device-tree or module change. The realistic options are to boot megi's
kernel and DTB, an Armbian 6.18/6.19 build, or to backport that patch set to
6.12 (plausible — the typec-extcon and DT changes target APIs present in 6.12 —
but unreported). The dock hardware itself is fine: it converts the one DP
stream to HDMI and VGA with an IT6564, and its PD controller is a PDFL7102
(PINE64 documentation); PINE64 also advises flipping the cable when the dock
misbehaves, which matched the attach failure here.

## What a driver has to do

Order matters: the display cannot come up before the role/alt-mode stack.

1. **Type-C attach and role.** The FUSB302 reports CC state over I2C
   (`4-0022`) and raises its interrupt on GPIO1 A2. The reference does register
   the dock as an AMA partner and does negotiate PD power (the battery charges
   through it), so attach and role work; the missing piece starts at alt mode.
2. **Alternate-mode advertisement.** The connector must publish the
   DisplayPort alt mode (SVID `0xff01` and a VDO) so TCPM can answer Discover
   Modes. Without it the dock shows a Billboard and stays USB-only. This is a
   device-tree gap in mainline, not a hardware limitation.
3. **Mux/bridge.** Something must translate the negotiated alt mode into the
   Type-C PHY's DP lane selection (lane count, orientation) and into the DP
   controller's plug/source events. Downstream kernels add a typec-to-extcon
   bridge and feed the DisplayPort cable state, lane count and polarity to `cdn-dp` and
   `phy-rockchip-typec`; the upstream direction is a typec mux/switch in the
   PHY plus an AUX/HPD bridge.
4. **CDN DP controller and HPD.** Enable `dp@fec00000`, drive it from a VOP —
   VOPB for a dock display while the panel uses VOPL — and deliver HPD from the
   Type-C side. The DP link is one display; the dock's HDMI and VGA conversion
   is invisible to the host.
5. **USB classes.** The hub tree is standard; Ethernet needs an RTL8153
   driver, audio a USB Audio Class driver, and the SD reader a mass-storage
   driver. None of these is board-specific beyond the IDs above.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| no partner in sysfs | attach not processed (orientation, CC) | replug or flip the plug; FUSB302 interrupts, CC status |
| partner is AMA, charging works, no alt mode | connector publishes no alt modes | `altmodes` in the connector DT, TCPM Discover Modes |
| Billboard device appears | alt-mode request failed or was refused | partner alt modes, `displayport` directory |
| partner has a DP alt mode but no connector | `dp@fec00000` disabled | device-tree status, `bound` lines in dmesg |
| DP connector present, no image | VOP not routed to the DP mux | VOP port endpoint selection, DCLK, HPD |
| HDMI dark, VGA lit (or reverse) | dock-side converter selection | dock hardware, not the host |
| Ethernet no link | RTL8153 driver or hub port power | `r8152` bind, carrier, hub port status |
| reader absent | no media, or reader hidden until card insert | hub ports, USB mass-storage bind |

## Quirks and unknowns

- **quirk (observed):** the first attach produced no partner and no charging;
  a replug produced an AMA partner and charging through the dock. PINE64's own
  dock page advises flipping the cable when the output misbehaves, so treat
  attach as orientation/PD sensitive.
- **quirk (observed):** the dock's USB3 side — the VIA `0817` hub and the
  RTL8153 — only enumerates in the **normal** Type-C orientation. In the
  reverse orientation the USB3 root port reports `not attached`, the Ethernet
  disappears, while USB2, PD, audio, the reader and charging keep working.
  The mainline Type-C PHY has no extcon/mux, so it never applies the
  orientation flip to the SuperSpeed lanes; this is the same missing switch
  as the DP alt mode. Flipping the plug (or marking the working orientation)
  restores Ethernet; a marker on the plug and cable is the practical fix for
  repeat test boots.
- **quirk (observed):** when alt mode is not entered the dock exposes a Fresco
  Logic `1d5c:7102` USB Billboard device. It was absent on the first attach and
  present after the replug.
- **quirk (observed):** the USB-C DP node is disabled by design in mainline:
  enabling it without an extcon fails probe with `missing extcon or phy` and
  breaks DRM component binding (the 2021 fix that disabled it, `2513fa5c25d4`).
  Do not enable it alone as a test.
- **quirk (documented by PINE64):** the dock supports DP alt mode only (not
  HDMI alt mode) and converts the DP stream to HDMI and VGA with an IT6564;
  its PD controller is a PDFL7102.
- **unknown:** whether the reader enumerates only with media inserted, and
  which Terminus port it uses.
- **unknown:** whether the dock's HDMI and VGA can be active at the same time,
  or whether it converts one DP stream and switches.
- **unknown:** whether backporting the 6.18 typec-extcon patch set to a 6.12
  Debian kernel works; it is plausible but unreported.

## Test plan

1. **Type-C attach.** Plug the dock; an AMA partner appears, the FUSB302
   interrupt advances, and the battery charges. (Passes on the reference after
   a replug.)
2. **Alt mode.** The partner exposes a DisplayPort alt mode with a plausible
   VDO, and no Billboard device is needed. Requires a patched kernel.
3. **DP output.** With `dp@fec00000` enabled, wired to an extcon/mux and fed
   from VOPB, a DRM connector appears and a mode sets; the dock's HDMI and VGA
   follow.
4. **USB classes.** Ethernet links at 1 Gbit/s and passes traffic; audio plays
   and records through card 1; a card in the dock's reader mounts (pending a
   card-in test).
5. **Power.** Battery charges through the dock. (Passes after a replug.)
6. **Regression minimum.** Dock attach, partner registered, Ethernet up,
   audio card present, card reader mounted (reader pending).

## Open questions

The DisplayPort questions (which stack to follow, the upstream series, the DP
alt-mode VDO) are in `usb-c-dp-altmode.md`. The dock-specific ones:

1. Which attach/orientation state is reliable? The first attach produced no
   partner; a replug produced an AMA partner and charging.
2. ~~Does the reader appear only with media?~~ Closed: it enumerates as
   Genesys `05e3:0751` only when a card is inserted.
3. Do HDMI and VGA work simultaneously, or does the dock switch between them?
4. Can a bare USB-C charger (no dock) charge the battery, now that the dock
   path is proven?
