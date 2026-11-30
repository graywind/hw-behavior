# Safe hardware validation on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 + RP1)
Sources consulted:
- Observation: safe capture on 2026-11-29, in two tiers. Tier 1 read
  `/proc`, sysfs, PCI config space, the live device tree and firmware
  interfaces only. Tier 2 read the PM-guarded V3D and HDMI debugfs dumps.
  No raw MMIO, `regmap` window, pinctrl/GPIO debugfs, DWC2/xHCI regdump or
  HVS/MOP/pixel-valve register dump was read.
- The capture host runs Gentoo Linux with kernel `6.18.38-v8-16k+`. Host
  and image identifiers are deliberately omitted.

Related: every document under `targets/raspberry-pi-5/`; especially
`bcm2712-v3d-gpu.md`, `bcm2712-display-hdmi.md`,
`bcm2712-clocks-power.md`, `bcm2712-sd-sdio.md`, `rp1-pcie.md` and
`boot-chain.md`.

## Method

Tier 1 is driver-mediated: `dmesg`, `/proc/iomem`, `/proc/interrupts`,
`lspci -vvv -xxx`, sysfs, `/sys/class/drm`, `mmc` debugfs state files,
`clk_summary`, `regulator_summary`, `pm_genpd_summary`, thermal/hwmon,
`vcgencmd`, `/proc/asound` and the boot partition. It touches no device
register directly.

Tier 2 is limited to files whose drivers take a runtime-PM reference before
reading:

- `v3d_ident` and `v3d_regs`, read under a runtime-PM reference.
- `hdmi0_regs` and `hdmi1_regs`, read under a runtime-PM resume reference.

The HVS, MOP, pixel-valve, DWC2 and xHCI debugfs dumps were deliberately
not read because their Linux implementations have no equivalent PM guard.

## Confirmed

| Item | Documented | Observed |
|---|---|---|
| RP1 endpoint | `0002:01:00.0`, `1de4:0001` | Present; driver `rp1` |
| RP1 BARs | BAR0 16 KiB, BAR1 4 MiB, BAR2 64 KiB | `0x1f00410000`, `0x1f00000000`, `0x1f00400000` |
| NVMe endpoint | `0001:01:00.0`, `126f:2263` | Present; 16 KiB BAR at `0x1b80000000` |
| V3D identity | 7.1.10.16, 3 slices, 3 TMUs, 12 QPUs, MMU/MSO, no TFU/L3C | `v3d_ident` matches exactly |
| V3D hub registers | `IDENT0/1/2/3`, MMU and interrupt layout | `IDENT0=0x42554856`, `IDENT1=0x00081117`, `IDENT2=0x00001900`, `IDENT3=0x00020a10` |
| V3D core registers | `CTL_IDENT0/1`, `CTL_MISCCFG`, `CLE`, `CSD`, `ERR` | `CTL_IDENT0=0x07443356`, `CTL_IDENT1=0x81001431`, `CSD_STATUS=0`, `ERR_STAT=0x1000` idle |
| V3D MMU | `MMU_CTL`, `MMU_DEBUG_INFO`, VIO registers | `MMU_CTL=0x060d0c01`, `MMU_DEBUG_INFO=0x20804664` |
| V3D state | DRM card0/render, runtime suspend | Clients present, device suspended, `bo_stats` 681 BOs / 71,376 KiB |
| HDMI connectors | HDMI-A-1 connected, HDMI-A-2 disconnected | Confirmed; HDMI-A-1 enabled, modes 640×480, 800×600, 640×480 |
| HDMI EDID | YDK 4230, 640×480@75 | Confirmed by `edid-decode` |
| HDMI register names | `vc4_hdmi_regs.h` groups | `hdmi0_regs` and `hdmi1_regs` names match the documented groups |
| HVS/display clocks | disp 648 MHz, core 500 MHz, pixel/bvb 324 MHz | `fw-clk-disp=648 MHz`, `fw-clk-core=500 MHz` |
| Firmware clocks | ARM 1.5–2.4 GHz, V3D 500 MHz, HEVC/ISP 500 MHz | ARM 2.2 GHz, V3D 500 MHz (enable count 0), HEVC/ISP 500 MHz |
| Fixed clocks | `xosc` 50 MHz, `emmc2` 200 MHz, UART 44.2368 MHz | Confirmed; `clk_pwm1` 50 MHz |
| Power domains | V3D domain suspended, USB on, HDMI off | `v3d off-0`/device suspended, `usb on`, `hdmi off-0` |
| MMC | `mmc0` off/no card; `mmc1` 50 MHz DDR50, 1.8 V | Confirmed; SDIO `02D0:4345`, 4-bit |
| Thermal | CPU thermal zone, fan cooling device | 60.9 °C at capture; `pwm-fan` cooling device present |
| Wi-Fi NVRAM | Pi 5 board files | `brcmfmac43455-sdio.raspberrypi,5-model-b.{bin,txt,clm_blob}` present |
| Boot | `BOOT_ORDER=0xf461`, `kernel_2712.img`, `initramfs_2712` | Confirmed; `config.txt` and `cmdline.txt` present |
| PCIe/RP1 firmware | RP1 endpoint and firmware driver | `rp1-firmware` bound; firmware version in `dmesg` |

