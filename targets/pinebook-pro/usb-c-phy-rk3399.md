# RK3399 Type-C PHY: registers, clocks, resets and the working state

Status: draft
Board: Pinebook Pro (RK3399), Type-C PHY at `0xff7c0000`
Sources consulted:
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27, dock
  attached with the USB3 SuperSpeed hub and RTL8153 working (orientation
  `normal`). CRU, PHY and GRF registers read directly through a temporary
  read-only module; the module was removed afterwards.
- Linux `drivers/phy/rockchip/phy-rockchip-typec.c` (GPL-2.0): register
  offsets, the clock/reset model and the bring-up order. Facts marked
  **[GPL]**.
- Linux `drivers/clk/rockchip/clk-rk3399.c` and `clk.h` (GPL-2.0): the
  CLKSEL/CLKGATE/SOFTRST register layout and the Type-C PHY clock entries.
  **[GPL]**
- RK3399 device tree: the PHY's `reg`, `resets` and `reset-names`, and the
  GRF phandle.

Related: `usb-rk3399-phy.md` (the USB2 PHYs), `usb-c-mux-orientation.md`
(orientation and the mux), `usb-c-dp-altmode.md` (the DP side),
`cru-clocks.md`, `usb-c-dock.md`.

## Block

The Type-C PHY is a separate 256 KiB block at `0xff7c0000` (`0xff800000` for
the second instance). It carries both the SuperSpeed lanes and the DisplayPort
lanes, two PLLs (PLL0 for USB3, PLL1 for DP) and the lane mux. Port-level
control lives in the general GRF (`syscon@ff770000`), and the clocks and
resets live in the **main CRU at `0xff760000`**. The Pinebook Pro's device
tree references it with phandle 8, the `rockchip,rk3399-cru` node; the
PMU-domain clock controller at `0xff750000` (`rockchip,rk3399-pmucru`,
phandle 0x7e) is a different block and does not carry these clocks. Reading
the PMUCRU offsets instead is the easy mistake: they exist but hold PMU
clocks, not the PHY's.

