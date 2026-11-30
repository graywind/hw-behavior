# Source hierarchy for the Raspberry Pi 5 target

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 + RP1)
Sources consulted: this document indexes the sources listed below; no
hardware was read for it.
Purpose: record which sources the Raspberry Pi 5 behaviour documents may use,
how each is licensed, and which claims are GPL-derived facts. This exists
because RP1 has a public peripheral datasheet, while BCM2712 and V3D 7.1 do
not.

Related: every document under `targets/raspberry-pi-5/`; `REQUIREMENTS.md`;
[`decisions/0004`](../../decisions/0004-driver-provenance-and-compat-layers.md).

## Rules applied

- `REQUIREMENTS.md` source order: public datasheets/TRMs, permissive BSD/ISC
  sources, black-box observation, then GPL sources for facts only.
- Facts may be restated. No source code, comments, pseudocode or verbatim
  register tables are copied. Tables in these documents are rewritten for the
  driver's needs.
- Facts from GPL sources are marked `[GPL]`.
- BSD/MIT code may be ported into RenkuOS under D3 with an SPDX identifier
  and `Ported-from:` / `Ported-from-license:` trailers. The behaviour
  documents only record facts; they do not carry code.
- An unlicensed repository is not used, even for facts, unless the fact is
  independently confirmed by a licensed source.
- No firmware blob, DTB or datasheet PDF is stored in this repository.

## Public datasheets and specifications

| Source | Identifier | Licence | Covers | Used by |
|---|---|---|---|---|
| Raspberry Pi RP1 Peripherals | RP-008370-DS-1, v1.1, 2023-11-07 | CC BY-ND 4.0 | RP1 address map, clocks, GPIO, UART, RIO, PWM, I2C, SPI, I2S, TICKS, SDIO, USB, PCIe endpoint, Ethernet, DMA | all `rp1-*.md`, `bcm2712-clocks-power.md` |
| CYW43455 datasheet | Cypress/Infineon 002-15051 Rev. *O, 2019-03-22 | public datasheet; facts used, not redistributed | §2/DC supplies, §7.4/§8.5 HCI UART, §8.3 GPIO, §9.1/§9.2 SDIO v3.0 | `wifi-cyw43455.md` |
| SD Host Controller Simplified Specification | Part A2, v4.20, 2017-04-10 | SD Association public specification (the indexed mirror was used) | SDHCI register map, SDMA/ADMA2/ADMA3, UHS | `bcm2712-sd-sdio.md` |
| ARM PrimeCell UART (PL011) TRM | ARM DDI 0183 | ARM public documentation | PL011 register model (pointer; not reproduced) | `rp1-i2c-spi-uart.md` |
| Raspberry Pi documentation | `bcm2712.adoc`, `eeprom-bootloader.adoc`, `bootflow-eeprom.adoc`, `bootmodes.adoc`, `boot-eeprom.adoc`, `config_txt.adoc`, `config_txt/boot.adoc`, `config_txt/video.adoc` | CC BY-SA 4.0 | board features, EEPROM bootflow, boot modes, `BOOT_ORDER`/`BOOT_UART`, kernel/initramfs selection, `config.txt` | `boot-chain.md`, `platform-overview.md` |
| Xilinx Zynq-7000 TRM / UltraScale+ register reference | UG585, UG1087 | public Xilinx documentation | Cadence GEM register reference cited by the BSD header | `rp1-ethernet.md` |
| UEFI Specification | UEFI Forum, v2.7 | public specification; facts used, not redistributed | EFI system table, configuration tables, memory map, variables, GOP | `firmware-view.md`, `validation.md` |
| ACPI Specification | UEFI Forum, 6.x | public specification; facts used, not redistributed | ACPI table formats and MADT, GTDT, MCFG, PPTT, DSDT fields | `firmware-view.md`, `validation.md`, `platform-overview.md` |
| SMBIOS Reference Specification | DMTF, v3.3 | public specification; facts used, not redistributed | SMBIOS structures | `firmware-view.md`, `validation.md` |
| UEFI Shell Specification | UEFI Forum, v2.2 | public specification; facts used, not redistributed | Shell commands and redirection used for the capture | `firmware-view.md`, `validation.md` |

