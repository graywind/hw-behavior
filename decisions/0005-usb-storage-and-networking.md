# 0005 — USB, storage and networking bring-up

Status: accepted
Date: 2026-11-28
Scope: Pinebook Pro USB host, Type-C, dock devices, MMC/SD storage and network
interfaces; the generic USB/input/storage layers they use
Related: [`0003`](0003-platform-boot-and-device-model.md),
[`0004`](0004-driver-provenance-and-compat-layers.md),
[`0002`](0002-project-implementation-baseline.md),
[`usb-dwc3-host.md`](../targets/pinebook-pro/usb-dwc3-host.md),
[`usb-rk3399-phy.md`](../targets/pinebook-pro/usb-rk3399-phy.md),
[`usb-rk3399-power.md`](../targets/pinebook-pro/usb-rk3399-power.md),
[`usb-c-phy-rk3399.md`](../targets/pinebook-pro/usb-c-phy-rk3399.md),
[`usb-c-mux-orientation.md`](../targets/pinebook-pro/usb-c-mux-orientation.md),
[`usb-c-dock.md`](../targets/pinebook-pro/usb-c-dock.md),
[`mmc-dw-mshc-rk3399.md`](../targets/pinebook-pro/mmc-dw-mshc-rk3399.md),
[`wifi-ap6256.md`](../targets/pinebook-pro/wifi-ap6256.md)

## Context

The Pinebook Pro needs USB before it can boot from its own ports or use the
official dock. The board exposes two DWC3/xHCI controllers and two EHCI/OHCI
pairs; the firmware configures their PHYs, clocks and rails for its own use and
resets much of that at handover. The dock adds a SuperSpeed hub, an RTL8153
Ethernet adapter and a USB SD reader. The internal eMMC/SD controller is a
Rockchip DesignWare MMC block, and the built-in Wi-Fi is an AP6256 on SDIO.

This record fixes the division between generic driver work, board bring-up and
the compat layers, and records which parts of the dock path are still
constrained by missing Type-C or SDIO support.

## Decision

### 1. USB host controllers attach from FDT; board bring-up is shared, not copied

- xHCI, EHCI and OHCI claim `compatible` nodes, derive a synthetic `pci_info`
  from `reg` and `interrupt`, and skip the PCI-only paths.
- All three share the helpers in `usb_fdt.h`. The DWC3/xHCI path maps 32 KiB
  of the wrapper, because the DT `reg` entry does not cover the runtime and
  doorbell registers.
- The board bring-up in the same helper turns on the always-on VBUS rails,
  releases the USB2 PHY suspend bits, puts DWC3 in host mode, and configures the
  PHY interfaces. It is provisional until proper regulator/PHY/clock drivers
  exist; see ADR 0003.
- The Type-C VBUS rail (GPIO1 A3) is controlled by the FUSB302 role controller,
  which the kernel does not drive. It stays off by default so the laptop does
  not become a second power source when a self-powered dock is attached. The
  `usb_type_c_vbus` kernel setting exists for a bus-powered dock.
- The DWC3 UTMI width and turnaround fields are left as firmware set them.
  Overriding them with the device tree's `utmi_wide` values preceded the first
  dock bulk-transfer CRC errors; preserving them carried a USB2 stick for days.

### 2. Type-C USB3 is a PHY bring-up, not a role/mux implementation

- `usb_rk3399_tcphy.h` brings up the Type-C PHY's USB3 half. The sequence and
  register values are ported from NetBSD `rk_tcphy.c` (BSD-2), with the RK3399
  clock/reset/power-domain facts from the behaviour documents.
- The USB3 half requires the DP half of the common block and the spare lanes to
  be configured too; the PHY does not report ready with only USB3 configured.
- The driver powers PD_TCPD0, enables the PHY clocks, selects the reference
  clock, handles the CRU reset and gate registers, programs the PLL and lanes,
  waits for the PMA ready bit, and releases the pipe.
- The DWC3 pipe is brought up before the PHY, matching the order the BSD and
  Linux stacks use.
- MMIO writes between the PHY, CRU and GRF are ordered with `dsb sy`; arm64
  does not order posted writes across devices.
- There is no Type-C role/CC driver, no FUSB302 driver and no orientation
  switch/mux. USB3 therefore works only in the documented pin assignment
  (D/F), which is one plug orientation. USB2 and PD work in either orientation.
- The Type-C PHY core clock is chosen from the measured CPLL/GPLL rates to land
  closest to 50 MHz, rather than assuming an 800 MHz CPLL. CPLL itself is not
  changed because it feeds other clocks.

