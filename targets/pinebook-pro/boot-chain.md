# Boot chain on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- RenkuOS Source: `build/jam/images/MMCImage`,
  `data/boot/u-boot/boot-arm64.scr.txt`, `src/system/boot/platform/u-boot/`,
  and the commits that added the arm64 U-Boot script and the image scan.
  These are RenkuOS's own files.
- U-Boot mainline: `configs/pinebook-pro-rk3399_defconfig` and
  `include/configs/rockchip-common.h` (GPL-2.0). Reference only; the boot
  target order, environment location and default FDT are functional facts.
- U-Boot's distro-boot behaviour and variable names (U-Boot documentation).
- Observation: Pinebook Pro Debian/U-Boot, 2026-11-26 (serial console at
  `serial2:1500000n8`; SD is `mmc1`, eMMC `mmc0`).

Related: `graphics-driver.md` (the framebuffer the boot loader leaves),
`cru-clocks.md` (the clocks the firmware sets).

## Overview

The Pinebook Pro's firmware is U-Boot. RenkuOS boots through it in four steps:

1. U-Boot's distro boot scans the boot device and runs `boot.scr` from the
   FAT EFI System Partition.
2. `boot.scr` finds `uEnv.txt`, imports it, loads the EFI loader and the FDT,
   and calls `bootefi`.
3. The EFI loader (`haiku_loader.efi`, installed as
   `EFI/BOOT/BOOTAA64.EFI`) mounts the Haiku partition, loads the kernel and
   hands it the FDT and the boot information.
4. The kernel starts with the framebuffer and the device tree the loader
   passed.

The U-Boot script is required on this board: U-Boot's scan runs `boot.scr`
before it will start an EFI image, so an image with only `BOOTAA64.EFI` is not
started at all.

## Image layout

The MMC/USB image is built by `BuildEfiSDImage1` (EFI platform) or
`BuildUBootSDImage1` (U-Boot platform). Both lay down the same partition map:

| Partition | Type | Start | Size | Content |
|---|---|---|---|---|
| EFI System Partition | `0xef` | sector 63 | 32 MiB | FAT, `EFI/BOOT/BOOTAA64.EFI`, `uEnv.txt`, `boot.scr`, empty `fdt/` |
| Haiku partition | `0xeb` | after the ESP | rest of the image | the Haiku BFS image |

The ESP FAT volume is labelled `Haiku Boot`. The Haiku partition is appended
after the FAT volume; the boot loader finds it by type, not by a hard-coded
offset.

## `uEnv.txt`

The image writes one of two variants:

EFI platform:

    os=haiku
    platform=efi
    loader=EFI/BOOT/BOOTAA64.EFI

U-Boot platform:

    os=haiku
    platform=u-boot
    loader=haiku_loader.ub

`boot.scr` reads `loader` and, if present, `dtb`. The `os` and `platform`
values are informational except that `platform=efi` selects `bootefi`.

## `boot.scr`

The arm64 script (`data/boot/u-boot/boot-arm64.scr.txt`, compiled with
`mkimage`) does:

1. Build a device string from U-Boot's `devtype`/`devnum` shell variables when
   distro boot supplies them (`"${devtype} ${devnum}:1"`).
2. If they are absent, try `fatload` of `uEnv.txt` from, in order:
   - `mmc 1:1` (the SD card on this board),
   - `usb 0:1`,
   - `mmc 0:1` (the eMMC).
   The first device that has `uEnv.txt` wins. If none does, the script exits.
3. Import `uEnv.txt` with `env import -t`.
4. Require `loader`; exit if it is missing.
5. `fatload` the loader to `kernel_addr_r`.
6. If `dtb` is set, `fatload` it to `fdt_addr_r`; otherwise use U-Boot's
   control FDT address (`fdtcontroladdr`).
7. If `platform` is `efi`, call `bootefi ${kernel_addr_r} ${fdt_addr_r}`.

The Pinebook Pro's SD card is U-Boot `mmc1` and its eMMC is `mmc0`; the
commit that added the script records that the board's U-Boot numbers them this
way. The fallback order means an SD image wins over eMMC, and USB wins over
eMMC but loses to SD.

## Observed on Debian

Debian 13, kernel 6.12.115, 2026-11-26, on the same board:

- The running Debian is on the eMMC (`mmcblk2`): 16 MiB Linux partition, a
  977 MiB EFI System Partition mounted at `/boot/efi`, a 977 MiB ext4
  `/boot`, and a 114.6 GiB LUKS/LVM root. It boots through UEFI (`chosen`
  has the UEFI memory-map and system-table properties; the kernel command line
  comes from the EFI bootloader).
- The SD card (`mmcblk1`, U-Boot `mmc1`) still contains the RenkuOS image:
  a 32 MiB EFI System Partition and a 650 MiB BeOS partition. That is the
  layout the RenkuOS image builder produces, not Debian's.
- `fw_printenv` fails with "Cannot initialize environment": this install has
  no working `/etc/fw_env.config` for the board's U-Boot environment. The
  mainline defaults below are therefore a reference, not a verified dump of
  the vendor U-Boot's environment.
- The serial console is `serial2` at 1500000 8N1, as the device tree says.

A later look at the same install (2026-11-27) pins down where the boot loader
actually lives:

- The kernel was entered through U-Boot's EFI implementation: early boot logs
  `efi: EFI v2.8 by Das U-Boot`, `/chosen` carries the UEFI memory-map and
  system-table properties, and there is no `dtb=` entry. The device tree
  therefore arrives through the EFI configuration table, not a `dtb=` command
  line variable and not a separate file the kernel names.
- `/chosen` has no `u-boot,version` property, so the running U-Boot's release
  string is not exposed to the OS.
- The SPI flash is registered as `mtd0` (`spi1.0`, 16 MiB) but reads `0xff`
  from the start, and a scan of the first 16 MiB finds no U-Boot string. The
  SPI flash does not hold the boot loader on this unit.
- The first 16 MiB of the eMMC user area (before the first partition) holds
  U-Boot's own device tree: the strings `u-boot,spl-boot-order`,
  `u-boot,spl-boot-device` and `u-boot,spl-fifo-mode` are present. SPL and
  U-Boot proper therefore live in the eMMC user area, at the usual
  RK3399 offsets, and the BootROM falls back to eMMC after finding the SPI
  flash empty.
- The EFI GOP framebuffer is 1920x1080 at 16 bits per pixel (RGB565, 3840-byte
  line, physical `0xf7817000`, about 4050 KiB). That is the framebuffer a
  loader inherits, not the 32-bit XRGB the DRM stack later scans out.

## U-Boot environment defaults

The mainline U-Boot defaults in this section are **[GPL]** facts from the
defconfig and headers; the observed Debian state above is separate.

The mainline Pinebook Pro defconfig has:

- `BOOT_TARGETS = "mmc1 mmc0 nvme scsi usb pxe dhcp spi"` in
  `rockchip-common.h`: SD first, then eMMC, NVMe, SCSI, USB, network, SPI.
- the environment in SPI flash, offset `0x3f8000`, size `0x8000`.
- a 3-second boot delay, `usb start` in preboot, and the default device tree
  `rockchip/rk3399-pinebook-pro`.

The script's own fallback order (`mmc1`, `usb`, `mmc0`) is only used when
distro boot does not pass `devtype`/`devnum`; when it does, the U-Boot target
order above decides which device's `boot.scr` runs.

The RK3399 BootROM's own search order is SPI, then eMMC, then SD (from the
board's boot behaviour; the BootROM is not documented in the TRM). Whichever
device holds U-Boot runs it; U-Boot's `boot_targets` then decides which
device's boot configuration is used.

## EFI handover

`BOOTAA64.EFI` is the RenkuOS EFI loader. It:

- reads the boot information from the EFI system table (including the GOP
  framebuffer),
- uses the FDT passed in `fdt_addr_r` (or the EFI configuration table),
- loads the kernel and the boot modules from the Haiku partition,
- publishes the framebuffer boot info (`frame_buffer/v1`) and, when available,
  the EDID (`vesa_edid/v1`),
- transfers control to the kernel.

The framebuffer the loader leaves is the one the `framebuffer` driver maps
until a VOP driver takes over. The FDT is the board's device tree; the
RenkuOS drivers bind to its nodes.

## Serial console

The Pinebook Pro's U-Boot and the RenkuOS kernel console use
`serial2` at 1500000 baud, 8N1 (the device tree's `stdout-path`). U-Boot
prints the script's messages (`Haiku arm64 u-boot script entry`,
`Looking for Haiku on ...`) on that port; the kernel's early console follows.
A boot that stops before the loader is usually a script/`uEnv.txt` problem, not
a kernel problem.

