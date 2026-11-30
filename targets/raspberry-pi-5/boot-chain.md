# Boot chain on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 + RP1)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of
  `/boot/firmware`, `/proc/cmdline`, `/proc/device-tree/chosen`, `dmesg`,
  `vcgencmd` and `/proc/iomem`. Root-filesystem and image-specific details
  are deliberately omitted.
- Raspberry Pi bootloader and VideoCore firmware `086b83e3` (release,
  2026-05-26), as reported by the firmware.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. `chosen`, memory
  reservation and firmware-node values only.
- Raspberry Pi documentation (CC BY-SA 4.0): `bcm2712.adoc`,
  `eeprom-bootloader.adoc`, `bootflow-eeprom.adoc`, `bootmodes.adoc`,
  `boot-eeprom.adoc`, `config_txt.adoc`, `config_txt/boot.adoc` and
  `config_txt/video.adoc`.
- Linux mainline BCM2712 device tree and firmware bindings (GPL-2.0), facts
  only, marked [GPL].
- No public BCM2712 boot-ROM or EEPROM bootloader register documentation
  exists. Source hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `bcm2712-clocks-power.md`,
`rp1-pcie.md`.

## Hardware overview

The Pi 5 boot chain has three firmware stages before an OS kernel:

1. **Boot ROM** in BCM2712.
2. **EEPROM bootloader**, which runs from the board's SPI EEPROM and selects
   the boot device.
3. **VideoCore firmware**, which reads the FAT boot partition, applies
   `config.txt`, selects a device tree, loads the kernel and initramfs, and
   hands control to the kernel.

The kernel is then responsible for the RP1 south bridge, which is powered and
enumerated as a PCIe endpoint. RP1 has its own firmware, started by the
kernel-side RP1 driver, not by the VideoCore firmware.

| Item | Observed value |
|---|---|
| EEPROM bootloader | `086b83e3` (2026-05-26), capabilities `0x0000007f` |
| VideoCore firmware | `086b83e3` (release, embedded) |
| Boot UART | enabled (`BOOT_UART=1`) |
| Boot order | `BOOT_ORDER=0xf461` |
| Network install at power on | enabled |
| RP1 firmware | `23fca1cd776798b50bd3e640ecb242215778e7f8` |

`BOOT_ORDER` is read right-to-left, one nibble per mode: `1` = SD,
`6` = NVMe, `4` = USB-MSD and `f` = restart loop. The captured value
`0xf461` therefore means SD → NVMe → USB-MSD → restart. `BOOT_UART=1`
enables the Pi 5 debug UART on UART10 at 115200 8N1, which matches the
captured console.

## Firmware boot flow

The first-stage ROM and second-stage EEPROM bootloader behave as follows,
per Raspberry Pi's public bootflow documentation:

1. **ROM.** Reads OTP to decide whether `nRPIBOOT` is configured. If not
   held, it looks for `recovery.bin` on SD/eMMC and then for a second-stage
   loader in the SPI EEPROM. If no EEPROM image is valid, it falls back to
   USB device boot for recovery.
2. **Second stage.** Initialises clocks and SDRAM, reads the EEPROM
   configuration, checks `PM_RSTS` for a requested HALT and applies
   `POWER_OFF_ON_HALT`/`WAKE_ON_GPIO`, then walks `BOOT_ORDER` through SD,
   network, USB-MSD, NVMe and RPIBOOT until a bootable firmware is found.
3. **Pi 5 difference.** The Pi 5 bootloader contains an embedded
   `start.elf`-equivalent and loads the Linux kernel directly. It ignores
   `bootcode.bin`, `start*.elf`, `fixup*.dat`, `start_file` and
   `fixup_file`; firmware updates go through the EEPROM. The power button,
   not GPIO 3, wakes the board from PMIC standby/halt.
4. **Updates.** `tryboot` loads `tryboot.txt` once for a fail-safe update;
   A/B EEPROM modes keep a committed partition. Secure boot is an OTP
   setting programmed through RPIBOOT.

