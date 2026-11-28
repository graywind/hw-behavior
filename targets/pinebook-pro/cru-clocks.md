# RK3399 clock and reset tree for display, MMC and USB

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- NetBSD current: `sys/arch/arm/rockchip/rk3399_cru.c`, `rk3399_cru.h`,
  `rk3399_pmucru.c`, `rk_cru_pll.c`, `rk_cru_gate.c` (BSD-2-Clause). The
  RK3399 clock table, PLL rate formula and gate convention.
- OpenBSD current: `sys/dev/fdt/rkclock.c`, `rkclock_clocks.h` (ISC).
  Independent confirmation of the register layout and several entries.
- RK3399 TRM V1.4 Part 1: Chapter 2 (CRU), including the PLL and SDMMC
  phase registers, and Chapter 9 (the shared MMU). Used to confirm the
  register map, the write-mask convention and the PLL lock bit.
- Linux mainline: `drivers/clk/rockchip/clk-rk3399.c`,
  `drivers/pmdomain/rockchip/pm-domains.c`, and the RK3399/Pinebook Pro
  device trees (GPL-2.0). Reference only; facts that rest on this code are
  marked **[GPL]**.

Related: `mmc-dw-mshc-rk3399.md`, `usb-dwc3-host.md`, `usb-rk3399-phy.md`,
`vop-rk3399.md`, `edp-rk3399.md`.

## Blocks and addresses

The RK3399 splits clock, reset and power control across four blocks. The
addresses in the bring-up notes that say "CRU 0xff750000 + PMUCRU 0xff310000"
mix them up; the device tree is the authority:

| Block | Base | Purpose |
|---|---|---|
| CRU | `0xff760000` | main PLLs, clocks, gates, resets |
| PMUCRU | `0xff750000` | PMU-domain clocks (PWM, GPIO0/1, PMU bus) |
| PMU | `0xff310000` | power-domain control (`0x1000`) |
| PMUGRF | `0xff320000` | PMU general registers, GPIO0/1 pin control |
| GRF | `0xff770000` | general registers, USB2 PHY, MMC phase, eDP input select |

The crystal is 24 MHz (`xin24m`). Every PLL, gate and divider in this document
is relative to it unless stated otherwise.

## Register layout

CRU, from the base:

| Offset | Register block |
|---|---|
| `0x0000` | `LPLL` / `APLLL` registers |
| `0x0020` | `BPLL` / `APLLB` / `DPLL` registers |
| `0x0060` | `CPLL` registers |
| `0x0080` | `GPLL` registers |
| `0x00a0` | `NPLL` registers |
| `0x00c0` | `VPLL` registers |
| `0x0100 + 4n` | `CLKSEL_CON(n)`: mux and divider selects |
| `0x0300 + 4n` | `CLKGATE_CON(n)`: clock gates |
| `0x0400 + 4n` | `SOFTRST_CON(n)`: reset assertion |
| `0x0580 + 4n` | `SDMMC_CON(n)`: MMC drive/sample phase |

PMUCRU uses `PPLL_CON` at `0x0000` and `CLKSEL_CON(n)` at `0x0080 + 4n`.

Each PLL occupies five consecutive words (`CON0`-`CON4`).

### The write-mask rule

All of these registers use the Rockchip hiword write mask: the upper 16 bits
of the value written say which lower 16 bits change. A plain read-modify-write
inside software works only if the mask is supplied on the write. To set a field
to `v` under `mask`:

    write (mask << 16) | (v & mask)

Writing a value without the mask can clear unrelated fields. This applies to
`CLKSEL_CON`, `CLKGATE_CON`, `SOFTRST_CON`, the PLL control words, and the GRF
registers used below.

### Gates

A gate bit is **1 = clock off**. To enable:

    write (mask << 16) | 0

To disable:

    write (mask << 16) | mask

This is the convention in both BSD clock drivers **[BSD]**.

### Resets

A reset bit is **1 = asserted**, 0 = released. Assert with
`(mask << 16) | mask`; release with `(mask << 16) | 0`. The DTS lists the reset
names each consumer uses; the exact bit for each is in the `SOFTRST_CON`
tables of the clock drivers. Do not release a reset before the block's clocks
and power domain are up.

