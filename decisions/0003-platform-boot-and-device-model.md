# 0003 — Platform, boot and device model

Status: accepted
Date: 2026-11-28
Scope: RenkuOS platform support: x86_64, ARM64/Pinebook Pro, boot handover,
FDT/ACPI discovery and the device manager
Related: [`0002`](0002-project-implementation-baseline.md),
[`0005`](0005-usb-storage-and-networking.md),
[`0007`](0007-build-package-and-release.md),
[`usb-dwc3-host.md`](../targets/pinebook-pro/usb-dwc3-host.md),
[`usb-ehci-ohci-fdt.md`](../targets/pinebook-pro/usb-ehci-ohci-fdt.md),
[`boot-chain.md`](../targets/pinebook-pro/boot-chain.md)

## Context

RenkuOS inherits Haiku's platform split: a small boot platform hands the
kernel a boot-info structure, the kernel starts the device manager, and the
device manager attaches bus managers and drivers. x86 uses BIOS/EFI, ACPI and
PCI. The Pinebook Pro is an ARM64 UEFI machine whose firmware is U-Boot; its
devices are described by a device tree, not by ACPI or PCI.

The board bring-up added the ARM64 path without replacing the x86 one. The
question this record settles is where new platform work belongs, and which
parts of the current ARM64 path are architecture rather than bring-up debt.

## Decision

### 1. Use the existing boot platforms; do not write a Pinebook-specific loader

- x86_64 keeps the inherited BIOS/EFI, ACPI and PCI path.
- ARM64 uses the EFI loader, with the U-Boot boot script when the firmware is
  U-Boot. The script finds the image instead of trusting the shell variables
  U-Boot does not export to a sourced script, and it uses the partition U-Boot
  scanned.
- The loader passes the board DTB to the kernel. The kernel copies the FDT
  into its own heap and exposes it to userland and the bus manager.
- A new board should extend this path, not add a second boot protocol.

### 2. FDT is a bus manager alongside ACPI, not a replacement for it

- The FDT bus manager is the discovery mechanism for ARM64 boards. It supports
  `#address-cells`, `#size-cells`, multiple `compatible` strings, and the
  Rockchip four-cell GIC interrupt specifier (type, number, flags, CPU mask).
- The EFI loader and the kernel FDT code both accept the four-cell form. The
  CPU mask is ignored because the kernel uses the GIC's own routing.
- ACPI remains the x86 discovery path. The two coexist; a driver may have both
  an ACPI and an FDT attach path, but it must not assume one implies the other.

### 3. FDT-described devices reach the existing driver model

- FDT nodes that do not carry a PCI-style type/subtype are offered through the
  device manager's generic path list. That list already reached MMC; it now
  also reaches USB, so a memory-mapped xHCI/EHCI/OHCI or DWC3 controller can
  attach.
- Drivers claim nodes by `compatible`, derive a synthetic `pci_info` from the
  `reg` and `interrupt` properties, and skip the PCI-only paths (command
  register, MSI, BIOS legacy handover, PCI config space).
- The DWC3 register window is mapped over 32 KiB, not the 4 KiB in the DT `reg`
  entry, because the xHCI runtime and doorbell registers follow the core.
- The device manager remains the single owner of device nodes and driver
  binding. A driver does not scan the tree itself.

### 4. Board bring-up lives in drivers until a proper platform driver exists

The Pinebook needs USB VBUS rails, USB2 PHY suspend bits and DWC3 host-mode
setup before its ports work. The firmware configures these for its own use and
resets them at handover. RenkuOS has no RK3399 regulator, PHY or clock driver
yet, so the USB drivers perform the minimum bring-up directly.

This is accepted as provisional, not as the final architecture:

- the code is shared in `usb_fdt.h`, not copied into each controller;
- the Type-C VBUS rail stays off by default because the FUSB302 role
  controller owns it; a driver setting can override it for a bus-powered dock;
- the work is expected to move into proper regulator, PHY and clock drivers
  when those exist;
- the same rule applies to the Type-C PHY: the USB3 bring-up is a board-level
  sequence until a Type-C/PHY driver owns it.

### 5. Debug console and boot watchdog are part of bring-up

- The framebuffer console and on-screen debug output are the only useful
  evidence when the kernel stalls before userland and syslog.
- The boot watchdog panics if userland has not started within a configurable
  timeout, and prints the boot stage and the thread on each CPU.
