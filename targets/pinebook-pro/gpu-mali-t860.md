# Mali-T860MP4 GPU on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- RK3399 TRM V1.4 Part 1, Chapter 27 (GPU), Chapter 2 (CRU, `CLKSEL_CON(13)`),
  and the PMU power-domain chapter. The block diagram, feature list, base
  address, clock tree and power domain.
- Linux mainline: `drivers/gpu/drm/panfrost/` (GPL-2.0). The register map,
  reset/power sequence, job-slot programming and MMU commands. Reference only;
  facts that rest on this code are marked **[GPL]**. `panfrost_regs.h` itself
  derives from ARM's Midgard register map, so the offsets are hardware facts;
  the sequencing and quirk choices are the driver's.
- Mesa `panfrost` Gallium driver (MIT): the userspace half, the Midgard job
  chain and shader ISA consumer. Not needed to read the registers, but it
  defines what a kernel interface must expose.
- Pinebook Pro device tree (GPL-2.0): GPU node, interrupts, supply, power
  domain, thermal properties. Factual values only.
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-26 (probe,
  clock and regulator state) and 2026-11-27 (runtime register reads, OPP
  mapping, GL workload and thermal sample).

Related: `cru-clocks.md`, `vop-rk3399.md`, `graphics-driver.md`, `3d-stack.md`,
`mali-perfcnt-t860.md`, `mali-midgard-isa.md`,
[`decisions/0001-accelerant-model-and-hardware-3d.md`](../../decisions/0001-accelerant-model-and-hardware-3d.md),
[`decisions/0008-gpu-kernel-interface.md`](../../decisions/0008-gpu-kernel-interface.md),
[`gpu-bring-up-checklist.md`](gpu-bring-up-checklist.md).

## Hardware overview

The RK3399 integrates an ARM Mali-T860 MP4 (Midgard, fourth generation). The
configuration on this SoC, per the TRM and confirmed by the Debian probe:

| Property | Value |
|---|---|
| Shader cores | 4 (`shader_present` `0xf`) |
| Core groups | 1 (`l2_present` `0x1`), 4 cores in the group |
| Tiler | 1 hierarchical tiler |
| L2 cache | 256 KiB, one instance |
| Job manager | 1, with 3 job slots |
| GPU MMU | 1, with 8 address spaces (`AS:0xff`) |
| Host interface | 32-bit APB register port, 128-bit AXI data port |
| Graphics APIs | OpenGL ES 3.0 / 2.0 / 1.1, OpenCL 1.2 / 1.1 / 1.0, DirectX 11.1 / 9 |

The GPU is not a display controller. It renders into memory through its own
MMU and AXI port; the VOP scans that memory out separately (see
`vop-rk3399.md`). A 3D driver and the display driver share buffers, not
registers.

The Midgard execution model is job-based. Userspace builds a **job chain** in
GPU-visible memory: a sequence of descriptors, each naming a job type and the
GPU addresses of its state and command streams. The descriptor layout and size
belong to the userspace driver (Mesa), not to the kernel. The kernel driver
does not interpret the chain. It writes the chain's start address into a job
slot, starts the slot, and waits for the completion interrupt. Each of the 3
slots is normally assigned one job class **[GPL]**:

| Slot | Class | Used for |
|---|---|---|
| 0 | fragment | pixel/fragment work after tiling |
| 1 | vertex-tiler | geometry and tiling, produces the tile list |
| 2 | compute-only | OpenCL and compute shaders |

A frame is typically a vertex-tiler job followed by a fragment job that
consumes the tile list. The slot assignment is a convention between the
kernel and Mesa, not a hardware strap.

## How this board integrates it

| Resource | Value |
|---|---|
| Register base | `0xff9a0000`, 64 KiB |
| Interrupts | SPI 20 `job`, SPI 21 `mmu`, SPI 19 `gpu`, all level-high |
| Clock | `ACLK_GPU`, from `ACLK_GPU_PRE` |
| Power domain | `PD_GPU`, domain ID 35 |
| Supply | `vdd_gpu` (`mali-supply`) |
| Reset | none claimed in the device tree; CRU has `SRST_A_GPU` (ID 288), `SRST_A_GPU_NOC` (289), `SRST_A_GPU_GRF` (290), `SRST_PVTM_GPU` (291) **[GPL]** |
| Firmware | none on this path |
| Thermal | `#cooling-cells = <2>`, `dynamic-power-coefficient = 2640` |

The GPU has a single clock input on this board. The device tree names
`ACLK_GPU` only; there is no separate `bus` or `bus_ace` clock, and it does
not claim a reset line. The CRU does contain GPU resets, so a driver that
needs a hard block reset can assert them through the CRU; the reference
driver instead uses the GPU's own soft/hard reset command and does not touch
the CRU resets **[GPL]**.

### Clock

`ACLK_GPU_PRE` is a composite clock in the main CRU. Per the TRM and
confirmed by the Linux clock table:

| Field | Register | Bits | Values |
|---|---|---|---|
| Source mux | `CLKSEL_CON(13)` | 7:5 | 0 `PPLL`, 1 `CPLL`, 2 `GPLL`, 3 `NPLL` |
| Divider | `CLKSEL_CON(13)` | 4:0 | `div + 1` |
| Pre-clock gate | `CLKGATE_CON(13)` | 0 | 1 = off |
| `ACLK_GPU` gate | `CLKGATE_CON(30)` | 8 | 1 = off |
| Performance AXI gate | `CLKGATE_CON(30)` | 10 | 1 = off |
| GRF access gate | `CLKGATE_CON(30)` | 11 | 1 = off |

Use the hiword write mask described in `cru-clocks.md`. The GPU's clock is not
fixed. The board's device tree includes the RK3399 GPU OPP table: 200, 297,
400, 500, 600 and 800 MHz, with 825 mV up to 400 MHz, 875 mV at 500 MHz,
925 mV at 600 MHz and 1.1 V at 800 MHz. Linux binds a devfreq device with the
`simple_ondemand` governor; the observed idle frequency is 200 MHz and the
maximum is 800 MHz, so the 500 MHz read at probe is one point on that curve.
Read the divider and parent back instead of assuming a rate, and do not change
the mux while jobs are in flight.

The observed OPP mapping on this unit (measured 2026-11-27 by forcing the
devfreq min/max and reading the CRU clock tree and `vdd_gpu`):

| OPP nominal | Actual `aclk_gpu_pre` | Parent | Divider | `vdd_gpu` |
|---|---|---|---|---|
| 200 MHz | 200 MHz | CPLL (800 MHz) | /4 | 825 mV |
| 297 MHz | 297 MHz | GPLL (594 MHz) | /2 | 825 mV |
| 400 MHz | 400 MHz | CPLL (800 MHz) | /2 | 825 mV |
| 500 MHz | 500 MHz | NPLL (1 GHz) | /2 | 875 mV |
| 600 MHz | **594 MHz** | GPLL (594 MHz) | /1 | 925 mV |
| 800 MHz | 800 MHz | CPLL (800 MHz) | /1 | 1100 mV |

The 600 MHz OPP is 1% low on this board: the devfreq `cur_freq` reports the
nominal 600 MHz, but a clock-rate query reports 594 MHz. Do not use the nominal
OPP frequency for job timing or clock calibration; read the actual rate.

### Power

`PD_GPU` is domain 35. In the PMU at `0xff310000`, its power switch and status
are bit 15 of the power-down control and status registers (`0x14` and `0x18`);
the same block has GPU power-down/up delay counters at `0xac` and `0xb0`, both
resetting to `0x5dc0`. The domain is controlled by the PMU firmware (ARM
Trusted Firmware) on this SoC **[GPL]**: request the domain and poll the
status bit rather than writing the switch and assuming a fixed delay.

The reference's handshake **[GPL]**:

| Register | Offset | GPU bit | Purpose |
|---|---|---|---|
| power control | `0x14` | 15 | 1 = power down, 0 = power up, hiword write mask |
| power status | `0x18` | 15 | current power state |
| idle request | `0x60` | 0 | request the domain to go idle |
| idle status | `0x64` | 0 | domain reports idle |
| idle acknowledge | `0x68` | 0 | request/acknowledge handshake |

Power-up order: enable the domain's clocks, write the power bit with the
hiword mask, poll the status bit for up to 10 ms, clear the idle request,
restore the domain's QoS registers, then tell the PMU firmware through the
Rockchip SMC call that the domain should stay on. Power-down: enable the
clocks, save QoS, set the idle request, write the power bit, poll the status,
then issue the SMC call; the idle request is not cleared. The status,
acknowledge and idle polls each have a 10 ms timeout in the reference. If any
of them times out, the PMU firmware or the clock is the problem, not the GPU
register block.

The RK3399 ARM Trusted Firmware saves the GPU power/QoS state, powers
`PD_GPU` off during system suspend, and restores the pre-suspend state on
resume **[BSD]**. It does not gate the GPU independently during normal
runtime; runtime gating is the OS driver's SMC request. After resume, expect
the domain to be off until the driver requests it again, even if it was on
before suspend.

### Supply

`vdd_gpu` is a Silergy SYR828 buck at I2C address `0x41`, input `VCC_1V8`,
output range 0.7125-1.5 V. It is marked always-on/boot-on in the device tree.
Observed at 825 mV with a consumer range of 825-1150 mV. The GPU shares the
rail with nothing else that matters. The reference attaches the power domain,
deasserts an optional reset and prepares the clock before touching registers,
and enables `vdd_gpu` before resetting the GPU; it tears them down in reverse
**[GPL]**. The board's always-on flag means the rail is already up at
handover, but the driver should still claim and enable it so the regulator
core knows the consumer.

For a DVFS transition the OPP framework raises the regulator before the clock
on an increase, and lowers the clock before the regulator on a decrease
**[GPL]**. Do not invert that order: a frequency increase at the old voltage
can be unstable, and a voltage decrease before the clock can brown out the
GPU.

## Register map

Offsets from `0xff9a0000`. Values are 32-bit. The register names below are the
Midgard register-map names; the GPU's own documentation and ARM's register map
use the same names. Provenance: the offsets and field positions come from
ARM's register map as reproduced in the panfrost driver **[GPL]**. They are
hardware facts, not driver choices; the sequencing and quirk decisions that
are the driver's own are marked **[GPL]** where they appear.

