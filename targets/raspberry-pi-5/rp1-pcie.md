# RP1 PCIe endpoint on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 host, RP1 endpoint)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of `lspci -vvv
  -xxx` (config space), `/proc/iomem`, `/proc/interrupts`, `dmesg`, sysfs
  and the live device tree. A later attempt to read an unrelated AVS regmap
  register froze the board; no raw register data is used here.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. PCIe, RP1, BAR, MSI and
  interrupt-node values only.
- RP1 Peripherals datasheet RP-008370-DS-1 §2.3 and §6 (CC BY-ND 4.0):
  address map, PCIe endpoint configuration registers, MSI-X and IACK.
- `aphor/FreeBSD15-RPi5-modules` `bcm2712_pcie.c` (BSD-2-Clause): BCM2712
  PCIe2 to RP1 interrupt routing and MSI-X IACK.
- Linux mainline `drivers/pci/controller/pcie-brcmstb.c` (GPL-2.0), facts
  only, marked [GPL].
- No public BCM2712 PCIe host-bridge datasheet exists. Source hierarchy:
  [`sources.md`](sources.md).

Related: `platform-overview.md`, `rp1-ethernet.md`, `rp1-usb-xhci.md`,
`rp1-gpio-pinctrl.md`, `rp1-i2c-spi-uart.md`, `bcm2712-clocks-power.md`.

## Hardware overview

RP1 is the Raspberry Pi 5 south bridge. It is a single PCIe 2.0 endpoint
that owns Ethernet, two USB 3 controllers, GPIO and pinctrl, I2C, SPI,
UART, PWM, ADC and PIO, and it reaches the BCM2712 through one of the SoC's
two PCIe root complexes. Its children are not PCI functions: they are
described as a device-tree bus under the endpoint node and are reached
through RP1's memory BAR.

| Property | Observed value |
|---|---|
| Vendor / device | `1de4:0001` (Raspberry Pi Ltd RP1 PCIe 2.0 South Bridge) |
| PCI class | `0x020000` (Ethernet controller) |
| Chip ID | `0x20001927` |
| Link | 5 GT/s, x4, no spread-spectrum clock |
| Root complex | BCM2712 PCIe1, `0x1000120000`, PCI domain 0002 |
| MSI-X | 61 vectors, BAR0, table offset 0, PBA offset `0x2000` |
| Firmware | RP1 firmware `23fca1cd776798b50bd3e640ecb242215778e7f8` |

The class code is misleading; RP1 is a multifunction bridge, not an
Ethernet controller. Software must bind by vendor/device or by device tree,
not by class.

## BAR map

| BAR | CPU address | Size | Attributes | Use |
|---|---|---|---|---|
| BAR0 | `0x1f00410000` | 16 KiB | 32-bit, non-prefetchable | MSI-X vector table and PBA |
| BAR1 | `0x1f00000000` | 4 MiB | 32-bit, non-prefetchable, virtual | Peripheral register window |
| BAR2 | `0x1f00400000` | 64 KiB | 32-bit, non-prefetchable | RP1 SRAM and firmware shared memory |

BAR1 is the only large window. BAR0 is too small for anything but the MSI-X
tables. BAR2 contains the 64 KiB SRAM; its last 256 bytes at offset
`0xff00` are the RP1 firmware shared-memory area.

### Child address translation

RP1 child nodes use RP1-local addresses. For every bound child observed,
the CPU address is:

```
CPU address = RP1 local address + 0x1ac0000000
```

Examples: Ethernet local `0x40100000` → `0x1f00100000`; GPIO local
`0x400d0000` → `0x1f000d0000`; SRAM local `0x40400000` → `0x1f00400000`.
The offset follows from the `ranges` property and `/proc/iomem`, and is an
inference from those two sources.

### Root complex and MSI

| Item | Value |
|---|---|
| Host bridge window | `0x1f00000000`–`0x1ffffffffb` |
| Bridge memory window | `0x1f00000000`–`0x1f004fffff` |
| Config space window | `0x1000130000`–`0x1000130fff` for domain 0002 |
| MSI proxy | `0x1000130000`, `brcm,bcm2712-mip` |
| Root-port IRQ | PCIe PME/AER on GIC SPI 261 |
| Endpoint MSI-X IRQs | Linux IRQs 46–106 |

The BCM2712 root-complex windows, resets and IRQs above come from the Linux
device tree and are `[GPL]` facts; the RP1 endpoint values are from the RP1
datasheet.

The two root complexes each have their own MSI proxy. Domain 0001 uses
`0x1000131000` and domain 0002 uses `0x1000130000`; the values must not be
swapped.

## Initialisation sequence

The following is the order Linux observed. It is a bring-up reference, not a
datasheet sequence.

1. Enable the PCIe1 root complex at `0x1000120000` and release its
   `rescal` and `bridge` resets. The device tree names both resets.
2. Wait for the link. Linux reports `link up, 5.0 GT/s PCIe x4 (!SSC)`.
   The root complex sets `aspm-no-l0s`.
3. Enumerate domain 0002. The endpoint appears at `0002:01:00.0` with
   vendor/device `1de4:0001` and class `0x020000`.
4. Assign BAR0/BAR1/BAR2. Linux reports BAR0 `0x1f00410000` (16 KiB),
   BAR1 `0x1f00000000` (4 MiB) and BAR2 `0x1f00400000` (64 KiB).
5. Read the RP1 chip ID (`0x20001927`). A wrong or absent value means the
   BAR mapping or the link is wrong.
6. Start RP1 firmware through the RP1 mailbox at `0x1f00008000`, using the
   shared-memory area at `0x1f00400000` + `0xff00`. The RP1 mailbox device
   is the supplier of `rp1_firmware` in Linux.
7. Register the RP1 interrupt controller and the child devices. Linux
   creates `rp1_irq_chip` and binds `rp1-clk`, `pinctrl-rp1`, `macb`,
   `dwc3`, `dw_spi_mmio`, `i2c_designware`, `rpi-pwm`, `rp1-adc`,
   `rp1-pio`, `dw_axi_dmac_platform` and `sram`.

The RP1 clock block at `0x1f00018000` is a child of the endpoint; it must be
available before any child that consumes RP1 clocks. The device tree
assigned-clock list is the authority for the expected rates.

BSD reference: `bcm2712_pcie.c` maps `pcie_cfg` at `0x1f00108000`, waits
for the shared GIC SPI 229 (ACPI GSI 261), and re-arms the GEM vector (6)
with the MSI-X `IACK` bit after clearing the GEM interrupt status.
`rp1_pcie2_recon.c` dumps PCIe2 LTSSM and AXI lookup state for bring-up.
Use those as the host-side reference; RP1 datasheet §6 defines the
endpoint and MSI-X registers. If the link is not in L0, do not assign BARs
or probe children.

## Runtime operations

- Config space: normal PCIe configuration reads and writes. RP1 has one
  function; it does not expose the child peripherals as functions.
- Register access: all child registers are in BAR1. A driver maps the
  endpoint BAR and adds `0x1ac0000000` to the RP1-local address, or uses the
  translated address from the device tree.
- PCIe endpoint configuration: `pcie_cfg` at RP1-local `0x40108000`
  (CPU `0x1f00108000`), separate from the `syscfg`/mailbox block at
  `0x40008000`. It exposes the DBI, control, MSI-X configuration and link
  state registers used by management firmware.
- MSI-X: use BAR0. The 61 vectors are the only interrupt path observed;
  legacy INTx is not used.
- MSI-X programming: for each vector, write its `MSIX_CFG_n` entry with
  the destination address, data and function/TC fields, set `IACK_EN` for
  a level source, and unmask the vector. The table itself is in BAR0.
- MSI-X re-arm: vector N's `MSIX_CFG` is at `pcie_cfg + 0x008 + N * 4`.
  Writing bit 2 (`IACK`) re-arms a vector whose interrupt line was masked
  by `IACK_EN`. `INTSTATL` (`0x108`) and `INTSTATH` (`0x10c`) report
  vector assertion. RP1's only true edge-level vectors are the two USB
  host controllers; the rest are level sources and need the IACK sequence
  to avoid a stuck interrupt.
- Interrupt sequence: read `INTSTATL/H`, dispatch the asserted vectors,
  acknowledge the child source, clear the child status, then write the
  vector's `IACK` bit. If the source is still asserted, RP1 raises a new
  MSI; if `IACK` is omitted, the vector can stay masked and the interrupt
  is lost.
- RP1 interrupt controller: children raise RP1-local interrupt lines, which
  are delivered through MSI-X. A driver must acknowledge at the child and
  at the RP1 controller.
- Firmware: the RP1 mailbox and the shared-memory area are the interface to
  RP1 firmware. The firmware version is readable from the `rp1-firmware`
  device.
- SRAM: BAR2 is a 64 KiB SRAM. The last 256 bytes are reserved for the
  firmware shared-memory handshake.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| No `0002:01:00.0` | PCIe1 link never trained, or RP1 held in reset | Re-check resets, link status, power |
| Link up but BAR assignment fails | Root-complex window or BAR sizing problem | Re-read root bridge windows; RP1 needs 4 MiB of memory space |
| Chip ID is not `0x20001927` | BAR mapping wrong, or device is not RP1 | Re-map BARs; do not probe children |
| RP1 firmware never reports a version | Mailbox or shared-memory handshake failed | Reset RP1 through the root complex, then retry |
| MSI-X vector not delivered | Vector not unmasked, or RP1 line not acknowledged | Read RP1 interrupt status before acknowledging at the child |
| MSI-X stuck | Level source still asserted and `IACK` not written | Acknowledge the child, clear it, then write `IACK` |
| LTSSM not in L0 | Link training failed or RP1 held in reset | Check resets, power and the root-complex link state |
| AER error logged | Link-level fault or malformed config access | Treat as fatal until the link retrains |
| BAR assignment conflict | Root bridge window too small or already used | Re-read the bridge windows; RP1 needs 4 MiB |

The failure modes that look like something else: a wrong BAR1 mapping makes
every child read return `0xffffffff` or bus-fault, which looks like missing
hardware; a wrong MSI proxy makes all child interrupts disappear at once.

## Quirks and unknowns

- `quirk (observed)` — RP1 reports PCI class `0x020000` (Ethernet), not a
  bridge class.
- `quirk (observed)` — the usable peripheral window is BAR1 (4 MiB); BAR0 is
  only the 16 KiB MSI-X table and BAR2 is SRAM.
- `quirk (observed)` — the endpoint exposes 61 MSI-X vectors, and Linux
  routes them to a contiguous IRQ range (46–106).
- `bench` — the exact reset and firmware-start timing; Linux's delay values
  were not measured.
- `bench` — whether RP1 requires a specific PCIe ASPM state; Linux sets
  `aspm-no-l0s`.
- `bench` — whether RP1 firmware must be reloaded after a link retrain.

## Test plan

- `lspci -nn` must show `0002:01:00.0` with `1de4:0001`.
- The link must be up at 5 GT/s ×4 and the LTSSM must be in L0.
- The endpoint must report BAR0 16 KiB, BAR1 4 MiB and BAR2 64 KiB at the
  windows in the table.
- The chip ID must read `0x20001927`.
- `/proc/iomem` must show the RP1 window `0x1f00000000`–`0x1f003fffff`, the
  SRAM at `0x1f00400000` and the MSI-X window at `0x1f00410000`.
- `rp1-firmware` must report a firmware version, and the RP1 child devices
  must bind.
- Program at least one MSI-X entry, unmask it, and confirm a child
  interrupt arrives. Clear the child source and write `IACK`; confirm a
  second interrupt can arrive.
- Confirm a vector that is not re-armed does not leave the child
  permanently stuck.
- Power-cycle or reset the link and confirm the endpoint re-enumerates and
  the children rebind.

Failure modes: `lspci` shows the bridge but no endpoint (link down), the
endpoint appears but the chip ID is wrong (BAR mapping), the firmware
never reports (mailbox/shmem), and a child interrupt appears once but never
again (missing `IACK`).

The minimum regression check is a boot that enumerates RP1, reads the chip
ID, starts the firmware and delivers one re-armable child interrupt.

## Open questions

- The RP1 datasheet RP-008370-DS-1 §6 covers the endpoint and MSI-X. It does
  not fully define the firmware mailbox protocol or the link-reset timing.
- The RP1 sysinfo block at `0x40000000` may carry a revision; the chip ID
  is the only identifier confirmed here. Reading the sysinfo revision is a
  bench check.
- The datasheet defines per-vector `IACK_EN` and `IACK`; whether a child
  interrupt also needs its own acknowledgement is a bench check with a
  level source.
- RP1 child recovery across a link retrain or D3 transition is a bench
  test; the public datasheet does not define the child restart sequence.