No contradiction with the documents was found. Dynamic values (CPU clock,
temperature, `bo_stats`) vary with load and are not treated as constants.

## Additional safe captures

A follow-up safe pass captured, without MMIO:

- The exact running kernel config via the standard `configs` module
  (`CONFIG_IKCONFIG=m`), and the build identity, `Module_2712.symvers` and
  `System_2712.map` from the matching firmware build.
- The VideoCore `dt-blob.dts` and the selected boot overlays.
- Watchdog state: inactive, 15 s timeout, `nowayout=0`.
- `rfkill` state for `phy0` and `hci0`, and the LED triggers.
- V4L2 capabilities and formats for the HEVC decoder (`rpi-hevc-dec`,
  `/dev/video19`) and the ISP backend (`pispbe`, `/dev/video20` onward).

The exact config, symvers, System.map, `dt-blob.dts` and raw capture files
are kept in local refs, not in this public repository.

A separate safe capture took the live device tree, `/proc/iomem`,
`/proc/interrupts`, PCI config space, clock/power/regulator summaries, RTC,
audio cards and the firmware/bootloader configuration. The derived facts
are in `firmware-view.md`; the raw bundle stays in local refs because it
contains host identifiers and the image-specific root command line.

## Bench register capture (2026-11-29)

A local, read-only probe module was built against the exact running kernel:
source commit `d485ddf2eea99380b2724f6dc638d3d72e5294b3`, the extracted
config, `Module_2712.symvers`, and a matching
`6.18.38-v8-16k+ SMP preempt mod_unload modversions aarch64` vermagic. Its
`module_layout` CRC (`0x91d66ee9`) matched the firmware symvers. The module
is a local one-off and is not in this repository.

Every register is a named table entry; there is no address parameter. The
probe takes a runtime-PM reference only when the device reports runtime PM enabled
and never writes. The watchdog, DWC2 and SDHCI host devices report runtime
PM as disabled, so their drivers do not gate those blocks and the probe read
them directly. V3D and HDMI were left to the guarded debugfs paths.

All seventeen probes were run after the reboot described below, one
`insmod`/`rmmod` at a time, checking for `Internal error` or
`Unable to handle` after each. None faulted.