The RP1 datasheet is CC BY-ND 4.0: it permits reading and fact extraction but
not distribution of modified copies. This repository does not redistribute
it and does not reproduce its tables verbatim. The CYW43455 and SD
specifications are also not redistributed; only restated facts are kept.
The PL011 TRM is cited as the register-model pointer and is not copied.

The Pi 5 UEFI fork used for the test firmware (`NumberOneGit/rpi5-uefi`)
has no licence file. It was used only as the firmware binary under test;
no fact in these documents is taken from its source or README. The
UEFI/ACPI/SMBIOS specifications and the live variable/table dumps are the
authorities. The firmware binary and its dumps are not stored in this
repository.

## Permissive BSD/ISC sources

| Source | Licence | Covers | Used by |
|---|---|---|---|
| `aphor/FreeBSD15-RPi5-modules` — `bcm2712.c` | BSD-2-Clause (SPDX) | BCM2712 AVS temperature, RP1 PWM fan, tachometer | `bcm2712-clocks-power.md` |
| same — `bcm2712_pcie.c` | BSD-2-Clause | BCM2712 PCIe2 to RP1 interrupt routing, MSI-X IACK | `rp1-pcie.md` |
| same — `rp1_eth.c`, `rp1_eth_cfg.c`, `rp1_eth_hw.h` | BSD-2-Clause | RP1 Ethernet register map, eth_cfg bring-up, PHY reset | `rp1-ethernet.md` |
| FreeBSD `sys/dev/cadence/if_cgem.c`, `if_cgem_hw.h` | BSD-2-Clause | Cadence GEM descriptor, init, RX/TX and error reference | `rp1-ethernet.md` |
| FreeBSD/NetBSD/OpenBSD `xhci.c`, `xhci*reg.h` | BSD-2-Clause / BSD-3-Clause | xHCI capability, operational, runtime and doorbell model | `rp1-usb-xhci.md` |
| same — `rp1_gpio.c`, `rp1_gpio_var.h` | BSD-2-Clause | RP1 GPIO/pinctrl register map and bank layout | `rp1-gpio-pinctrl.md` |
| same — `cyw43455*.c`, `doc/cyw43455.md`, `doc/INTEGRATION_GUIDE.md` | repository LICENSE BSD-3-Clause; no per-file SPDX on the `cyw43455` files | CYW43455 SDIO function layout, firmware/NVRAM, clocks, KSO | `wifi-cyw43455.md` |
| same — `doc/RP1_ETH_HARDWARE.md` | repository LICENSE BSD-3-Clause | RP1 Ethernet data path, eth_cfg fields, RGMII status | `rp1-ethernet.md` |
| FreeBSD and NetBSD `sys/dev/mii/brgphy.c`, `brgphyreg.h` | BSD-2-Clause / BSD-3-Clause | BCM54213PE PHY identification, shadow registers and RGMII controls | `rp1-ethernet.md` |
| FreeBSD `sys/dev/sdhci/sdhci.c`; NetBSD/OpenBSD `sys/dev/sdmmc/sdhc.c` | BSD-2-Clause / BSD-3-Clause | generic SDHCI and ADMA2 behaviour | `bcm2712-sd-sdio.md` |
| FreeBSD `sys/dev/usb/controller/dwc_otg.c`; NetBSD/OpenBSD `dwc2` | BSD-2-Clause | generic DWC2 host behaviour and register map | `bcm2712-usb-dwc2.md` |
| NetBSD `sys/dev/ic/dwiic.c`; OpenBSD `sys/dev/ic/dwiic.c`, `dwiicreg.h` | BSD-2-Clause / ISC | DesignWare I2C register model | `rp1-i2c-spi-uart.md` |
| FreeBSD `sys/dev/uart/uart_dev_pl011.c`; NetBSD `plcom.c`, `plcomreg.h` | BSD-2-Clause / BSD-3-Clause | PL011 UART register model | `rp1-i2c-spi-uart.md` |
| Mesa `src/broadcom/cle/v3d_packet.xml` (generated as `v3d_packet_v71_pack.h`), `src/broadcom/qpu/` | MIT | V3D 7.1 job packet layout and shader ISA | `bcm2712-v3d-gpu.md` |
| EDK2, TF-A and Pi 5 UEFI firmware | EDK2 BSD-2-Clause-Patent, TF-A BSD-3-Clause; the NumberOneGit fork has no licence file and was used only as the test firmware binary | UEFI system table, ACPI/GOP, memory map, EFI variables; firmware observation | `firmware-view.md`, `validation.md` |

