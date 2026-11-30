# AP6256 Wi-Fi module on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- RenkuOS `design/sdio-wifi.md` (the board facts collected from the Pinebook
  Pro's Debian install, 2026-11-26).
- Pinebook Pro and RK3399 device trees (GPL-2.0): `sdio0`, `sdio-pwrseq`,
  the RK808 clock output.
- NetBSD current: `sys/dev/sdmmc/if_bwfm_sdio.c` (BSD-2-Clause). The
  Broadcom SDIO IDs and the firmware-name selection for the BCM4345 rev 9.
- AMPAK AP6256 Datasheet, Rev 5.0 (2026-07-24): the two supply rails, the
  WL_REG_ON/BT_REG_ON controls, SDIO_VSEL, the LPO/crystal and the SDIO
  function block sizes.
- Pinebook Pro mainboard schematic v2.1a (2022-04-19, Pine64): the module
  rails and control nets.
- Debian kernel 6.12 on the board, 2026-11-26 (`mmc0:0001`, firmware
  version and firmware file sizes).

Related: `sdio-host-dw-mshc.md`, `wifi-brcmfmac-transport.md`,
`usb-rk3399-power.md` (GPIO conventions); RenkuOS `design/sdio-wifi.md`.

## Hardware overview

The Pinebook Pro's Wi-Fi is an AP6256 module, an SDIO-attached Broadcom
BCM43456 (BCM4345 family, silicon revision 9). It is the board's only
built-in network device.

| Property | Value |
|---|---|
| Host node | `sdio0`, `0xfe310000`, IRQ 64 (GIC SPI) |
| SDIO vendor | `0x02d0` (Broadcom) |
| SDIO device | `0xa9bf` |
| Functions | 0 CCCR, 1 backplane, 2 WLAN; Debian also enumerates function 3 |
| Chip | BCM43456 (BCM4345, revision 9) |
| Bus | 4-bit, `cap-sdio-irq`, non-removable |
| Observed Linux mode | SDR104, 1.8 V, 148.5 MHz |
| Supplies | VBAT = `VCC3V3_SYS` (3.3 V, 1 A peak); VDDIO = `VCC_1V8` (1.8 V) |
| Reset / enable | WL_REG_ON, GPIO0 B2 (line 10), active low |
| VDDIO select | SDIO_VSEL unconnected (1.8 V mode) |
| BT reset | BT_REG_ON, GPIO0 B1 (line 9) |
| Reference clocks | 37.4 MHz crystal, 32.768 kHz LPO |
| Power-on delay | 100 ms |
| Power-off delay | 500 ms |

Bluetooth is a separate UART device on the same module and is out of scope
here.

Debian 13, kernel 6.12.115, 2026-11-26, on this board: `mmc0` runs SDR104 at
148.5 MHz, 4-bit, 1.8 V; the SDIO core exposes functions 1, 2 and 3;
`brcmfmac` binds function 1 and loads firmware `7.45.96` (FWID
`01-99758c86`); the board-specific `.clm_blob` and `txcap_blob` are absent and
the driver continues without them; the Bluetooth patch
`BCM4345C5.pine64,pinebook-pro.hcd` is also absent. GPIO0 B1 (line 9,
`BT_REG_ON`) and GPIO0 B2 (line 10, `WL_REG_ON`) are both high; the RK808
`CLK32KOUT2` bit is set; VDDIO is 1.8 V (`VCC_1V8`) and VBAT is 3.3 V
(`VCC3V3_SYS`).

## Board wiring

The power-sequence and GPIO assignments in this section are from the GPL
device tree **[GPL]**; the AP6256 datasheet and schematic are the independent
references.

The module is powered through a power sequence, not through a `vmmc`
regulator on the SDIO node. The sequence controls the module's
`WL_REG_ON`/reset input and the 32 kHz low-power clock:

- reset input: GPIO0 B2, active low. Deasserted (high) means powered; asserted
  (low) holds the module in reset. The board's pin mux is function 0 (GPIO).
- 32 kHz clock: the RK808's second clock output, named `ext_clock` in the
  power-sequence node. It must be running for the module to complete
  initialization and for firmware to stay up.
- timing: 100 ms after releasing reset before the module is expected on the
  bus; 500 ms after asserting reset before the module is considered off.

The module has two supplies on this board:

- VBAT: `VCC3V3_SYS` through a 0-ohm link (schematic `WIFI_BAT`).
- VDDIO: `VCC_1V8` through a 0-ohm link (schematic `VCC_WL`).

The schematic's U21 is labelled AP6255, while the module fitted to the
running boards reports AP6256/BCM43456. The two modules are pin- and
control-compatible; the net names and rails below are from that U21 section,
and the firmware/IDs come from the running AP6256.

The 1.8 V VDDIO is the SDIO signalling voltage, so the board's `SDIO_VSEL` is
left unconnected, as the datasheet requires for 1.8 V. The SDIO node has no
`vmmc`/`vqmmc` property; the rails are board-level fixed supplies.

