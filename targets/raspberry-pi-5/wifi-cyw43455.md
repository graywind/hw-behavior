# CYW43455 Wi-Fi and Bluetooth on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (CYW43455 on SDIO + UART)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of `dmesg`,
  `/sys/class/ieee80211`, `/sys/bus/sdio`, `/sys/class/bluetooth`,
  `/sys/kernel/debug/mmc1`, sysfs and the live device tree.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. SDIO, UART, GPIO and
  regulator values only.
- CYW43455 datasheet, Cypress/Infineon 002-15051 Rev. *O (public; facts
  used, not redistributed): §2 and DC specifications for supplies, §7.4 and
  §8.5 for the HCI UART, §8.3 for GPIO, §9.1 and §9.2 for SDIO v3.0.
- The board runs `mmc1` in DDR50 at 50 MHz, 1.8 V; SDR104 is a device
  capability, not the board's selected mode.
- `aphor/FreeBSD15-RPi5-modules` `cyw43455*.c`, `doc/cyw43455.md` and
  `doc/INTEGRATION_GUIDE.md` (repository BSD-3-Clause; no per-file SPDX on
  the `cyw43455` files): F1/F2 layout, firmware/NVRAM, backplane clocks and
  KSO. The `cyw43455` files lack per-file SPDX identifiers, so only their
  facts are used here; their provenance review is still pending.
- The firmware and NVRAM blobs are proprietary and are not included.
- Source hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `bcm2712-sd-sdio.md`,
`rp1-gpio-pinctrl.md`, `bcm2712-clocks-power.md`.

## Hardware overview

The Pi 5 carries a CYW43455 combo module. Wi-Fi is on the BCM2712 SDIO
controller `mmc1`; Bluetooth is on the BCM2712 Broadcom 7271 UART at
`0x107d50c000`. Power and enable are controlled by two BCM2712 GPIOs.

| Property | Value |
|---|---|
| SDIO vendor | `0x02d0` (Broadcom) |
| SDIO device | `0x4345` |
| SDIO revision | 0.0 |
| SDIO functions | 3 |
| SDIO class | 0x00 |
| SDIO host interface | SDIO v3.0, 1-bit or 4-bit; default 25 MHz at 3.3 V, DDR50 50 MHz at 1.8 V, SDR104 208 MHz capable |
| Supply | VBAT 3.0–5.25 V, VIO 1.8–3.3 V |
| GPIOs | 15 |
| OTP | 768 bytes |
| Wi-Fi firmware | `brcm/brcmfmac43455-sdio`, BCM4345/6 |
| Firmware version | 7.45.265 (Aug 29 2023), FWID `01-b677b91b` |
| Bluetooth chip | BCM4345C0 |
| Bluetooth patch | `brcm/BCM4345C0.raspberrypi,5-model-b.hcd` |
| Bluetooth transport | `0x107d50c000`, 96 MHz input, 3 Mb/s maximum |

The SDIO, UART, GPIO and regulator values above that come from the GPL device
tree are **[GPL]**; the CYW43455 datasheet and BSD driver are the independent
references.

The module's addresses are derived from OTP and are not recorded here.

## SDIO interface

The module exposes the standard SDIO function layout behind its CCCR:

| Function | Block size | Use |
|---|---|---|
| F0 | — | CCCR, standard SDIO control |
| F1 | 64 bytes | Backplane access: registers, RAM and EROM |
| F2 | 64 bytes during boot, 512 after firmware handshake | WLAN packet DMA (SDPCM frames) |
| F3 | — | Bluetooth signalling on some SKUs; not used here |

F1 uses a sliding 32 KiB window. The host writes the backplane address into
F1 registers `0x1000A`/`0x1000B`/`0x1000C` (low/mid/high), then accesses F1
offsets `0x00000`–`0x07FFF`. F2 transfers use a fixed FIFO base (`0x8000`
in the reference driver) and do not increment the address.

The backplane clock control is F1 register `0x1000E` (`CHIPCLKCSR`):
`ALP_REQ`, `HT_REQ`, `ALP_AVAIL`, `HT_AVAIL`, `FORCE_ALP` and `FORCE_HT`.
The backplane must be in the requested clock state before F1 register or
RAM access. The chip also implements keep-SDIO-on (KSO): while KSO is
clear, the backplane is gated and F1 accesses fail.

## Firmware and NVRAM

- WLAN firmware is `brcmfmac43455-sdio.bin`; the driver reported version
  7.45.265.