### 3. MMC uses the native DesignWare driver, with explicit non-coherent DMA handling

- `designware_mmc` claims the Rockchip `dw-mshc` compatible strings. The
  controller divides the card clock by `2 * (CLKDIV + 1)`; the driver programs
  `CLKDIV = ceil(ciu / 2F) - 1`.
- It programs the maximum response and data timeouts, resets the IDMAC and
  polls `BMOD.SWR`, resets the DMA engine with the FIFO before each transfer,
  and uses a chained IDMAC descriptor ring.
- The SoC's IDMAC does not snoop the CPU caches. The driver cleans the
  descriptor chain to the point of coherency and cleans/invalidates the data
  vectors.
- Cache maintenance runs through `vm_get_physical_page()` so it reaches the
  buffer's real cacheable mapping. A temporary `map_physical_memory()` alias is
  uncached and does not reliably reach those lines.
- Reads invalidate the destination again after the transfer completes. A CPU
  access during the IDMAC write can refill the lines the pre-transfer
  invalidate dropped, and the CPU then keeps stale contents.
- A transfer monitor logs the transfer that stays outstanding. The watchdog,
  heartbeat and monitor threads are resumed explicitly; `spawn_kernel_thread()`
  returns a suspended thread.

### 4. The dock's Ethernet and SD reader use existing drivers; Wi-Fi does not

- **Ethernet.** The dock's RTL8153B exposes its network function as CDC-ECM;
  the inherited **`usb_ecm`** driver carries it. The FreeBSD 12.0 `ure` import
  (BSD-2) binds only the vendor-specific interface: it attaches and links at
  1 Gbps, but its DHCP DISCOVERs are never answered, even with `usb_ecm`
  removed. `ure` is therefore not the dock's data path and is not shipped in
  the current image; it stays in the tree for vendor-only RTL8152/RTL8153
  dongles. The rebuilt test image `51a0ca22…` restores `usb_ecm` and removes
  `ure` from the minimum image.
- **SD reader.** The dock's Genesys reader is a USB2 bulk-only SCSI device. The
  inherited `usb_disk` driver matches it; no new driver is needed. It works in
  either plug orientation.
- **Wi-Fi.** The AP6256/BCM4356 is on SDIO and is not implemented.
  `designware_mmc` explicitly returns `B_UNSUPPORTED` for
  `SDIO_IO_SEND_OP_COND`, and there is no SDIO bus/function layer. The existing
  `brcmfmac` driver is Raspberry Pi/BCM2711-specific: ACPI `BCM2847`, Pi
  firmware calls and the Arasan host controller. It is not a Pinebook driver.
  The design note proposes SDIO support in `designware_mmc`, a small function
  interface, and a Rockchip transport for the `brcmfmac` protocol core.
- **Input.** The internal keyboard and touchpad use the inherited USB HID and
  input_server paths. They work on hardware and are a regression test for the
  USB host stack.

## Implemented evidence

| Piece | Where | Evidence |
|---|---|---|
| FDT xHCI/EHCI/OHCI attach | `Source/src/add-ons/kernel/busses/usb/`, `c1bcc0164e`, `009bad6f7a` | USB keyboard/touchpad and USB storage on the Pinebook |
| DWC3 host setup and VBUS/PHY bring-up | `usb_fdt.h`, `7fed8dba0b`, `21ee7325c0` | both ports powered; dock hub tree enumerates |
| Type-C PHY USB3 | `usb_rk3399_tcphy.h`, `f958733660` … `bc6455b308` | SuperSpeed hub and RTL8153 enumerate in the working orientation |
| Dock Ethernet | inherited `usb_ecm` | RTL8153B CDC-ECM function; links at 1 Gbps; image `51a0ca22…` (2026-11-28) ships `usb_ecm` |
| `ure` vendor interface | `Source/src/add-ons/kernel/drivers/network/ether/ure/`, `34b8644048`, `40db5d0005`, `28e66dcf8f`, `c9f1047f3b` | builds and binds the vendor-specific interface; not the dock's data path; not shipped |
| Dock SD reader | inherited `usb_disk` | reader enumerates; its card's GPT was read on the clean boot; sustained copy is still under test |
| MMC bring-up | `Source/src/add-ons/kernel/busses/mmc/designware/`, `2a48f8dc86`, `30c72b360b`, `27eb095977` | SD root mounts; first clean hardware boot after the cache fixes |
| Stall diagnostics | `20b6367bf4`, `bedc53162f`, `8c44174f69` | monitor/heartbeat/watchdog threads run; stall still under diagnosis |