### Identity and features

| Offset | Name | Meaning |
|---|---|---|
| `0x00` | `GPU_ID` | bits 31:16 product ID (`0x0860` for T860), 15:12 major, 11:4 minor, 3:0 status |
| `0x04` | `GPU_L2_FEATURES` | L2 cache configuration |
| `0x08` | `GPU_CORE_FEATURES` | shader-core configuration |
| `0x0c` | `GPU_TILER_FEATURES` | tiler configuration |
| `0x10` | `GPU_MEM_FEATURES` | memory-system features; bit 0 = core groups are L2-coherent |
| `0x14` | `GPU_MMU_FEATURES` | bits 7:0 virtual-address bits, bits 15:8 physical-address bits |
| `0x18` | `GPU_AS_PRESENT` | bitmap of implemented address spaces |
| `0x1c` | `GPU_JS_PRESENT` | bitmap of implemented job slots |
| `0x0a0` | `GPU_THREAD_MAX_THREADS` | maximum threads per core |
| `0x0a4` | `GPU_THREAD_MAX_WORKGROUP_SIZE` | maximum workgroup size |
| `0x0a8` | `GPU_THREAD_MAX_BARRIER_SIZE` | maximum threads at a barrier |
| `0x0ac` | `GPU_THREAD_FEATURES` | thread features |
| `0x0b0 + 4n` | `GPU_TEXTURE_FEATURES(n)` | per-slot texture features |
| `0x0c0 + 4n` | `GPU_JS_FEATURES(n)` | per-slot job features |
| `0x300` | `GPU_COHERENCY_FEATURES` | supported coherency protocols as a bitmask (not implemented on this unit; feature bit 6 is absent) |
| `0x304` | `GPU_COHERENCY_ENABLE` | selected protocol: 0 ACE-lite, 1 ACE, 31 none (not implemented on this unit) |

The observed values on this board are in the "Observed" section below.

### Configuration register fields

The fields the reference and this unit use:

| Register | Bits | Field | Meaning |
|---|---|---|---|
| `JM_CONFIG` | 0 | timestamp override | use the GPU timestamp |
| | 1 | clock-gate override | keep the job manager clock on |
| | 2 | job throttle enable | enable the job-rate throttle |
| | 8:3 | throttle limit | 0-63; reads back as 7 on this unit |
| | 21:16 | IDVS group size | not implemented here (feature bit 11 absent) |
| `SHADER_CONFIG` | 3 | alternate counters | shader counter mode |
| | 4 | override forward pixel kill | |
| | 6 | disable SDC out-of-queue discard | |
| | 16 | allow attribute types | set on T76x/T8xx |
| | 17 | TLS hash enable | feature-dependent |
| | 18 | disable LS attribute check | |
| | 25 | enable texture gradient flags | |
| | 29 | variable algorithm | issue-dependent |
| `TILER_CONFIG` | 0 | clock-gate override | set on this unit (issue T76X_3953) |
| `L2_MMU_CONFIG` | 25:24 | external read limit | 0 none, 1 octant, 2 quarter, 3 half |
| | 27:26 | external write limit | same encoding |
| | 23 | allow snoop disparity | |

The 3-bit external-limit fields at bits 14:12 and 17:15 belong to GPUs with
the 3-bit feature (bit 13); this T860 does not have it. The vendor Midgard map
labels `GPU_STATUS` bits 0/1 as L2/L3 group coherence, bit 2 as
`PRFCNT_ACTIVE`, bit 6 as `CYCLE_COUNT_ACTIVE`, bit 7 as protected-mode and
bit 8 as DBGEN; the later Panthor map labels bits 0/1 ACTIVE/PWR_ACTIVE. The
live value is `0x9` under load (bit 0 plus bit 3) and `0` when suspended or
powered but idle. A controlled cycle-counter start made the register read
`0x41` (bit 0 and bit 6) and return to `0` on stop, confirming bit 6. Bit 3 is
set only while graphical jobs are running and clear when the GPU is powered
but idle or only the cycle counter runs; it is best treated as an inferred
job-active flag, because no vendor header names it. `JOB_INT_THROTTLE`
(`0x1014`) is the interrupt-delivery delay described under job slots, not a
job-rate control. No AXI read/write ID or QoS field is exposed in this
register map; the reference leaves those at reset. With the display active
and `glxgears` at 1920x1080, the AXI write counter measured about 3 GB/s and
the L2 external read counter about 1.8 GB/s; both are well below the
12.8 GB/s theoretical 128-bit/800 MHz AXI, so no starvation was observed.
The only documented tuneable here is the `L2_MMU_CONFIG` external read/write
limit.

### Decoded feature and issue bitmaps

The probe's `features` and `issues` words are bitmaps from the reference's
feature and erratum tables **[GPL]**. This unit reports `features
0x0000000000000407` and `issues 0x0000000024040400`.

Features present:

| Bit | Name | Meaning here |
|---|---|---|
| 0 | job-chain disambiguation | the job manager can distinguish chained jobs |
| 1 | power-on during power-off transition | a unit may be powered on while another is still powering off |
| 2 | extended affinity | `JS_XAFFINITY` is meaningful |
| 10 | thread-group split | the shader core can split thread groups |

Features **absent**: V4, flush reduction, protected mode, coherency register,
protected debug mode, AArch64 MMU, TLS hashing, IDVS group size, clean-only
safe, and the 3-bit L2/MMU external-limit encoding. The consequences for a
driver are direct:

- **No flush reduction**: keep `JS_CONFIG` bit 14 at 0 and do not use
  `JS_FLUSH_ID_NEXT`; each job needs a real start/end cache flush.
- **No coherency register**: `GPU_COHERENCY_FEATURES` and
  `GPU_COHERENCY_ENABLE` are not implemented. Do not write `0x304`. The
  selected coherency is "none", which matches the board's non-coherent DMA.
- **No AArch64 MMU**: use the Midgard LPAE format and `AS_TRANSCFG` address
  mode 0.
- **No IDVS group size**: leave the IDVS field in `JM_CONFIG` at 0.
- **L2/MMU external limits are 2-bit fields** (bits 24-27 for reads/writes),
  not the 3-bit fields at bits 12-18.

Issues present:

| Bit | Issue | Effect |
|---|---|---|
| 10 | 9435 | the compute endpoint has a 4-deep task queue, so a soft stop can wait for up to four tasks |
| 18 | 10883 | an intermittent missing job-completion interrupt is possible; a driver needs a completion timeout or watchdog, not just an interrupt |
| 26 | T76X_3953 | set `TILER_CONFIG` bit 0 (tiler clock-gate override) or the tiler can stall |
| 29 | TMIX_8438 | a hard stop close after a soft stop can report `STOPPED` for the terminated job; do not treat `STOPPED` as success after a hard stop |

No other issue from the reference's list applies to this unit. The feature
and issue words should be read at probe and the driver's behaviour selected
from them, rather than hard-coding "T860" assumptions; a later revision may
add or remove bits.

### GPU fault codes

`GPU_FAULT_STATUS` uses the low byte as an exception code. The same encoding
appears in `JS_STATUS` and in the MMU's `AS_FAULTSTATUS` low byte **[GPL]**:

| Code | Name | Class |
|---|---|---|
| `0x00` | OK | not a fault |
| `0x01` | DONE | not a fault |
| `0x02` | INTERRUPTED | not a fault |
| `0x03` | STOPPED | stopped, resumable |
| `0x04` | TERMINATED | stopped, canceled |
| `0x05` | KABOOM | fatal |
| `0x06` | EUREKA | fatal |
| `0x08` | ACTIVE | still running |
| `0x40` | JOB_CONFIG_FAULT | job descriptor/config |
| `0x41` | JOB_POWER_FAULT | job power |
| `0x42` | JOB_READ_FAULT | job read |
| `0x43` | JOB_WRITE_FAULT | job write |
| `0x44` | JOB_AFFINITY_FAULT | job affinity |
| `0x48` | JOB_BUS_FAULT | job bus |
| `0x50` | INSTR_INVALID_PC | instruction |
| `0x51` | INSTR_INVALID_ENC | instruction |
| `0x52` | INSTR_TYPE_MISMATCH | instruction |
| `0x53` | INSTR_OPERAND_FAULT | instruction |
| `0x54` | INSTR_TLS_FAULT | instruction |
| `0x55` | INSTR_BARRIER_FAULT | instruction |
| `0x56` | INSTR_ALIGN_FAULT | instruction |
| `0x58` | DATA_INVALID_FAULT | data |
| `0x59` | TILE_RANGE_FAULT | tiler |
| `0x5a` | ADDR_RANGE_FAULT | address |
| `0x5b` | IMPRECISE_FAULT | imprecise |
| `0x60` | OOM | out of memory |
| `0x61` | OOM_AFBC | out of memory (AFBC) |
| `0x7f` | UNKNOWN | unknown |
| `0x80` | DELAYED_BUS_FAULT | bus |
| `0x88` | GPU_SHAREABILITY_FAULT | memory attribute |
| `0x89` | SYS_SHAREABILITY_FAULT | memory attribute |
| `0x8a` | GPU_CACHEABILITY_FAULT | memory attribute |
| `0xc0`-`0xc4` | TRANSLATION_FAULT_0..4 | MMU translation |
| `0xc7` | TRANSLATION_FAULT_IDENTITY | MMU identity mapping |
| `0xc8`-`0xcb` | PERM_FAULT_0..3 | MMU permission |
| `0xd0`-`0xd3` | TRANSTAB_BUS_FAULT_0..3 | page-table bus |
| `0xd8`-`0xdb` | ACCESS_FLAG_0..3 | access flag |
| `0xe0`-`0xe3` | ADDR_SIZE_FAULT_IN0..3 | address size, input |
| `0xe4`-`0xe7` | ADDR_SIZE_FAULT_OUT0..3 | address size, output |
| `0xe8`-`0xeb` | MEM_ATTR_FAULT_0..3 | memory attribute |
| `0xec`-`0xef` | MEM_ATTR_NONCACHE_0..3 | memory attribute |