The kernel then owns RP1 enumeration and the RP1 firmware start; RP1
firmware is not part of the VideoCore firmware image.

## Boot partition

The firmware reads a FAT partition. The captured partition contains:

| File | Purpose |
|---|---|
| `bootcode.bin` | Secondary bootloader for older SoCs; present on the Pi 5 boot partition |
| `start4.elf`, `start4db.elf`, `start4x.elf`, `start4cd.elf` | VideoCore firmware variants |
| `fixup4.dat`, `fixup4db.dat`, `fixup4x.dat`, `fixup4cd.dat` | Firmware fixups |
| `kernel_2712.img` | BCM2712 kernel image |
| `kernel8.img`, `kernel8_rt.img` | Generic 64-bit kernel images |
| `bcm2712-rpi-5-b.dtb` | Device tree for this board |
| `bcm2712-d-rpi-5-b.dtb` | Variant device tree |
| `initramfs_2712` | Initramfs for BCM2712 |
| `initramfs8` | Generic 64-bit initramfs |
| `overlays/` | Device-tree overlays |
| `config.txt` | Firmware configuration |
| `cmdline.txt` | Kernel command line |

`config.txt` in the capture sets, among other things:

```
arm_64bit=1
arm_boost=1
dtparam=i2c_arm=on
dtparam=spi=on
dtparam=audio=on
camera_auto_detect=1
display_auto_detect=1
auto_initramfs=1
dtoverlay=vc4-kms-v3d
max_framebuffers=2
disable_fw_kms_setup=1
disable_overscan=1
dtoverlay=dwc2,dr_mode=host
```

`disable_fw_kms_setup=1` stops the firmware from adding a `video=` setting,
so the kernel owns display setup. `vc4-kms-v3d` binds the kernel display
stack; a non-Linux OS must decide whether it wants the firmware framebuffer
or its own display driver.

## Kernel selection and handover

The captured boot used `kernel_2712.img`, `bcm2712-rpi-5-b.dtb` and
`initramfs_2712`. The selection rules from Raspberry Pi's `config.txt`
documentation are:

- The Pi 5 firmware defaults to `kernel_2712.img`, because that image has
  Pi 5-specific optimisations. If it is absent, the firmware loads
  `kernel8.img`. An explicit `kernel=` overrides both.
- `armstub` names a custom Arm stub; the default stub is in firmware and
  selected automatically for the board.
- `initramfs <file> <address>` loads an initramfs at an explicit address;
  `followkernel` (or `0`) places it after the kernel. `auto_initramfs=1`
  derives `initramfs_2712` from `kernel_2712.img`.
- `os_prefix` is prepended to kernels, initramfs, `cmdline.txt`, DTBs and
  overlays. `overlay_prefix` defaults to `overlays/`. The prefix is ignored
  if the expected files are not found; overlays are shared unless
  `+${os_prefix}${overlay_prefix}README+` exists.
- The Pi 5 firmware requires a `config.txt` on the partition to treat it as
  bootable. `os_check=0` disables the firmware's DT-compatibility check,
  which is useful for bare-metal or non-Linux images.
- `disable_fw_kms_setup=1` stops the firmware from passing a video mode on
  the command line; the OS display driver then parses EDID itself.

For a RenkuOS image, the minimum boot partition is `config.txt`, a kernel
image the firmware will load (`kernel_2712.img` or `kernel8.img`), the board
DTB (`bcm2712-rpi-5-b.dtb` or a custom `device_tree=`), and optionally
`initramfs_2712` and `cmdline.txt`. A non-Linux image must either keep the
firmware framebuffer or take over display and set `disable_fw_kms_setup=1`.
The public documentation does not define a non-Linux kernel header or load
address; that is an open item below.

The kernel command line contained:

```
console=ttyAMA10,115200 console=tty1
root=... rootfstype=... rootwait
cfg80211.ieee80211_regdom=US
```