## PLLs

The RK3399 has two core PLLs of each kind for the big/little clusters plus the
shared PLLs:

- `CPLL`, `GPLL`, `NPLL`, `VPLL` are the general-purpose PLLs. `VPLL` is the
  display PLL; the others feed peripherals and the HDMI/DP paths.
- `LPLL` / `BPLL` are the cluster PLLs; not used by the peripherals in this
  document.

Rate formula for the non-3588 PLLs **[BSD]**:

    Fvco = Fref / REFDIV * FBDIV          (integer mode)
    Fvco = Fref / REFDIV * FBDIV
         + (Fref * FRACDIV >> 24)          (fractional mode)
    Fout = Fvco / POSTDIV1 / POSTDIV2

`Fref` is 24 MHz. `REFDIV`, `FBDIV`, `POSTDIV1`, `POSTDIV2` and `FRACDIV` are
fields in the PLL's `CON0`-`CON2`; the fractional part is `FRACDIV / 2^24`.
On the RK3399 the lock status is bit 31 of the third PLL word (`CON2`), and
`CON1`/`CON3` carry the hiword write mask in bits 31:16. The lock bit is not
in the same word on every Rockchip PLL generation, so do not generalise the
position. A PLL rate of 0 means the PLL is powered down or the parent is not
running.

The PLL values the firmware leaves are board- and boot-dependent. Read them
before assuming a rate. The device tree's `assigned-clock-rates` only cover
the clocks the boot loader applies; they are not a statement about every PLL.

## Display clocks

### VOP0 (big) and VOP1 (little)

Per VOP, from the main CRU:

| Clock | Register | Mux | Divider | Gate |
|---|---|---|---|---|
| `ACLK_VOP0_PRE` | `CLKSEL_CON(47)` | bits 7:6 (VPLL/CPLL/GPLL/NPLL) | bits 4:0 | `CLKGATE_CON(10)` bit 8 |
| `HCLK_VOP0_PRE` | `CLKSEL_CON(47)` | none, from `ACLK_VOP0_PRE` | bits 12:8 | `CLKGATE_CON(10)` bit 9 |
| `DCLK_VOP0_DIV` | `CLKSEL_CON(49)` | bits 9:8 (VPLL/CPLL/GPLL) | bits 7:0 | `CLKGATE_CON(10)` bit 12 |
| `DCLK_VOP0` | `CLKSEL_CON(49)` | bit 11 selects divided vs fractional | fractional at `CLKSEL_CON(106)` | follows the divider gate |
| `ACLK_VOP0` | - | from `ACLK_VOP0_PRE` | - | `CLKGATE_CON(28)` bit 3 |
| `HCLK_VOP0` | - | from `HCLK_VOP0_PRE` | - | `CLKGATE_CON(28)` bit 2 |

VOP1 is the same shape:

| Clock | Register | Gate |
|---|---|---|
| `ACLK_VOP1_PRE` | `CLKSEL_CON(48)` | `CLKGATE_CON(10)` bit 10 |
| `HCLK_VOP1_PRE` | `CLKSEL_CON(48)` | `CLKGATE_CON(10)` bit 11 |
| `DCLK_VOP1_DIV` | `CLKSEL_CON(50)` | `CLKGATE_CON(10)` bit 13 |
| `DCLK_VOP1` | `CLKSEL_CON(50)` bit 11, fractional at `CLKSEL_CON(107)` | - |
| `ACLK_VOP1` | - | `CLKGATE_CON(28)` bit 7 |
| `HCLK_VOP1` | - | `CLKGATE_CON(28)` bit 6 |

The device tree assigns `ACLK_VOP0/1` 400 MHz and `HCLK_VOP0/1` 100 MHz. The
pixel clock is not a fixed rate: `DCLK_VOP*` must be set to the panel timing's
pixel clock. For the Pinebook Pro panel that is 148.5 MHz.