The node also has no card-detect GPIO: the module is soldered. The SDIO host
must scan after the power sequence, not wait for a card-detect interrupt.

`WL_REG_ON` (GPIO0 B2) controls the WLAN regulators: high enables them and
takes the WLAN section out of reset, low holds it in reset. `BT_REG_ON`
(GPIO0 B1) controls only the Bluetooth section; the schematic drives it from
that GPIO, so it is not floating, but a driver that touches GPIO0 B1 must
preserve the Bluetooth state.

## Initialisation sequence

1. **Assert reset.** Mux GPIO0 B2 to GPIO and drive it low. If the module was
   already powered, hold reset for 500 ms.
2. **Release reset.** Drive the line high. This is the module's power-on.
3. **Start the 32 kHz clock.** Enable the RK808 clock output named
   `ext_clock`. The module uses it as its low-power clock; without it the
   firmware may load and then fail.
4. **Wait 100 ms.** The device tree's post-power-on delay. Do not issue CMD5
   before it.
5. **Enumerate SDIO.** Send CMD5, then CMD3/CMD7, read the CCCR and the CIS.
   The card should report vendor `0x02d0`, device `0xa9bf`, and the CIS should
   list functions 1 (backplane) and 2 (WLAN). See `sdio-host-dw-mshc.md` for
   the command sequence.
6. **Configure the functions.** Write the function block sizes in their FBRs
   (64 bytes for function 1, 512 for function 2), set the enable bits in the
   CCCR, and wait for the ready bits.
7. **Start the firmware path.** Download the firmware and NVRAM, then start
   the firmware. This is the transport document's subject; the board-specific
   part is choosing the right firmware files.
8. **Bring the interface up.** Only after the firmware reports ready does the
   module expose its network interface.

The module can answer CMD5 with reset released but the 32 kHz clock off
(inferred from the power-sequence design); it then fails later, usually during
firmware download. Treat the clock as part of the power sequence, not an
optional extra.

## Firmware and NVRAM

The board's Debian install carries these files in `/lib/firmware/brcm/`:

| File | Size | Role |
|---|---|---|
| `brcmfmac43456-sdio.pine64,pinebook-pro.bin` | 508907 B | board-specific firmware |
| `brcmfmac43456-sdio.pine64,pinebook-pro.txt` | 2196 B | board-specific NVRAM |
| `brcmfmac43456-sdio.bin` / `.txt` | generic fallback | only if the board files are absent |
| `BCM4345C5.hcd` | 45667 B | Bluetooth firmware for the BCM4345 C5 |

The board-specific `.clm_blob` is **absent** on the observed install; Linux
logs three failed loads and continues. The generic
`brcmfmac43456-sdio.clm_blob` does exist (7163 B), but the driver asks for the
board-suffixed name `brcmfmac43456-sdio.pine64,pinebook-pro.clm_blob` and never
falls back to the generic blob. The `txcap` blob is absent too. Neither is
required for the Wi-Fi link to come up; the cost of the missing CLM data is
regulatory, not connectivity.

The firmware version in use on that install is `7.45.96 (r745790)`,
`FWID 01-99758c86`, on a chip that identifies as `BCM4345/9`.

Running-state observations (2026-11-27):

- The SDIO function table has **three** functions: `mmc0:0001:1` and
  `mmc0:0001:2` are bound to `brcmfmac`; `mmc0:0001:3` (class `0x02`,
  Bluetooth) exists and is unbound because the Bluetooth side is a UART HCI
  transport, not SDIO.
- The SDIO ID is `02d0:a9bf` and the host runs SDR104: 148.5 MHz, 4-bit,
  1.8 V.
- The 32 kHz clock appears in the clock tree as `ext_clock`, a child of
  `xin32k` at 32.768 kHz, enabled; there is no visible intermediate gate
  between it and the power-sequence node.
- The NVRAM file is plain ASCII with CRLF line endings, 2196 bytes, starting
  with an `#AP6256_NVRAM_V1.1` comment. It is not a packed/binary blob.
- `BT_REG_ON` (GPIO0 B1) is requested by the Broadcom Bluetooth driver under
  the consumer name `shutdown` and is driven high, so Bluetooth is powered
  while the UART HCI device exists.

The naming rule is the one the Broadcom SDIO driver uses: the chip family and
silicon revision select the base name (`brcmfmac43456-sdio` for BCM4345 rev
9), and the board-specific NVRAM is preferred over the generic one. NetBSD's
firmware table selects `brcmfmac43456-sdio` for exactly this revision
**[BSD]**. The `.clm_blob` is optional: Linux warns but continues when it is
missing.

The NVRAM is not optional. The wrong NVRAM (or the generic one on a board
that needs the board-specific one) gives a chip that enumerates and then dies
during or after firmware load.