| Item | Value |
|---|---|
| PHY register base | `0xff7c0000`, 256 KiB |
| GRF base | `0xff770000` |
| CRU base | `0xff760000` (phandle 8) |
| PMUCRU base | `0xff750000` (phandle 0x7e; not this PHY's clocks) |
| PHY clocks | `clk_uphy0_tcpdphy_ref`, `clk_uphy0_tcpdcore` |
| PHY resets | `uphy` (149), `uphy-pipe` (148), `uphy-tcphy` (332) |
| PHY IRQ | the Type-C PHY itself has none; the controller and TCPM report state |

## CRU registers

The RK3399 CRU layout is `CLKSEL_CON(n)` at `0x100 + 4n`,
`CLKGATE_CON(n)` at `0x300 + 4n` and `SOFTRST_CON(n)` at `0x400 + 4n`
**[GPL]**. The Type-C PHY uses:

| Register | Address | Field |
|---|---|---|
| `CLKSEL_CON(64)` | `0xff760200` | TCPDPHY_REF mux bit 15, divider bits 12:8; TCPDCORE mux bits 7:6, divider bits 4:0 |
| `CLKGATE_CON(13)` | `0xff760334` | bit 4 = TCPDPHY_REF gate, bit 5 = TCPDCORE gate |
| `CLKGATE_CON(21)` | `0xff760354` | bit 5 = PCLK TCPHY gate, bit 6 = PCLK TCPD gate |
| `SOFTRST_CON(9)` | `0xff760424` | bit 4 = `uphy-pipe` (SRST_UPHY0_PIPE_L00, id 148), bit 5 = `uphy` (SRST_UPHY0, id 149) |
| `SOFTRST_CON(20)` | `0xff760450` | bit 12 = `uphy-tcphy` (SRST_P_UPHY0_TCPHY, id 332) |

The reset ids map to register/bit as `bank = id / 16`, `bit = id % 16`
**[GPL]**. In the CRU a gate bit of 0 means the clock is on, and a SOFTRST
bit of 0 means the reset is deasserted.

The working `CLKSEL_CON(64)` is `0x0000008f`:

- bits 7:6 = 2 select **cpll** (the mux order is `xin24m`, `xin32k`, `cpll`,
  `gpll`) and bits 4:0 = 15 are a zero-based divider, i.e. divide by 16:
  800 MHz / 16 = **50 MHz** for `clk_uphy0_tcpdcore`, exactly what the clock
  framework reports.
- bit 15 = 0 selects `xin24m` for TCPDPHY_REF, and bits 12:8 = 0 divide by 1:
  **24 MHz**.

The divider encoding is the CCF default (zero-based, hardware value =
divider - 1); the driver's `DFLAGS` only add the hiword write mask
**[GPL]**. `CLKGATE_CON(13)` = `0x0000f202` has bits 4 and 5 clear (both PHY
clocks on); the other set bits belong to other clocks in the same register.
`SOFTRST_CON(9)` = `0x00004040` has bits 4 and 5 clear (both UPHY resets
released); bits 6 and 14 are other resets held asserted. `SOFTRST_CON(20)`
is 0, so the tcphy reset is released.

## PHY registers

The PHY register offsets are in units of 4 bytes in the driver; the addresses
below are the byte offsets from `0xff7c0000` **[GPL]**:

| Register | Offset | Meaning | Working value |
|---|---|---|---|
| `PMA_CMN_CTRL1` | `0x32000` | PMA common control; bit 0 = `CMN_READY` | `0x00000833` |
| `CMN_SSM_BANDGAP` | `0x00084` | bandgap/state machine | `0x00000003` |
| `CMN_PLLSM0_PLLLOCK` | `0x000b0` | USB3 PLL lock state | `0x00000064` |
| `CMN_PLLSM1_PLLLOCK` | `0x000d0` | DP PLL lock state | `0x00000064` |
| `PMA_LANE_CFG` | `0x30000` | lane assignment | `0x00005100` |

The driver writes `0x830` to `PMA_CMN_CTRL1` during the Type-C PHY 24 MHz configuration and then
polls bit 0 until it sets **[GPL]**. The working value `0x833` is exactly
`0x830 | CMN_READY`: the dev session's "PMA_CONM_CTRL1" is this register, and
the ready poll is bit 0.

`PMA_LANE_CFG` = `0x5100` is exactly the driver's D/F pin-assignment value,
the lane assignment it writes for the USB3+DP, non-flip case **[GPL]**.

The driver defines `CMN_PLLSM0_PLLLOCK`/`CMN_PLLSM1_PLLLOCK` but does not
poll them; the PLL lock comes from the calibration sequence and the ready
signal the driver waits on is `PMA_CMN_CTRL1` bit 0. Both PLLs read `0x64`
(100 decimal) in the working state; treat that as a locked state-machine
value, not as a bit mask.

## GRF port registers

The Type-C port configuration is in the GRF. Each entry is a value plus a
write-enable bit in the upper half. On this SoC a read returns only the low
value bits; the write-enable bits read as 0 (true for every register below),
so compare the low bits for state. For the Pinebook Pro's instance
(`ff7c0000`) **[GPL]**:

| Offset | Field | Bits | Working value |
|---|---|---|---|
| `0xe580` | connection-direction (orientation) | bit 0; write enable 16 | `0x000099e0` |
| `0xe580` | `usb3tousb2_en` | bit 3; write enable 19 | (same register) |
| `0xe588` | `external_psm` | bit 14; write enable 30 | `0x00007cc8` |
| `0xe5c0` | `pipe_status` | bit 0 (instance 0); bit 16 (instance 1) | `0x00000000` |
| `0x2434` | `usb3_host_disable` | bit 0; write enable 16 | `0x00001100` |
| `0x2434` | `usb3_host_port` | bit 12; write enable 28 | (same register) |
| `0x6268` | `uphy_dp_sel` | bit 19 (instance 0); bit 3 (instance 1) | `0x00000110` |

The second instance uses `0xe58c`, `0xe594`, `0xe5c0` bit 16, `0x2444` and
`0x6268` bit 3 **[GPL]**. Both Type-C PHY nodes are `status = okay` in the
board device tree and `clk_uphy1` is enabled, but the Pinebook Pro's only
Type-C connector is on instance 0; instance 1's pipe-status bit (16) reads 0
and has no port behind it.

The working values decode as:

- `0xe580` bit 0 = 0: the connector direction is **normal**, not flipped.
  This is the orientation bit the missing mux/switch would drive; the
  orientation is not applied by mainline, which is why reverse-plugged USB3
  fails (see `usb-c-mux-orientation.md`).
- `0xe5c0` bit 0 = 0: the pipe is ready. The driver polls this bit clear
  before enabling the host port.
- `0x2434` bit 12 = 1: the USB3 host port is enabled; bit 0 = 0, host
  disable clear.
- `0x6268` bit 19 = 0 in the read value `0x0110` (bit 8 and bit 4 set):
  the DP select is not forcing the PHY into DP mode while USB3 is running.

## Bring-up order

The Linux sequence, which the working state above results from **[GPL]**:

1. Enable the CRU clocks: select the TCPDPHY_REF and TCPDCORE parents and
   dividers in `CLKSEL_CON(64)`, clear the gate bits in `CLKGATE_CON(13)`,
   and clear the PCLK gates in `CLKGATE_CON(21)`. The working selector is
   `0x8f` (cpll/16 for TCPDCORE, xin24m/1 for TCPDPHY_REF); the framework
   then reports 50 MHz and 24 MHz.
2. Deassert `uphy-tcphy` (SOFTRST_CON(20) bit 12).
3. Write the cable orientation to GRF `0xe580` bit 0 (connection-direction). On
   the reference this is 0 (normal) because no extcon supplies a flip; the
   USB3 lane selection at step 4 follows the same flag.
4. Write `PMA_CMN_CTRL1 = 0x830` (24 MHz reference, PSM divide by 2), then
   configure the PLLs and lanes and write `PMA_LANE_CFG` (`0x5100` observed).
5. Deassert `uphy` (SOFTRST_CON(9) bit 5).
6. Poll `PMA_CMN_CTRL1` bit 0 (`CMN_READY`) until set. A read of `0x833` is
   the working state; a timeout here means the PHY never left reset or its
   clocks are wrong.
7. Deassert `uphy-pipe` (SOFTRST_CON(9) bit 4).
8. Poll the GRF `pipe_status` bit for the instance until it clears, then set
   `usb3_host_port` (GRF `0x2434` bit 12). A pipe-status bit stuck at 1 means
   the PIPE is not ready.

The Linux error path re-asserts `uphy` and `uphy-tcphy` and disables the
clocks when the ready poll times out **[GPL]**.

Each transition is a PHY/CRU/GRF write followed by a read on a different
block; the dev session's `dsb sy` between them is the right shape. The
working-state values let a boot diff each step instead of guessing at the
timeout.

## Observed working state

Debian 13, kernel 6.12.115, dock attached, Type-C orientation `normal`, VIA
`0817` SuperSpeed hub and RTL8153 enumerated:

| Register | Value |
|---|---|
| CRU `CLKSEL_CON(64)` | `0x0000008f` |
| CRU `CLKGATE_CON(13)` | `0x0000f202` |
| CRU `CLKGATE_CON(21)` | `0x00000000` |
| CRU `SOFTRST_CON(9)` | `0x00004040` |
| CRU `SOFTRST_CON(20)` | `0x00000000` |
| PHY `PMA_CMN_CTRL1` | `0x00000833` |
| PHY `CMN_SSM_BANDGAP` | `0x00000003` |
| PHY `CMN_PLLSM0_PLLLOCK` | `0x00000064` |
| PHY `CMN_PLLSM1_PLLLOCK` | `0x00000064` |
| PHY `PMA_LANE_CFG` | `0x00005100` |
| GRF `0xe580` | `0x000099e0` |
| GRF `0xe588` | `0x00007cc8` |
| GRF `0xe5c0` | `0x00000000` |
| GRF `0x2434` | `0x00001100` |
| GRF `0x6268` | `0x00000110` |

The values are from the **main CRU at `0xff760000`**. The same offsets at the
PMUCRU (`0xff750000`) read 0 and must not be used; that distinction was
verified by control reads: the CRU returns `PLL_CON0 = 0xa9` and
`CLKSEL_CON(0) = 0xf7e`, while the PMUCRU returns `CLKSEL = 0x100` and
`CLKGATE = 0xc0`. `CLKSEL_CON(64)` = `0x8f` decodes to cpll / 16 = 50 MHz for
TCPDCORE and xin24m / 1 = 24 MHz for TCPDPHY_REF, matching the clock
framework. `CLKGATE_CON(13)` bits 4/5 are 0 (clocks on);
`SOFTRST_CON(9)` bits 4/5 are 0 (resets released), with bits 6 and 14 held
asserted for other resets; `SOFTRST_CON(20)` is 0.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| `PMA_CMN_CTRL1` bit 0 never sets | PHY in reset, clocks off, or the 0x830 write lost | `SOFTRST_CON(9)/(20)`, `CLKGATE_CON(13)/(21)`, `CLKSEL_CON(64)` |
| bit 0 sets but pipe status stays 1 | pipe reset not released or PIPE not trained | `SOFTRST_CON(9)` bit 4, GRF `0xe5c0` |
| pipe ready but no device | host port not enabled or orientation wrong | GRF `0x2434` bit 12, `0xe580` bit 0 |
| USB3 dies after a replug | orientation flipped and no mux/switch | `0xe580` bit 0, `orientation` in sysfs |
| DP never starts | DP select or lane config not applied | GRF `0x6268`, `PMA_LANE_CFG`, `PMA_CMN_CTRL1` |

## Test plan

1. **Register identity.** With the dock working, read the table above; the
   values must match the observed state.
2. **Clock enable.** Clear `CLKGATE_CON(13)` bits 4/5 and confirm the clock
   framework reports 24/50 MHz.
3. **Reset order.** Assert and release the three resets in the order above
   and read the PHY ready bit after each step.
4. **Pipe.** Poll the GRF pipe status, then enable the host port and confirm a
   SuperSpeed device enumerates.
5. **Orientation.** Replug reversed; `0xe580` bit 0 and the USB3 link should
   follow the plug only if an orientation switch exists.
6. **DP.** When the DP path is implemented, check `0x6268` and the lane
   config after Enter Mode.

## Open questions

1. What does the PLL state-machine value `0x64` in `CMN_PLLSM0/1_PLLLOCK`
   encode? The driver defines the registers but does not poll them; the ready
   signal is `PMA_CMN_CTRL1` bit 0, so bring-up does not depend on it.
2. The GRF write-enable bits read as zero on this SoC. If a future revision
   returns them in the upper half, mask the low 16 bits before comparing
   state.