Codes up to `0x3f` are not faults in the reference's classification (although
`KABOOM` and `EUREKA` are not success); codes `0x40` and above are faults.
`STOPPED` is special: the job can resume from the `JS_HEAD`/`JS_TAIL`
position. `TERMINATED` means a hard stop canceled it. The reference only
schedules a full GPU reset for `JOB_BUS_FAULT` on the one GPU issue that needs
it (not this board), but a new driver may reset conservatively after any
fault.

The upper bits of `GPU_FAULT_STATUS` are not described by the reference's
low-byte table; log the raw value with the decoded low byte.

### Interrupts, reset and status

| Offset | Name | Meaning |
|---|---|---|
| `0x20` | `GPU_INT_RAWSTAT` | raw interrupt state |
| `0x24` | `GPU_INT_CLEAR` | write 1 to clear |
| `0x28` | `GPU_INT_MASK` | 1 = enabled |
| `0x2c` | `GPU_INT_STAT` | masked state |
| `0x30` | `GPU_CMD` | command: 1 soft reset, 2 hard reset, 3 perfcnt clear, 4 perfcnt sample, 5 cycle-count start, 6 cycle-count stop, 7 clean caches, 8 clean and invalidate caches |
| `0x34` | `GPU_STATUS` | bit 2 = performance counters active |
| `0x38` | `GPU_LATEST_FLUSH_ID` | most recent cache flush identifier |
| `0x3c` | `GPU_FAULT_STATUS` | last GPU fault |
| `0x40`/`0x44` | `GPU_FAULT_ADDRESS` | fault address, low/high |
| `0x50` | `GPU_PWR_KEY` | write `0x2968A819` to unlock the power override registers |
| `0x54`/`0x58` | `GPU_PWR_OVERRIDE0/1` | power-manager override bits |
| `0xf00` | `GPU_JM_CONFIG` | job-manager configuration |
| `0xf04` | `GPU_SHADER_CONFIG` | shader-core configuration |
| `0xf08` | `GPU_TILER_CONFIG` | tiler configuration; bit 0 overrides the tiler clock gate |
| `0xf0c` | `GPU_L2_MMU_CONFIG` | L2/MMU configuration, external access limits |

Interrupt bits:

| Bit | Name | Meaning |
|---|---|---|
| 0 | `FAULT` | a GPU fault |
| 7 | `MULTIPLE_FAULT` | more than one fault pending |
| 8 | `RESET_COMPLETED` | reset finished |
| 9 | `POWER_CHANGED` | a core's power state changed |
| 10 | `POWER_CHANGED_ALL` | all cores' power state changed |
| 16 | `PERFCNT_SAMPLE_COMPLETED` | performance-counter sample ready |
| 17 | `CLEAN_CACHES_COMPLETED` | cache clean finished |

The reference enables only the error and completion bits it uses (fault,
multiple-fault, perfcnt, clean-caches), not the power-change bits **[GPL]**.

### Core power and readiness bitmaps

Each functional unit (shader core, tiler, L2) is controlled by a bitmap, low
word then high word. This board has 4 shader bits, 1 tiler bit and 1 L2 bit, so
only the low words are used.

| Function | Present | Ready | Power on | Power off | In transition | Active |
|---|---|---|---|---|---|---|
| Shader | `0x100`/`0x104` | `0x140`/`0x144` | `0x180`/`0x184` | `0x1c0`/`0x1c4` | `0x200`/`0x204` | `0x240`/`0x244` |
| Tiler | `0x110`/`0x114` | `0x150`/`0x154` | `0x190`/`0x194` | `0x1d0`/`0x1d4` | `0x210`/`0x214` | `0x250`/`0x254` |
| L2 | `0x120`/`0x124` | `0x160`/`0x164` | `0x1a0`/`0x1a4` | `0x1e0`/`0x1e4` | `0x220`/`0x224` | `0x260`/`0x264` |

Present and ready are read-only. Power-on and power-off are write-only: write
the bitmap of units to change. After a write, poll the matching transition
bitmap until the bits clear and the ready bitmap matches.

### Job slots

The job-manager interrupt block:

| Offset | Name | Meaning |
|---|---|---|
| `0x1000` | `JOB_INT_RAWSTAT` | raw job interrupt state |
| `0x1004` | `JOB_INT_CLEAR` | write 1 to clear |
| `0x1008` | `JOB_INT_MASK` | 1 = enabled |
| `0x100c` | `JOB_INT_STAT` | masked state |
| `0x1010` | `JOB_INT_JS_STATE` | per-slot busy state, sampled when `JOB_INT_CLEAR` is written |
| `0x1014` | `JOB_INT_THROTTLE` | throttle control |

For slot `j`, bit `j` means "job done" and bit `j + 16` means "job error".
The combined slot mask is `0x10001 << j`; clearing a slot must clear both
bits.

`JOB_INT_THROTTLE` (`0x1014`) delays delivery of the external job interrupt by
a number of GPU clock cycles; it does not affect `JOB_INT_RAWSTAT`,
`JOB_INT_STAT` or `JOB_INT_JS_STATE` **[GPL]**. The vendor driver programs its
interrupt-throttle cycle count when a job completes; mainline leaves the
register at reset. This is separate from the `JM_CONFIG` job-rate throttle.
A driver can leave it at 0 unless interrupt load becomes a problem, in which
case a small cycle delay coalesces completions without losing status.

Slot registers start at `0x1800`, stride `0x80`:

| Offset within slot | Name | Meaning |
|---|---|---|
| `0x00`/`0x04` | `JS_HEAD` | current descriptor address, low/high |
| `0x08`/`0x0c` | `JS_TAIL` | last descriptor address, low/high |
| `0x10`/`0x14` | `JS_AFFINITY` | shader-core bitmap this slot may use, low/high |
| `0x18` | `JS_CONFIG` | slot configuration |
| `0x1c` | `JS_XAFFINITY` | extended affinity / exception core mask |
| `0x20` | `JS_COMMAND` | slot command |
| `0x24` | `JS_STATUS` | slot status and fault code |
| `0x40`/`0x44` | `JS_HEAD_NEXT` | next descriptor address, low/high |
| `0x50`/`0x54` | `JS_AFFINITY_NEXT` | next affinity, low/high |
| `0x58` | `JS_CONFIG_NEXT` | next configuration |
| `0x60` | `JS_COMMAND_NEXT` | next command |
| `0x70` | `JS_FLUSH_ID_NEXT` | flush identifier for the next job |

The `*_NEXT` registers are the staging area. Writing `JS_COMMAND_NEXT` is the
commit point: the job manager copies the next state into the live registers
and starts or stops the slot. Do not write a new `*_NEXT` value while
`JS_COMMAND_NEXT` is non-zero; the reference warns and refuses **[GPL]**.

`JS_CONFIG` bits:

| Bit | Name | Meaning |
|---|---|---|
| 0-3 | address space | MMU address space number the job runs in |
| 8-9 | start flush | 0 none, 1 clean, 3 clean and invalidate, before the job |
| 10 | `START_MMU` | start the MMU for this job |
| 11 | `JOB_CHAIN_FLAG` | selects the chain-flag variant of stop commands |
| 12-13 | end flush | 0 none, 1 clean, 3 clean and invalidate, after the job |
| 14 | flush reduction | use the flush identifier instead of a full flush |
| 15 | disable descriptor write-back | keep the job manager from writing the descriptor |
| 16-23 | thread priority | schedule priority, 0-255 |

`JS_COMMAND` values:

| Value | Command |
|---|---|
| 0 | no operation |
| 1 | start |
| 2 | soft stop (finish the current descriptor, then stop) |
| 3 | hard stop (stop immediately) |
| 4 | soft stop if chain flag is 0 |
| 5 | hard stop if chain flag is 0 |
| 6 | soft stop if chain flag is 1 |
| 7 | hard stop if chain flag is 1 |

The reference uses thread priority 8, clean-and-invalidate on both ends, and
the slot's chain flag; it sets `START_MMU` only for the hardware issue that
needs it, and enables flush reduction only when the feature is present
**[GPL]**.

The kernel keeps up to two jobs queued per slot when the job-chain
disambiguation feature is present, and one otherwise. The slot's chain flag
alternates with the job sequence number so a stop command can target the
right job in the chain. The slot assignment is by job requirement: fragment
work to slot 0, vertex/tiler work to slot 1, compute to slot 2 **[GPL]**.
These are software conventions; the hardware only sees a slot with a head
pointer, a tail pointer and a configuration.

### Job descriptor and chain (userspace contract)

The kernel treats the chain as opaque, but a userspace driver must build it.
The layout below is Mesa's Midgard v5 format (MIT); it is not a kernel
interface.

Descriptors are 64-byte aligned. The 32-byte header is:

| Offset | Field | Meaning |
|---|---|---|
| `0` | exception status | 32-bit status written by the hardware |
| `4` | first incomplete task | 32-bit task index |
| `8` | fault pointer | 64-bit GPU address |
| `16` | flags | bit 0 = 64-bit job, bits 1-7 = job type, bit 8 = barrier, bit 9 = invalidate cache, bit 11 = suppress prefetch, bit 12 = enable texture mapper, bits 14/15 = relax dependency 1/2, bits 16-31 = job index |
| `20` | dependency 1 | 16-bit index of an earlier job |
| `22` | dependency 2 | 16-bit index of an earlier job |
| `24` | next | 64-bit GPU address of the next descriptor |

Job types: 0 not started, 1 null, 2 write value, 3 cache flush, 4 compute,
5 vertex, 6 geometry, 7 tiler, 8 fused, 9 fragment.

Payloads begin at offset 32:

- **Fragment**: bounding box, framebuffer descriptor address, optional tile
  enable map and its row stride.
- **Write value**: a 64-bit address and a value type (cycle counter, system
  timestamp, or zero).
- **Cache flush**: per-block clean/invalidate bits for shader-core LS, job
  manager, tiler and L2.
- **Tiler**: invocation, primitive and draw state, and the tiler heap /
  polygon-list addresses. The tiler job descriptor is 192 bytes.
