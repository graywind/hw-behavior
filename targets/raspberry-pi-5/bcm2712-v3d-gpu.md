# V3D GPU on the Raspberry Pi 5

Status: draft
Board: Raspberry Pi 5 Model B Rev. 1.1 (BCM2712 VideoCore VII / V3D 7.1)
Sources consulted:
- Observation: Raspberry Pi 5 Model B Rev. 1.1 running Gentoo Linux,
  kernel `6.18.38-v8-16k+`, 2026-11-29. Read-only capture of the live device
  tree, `dmesg`, `/sys/kernel/debug/dri/1002000000.v3d`, `clk_summary`,
  `pm_genpd_summary`, `/proc/iomem` and sysfs.
- Linux device tree `bcm2712-rpi-5-b.dtb`, GPL-2.0. V3D, IOMMU, power,
  reset, clock and interrupt values only.
- Mesa `src/broadcom/cle/v3d_packet.xml` (built as
  `v3d_packet_v71_pack.h`) and `src/broadcom/qpu/` (MIT): V3D 7.1 job
  packet layout and shader ISA.
- Linux mainline `drivers/gpu/drm/v3d/` — `v3d_regs.h`, `v3d_gem.c`,
  `v3d_mmu.c`, `v3d_sched.c`, `v3d_irq.c` (GPL-2.0): register offsets,
  reset, MMU and job submission. Facts only, marked `[GPL]`.
- No public V3D 7.1 datasheet exists. The register map and job interface are
  sourced from Mesa and Linux facts, not from a Broadcom datasheet. Source
  hierarchy: [`sources.md`](sources.md).

Related: `platform-overview.md`, `bcm2712-clocks-power.md`,
`bcm2712-display-hdmi.md`, `rp1-pcie.md`.

## Hardware overview

The Pi 5 GPU is a VideoCore VII implementing V3D 7.1. It is a render-only
GPU: it has no display output, and the display pipeline is the separate
`vc4-drm` stack documented in `bcm2712-display-hdmi.md`. The GPU reaches
memory through its own MMU and uses a separate firmware clock and power
domain.

| Property | Observed value |
|---|---|
| Revision | 7.1.10.16 |
| Core revision | 7.1 |
| Slices / TMUs / QPUs | 3 / 3 / 12 |
| MMU | yes |
| MSO | yes |
| TFU | no |
| L3 cache | no (0 KB) |
| Semaphores | 0 |
| Compatible | `brcm,2712-v3d` |
| Linux driver | `v3d` |
| DRM card | card0, render node `renderD128` |

The BCM2712 window, IRQ, power-domain and reset values above come from the
Linux device tree and are `[GPL]` facts. The V3D identity and the runtime
clock and power state are observed.

V3D 7.1 is not Midgard. The Midgard-T860 document and job model in the
Pinebook Pro target do not apply.

## Address map

| Block | CPU window | Size | Name |
|---|---|---|---|
| V3D hub | `0x1002000000` | 16 KiB | `hub` |
| V3D core 0 | `0x1002008000` | 24 KiB | `core0` |
| V3D SM / MMU | `0x1002030800` | 0x700 | `sms` |

The device tree names the three windows `hub`, `core0` and `sms`. A driver
must map all three; the hub window alone is not enough for job submission.

### IOMMU

V3D is **not** a client of a BCM2712 system IOMMU in the captured boot. Its
device-tree node has no `iommus` property and the boot log shows no IOMMU
attach for `1002000000.v3d`. Its page-table entries therefore map GPU
virtual addresses directly to physical addresses, and the V3D MMU described
below is the only translation stage.

Two nearby IOMMUs must not be confused with V3D:

| IOMMU | IOVA aperture | Clients (captured boot) |
|---|---|---|
| `1000005100.iommu` | `0xa00000000`–`0xb00000000` | `1000800000.codec`, `1000880000.pisp_be` (group 0) |
| `1000005200.iommu` | `0xa00000000`–`0xa80000000` | `axi:gpu` (vc4 display), `107c580000.hvs` (group 1) |