The root specification is image-specific and omitted. The console selection
is the board-relevant part: UART10 is the PL011 at `0x107d001000`, and
`ttyAMA10` is its Linux name.

The firmware passes these `chosen` properties:

| Property | Observed value or meaning |
|---|---|
| `stdout-path` | `serial10:115200n8` |
| `bootargs` | the kernel command line |
| `linux,initrd-start`, `linux,initrd-end` | initramfs bounds |
| `kaslr-seed` | KASLR seed |
| `framebuffer@3fb00000` | firmware framebuffer description |
| `rpi-boardrev-ext` | board revision extension (binary) |
| `rpi-sdram-size-gbit` | SDRAM size (binary) |
| `rpi-min-boot-ver` | minimum bootloader version |
| `rpi-serial64`, `rpi-duid`, `rpi-machine-id` | board identity (binary) |
| `os_prefix`, `overlay_prefix` | firmware file prefixes |
| `power` | power state |

`rpi-boardrev-ext` and `rpi-sdram-size-gbit` are binary properties, not
strings. Reading them as text yields gibberish.

## Memory reservation

The live device tree and `chosen` describe the firmware memory handover:

- `memreserve = <0x3fb00000 0x500000>` — 5 MiB at `0x3fb00000`.
- A framebuffer at `0x3fb00000` described in `chosen`: 640x480,
  `r5g6b5`, stride 1280 bytes, size `0x96000`.
- A firmware log at `0x3ff23000`, size `0x80000`, inside the same 5 MiB
  reserve.
- `nvram@0` at `0x3fd23600`, size `0x3e`, `no-map`.
- `linux,cma`: 64 MiB in the low 1 GiB, reusable.

The captured command line also carried `vc_mem.mem_base=0x3fc00000` and
`vc_mem.mem_size=0x40000000`, but the live device tree does **not** reserve
that 1 GiB in `reserved-memory`, and `/proc/iomem` shows the range beyond
`0x40000000` as System RAM apart from the small firmware holes. Treat those
arguments as stale or module-specific, not as a firmware reservation.

A non-Linux kernel must honour the 5 MiB `memreserve` and must not reuse
the framebuffer or firmware log. Taking over display means programming
HVS/pixel valve/HDMI (see `bcm2712-display-hdmi.md`); the public
documentation does not describe a firmware call that releases the early
framebuffer to the OS, so keep it reserved unless a firmware mailbox
sequence is confirmed.

## Initialisation sequence

Observed order on this board:

1. Boot ROM starts the EEPROM bootloader.
2. EEPROM bootloader applies `BOOT_ORDER` and selects the boot device.
3. VideoCore firmware loads, reads `config.txt`, applies overlays, selects
   `bcm2712-rpi-5-b.dtb`, loads `kernel_2712.img` and `initramfs_2712`, and
   passes `chosen` and the memory reservation.
4. Kernel starts, brings up UART10, PCIe1 and the RP1 endpoint.
5. Kernel starts RP1 firmware through the RP1 mailbox and enumerates RP1
   children.
6. Kernel probes display, USB, SD/SDIO, V3D, HEVC, ISP and the rest.

Steps 1–3 are firmware-owned. Steps 4–6 are OS-owned.

## Runtime operations

- The firmware mailbox at `0x107c013880` remains available after boot for
  clock, power, `vc_mem` and framebuffer requests. Linux binds
  `bcm2835-mbox` and a set of `raspberrypi-*` firmware drivers.
- The EEPROM bootloader configuration can be read and written through
  `vcgencmd bootloader_config` / `rpi-eeprom-config`; writing it is a
  firmware update and is out of scope for a driver.
- RP1 firmware is started by the OS each boot; it is not part of the
  VideoCore firmware image.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| No console output | UART10 not selected, wrong baud, or `stdout-path` wrong | Check `config.txt`, `cmdline.txt`, `chosen/stdout-path` |
