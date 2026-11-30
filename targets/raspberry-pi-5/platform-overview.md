# Platform and bus overview on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 application SoC, RP1 south bridge)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux, kernel
  `6.18.38-v8-16k+` (AArch64, 16 KiB pages), 2026-11-29 15:45 UTC. Read-only
  capture of `uname`, `/proc/cpuinfo`, the live device tree (`dtc -I fs`),
  `/proc/iomem`, `/proc/interrupts`, `lspci`, `dmesg`, sysfs and debugfs.
  Every window, interrupt and identifier below comes from that run.
- Raspberry Pi bootloader and VideoCore firmware `086b83e3` (release,
  2026-05-26), as reported by `vcgencmd`.
- Linux device tree `bcm2712-rpi-5-b.dtb` from `/boot/firmware`
  (2026-07-26), GPL-2.0. Factual node values only.
- RP1 Peripherals datasheet RP-008370-DS-1 §2, §3, §5 and §7
  (CC BY-ND 4.0): RP1 address map, clocks, GPIO, USB and Ethernet.
- `aphor/FreeBSD15-RPi5-modules` (BSD-2/BSD-3 per file): RP1 PCIe,
  Ethernet, GPIO and CYW43455 register and hardware facts.
- Linux mainline BCM2712 device tree and drivers (GPL-2.0): BCM2712
  memory map, clocks, power and display facts. Marked [GPL] where used.
- No public BCM2712 ARM peripherals datasheet or V3D 7.1 register guide
  exists. Source hierarchy and licences: [`sources.md`](sources.md).

Related: `boot-chain.md`, `rp1-pcie.md`, `rp1-ethernet.md`,
`rp1-usb-xhci.md`, `rp1-gpio-pinctrl.md`, `rp1-i2c-spi-uart.md`,
`bcm2712-v3d-gpu.md`, `bcm2712-display-hdmi.md`, `bcm2712-sd-sdio.md`,
`wifi-cyw43455.md`, `bcm2712-usb-dwc2.md`, `bcm2712-clocks-power.md`.

## Hardware overview

The Raspberry Pi 5 separates the application SoC from the I/O. The BCM2712
contains the four Cortex-A76 cores, the V3D GPU, the display pipeline (HVS,
pixel valves, HDMI), the HEVC decoder, the ISP, the SDHCI controllers, a
DWC2 USB controller and the PCIe root complexes. A separate RP1 die is the
south bridge: it owns Ethernet, two DWC3 USB controllers (presenting xHCI
host interfaces), GPIO and pinctrl, I2C, SPI, UART, PWM, ADC and the PIO
block, and it reaches the SoC as a single PCIe endpoint. This board revision
also carries the CYW43455 Wi-Fi/Bluetooth module on SDIO and a BCM54213PE
Ethernet PHY on RGMII.

The capture unit was installed in a PocketTerm35 kit. Its 640×480 HDMI panel
(YDK 4230, `WS-35-640`), Goodix GT911 touch controller on RP1 I2C1, and USB
HID keyboard (`0624:b020` on the RP1 USB path) are kit peripherals, not part
of the bare board. They explain the display, touch and keyboard observed in
the captures; do not treat them as required hardware.

| Property | Observed value |
|---|---|
| Board | Raspberry Pi 5 Model B Rev. 1.1 (`raspberrypi,5-model-b`, `brcm,bcm2712`) |
| Application SoC | Broadcom BCM2712 |
| South bridge | Raspberry Pi Ltd RP1, PCIe ID `1de4:0001`, chip ID `0x20001927` |
| CPU | 4 × Arm Cortex-A76, part `0xd0b`, variant `0x4`, revision `1` |
| CPU clock | 1.5–2.4 GHz available; 1.8 GHz at capture |
| RAM | 16 GB board, 15 GiB usable at capture |
| GPU | V3D revision 7.1.10.16, 3 slices, 3 TMUs, 12 QPUs, MMU and MSO present, no TFU or L3C |
| Display | HVS, two pixel valves, two HDMI outputs; one HDMI connector connected at capture |
| Storage | SDHCI SD slot (`mmc0`); an NVMe SSD was fitted on PCIe domain 0001 |
| Wired network | RP1 GEM (`macb`) to BCM54213PE PHY, RGMII-ID |
| Wireless | CYW43455 on SDIO (`mmc1`), Wi-Fi and Bluetooth |
| Firmware | Bootloader and VideoCore `086b83e3`; RP1 firmware `23fca1cd…` |

The host kernel uses 16 KiB pages. That is a property of this installed
kernel, not a hardware requirement; do not infer a page size from it.

