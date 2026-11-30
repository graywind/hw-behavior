# Firmware and live device-tree view on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 + RP1)

Sources consulted:
- Observation: live `/proc/device-tree`, `/proc/iomem`,
  `/proc/interrupts`, `lspci`, driver debugfs and `vcgencmd`, 2026-11-29.
- Linux `bcm2712-rpi-5-b.dtb` and driver state, GPL-2.0: node and range
  facts only.
- Raspberry Pi firmware and EEPROM bootloader configuration as reported by
  `vcgencmd`.
- Raw capture is kept in local refs, not this repository. Host identifiers
  (serial, MAC, DUID, machine-id) and the image-specific root command line
  are omitted here.

Related: [`boot-chain.md`](boot-chain.md),
[`platform-overview.md`](platform-overview.md),
[`bcm2712-clocks-power.md`](bcm2712-clocks-power.md),
[`rp1-pcie.md`](rp1-pcie.md),
[`bcm2712-display-hdmi.md`](bcm2712-display-hdmi.md).

## Firmware identity

| Item | Observed |
|---|---|
| VideoCore firmware | `086b83e3` (release, 2026-05-26), capabilities `0x7f` |
| EEPROM bootloader | `086b83e3332dfc8927c56762771d082f3077a1ae` |
| Bootloader config | `BOOT_UART=1`, `BOOT_ORDER=0xf461`, `NET_INSTALL_AT_POWER_ON=1` |
| `chosen/bootloader` | `rsts=0x1000`, `boot-mode=6`, `partition=1`, `tryboot=0` |
| RTC | `rpi-rtc` present, date and time valid |

The `rsts=0x1000` value agrees with the PM block's `PM_RSTS` bit 12.

## Firmware configuration

Selected `vcgencmd get_config` values that an OS must not contradict:

| Key | Value | Meaning |
|---|---|---|
| `total_mem` | 16384 | 16 GiB board |
| `arm_64bit` | 1 | 64-bit firmware handover |
| `arm_boost` | 1 | firmware allows the boost clock |
| `arm_freq` / `arm_freq_min` | 2400 / 1500 MHz | ARM DVFS range |
| `core_freq` / `core_freq_min` | 910 / 500 MHz | core clock range |
| `v3d_freq` / `v3d_freq_min` | 1150 / 500 MHz | V3D DVFS range |
| `hevc_freq`, `isp_freq` | 910 MHz | media clock limit |
| `enable_gic` | 1 | GIC enabled by firmware |
| `pciex4_reset` | 1 | PCIe x4 reset policy |
| `disable_l2cache` | 1 | firmware cache policy setting |
| `framebuffer_depth` | 16 | early framebuffer depth |
| `max_framebuffers` | 2 | two firmware framebuffers |
| `disable_fw_kms_setup` | 1 | firmware does not add a `video=` mode |

`vcgencmd get_mem` reported `arm=1019M`, `gpu=5M`. That is the firmware's
legacy split reporting, not the Linux-visible memory: the device tree
exposes the full 16 GiB.

The captured `config.txt` enables `vc4-kms-v3d`, I2C, SPI, audio, camera and
display auto-detect, DWC2 host mode, and two panel overlays.

## `chosen` handover

| Property | Observed |
|---|---|
| `stdout-path` | `serial10:115200n8` |
| `memreserve` | `0x3fb00000`, size `0x500000` (5 MiB) |
| `framebuffer@3fb00000` | `simple-framebuffer`, 640x480, stride `0x500` (1280 bytes), `r5g6b5`, size `0x96000` |
| firmware log | `0x3ff23000`, size `0x80000` |
| `linux,initrd-start` / `end` | present; image-specific |
| `kaslr-seed` | zero |
| `rpi-sdram-size-gbit` | `0x80` (128 Gbit = 16 GiB) |
| `rpi-boardrev-ext` | `0` |
| `rpi-min-boot-ver` | `0` |
| `power` | `max_current=3000` mA, `usb_max_current_enable=0`, no USB-PD PDOs, no over-current |

The captured boot arguments are image-specific and omitted. They did carry
`vc_mem.mem_base=0x3fc00000` and `vc_mem.mem_size=0x40000000`, but the live
device tree does **not** reserve that 1 GiB in `reserved-memory`, and
`/proc/iomem` shows the range beyond `0x40000000` as System RAM apart from
the small firmware holes. Treat those arguments as stale or
module-specific, not as a firmware reservation. The actual firmware
reservation is the 5 MiB `memreserve` above.