- **Compute/vertex**: invocation, parameters and draw state.

The chain is both a linked list (`next`) and a dependency scoreboard
(`dependency_1`/`dependency_2`). The rules that matter to a builder:

- A job's dependencies must refer to jobs earlier in the linked list.
- A job must depend on its data source; a tiler job depends on the vertex job
  that produced its input.
- If tiling is used, a write-value job must exist and tiler jobs must depend
  on it.
- Tiler jobs must be strictly ordered; vertex and tiler jobs are otherwise
  independent.
- The `next` order does not force execution order; the dependencies do.

Tiler memory is a device-wide growable buffer of 128 MiB in Mesa. The polygon
list is sized per batch from the framebuffer dimensions and vertex count:
8 bytes of header per tile plus 0x200 bytes of body per tile, with tile sizes
from 16 to 4096 pixels and a hierarchy mask selecting the tile granularity.
The tiler job carries the heap start/end and polygon-list addresses. A driver
that does not implement tiling does not need these buffers; it still needs
the write-value and cache-flush jobs if the userspace chain uses them.

A kernel driver should validate the chain head against the mapped buffers and
bound the chain length or watchdog its completion; it should not try to
interpret the descriptor payloads.

### GPU MMU

| Offset | Name | Meaning |
|---|---|---|
| `0x2000` | `MMU_INT_RAWSTAT` | raw MMU interrupt state, one bit per address space |
| `0x2004` | `MMU_INT_CLEAR` | write 1 to clear |
| `0x2008` | `MMU_INT_MASK` | 1 = enabled |
| `0x200c` | `MMU_INT_STAT` | masked state |

Address-space registers start at `0x2400`, stride `0x40`:

| Offset | Name | Meaning |
|---|---|---|
| `0x00`/`0x04` | `AS_TRANSTAB` | translation-table base, low/high |
| `0x08`/`0x0c` | `AS_MEMATTR` | memory attributes for GPU accesses, low/high |
| `0x10`/`0x14` | `AS_LOCKADDR` | region to lock for the next command, low/high |
| `0x18` | `AS_COMMAND` | 0 none, 1 update, 2 lock, 3 unlock, 4 flush page tables, 5 flush memory |
| `0x1c` | `AS_FAULTSTATUS` | fault status |
| `0x20`/`0x24` | `AS_FAULTADDRESS` | fault address, low/high |
| `0x28` | `AS_STATUS` | bit 0 = a command is still active |
| `0x30`/`0x34` | `AS_TRANSCFG` | translation configuration, low/high |
| `0x38`/`0x3c` | `AS_FAULTEXTRA` | secondary fault address, low/high |

Write an `AS_COMMAND` only while `AS_STATUS` bit 0 is clear; before each
command, wait for the bit to clear (the reference allows 100 ms) and treat a
stuck bit as a hung GPU **[GPL]**.

On Midgard the translation table is **LPAE** format. `AS_TRANSTAB` holds a
4 KiB-aligned table base address (the reference masks with
`0xfffffffffffff000`) and a two-bit address mode in bits 1:0: `0b11` means
"table", `0b10` means "identity" (GPU address equals physical address). Bit 2
marks table reads as inner-cacheable; bit 4 marks them shareable outer. The
address-space size comes from `GPU_MMU_FEATURES` (observed: 48 virtual bits,
40 physical bits), and the tables must be reachable by the GPU at a 4 KiB
alignment or better.

`AS_TRANSCFG` is written with **address mode 0 (legacy)** on Midgard **[GPL]**.
The AArch64 modes in that register belong to Bifrost and later.

`AS_LOCKADDR` encodes a region as a naturally aligned power-of-two block: the
block's start address with the low bits replaced by `log2(size) - 1`. The
minimum region is 32 KiB. The reference locks the affected region before a
page-table or memory flush, then issues the operation and waits for
`AS_STATUS` to go idle; a plain translation update does not need the lock
**[GPL]**.

`AS_FAULTSTATUS` bits 9:8 give the access type: 0 atomic, 1 execute, 2 read,
3 write. Bits 7:0 are the exception code from the table above. Bits 31:16
carry the source ID (which master raised the fault). Bit 10 distinguishes a
decoder fault from a slave fault. `0x1c`/`0x20` identify the failing address;
`0x38` may carry a second address for a translation fault **[GPL]**.

### Page-table format

The Mali LPAE page table uses a 4 KiB granule and a **full four-level walk
regardless of the physical address width** **[GPL]**. With 48 virtual bits
and 40 physical bits, the levels are indexed by 9 bits each and the final
offset by 12 bits:

- Level 0 table descriptor: bits 1:0 = `0b11` (valid, table), next-level
  table address in bits 47:12.
- Level 1 and 2 block descriptor: bits 1:0 = `0b01` (valid, block), output
  address in bits 47:30 (1 GiB) or 47:21 (2 MiB), shareability bits 9:8,
  access permission bits 7:6, non-secure bit 5.
- The final level also uses the **block** encoding (`0b01`), not the ARM
  page encoding: the reference never sets the ARM page type for Mali, and
  the level alone determines the mapping size **[GPL]**. The final
  descriptor's output address is in bits 47:12 for a 4 KiB mapping.
- The attribute index is in bits 4:2 and selects an entry in `AS_MEMATTR`
  (index 0 is the non-cacheable entry, 1 the cacheable one, 2 the device
  one). Shareability is in bits 9:8 (`0b10` = outer-shareable on this
  configuration); execute-never is in bits 54:53.
- **Do not set the ARM access flag.** The reference explicitly skips
  `ARM_LPAE_PTE_AF` for Mali; the live descriptors on this board have bit 10
  clear. An access-flag fault model from a generic ARM MMU does not apply.
- The root table is 4 KiB and 4 KiB-aligned; each lower table is also 4 KiB.
  `AS_TRANSTAB` points at the root.

The live AS0/AS1 tables on this board confirm the layout: the root entry
points to a level-1 table, its entry 0 to a level-2 table, and that table's
entry 0x80 to a level-3 table whose entries are final descriptors such as
`0x00600000063762c1` (address `0x06376000`, outer-shareable, execute-never,
attribute index 0). The table descriptors carry the reference's software
`SW_SYNC` bit 55; that bit is not a hardware attribute.

FreeBSD's arm64 IOMMU driver has a separate Mali GPU page-table path
(`pmap_gpu_enter`) that corroborates the format **[BSD]**: it builds four
levels of 4 KiB tables, uses the block type `0x1` for the final Mali entry,
sets no access flag, and uses inner-shareable with stage-2 AP/XN bits. Linux
chooses outer-shareable on this unit; the shareability choice is software,
the descriptor shape is the hardware's. NetBSD carries only the panfrost UAPI
header and no panfrost driver; OpenBSD has no panfrost code.

`AS_MEMATTR` is a 64-bit register holding an 8-bit attribute per memory-type
index. The reference uses `0x88` (Mali's "implementation-defined" attribute,
also used for the non-cacheable and device indexes) and `0x8d` (write-allocate
for the cacheable index). Mali has **no true non-cacheable type**: the
"non-cacheable" index is an implementation-defined policy, so the GPU may
still cache the line. Explicit clean/invalidate at submission and completion
remains mandatory on this non-coherent board.

### Performance counters

The performance block is at `0x60`-`0x7c`:

| Offset | Name | Purpose |
|---|---|---|
| `0x60`/`0x64` | `GPU_PERFCNT_BASE` | counter buffer base, low/high |
| `0x68` | `GPU_PERFCNT_CFG` | mode (off/manual/tile), address space, counter set |
| `0x6c` | `GPU_PRFCNT_JM_EN` | job-manager counter enables |
| `0x70` | `GPU_PRFCNT_SHADER_EN` | shader counter enables |
| `0x74` | `GPU_PRFCNT_TILER_EN` | tiler counter enables |
| `0x7c` | `GPU_PRFCNT_MMU_L2_EN` | MMU/L2 counter enables |
| `0x90`/`0x94` | `GPU_CYCLE_COUNT` | cycle counter, low/high |
| `0x98`/`0x9c` | `GPU_TIMESTAMP` | timestamp, low/high |

A minimal profiling sequence: allocate a counter buffer reachable by the
GPU, write its base, set `PERFCNT_CFG` to manual mode with the address space,
enable the blocks of interest, clear the counters, run the job, issue
`GPU_CMD_PERFCNT_SAMPLE`, wait for the perfcnt interrupt, clean the caches,
and read the buffer. `GPU_STATUS` bit 2 reports that the counters are active.
The cycle counter is started and stopped with `GPU_CMD_CYCLE_COUNT_START` and
`_STOP` and read from `0x90`/`0x94`; the timestamp registers count
independently. The counter selector map per block is implementation-defined;
the reference enables all bits and reads the block's 64 counters **[GPL]**.

ARM's public Midgard counter dictionary groups the counters by block:

| Block | Example counters |
|---|---|
| Job manager | `GPU_ACTIVE`, `JS0/1/2_ACTIVE`, `IRQ_ACTIVE`, `JS0/1/2_TASKS` |
| Shader core (per core) | `FRAG_ACTIVE`, `COMPUTE_ACTIVE`, `TRIPIPE_ACTIVE`, `FRAG_PRIMITIVES`, `FRAG_QUADS_RAST`, `FRAG_THREADS`, `COMPUTE_TASKS`, `COMPUTE_THREADS`, `ARITH_WORDS`, `LS_WORDS`, `LS_ISSUES`, `TEX_WORDS`, `TEX_ISSUES`, and the LSC hit/miss/op counters |
| Tiler | `TI_ACTIVE`, `TI_POINTS`, `TI_LINES`, `TI_TRIANGLES`, `TI_PRIM_VISIBLE`, `TI_PRIM_CULLED`, `TI_PRIM_CLIPPED`, `TI_FRONT_FACING`, `TI_BACK_FACING` |
| L2 | `L2_READ_LOOKUP`, `L2_READ_HITS`, `L2_READ_SNOOP`, `L2_WRITE_LOOKUP`, `L2_WRITE_HITS`, `L2_WRITE_SNOOP`, `L2_EXT_READ_BEATS`, `L2_EXT_WRITE_BEATS`, and the external buffer-full/stall counters |