## Address map

### BCM2712 blocks

| Block | CPU window | Notes |
|---|---|---|
| PCIe0 host bridge | `0x1000110000` | 1 lane, domain 0001, NVMe SSD at capture |
| PCIe1 host bridge | `0x1000120000` | 4 lanes, domain 0002, RP1 |
| MSI proxies | `0x1000130000`, `0x1000131000` | One per PCIe domain |
| IOMMU 0 | `0x1000005100` | HEVC and ISP |
| IOMMU 1 | `0x1000005200` | HVS and vc4 display; V3D is not an IOMMU client |
| IOMMU 2 | `0x1000005280` | DSI |
| IOMMU cache | `0x1000005b00` | |
| DMA0 / DMA1 | `0x1000010000`, `0x1000010600` | Channels 0–5 and 6–11 |
| V3D hub | `0x1002000000` | 16 KiB |
| V3D core0 | `0x1002008000` | 24 KiB |
| V3D SM / MMU | `0x1002030800` | 0x700 |
| HEVC decoder | `0x1000800000` | Also interrupt block at `0x1000840000` |
| ISP backend | `0x1000880000` | `raspberrypi,pispbe` |
| DWC2 USB | `0x1000480000` | 64 KiB, `brcm,bcm2835-usb` |
| SDHCI SD slot | `0x1000fff000` | host window 0x260, cfg 0x200 |
| SDHCI SDIO | `0x1001100000` | host window 0x260, cfg 0x200 |
| HVS | `0x107c580000` | 0x1a000 |
| Pixel valve 0 / 1 | `0x107c410000`, `0x107c411000` | 0x100 each |
| MOP / MOPLET | `0x107c500000`, `0x107c501000` | |
| HDMI0 | `0x107c701400` | HDMI, PHY, packet and RM windows, plus CSC at `0x107c700100` |
| HDMI1 | `0x107c706400` | Same layout, CSC at `0x107c700180` |
| HDMI clock/CSC | `0x107c700000` | |
| VideoCore mailbox | `0x107c013880` | 0x40 |
| UART10 | `0x107d001000` | PL011, console |
| SPI10 | `0x107d004000` | 0x200 |
| SoC I2C controllers | `0x107d508200`, `0x107d508280` | `brcm,brcmstb-i2c`, 0x58 each; both carry HDMI DDC |
| SoC GPIO controllers | `0x107d508500`, `0x107d517c00` | 0x40 each, 32 lines each |
| Pinctrl | `0x107d504100`, `0x107d510700` | 0x20 each |
| Watchdog / PM | `0x107d200000` | 0x308 |
| RNG | `0x107d208000` | 0x28 |
| Thermal / AVS monitor | `0x107d542000` | `brcm,bcm2711-avs-monitor` |
| Bluetooth UART | `0x107d50c000` | `brcm,bcm7271-uart`, 0x20 |
| L2 interrupt controllers | `0x7d510600`, `0x7c502000`, `0x7d508380`, `0x7d508400`, `0x7d503000` | Parents GIC 27–31 |

The BCM2712 rows above come from the Linux device tree and drivers and are
`[GPL]` facts. The RP1 rows below come from the RP1 datasheet and the BSD
register headers, with the captured addresses used as confirmation.

### RP1 blocks

RP1 is a PCIe endpoint with three BARs:

| BAR | CPU window | Size | Use |
|---|---|---|---|
| BAR0 | `0x1f00410000` | 16 KiB | MSI-X vector table and PBA |
| BAR1 | `0x1f00000000` | 4 MiB | Peripheral register window |
| BAR2 | `0x1f00400000` | 64 KiB | RP1 SRAM / firmware shared memory |

A child node's DT local address maps to BAR1 with a constant offset:

```
CPU address = RP1 local address + 0x1ac0000000
```

This is inferred from the DT `reg` values and `/proc/iomem`, and holds for
every bound child seen at capture (`0x40100000` → `0x1f00100000`, and so on).

| Block | CPU window | Notes |
|---|---|---|
| RP1 mailbox | `0x1f00008000` | 0x4000 |
| RP1 clocks | `0x1f00018000` | |
| USB0 xHCI | `0x1f00200000` | Two windows, `0x8000` and `0x13f00` |
| USB1 xHCI | `0x1f00300000` | Two windows, `0x8000` and `0x13f00` |
| SPI0 | `0x1f00050000` | 0x130 |
| I2C1 | `0x1f00074000` | |
| PWM1 | `0x1f0009c000` | 0x100 |
| ADC | `0x1f000c8000` | 16 KiB |
| GPIO | `0x1f000d0000` | Three 64 KiB windows: `0x1f000d0000`, `0x1f000e0000`, `0x1f000f0000` |
| Ethernet | `0x1f00100000` | 16 KiB |
| PIO | `0x1f00178000` | 0x20 |
| DMA | `0x1f00188000` | 0x1000, 8 channels |
| SRAM | `0x1f00400000` | 64 KiB |

