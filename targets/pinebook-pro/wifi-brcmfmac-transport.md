# Broadcom FullMAC SDIO transport on the AP6256

Status: draft
Board: Pinebook Pro (RK3399), AP6256 = BCM43456
Sources consulted:
- NetBSD current: `sys/dev/sdmmc/if_bwfm_sdio.c`, `if_bwfm_sdio.h`
  (BSD-2-Clause). The SDIO function-1 registers, backplane window, firmware
  load, mailbox and frame format.
- Linux mainline: `drivers/net/wireless/broadcom/brcm80211/brcmfmac/`
  (GPL-2.0). Reference only; facts that rest on it are marked **[GPL]**.
- AMPAK AP6256 Datasheet, Rev 5.0 (2026-07-24): the SDIO function split and
  the per-function block-size limits.
- RenkuOS `design/sdio-wifi.md` (board facts) and `wifi-ap6256.md`.
- No public Broadcom programming guide was found; the functional flow below
  was cross-checked between the NetBSD and Linux drivers.

Related: `wifi-ap6256.md`, `sdio-host-dw-mshc.md`.

## Hardware overview

The reference transport uses two Broadcom SDIO functions:

- **function 1**: the control/backplane function. Its register space carries
  the SDIO device registers and a window into the chip's silicon backplane.
  The AP6256 datasheet gives its maximum block size as 64 bytes.
- **function 2**: the WLAN frame function, used for the data and control
  frames that carry the protocol; the AP6256 gives it a 512-byte maximum
  block. Function 0 is the CCCR/FBR, with a 32-byte maximum.

The AP6256 datasheet names the three functions explicitly, so the
backplane-plus-frame split is not an inference for this module. Read the CIS
to confirm the function count on a different card.

The host side is ordinary SDIO: CMD52 for single bytes, CMD53 for blocks and
byte streams. Nothing here needs vendor commands from the host controller.