The IOMMU cache block is `1000005b00.iommuc`. Both IOMMUs report
`DEBUG_INFO = 0x20804774`. A V3D driver does not need to attach the system
IOMMU; it needs physically contiguous memory for the page table and
physical addresses in the PTEs.

### Interrupts

| Source | Device-tree SPI | Linux hwirq | `/proc/interrupts` label |
|---|---|---|---|
| V3D core 0 | 250 | 282 | `v3d_core0` |
| V3D hub | 249 | 281 | `v3d_hub` |

The device-tree values are GIC SPI numbers; Linux prints SPI + 32 in
`/proc/interrupts`.

## Register map

V3D has a hub window (`0x1002000000`), a core window
(`0x1002008000`) and an SM/MMU window (`0x1002030800`). The offsets below
are from the corresponding window and are `[GPL]` facts from the Linux
`v3d_regs.h`.

### Hub

| Offset | Register | Purpose |
|---|---|---|
| `0x00000` | `AXICFG` | AXI maximum burst length |
| `0x00004` | `UIFCFG` | User interface config |
| `0x00008` | `IDENT0` | Hub identification |
| `0x0000c` | `IDENT1` | Features and topology: MSO 19, TSY 18, TFU 17, L3C 16, NHOSTS 15:12, NCORES 11:8, REV 7:4, TVER 3:0 |
| `0x00010` | `IDENT2` | MMU 8, L3C size 7:0 |
| `0x00014` | `IDENT3` | IP revision 15:8, IP index 7:0 |
| `0x00050`–`0x00064` | `INT_STS/SET/CLR/MSK_*` | Hub interrupts |
| `0x00600`+ | `GMP_*` | Graphics memory protection (V3D 7.x) |

Hub interrupt bits: MMU write violation 5, MMU page-table invalid 4, MMU
capacity exceeded 3, MSO 2, TFU complete 1, TFU fault 0.

### Core

| Offset | Register | Purpose |
|---|---|---|
| `0x00000` | `IDENT0` | Core version 31:24 |
| `0x00004` | `IDENT1` | VPM size 31:28, semaphores 23:16, TMUs 15:12, QPUs 11:8, slices 7:4, revision 3:0 |
| `0x00008` | `IDENT2` | BCG interrupt 28 |
| `0x00018` | `MISCCFG` | Misc configuration, QRMAXCNT 3:1 |
| `0x00020` | `L2CACTL` | L2 cache control |
| `0x00024` | `SLCACTL` | Slice cache control |
| `0x00030` | `L2TCACTL` | L2T cache control |
| `0x00034`/`0x00038` | `L2TFLSTA/L2TFLEND` | L2T flush address range |
| `0x00050`–`0x00064` | `INT_STS/SET/CLR/MSK_*` | Core interrupts |
| `0x00100`+ | `CLE_*` | Command-list executor |
| `0x00700`+ | `TFU_*` | Texture format unit (not present on this board) |
| `0x00900`+ | `CSD_*` | Compute shader dispatch (V3D 7.x) |

Core interrupt bits: QPU mask 27:16, CSD done 6, PCTR 5, GMP violation 5,
TRFB 4, spill use 3, out of memory 2, FL done 1, FR done 0. The CSD and
PCTR positions differ on older generations.

### MMU

| Offset | Register | Purpose |
|---|---|---|
| `0x01000` | `MMUC_CONTROL` | Enable 0, flush 1, flushing 2, clear 11 |
| `0x01200` | `MMU_CTL` | Enable 0, TLB clear 2, clearing 7, invalid/write/capacity aborts and interrupts |
| `0x01204` | `MMU_PT_PA_BASE` | Page-table physical address, in 4 KiB frames |
| `0x01208`/`0x0120c`/`0x01210` | `HIT`/`MISSES`/`STALLS` | MMU statistics |
| `0x01214` | `MMU_ADDR_CAP` | Address capacity |
| `0x01218` | `MMU_SHOOT_DOWN` | Invalidate a page |
| `0x0121c`/`0x01220` | `BYPASS_START`/`BYPASS_END` | Bypass range |
| `0x0122c`/`0x01230`/`0x01234` | `VIO_ID`/`ILLEGAL_ADDR`/`VIO_ADDR` | Fault capture |
| `0x01238` | `DEBUG_INFO` | PA/VA width and MMU version |