The device tree also describes I2C, SPI, UART, PWM, DSI, CSI, I2S and PIO
nodes that had no driver bound at capture. Their windows follow the same
mapping and are listed here only when a subsystem document needs them.

## PCIe topology

Two independent root complexes, each with its own MSI proxy:

| Domain | Root port | Endpoint | Link | Window |
|---|---|---|---|---|
| 0001 | `0001:00:00.0` `14e4:2712` | NVMe `126f:2263` at `0001:01:00.0` | 5 GT/s ×1 | `0x1b80000000` |
| 0002 | `0002:00:00.0` `14e4:2712` | RP1 `1de4:0001` at `0002:01:00.0` | 5 GT/s ×4 | `0x1f00000000` |

Both roots are `brcm,bcm2712-pcie` with `max-link-speed = <2>` (5 GT/s).
Domain 0001 has one lane and domain 0002 has four. Domain 0002 sets
`aspm-no-l0s`; domain 0001 reports `clkreq-mode = "safe"`.

The NVMe device advertises 8 GT/s ×4 capability but trains at 5 GT/s ×1,
which is the link the board offers. This is a link observation, not a
device fault.

RP1 reports PCI class `0x020000` (Ethernet controller) even though it is a
multifunction south bridge; its children appear under the DT node, not as
separate PCI functions. It exposes a 61-vector MSI-X table in BAR0 (table at
offset 0, PBA at `0x2000`). Linux routes those vectors to GIC IRQs 46–106.

## USB topology

USB is split between the SoC and RP1:

| Controller | Window | Bus | Speed | Notes |
|---|---|---|---|---|
| DWC2 | `0x1000480000` | 1 | 480 Mb/s | Host mode; `dtoverlay=dwc2,dr_mode=host` |
| RP1 DWC3 0 (xHCI) | `0x1f00200000` | 2, 3 | 480 Mb/s, 5 Gb/s | USB2 and USB3 root hubs |
| RP1 DWC3 1 (xHCI) | `0x1f00300000` | 4, 5 | 480 Mb/s, 5 Gb/s | USB2 and USB3 root hubs |

At capture, bus 1 carried a `1209:0001` device and bus 2 carried a
`0624:b020` device (the PocketTerm35 keyboard); both USB3 buses were empty.
Which physical Type-A ports belong to which controller is not established
yet (see open questions).

## Storage and SDIO

`mmc0` is the SDHCI controller at `0x1000fff000`, wired to the microSD slot;
no card was inserted at capture. `mmc1` is the SDHCI controller at
`0x1001100000`, marked non-removable, and carries the CYW43455 on SDIO:

| Property | Value |
|---|---|
| SDIO vendor | `0x02d0` (Broadcom) |
| SDIO device | `0x4345` |
| Functions | 3 |
| Bus | 4-bit, UHS-I DDR50 |
| Wi-Fi firmware | `brcm/brcmfmac43455-sdio`, BCM4345/6, version 7.45.265 |
| Bluetooth | BCM4345C0 on the `brcm,bcm7271-uart` at `0x107d50c000` |

The wired PHY is a Broadcom BCM54213PE at MDIO address 1, connected by
RGMII-ID. The RP1 Ethernet node names the PHY reset GPIO in the device tree;
the board wiring must be confirmed before a driver relies on it.

## Display and GPU

Display is the `vc4-drm` stack: HVS at `0x107c580000`, pixel valves 0 and 1,
HDMI0 at `0x107c701400` and HDMI1 at `0x107c706400`, plus MOP and MOPLET
writeback blocks. DRM exposes `HDMI-A-1` (connected at capture),
`HDMI-A-2` (disconnected) and two writeback connectors. The mapping from
HDMI0/HDMI1 to the two physical micro-HDMI ports is not established yet.

The GPU is a V3D 7.1.10.16, identified from `v3d_ident`:

| Property | Value |
|---|---|
| Revision | 7.1.10.16 |
| Core revision | 7.1 |
| Slices / TMUs / QPUs | 3 / 3 / 12 |
| MMU | yes |
| MSO | yes |
| TFU | no |
| L3 cache | no |
| Windows | hub `0x1002000000`, core0 `0x1002008000`, SM/MMU `0x1002030800` |
| IOMMU | `0x1000005200`, shared with HVS |