| Firmware cannot find the kernel | Wrong FAT partition, file name, or `os_prefix` | Check boot partition and `config.txt` |
| Kernel starts but no RP1 | PCIe1 or RP1 firmware failed | See `rp1-pcie.md` |
| Display remains on firmware framebuffer | Kernel display driver did not bind, or `disable_fw_kms_setup` not set | Check VOP/HDMI probe and `config.txt` |
| EEPROM bootloader reports an error | Boot device or boot order problem | Read the bootloader UART; check `BOOT_ORDER` |

## Quirks and unknowns

- `quirk (observed)` — the command line carries an `smsc95xx.macaddr=`
  setting although the on-board Ethernet is RP1 GEM (`macb`); it has no
  effect on the RP1 controller.
- `quirk (observed)` — `rpi-boardrev-ext` and `rpi-sdram-size-gbit` are
  binary properties, not text.
- `quirk (observed)` — the captured configuration leaves a 1 GiB `vc_mem`
  region and a 5 MiB reservation at `0x3fb00000`; these are configuration
  choices, not fixed hardware facts.
- `quirk (observed)` — the captured `BOOT_ORDER=0xf461` is SD → NVMe →
  USB-MSD → restart; the board booted from NVMe, consistent with that order.
- `quirk (documented)` — the Pi 5 bootloader lives in the SPI EEPROM and
  ignores `bootcode.bin`, `start*.elf`, `fixup*.dat`, `start_file` and
  `fixup_file`; those files are leftovers on the captured partition.
- `quirk (documented)` — the Pi 5 firmware requires a `config.txt` to treat
  a partition as bootable. `os_check=0` disables the DT-compatibility check
  for a non-Linux image.
- `quirk (documented)` — `disable_fw_kms_setup=1` stops the firmware from
  passing a video mode; KMS then parses EDID and owns the mode.
- `bench` — whether the Pi 5 EEPROM supports a UEFI/EFI payload on this
  board. No EFI firmware directory was present in the capture.
- `bench` — the bootloader's signature/verification behaviour and the exact
  image format/load address for a non-Raspberry kernel.

## Test plan

- On a serial console at 115200 on UART10, the firmware and kernel messages
  must appear.
- The boot partition must contain `config.txt`; without it the Pi 5 firmware
  does not treat the partition as bootable.
- Remove `kernel_2712.img` and confirm the firmware falls back to
  `kernel8.img`; set an explicit `kernel=` and confirm it wins.
- Confirm `auto_initramfs=1` picks `initramfs_2712` for `kernel_2712.img`,
  and that an explicit `initramfs`/address works.
- Test `os_prefix`/`overlay_prefix` with a second kernel/DT set.
- Set `os_check=0` with a non-Linux image and confirm the firmware skips the
  DT-compatibility check.
- With `disable_fw_kms_setup=1`, confirm the OS display driver parses EDID
  and owns the mode.
- `lspci -nn` must show the RP1 endpoint after boot.
- `/proc/device-tree/chosen/stdout-path` must name UART10.
- The kernel must honour the `memreserve` and must not overlap `vc_mem` or
  the firmware framebuffer.
- Exercise each `BOOT_ORDER` media and confirm the documented order.

Failure modes: no serial output (BOOT_UART or UART10), the firmware reports
"kernel image not found" (wrong filename/partition), the board hangs after
the firmware (non-Linux image format/load address), and a display that stays
on the firmware mode (KMS not taking over).

The minimum regression check is a boot that reaches the OS console,
enumerates RP1, and keeps the firmware memory reservations intact.

## Open questions

- The exact non-Linux kernel image format and load address for
  `kernel_2712.img` is a bench/probing check; the public docs define file
  selection but not the header/entry contract for a non-Raspberry kernel.
- Whether the EEPROM bootloader or VideoCore firmware imposes a signature
  or verification step for a non-Linux OS is a secure-boot/OTP check.
- How framebuffer/`vc_mem` ownership is transferred when the OS display
  driver takes over is a bench check; no public firmware call was found.
- Which `chosen` properties are guaranteed on every firmware revision is a
  documentation-version check; the observed set is recorded above.