`MMU_DEBUG_INFO` reads `0x20804664`: PA-width field 6, VA-width field 6,
MMU version 4. Linux computes each width as `30 + field`, giving 36-bit
physical and 36-bit virtual. Linux still allocates a fixed 4 MiB
single-level page table (2^20 PTEs) and uses only a 4 GiB aperture, so the
hardware VA field is wider than the reference driver's mapping. A PTE is a
4 KiB frame number with these bits: valid 28, writeable 29, big page
(64 KiB) 30, super page (1 MiB) 31. All PTEs for a big or super page carry
the matching bit. `MMU_PT_PA_BASE` holds the table address shifted right by
12. Enabling the MMU requires `MMU_CTL.ENABLE`, the invalid/write/capacity
aborts and interrupts, `MMUC_CONTROL.ENABLE`, and an illegal-address
scratch page in `MMU_ILLEGAL_ADDR`.

## Job submission

The command-list executor uses two queues: CT0 for binning and CT1 for
rendering.

| Register | Offset | Purpose |
|---|---|---|
| `CT0QBA`/`CT1QBA` | `0x160`/`0x164` | Queue base address |
| `CT0QEA`/`CT1QEA` | `0x168`/`0x16c` | Queue end address; writing the end starts the job |
| `CT0QMA`/`CT0QMS` | `0x170`/`0x174` | Memory address/size for the binner |
| `CT0QTS` | `0x15c` | Binner tile state |
| `CT1QCFG` | `0x178` | Render queue config |
| `CT0CS`/`CT1CS` | `0x100`/`0x104` | Queue status |
| `CT0EA`/`CT1EA` | `0x108`/`0x10c` | Current end address |
| `CT0CA`/`CT1CA` | `0x110`/`0x114` | Current address |
| `CT0RA`/`CT1RA` | `0x118`/`0x11c` | Return address |
| `CT0LC`/`CT1LC` | `0x120`/`0x124` | Loop count |
| `CT0PC`/`CT1PC` | `0x128`/`0x12c` | Program counter |

A bin job writes `CT0QMA`/`CT0QMS`/`CT0QTS` when used, then `CT0QBA` and
`CT0QEA`; the `CT0QEA` write starts the job. A render job writes `CT1QBA`
and `CT1QEA`; the `CT1QEA` write starts it. `PCS`, `BFC`, `RFC`, `TFBC` and
`TFIT` report pipeline and flush state.

A compute job uses the CSD queue. The V3D 7.1 offsets are
`CSD_QUEUED_CFG0` `0x00930` through `CFG6` `0x00948`, with `CFG7` at
`0x0094c`. CFG0/1/2 carry the X/Y/Z workgroup count in bits 31:16 and the
offset in bits 15:0; CFG3 carries overlap, max semaphore ID, batches per
semaphore, workgroups per semaphore and workgroup size; CFG4 carries
batches minus one; CFG5 the shader address; CFG6 the uniform address.
Write CFG1–CFG6 first, clear CFG7 on 7.1, then write CFG0 to start.
`CSD_STATUS` reports completed/active dispatches.

The texture format unit uses `TFU_IIA`, `IIS`, `ICA`, `IUA`, `IOA`, `IOS`,
`COEF0`–`COEF3` and `ICFG`; writing `ICFG` starts it. This board's
`v3d_ident` reports no TFU, so the TFU path is not used.

### Observed command stream (Mesa 26.1.6)