The 3000 mA `max_current` is below the Pi 5's 5 A USB-C profile and matches
the undervoltage observed under build load. A full Haiku/RenkuOS image
should be validated on a 5 V/5 A supply.

## Memory map

The device tree exposes three memory ranges:

| Range | Size |
|---|---|
| `0x00000000`–`0x3fb00000` | 1019 MiB |
| `0x40000000`–`0x100000000` | 3 GiB |
| `0x100000000`–`0x400000000` | 12 GiB |

Reserved or firmware-owned regions observed:

- `atf@0`: `0x0`–`0x80000`.
- `nvram@0` (bootloader config): `0x3fd23600`, size `0x3e`, `no-map`.
- `linux,cma`: 64 MiB in the low 1 GiB, reusable.
- `memreserve`: `0x3fb00000`–`0x40000000`, covering the early framebuffer
  and firmware log.
- PCIe windows and RP1 BARs, as listed below.

`/proc/iomem` splits System RAM at the 2 GiB boundaries with small reserved
holes for firmware, page tables and PCIe; those are boot-image details, not
fixed hardware.

## CPU, GIC, timer and PSCI

- Four CPUs with `enable-method = "psci"`.
- PSCI: `method = "smc"`, compatible `arm,psci-1.0`, `arm,psci-0.2`.
- GIC-400 at `0x7fff9000`:
  - distributor `0x7fff9000`, size `0x1000`;
  - CPU interface `0x7fffa000`, size `0x2000`;
  - virtual interface `0x7fffc000`, size `0x2000`;
  - virtual CPU interface `0x7fffe000`, size `0x2000`;
  - maintenance interrupt PPI 9.
- ARMv8 timer PPIs 13, 14, 11, 10 and 12, all with flags `0xf08`
  (secure/non-secure physical, virtual and hypervisor).
- BCM system timer at `0x7c003000` (`brcm,bcm2835-system-timer`).

`/proc/interrupts` shows the arch timer on GIC 26 and the expected SPIs:
mailbox 65, UART10 152, DWC2 105, `mmc0`/`mmc1` 305/306, PCIe PME 251/261,
and the RP1 MSI-fed lines.

## PCIe contract

| Root | Register window | Domain | Lanes | INTx (GIC) | MSI (GIC) |
|---|---|---|---|---|---|
| PCIe0 | `0x1000110000`, size `0x9310` | 0001 | 1 | 219–222 | 223, 224 |
| PCIe1 | `0x1000120000`, size `0x9310` | 0002 | 4 | 229–232 | 233, 234 |

Memory windows:

- PCIe0: prefetchable `0x1b80000000`, size `0x80000000`; non-prefetchable
  `0x1800000000`, size `0x380000000`.
- PCIe1: prefetchable `0x1f00000000`, size `0xfffffffc`; non-prefetchable
  `0x1c00000000`, size `0x300000000`. RP1 sits at `0x1f00000000`.

Both nodes are `brcm,bcm2712-pcie`, `max-link-speed = <2>` (5 GT/s), and
declare `msi-controller`/`msi-parent`. Linux binds NVMe with five MSI-X
queues and RP1 with its 61-vector MSI-X table. A Haiku PCIe host bridge
must program these ranges and MSI mappings from the DT contract.

## Framebuffer and display

The firmware hands over a `simple-framebuffer` at `0x3fb00000`:

- 640x480, `r5g6b5`, stride 1280 bytes, size `0x96000`.
- `framebuffer_depth=16`, `max_framebuffers=2`,
  `disable_fw_kms_setup=1`.

This is the early console/UI path for a Haiku port; it must not free or
reuse the 5 MiB `memreserve`. Taking over display means HVS/pixel-valve/
HDMI as described in `bcm2712-display-hdmi.md`.

## RTC, audio, thermal and clocks at capture

- RTC: `rpi-rtc`, valid date/time.
- ALSA cards: `vc4-hdmi0`, `vc4-hdmi1`, and one USB audio device. No
  analog card was observed despite `dtparam=audio=on`.
- Thermal: `cpu-thermal` at 62.8 °C; `cooling_fan` with levels
  `0 75 125 175 250`.