The dictionary does not publish the per-counter selector values or group
IDs, and it has no MMU counter block. A driver can still allocate a counter
buffer and enable the blocks, but naming the individual counters requires
ARM's performance-counter reference or a calibration run.

The vendor counter interface confirms the V5 block layout: four block types
(front-end, tiler, memory system, shader core), four 32-bit header words per
block and 60 counters per block. `PRFCNT_CONFIG` selects the logical counter
set (0 primary, 1 secondary, 2 tertiary) in its set-select field. Each block's
`*_EN` register is 32 bits and bit `n` enables the four counter slots
`4n`-`4n+3`; the `PRFCNT_EN` header is word 2 of the block and carries that
32-bit map. A measured dump on this GPU has seven blocks in the order JM,
tiler, L2/MMU, SC0, SC1, SC2, SC3. The counters are raw 32-bit counts and
saturate quickly; the measured example is in `mali-perfcnt-t860.md`, which
also holds the full T86x slot tables.

### Memory attributes

`AS_MEMATTR` packs an 8-bit attribute per page-table level. The fields the
driver needs:

| Field | Bits | Meaning |
|---|---|---|
| inner allocation | 3:2 | implementation-defined or explicit read/write allocate |
| shareability | 5:4 | Midgard-inner, CPU-inner, or CPU-inner with shader coherency |
| cache policy | 7:6 | shared, non-cacheable, write-back, or fault |

On this board the GPU is not coherent with the CPU (no `dma-coherent` in the
device tree). Buffers that the CPU writes must be cleaned before the GPU reads
them, and GPU-written buffers must be invalidated or flushed before the CPU
reads them, unless the buffer is mapped non-cacheable. The reference selects
"none" coherency in `GPU_COHERENCY_ENABLE` when the device is not coherent
**[GPL]**.

## Observed state on Debian

Debian 13, kernel 6.12.115, 2026-11-26, from the panfrost probe log and sysfs:

    mali-t860 id 0x860 major 0x2 minor 0x0 status 0x0
    features: 00000000,00000407, issues: 00000000,24040400
    Features: L2:0x07120206 Shader:0x00000000 Tiler:0x00000809
              Mem:0x1 MMU:0x00002830 AS:0xff JS:0x7
    shader_present=0xf l2_present=0x1

That gives `GPU_ID = 0x08602000` (model `0x0860`, revision `0x2000`), four
shader cores, one core group, one tiler, one L2, eight address spaces and
three job slots. The MMU reports 48 virtual-address bits and 40
physical-address bits (`0x2830`: low byte `0x30` = 48, next byte `0x28` = 40).
`GPU_AS_PRESENT = 0xff` is more address spaces than the three job slots need;
the driver allocates them on demand.

### Register state on this unit

Read 2026-11-27 with the GPU kept runtime-active, using a read-only kernel
module. These are the values a driver should expect at rest after the
reference has initialised the GPU:

| Register | Value | Meaning |
|---|---|---|
| `GPU_L2_FEATURES` | `0x07120206` | L2 configuration |
| `GPU_CORE_FEATURES` | `0x00000000` | shader-core configuration |
| `GPU_TILER_FEATURES` | `0x00000809` | tiler configuration |
| `GPU_MEM_FEATURES` | `0x00000001` | core groups are L2-coherent |
| `GPU_THREAD_MAX_THREADS` | `0x00000100` | 256 threads per core |
| `GPU_THREAD_MAX_WORKGROUP_SIZE` | `0x00000100` | 256 |
| `GPU_THREAD_MAX_BARRIER_SIZE` | `0x00000100` | 256 |
| `GPU_THREAD_FEATURES` | `0x0a040400` | thread features |
| `GPU_TEXTURE_FEATURES(0..3)` | `0x01ffffde`, `0x0000ffff`, `0x9f81ffff`, `0` | per-slot texture features |
| `GPU_JS_FEATURES(0..2)` | `0x0000020e`, `0x000001fe`, `0x0000007e` | per-slot job features |
| `GPU_STATUS` | `0x00000000` | idle, perfcnt off (`0x00000009` under load) |
| `GPU_LATEST_FLUSH_ID` | `0x00000000` | no flush ID |
| `GPU_COHERENCY_FEATURES/ENABLE` | `0x00000000` / `0x00000000` | not implemented |
| `GPU_JM_CONFIG` | `0x00000038` | throttle limit reads back as 7 |
| `GPU_SHADER_CONFIG` | `0x00010000` | allow attribute types |
| `GPU_TILER_CONFIG` | `0x00000001` | tiler clock-gate override |
| `GPU_L2_MMU_CONFIG` | `0x00000000` | default external limits |
| `JOB_INT_MASK` | `0x00070007` | done/error for slots 0-2 |
| Slot 0 `HEAD`/`TAIL` | `0x0a004700` | current descriptor |
| Slot 1 `HEAD`/`TAIL` | `0x0a004440` | current descriptor |
| Slot 0/1 `AFFINITY` | `0x0000000f` | all four shader cores |
| Slot 0/1 `CONFIG` | `0x00003301` at rest, `0x00003300` under load | address space 1 at rest, 0 under load; clean/invalidate on both ends |
| Slot 0/1 `STATUS` | `0x00000000` at rest; slot 0 `0x00000008` under load | no error; `0x08` is the ACTIVE code |
| `MMU_INT_MASK` | `0x00ff00ff` | fault interrupts for all 8 address spaces |
| AS0 `TRANSTAB` | `0x05d99007` | table + read-inner, no share-outer |
| AS1 `TRANSTAB` | `0xe8eb7007` | table + read-inner, no share-outer |
| AS0/1 `MEMATTR` | `0x00888d88` | NC `0x88`, cache `0x8d`, device `0x88` |
| AS0/1 `STATUS` | `0x00000000` | idle |
| AS0/1 `TRANSCFG` | `0x00000000` | legacy address mode |
| AS0 `FAULTSTATUS`/`ADDRESS` | `0x00000000` / `0` | no fault |
| Page-table root entry | `0x00800000097a7003` | table at `0x097a7000` (bit 55 is the software sync bit) |
| Page-table final entry | `0x00600000063762c1` | address `0x06376000`, outer-shareable, execute-never, attribute index 0 |

`GPU_PWRON`/`GPU_PWROFF`/`GPU_PWRACTIVE` read as zero because the power
bitmaps are write-only or only meaningful during a transition; use the
per-unit READY bitmaps to check that the units are up.

Under a short `glxgears` run (2026-11-27, 64x64 window), the same reads gave
`GPU_STATUS = 0x00000009`, `JOB_INT_JS_STATE = 0x00000002` (slot 1 busy),
slot 0 `HEAD = TAIL = 0x0b3786c0` with `STATUS = 0x08` (ACTIVE), and slot 1
`HEAD = TAIL = 0x0a1e5800` with `STATUS = 0`. Both slots used address space
0. This confirms slot 1 is the vertex-tiler path and slot 0 the fragment
path for a simple frame, and that the live `JS_CONFIG` low nibble is the
address-space number.


Other observed values:

| Item | Value |
|---|---|
| `ACLK_GPU` at probe | 500 MHz |
| `ACLK_GPU` in `clk_summary` | 200 MHz |
| `ACLK_GPU` devfreq range | 200-800 MHz, `simple_ondemand` |
| GPU OPP voltages | 825 mV (200-400), 875 mV (500), 925 mV (600), 1.1 V (800) |
| `vdd_gpu` | 825 mV, range 712-1500 mV |
| GPU consumer range | 825-1150 mV |
| Driver | panfrost 1.2.0, DRM minor 1 |

The two clock rates are not a contradiction to resolve by picking one: the GPU
clock is dynamic on this board and the driver may change it. The register map
above is what matters for a new driver; read the mux and divider before
writing them.

The kernel log does not show a firmware load for this GPU. The Midgard job
manager is driven directly by the kernel; the firmware-based control processor
arrives with Bifrost. A RenkuOS driver therefore needs no firmware blob for
the T860.

### RenkuOS P1 (2026-11-28)

The RenkuOS `mali` driver attaches to the FDT node, maps the GPU, CRU and PMU
windows, publishes `/dev/gpu/mali`, and does no hardware access at attach. The
sequence is userland-triggered: `echo on|p1|off > /dev/gpu/mali`, with the
report returned by `cat`. This avoids the boot hang the first version caused
by reading the GPU before the domain and clocks were up.

Verified on the board (2026-11-28), with the GPU left powered and clocked:

- `CLKSEL_CON(13) = 0x000361`: NPLL parent, divider 2, 500 MHz. The GPU gates
  read zero (on) and `PMU_PWRDN_ST` bit 15 cleared (domain already on after a
  cold boot).
- `GPU_ID 0x08602000`; the feature and thread registers match the Debian
  table above exactly.
- Soft reset completes (`GPU_INT_RAWSTAT` bit 8 set, `GPU_STATUS` zero).
- Units: present `0xf` shader / `0x1` tiler / `0x1` L2; power-on completes and
  the ready bitmaps match.
- After the units are up, the configuration registers read back
  `JM_CONFIG 0x000038`, `SHADER_CONFIG 0x010000`, `TILER_CONFIG 0x000001`,
  matching the Debian values.

The configuration registers are at `0xf00`/`0xf04`/`0xf08`; an early version
used `0xf0`/`0xf4`/`0xf8` and the writes were lost. The driver applies the
quirks after the unit power-on, which is the reference's working order.
`off` restores the saved CRU gate, clock-select and PMU state; the driver only
powers the domain down again if it powered it up.

### RenkuOS P2 (2026-11-28)

The first memory-management increment is verified. The driver allocates a
64 KiB physically-contiguous buffer object, fills it with a CPU pattern,
cleans the lines with `dc civac`, builds a four-level LPAE walk in a 16 KiB
contiguous area, and maps the first 4 KiB page at GPU VA `0x80000` in AS0:

```text
mmu: BO 65536 bytes phys 0x16be000 gpu 0x80000
mmu: tables phys 0x1503000 L0[0] 0x1504003 L1[0] 0x1505003
  L2[0] 0x1506003 L3[128] 0x600000016be2c1
mmu: AS0 TRANSTAB 0x1503003 MEMATTR 0x888d88 TRANSCFG 0x0
  STATUS 0x000000 FAULTSTATUS 0x000000 update ok
```

The final descriptor has the block type, attribute index 0, outer-shareable,
access bits 7:6 set, XN bits 54:53 set and no ARM access flag, matching the
live Debian example. `AS_COMMAND_UPDATE` completes with the status and fault
registers clear.

`AS_TRANSTAB` is written with only the table mode bits (`0x3`). Debian's live
table pointer has bit 2 set (`0x7`), which marks table walks as inner-cacheable;
that is worth adopting once the first GPU job reads the buffer. The CPU-side
mapping of the buffer to userspace is still a proposal (Q-001), so this
increment proves the tables and the address-space update, not GPU-side
translation.

### RenkuOS P3 (2026-11-28)

A write-value job now runs through the mapped buffer and completes. The
driver builds a 64-byte job descriptor from Mesa's Midgard v5 layout (MIT
genxml):

- Header flags `0x5`: 64-bit job (bit 0) and type 2 (write value, bits 1-7);
  the fault pointer is a mapped GPU address rather than zero, so a fault
  cannot cascade into an unmapped write; next and dependencies are zero.
- Payload at offset 32: the target GPU address `0x80100` (a 64-bit GPU VA) and
  type 3, "zero".

Submission uses slot 0 with affinity `0xf`, `JS_CONFIG 0x3300` (address space
0, clean and invalidate on both ends, priority 0, matching the live Debian
value), and the staging registers: `JS_HEAD_NEXT`, `JS_AFFINITY_NEXT`,
`JS_CONFIG_NEXT`, then `JS_COMMAND_NEXT = 1` (start).

Verified:

```text
job: slot 0 chain 0x80000 target 0x80100 value 0xdeadbeef -> 0x000000
job: rawstat 0x000001 stat 0x000000 JS_STATUS 0x000000 JS_STATE 0x000000 -> done
P3 done; write-value job completed and read back
```

The buffer's initial pattern at offset `0x100` is `0x03030303`, and the driver
writes `0xdeadbeef` there before submission, so the zero readback is the GPU's
write. The CPU cleans the descriptor and target before the job and cleans and
invalidates the buffer after it, which is the path a non-coherent GPU needs.
This proves MMU translation, job submission, completion and readback; the
shader path (a fragment or compute job) is still ahead.

### RenkuOS P4 (2026-11-28)

The fault path is verified with an injected translation fault. The driver
masks the GPU, job and MMU interrupt outputs, clears their raw status, and
submits the same write-value job with the target set to the second page of the
buffer (`0x00082000`), which the address space deliberately does not map. A
1 s watchdog covers a job that never completes; on expiry the driver issues a
live hard stop before resetting.

Observed:

```text
fault: target 0x82000 (unmapped); job WATCHDOG
fault: rawstat 0x000000 stat 0x000000 JS_STATUS 0x00000008 JS_STATE 0x00000001
fault: GPU_INT_RAWSTAT 0x00000000 GPU_FAULT_STATUS 0x00000000 GPU_FAULT_ADDRESS 0x0
fault: MMU_RAWSTAT 0x00000001 MMU_STAT 0x00000000
  AS0_FAULTSTATUS 0x7c0003c3 AS0_ADDRESS 0x00082000 extra 0x0
fault: watchdog hard-stop, JS_STATUS 0x00000008 JS_STATE 0x00000001
fault: captured; resetting
recover: valid job done, target 0xdeadbeef -> 0x00000000 (JS_STATUS 0x00000000)
P4 done; fault captured and GPU recovered
```

Interpretation:

- `AS0_FAULTSTATUS` low byte `0xc3` is `TRANSLATION_FAULT_3`, bits 9:8 = `0b11`
  is a write access, and the fault address is the unmapped `0x82000`. The
  fault is confined to AS0: `GPU_FAULT_STATUS` stays zero, matching the
  reference's observation that a bad pointer surfaces as an MMU fault rather
  than a top-level GPU fault.
- The faulting job does **not** raise the job-manager error bit for this
  write-value case; it stays `ACTIVE` (`JS_STATUS` bit 3, `JS_STATE` bit 0).
  The watchdog, not the error interrupt, is what catches it.
- A live hard stop (`JS_COMMAND = 3`) after the watchdog did not clear the busy
  state; the subsequent soft reset did. The recovery sequence (reset, unit
  power/configuration, MMU rebuild, valid job) completed and the buffer read
  back zero.
- The interrupt masks stay zero throughout, so the fault cannot reach an
  interrupt line that no driver owns.

### RenkuOS P2 userspace ABI (2026-11-29)

The driver exposes the draft v0 interface from ADR 0008 as private ioctls on
`/dev/gpu/mali`: `VERSION`, `VM_CREATE`/`VM_DESTROY`, `ALLOC`/`FREE`, ranged
`SYNC`, synchronous `SUBMIT` and `FENCE_WAIT`. `VERSION` reports the ABI
version, GPU id, capability bits, the VA window (`0x100000` + `0x100000`) and
the maximum BO size (1 MiB). `ALLOC` builds a page-backed BO from a cloneable
area, fills the per-page PTEs and maps it into the calling team; `FREE` unmaps
the GPU range and deletes the source area while clones keep the pages. Every
entry point validates its flags and handles; text commands and ioctls are not
mixed within one client session.

The userland smoke test (64 KiB BO, write-value chain, sync out, submit, fence
wait, ranged sync back, read back, free) on the Pinebook Pro:

```text
abi 0.1 gpu 0 caps 0x7 va 0x100000+0x100000 max bo 1048576
vm 1
bo 1 va 0x100000 map 0xcd3cf80000 size 65536 area 51365
submit rc 0 fence 1 status 0
readback 0 (expected 0)
```

The GPU id reads zero in `VERSION` only because no hardware access has happened
yet; it reports `0x08602000` once the device is up. Three consecutive runs pass,
and a run after the P4 fault/reset recovery also passes, so the recovered device
is usable. The first hardware iteration failed in `ALLOC`: the legacy
`get_memory_map()` returns `B_OK`, not an entry count, and appends a terminator;
the driver uses `get_memory_map_etc()` with an in/out count.

The ABI is a spike interface under the draft ADR 0008, not a stable UAPI.

## Initialisation sequence

The order below is the hardware's; the reference follows it **[GPL]**.

1. **Claim resources.** Map the 64 KiB register window, take the `job`, `mmu`
   and `gpu` interrupts, get `ACLK_GPU`, the `vdd_gpu` regulator and the
   `PD_GPU` power domain. The device tree claims no reset line; the CRU's GPU
   resets exist if a hard block reset is needed.
2. **Power the rail and domain.** Enable `vdd_gpu`, then attach and enable the
   power domain. The rail is always-on in the device tree, but enable it
   explicitly. Poll the domain status; the PMU firmware performs the
   transition.
3. **Enable the clock.** Program `CLKSEL_CON(13)` (mux and divider), then
   clear the pre-clock gate, the `ACLK_GPU` gate, and the performance/GRF
   gates if the driver uses them. Read back. Keep the clock enabled while
   touching GPU registers: register accesses to an unclocked block can stall
   the bus (inferred from the same failure mode on the VOP).
4. **Mask and clear interrupts.** Write 0 to `GPU_INT_MASK`, then write all
   ones to `GPU_INT_CLEAR`. Clear `RESET_COMPLETED` specifically before the
   reset so the poll cannot see a stale bit.
5. **Reset.** Write `GPU_CMD_SOFT_RESET`; poll `GPU_INT_RAWSTAT` for
   `RESET_COMPLETED`. The reference allows 10 ms with a 10 µs interval. On
   timeout, write `GPU_CMD_HARD_RESET` and poll for 1 s with a 100 µs
   interval. A hard reset that also times out means the clock or power domain
   is wrong, not that the GPU is broken.
6. **Clear and configure interrupts.** Clear all bits, then enable the fault,
   multiple-fault, performance-counter and cache-clean bits. Leave the
   power-change bits masked unless the driver implements power-state
   tracking.
7. **Read the feature registers** (`0x00`-`0x1c`, `0x0a0`-`0x0ac`, the
   present bitmaps). Verify the model is `0x860` and the revision is
   understood. Derive the DMA mask from the MMU's physical-address bits. A
   wrong `GPU_ID` almost always means the clock or power domain is not up, or
   the register window is wrong.
8. **Apply the revision quirks.** For a T860 at revision `0x2000` or later,
   program `JM_CONFIG` with the maximum job-throttle limit (`0x3f` in bits
   8:3, giving `0x1f8` when no other field is set) **[GPL]**. On this unit
   that write reads back as `0x38`: only the low three throttle bits appear
   implemented, so read the register back rather than assuming `0x1f8`. For
   T76x/T8xx shader cores, `SHADER_CONFIG` needs the "allow attribute types"
   bit (bit 16, `0x10000`) **[GPL]**. Set `TILER_CONFIG` bit 0 (`0x1`)
   because this unit has issue T76X_3953 **[GPL]**. Do not set the IDVS group
   size (the feature is absent), do not enable flush reduction, and do not
   unlock the power override registers: the `PWR_KEY`/`PWR_OVERRIDE` sequence
   is only needed on the Amlogic T820/G31/G52 variants, not the T860
   **[GPL]**.