A live capture of `es2gears_wayland` (GLES2) and `vkgears` (Vulkan) on a
300x300 surface showed the same structure for both APIs: one bin CL and one
render CL per frame, submitted as a single job with a shared seqno. The
300x300 target uses 64x32 tiles (log2 width 3, height 2), a 5x10 tile grid,
and a UIF (No XOR) store with an `rgb10_a2` output in the GL case. The
render CL begins with `TILE_RENDERING_MODE_CFG_COMMON`, the render-target
and Z-clear fields and the tile-list/supertile config, then emits per-tile
`TILE_COORDS`/`END_LOADS`/`STORE`/`CLEAR_RT`/`END_TILE`, then
`GENERIC_TILE_LIST` and `SUPERTILE_COORDS`, and ends with `END_RENDER`.
The bin CL carries `TILE_BINNING_MODE_CFG`, clip and viewport state, VCM
cache size, `GL_SHADER` records, `VERTEX_ARRAY_PRIMS` and
`PRIM_LIST_FORMAT`.

The kernel moves the `CT0`/`CT1` current and end addresses while the job
runs and writes a nonzero `PTB_BPCA`/`PTB_BPCS`. Vulkan timestamp queries
appear as CPU jobs of type `TIMESTAMP_QUERY`; GL did not trigger
cache-clean events. A 3 s GL run completed 695 bin/render pairs, about
232 fps for the 300x300 gears scene.

Sascha Willems' `triangleVulkan13` (Vulkan 1.3 dynamic rendering and
synchronization2) produced four 1280x720 frames with UIF/rgba8 stores and
the same bin/render split. `vulkanScene` also built and ran, but with
CL dumping enabled it stayed in glTF/ktx upload for the captured 16 MiB;
the draw stream was not reached. Both demos are MIT and local-only.

Sustained 60 s passes with tracepoints gave: `es2gears` 4,490 CL
submissions (one per 75 Hz frame), `vkgears` 13,476 (three per 75 fps
frame), `triangleVulkan13` 111,279 (three per frame, about 618 fps) and
`vulkanScene` 21,754. The V3D clock rose to 1.15 GHz under all loads
(measured 861→1150, 717→1150, 789→933 and 717→1150 MHz). Each CL
submission produced one BCL and one RCL interrupt; hub interrupts stayed
rare. No cache-clean events were attributable to these raster workloads.

## Power, reset and clock

- Power domain: V3D, index 1 in the `bcm2712-pm` block at
  `0x107d200000`.
- Reset: index 0 in the same block.
- Firmware clock: clock ID 5, named `v3d`.
- `clk_summary` reported `fw-clk-v3d` at 500 MHz with enable count 0 while
  the device was runtime-suspended.
- `vcgencmd measure_clock v3d` reported 500 MHz.
- `v3d measure_clock` reported 1185.5 MHz at a later sample.
- Firmware configuration: `v3d_freq=1150`, `v3d_freq_min=500`.

The three rate sources disagree. The firmware configuration and measured
value suggest the GPU can run near 1.15–1.19 GHz, while the cached firmware
clock entry can still show 500 MHz. A driver must read the actual hardware
clock or the firmware measurement, not rely on the cached entry alone.

## Initialisation sequence

The sequence below follows the Linux V3D driver; the register and job facts
are `[GPL]` unless the Mesa packet definitions are cited.

1. **Power, clock and reset.** Enable BCM2712 power domain 1, enable the
   `v3d` firmware clock (ID 5), and release reset 0. No system-IOMMU attach
   is required; the V3D MMU maps directly to physical addresses.
2. **Map and identify.** Map the hub, core and SM windows. Read
   `HUB_IDENT1/2/3` and `CTL_IDENT0/1`; confirm the revision, core count,
   slices, TMUs and QPUs before using any other register.
3. **Reset.** Disable interrupts, reset SMS on 7.1 (write `SMS_REE_CS`
   state 4 and wait until the state leaves isolating/resetting), then reset
   the block through the reset controller or the V3D bridge. On pre-4.1
   hardware, idle GCA first.
4. **Initialise the core.** Write `L2TFLSTA = 0` and `L2TFLEND = ~0` so an
   L2T flush covers the whole range. Invalidate the L3/L2C/L2T/slice caches
   in that order. Re-arm the performance counters after a reset.