The divider is the usual `div + 1` integer divider; the fractional path adds
a 24-bit fraction for exact non-integer ratios. If an exact 148.5 MHz cannot be
produced by an integer divider from the chosen PLL, use the fractional path or
choose a PLL rate that divides exactly. Do not assume the firmware's DCLK
values match the panel.

### VIO and eDP

| Clock | Register | Purpose |
|---|---|---|
| `ACLK_VIO` | `CLKSEL_CON(42)`, gate `CLKGATE_CON(11)` bit 0 | VIO bus |
| `PCLK_VIO` | `CLKSEL_CON(43)`, gate `CLKGATE_CON(11)` bit 1 | VIO peripheral |
| `PCLK_VIO_GRF` | gate `CLKGATE_CON(29)` bit 12 | GRF access for VIO/eDP |
| `PCLK_EDP` | `CLKSEL_CON(44)` mux bit 15 (CPLL/GPLL), div 13:8; gate `CLKGATE_CON(11)` bit 11 | eDP controller |
| `PCLK_EDP_CTRL` | gate `CLKGATE_CON(32)` bit 13 | eDP control |
| `PCLK_EDP_NOC` | gate `CLKGATE_CON(32)` bit 12 | eDP NOC |
| `SCLK_DP_CORE` | `CLKSEL_CON(46)` mux 7:6 (NPLL/CPLL/GPLL), div 4:0; gate `CLKGATE_CON(11)` bit 8 | DisplayPort core (USB-C DP, not the internal eDP) |

The internal eDP TX has its own PLL with a 24 MHz reference (see
`edp-rk3399.md`); `PCLK_EDP` is the register/control clock, not the link
clock. The VOP pixel clock and the eDP link rate are independent.

### Power

The display blocks are in the PMU's power domains. Domain IDs and bits
**[GPL]**:

| Domain | ID | Control bit | Notes |
|---|---|---|---|
| `VIO` | 15 | pwr bit 14 | parent of the video I/O blocks |
| `VO` | 16 | pwr bit 20 | parent of the VOPs |
| `VOPB` | 17 | no own pwr bit; QOS gate bit 7 | powered through `VO` |
| `VOPL` | 18 | no own pwr bit; QOS gate bit 8 | powered through `VO` |
| `EDP` | 25 | pwr bit 28 | own domain |

The PMU registers are at `0xff310000`: power-down control at `0x14`, status
at `0x18`, request/idle/ack at `0x60`/`0x64`/`0x68`. The bits are in the same
hiword-mask style. Linux notes that ARM Trusted Firmware manages the
power-transition times on this SoC **[GPL]**; a bare-metal driver should
poll the status rather than assume a fixed delay. The firmware normally leaves
the display domains on; read the status before touching them.

## MMC clocks

| Clock | Register | Details |
|---|---|---|
| `HCLK_SD` | `CLKSEL_CON(13)` | mux bit 15 (CPLL/GPLL), div 12:8; gate `CLKGATE_CON(12)` bit 13 |
| `SCLK_SDMMC` | `CLKSEL_CON(16)` | mux 10:8 (CPLL/GPLL/NPLL/PPLL/UPLL/24M), div 6:0; gate `CLKGATE_CON(6)` bit 1 |
| `SCLK_SDIO` | `CLKSEL_CON(15)` | same shape; gate `CLKGATE_CON(6)` bit 0 |
| `HCLK_SDMMC` | gate `CLKGATE_CON(33)` bit 8 | |
| `HCLK_SDIO` | gate `CLKGATE_CON(34)` bit 4 | |
| `SCLK_SDMMC_DRV` | `SDMMC_CON(0)` at `0x580` | drive phase/delay branch |
| `SCLK_SDMMC_SAMPLE` | `SDMMC_CON(1)` at `0x584` | sample phase/delay branch |
| `SCLK_SDIO_DRV` / `SAMPLE` | `SDIO_CON(0)` at `0x588`, `SDIO_CON(1)` at `0x58c` | same role for SDIO |