```
PM          PM_RSTC=0x00000202 PM_RSTS=0x00001000 PM_WDOG=0x00000000
DWC2        GOTGCTL=0x001c0001 GOTGINT=0x00000000 GAHBCFG=0x00000031
            GUSBCFG=0x20001707 GRSTCTL=0x80000000 GINTSTS=0x04000021
            GINTMSK=0xf300080e GRXFSIZ=0x00000306 GNPTXFSIZ=0x01000306
            HPTXFSIZ=0x02000406 HCFG=0x00000200 HFNUM=0xb8951f74
            HAINT=0x00000000 HAINTMSK=0x00000000 HPRT=0x00021405
SDHCI mmc1  DMA_ADDRESS=0x00000000 BLOCK_SIZE=0x7040 BLOCK_COUNT=0
            ARGUMENT=0x21000040 TRANSFER_MODE=0x0013 COMMAND=0x353a
            PRESENT_STATE=0x01ff0000 HOST_CONTROL=0x1e POWER_CONTROL=0x0f
            CLOCK_CONTROL=0x0207 TIMEOUT_CONTROL=0x03 SOFTWARE_RESET=0
            NORMAL_INT_STATUS=0 ERROR_INT_STATUS=0
            NORMAL_INT_ENABLE=0x010b ERROR_INT_ENABLE=0x03ff
            SIGNAL_ENABLE=0x010b STATUS=0x03ff HOST_CONTROL2=0x800c
            CAPABILITIES=0x15eac832 CAPABILITIES2=0x8000a577
            ADMA_ERROR=0 ADMA_ADDRESS_LO=0x0606820c ADMA_ADDRESS_HI=0
SDHCI mmc0  DMA_ADDRESS=0 BLOCK_SIZE=0 BLOCK_COUNT=0 ARGUMENT=0
            TRANSFER_MODE=0 COMMAND=0 PRESENT_STATE=0x000a0000
            HOST_CONTROL=0 POWER_CONTROL=0 CLOCK_CONTROL=0
            TIMEOUT_CONTROL=0 SOFTWARE_RESET=0
            NORMAL_INT_STATUS=0 ERROR_INT_STATUS=0
            NORMAL_INT_ENABLE=0x1003 ERROR_INT_ENABLE=0x00ff
            SIGNAL_ENABLE=0x1003 STATUS=0x00ff HOST_CONTROL2=0
            CAPABILITIES=0x15eac832 CAPABILITIES2=0x8000a577
            ADMA_ERROR=0 ADMA_ADDRESS_LO=0 ADMA_ADDRESS_HI=0
V3D hub     HUB_AXICFG=0 HUB_UIFCFG=0x00000045
            HUB_IDENT0=0x42554856 HUB_IDENT1=0x00081117
            HUB_IDENT2=0x00001900 HUB_IDENT3=0x00020a10
            HUB_INT_STS=0 HUB_INT_MSK_STS=0x00000085
            GMP_STATUS=0x00000030 GMP_CFG=0 GMP_VIO_ADDR=0
            MMU_CTL=0x060d0c01 MMU_PT_PA_BASE=0x0003a800
            MMU_HIT=0 MMU_MISSES=0 MMU_STALLS=0
            MMU_ADDR_CAP=0x00000fff MMU_SHOOT_DOWN=0
            MMU_BYPASS_START=0 MMU_BYPASS_END=0x00000fff
            MMU_VIO_ID=0 MMU_ILLEGAL_ADDR=0x8000a318 MMU_VIO_ADDR=0
            MMU_DEBUG_INFO=0x20804664
V3D core    CTL_IDENT0=0x07443356 CTL_IDENT1=0x81001431
            CTL_IDENT2=0xc0078101 CTL_MISCCFG=0x00000006
            CTL_INT_STS=0 CTL_INT_MSK_STS=0xffff0038
            CLE_CT0CS=0 CLE_CT1CS=0 CLE_CT0EA=0 CLE_CT1EA=0
            CLE_CT0CA=0 CLE_CT1CA=0
            PTB_BPCA=0 PTB_BPCS=0 CSD_STATUS=0 ERR_STAT=0x00001000
V3D SMS     SMS_REE_CS=0 SMS_TEE_CS=0x00000050
HVS         DISPCTRL=0x00002454 DISPSTAT=0x00001000 DISPID=0x00000400
            DISPLIST0=0x802000f0 DISPLIST1=0x00000002 DISPLSTAT=0
            DISPCTRL0=0 DISPBASE0=0
MOP         DST_PTR=0 DST_PITCH=0 DIM=0 DST_CTRL=0x014f0000
            PROGRESS=0 DST_PTR_HIGH=0
MOPLET      DST_PTR=0 DST_PITCH=0 DIM=0 DST_CTRL=0 PROGRESS=0
            DST_PTR_HIGH=0
Pixel valve 0  PV_CONTROL=0x00177001 PV_V_CONTROL=0x20000003
            PV_HORZA=0x00780040 PV_HORZB=0x00100280
            PV_VERTA=0x00100003 PV_VERTB=0x000101e0
            PV_INTEN=0 PV_INTSTAT=0 PV_STAT=0x00000644
            PV_HACT_ACT=0 PV_MUX_CFG=0x00000020
Pixel valve 1  PV_CONTROL=0x07174000 PV_V_CONTROL=0x00000002
            PV_HORZA=0x00180030 PV_HORZB=0x00080140
            PV_VERTA=0x00210002 PV_VERTB=0x000a01e0
            PV_INTEN=0 PV_INTSTAT=0 PV_STAT=0x00000700
            PV_HACT_ACT=0 PV_MUX_CFG=0x00000020
AVS         TEMP=0x000106c2
RP1 eth_cfg CONTROL=0 STATUS=0 CLKGEN=0x00000080 INTR=0
            INTE=0x00000001 INTS=0
RP1 GEM     NET_CTRL=0x00000010 NET_CFG=0x01560048 NET_STAT=0x00000006
            USRIO=0 DMA_CFG=0x70180f10 TX_STAT=0
            RX_QBAR=0x0765c000 TX_QBAR=0x0a288000 RX_STAT=0
            INTR_STAT=0 INTR_EN=0 INTR_DIS=0 INTR_MASK=0x3fffffff
            PHY_MAINT=0x60aa0000
RP1 GPIO    GPIO0_STATUS=0x0abe0000 GPIO0_CTRL=0x00000085
            GPIO1_STATUS=0x0abe0000 GPIO1_CTRL=0x00000085
            INTR=0 PROC0_INTE=0 PROC0_INTS=0
RP1 PCIe    MSIX_CFG_0=0x00000009 MSIX_CFG_1=0x00000009
            INTSTATL=0 INTSTATH=0
```