- Clocks: ARM 1.70 GHz, core 545 MHz, V3D 572 MHz, display 648 MHz,
  HEVC/ISP 500 MHz, pixel 31.5 MHz, M2MC 0.
- Power domains: `hdmi`, `usb`, `v3d`, `isp` and the media domains were
  off or runtime-suspended at capture.
- Regulators: `5v0`, `3v3`, `vdd-3v3`, `vdd-sd-io` (3.3 V),
  `wl-on-regulator` (3.3 V enabled), `vcc-sd` (3.3 V).

## What this means for a Haiku/RenkuOS port

- Use the live DT for memory ranges, PSCI, GIC, timer, PCIe windows and the
  early framebuffer; do not hard-code a Linux memory split.
- The early framebuffer is 640x480 16 bpp, enough for a console before a
  native display driver exists.
- PSCI SMC is the SMP bring-up path; there is no spin-table.
- PCIe0 can host NVMe; PCIe1 hosts RP1 and its children.
- RTC and HDMI/USB audio are available for a full desktop.
- Reserve only the 5 MiB `memreserve` and the firmware log/NVRAM; do not
  reserve a 1 GiB `vc_mem` region on the strength of the stale boot
  arguments.
- Validate on a 5 A supply; the captured 3 A negotiation is marginal.

## UEFI path

RenkuOS has UEFI support, so the direct-firmware `Image` contract is not
the primary path. The Pi 5 UEFI firmware is a community TF-A + EDK2 port,
not an official Raspberry Pi product:

- `worproject/rpi5-uefi` — original port, early C1 boards only, archived.
- `NumberOneGit/rpi5-uefi` — active fork with D0 and CM5 support.
- `eotics-com/rpi5-uefi` — further ACPI/RP1 work, including RP1 Ethernet
  and USB pre-initialisation.

Capture **both** ACPI and Device Tree modes. ACPI is the firmware default,
but its RP1 coverage is limited (Ethernet, GPIO, PWM and EEPROM/NVRAM have
been reported missing); Device Tree mode is better for full hardware. The
RenkuOS loader's serial log should show which it consumes.

UEFI capture targets:

- EFI system table, configuration-table GUIDs, memory map, loaded image,
  runtime services and boot variables.
- GOP mode information: framebuffer base, size, stride and pixel format.
- ACPI: RSDP/XSDT, FADT, MADT, GTDT, MCFG, SPCR, IORT, PPTT and DSDT/SSDT;
  SMBIOS.
- The EFI Device Tree table, if installed; compare it with the live DT.
- Firmware settings: ACPI/DT selection, ECAM compatibility mode, EFI Memory
  Attribute Protocol, secure boot, `os_check=0` and matching DTBs.
- PSCI/EL state of secondary cores, and the actual GIC version from MADT.
  The Linux DT reports GICv2; some bring-up notes claim GICv3, so resolve
  this from the captured table rather than assuming.

Capture method: boot the UEFI shell from a spare SD ESP and dump the
firmware state directly; this is the validated path. The boot partition
must be marked EFI System (a GPT ESP, or MBR type `0xef`): the Pi firmware
reads a plain `0x0c` FAT as `fs0`, but EDK2's boot manager does not
auto-boot from it. The shell is UEFI 2.70 / EDK II and does not include
`acpiview`, so ACPI is captured with `dmem -b` from the `ACPI_Recl`
region and parsed offline. `memmap`, `dmpstore -all`, `smbiosview`,
`devtree`, `dh`, `drivers`, `devices` and `map` cover the EFI side.

The Linux path boots with `dtb=` `[GPL]` but is not yet a capture platform
on this firmware. The first attempt hit EDK2's Synchronous Exception;
writing `MemoryAttributeManagerData=0` disables the EFI Memory Attribute
Protocol and gets the kernel to initcalls. It then hits an asynchronous
SError while applying pin-control state during an early driver probe.
Skipping the pin-control initcalls avoids the panic `[GPL]` but leaves the
SD/PCIe/NVMe and USB unavailable, so the initramfs cannot write or return
to the root. The shell capture is used until the pinctrl/live-DTB issue is
resolved.