- The board-specific firmware files on the captured image are
  `brcmfmac43455-sdio.raspberrypi,5-model-b.bin`,
  `brcmfmac43455-sdio.raspberrypi,5-model-b.txt` (NVRAM) and
  `brcmfmac43455-sdio.raspberrypi,5-model-b.clm_blob`; the generic
  `brcmfmac43455-sdio.txt` is also present.
- NVRAM is a small text file (about 1.7 KiB on the reference image) written
  to the top of the chip's TCM at `ram_base + ram_size - nvram_len - 4`,
  with a trailing inverted-length word so the firmware can find it. The
  NVRAM contents pin board-specific radio parameters.
- The optional `txcap_blob` is absent on this image and its absence is not
  fatal.
- The Bluetooth patch is `brcm/BCM4345C0.raspberrypi,5-model-b.hcd`. The
  device tree sets `max-speed = 3000000`; the actual negotiated HCI rate is
  not logged.
- Firmware and NVRAM files are proprietary and are not part of this
  repository.

## Power and enable

| Signal | Controller | Line | Behaviour |
|---|---|---|---|
| `WL_ON` | BCM2712 bank 0 | 28 | Drives `wl-on-regulator`, 3.3 V, 150 ms startup |
| `BT_ON` | BCM2712 bank 0 | 29 | Bluetooth shutdown, active high |
| BT UART | BCM2712 bank 0 | 24–27 | RTS, CTS, TXD, RXD to the module |

`wl-on-regulator` is the `vmmc` supply for `mmc1`. The 150 ms startup delay
is part of the regulator description and must be observed before the SDIO
bus is used.

## Initialisation sequence

The sequence below follows the BSD `cyw43455` driver, the CYW43455
datasheet and the observed Linux bring-up.

1. **Power the module.** Drive `WL_ON` (BCM2712 GPIO 28) high, enable the
   3.3 V `wl-on-regulator`, and wait the 150 ms startup delay.
2. **Enumerate SDIO.** `mmc1` resets and reports vendor `0x02d0`, device
   `0x4345`, three functions. Enable F1 with a 64-byte block size. Keep F2
   at 64 bytes during firmware download; it moves to 512 bytes after the
   handshake.
3. **Open the backplane.** Write the 32 KiB page address to F1
   `SBADDRLOW/MID/HIGH` (`0x1000A/B/C`), then access F1 offsets
   `0x00000`–`0x07FFF`.
4. **Bring up the backplane clocks.** In `CHIPCLKCSR` (`0x1000E`), set
   `ALP_REQ` and poll `ALP_AVAIL`. For firmware download also set
   `HT_REQ` and `FORCE_HT`, and poll `HT_AVAIL`. Backplane register access
   needs at least ALP; the CR4 needs HT.
5. **Wake KSO.** Set `KSO=1` in `SLEEPCSR`; the write is fire-and-forget.
   Poll for `KSO=1 && DEVON=1` with a 50 µs delay, up to about 110 tries.
   Early reads may return EIO; that is expected until DEVON appears.
6. **Reset the cores.** Halt CR4 by setting `CPUHALT`, then assert
   `RESET_CTL`. Put D11 in passive state with `PHYRESET | PHYCLOCKEN`, then
   leave only `PHYCLOCKEN`. This is the equivalent of Linux
   `set_passive`.
7. **Download firmware and NVRAM.** Write `brcmfmac43455-sdio.bin` into
   the CR4 TCM. Write the NVRAM to the top of TCM at
   `ram_base + ram_size - nvram_len - 4`, followed by an inverted-length
   word. Load the CLM blob with the chunked `clmload` IOVAR and verify
   `clmload_status`. The Pi 5 firmware package ships a CLM blob
   (about 2.6 KB); it is required for `escan`.
8. **Release the ARM and wait for firmware.** Release the ARM, then wait
   for `TOHOSTMAILBOXDATA & HMB_DATA_FWREADY` (bit 3). Do **not** accept
   the stale `DEVREADY` (bit 1) value left by a previous run; a reload can
   otherwise send IOVARs before the new firmware is ready. Cold boot takes
   about 65 ms, reload about 45 ms.
9. **Enable F2 and interrupts.** Move F2 to a 512-byte block. Set
   `HOSTINTMASK = I_HMB_SW_MASK | I_CHIPACTIVE`. Keep the INTSTATUS gate
   that requires one of `I_HMB_SW_MASK` or `I_XMTDATA_AVAIL` before reading
   F2; reading an empty F2 FIFO can corrupt the SDIO CAM queue.