9. **Power the GPU units.** Write the L2 present bitmap to `L2_PWRON` and poll
   `L2_READY` until it matches (20 ms). Then shader cores, then the tiler
   (the tiler's reference timeout is 1 ms). On this board the bitmap is
   `0xf` for shaders, `0x1` for tiler and L2.
10. **Initialise the MMU.** For the first address space, build LPAE tables,
    write `AS_TRANSTAB` with address mode `0b11`, `AS_MEMATTR` with the chosen
    cache policy, `AS_TRANSCFG` with mode 0, then issue `AS_COMMAND_UPDATE`.
    Wait for `AS_STATUS` to go idle. Map at least one buffer and translate a
    GPU address to prove the tables are correct.
11. **Initialise the job slots.** Write each slot's affinity to
    `shader_present`, its `JS_CONFIG` (start/end flush, thread priority), and
    leave `JS_COMMAND_NEXT` at 0. Enable the job interrupt bits for the slots
    in use.
12. **Run a first job.** Submit a chain that the driver understands (for
    example, the Mesa "clear" job) and wait for the completion interrupt. Only
    then expose the device to userspace.

The firmware may have left the GPU powered but idle, with the clock at some
rate and the registers in an unknown state. The reset in step 5 makes the
starting state deterministic. Unlike the display path, there is nothing to
preserve: no other consumer is using the GPU at handover.

## Runtime operations

### Submitting a job chain

1. Ensure the buffer holding the chain and its referenced state is in
   GPU-accessible memory. Either allocate it physically contiguous below the
   GPU's physical-address limit, or map it through the GPU MMU and pass the
   GPU virtual address.
2. Make the CPU writes visible: clean the cache for the chain and its data,
   or use a non-cacheable mapping. The GPU is not coherent on this board.
3. Select a free job slot and an address space. Write `JS_HEAD_NEXT` with the
   chain's start address, `JS_AFFINITY_NEXT` with the shader mask,
   `JS_CONFIG_NEXT` with the flush policy and priority, and finally
   `JS_COMMAND_NEXT = START`.
4. The job manager reads the chain, dispatches the descriptors and raises
   `JOB_INT_STAT` bit `j` on completion or bit `j + 16` on error.
5. In the interrupt handler, read `JOB_INT_STAT`, handle any error bit first,
   then write the combined mask (`0x10001 << j`) to `JOB_INT_CLEAR` for each
   slot handled. The clear write also samples `JS_STATE`, so read
   `JOB_INT_JS_STATE` immediately afterwards if the driver needs to know
   whether the slot is still busy.
6. On success, the driver may hand the finished buffer back to userspace. If
   the CPU will read it, invalidate or flush the CPU cache for that range, or
   issue `AS_COMMAND_FLUSH_MEM` for the address space and wait for it to
   complete.

`JS_TAIL` and `JS_HEAD` are read-only mirrors of the current descriptor
position; they are useful for diagnostics and for recovering the chain
address after a fault. They are not a substitute for the software queue.

### Stopping a slot

Write `JS_COMMAND_NEXT = SOFT_STOP` to let the current descriptor finish, or
`HARD_STOP` to abort immediately. Then wait for `JOB_INT_JS_STATE` to show the
slot idle (up to about 100 ms in the reference) and clear the interrupt bits
**[GPL]**. After a hard stop, reset the slot's software state and requeue or
fail the jobs that were in flight. A hard stop mid-frame can leave the tiler
and the fragment job out of step; the next frame must start a fresh
vertex-tiler/fragment pair.

### MMU maintenance

- **Map or unmap pages**: modify the LPAE tables, then lock the affected
  region in `AS_LOCKADDR` and issue `AS_COMMAND_FLUSH_PT`. Wait for
  `AS_STATUS` to go idle.
- **Before the CPU reads GPU output**: issue `AS_COMMAND_FLUSH_MEM` (waits for
  outstanding GPU accesses, flushes L1 and L2, then the region) and wait for
  idle. This is the reliable barrier; a plain cache invalidate on the CPU side
  is not enough if the GPU's L2 holds dirty lines.
- **Address-space switch**: write the new `TRANSTAB`/`MEMATTR`/`TRANSCFG`,
  issue `AS_COMMAND_UPDATE`, wait for idle. A job slot uses whatever address
  space was current when its `START` was committed; do not switch the space
  under a running slot.
- **Disable**: flush memory, zero `TRANSTAB` and `MEMATTR`, set `TRANSCFG` to
  the unmapped mode, and update.

### Cache operations

- `GPU_CMD` 7 cleans the GPU caches and raises `CLEAN_CACHES_COMPLETED`; 8
  cleans and invalidates. Neither is a substitute for CPU cache maintenance.
- `AS_COMMAND_FLUSH_MEM` (5) waits for outstanding GPU memory accesses,
  flushes the L1 caches and the L2, then issues the region flush. Use it
  before the CPU reads GPU-written memory, and wait for `AS_STATUS` to go
  idle.
- `AS_COMMAND_FLUSH_PT` (4) flushes the page-table walker after a mapping
  change.
- This GPU has no flush reduction (feature bit 4 absent). Every job's start
  and end flush is a full clean/invalidate, `JS_CONFIG` bit 14 must stay 0,
  and the flush-ID registers are unused.
- The board is non-coherent. Clean the CPU cache for buffers the CPU wrote
  before submit, and invalidate or flush before the CPU reads GPU output.
  Mapping buffers through the "non-cacheable" `AS_MEMATTR` index does not
  guarantee that the GPU will not cache them.

### Faults

Two levels exist:

| Fault | Where reported | What it means |
|---|---|---|
| GPU fault | `GPU_INT_RAWSTAT` bit 0, `GPU_FAULT_STATUS`/`GPU_FAULT_ADDRESS` | the job manager or a core hit an invalid condition outside the MMU, for example a malformed descriptor or a bad state pointer |
| MMU fault | `MMU_INT_RAWSTAT` bit for the address space, `AS_FAULTSTATUS`/`AS_FAULTADDRESS` | a GPU access missed the page tables or violated the memory attributes |

For either, capture the status, address and the slot's `JS_STATUS`/`JS_HEAD`
before clearing anything. `JS_STATUS` is itself an exception code from the
table above: `0x03` (`STOPPED`) means the job can resume from the recorded
head/tail, `0x04` (`TERMINATED`) means a hard stop canceled it, and codes
`0x40` and above are faults. On a fault, the job that faulted (and usually the
whole chain) is not recoverable; the safe path is to stop the slots, reset the
GPU, and reinitialise the MMU and slots. Log the slot, the address space, the
raw exception code and the fault address so userspace can attribute the error
to a context.

The reference only forces a full GPU reset for `JOB_BUS_FAULT` on the one GPU
issue that requires it, and otherwise reports the fault to the job's fence
**[GPL]**. A new driver may reset conservatively after any fault; if it wants
to match the reference, distinguish the resumable `STOPPED` case from the
terminal cases first.

Recovery classes:

| Status | Class | Recovery |
|---|---|---|
| `0x00` OK, `0x01` DONE | success | complete the job |
| `0x02` INTERRUPTED | non-fault, incomplete | the reference signals the fence; a new driver should fail or requeue the job |
| `0x03` STOPPED | resumable | update the chain head from `JS_TAIL`, do not signal success |
| `0x04` TERMINATED | canceled | fail the fence as canceled |
| `0x08` ACTIVE | still running | wait or time out |
| `0x05` KABOOM, `0x06` EUREKA | fatal | reset the GPU |
| `0x40`-`0x5b` job/instruction/data/tiler/address faults | terminal for the job | fail the fence; reset if the slot or GPU does not resume |
| `0x60`/`0x61` OOM | terminal for the context | fail the job; reset the context |
| `0x7f` UNKNOWN | unknown | reset |
| `0x80` DELAYED_BUS_FAULT | bus | reset |
| `0x88`-`0x8a` shareability/cacheability | memory attribute | fix the mapping; reset the AS or GPU |
| `0xc0`-`0xc7` translation faults | MMU page fault | the reference can map the faulting page and resume; otherwise terminal |
| `0xc8`-`0xef` permission/transtab/access-flag/address-size/memory-attribute | MMU terminal | reset the AS or GPU |
| top-level `GPU_FAULT_STATUS` (not a `JS_STATUS`) | GPU fault | mask, capture, and reset if the job does not complete |

The MMU interrupt is per address space. A translation fault may be handled by
filling the missing page and retrying; the reference does this for
`exception_type & 0xF8 == 0xC0` when only one AS is faulting. Any other MMU
fault, or a second fault on the same AS, is terminal and the reference stops
using that AS until it is re-enabled. A failed job that never raises an
interrupt is caught by the scheduler timeout, which resets the GPU.

A controlled fault on 2026-11-27 (fragment job with framebuffer pointer
`0xdead0000`, submitted through the panfrost render node) produced:

    Unhandled Page fault in AS0 at VA 0x00000000DEAD0000
    raw fault status: 0xD002C1
    decoded fault status: SLAVE FAULT
    exception type 0xC1: TRANSLATION_FAULT_1
    access type 0x2: READ
    source id 0xD0
    js fault, js=0, status=JOB_BUS_FAULT, head=0x2000000, tail=0x2000000

This confirms the `AS_FAULTSTATUS` decode: low byte `0xC1` is
`TRANSLATION_FAULT_1`, bits 9:8 `0x2` are READ, bit 10 clear is a slave fault,
and bits 31:16 `0xD0` are the source ID. The job failed with `JOB_BUS_FAULT`,
the wait on the BO returned, and the GPU was not reset; the fault was confined
to the submitting context. A bad framebuffer pointer therefore shows up as an
MMU translation fault followed by a job bus fault, not necessarily as a
top-level `GPU_FAULT_STATUS`.

The vendor `GPU_FAULTSTATUS` at `0x3c` has a full field map:

| Bits | Field | Meaning |
|---|---|---|
| 7:0 | exception type | exception code from the table above |
| 9:8 | access type | 0 atomic/read-write, 1 execute, 2 read, 3 write |
| 10 | address valid | `GPU_FAULTADDRESS` is meaningful |
| 11 | JASID valid | the address-space ID field is meaningful |
| 15:12 | JASID / address space | which address space faulted |
| 31:16 | source ID | which master raised the fault |

The vendor header defines these fields even though the mainline driver only
prints the low-byte exception name and the raw value. Use the JASID and source
ID fields to attribute a top-level GPU fault to a context.

A GPU fault with an address that looks like a CPU physical address usually
means the MMU was bypassed (address mode identity or translation disabled) or
the wrong address space was current. An MMU fault on a buffer the driver
believes is mapped usually means the tables were updated without
`AS_COMMAND_UPDATE` or `FLUSH_PT`, or the CPU cache still holds a stale table
line. An `ACCESS_FLAG` or `PERM_FAULT` points at a descriptor whose access
flag or permission bits are wrong, not at a missing page.

### Power management

To idle the GPU:

1. Stop the slots and wait for idle.
2. Flush memory for each address space in use.
3. Power off shader cores, tiler and L2 (in that order in the reference) and
   poll the transition bitmaps.
4. Disable the power domain, then the clock, then the regulator.

Resume reverses the order: regulator, domain, clock, reset, features, quirks,
unit power, MMU, slots. Registers other than the feature and present bitmaps
do not survive a power-domain off; save and restore the driver's
configuration rather than assuming it persists.

The board has `dynamic-power-coefficient` and two cooling cells. The GPU
clock is DVFS-managed by the `simple_ondemand` devfreq device over the
200-800 MHz OPP table, and the GPU thermal zone at 75 °C is one of its cooling
devices. A driver that implements DVFS must coordinate with the thermal zone;
the minimum correct behaviour is to use the existing OPP table and not fight
the governor.

### Buffer sharing with the display

A panfrost GEM object can be exported as a dma-buf, and the rockchip DRM/VOP
driver can import a dma-buf into a framebuffer and plane. Zero-copy scanout is
possible when the buffer's format is one the VOP window supports (XRGB8888/
ARGB8888, or NV12/NV15 for YUV), its stride meets the VOP's alignment rule,
and the same pages are mapped in the VOP's IOMMU domain.