Firmware mode is selected by two variable namespaces: the older
`CD7CC258-31DB-22E6-9F22-63B0B8EED6B5:SystemTableMode` and the newer
`677A7AC5-7D92-4288-8BF0-97048102D11C:SystemTableMode`. Values are `0`
ACPI, `1` ACPI+DT, `2` DT. On the captured D0 firmware the new variable
was `0` and the old one `1`; the build determines which it reads.
`CONFIG_ACPI` is unset in this kernel `[GPL]`, so pure ACPI mode cannot
boot it.
`MemoryAttributeManagerData` is under
`EFAB3427-4793-4E9E-AA29-880C9A775B5F`.

Captured UEFI data (2026-11-29):

- Firmware: `v0.1-12-gdb4fb2a`, EDK II, UEFI 2.70, SMBIOS 3.3, 2 MiB.
  Board: Raspberry Pi 5 Model B Rev 1.1 (`E04171`).
- EFI memory map: 16,370 MiB usable. `ACPI_Recl` at `0x38470000`
  (16 pages); reserved DTB window at `0x1F0000`-`0x20FFFF`; MMIO at
  `0x107c013000`. ACPI tables are live even with ACPI mode selected.
- XSDT tables: `FACP`, `BGRT`, `DBG2`, `GTDT`, `APIC`, `MCFG`, `PPTT`;
  `DSDT` is referenced from `FACP`. `SPCR` is present in the region but
  not in the XSDT. No `IORT` and no `SSDT`.
- `APIC`/MADT resolves the GIC question: **GICv2** (GIC-400), GICD
  `0x107fff9000`, GICC `0x107fffa000`, GICV `0x107fffe000`, GICH
  `0x107fffc000`, VGIC maintenance 25, perf GSIVs 48-51, four CPUs.
- `MCFG`: ECAM at `0x1000108000` (segment 0), `0x1000118000` (segment 1)
  and `0x1000128000` (segment 2), bus 0 only.
- `PPTT`: four processor nodes (ACPI IDs 0-3).
- `GTDT`: EL1 timer GSIVs 29/30; the next fields read 27/26 with flags
  2, and there are no platform timer entries. `DBG2` names the debug
  UART; `SPCR` is present but not in the XSDT. The debug UART is UART10
  at `0x107d1000`.
- `DSDT` is minimal: CPU devices (`ACPI0007`) and a SoC bus; no RP1
  device nodes. This matches the reported ACPI gaps for RP1 Ethernet,
  GPIO, PWM and NVRAM.
- The **live firmware DTB** at `0x1F0000` is not the boot-partition DTB:
  it reports `Raspberry Pi 5 Model B Rev 1.1`, a 6 MiB `memreserve` at
  `0x3fa00000`, root `#size-cells = 1`, a `system` node and `chosen`
  firmware boot arguments (640x480, 32 bpp framebuffer;
  `nvme.max_host_mem_size_mb=0`) plus a warning that the firmware could
  not open a `cmdline.txt`. The boot-partition DTB is the raw build
  (`Raspberry Pi 5`, `#size-cells = 2`, no memreserve). A UEFI kernel
  should be given the live DTB, not the boot-partition copy.
- Variables: the two `SystemTableMode` namespaces above,
  `MemoryAttributeManagerData = 0`, `AcpiPcieEcamCompatMode = 3` and
  `AcpiPcie32BitBarSpaceSizeMB = 0`.

UEFI does not answer the PMIC register map, RP1 internals missing from ACPI
(use DT mode or the RP1 datasheet), board straps, or VideoCore blob
internals. The firmware mailbox remains needed for V3D, clocks and power.

## BSD precedent

Community reports from the BSD Pi 5 ports point the same way: UEFI is the
boot path, but the hardware description is device tree, and firmware
remains responsible for DRAM, clocks, power, the PMIC, RP1 start and the
framebuffer.

- **FreeBSD/arm64** uses UEFI plus FDT. On Pi 5 the community `rpi5-uefi`
  port boots in ACPI mode with gaps (RP1 Ethernet, PWM/fan); Device Tree
  mode uses the firmware-supplied DTB, and native BCM2712 DTB support is
  landing. A Pi 5 quirk: firmware must place the DTB, so
  `device_tree_address` is left empty; a fixed address broke boot after the
  BL31 banner.
- **NetBSD/evbarm** is FDT-first, but its Pi 5 UEFI boot attaches through
  ACPI (`armfdt0` → `acpifdt0` → `acpi0`); RP1 Ethernet and SD remain
  gaps.