- These are debugging mechanisms, not release features. The on-screen debug
  setting and the extra register logging are temporary and must be removed or
  made opt-in before a release image.

## Implemented evidence

| Piece | Where | Evidence |
|---|---|---|
| ARM64 EFI loader and four-cell interrupts | `Source/src/system/boot/platform/efi/arch/arm64/`, `09e63727f2` | arm64 image builds; loader no longer panics on the Pinebook DTB |
| U-Boot boot script | `Source/src/system/boot/platform/u-boot/`, `695fd16028`, `b367c07bca`, `d92c5dabb1` | `boot.scr` on the FAT partition; SD boot on hardware |
| FDT bus manager | `Source/src/add-ons/kernel/bus_managers/fdt/`, `878cfdbb05` | FDT nodes enumerate; four-cell GIC accepted |
| Generic USB/MMC nodes | `Source/src/add-ons/kernel/busses/`, `4f625cc282` | DWC3 and designware_mmc attach from FDT |
| xHCI/EHCI/OHCI FDT attach | `Source/src/add-ons/kernel/busses/usb/`, `c1bcc0164e`, `009bad6f7a` | internal keyboard/touchpad and USB storage on hardware |
| Debug console and boot watchdog | framebuffer/console code, `23208f34f7`, `8b13619b60` | on-screen log on the panel; watchdog thread runs after `8c44174f69` |

## Alternatives considered

| Alternative | Why it was not chosen |
|---|---|
| Pinebook-specific bootloader or board port | Duplicates the EFI loader and U-Boot flow, and diverges from every other ARM64 board. The existing platform path needed a boot script and interrupt-cell support, not a new loader. |
| ACPI on ARM64 for the Pinebook | The board's firmware supplies a device tree, not ACPI. Emulating ACPI would be a larger project than the FDT path and would not match the hardware description. |
| A second device manager for FDT | The existing device manager already has bus managers, generic nodes and driver binding. Extending it keeps one device tree and one binding model. |
| Permanent board code in USB drivers | Accepted only as bring-up debt. A proper regulator/PHY/clock driver is the target; until then, shared helpers keep the debt visible and contained. |
| Debug output as a release feature | The on-screen log changes timing and is not a supported user feature. It stays a bring-up tool. |

## Consequences and risks

- The ARM64 path is firmware-dependent: U-Boot variables, the DTB the loader
  receives, and the state firmware leaves clocks and PHYs in all matter. The
  bring-up logs record the state rather than assuming it.
- FDT and ACPI are both live. A driver with both paths needs tests on both;
  a change to generic node handling can affect x86 PCI enumeration.
- Board bring-up in drivers will be moved when the platform drivers exist.
  New code should not add more direct SoC pokes without an ADR.
- Device-tree files need per-file licence checks; many Rockchip files are
  dual-licensed but not all.
- The debug console and watchdog add code to the kernel. They are small, but
  they must not become an excuse to skip syslog and userland diagnostics.

## Test plan

- x86_64: per-PR build and QEMU boot (`pr-gate.yml`); no regression in ACPI/PCI
  enumeration.
- ARM64 image: QEMU boot check (`image.yml`) and Pinebook boot from SD.
- FDT: enumerate the RK3399 GIC, USB and MMC nodes; check a four-cell interrupt
  does not panic; check a node without a type/subtype reaches the generic list.
- Boot script: SD, USB and eMMC scan order; a missing image produces a clear
  message rather than an early exit.
- Debug: trigger a deliberate stall and confirm the watchdog names the boot
  stage and the running threads; remove the trigger afterwards.
- Regression: x86 boots with no FDT present; ARM64 boots with the framebuffer
  fallback when the GPU/display driver is absent.

## Open questions

1. When do the provisional USB PHY/regulator pokes move into proper drivers,
   and which driver owns the Type-C PHY: USB, Type-C, or a shared PHY driver?
2. Should the EFI loader or the kernel own the final DTB fixups for boards
   whose firmware supplies an incomplete tree?
3. How should a board describe a device that is reachable through both an FDT
   node and a PCI bus (for example a PCIe controller with a child bridge)?
4. Which debug-console and watchdog settings remain available in release
   images, and which are build-time only?
5. How is the device-tree licence recorded when a board port carries a DTB
   derived from a dual-licensed vendor tree?