## Rebuilding the image

The image is produced by the `haiku-mmc-image` target. The parts that matter
for the boot chain:

- `boot.scr` is generated from `data/boot/u-boot/boot-arm64.scr.txt` with
  `mkimage`; the cross-compiler image includes `u-boot-tools` for this.
- `MMCImage` writes `uEnv.txt`, creates `EFI/BOOT/` and `fdt/`, copies the
  loader and `boot.scr`, formats the FAT volume and appends the Haiku
  partition.
- The EFI loader depends on `boot.scr`, so the image step receives a path and
  the script is present on the FAT partition (about 1.2 KiB).

## Test plan

1. **Partition map.** `fdisk`/`mbrtool` shows the ESP at sector 63, type
   `0xef`, 32 MiB, and a type `0xeb` partition after it.
2. **ESP contents.** The FAT volume has `EFI/BOOT/BOOTAA64.EFI`, `uEnv.txt`,
   `boot.scr` and `fdt/`.
3. **Script.** U-Boot's serial output shows the script entry and the chosen
   device; it does not print `no uEnv.txt found` or `u-boot script fell
   through`.
4. **Loader.** The EFI loader starts and finds the Haiku partition; the kernel
   boots.
5. **FDT.** The kernel sees the Pinebook Pro device tree (the console works
   and the FDT-based drivers bind).
6. **Fallback.** With no SD card, the script finds the eMMC's `uEnv.txt`; with
   a USB image, it finds the USB one.
7. **Regression minimum.** Boot from SD and from eMMC, each to a working
   console. That covers the partition map, the script, `uEnv.txt`, the loader
   and the FDT.

## Quirks and unknowns

- **quirk (observed):** U-Boot's distro-boot variables `devtype`/`devnum` do
  not reliably reach a script started with `source`; the script therefore
  falls back to probing the likely devices. A board whose SD is not `mmc1`
  needs the order changed.
- **quirk (observed):** the board's SD is `mmc1` and its eMMC is `mmc0`; the
  common assumption "SD is mmc0" is wrong here.
- **quirk (observed):** `boot.scr` is mandatory for an EFI image on this
  U-Boot; an image with only `BOOTAA64.EFI` is not started.
- **quirk (mainline defconfig):** the boot target order is SD, eMMC, NVMe,
  SCSI, USB, network, SPI; the environment lives in SPI flash at `0x3f8000`.
- **quirk (inferred, now supported):** the RK3399 BootROM searches SPI, then
  eMMC, then SD. On this unit the SPI flash is blank, so the BootROM must have
  fallen back to eMMC, which matches the U-Boot structures found there.
- **quirk (observed):** the eMMC user area, not the SPI flash, holds U-Boot;
  the SPI flash reads `0xff` and contains no U-Boot string.
- **unknown:** which exact U-Boot release is running; EFI 2.8 is reported but
  no version string reaches the OS, so the environment may still differ from
  the mainline defconfig.
- **observed:** the firmware framebuffer is 16-bit RGB565 at 1920x1080, while
  the operating system scans out 32-bit XRGB through the VOP.

## Open questions

1. What U-Boot release is running? Its EFI implementation reports version 2.8
   and no `u-boot,version` reaches `/chosen`, so a unit must be identified from
   its eMMC image or serial banner, not from the running system.
2. ~~Does the board pass its own DTB via `dtb=` or `fdtcontroladdr`?~~ Closed:
   the boot is EFI (U-Boot's EFI 2.8), the device tree comes through the EFI
   configuration table, and `/chosen` has no `dtb=` variable.
3. ~~Which device's U-Boot runs?~~ Closed on this unit: the SPI flash is blank
   and the eMMC user area carries U-Boot's SPL/DTB, so eMMC is the boot device.
   A unit whose SPI was reflashed would boot from SPI instead.
4. Does the EFI loader prefer an EDID from the panel or the firmware's
   framebuffer info? The firmware offers a 1920x1080 RGB565 framebuffer, and
   the panel's EDID is readable over the internal eDP AUX but not exposed by
   Debian. The loader's preference is a RenkuOS design choice, not a hardware
   fact.
5. What is the minimum `boot.scr` for a board whose SD is `mmc0`?
