# Hardware behaviour specifications and decisions

Clean-room reference material for RenkuOS hardware support. This repository holds
**behaviour documents and architecture decision records only** — no source code, no
headers, no copied comments.

The reason it exists: many useful references for this hardware — the Linux drivers for the
RK3399 blocks and the panfrost kernel driver — are GPL-2.0, which RenkuOS cannot link into
the kernel under D3. Some BSD DRM code is MIT and can be reused directly, but that does not
cover the Mali kernel driver. Reading GPL sources for facts is fine; carrying their code or
comments across is not. A separate session writes the behaviour documents from datasheets,
the running system and licence-clean sources; the implementing session works only from those
documents.

Process rules: see [REQUIREMENTS.md](REQUIREMENTS.md). Document shape: [TEMPLATE.md](TEMPLATE.md).

## Architecture decisions

Decisions live in `decisions/`; they are not hardware specifications and do not
replace the target documents. They record how RenkuOS should use the hardware
facts, with the current RenkuOS tree as the authority and the BeOS heritage
described separately. The touchstone is
[`0002`](decisions/0002-project-implementation-baseline.md), which records what
exists across the project and where new work belongs.

- `decisions/0001-accelerant-model-and-hardware-3d.md` — keep the accelerant
  model as the display and 2D authority; add hardware 3D as a separate native
  GPU driver reached through Mesa's Haiku EGL platform and a `pan_kmod`
  backend, not through accelerant hooks or DRM/KMS. Status: proposed.
- `decisions/0002-project-implementation-baseline.md` — the project-wide status
  matrix and rules for new implementation work. Status: accepted.
- `decisions/0003-platform-boot-and-device-model.md` — EFI/U-Boot, FDT/ACPI,
  device manager and the ARM64 platform path. Status: accepted.
- `decisions/0004-driver-provenance-and-compat-layers.md` — D3, imports,
  provenance and the FreeBSD/OpenBSD compat layers. Status: accepted.
- `decisions/0005-usb-storage-and-networking.md` — USB/Type-C, dock devices,
  DesignWare MMC and network status. Status: accepted.
- `decisions/0006-graphics-audio-and-media.md` — framebuffer/accelerant,
  VOP/eDP/RGA, audio and media frameworks. Status: accepted.
- `decisions/0007-build-package-and-release.md` — RenkuOSPorts, images, CI,
  package bootstrap and release boundaries. Status: accepted.
- `decisions/0008-gpu-kernel-interface.md` — the experimental v0 GPU kernel
  interface, its `pan_kmod` mapping, validation rules and evolution rules.
  Status: **draft — not ratified, not a project-leadership decision.** Its
  implementation gates are in `targets/pinebook-pro/gpu-bring-up-checklist.md`.

## Documents needed

Documents live under `targets/pinebook-pro/`; the filenames below are relative
to that directory. A new board gets `targets/<name>/` and its own section here;
a document shared by two targets moves to `common/` when the second one needs
it.

Priority order is the order the Pinebook Pro needs them, and roughly the order in which the
driver work has already been done or attempted. "Existing work" points at RenkuOS branches so
the document can describe the same hardware without reproducing those branches' code.

### 1. RK3399 USB (in progress on hardware)

- `usb-dwc3-host.md` — DWC3 wrapper: mode selection, PHY suspend bits, what a host-mode
  bring-up has to set, when it is safe to reset the xHCI block. Existing work:
  `pinebook/arm64-fdt-usb`.
- `usb-rk3399-phy.md` — the two USB2 PHYs: OTG and host port halves, suspend/enable bits,
  what must be powered before a port reports a connection.
- `usb-rk3399-power.md` — the three VBUS regulators and their GPIOs, power-on delays,
  active levels, and the order relative to PHY and controller init.
- `usb-ehci-ohci-fdt.md` — what a PCI-designed EHCI/OHCI driver needs in order to run from a
  device-tree node (register window, IRQ, what of the PCI-only behaviour is mandatory).
- `usb-c-dock.md` — the official USB-C dock as the host sees it: the Type-C
  role/alt-mode path, the USB hub tree, RTL8153 Ethernet, USB audio, the SD
  reader, and why the dock's HDMI/VGA are blocked (CDN DP node disabled, no
  alt mode).
- `usb-c-dp-altmode.md` — the DisplayPort alternate-mode path in depth: the
  connector/PHY/CDN-DP wiring, host stack inventory, the collected PD and
  Billboard data, the 5.7-to-5.8 history, the support landscape (Armbian,
  megi, upstream), and what a future driver must reproduce.