Two media blocks sit next to the GPU. The HEVC decoder at `0x1000800000`
registers `/dev/video19` and uses IOMMU `0x1000005100`; the ISP backend at
`0x1000880000` uses the same IOMMU. Both run at 500 MHz at capture.

## Interrupts

The SoC uses a GICv2. Selected GIC SPIs observed at capture:

| SPI | Consumer |
|---|---|
| 25 | vgic |
| 26 | arch timer |
| 48–51 | Arm PMU |
| 65 | VideoCore mailbox |
| 104 | ISP backend |
| 105 | DWC2 USB |
| 119–122 | DMA0 channels |
| 130 | HEVC decoder |
| 150 | SPI10 |
| 152 | PL011 UART10 |
| 251 | PCIe PME/AER, domain 0001 |
| 261 | PCIe PME/AER, domain 0002 |
| 281, 282 | V3D core0 and hub |
| 305, 306 | `mmc0`, `mmc1` |
| 308 | `ttyS0`, auxiliary UART |

The UEFI ACPI MADT confirms GICv2: GICD `0x107fff9000`, GICC
`0x107fffa000`, GICV `0x107fffe000`, GICH `0x107fffc000`, VGIC
maintenance 25 and perf GSIVs 48-51. The ACPI MCFG gives ECAM at
`0x1000108000`, `0x1000118000` and `0x1000128000` for segments 0/1/2,
bus 0 only. Details in `firmware-view.md`.

RP1 uses its own interrupt controller, fed by MSI-X. Observed RP1 line
assignments:

| RP1 line | Consumer |
|---|---|
| 6 | `end0` Ethernet |
| 8 | I2C1 |
| 19 | SPI0 |
| 31, 36 | xHCI USB2 and USB4 |
| 40 | RP1 DMA |
| 58 | RP1 mailbox |

The BCM2712 L2 controllers add another level: HVS interrupts arrive through
`0x7c502000` lines 2, 9 and 16; the HDMI DDC I2C buses through
`0x7d508380` lines 1 and 2; the power button through `0x7d508500` line 20;
the touch controller through the RP1 pinctrl line 4.

## Boot chain

The board boots from the EEPROM bootloader, then the VideoCore firmware,
then a kernel from `/boot/firmware`:

- EEPROM bootloader `086b83e3` (2026-05-26), `BOOT_UART=1`,
  `BOOT_ORDER=0xf461`, `NET_INSTALL_AT_POWER_ON=1`.
- `config.txt`: `arm_64bit=1`, `arm_boost=1`, `dtoverlay=vc4-kms-v3d`,
  `dtparam=i2c_arm=on`, `dtparam=spi=on`, `dtparam=audio=on`,
  camera and display auto-detect, and `dtoverlay=dwc2,dr_mode=host`.
- Kernel `kernel_2712.img`, device tree `bcm2712-rpi-5-b.dtb`, initramfs
  `initramfs_2712`, loaded by `auto_initramfs=1`.
- `chosen/stdout-path` is `serial10:115200n8`; the command line uses
  `console=ttyAMA10,115200` and `console=tty1`.
- The firmware reserves `0x3fb00000`–`0x40000000` (5 MiB) and a
  `vc_mem` region at `0x3fc00000` of `0x40000000`; `chosen` also carries a
  framebuffer at `0x3fb00000`.
- RP1 firmware version `23fca1cd776798b50bd3e640ecb242215778e7f8`.

The command line also carries an `smsc95xx.macaddr=` setting even though the
on-board Ethernet is RP1 GEM (`macb`), not `smsc95xx`. Treat that as a
leftover setting in the captured boot configuration, not as a property of
the hardware.

## Clocks, power and thermal

Clocks are managed through the VideoCore firmware mailbox. Observed rates:

| Clock | Rate |
|---|---|
| `fw-clk-arm` | 1.8 GHz (1.5–2.4 GHz available) |
| `fw-clk-disp` | 648 MHz |
| `fw-clk-v3d` | 500 MHz |
| `fw-clk-hevc` | 500 MHz |
| `fw-clk-isp` | 500 MHz |
| `fw-clk-core` | 500 MHz |
| `fw-clk-pixel-bvb` | 324 MHz |
| `fw-clk-m2mc` | 120 MHz |
| `xosc` | 50 MHz |
| HDMI0 audio | 108 MHz |
| `clk_pwm1` | 50 MHz |