On a later clean boot the driver's PM-guarded `v3d_regs` dump agreed with
the probe for `HUB_UIFCFG`, `MMU_CTL`, `MMU_VIO_ID/ADDR`,
`MMU_DEBUG_INFO`, `GMP_STATUS/CFG/VIO_ADDR` and `PTB_BPCA/BPCS`.
`HUB_AXICFG` is not in the driver's 7.1 register list (it is 3.3–4.2 only),
so the observed zero is not a meaningful 7.1 value.

`PM_RSTS` bit 12 is set and `PM_WDOG` is zero, so no watchdog timer was
armed at capture time. `HPRT = 0x00021405` reports a connected, enabled
high-speed port. `HFNUM` is a free-running frame counter and varies. The
HVS and pixel valve 1 read as disabled/idle on this headless boot, while
pixel valve 0 is enabled; the timing fields differ accordingly. Both SDHCI
hosts report the same `CAPABILITIES`/`CAPABILITIES2` pair, and mmc0 reports
`PRESENT_STATE = 0x000a0000` with no card. `MMU_PT_PA_BASE` and the two GEM
queue base addresses are live DMA addresses and vary per boot.

The AVS temperature register was read once without incident. The original
freeze was a whole-window `regmap` dump, not a single read of `TEMP`.

Two address-translation facts were also captured from the live device tree
and boot log:

- `1000005100.iommu` has aperture `0xa00000000`–`0xb00000000` and serves
  `1000800000.codec` and `1000880000.pisp_be` (group 0).
- `1000005200.iommu` has aperture `0xa00000000`–`0xa80000000` and serves
  `axi:gpu` (vc4 display) and `107c580000.hvs` (group 1).
- V3D (`1002000000.v3d`) has no `iommus` property and no attach line. It is
  not behind a system IOMMU; its own MMU maps to physical addresses.
- `MMU_DEBUG_INFO = 0x20804664` decodes to PA width 36, VA width 36 and
  MMU version 4 (`30 + field`). Linux still allocates a 4 MiB page table
  and uses a 4 GiB aperture.

### Capture incident

The first SDHCI pass read the 16-bit `BLOCK_COUNT` register at offset
`0x06` with a 32-bit access. That is an unaligned device access and caused
an alignment fault (`ESR = 0x96000021`, `FSC = 0x21`) in the module's init.
The host stayed up and the `insmod` task was killed. A retry on the tainted
kernel then faulted inside `finit_module` (`FSC = 0x07`, level 3
translation fault), left the module loaded with a live refcount, and the
host stopped answering SSH although ICMP still replied. It needed a reboot.
After the reboot, the width-aware build ran every probe cleanly; the
incident is recorded because the rules below matter for any repeat.

Rules learned:

- Use `readb`/`readw`/`readl` at the width the SD Host Controller spec
  gives, not a 32-bit access everywhere.
- After any oops, reboot before loading another module. Do not retry on a
  tainted kernel.
- Keep the watchdog armed during bench register work; it was not armed for
  this pass.