The phase registers are detailed in the TRM's SDMMC clock-generation table:
`SDMMC_CON0` has the initial-state bit (0), the drive phase in 90-degree steps
(bits 2:1), the drive delay-line element (bits 10:3) and the drive source
select (bit 11); `SDMMC_CON1` has the same shape for the sample side.

The Pinebook Pro device tree assigns `HCLK_SD` 200 MHz. The card clock is
`SCLK_SDMMC` / `SCLK_SDIO`; the controller's own fixed divide-by-2 and
`CLKDIV` then produce the card clock. See `mmc-dw-mshc-rk3399.md` for why
the `SCLK` rate must be read before computing a divider.

The drive/sample phase registers are part of the same clock block and are
written with the hiword mask. They are only needed above default speed.

## USB clocks

### USB2

| Clock | Gate | Purpose |
|---|---|---|
| `HCLK_HOST0` | `CLKGATE_CON(20)` bit 5 | EHCI/OHCI host0 |
| `HCLK_HOST0_ARB` | `CLKGATE_CON(20)` bit 6 | host0 arbiter |
| `HCLK_HOST1` | `CLKGATE_CON(20)` bit 7 | EHCI/OHCI host1 |
| `HCLK_HOST1_ARB` | `CLKGATE_CON(20)` bit 8 | host1 arbiter |
| `SCLK_USB2PHY0_REF` | `CLKGATE_CON(6)` bit 5 | 24 MHz PHY reference |
| `SCLK_USB2PHY1_REF` | `CLKGATE_CON(6)` bit 6 | 24 MHz PHY reference |

The PHY's 480 MHz output and its register gating are in the USB2 PHY block
(`usb-rk3399-phy.md`), not in the CRU.

### USB3 / DWC3

| Clock | Register | Purpose |
|---|---|---|
| `SCLK_USB3OTG0_REF` | gate `CLKGATE_CON(12)` bit 1 | 24 MHz reference |
| `SCLK_USB3OTG1_REF` | gate `CLKGATE_CON(12)` bit 2 | 24 MHz reference |
| `SCLK_USB3OTG0_SUSPEND` | `CLKSEL_CON(40)` mux bit 15, div 9:0; gate `CLKGATE_CON(12)` bit 3 | suspend clock |
| `SCLK_USB3OTG1_SUSPEND` | `CLKSEL_CON(41)` mux bit 15, div 9:0; gate `CLKGATE_CON(12)` bit 4 | suspend clock |
| `ACLK_USB3` | `CLKSEL_CON(39)` mux 7:6 (CPLL/GPLL/NPLL), div 4:0; gate `CLKGATE_CON(12)` bit 0 | USB3 AXI |
| `ACLK_USB3OTG0` | gate `CLKGATE_CON(30)` bit 1 | DWC3 core |
| `ACLK_USB3OTG1` | gate `CLKGATE_CON(30)` bit 2 | DWC3 core |
| `ACLK_USB3_RKSOC_AXI_PERF` | gate `CLKGATE_CON(30)` bit 3 | performance AXI |
| `ACLK_USB3_GRF` | gate `CLKGATE_CON(30)` bit 4 | GRF access |

The DWC3 wrapper also needs the Type-C PHY clocks (`SCLK_UPHY0_TCPDCORE` and
`SCLK_UPHY0_TCPDPHY_REF`, and the `1` versions) when the USB3/DP path is used;
the USB2 path does not.

### Power

`USB3` is PMU domain 24, pwr bit 27. The USB2 host PHYs are in the ALIVE/VIO
domain; the PHY block itself is always powered while its `phyclk` and the
USB2 PHY reference are running.

## PWM and backlight

| Clock | Register | Purpose |
|---|---|---|
| `PCLK_RKPWM_PMU` | PMUCRU gate `CLKGATE_CON(1)` bit 10 | PWM register clock |
| `PCLK_RKPWM` divider | PMUCRU `CLKSEL_CON(0)` div 6:0, parent `PPLL` | PWM counter clock |

The Pinebook Pro backlight is PWM0 at `0xff420000`, period 125 µs (8 kHz).
The PWM block is independent of the VOP's internal PWM. See
`edp-rk3399.md` for the duty/brightness relationship.

## Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-26, from `clk_summary`. These are Linux's
final rates after probe, not the rates U-Boot left:

| Clock | Rate | State |
|---|---|---|
| `pll_cpll` | 800 MHz | on |
| `pll_gpll` | 594 MHz | on |
| `pll_npll` | 1 GHz | reported, not enabled |
| `pll_vpll` | 141.4 MHz | on |
| `dclk_vop0` | 70.7 MHz | VOPB, ACLK/HCLK off |
| `dclk_vop1` | 148.5 MHz | VOPL, active eDP |
| `aclk_vop0/1` | 400 MHz | VOPL on, VOPB off |
| `hclk_vop0/1` | 100 MHz | VOPL on, VOPB off |
| `pclk_edp` / `pclk_edp_ctrl` | 100 MHz | on |
| `pclk_vio` / `pclk_vio_grf` | 200 MHz | on |
| `clk_sdmmc` | 50 MHz | SD card at 25 MHz |
| `clk_sdio` | 297 MHz | Wi-Fi at 148.5 MHz |
| `clk_usb2phy0/1_ref` | 24 MHz | on |
| `clk_usb3otg0/1_ref`, `_suspend` | 24 MHz | on |
| `aclk_usb3` | 297 MHz | on |
| `pclk_rkpwm_pmu` | 48.2857 MHz | PWM0/PWM2 |
| `clk_vop0/1_pwm` | 23.5667 MHz | VOP PWM, unused |

The MMC/SDIO `ciu` clocks are exactly 2x the card clocks, which is the fixed
divide-by-2 model in action. The active display is VOPL, not VOPB. PWM0's
48.2857 MHz clock makes the 125 us period 6036 cycles.

A second sample (2026-11-27, after the SD slot was left empty and the GPU
idled) refines four rows and answers the divider and eDP questions:

| Clock | Rate | State | Note |
|---|---|---|---|
| `dclk_vop1_div` | 148.5 MHz | on | integer divider, feeds `dclk_vop1` |
| `dclk_vop1_frac` | 7.425 MHz | off (enable count 0) | fractional path not used |
| `clk_dp_core` | 200 MHz | **off** | not needed by the internal eDP |
| `pclk_dp_ctrl` | 200 MHz | off | external DP controller |
| `pclk_edp_ctrl` | 100 MHz | on | the eDP controller's only clock |
| `aclk_vop0` / `hclk_vop0` | 400 / 100 MHz | **off** (enable count 0) | VOPB fully gated |
| `aclk_vop1` / `hclk_vop1` | 400 / 100 MHz | on (count 3) | VOPL active |
| `clk_sdmmc` | 800 kHz | SD slot empty, card clock off | |
| `clk_sdio` / `sdio_drv` / `sdio_sample` | 297 / 148.5 / 148.5 MHz | on | Wi-Fi at SDR104 |
| `clk_emmc` / `emmc_cardclock` | 200 MHz | on | eMMC HS200 |
| `aclk_emmc` | 198 MHz | on | eMMC AHB |
| `aclk_gpu` | 297 MHz | on | at the devfreq "200 MHz" OPP |
| `xin32k` | 32.768 kHz | on | feeds the SDIO pwrseq `ext_clock` |

The pixel clock is on the integer divider; the fractional divider is enabled
but not selected, so a mode change that lands on an exact PLL multiple does
not touch the fractional path. The eDP controller runs from `pclk_edp_ctrl`
alone: neither `clk_dp_core` nor `pclk_dp_ctrl` is enabled, so the internal
panel path does not use the DisplayPort core clock.

One rate worth remembering: the GPU's ACLK reads 297 MHz while devfreq reports
the 200 MHz OPP, the same nominal-versus-actual gap as the 600 MHz OPP running
at 594 MHz. Always read the clock, never trust the OPP label.