5. **MMU.** Allocate a 4 MiB, physically contiguous page table for the
   4 GiB virtual space. Fill PTEs with the valid/writeable bits and the
   big/super-page bits where aligned. Write `MMU_PT_PA_BASE` (address >> 12),
   set `MMU_CTL` enable and the invalid/write/capacity aborts and
   interrupts, set the illegal-address scratch page, enable
   `MMUC_CONTROL`, then flush the MMU and clear the TLB.
6. **Queue setup.** Build the bin and render command lists and the CSD
   configuration. The binner starts when `CT0QEA` is written; the renderer
   starts when `CT1QEA` is written; a compute job starts when
   `CSD_QUEUED_CFG0` is written.
7. **Interrupts.** Enable the hub and core interrupt masks for the queues in
   use. On an interrupt, read `INT_STS`, acknowledge the queue, clear the
   status, and signal the corresponding job fence.
8. **Suspend.** Flush the caches, stop the queues, and power down through
   the PM block. Resume repeats power/clock/reset, MMU setup and cache
   invalidation.

At capture the device was runtime-suspended (`pm_genpd` status `off-0`,
device state `suspended`), so power-up is demand-driven.

## Job packet opcodes

V3D 7.1 consumes a command-list packet stream. Mesa's `v3d_packet.xml` (MIT;
built as `v3d_packet_v71_pack.h`) defines the opcodes. Selected entries:

| Code | Packet | Class | Purpose |
|---|---|---|---|
| 0 | Halt | — | Stop the command list |
| 1 | NOP | — | No operation |
| 4 | Flush | — | Flush |
| 5 | Flush All State | — | Flush all cached state |
| 6 | Start Tile Binning | B | Begin binning |
| 7 | Increment Semaphore | — | Signal a semaphore |
| 8 | Wait on Semaphore | — | Wait for a semaphore |
| 9 | Wait for previous frame | — | Frame serialisation |
| 10–12 | Enable/disable/end Z-only | R | Z-only rendering mode |
| 13 | End of rendering | R | End the render pass |
| 14 | Wait for transform feedback | B | Transform-feedback barrier |
| 15–18 | Branch/return forms | — | Sub-list control |
| 19 | Flush VCD cache | — | Cache control |
| 20 | Generic tile list | — | Tile-list start |
| 21 | Branch to implicit tile list | — | Tile-list control |
| 22 | Branch to explicit supertile | — | Tile-list control |
| 23 | Supertile coordinates | — | Tile coordinates |
| 25 | Clear Render Targets | R | v71 form; v42 uses Clear Tile Buffers |
| 26 | End of Loads | R | Tile-buffer load end |
| 27 | End of Tile Marker | R | Tile end |
| 29 | Store Tile Buffer General | R | Store a tile buffer |
| 30 | Load Tile Buffer General | R | Load a tile buffer |
| 31 | Transform-feedback draw flush/count | — | TF accounting |
| 32–34 | Indexed primitive lists | B | Draw indexed primitives |
| 36–38 | Vertex-array primitive lists | B | Draw vertex arrays |

`B` is a binner-class packet and `R` is a render-class packet. Code 25 is
version-dependent: V3D 7.1 uses Clear Render Targets, while V3D 4.2 uses
Clear Tile Buffers. The packet field layouts are in the Mesa XML and are not
reproduced here.

## Runtime operations

- Job submission, binning, rendering and compute are V3D-specific. The
  register layout and job descriptor format were not captured and are not
  documented here.
- The GPU has its own single-level MMU page table; it is not behind the
  BCM2712 system IOMMU that serves HVS and vc4.
- `bo_stats` reported 680 allocated buffer objects and 72,656 KiB allocated
  at capture, with several Wayland clients. That is a load observation, not
  a limit.
- Runtime power management suspends the device when idle; the first job must
  wait for the domain and clock to come up.
- The GPU does not drive a display. Scanout remains with the vc4/HVS path.

## Error handling