### Gated core registers

A later extension added the hub MMU/GMP registers and a separate core pass
over `L2CACTL`, `SLCACTL`, `L2TCACTL`, `L2TFL*`, `PTB_BPOA/BPOS/BXCF` and
the `PCTR_*` registers. The hub pass completed and produced the values
above. The core pass wedged the SoC: both ICMP and SSH stopped and the
board needed a power cycle.

The Linux debugfs register list omits exactly those core registers — from
that group it reads only `PTB_BPCA`/`PTB_BPCS` — which is consistent with
clock-gated sub-blocks. Treat the omitted set as non-static: capture it
only during an active job or perfmon session, or on an isolated bench,
never as an idle register read.

## GPU command-stream and job capture (2026-11-29)

Mesa 26.1.6 on the running Plasma session; GL renderer `V3D 7.1.10.2`,
Vulkan ICD `broadcom_icd.aarch64.json` (v3dv, API 1.3.354). Workloads:
`es2gears_wayland` (GLES2) and `vkgears` (Vulkan), both 300x300, run as the
desktop user on the live Wayland session. Raw dumps are kept in local refs,
not in this repository.

- `V3D_DEBUG=cl` produced decoded command lists for both APIs, bounded to
  800 KiB each.
- GL: one bin CL and one render CL per frame. 300x300, 64x32 tiles (5x10),
  depth16, early-Z, render target 16f; the store packet uses UIF (No XOR)
  and an `rgb10_a2` output. The render CL opens with the tile-render
  config, render-target/Z-clear fields and the tile-list/supertile config,
  then emits per-tile `TILE_COORDS`/`END_LOADS`/`STORE`/`CLEAR_RT`/
  `END_TILE`, then `GENERIC_TILE_LIST` and `SUPERTILE_COORDS`, and ends
  with `END_RENDER`. The bin CL carries `TILE_BINNING_MODE_CFG`, clip and
  viewport state, VCM cache size, `GL_SHADER` records, `VERTEX_ARRAY_PRIMS`
  and `PRIM_LIST_FORMAT`.
- Vulkan: v3dv emits extra 1x1 and 4x4 initialisation CLs in addition to
  the 300x300 main pass; the main pass also uses 64x32 tiles and the same
  bin/render split.
- Trace (`v3d:*` over 3 s of GL): 695 submit ioctls, 1390 `submit_cl`
  (BCL+RCL), 695 BCL and 695 RCL interrupts, and 227 CPU jobs of type 2
  (`TIMESTAMP_QUERY`). BCL and RCL for a frame share one seqno. GL produced
  no cache-clean events; those belong to the CSD path.
- Live probe samples during the workload: `CT0/CT1` current and end
  addresses move and differ mid-job, `PTB_BPCA/BPCS` are nonzero,
  `CSD_STATUS=0`, and `ERR_STAT` alternates between `0x1000` and 0. MMU
  hit/miss/stall counters stayed 0. `bo_stats` reported 254 BOs and
  44,576 KiB during the run.
- HVS and pixel valve read while the session was live: PV0 was enabled
  (`PV_CONTROL=0x00177001`, `PV_INTEN=0x80`); HVS values were unchanged
  from the earlier idle capture, so this pass did not show a different
  scanout configuration.

- Sascha Willems' `triangleVulkan13` (MIT; Vulkan 1.3 dynamic rendering and
  synchronization2) was built against v3dv with the Wayland backend and
  captured four frames at 1280x720. Stores use UIF (No XOR) with `rgba8`
  output, plus small 1x1/9x2 initialisation CLs.
- `vulkanScene` (MIT) also built and ran. Its CL dump is dominated by
  glTF/ktx upload: the first 16 MiB contained only upload and
  initialisation CLs, so its draw stream was not reached. `vkgears` and
  `triangleVulkan13` supply the Vulkan draw streams.
- Both demos were built and run under a local metrics/kernel-log stream so
  a hang or reboot would leave the evidence on the capture machine. The
  binaries and assets are local references, not repository content.

### Sustained 60 s workload passes

Each demo ran for 60 s as the desktop user with all `v3d:*` tracepoints
enabled and no command-list dumping; the dump overhead had reduced an
earlier pass to under 1 fps.

