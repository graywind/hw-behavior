# 0002 — Project implementation baseline

Status: accepted
Date: 2026-11-28
Scope: RenkuOS as a whole: Source, RenkuOSPorts, PlanAndGovernance and
RenkuRemoteDesktop
Snapshot: Source `testing/pinebook` `8c44174f69`; RenkuOSPorts `main`
`734919b0f`; PlanAndGovernance `main` `561165b`; RenkuRemoteDesktop `main`
`7b71704`. Current test image `51a0ca22…` (2026-11-28), with `usb_ecm` shipped
and `ure` not shipped. Uncommitted local changes are excluded.

## Purpose

This is the touchstone for new implementation work. It records what exists
today, which layer owns it, how it is verified, and which decision governs it.
It is a snapshot, not a release statement: the detailed behaviour documents
under `targets/` remain authoritative for hardware facts, and the decision
records in this directory remain authoritative for architecture.

Read this first, then the target document for the subsystem, then the code.
Do not infer that a subsystem exists because a target document describes it.

## Relationship to the project decisions

The authoritative project policy is
[PlanAndGovernance/DECISIONS.md](https://github.com/RenkuOS/PlanAndGovernance/blob/main/DECISIONS.md),
D1–D6. Those decisions cover the clean break from Haiku, package identity,
licensing, architecture tiers and release cadence. They are not restated here.

These ADRs record how the implementation is put together and which existing
layer new work should use. Where a decision depends on D1–D6, it cites the
D-number. A conflict between this directory and `PlanAndGovernance` is resolved
in favour of `PlanAndGovernance`.

## How the project is layered

| Layer | What it owns | Main locations |
|---|---|---|
| Boot and platform | Firmware handover, EFI/U-Boot, device tree/ACPI, early console | `Source/src/system/boot/platform/`, board and SoC platform code |
| Kernel | VM, scheduler, interrupts, devices, filesystems, packagefs | `Source/src/system/kernel/` |
| Device model | device_manager, FDT and ACPI bus managers, generic device nodes | `Source/src/add-ons/kernel/bus_managers/`, `Source/src/add-ons/kernel/busses/` |
| Drivers | Hardware drivers, bus drivers, compat layers | `Source/src/add-ons/kernel/drivers/`, `Source/src/libs/compat/` |
| Servers and kits | `app_server`, `net_server`, media, input, storage, OpenGL | `Source/src/servers/`, `Source/src/kits/`, `Source/src/add-ons/` |
| Packages and images | hpkg/packagefs, recipes, image definitions, arm64 bootstrap | `RenkuOSPorts/`, `Source/build/jam/` |
| Verification | Per-PR build/boot, nightly images, lint, arm64 package runner | `Source/.github/workflows/`, `RenkuOSPorts/.github/workflows/` |
| Governance | Decisions, review, provenance, release policy | `PlanAndGovernance/` |

## Status matrix

State meanings:

- **inherited** — Haiku code carried in the fork, maintained but not new
  RenkuOS architecture.
- **implemented** — committed RenkuOS work, built, and verified by CI or
  hardware as noted.
- **partial** — committed and built, but a named part is missing, blocked or
  still under bring-up.
- **not implemented** — a design or behaviour document exists; no driver or
  integration is in the tree.

| Area | State | What exists and how it is verified | Decision |
|---|---|---|---|
| Base OS, BeOS API, kits, servers | inherited | Haiku-derived tree; x86_64 is the established build/boot target; x86_gcc2h is built as an advisory hybrid; `app_server`, kits, packagefs and the BeOS API are the base | D1, D3 |
| Governance and licensing | implemented mechanisms, policy partly proposed | D1–D6 (D1, D4 and D5 proposed; D2 open); SPDX and provenance lint; upstream import ledger; GPL provenance audit | D1, D3, D6; [`0004`](0004-driver-provenance-and-compat-layers.md) |
| x86_64 platform | inherited | BIOS/EFI boot, ACPI/PCI, SMP; per-PR build and boot in `pr-gate.yml`; nightly image | D4; [`0003`](0003-platform-boot-and-device-model.md) |
| ARM64 platform | implemented, partial | EFI loader for arm64; U-Boot `boot.scr`; FDT bus manager; four-cell GIC interrupts; generic device nodes for USB and MMC; Pinebook Pro boots from SD to the desktop | D4; [`0003`](0003-platform-boot-and-device-model.md) |
| Boot images and test image | implemented | arm64 EFI/MMC image with U-Boot script; nightly image build and QEMU boot check; on-screen debug output and boot watchdog for bring-up | D5, D6; [`0007`](0007-build-package-and-release.md) |
| Device model and FDT/ACPI | implemented | device_manager; FDT bus manager with address/size cells and multiple `compatible` strings; ACPI on x86; FDT nodes reach USB and MMC drivers | [`0003`](0003-platform-boot-and-device-model.md) |
| USB host and input | implemented, partial | FDT attach for xHCI/EHCI/OHCI; DWC3 host setup; RK3399 USB2 PHY and VBUS bring-up; USB HID keyboard/touchpad work; Type-C USB3 works, currently only in one plug orientation | [`0005`](0005-usb-storage-and-networking.md) |
| Type-C, dock Ethernet and SD reader | implemented, partial | Type-C PHY USB3 bring-up; dock Ethernet through inherited `usb_ecm` (RTL8153B CDC-ECM); `ure` is the vendor interface, present but not shipped; dock SD reader through `usb_disk`; no Type-C role/mux or DP alt mode | [`0005`](0005-usb-storage-and-networking.md) |
| Storage | partial | `designware_mmc` for Rockchip; SD root mounted; IDMAC cache fixes; current boot/package-processing stall under diagnosis | [`0005`](0005-usb-storage-and-networking.md) |
| Networking | partial | FreeBSD/OpenBSD network and WLAN compat layers; dock Ethernet through `usb_ecm`; inherited `usb_rndis`; `ure` vendor interface not shipped; no AP6256 Wi-Fi driver | [`0005`](0005-usb-storage-and-networking.md) |
| Graphics, display and 2D | partial | `framebuffer` driver and accelerant; `app_server` software drawing; debug screen; no VOP/eDP mode setting, backlight, RGA2 or 2D acceleration | [`0006`](0006-graphics-audio-and-media.md), [`0001`](0001-accelerant-model-and-hardware-3d.md) |
| 3D | not implemented | libglvnd `BGLView` over Mesa's Haiku EGL platform; llvmpipe/lavapipe only; no hardware Gallium driver or Mali kernel driver | [`0001`](0001-accelerant-model-and-hardware-3d.md), [`0008`](0008-gpu-kernel-interface.md) (draft) |
| Audio and media | inherited, partial | Haiku `multi_audio`/media kit and inherited HDA/USB audio; dock USB audio works; no ES8316/I2S driver, no VPU/VDEC decode driver | [`0006`](0006-graphics-audio-and-media.md) |
| Build and packaging | implemented, active | RenkuOSPorts is a HaikuPorts fork; arm64 native bootstrap under QEMU; nightly arm64 package repository; image workflows; toolchain images; self-hosted arm64 package runner | D2, D4, D5, D6; [`0007`](0007-build-package-and-release.md) |
| Remote desktop | implemented, early | RenkuRemoteDesktop, MIT, RDP server with app_server screen observation, input forwarding, clipboard and preferences; separate userland project | Its README; not a core OS decision |
| Security and multi-user | not implemented | Multi-user is deferred; encryption and a keystore are wanted sooner; no keystore in the core tree yet | Engineering charter |

## What "implemented" means here

A subsystem is listed as implemented only when:

- the work is committed in the named repository and branch;
- it builds in the project's build system;
- it has a verification result: a CI build/boot, a hardware test recorded in
  the target document or TODO, or both.

A behaviour document, a design note, a branch that does not build, and an
uncommitted working-tree change are not implementation. Temporary bring-up
diagnostics are not architecture: they are expected to be removed before a
subsystem leaves bring-up.

The snapshot excludes the uncommitted changes in the Source working tree at
the time of writing. They may be the next baseline entry, but they are not in
this one.

## Rules for new implementation work

1. **Start from this baseline and the target document.** If the area is marked
   not implemented, the target document tells you what the hardware needs; it
   does not tell you that code exists.
2. **Choose the existing layer before inventing one.** Boot/platform work goes
   in the boot platform; device discovery in device_manager and a bus manager;
   hardware in a driver; protocol compatibility in a compat layer; policy in a
   server or kit; packaging in RenkuOSPorts.
3. **Take the current RenkuOS tree as the authority.** Do not reintroduce a
   Haiku feature merely because upstream has it, and do not build a parallel
   framework beside an existing one without an ADR.
4. **Preserve D1–D6.** Upstream imports are cherry-picks with provenance; new
   code is MIT-compatible; non-MIT imports need the D3 process; release and
   tier policy belongs to PlanAndGovernance.
5. **Record provenance at import time.** SPDX, `Ported-from:` and
   `Ported-from-license:` travel with the code, not in a later audit.
6. **Verify at the level the change deserves.** A driver needs hardware or a
   documented emulator result; a kernel or storage change needs stress and a
   rollback path; a userland change needs the smoke test. "It builds" is not a
   verification statement.
7. **Update this baseline when a subsystem changes state.** A new driver, a
   new platform or a removed fallback is a baseline change, not only a commit.

## Current blockers and next decisions

These are the gaps that most directly constrain new work:

- **Storage stall.** The Pinebook boots from SD and mounts BFS, but a boot or
  package-processing stall remains under diagnosis. The MMC cache maintenance
  fixes are in; the watchdog and monitor threads are now running. This is the
  first blocker.
- **Type-C orientation and role.** USB3 works only with the plug in the
  documented orientation, because no Type-C switch/mux is driven. There is no
  FUSB302 role driver. This constrains dock Ethernet and any future DP alt
  mode.
- **Wi-Fi.** AP6256/BCM4356 over SDIO is not implemented. The existing
  `brcmfmac` is Raspberry Pi/BCM2711-specific. The design note proposes SDIO in
  `designware_mmc` and a Rockchip transport.
- **Display ownership.** The desktop runs on the firmware framebuffer. VOP,
  eDP, backlight and a VOP accelerant are not implemented; the framebuffer and
  debug console are the fallback.
- **Audio.** The ES8316/I2S path has no driver. Dock USB audio works through
  the inherited USB audio stack.
- **Video decode and 2D.** VPU/VDEC and RGA2 have behaviour documents and no
  drivers. Neither is a prerequisite for the 3D work.
- **3D.** Hardware Mali is not implemented. ADR 0001 is the proposed
  architecture direction; ADR 0008 is a draft kernel interface, not a
  ratified decision or a stable platform ABI. The bring-up checklist records
  planning gates, not an approved project plan.
- **Power, thermal and PMIC.** RK808, the charger/fuel gauge and RK3399 thermal
  zones have behaviour documents but no RenkuOS drivers. Board bring-up
  currently pokes the few rails and PHY bits it needs directly.
- **Package identity.** D2 remains open; the build keeps hpkg/packagefs and the
  current package names while that is unresolved.

## Sources consulted

Project repositories and documents:

- `Source/AGENTS.md`, `Source/ReadMe.md`, `Source/UPSTREAM.md`.
- `Source/.github/workflows/pr-gate.yml`, `image.yml`, `nightly.yml`,
  `toolchain.yml`, `lint.yml`.
- `Source/src/system/boot/platform/`, `src/add-ons/kernel/bus_managers/fdt/`,
  `src/add-ons/kernel/busses/`, `src/add-ons/kernel/drivers/`,
  `src/libs/compat/`.
- `RenkuOSPorts/renkuos/README.md`,
  `RenkuOSPorts/renkuos/bootstrap/arm64/README.md`,
  `RenkuOSPorts/.github/workflows/arm64-packages.yml`.
- `PlanAndGovernance/DECISIONS.md`, `engineering-charter.md`,
  `GPL-AUDIT-2026-11-27.md`.
- `RenkuRemoteDesktop/README.md`.
- `TODO.md` in the RenkuOS project root, for the board bring-up log.
- This repository's `targets/pinebook-pro/` documents and ADRs 0001, 0003–0008.