## Runtime operations

- **Reset and recovery.** To recover a wedged module, assert reset for 500 ms,
  release, wait 100 ms, and repeat the SDIO enumeration and firmware load.
  Do not toggle the 32 kHz clock independently of reset; the module expects
  it stable through the sequence.
- **Interrupts.** The module uses the SDIO card interrupt on DAT1; the host
  path is in `sdio-host-dw-mshc.md`. The firmware download and mailbox
  traffic depend on it. Polling is a valid first bring-up fallback.
- **Power management.** The module is kept powered in suspend
  (`keep-power-in-suspend` in the device tree). A suspend implementation must
  not drop the 32 kHz clock or the module rail while the firmware is loaded.
- **Bluetooth.** The Bluetooth side is a separate HCI transport on the same
  module. The observed Debian system has `hci0` powered with a Broadcom
  controller (manufacturer `0x000f`, HCI version 9), address omitted here,
  both rfkill switches unblocked, and the `BCM4345C5.hcd` firmware present.
  `BT_REG_ON` is GPIO0 B1; a Wi-Fi reset sequence that also toggles that GPIO
  will drop Bluetooth.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| no CMD5 answer | reset still asserted, module rail off, or 32 kHz clock off | GPIO0 B2 level, rail, `ext_clock` |
| CMD5 answers, function never ready | too early after reset, or clock off | 100 ms delay, `ext_clock` |
| firmware download fails early | wrong firmware file, wrong block size, or SDIO interrupt lost | file name, FBR block size, interrupt path |
| firmware loads then the interface dies | wrong NVRAM, or the 32 kHz clock stopped | NVRAM file, `ext_clock` |
| enumerates at 4-bit but transfers fail | bus-width handshake or 1.8 V signalling | CCCR bus-width register, host `CTYPE`, voltage |
| works at 25 MHz, fails at SDR104 | no 1.8 V switch or no sample-phase tuning | CMD11 path, PHY phases |

A module that enumerates and then dies is usually an NVRAM or clock problem,
not a command-path problem.

## Quirks and unknowns

- **quirk (observed):** the module enumerates without a card-detect line; the
  power sequence is the only insertion signal.
- **quirk (observed):** Linux runs the module at 1.8 V and SDR104, so the
  CMD11 voltage switch and the 148.5 MHz signal path work on this board.
- **quirk (schematic):** VBAT is the 3.3 V system rail and VDDIO is the 1.8 V
  rail; the module does not run at 3.3 V I/O on this board without rework.
- **unknown:** the exact 32 kHz path: the schematic shows `RTC_CLKO_WIFI` from
  the RK808, but whether a PMUCRU gate is in the path has not been traced.
- **unknown:** the exact reset pulse the module requires. The 500 ms figure is
  the power-off delay from the device tree, not a measured minimum.
- **unknown:** whether `BT_REG_ON` (GPIO0 B1) is left high by the firmware; a
  driver must not drive it low unless Bluetooth should be held in reset.

## Test plan

1. **Enumeration.** After the power sequence, CMD5 returns vendor `0x02d0`,
   device `0xa9bf`, and the CIS reports the Broadcom manufacturer and
   functions 1 and 2.
2. **Function ready.** Write the FBR block sizes, enable function 1 and
   function 2, and read the ready bits until set.
3. **Firmware.** Download the board-specific `.bin` and `.txt` and start the
   firmware. Success: the firmware reports its version and the module stops
   requesting more download data.
4. **Interface.** The module exposes a network interface; a scan returns
   access points. A WPA2 join is the acceptance test for the whole stack.
5. **Reset recovery.** Assert reset, release, and repeat steps 1-3. Success:
   the same firmware version and a working interface. This catches a stale
   reset or clock state.
6. **Regression minimum.** Power sequence, CMD5, CIS IDs, function enable,
   firmware load and a scan. That covers the board wiring, the SDIO command
   path, the firmware choice and the interrupt/credit path.

## Open questions

1. Is the 32 kHz clock gated anywhere between the RK808 and the module? The
   clock tree shows `ext_clock` as an enabled 32.768 kHz child of `xin32k`
   with no intermediate gate, so the path is ungated on this board; the
   schematic net `RTC_CLKO_WIFI` is the same clock.
2. ~~Does the firmware leave `BT_REG_ON` (GPIO0 B1) high?~~ Closed: under
   Debian it is held high by the Broadcom Bluetooth driver (`shutdown`
   consumer). A Wi-Fi driver must not drive it low.
3. What is the measured minimum reset pulse and post-release delay? The device
   tree uses 500 ms power-off and 100 ms post-power-on; those are configured
   values, not measurements.
4. Does the module need the `.clm_blob` for a regulatory-domain-correct scan?
   The board-suffixed blob is missing; the generic blob exists but is not
   loaded because of the name. Wi-Fi comes up without it, so it is optional for
   connectivity and only affects regulatory limits.