| Workload | Demo CL submissions | Rate | Notes |
|---|---|---|---|
| `es2gears_wayland` (GL) | 4,490 | ~74.8/s | one per frame at 75 Hz |
| `vkgears` (Vulkan) | 13,476 | ~224.6/s | three per frame at 75 fps |
| `triangleVulkan13` | 111,279 | ~1,854.7/s | three per frame, about 618 fps |
| `vulkanScene` | 21,754 | ~362.6/s | scene submission rate |

- The `v3d_core0` interrupt delta was two interrupts per total CL
  submission (BCL + RCL); `v3d_hub` interrupts stayed at 0–11 per minute.
- `vcgencmd measure_clock v3d` rose under every load: `es2gears` 861→1150
  MHz, `vkgears` 717→1150 MHz, `triangleVulkan13` 789→933 MHz,
  `vulkanScene` 717→1150 MHz. This confirms the 1.15 GHz load clock.
- BO state before→after: `es2gears` 207/40,176 KiB→222/42,640 KiB;
  `vkgears` 221/42,208→219/42,576; `triangleVulkan13` 204/40,048→
  216/41,152; `vulkanScene` 207/40,176→218/44,752.
- No trace events were lost. No cache-clean events were attributable to
  these raster workloads; the only pair observed came from a kworker on the
  CSD/cache path.

Packet field layouts and the QPU shader code visible in the dumps come from
Mesa (MIT). The raw dumps are local references and are not republished.

## Early tryboot capture (2026-11-29)

A custom initramfs (dracut module `99rpicapture`) was booted with one-shot
tryboot using the normal kernel, DTB and root/LUKS command line plus
`log_buf_len=4M`. A `pre-mount` hook wrote `/proc/cmdline`,
`/proc/version`, `/proc/iomem`, `/proc/interrupts`, `/proc/meminfo`, the
clock, power-domain and regulator summaries and a live DTS dump to
`/dev/kmsg`. The normal Gentoo root then booted and the records were read
over SSH.

The capture produced 3,699 records. Observed at `pre-mount`:

- Early framebuffer arguments: 640x480, 16 bpp, `fbswap=1`.
- Clocks: display 648 MHz, HEVC/ISP 500 MHz, V3D 500 MHz with no users,
  HDMI0/1 108 MHz unused, PWM1 50 MHz, I2S 50 MHz unused, Ethernet
  125 MHz, eMMC2 200 MHz.
- Power domains: HDMI, USB, V3D, ISP, camera, DSI, H.264 and image were all
  `off-0` at this point.
- Regulators: 3.3 V and 5 V present; SD IO at 3.3 V; `wl-on` at 3.3 V; SD
  and camera rails off.
- The live DTS confirms the 5 MiB `memreserve`, PSCI method, GIC-400,
  `chosen` framebuffer and reserved-memory layout recorded in
  `firmware-view.md`.

The raw 224 KiB log is kept in local refs; it contains host identifiers and
the image-specific root command line and is not published.

The UEFI path was exercised separately. A 2 GiB GPT ESP on an SD card
carried the UEFI shell, the decompressed ARM64 EFI `Image`, the capture
initramfs and the Pi DTB. The SD is first in this board's boot order, so
the firmware enters UEFI without changing the NVMe partition table. A
one-shot `tryboot` with `RPI_EFI.fd` is the alternative entry, but the SD
ESP was the path used here.

Linux under UEFI did not become a capture platform on this firmware:

- EDK2's Synchronous Exception was removed by writing
  `MemoryAttributeManagerData = 0` (EFI Memory Attribute Protocol
  disabled) under GUID `EFAB3427-...`. The kernel then booted to
  initcalls.
- It panicked with an asynchronous SError while applying pin-control
  state during an early driver probe. Skipping the BCM2712/RP1
  pin-control initcalls avoided the panic `[GPL]`, but the SD, PCIe/NVMe
  and USB disappeared; dracut waited for the encrypted root mapper and
  dropped to an emergency shell with no keyboard. The initramfs could
  not write the capture.
- The likely cause is the boot-partition DTB being the raw build while
  the firmware's live DTB at `0x1F0000` carries its fixups (model Rev
  1.1, 6 MiB memreserve, root `#size-cells = 1`, `system`/`chosen`).
  A future Linux attempt should pass the live DTB, not the boot-partition
  copy, and should use a capture-only initramfs that powers off after the
  hook.