For the `aphor` repository, the repository-level `LICENSE` is BSD-3-Clause
while most source files carry `SPDX-License-Identifier: BSD-2-Clause`. Before
porting a file, use the file's SPDX identifier; if it has none, treat it under
the repository licence and review the provenance.

`bcm2712.c`, `bcm2712_pcie.c`, `rp1_eth*.c`, `rp1_eth_hw.h` and `rp1_gpio.c`
carry BSD-2 SPDX identifiers and are usable as BSD sources. The `cyw43455`
files have no per-file SPDX identifier and the repository licence is
BSD-3-Clause; their provenance has not been independently reviewed. Use them
for facts only until that review is done, and do not port their code on the
strength of the repository licence alone.

## GPL sources — facts only

Linux mainline is used for BCM2712 facts where no public datasheet exists.
Every claim that rests on it is marked `[GPL]`.

| Source | Licence | Covers |
|---|---|---|
| `arch/arm64/boot/dts/broadcom/bcm2712.dtsi`, `bcm2712-rpi-5-b.dts` | GPL-2.0 | BCM2712 memory map, interrupts, clocks, power domains |
| `drivers/pci/controller/pcie-brcmstb.c` | GPL-2.0 | BCM2712 PCIe root complex |
| `drivers/pinctrl/bcm/pinctrl-brcmstb.c`, `pinctrl-brcmstb-bcm2712.c` | GPL-2.0 | BCM2712 GPIO/pinctrl and pin-control state application |
| `drivers/firmware/efi/libstub/` | GPL-2.0 | EFI stub DTB/initrd/cmdline handoff |
| `init/main.c` | GPL-2.0 | initcall ordering and skip behaviour |
| `drivers/clk/clk-rp1.c`, `drivers/pinctrl/pinctrl-rp1.c` | GPL-2.0 | RP1 clock and pinctrl drivers |
| `drivers/mmc/host/sdhci-brcmstb.c` | GPL-2.0 | BCM2712 SDHCI glue |
| `drivers/spi/spi-dw*.c` | GPL-2.0 | DesignWare APB SSI (no BSD driver in the three trees) |
| `drivers/usb/dwc2/`, `drivers/usb/dwc3/` | GPL-2.0 | DWC2 and DWC3 behaviour |
| `drivers/gpu/drm/v3d/` — `v3d_regs.h`, `v3d_gem.c`, `v3d_mmu.c`, `v3d_sched.c`, `v3d_irq.c` | GPL-2.0 | V3D 7.1 registers, reset, MMU and job submission |
| `drivers/gpu/drm/vc4/` — `vc4_regs.h`, `vc4_hvs.c`, `vc4_hdmi.c`, `vc4_hdmi_regs.h`, `vc4_crtc.c`, `vc4_txp.c` | GPL-2.0 | HVS, pixel valve, HDMI and MOP/MOPLET |
| `drivers/firmware/raspberrypi.c`, `include/soc/bcm2835/raspberrypi-firmware.h` | GPL-2.0 | firmware mailbox property tags |
| `drivers/watchdog/bcm2835_wdt.c` | GPL-2.0 | PM watchdog registers and timeout |
| `drivers/pmdomain/bcm/bcm2835-power.c` | GPL-2.0 | PM power-domain registers |
| `drivers/net/ethernet/cadence/macb.c` | GPL-2.0 | Cadence GEM behaviour |
| `drivers/net/wireless/broadcom/brcm80211/brcmfmac/` | GPL-2.0 | CYW43455 firmware and SDIO behaviour |

No GPL code, comment or structure may be copied into this repository or into
RenkuOS. The Linux device tree is used as a factual memory-map reference, not
as a file to redistribute.

## Observation

The 2026-11-29 capture on a Raspberry Pi 5 running Gentoo Linux with kernel
`6.18.38-v8-16k+` is the source for values marked "observed". Captures were
read-only and deliberately excluded raw MMIO, `regmap` and `*regs`/`regdump`
debugfs after a whole-window AVS register read froze the board. Register
values in these documents come from the datasheet or BSD sources, not from
that failed read.

The 2026-11-29 UEFI capture used the UEFI shell's `memmap`, `dmpstore`,
`smbiosview`, `devtree`, `dh`, `drivers`, `devices`, `map` and `dmem`
commands over the `ACPI_Recl` and DTB regions; the ACPI tables and live
DTB were reconstructed offline. The raw dumps contain host identifiers
and stay in local refs; they are not published.