- **OpenBSD/arm64** requires UEFI and ships U-Boot plus DTBs in the
  miniroot; it supports both DT and ACPI enumeration. Pi 5 notes include
  the dedicated 3-pin debug UART, a `/chosen` `#address-cells` firmware
  quirk, and gaps for PCIe-HAT boot, D0 Wi-Fi and the fan.

These are community reports, not datasheets. Use them to choose the
capture path and to find BSD driver sources, not as hardware facts in
their own right.

For RenkuOS the compatibility path is **UEFI + Device Tree**: consume the
firmware DTB, keep ACPI as a secondary path, and rely on firmware for
boot, DRAM, clocks, power, PMIC, RP1 start and GOP. The BSD ports show
that this is the accepted cost, not a shortcut.

## Linux-tree coverage

The matching `raspberrypi/linux` tree answers much of the remaining interface
list as GPL-2.0 facts (mark them `[GPL]`; do not copy code or comments):

| Interface | Tree evidence |
|---|---|
| Mailbox property protocol | `include/soc/bcm2835/raspberrypi-firmware.h`; `drivers/firmware/raspberrypi.c` |
| ARM64 `Image` handover | `Documentation/arch/arm64/booting.rst` |
| PCIe host bridge | `drivers/pci/controller/pcie-brcmstb.c` |
| Firmware clocks and power domains | `drivers/clk/bcm/clk-raspberrypi.c`; `drivers/clk/clk-rp1.c`; `drivers/pmdomain/bcm/raspberrypi-power.c` |
| Framebuffer allocate/release | `RPI_FIRMWARE_FRAMEBUFFER_ALLOCATE` / `_RELEASE` in the firmware header |
| RTC | `drivers/rtc/rtc-rpi.c` (private tags `0x00030087`/`0x00038087`) |
| Touch | `drivers/input/touchscreen/goodix.c` |
| Ethernet GEM and BCM54213PE | `drivers/net/ethernet/cadence/macb_main.c`; `drivers/net/phy/broadcom.c` |
| Wi-Fi/Bluetooth | `drivers/net/wireless/broadcom/brcm80211/brcmfmac/` |
| Pinmux/pads | `drivers/pinctrl/pinctrl-brcmstb-bcm2712.c`; `drivers/pinctrl/pinctrl-rp1.c` |
| HDMI audio | `drivers/gpu/drm/vc4/vc4_hdmi.c`; `sound/soc/` |

Not answered by the tree:

- **PMIC register map**: no Linux PMIC driver; the DT only exposes
  `PMIC_INT`/`PMIC_SCL`/`PMIC_SDA`, and firmware monitors the PMIC.
- **RP1 I2S audio**: no RP1 I2S driver in 6.18.38.
- **UEFI/ACPI path**: EDK2/U-Boot live outside the Linux tree.
- **Firmware blob internals**: proprietary and not used; only their
  interfaces are documented in the tree and confirmed by hardware capture.
- **Non-Linux raw entry contract**: the booting document defines the Linux
  `Image` convention, not arbitrary `kernel8.img` entry.
- **Board straps and wiring**: DT/overlays give hints, not electrical values.

## Test plan

- Boot the UEFI shell and capture `memmap`, `dmpstore -all`, `smbiosview`,
  `devtree` and the `dmem` dump of the `ACPI_Recl` region and the DTB window.
- Reconstruct the XSDT from the RSDP; expect `FACP`, `BGRT`, `DBG2`, `GTDT`,
  `APIC`, `MCFG` and `PPTT`, with `DSDT` via `FACP`. A missing `ACPI_Recl`
  region or a different signature set means the firmware mode or address has
  changed.
- Decode the live DTB at `0x1F0000`; the root should report the board
  revision, the 6 MiB memreserve, root `#size-cells = 1` and the `system` node.
- A GIC decode other than GICv2, or an `MCFG` ECAM window that differs from
  the three expected segments, is a failure of the capture rather than of the
  hardware.

## Open questions

- Mailbox property protocol for clock set/get, power domains, framebuffer,
  RTC, temperature and reboot.
- Direct-firmware kernel image header/load address, or the UEFI/U-Boot
  path with its memory map, ACPI/FDT and GOP handoff.
- PMIC register map, suspend/resume and fan curves.
- Board pinmux/pad state, Goodix touch, Ethernet PHY straps and Wi-Fi
  firmware load.
- PCIe host-bridge programming details beyond the DT ranges.