- `usb-c-mux-orientation.md` — the Type-C orientation switch and alt-mode mux:
  what the host lacks, the interfaces and device-tree wiring, the impact on
  USB3, USB2, PD, DP and resume, and the minimal USB3-only fix.
- `usb-c-phy-rk3399.md` — the Type-C PHY's CRU clocks and resets, its PMA/CMN
  registers, the GRF port registers, the bring-up order and the observed
  working state the RenkuOS driver should diff against.

### 2. RK3399 storage (blocked, being debugged)

- `mmc-dw-mshc-rk3399.md` — the controller as this board uses it: clock model (the `ciu`
  relationship to the bus clock), IDMAC descriptor rules and limits, bus-width handling,
  reset and init sequences, and the observed CMD18 timeout behaviour. This is the current
  blocker; the document should record *what the hardware requires*, not what any driver does.
- `mmc-dw-mshc-signals.md` — optional: card detect and write-protect wiring on this board.

### 3. RK3399 SDIO / Wi-Fi

- `sdio-host-dw-mshc.md` — SDIO command set as the controller implements it (CMD5, CMD3,
  CMD7, CMD52, CMD53), function enable, CIS reading, interrupt routing, 4-bit and 1.8 V
  switching, and what is different from plain SD memory cards.
- `wifi-ap6256.md` — the AP6256 module as it appears on this board: power sequencing, reset
  GPIO, 32 kHz clock, SDIO IDs, firmware/NVRAM file names, and the bring-up order.
- `wifi-brcmfmac-transport.md` — protocol facts the WLAN driver needs: firmware download
  framing, mailbox/credit handling, interrupt acknowledgement, and what "up" looks like.

### 4. RK3399 display

- `vop-rk3399.md` — scanout, plane/window setup, output routing to eDP, mode timing from the
  panel node, and the safe handover from the firmware framebuffer.
- `edp-rk3399.md` — link training, lane configuration, backlight PWM ownership.
- `rga-rk3399.md` — the RGA2 2D engine: formats, scaling, rotation, BitBLT,
  alpha/ROP, command mode, internal MMU, and its use for 2D acceleration and
  video conversion.
- `cru-clocks.md` — the clock tree entries display, MMC and USB need: which gates exist, what
  drives what, and which are left running by the firmware.
- `graphics-driver.md` — the framebuffer/accelerant handover from the firmware,
  mode and timing, framebuffer memory, cursor/2D, DPMS and brightness.

### 5. Board plumbing

- `gpio-rk3399.md` — bank layout, data/direction registers, mux requirements for the pins this
  board uses as regulators.
- `pmic-rk808.md` — rails, I2C register map, sequencing the board needs at boot.
- `battery-charger.md` — the CW2015 fuel gauge, the standalone BQ24171 charger, the DC jack,
  the FUSB302 USB-C port, and the battery/charger/Type-C observations.
- `thermal-power.md` — thermal zones and trip points, CPU and GPU DVFS, cpuidle, suspend and
  wakeup sources, the RK808 RTC and the DesignWare watchdog.
- `boot-chain.md` — what the U-Boot environment on this board provides and expects: script
  variables visible to `boot.scr`, scan order, EFI handover, and the partition layout the
  image relies on. (This one is mostly RenkuOS's own behaviour, not a third party's.)

### 6. Audio and video decode

- `audio-es8316.md` — the I2S1 + ES8316 path as this board wires it: I2S
  register map and clocking, codec I2C sequence and register map, speaker
  amplifier, jack detect, and the Haiku `hmulti_audio` driver model.
- `video-decode.md` — the RK3399 VPU and VDEC blocks: capabilities, register
  maps, stateless decode model, output formats and alignment, IOMMU and power
  domains, and the userspace/decoder-plugin integration plan.

### 7. GPU / 3D (in scope, last)

This is a separate project from the display bring-up and is deliberately last: it needs a
kernel GPU driver, a userspace GL stack and an integration decision. The integration decision
is recorded in `decisions/0001-accelerant-model-and-hardware-3d.md`. The clean-room rules
still apply; the kernel reference is panfrost (GPL-2.0, facts only) and the portable half is
Mesa (MIT), which can be ported.

- `gpu-mali-t860.md` — the Mali-T860MP4 as this board integrates it: shader cores, tiler, job
  manager, GPU MMU, clocks, power domains and the register-level facts a driver needs.