Debian 13, kernel 6.12.115, 2026-11-26, on this board: `brcmfmac` binds the
SDIO function 1 device and reports firmware `7.45.96 (r745790)`, FWID
`01-99758c86`; the SDIO core exposes functions 1, 2 and 3; the
board-specific `.clm_blob` and `txcap_blob` are absent and the driver
continues; the link is SDR104 at 148.5 MHz. The sysfs binding is on function
1; the frame path is the function 2 interface the reference driver uses
alongside it (inferred from the driver's use, not directly observed).

## Address spaces

| Range | What it is | Access |
|---|---|---|
| `0x00000`-`0x007ff` | function 0 CCCR/FBR | CMD52/CMD53 on function 0 |
| `0x10000`-`0x1ffff` | function 1 miscellaneous registers | CMD52/CMD53 on function 1 |
| everything else | silicon backplane through the function-1 window | CMD52/CMD53 on function 1 after selecting a window |

The backplane window is 32 KiB (`0x8000`). A backplane address selects a
window by its high bits:

- base = address with the low 15 bits cleared
- offset = address with the low 15 bits, plus `0x8000` for 2/4-byte access

The base is written to three function-1 registers, low byte first:

| Register | Offset | Content |
|---|---|---|
| `SBADDRLOW` | `0x1000a` | window base bits 15:8 |
| `SBADDRMID` | `0x1000b` | window base bits 23:16 |
| `SBADDRHIGH` | `0x1000c` | window base bits 31:24 |

A driver must cache the current window and rewrite the three registers only
when the base changes. A 32-bit register read or write is a CMD53 of four
bytes at the offset with the `0x8000` flag; a byte access is a CMD52 at the
offset without it.

## Function-1 registers

| Offset | Name | Purpose |
|---|---|---|
| `0x10008` | watermark | host interrupt watermark; set to 8 |
| `0x10009` | device control | busy, interrupt routing, reset control |
| `0x1000a`-`0x1000c` | window base | backplane address |
| `0x1000d` | frame control | frame termination and abort bits |
| `0x1000e` | clock control | ALP/HT clock request and available |
| `0x1000f` | SDIO pull-up | bus pull-up control |
| `0x10019`-`0x1001a` | write frame byte count | low/high |
| `0x1001b`-`0x1001c` | read frame byte count | low/high |
| `0x1001d` | message busy control | control-frame busy |
| `0x1001e` | wake-up control | HT wait |
| `0x1001f` | sleep control | keep-SDIO-on, device-on |

### Clock control

The chip has two clocks the host can request:

- **ALP** (low power, 32 kHz-derived): enough to access the backplane and
  load firmware.
- **HT** (high throughput): required for frame traffic.

The clock-control register (offset `0x1000e`) has request bits (ALP/HT avail
request), available bits, and force bits. The sequence is: request ALP, wait
for ALP available; later request HT and wait for HT available. The device
control register can route the "clock available" event to an interrupt instead
of polling. If the board's 32 kHz reference is not running, expect the request
to stall (inferred from the power-sequence design; see `wifi-ap6256.md`).

### Sleep and wake

The sleep-control register (offset `0x1001f`) has a keep-SDIO-on bit and a
device-on bit. The chip can drop its clock between frames; the host keeps the
SDIO function clocked and asserts the keep-on bit while it expects traffic. A
driver that clears it during a transfer loses the response.

## Firmware download

The firmware is a raw image, not a container with a header:

1. Request the ALP clock and wait until it is available.
2. Write the whole firmware file to the chip's RAM starting at the RAM base
   reported by the chip's core table. The RAM base and size are chip-specific.
3. Read the image back and compare. A mismatch means the backplane window or
   the bus width is wrong; do not start the core.
4. Write the NVRAM at `RAM base + RAM size - NVRAM length`. The NVRAM is
   converted first: comments and blank lines are dropped, key/value text is
   NUL-separated, the block is padded to a 4-byte boundary, and a trailing
   token carries the length. NetBSD's converter is the reference for the
   exact transform **[BSD]**.
5. Read the NVRAM back and compare.
6. Kickstart the chip's ARM core with the first 32-bit word of the firmware
   (the reset vector) written to the chip's core-control register. The address
   of that register is chip-specific; the core table gives it.
7. After the core starts, the firmware publishes its readiness in the
   mailbox. Wait for the device-ready or firmware-ready bit, then read the
   shared structure.

The NVRAM is board-specific. A wrong NVRAM (or the generic one where the board
needs the board-specific file) gives a chip that loads firmware and then
misbehaves: no scan results, a firmware trap, or a reset loop.

### Shared structure

The last 4 bytes of the chip's RAM hold a pointer to a shared structure. Read
that word through the backplane, then read the structure: it carries the
version and the addresses of the host-side rings (control, receive, transmit).
The firmware and the host must agree on the version; a mismatch means the
firmware image and the driver are from different generations.

## Mailbox and interrupt flow

The SDIO device core has its own registers in the backplane. The ones that
matter:

| Offset | Name | Purpose |
|---|---|---|
| `0x020` | interrupt status | write back to acknowledge |
| `0x024` | host interrupt mask | which events interrupt the host |
| `0x028` | interrupt mask | internal mask |
| `0x02c` | backplane interrupt status |  |
| `0x030` | backplane interrupt mask |  |
| `0x034` | function interrupt mask |  |
| `0x040` | to-backplane mailbox | host-to-chip doorbell, ack, NAK |
| `0x044` | to-host mailbox | chip-to-host doorbell |
| `0x048` | to-backplane mailbox data | protocol version and commands |
| `0x04c` | to-host mailbox data | device-ready, firmware-ready, flow control |

The interrupt-status bits that drive the protocol:

| Bit | Meaning |
|---|---|
| 4 | flow-control state |
| 5 | flow-control change |
| 6 | frame indication (a frame is waiting) |
| 7 | host interrupt (mailbox) |
| 29 | chip active (woke from doze) |
| 8-15 | descriptor/data/frame errors |

The handler reads the status, writes the same value back to acknowledge, then
handles the causes:

- **host interrupt**: read the to-host mailbox data. Device-ready or
  firmware-ready means "read the shared structure again". Acknowledge by
  writing the interrupt-ack bit to the to-backplane mailbox. NAK-handled
  clears a previous back-pressure state. Firmware-halted is a fatal error.
- **frame indication**: read frames from the frame function until the ring is
  empty, then re-arm.
- **flow control**: update the transmit credit window; pause or resume the
  transmit queue.

The chip also has a "chip active" event when it leaves doze; it is worth
logging but does not itself carry data.

## Frame format

Frames travel through function 2 at the chipcommon base, inside the selected
backplane window. A frame is:

1. **hardware header**: 16-bit length and its one's-complement checksum.
2. **software header**: sequence number, channel (control or data), next
   length, data offset, maximum sequence.
3. **BCDC header** for data frames: data offset, priority, protocol version
   and flags.
4. payload.

The frame is padded to 4 bytes, or to 512 bytes when its length exceeds 512
and is not already a multiple of 512. The sequence number advances by one per
frame and is the transmit credit: the firmware advertises a maximum sequence
in the flow-control events; the host may send while the next sequence is
inside the window and must pause at the boundary. A wrapped 8-bit sequence
must not be mistaken for free space.

Control frames (scan, join, iovar, event replies) use the control channel and
carry the protocol's control payload instead of a BCDC header. The protocol
above the transport is the Broadcom dongle protocol: commands and events in
TLVs, with an interface-up sequence before any data frame.

## Initialisation sequence

1. SDIO enumeration and function 1 enable. See `sdio-host-dw-mshc.md`.
2. Release the module reset and start the 32 kHz clock. See
   `wifi-ap6256.md`.
3. Set the backplane window and read the chip's core table: chip ID, RAM base,
   RAM size, and the address of the core-control register.
4. Request ALP; wait for available.
5. Download the firmware and NVRAM, verify, and kickstart the core.
6. Enable function 2 and request HT.
7. Write the protocol version to the to-backplane mailbox data register
   (version 4 in the upper half of the word).
8. Set the host interrupt mask for the software events and chip-active.
9. Set the function-1 watermark to 8.
10. Wait for device-ready/firmware-ready, read the shared structure, and
    start the event and credit handling.
11. Send the interface-up control sequence; only then can data frames flow.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| clock request never completes | 32 kHz reference off, or the module is in reset | `ext_clock`, reset GPIO |
| firmware verify fails | window base wrong, bus width wrong, or RAM base wrong | re-read the core table; retry at 1-bit/25 MHz |
| firmware loads but never signals ready | wrong NVRAM, wrong reset vector, or core not kicked | NVRAM file, core-control write |
| ready, then no frames | function 2 not enabled, or HT not available | function-2 enable, clock-control HT bit |
| frames sent but no replies | credit window exhausted, or mailbox not acknowledged | flow-control events, mailbox ack |
| interrupt storm | status not written back, or the card source not cleared | interrupt-status write, function-1 interrupt enable |
| firmware halted | trap; wrong firmware/NVRAM, or a host protocol error | to-host mailbox flags, firmware console if available |
| works briefly then dies | power management cleared keep-SDIO-on, or the 32 kHz clock stopped | sleep-control register, clock |

## Quirks and unknowns

- **quirk (observed):** the module enumerates three SDIO functions; functions 1
  and 2 are the WiFi/backplane pair, function 3 is Bluetooth and is left
  unbound when Bluetooth uses the UART. A design that only enables function 1
  will load firmware and then have no frame path.
- **quirk (observed):** the NVRAM on this board is plain text (CRLF line
  endings), not a packed blob; no conversion step is required.
- **quirk (inferred):** the chip can drop its clock between frames; the
  keep-SDIO-on bit must stay set while a command is outstanding.
- **unknown:** the exact RAM base, RAM size and core-control address for the
  BCM43456 on this board. They come from the chip's core table at runtime.
- **unknown:** the exact RAM base, RAM size and core-control address for the
  BCM43456 on this board. They come from the chip's core table at runtime.
- **unknown:** the NVRAM conversion details for the board-specific file; the
  NetBSD converter is the reference but the file may already be in the packed
  form.

## Test plan

1. **Backplane.** After function 1 is enabled, read the chip ID through the
   window. Success: the BCM4345 family ID and a sane core table.
2. **Firmware.** Download, read back, compare. Success: byte-identical
   readback and a firmware-ready event.
3. **Shared structure.** Read the pointer at RAM top - 4 and the structure.
   Success: a known version and non-zero ring addresses.
4. **Mailbox.** Trigger a host interrupt and acknowledge it. Success: the
   status bit clears and does not immediately re-fire.
5. **Frame.** Send a control frame (a small iovar or the interface-up
   command) and receive its reply. Success: the reply is parsed and the
   sequence numbers advance.
6. **Credit.** Send frames until the advertised window is exhausted, then
   confirm the queue pauses and resumes on the flow-control event.
7. **Regression minimum.** Firmware load, shared structure, mailbox ack and
   one control round trip. That covers the backplane, the firmware framing,
   the interrupt path and the credit logic.

## Open questions

1. ~~Does the board's CIS enumerate functions 1 and 2?~~ Closed: it enumerates
   **three** functions. `mmc0:0001:1` and `:2` are bound to the Broadcom driver;
   `:3` (class `0x02`) is the Bluetooth function and is unbound because
   Bluetooth runs over UART. The ID is `02d0:a9bf`.
2. What are the BCM43456's RAM base, RAM size and core-control address? Not
   exposed by the running system; they come from the chip's core table at
   runtime.
3. ~~Is the board's NVRAM packed or text?~~ Closed: plain ASCII with CRLF line
   endings, 2196 bytes, starting with an AP6256 NVRAM version comment. No
   conversion is needed.
4. Does the chip require the 32 kHz clock for HT, or only for ALP? The clock is
   running (32.768 kHz via the SDIO power sequence) on the working system, so
   this cannot be separated by observation; supply it unconditionally.
5. What is the exact interface-up sequence the firmware expects before it
   accepts data frames? Still driver-internal; not observable without reading
   GPL driver logic.