## Not used

| Repository | Reason |
|---|---|
| `erspicu/AprWindowsARMDriverPI5` | no licence file; not usable as a source |
| `hardrave/NIGHTRUN` | `NOASSERTION` licence; mixed content, not used |
| `hatter6822/rpi5_machine` | GPL-2.0 QEMU machine; a model, not a hardware authority |
| `qnx/bsp_raspberrypi-bcm2712-rpi5` | Apache-2.0; not used because the licensed sources above cover the blocks |

## Per-document source map

| Document | Primary source | Secondary source |
|---|---|---|
| `validation.md` | safe Tier 1/Tier 2 capture, 2026-11-29 | UEFI shell capture 2026-11-29, ACPI/SMBIOS specifications, `[GPL]` Linux pin-control facts |
| `platform-overview.md` | RP1 datasheet §2, §3, §5, §7 | live DT, `[GPL]` Linux DT, UEFI ACPI MADT/MCFG observation |
| `boot-chain.md` | Raspberry Pi bootflow/config documentation | live DT, `[GPL]` Linux DT |
| `firmware-view.md` | UEFI 2.7, ACPI 6.x and SMBIOS 3.3 specifications; UEFI shell capture 2026-11-29 | EDK2/TF-A firmware, `[GPL]` Linux EFI stub and pin-control facts |
| `rp1-pcie.md` | RP1 datasheet §2.3, §6 | BSD `bcm2712_pcie.c`, `[GPL]` Linux PCIe |
| `rp1-ethernet.md` | RP1 datasheet §7 | BSD `rp1_eth_hw.h`, `doc/RP1_ETH_HARDWARE.md`, FreeBSD `if_cgem`, `brgphy.c`, Xilinx UG585 |
| `rp1-usb-xhci.md` | RP1 datasheet §5 | BSD `xhci.c`/`xhci*reg.h`, `[GPL]` Linux DWC3/xHCI |
| `rp1-gpio-pinctrl.md` | RP1 datasheet §3.1, §3.3 | BSD `rp1_gpio_var.h`, live DT |
| `rp1-i2c-spi-uart.md` | RP1 datasheet §3.2, §3.4–3.6, §3.8 | BSD `dwiic`/`plcom`, ARM PL011 TRM, `[GPL]` Linux `spi-dw` and DW I2C/PWM |
| `bcm2712-v3d-gpu.md` | Mesa `v3d_packet.xml`, `qpu/` | `[GPL]` Linux `v3d_regs.h`, `v3d_gem.c`, `v3d_mmu.c`, `v3d_sched.c` |
| `bcm2712-display-hdmi.md` | `[GPL]` Linux `vc4` registers/HVS/HDMI/TXP | live DT, observation |
| `bcm2712-sd-sdio.md` | SD Host Controller spec v4.20 | BSD `sdhci.c`/`sdhc.c`, `[GPL]` Linux DT |
| `wifi-cyw43455.md` | CYW43455 datasheet | BSD `cyw43455` driver and `doc/cyw43455.md` |
| `bcm2712-usb-dwc2.md` | FreeBSD `dwc_otg.c`, NetBSD/OpenBSD `dwc2` | `[GPL]` Linux DT and DWC2 |
| `bcm2712-clocks-power.md` | RP1 datasheet §2.5 | BSD `bcm2712.c`, `[GPL]` Linux firmware, watchdog and power-domain files |

## Test plan

- Re-run the source audit whenever a document changes: every documented
  `Sources consulted` entry appears here or in the per-document map, every
  GPL-derived fact carries `[GPL]`, and no non-Markdown file enters the
  repository.
- Check each cited licence at the source; an unlicensed repository is used
  only for observation, never as a fact authority.
- Confirm that no firmware blob, DTB or datasheet PDF is committed.

## Open questions

- The NumberOneGit Pi 5 UEFI fork has no licence file; its binary was used
  only for the 2026-11-29 observation. A licensed EDK2 build is preferred for
  any future firmware capture.
- The `cyw43455` BSD-3 files have no per-file SPDX identifier; provenance
  review is still pending.
- The exact UEFI and ACPI specification revisions used for the capture should
  be cited when the documents leave draft.