- `mali-perfcnt-t860.md` — the T86x performance-counter block layout and the ARM Gator
  64-slot name tables for the job manager, tiler, shader core and L2/MMU blocks.
- `mali-midgard-isa.md` — the userspace-owned Midgard v5 VLIW bundle model, register
  conventions, instruction classes, shader compilation flow, and the tiler polygon-list and
  heap layout.
- `3d-stack.md` — the hardware and integration plan: Mesa's panfrost Gallium driver (MIT),
  the current libglvnd `BGLView`/Mesa EGL state, the kernel-driver interface, and why
  `app_server` (a 2D compositor) does not benefit without a separate GL path. The
  architecture decision is in `decisions/0001-accelerant-model-and-hardware-3d.md`. The
  targets are applications that need 3D acceleration: games, WebGL, 3D apps and the GPU side
  of video playback. Hardware video decode is a separate VPU/VDEC project, not this driver.
- `gpu-bring-up-checklist.md` — the phase gates from identity/power through the first job,
  Mesa, `BGLView`, stress and handover. The interface contract is in
  `decisions/0008-gpu-kernel-interface.md`.

### 8. Raspberry Pi 5 (BCM2712 + RP1)

Documents for the second ARM64 target, relative to `targets/raspberry-pi-5/`.
They combine the 2026-11-29 read-only capture with the public RP1 datasheet,
the CYW43455 datasheet, the SD Host Controller specification, Mesa (MIT), the
BSD/ISC trees and Raspberry Pi's public boot documentation. All subsystem
documents now include implementation-level sequences, register/descriptor
maps and error handling where the sources allow; remaining items are
explicitly marked `bench` measurements or project decisions. `sources.md` records the
licence and provenance of every source.

- `sources.md` — source hierarchy, licences, GPL-facts boundary and the
  per-document source map.
- `validation.md` — safe Tier 1 (driver-mediated) and Tier 2 (PM-guarded
  V3D/HDMI) validation record, the UEFI shell capture, and the remaining
  bench checks.
- `platform-overview.md` — block windows, PCIe topology, RP1 BARs, interrupt
  map, boot chain, clocks, power and thermal, and the observed V3D and SDIO
  identities.
- `boot-chain.md` — EEPROM bootloader, `config.txt`, kernel/DT/initramfs
  selection, the `chosen` handover, and what a RenkuOS arm64 image must
  provide in place of the Raspberry Pi kernel.
- `firmware-view.md` — live device-tree and firmware capture: firmware and
  bootloader identity, `chosen` framebuffer, memory ranges, GIC/timer/PSCI,
  PCIe windows, the power negotiation, and the UEFI ACPI/EFI-memory/live-DTB
  capture.
- `rp1-pcie.md` — RP1 enumeration, BAR0/BAR1/BAR2, MSI-X, reset and RP1
  firmware start. This gates every other RP1 document.
- `rp1-ethernet.md` — RP1 GEM (`macb`), RGMII-ID to the BCM54213PE, MDIO,
  PHY reset and observed clocks; queue model still open.
- `rp1-usb-xhci.md` — the two DWC3 controllers presenting xHCI, USB2 and
  USB3 root hubs; per-port mapping and power still open.
- `rp1-gpio-pinctrl.md` — RP1 GPIO banks, pin mux and the header pin map.
- `rp1-i2c-spi-uart.md` — RP1 I2C, SPI and PL011 UART blocks and their pin
  groups.
- `bcm2712-v3d-gpu.md` — V3D 7.1 hub/core/SM windows, power domain and
  IOMMU; job submission and the register map are still open.
- `bcm2712-display-hdmi.md` — HVS, pixel valves, HDMI0/1, DDC and HPD.
- `bcm2712-sd-sdio.md` — the SDHCI SD slot and the SDIO host for the
  CYW43455.
- `wifi-cyw43455.md` — SDIO firmware download, NVRAM, WL_ON/BT_ON and the
  Bluetooth UART.
- `bcm2712-usb-dwc2.md` — the SoC DWC2 controller in host mode.
- `bcm2712-clocks-power.md` — firmware mailbox clocks, power domains, AVS,
  thermal, watchdog and `vc_mem`.

## How a document moves to done

1. Written from permitted sources only (see REQUIREMENTS).
2. Reviewed by a second session that checks for copied expression.
3. Listed in the "Sources consulted" section with licences.
4. Referenced from the implementing commit by document name only.

## Out of scope

- Anything already written from scratch for RenkuOS without a GPL reference.