The validated UEFI capture used the shell's firmware commands:

```
fs1:
memmap > memmap.txt
dmpstore -all > vars.txt
smbiosview > smbios.txt
devtree > devtree.txt
dh > handles.txt
drivers > drivers.txt
devices > devices.txt
ver > ver.txt
map > map.txt
dmem -b 0x38470000 0x10000 > acpi.hex
dmem -b 0x1f0000 0x20000 > dtb.hex
```

The shell is UEFI 2.70 / EDK II and has no `acpiview`; the ACPI region
and live DTB were captured as hex with `dmem` and reconstructed offline.

Results:

- Firmware `v0.1-12-gdb4fb2a`, SMBIOS 3.3, Pi 5 Model B Rev 1.1
  (`E04171`), 16,370 MiB usable.
- ACPI `XSDT`: `FACP`, `BGRT`, `DBG2`, `GTDT`, `APIC`, `MCFG`, `PPTT`;
  `DSDT` via `FACP`; no `IORT`/`SSDT`; `SPCR` present but unreferenced.
- `APIC` confirms GICv2: GICD `0x107fff9000`, GICC `0x107fffa000`, GICV
  `0x107fffe000`, GICH `0x107fffc000`, VGIC 25, perf GSIVs 48-51, four
  CPUs.
- `MCFG`: ECAM `0x1000108000`/`0x1000118000`/`0x1000128000` for segments
  0/1/2, bus 0.
- `PPTT`: four processor nodes. `GTDT`: EL1 timer GSIVs 29/30, next
  fields 27/26, no platform timers. `DSDT`: CPU nodes and a SoC bus, no
  RP1 devices.
- `SystemTableMode` exists in two namespaces:
  `CD7CC258-...` = 1 and `677A7AC5-...` = 0 on this D0 build;
  `MemoryAttributeManagerData` = 0.
- The live DTB at `0x1F0000` differs from the boot-partition DTB; see
  `firmware-view.md`.

The raw shell dumps and reconstructed binaries are kept in local refs;
they contain the board serial, MAC address and other host identifiers
and are not published.

## Not validated here

These remain bench checks; none can be settled by a safe register read on
this system:

- Physical USB/HDMI port mapping, Type-C orientation, VBUS switch polarity
  and over-current thresholds.
- SDIO function-interrupt enable sequence and the two `mmc1` command
  timeouts; the host `CAPABILITIES` registers now show the supported modes.
- HVS underrun/FIFO thresholds, simultaneous HDMI/writeback bandwidth.
- Runtime pinmux/pad state and per-instance bus dividers; DWC2 FIFO and
  SDHCI capability registers are now captured.
- BCM54213PE RGMII delay/strap values and PHY interrupt routing.
- PMIC register map and whether firmware arms the watchdog at boot.
- Non-Linux kernel image load address/header, UEFI payload and secure-boot
  verification.
- Exact V3D PA-width encoding; `MMU_DEBUG_INFO` reads `0x20804664`, but the
  field encoding is not documented here.

## Safety notes

- The original freeze was a whole-window AVS `regmap` dump. That path was
  not used. The AVS temperature can be read through thermal/hwmon instead.
- Tier 2 was run one file at a time with a local timeout, and the host was
  checked after each read. All reads returned and the host stayed up.
- HVS/MOP/pixel-valve and DWC2/xHCI register dumps remain excluded until
  they can be validated on an isolated boot with a hardware watchdog.
- No host address, serial number, MAC address or image-specific boot detail
  is recorded here.

## Test plan

- Arm the bcm2835 watchdog (1–15 s range) and use a serial console before
  any unguarded dump.
- Use a spare SD/USB minimal boot for HVS/MOP/pixel-valve and RP1 child
  registers, reading one documented register at a time.
- Run the bench items above with a cable, card, USB power meter, scope or
  switch counters rather than register reads.
- A `validation-2` record should list the exact image and kernel used, the
  watchdog timeout, and the last file read before each probe.

## Open questions

- The Linux UEFI boot remains unproven after the live-DTB and pinctrl
  findings; a capture-only initramfs that powers off after the hook is the
  next test.
- The bench items under "Not validated here" still need external
  instrumentation.
- Whether the unreferenced `SPCR` table is used by any firmware path, or is a
  leftover, is unknown.