## Alternatives considered

| Alternative | Why it was not chosen |
|---|---|
| Port Linux DWC3/USB2 PHY/Type-C PHY directly | GPL-2.0. The PHY sequence came from NetBSD BSD-2; the DWC3 setup is written from the behaviour documents and the DWC3 register interface. |
| Put Type-C role/mux support in the USB driver now | The board has no FUSB302 driver or Type-C switch. A role/mux implementation is a separate driver plus device-tree wiring; the current decision accepts one orientation until that exists. |
| Drive the Type-C VBUS rail unconditionally | The FUSB302 owns the rail. Driving it makes the laptop a second source when the dock is self-powered. The default is off, with a setting for a bus-powered dock. |
| Use a Linux or BSD MMC driver | The DesignWare MMC block is small enough to drive natively, and the RK3399's non-coherent IDMAC needs explicit cache handling. The native driver keeps that visible. |
| Use `brcmfmac` as-is for the Pinebook | It is tied to ACPI `BCM2847`, Pi firmware and the Arasan controller. The protocol core is reusable; the transport is not. |
| Use `ure` for the dock | It binds only the vendor-specific interface; the dock's network function is CDC-ECM, and `ure`'s DHCP DISCOVERs never get a reply. `usb_ecm` is the correct driver. Keep `ure` only for vendor-only RTL8152/RTL8153 dongles. |

## Consequences and risks

- **Orientation.** Dock Ethernet works only in the orientation where USB3
  trains. USB2 devices and the SD reader work either way. A Type-C mux/role
  driver would remove the constraint and is a prerequisite for DP alt mode.
- **Storage is not yet stable.** The SD read corruption was fixed by the
  post-read invalidate, but a boot/package-processing stall remains. The
  monitor/watchdog instrumentation is still in the tree and must be removed
  once the cause is known.
- **No Wi-Fi.** The board's only built-in network is unavailable. Dock Ethernet
  through `usb_ecm` is the working network path. The SDIO work is a separate
  project.
- **Bring-up debt.** USB and Type-C power/clock/PHY code lives in the USB
  drivers. It must move into proper drivers before it becomes permanent.
- **Non-coherent DMA.** Every new DMA-capable driver on this SoC must handle
  cache maintenance; the MMC and xHCI bugs are the evidence.
- **Dock dependence.** The Ethernet and SD path assumes the official dock. A
  different dock may have a different hub/PHY topology and must be tested.

## Test plan

- **USB enumeration:** boot with a USB stick on a USB-A port and with the dock
  on the Type-C port; check both DWC3 controllers, both EHCI/OHCI pairs, the
  hub tree and HID input.
- **Type-C:** test both plug orientations. USB2 and the SD reader must work in
  both; USB3/Ethernet is expected only in the working orientation until a mux
  exists.
- **Ethernet:** `usb_ecm` binds the dock's CDC-ECM function; link at 1 Gbps;
  sustained transfer and SSH session. Confirm `ure` is absent from the image
  and that the vendor interface is not claimed as the network interface.
- **SD reader:** enumerate, read a card, copy a file, and check both
  orientations.
- **Storage:** boot from SD, mount BFS, run a package operation and a
  `checkfs`; the current pass condition is no `Bad data`, no BFS inode error and
  no stall.
- **Non-coherent DMA:** stress reads and writes; compare a checksum of a file
  read on the board with the same file read in QEMU.
- **Wi-Fi:** not testable until the SDIO layer exists; the design note has the
  enumeration and firmware-download tests.
- **Regression:** boot with the dock absent; USB-A ports, keyboard and
  touchpad still work; the Type-C VBUS rail stays off by default.

## Open questions

1. Which driver owns the Type-C PHY and the role/mux: USB, a dedicated Type-C
   driver, or a shared PHY driver?
2. What is the minimal FUSB302 role driver needed to make orientation automatic
   without turning the laptop into a second power source?
3. Is the MMC stall a controller state, a cache-maintenance gap, or a
   packagefs/userland interaction? The current diagnostics are temporary.
4. Which SDIO design is accepted: SDIO in `designware_mmc`, a new bus manager,
   or a Rockchip transport inside `brcmfmac`? The design note recommends the
   first.
5. Should the dock's Ethernet and reader be part of the base image or an
   optional driver package?
6. What is the release criterion for removing the USB/MMC bring-up logging and
   the on-screen debug output?
7. Should `ure` remain in the tree and build for vendor-only RTL8152/RTL8153
   dongles, or be removed until one is actually tested?