A direct test shows that the kernel zero-copy path works. A panfrost buffer
object was allocated, filled by the CPU, exported as a dma-buf, imported into
the rockchip DRM device, added as a linear XRGB8888 framebuffer, set on
connector 53 / CRTC 38, and page-flipped to a dumb buffer; the flip event
arrived inside the 2 s timeout. A dumb-buffer-only set-CRTC and flip also
completed, so the VOP page-flip mechanism itself is sound. NetBSD's `rk_vop`
plane supports only linear ARGB8888/XRGB8888 **[BSD]**, matching the format
used here.

The full display path is stable in longer runs. With stdin held open,
`kmscube` showed a stable spinning cube for about 45 seconds; a dumb-buffer
pattern of eight vertical colour bars held for 40 seconds. Earlier short
`kmscube` runs ended because stdin hit EOF or the timeout fired, not because
presentation failed. `modetest -s` flashes the bars only because it exits and
hands the display back; it does not hold the pattern. The GPU→VOP path
therefore works both through the direct panfrost dma-buf import and through
the Mesa/GBM surface route; a RenkuOS compositor can rely on the kernel
zero-copy contract.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| `GPU_ID` reads 0 or all ones | clock or power domain off, wrong base | gates, PMU status, supply |
| soft reset never completes | clock gated, domain off, or GPU hung | clock readback, PMU status, try hard reset |
| hard reset also fails | power/clock not actually on | rail voltage, domain status, `ACLK_GPU` divider |
| `GPU_ID` model is not `0x860` | wrong register window or SoC | device tree, base address |
| L2/shader/tiler never ready | reset skipped, or power bitmap wrong | present bitmap, `PWRTRANS`, reset completion |
| `AS_ACTIVE` stuck | MMU command never completed, GPU hung | reset the GPU; do not keep writing commands |
| job interrupt never arrives | slot not started, interrupts masked, chain address wrong | `JS_COMMAND_NEXT`, `JS_STATUS`, `JOB_INT_MASK`, chain address inside a mapped buffer |
| job error bit set | malformed chain or unsupported job | `JS_STATUS`, `JS_HEAD`, GPU fault registers |
| MMU fault on a mapped buffer | stale tables or missing flush | `AS_TRANSTAB`, `AS_COMMAND_UPDATE`, `FLUSH_PT` |
| data read back is stale | CPU cache vs GPU writes | `AS_COMMAND_FLUSH_MEM`, or map non-cacheable |
| GPU hangs under sustained load | job throttle not programmed on revision 2.0 | `JM_CONFIG` bits 3-8 |
| colours or geometry wrong, no fault | userspace job chain, not the kernel | Mesa job dump, shader compiler |

## Quirks and unknowns

- **quirk (observed):** the T860 on this board reports revision `0x2000`, the
  revision at which the reference enables the job-throttle workaround. A
  driver that omits it may pass light tests and hang under load.
- **quirk (observed):** writing the reference's `JM_CONFIG` job-throttle value
  `0x1f8` reads back as `0x38` on this unit. Only bits 5:3 appear implemented;
  read the register back and do not assume the full six-bit field survives.
- **quirk (observed):** the feature bitmap has no coherency register and no
  flush reduction. Do not write `GPU_COHERENCY_ENABLE` (`0x304`), do not set
  `JS_CONFIG` bit 14, and do not use the flush-ID registers.
- **quirk (inferred):** `GPU_STATUS` bit 3 has no vendor name. It is set
  while graphical jobs run, clear when the GPU is powered but idle, and clear
  while only the cycle counter runs; treat it as a job-active flag.
- **quirk (observed):** issue 10883 means a job-completion interrupt can be
  lost. A completion path that only waits for the interrupt can hang; add a
  timeout or watchdog and recover by stopping the slot and resetting.
- **quirk (observed):** issue 9435 gives the compute endpoint a 4-deep task
  queue, so a soft stop can take up to four tasks to complete. Do not size
  the stop timeout for one job.
- **quirk (observed):** issue TMIX_8438 can report `STOPPED` for a job that a
  following hard stop terminated. After a hard stop, treat `STOPPED` as the
  cancelled result, not as success.
- **quirk (observed):** the GPU clock is DVFS-managed between 200 and 800 MHz
  by `simple_ondemand`, but the OPP labels are nominal. Measured with
  `clk_summary`: the "200 MHz" OPP runs `aclk_gpu` at **297 MHz** and the
  "600 MHz" OPP at **594 MHz**. Read the clock rate back; do not derive job
  timing from the devfreq label or from a hard-coded value.
- **quirk (inferred):** `GPU_AS_PRESENT = 0xff` gives eight address spaces
  for three slots. Address spaces are a shared resource; a context switch is
  cheap only while a free space exists, otherwise the driver must wait or
  evict.
- **quirk (observed):** no firmware blob is loaded and the device tree claims
  no reset line. A driver must not wait for a firmware boot or toggle a reset
  GPIO; the CRU's GPU resets are available if a block-level reset is needed.
- **quirk (inferred):** the GPU is not DMA-coherent with the CPU (no
  `dma-coherent` property). All shared buffers need explicit cache
  maintenance, and the MMU attributes should not promise coherency the board
  does not have.
- **unknown:** the upper bits of `GPU_FAULT_STATUS` beyond the low-byte
  exception code. The reference decodes only the low byte and logs the raw
  value; a new driver should do the same until ARM's full field layout is
  available.
- **unknown:** whether the PMU firmware on this board ever powers `PD_GPU`
  down on its own when Linux is not using it. If it does, the driver must
  tolerate a domain that is off at probe.
- **measured:** sustained load holds the GPU at its 800 MHz OPP without
  throttling: a shader-only run held 800 MHz at 47.5-49.4 °C, and the
  two-minute CPU-plus-GPU soak reached 58.9 °C on the GPU zone with no cooling
  state. The trips are far away at room temperature; see `thermal-power.md`.
  A RenkuOS driver should still use the existing OPP table rather than invent
  one.

## Test plan

1. **Identity.** With the clock and domain on, read `GPU_ID`, the feature
   registers and the present bitmaps. Success: model `0x860`, revision
   `0x2000` (or a known later value), four shader bits, one tiler, one L2,
   three job slots, eight address spaces, and MMU widths matching the
   observation.
2. **Reset.** Issue a soft reset; `RESET_COMPLETED` arrives within 10 ms.
   Repeat after a hard reset. Success: the bit arrives both times and the
   feature registers read the same afterwards.
3. **Power.** Power the units off and on; poll the transition bitmaps.
   Success: ready follows the written bitmap within the timeouts and no
   unrelated unit changes state.
4. **MMU.** Build a table, map one page, and have a trivial job read it.
   Success: no MMU fault and the expected data appears. Then unmap it, flush,
   and read again: success is an MMU fault at the expected address, proving
   the flush works.
5. **Job completion.** Submit a chain that does nothing but is well formed.
   Success: the done bit for the slot is set, `JS_STATUS` shows no error, and
   clearing the bit lets the next job run.
6. **Fault path.** Submit a chain with a deliberately invalid descriptor.
   Success: the GPU or MMU fault bit is set, the fault address is captured,
   and the driver resets and recovers without a system hang.
7. **End-to-end.** Build Mesa's panfrost Gallium driver against the kernel
   interface and render a triangle with the softpipe/llvmpipe result as the
   reference image. Success: pixel-exact or within the expected rasterisation
   tolerance.
8. **Regression minimum.** Identity, one reset, one job, one MMU fault, and
   one triangle. Those cover the clock/power path, the job manager, the MMU
   and the userspace interface.

## Open questions

1. The T86x counters have been dumped successfully; the dump order is JM,
   tiler, L2/MMU, then SC0-3, and the counters are raw 32-bit counts that
   saturate quickly. `mali-perfcnt-t860.md` records the measured example and
   the AXI/L2 beat interpretation. The residual is the exact units for the
   non-beat counters and the meaning of the three unused counters in an
   enabled group.
2. The shader ISA and polygon-list layout are described at the architectural
   level in `mali-midgard-isa.md`; the complete opcode/control-word bitfields
   and the opaque per-tile body remain Mesa/hardware-private. The descriptor
   header, job types, chain rules and tiler heap sizing are documented here,
   and `3d-stack.md` records the Mesa source boundary.

Thermal margin is tabled: a two-minute prime-plus-shader soak reached 65.6 °C
on the CPU zone and 58.9 °C on the GPU zone with no cooling state, so the
70/75 °C trips are only reachable with a hotter ambient, charging heat or a
heavier compute workload.

`JOB_INT_THROTTLE` is a policy control, not an unknown: its delay is in GPU
clock cycles and the default 0 is the right bring-up setting; choose a small
delay only if completion interrupt load is measured to be a problem.