The Type-C PHY's clocks and resets were read at the same time, with the dock
working, from the **main CRU at `0xff760000`**: `CLKSEL_CON(64)` = `0x8f`
(TCPDCORE mux cpll, divider 16 → 50 MHz; TCPDPHY_REF mux xin24m, divider 1 →
24 MHz), `CLKGATE_CON(13)` = `0xf202` (bits 4/5 clear, both clocks on),
`CLKGATE_CON(21)` = 0 (PCLK gates on), `SOFTRST_CON(9)` = `0x4040` (bits 4/5
clear, `uphy` and `uphy-pipe` released; bits 6/14 are other resets) and
`SOFTRST_CON(20)` = 0 (`uphy-tcphy` released). The same offsets in the
PMUCRU (`0xff750000`) read 0 and are not this PHY's clocks. The full table
and bring-up order are in `usb-c-phy-rk3399.md`.

The CRU's raw registers are not readable through `/dev/mem` on this kernel
even with `iomem=relaxed` (the mmap is denied); the rates above come from
`clk_summary`. The PLL/phase register encodings remain from the TRM. Do not
read the inactive VOPB's registers through `/dev/mem`: its clocks are gated
and the access stalls the bus.

## Firmware state and safe reads

U-Boot and the EFI stub run with the display, USB and MMC clocks configured.
Before changing any of them:

1. Read the register and decode the mux and divider. Compare the result with
   the rate the consumer expects.
2. Check the gate: a clock that reads "off" may still be feeding a block whose
   output is active through another path.
3. Check the PMU status for the domain.
4. Never gate or reset a clock/domain that the console or the active
   framebuffer is using. The framebuffer path is the only display until the
   VOP driver is proven; losing it means a black screen with no console.
5. Write with the hiword mask and read back.

The Pinebook Pro's U-Boot display path uses the VOP and eDP, so the display
PLLs, VOP gates, eDP gates and panel are already on at handover. The safe
first step for a VOP driver is to read and preserve those settings, then
program the same mode, rather than starting from a reset state.

## Test plan

1. **Base addresses.** Read a known register from each block: CRU
   `CLKSEL_CON(16)` should be a plausible mux/divider, PMUCRU
   `CLKGATE_CON(1)` should have the PWM gate bit, PMU status should show the
   display domains on.
2. **Rate readback.** For `SCLK_SDMMC`, `SCLK_SDIO`, `DCLK_VOP0`, `PCLK_EDP`,
   decode the parent and divider and compute the rate. Compare against the
   value the driver intended. Success: the computed card clock is at or below
   the requested card clock, and DCLK is 148.5 MHz.
3. **Gates.** Read the gate registers before and after enabling a block.
   Success: the target bit changes from 1 to 0 and back, and no unrelated bit
   changes (proving the mask write).
4. **Resets.** Assert and release a spare reset, read the status. Success: the
   bit follows the write and the consumer recovers.
5. **No display glitch.** Toggle an unused gate (for example the second VOP's
   DCLK) and confirm the panel image is unaffected. That proves the display
   path's clock is not shared with the block being touched.
6. **Regression minimum.** After a cold boot, read the four rates and the
   display domain status; they must match the values the driver computes
   before it reprograms anything.

## Open questions

1. What PLL rates does U-Boot leave before Linux reprograms them? The final
   Linux rates are in the observation table above; the handover rates can only
   be read before the display driver probes, or from U-Boot's own serial log.
2. ~~Is the VOP pixel clock on the integer or fractional divider?~~ Closed:
   integer. `dclk_vop1_div` runs at 148.5 MHz and `dclk_vop1_frac` is disabled.
3. Which of `VOPB`/`VOPL` is powered through `VO` versus its own gate? VOPL's
   clocks are enabled and VOPB's are gated under Debian; the device tree puts
   `vop@ff8f0000` in power domain 18. VOPB's domain membership was not read
   (it is the inactive VOP; do not poke it).
4. ~~Does the eDP path require `SCLK_DP_CORE`?~~ Closed: no. Only
   `pclk_edp_ctrl` (100 MHz) is enabled; `clk_dp_core` and `pclk_dp_ctrl` stay
   off on the internal-panel path.
5. What does U-Boot leave in the MMC drive/sample phase registers? Not
   readable after Linux has reprogrammed them.