| Condition | Meaning | Recovery |
|---|---|---|
| Probe fails | Power domain or reset not available | Enable domain 1, release reset 0 |
| `HUB_IDENT` wrong | Wrong window or unpowered block | Re-map, check domain/clock |
| MMU page-table-invalid interrupt | PTE missing or not valid | Fix the PTE, flush MMU, clear the interrupt |
| MMU write-violation interrupt | Write to a read-only mapping | Fix the PTE permissions or the job |
| MMU capacity-exceeded interrupt | Address outside the supported PA/VA width | Check the mapping and `DEBUG_INFO` |
| MMU illegal-address fault | Access outside the page table | Read `VIO_ADDR`/`ILLEGAL_ADDR`, fix the mapping |
| Job timeout | Hang in binner, render or compute | Reset SMS/V3D, rebuild the page table, re-submit |
| CSD status stuck | Workgroup count zero or shader fault | Check CFG0–CFG6 and the shader record |
| Clock reads 0 or 500 MHz while running | Cached firmware value, or clock not enabled | Read `measure_clock` and the domain state |
| Resume faults | MMU not reprogrammed after power loss | Re-run MMU setup and cache invalidation |
| Display artefacts | Not a V3D problem; check HVS/vc4 | See `bcm2712-display-hdmi.md` |

## Quirks and unknowns

- `quirk (observed)` — V3D is not behind the BCM2712 system IOMMU. HVS and
  vc4 are (IOMMU `0x1000005200`, group 1), so GPU and scanout use separate
  translation domains.
- `quirk (observed)` — the V3D clock can report 500 MHz in `clk_summary` and
  1185.5 MHz from `measure_clock`; the cached value is not the running rate.
- `quirk (observed)` — the block has no TFU and no L3 cache, unlike some
  other V3D 7.x configurations.
- `bench` — the exact shader core configuration beyond 3 slices, 3 TMUs and
  12 QPUs; `CTL_IDENT1` has the fields.
- `bench` — the reset/power-up timing and whether firmware owns extra
  power-up state; Linux uses the reset controller/bridge.
- `bench` — the runtime clock/voltage corners; the observed configuration is
  1150 MHz with a 500 MHz minimum.
- `bench` — the exact PA width; `MMU_DEBUG_INFO` reports it.

## Test plan

- `v3d_ident` must report revision 7.1.10.16, three slices, three TMUs and
  twelve QPUs.
- `HUB_IDENT1`/`CTL_IDENT1` must agree with the reported topology and the
  hub feature bits must show MSO and MMU but no TFU or L3C.
- DRM card0 and `renderD128` must exist.
- Map a buffer through the page table, access it from a bin/render job, and
  confirm no MMU fault. Clear a PTE and confirm the page-table-invalid
  interrupt fires and is recoverable.
- Run a simple triangle through bin and render; run a CSD dispatch; confirm
  both complete and the corresponding interrupt/fence fires.
- Force a job timeout/reset and confirm the SMS/V3D reset, page-table
  reprogram and cache invalidation recover the device.
- The device must suspend when idle and resume on the next job.
- `bo_stats` must return to a stable value after the workload exits.

Do not read `v3d_regs` on a live system until the register-read hazard is
understood; a raw register read of another block froze the capture board.
Use `v3d_ident`, `clk_summary` and the driver's own debugfs instead.

## Open questions

- There is no official V3D 7.1 datasheet. Mesa (MIT) and the Linux
  `v3d_regs.h` (GPL facts) are the de facto references; the register map
  above is restated from those facts.
- Mesa `v3d_packet.xml` (generated as `v3d_packet_v71_pack.h`) defines the
  job packet layout; whether the userspace target is the `v3d` Gallium driver
  or the `v3dv` Vulkan driver is still a project decision.
- The safe V3D clock rates and voltage corners are a bench/firmware check;
  the observed `v3d_freq` configuration is 1150 MHz with a 500 MHz minimum.
- Linux resets V3D through the reset controller or the bridge and does not
  perform a firmware handshake. Whether the firmware owns additional
  power-up state is a bench check.
- Read `MMU_DEBUG_INFO` (PA width 11:8, VA width 7:4, version 3:0) to
  confirm the exact widths on this revision; the 4 GiB virtual space is
  known, the PA width is a bench read.