The V3D clock showed an enable count of zero at capture (idle), with a
500 MHz rate. Regulators visible in sysfs were `3v3`, `5v0`, `vdd-3v3`,
`vdd-sd-io`, `wl-on-regulator` (enabled) and `vcc-sd`, `cam0`, `cam1`
(disabled).
`thermal_zone0` is `cpu-thermal`, 44.1 °C at capture. `hwmon` exposes
`cpu_thermal`, `nvme`, `rp1_adc`, `pwmfan` and `rpi_volt`. The watchdog is
`bcm2835-wdt` at `0x107d200000`.

## Register maps

This document fixes the block windows, bus topology and identifiers that
every subsystem document starts from. The RP1 subsystem documents now carry
the register maps from the RP1 datasheet; this overview does not repeat them.

## Quirks and unknowns

- `quirk (observed)` — RP1 enumerates as PCI class `0x020000` (Ethernet)
  but is a multifunction south bridge. Its peripheral children are described
  by the device tree under the PCI node, not as PCI functions.
- `quirk (observed)` — RP1's useful register window is BAR1 (4 MiB); BAR0 is
  only 16 KiB and holds the MSI-X table, and BAR2 is the 64 KiB SRAM.
- `quirk (observed)` — the NVMe slot trains at 5 GT/s ×1 although the
  installed SSD advertises 8 GT/s ×4. The board provides one lane.
- `quirk (observed)` — the kernel command line sets `smsc95xx.macaddr`
  although the Ethernet controller is `macb`.
- `quirk (observed)` — `rpi-sdram-size-gbit` and `rpi-boardrev-ext` in
  `chosen` are binary properties, not strings; reading them as text yields
  binary.
- `quirk (observed)` — V3D reports revision 7.1.10.16; the register map and
  job opcodes are in `bcm2712-v3d-gpu.md`.
- `bench` — which RP1 DWC3 controller and which DWC2 port serve which
  physical Type-A sockets.
- `bench` — which of HDMI0/HDMI1 is labelled HDMI0/HDMI1 on the board.
- `quirk (observed)` — the SD card-detect line `SD_CDET_N` is active low;
  `SD_PWR_ON` and `SD_IOVDD_SEL` are active high.
- `project decision` — whether RenkuOS uses 4 KiB or 16 KiB pages; the
  capture host used 16 KiB pages, which does not answer that.

## Test plan

To reproduce the capture and to check a bring-up against it:

- Run `uname -a`, `lspci -nn`, `/proc/iomem`, `/proc/interrupts` and
  `dmesg` on the reference host; dump the live FDT with
  `dtc -I fs -O dts /proc/device-tree`.
- `lspci -nn` must show `0001:01:00.0` (NVMe) and `0002:01:00.0`
  (`1de4:0001`, RP1).
- `/proc/iomem` must show the RP1 window at `0x1f00000000`–`0x1f003fffff`,
  the SRAM at `0x1f00400000`, and the MSI-X window at `0x1f00410000`.
- The V3D `v3d_ident` node must report revision 7.1.10.16 with three
  slices and twelve QPUs.
- `mmc1` must enumerate an SDIO `0x02d0:0x4345` device with three
  functions.
- The RP1 Ethernet PHY must be BCM54213PE at MDIO address 1 on RGMII-ID.

Known failure modes:

- No `0002:01:00.0` or no RP1 window: PCIe1 link did not train, RP1 is held
  in reset, or the RP1 firmware did not start.
- RP1 present but children missing: BAR1 mapping or the RP1 interrupt
  controller was not set up.
- No console: UART10 is not configured at 115200, or `chosen/stdout-path`
  points elsewhere.
- `v3d_ident` missing: the V3D power domain or IOMMU `0x1000005200` was not
  brought up.

The minimum regression check is a boot that logs the RP1 endpoint, the
NVMe endpoint (if an SSD is fitted), the V3D identity and the SDIO
enumeration.

## Open questions

- Are public BCM2712 and RP1 datasheets available, and do they cover the
  register blocks RenkuOS needs? This document is observation-only until
  that is settled.
- What firmware/mailbox property protocol does RenkuOS need for clocks,
  power domains, `vc_mem` and the framebuffer handover?
- Which USB controller serves each external port, and does the board wire
  the Type-A ports to RP1 only?
- What are the SD card-detect, power-enable and IO-voltage pin assignments
  and active levels?
- Which HDMI output is the primary connector, and how are HPD and DDC
  mapped?
- Does the Ethernet PHY reset need a delay before MDIO is valid? The DT
  sets a 5 ms reset duration; this was not measured.