10. **Initialise the firmware.** Read `cur_etheraddr`, `C_GET_REVINFO`,
    `ver`, set `mpc=1`, and subscribe to `E_IF` in `event_msgs`.
11. **Bring the interface up.** Issue `BRCMF_C_UP`, set the scan dwell
    timings, set power management, disable roaming and set `SET_INFRA` for
    STA mode, configure ARP/ND offload, and set `FAKEFRAG`. Do not issue
    `WLC_DOWN` for a STA interface; it is not part of the Linux or BSD STA
    path.
12. **Start Bluetooth.** Drive `BT_ON` (BCM2712 GPIO 29) high, open the
    7271 UART at 96 MHz input and up to 3 Mb/s with hardware flow control,
    load `BCM4345C0.raspberrypi,5-model-b.hcd`, and wait for `hci0`.

## Runtime operations

**F2 frame format.** Every F2 frame starts with the SDPCM header:

| Offset | Field | Meaning |
|---|---|---|
| 0 | `len` | Total frame length, little-endian |
| 2 | `len_inv` | Bitwise inverse of `len` |
| 4 | `seq` | 8-bit sequence number |
| 5 | `chan_flags` | Low nibble = channel |
| 6 | `next_len` | Hint only |
| 7 | `data_offset` | Bytes from frame start to payload |
| 8 | `flow_ctl` | Device flow-control bits |
| 9 | `credit` | Highest sequence the host may send |
| 10–11 | reserved | |

Channels: 0 = CTRL (BCDC IOCTL/IOVAR), 1 = EVENT (BCDC events), 2 = DATA
(802.3 frames), 3 = GLOM (not implemented).

**Receive.** Before any F2 read, require `INTSTATUS &
(I_HMB_SW_MASK | I_XMTDATA_AVAIL) != 0`. Read one full frame, validate
`len` against `len_inv`, dispatch by channel, and write the host doorbell
`SMB_HOST_INT` after handling. Clear the handled `INTSTATUS` bits by
writing 1. Do not read an empty F2 FIFO.

**Transmit.** Keep `tx_seq` as an 8-bit counter and a `rx_max` credit from
the last frame's `credit` byte. Seed `rx_max = 4` at attach; without it the
first transmit waits forever. Send while `(uint8_t)(rx_max - tx_seq) > 0`;
the subtraction must be modulo 256. Build the SDPCM header, then write the
frame to F2 and ring the doorbell.

**Interrupts.** `INTSTATUS` is RW1C. `HOSTINTMASK` controls which bits drive
the SDIO IRQ; use `I_HMB_SW_MASK | I_CHIPACTIVE`. The frame-available bit is
`I_HMB_FRAME_IND` (bit 6); `I_XMTDATA_AVAIL` (bit 23) means the FIFO has
data but is not part of the Linux mask.

**Power.** Keep KSO set while the interface is up. Backplane access needs
ALP, and the CR4 needs HT. Power save is a firmware policy; the captured
Linux configuration enabled it by default. If the backplane is gated, F1
access returns EIO; wake KSO and re-request ALP before retrying.

**Bluetooth.** HCI over the 7271 UART with hardware flow control, up to
3 Mb/s. The controller is a BCM4345C0 and needs the board-specific HCD
patch. `BT_ON` is active high.

**Regulatory.** The regulatory domain is a software setting, not a hardware
property. The CLM blob supplies the allowed channels; without it `escan`
returns `BCME_NOTUP`.

The SDIO link is fixed at 4-bit DDR50, 50 MHz, 1.8 V. SDR104 is a device
capability, not the board's selected mode.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| SDIO card absent | `WL_ON` not asserted or 150 ms not observed | Check GPIO 28 and the regulator |
| F1 access returns EIO | KSO cleared or ALP not available | Wake KSO, request ALP, retry |
| `ALP_AVAIL` never sets | Backplane clock request failed | Reset the SDIO function and retry |
| `HT_AVAIL` never sets | CR4 clock request failed | Check the SDIO clock and retry the download |
| Firmware download fails | SDIO transfer error, missing file, or wrong NVRAM | Reset `mmc1` and retry |
| `FWREADY` never sets | Firmware did not boot | Check the reset vector, TCM write and CLM |
| Handshake exits on `DEVREADY` | Stale value from a previous run | Wait for `HMB_DATA_FWREADY` bit 3 |
| Empty F2 read corrupts state | INTSTATUS gate missing | Require `I_HMB_SW_MASK` or `I_XMTDATA_AVAIL` before reading F2 |
| First TX never gets credit | `rx_max` not seeded | Seed `rx_max = 4` at attach |
| F2 transfer size mismatch | F2 left at 64 bytes after handshake | Move F2 to 512 bytes |
| `escan` returns `BCME_NOTUP` | CLM blob missing or not loaded | Load the CLM blob and verify `clmload_status` |
| `txcap_blob` absent | Optional file missing | Not an error |
| `wld0` absent | `brcmfmac` did not bind function 1 | Check the SDIO function and firmware |
| Bluetooth `hci0` absent | `BT_ON` not asserted or UART flow control wrong | Check GPIO 29 and the 7271 UART |
| Channel-set failures | Regulatory or firmware channel restriction | Check the CLM blob and the regulatory domain |
| Repeated power-save messages | Driver power management, not a fault | Ignore unless throughput suffers |

The captured log showed repeated `set chanspec ... fail, reason -52` while
the interface was up. Treat that as an observed behaviour to investigate,
not as a proven hardware requirement.

## Quirks and unknowns

- `quirk (observed)` — Wi-Fi is on `mmc1`, a non-removable SDIO link; it is
  not a PCIe or USB device.
- `quirk (observed)` — Bluetooth is on a Broadcom 7271 UART, not a PL011,
  at up to 3 Mb/s with hardware flow control.
- `quirk (observed)` — `CHIPCLKCSR` and `SLEEPCSR` share F1 offset `0x1000E`;
  the SDIOD core decodes the access by context. A driver must not assume
  the same value is visible for both.
- `quirk (observed)` — `TOHOSTMAILBOXDATA` retains the previous firmware's
  `DEVREADY` across a halt. Wait for `FWREADY` (bit 3), not "non-zero".
- `quirk (observed)` — reading an empty F2 FIFO is not harmless; it can
  corrupt the SDIO CAM queue. Gate every F2 read on `INTSTATUS`.
- `quirk (observed)` — the CLM blob is required for `escan`; the optional
  `txcap_blob` is not. Do not treat both as optional.
- `quirk (observed)` — the SDIO bridge does not expose a `WL_REG_ON`
  control; a full radio power-cycle needs the board GPIO, not SDIO.
- `quirk (observed)` — `WLC_DOWN` is not part of the STA bring-up in Linux
  or the BSD driver; do not issue it at attach.
- `quirk (observed)` — the board-specific NVRAM/CLM files are
  `brcmfmac43455-sdio.raspberrypi,5-model-b.{txt,bin,clm_blob}`; the generic
  `brcmfmac43455-sdio.txt` is also present.
- `bench` — the Bluetooth UART baud rate actually selected after the patch;
  3 Mb/s is the device-tree maximum.

## Test plan

- `mmc1` must enumerate `0x02d0:0x4345` with three functions.
- F1 must accept backplane accesses after KSO and ALP; F1 must return EIO
  before the wake sequence, which is the negative test for the KSO path.
- The firmware handshake must reach `FWREADY`, not stop on `DEVREADY`.
- `brcmfmac` must load firmware 7.45.265 and create `wld0`.
- The CLM blob must load and `escan` must not return `BCME_NOTUP`.
- A scan, a WPA2 association and a sustained transfer must succeed.
- Send more than 256 F2 frames so the sequence number wraps, and confirm the
  credit window never stalls.
- Repeat a cold boot and five unload/reload cycles; each must reach
  `FWREADY`, move F2 to 512 bytes, and avoid the CAM queue panic.
- Wake the chip from KSO and confirm ALP/HT recover and F1 works again.
- `hci0` must appear as BCM4345C0 and complete the patch load.
- A Bluetooth scan must return at least one device.
- Power save must not break throughput.

Failure modes: F1 EIO (KSO/ALP gated), a firmware `ver` timeout (handshake
left on `DEVREADY`), `camq_remove` or a kernel panic (missing INTSTATUS
gate), `BCME_NOTUP` on scan (missing CLM), and a first TX that never leaves
the queue (unseeded credit).

The minimum regression check is `wld0` creation with the expected firmware
version and a successful scan.

## Open questions

- The board-specific NVRAM and CLM filenames are identified above; the
  NVRAM contents and which parameters matter for this board are not audited.
- SDIO function 1 interrupts are delivered through the SDHCI controller's
  normal interrupt path; the device tree describes no separate GPIO IRQ.
  The exact SDIO interrupt enable sequence is still a bench check.
- What causes the `reason -52` channel-set failures?
- Is the Bluetooth UART rate actually raised to 3 Mb/s, and what is the
  patch protocol?
