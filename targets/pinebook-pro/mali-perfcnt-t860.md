# Mali-T860 performance counters on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399), Mali-T860MP4
Sources consulted:
- ARM Gator `MaliHwCntrNames.h` (MIT), table `hardware_counters_mali_t86x`:
  the 64-slot counter-name list per block for this GPU product ID.
- ARM/vendor `mali_kbase_hwcnt_gpu.c` and `mali_kbase_hwcnt_gpu.h`: the V5
  block layout, four header words, 60 counters per block and the counter-set
  mapping (primary/secondary/tertiary).
- Linux `drivers/gpu/drm/panfrost/panfrost_perfcnt.c` and `panfrost_regs.h`
  (GPL-2.0): the register sequence and the 64-counter block assumption.
  Facts that rest on this code are marked **[GPL]**.
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27.

Related: `gpu-mali-t860.md`, `3d-stack.md`.

## Block layout

The performance block is selected by `GPU_PERFCNT_CFG` (`0x68`) and enabled
per functional block by `GPU_PRFCNT_JM_EN` (`0x6c`), `_SHADER_EN` (`0x70`),
`_TILER_EN` (`0x74`) and `_MMU_L2_EN` (`0x7c`). The vendor V5 metadata lays
the blocks out as front end/job manager, tiler, memory system (L2/MMU), then
one shader-core block per core. On this four-core GPU the dump therefore has
seven 64-value blocks in that order: JM, tiler, L2/MMU, SC0, SC1, SC2, SC3.
Each block has four 32-bit header words and up to 60 32-bit counter values;
ARM's V5 metadata names 60 counters per block and 64 values per block
including the headers.

The tables below use the 64 slot numbers of ARM Gator's T86x name table,
which are counter selectors and are separate from the four dump header
words. Empty rows are slots with no counter name. The shader block uses
slots 4-63 (60 counters); the tiler block also has 60 named counters but
includes slot 3 and several gaps, so do not subtract a uniform header
offset.

Each `*_EN` register is 32 bits, and one enable bit covers a group of four
counter slots: bit `n` enables slots `4n` to `4n+3` **[GPL]**. The hardware
counter block has 64 values, so the 32-bit enable map is the coarse-grained
form of the 128-bit logical map the vendor driver uses. The `PRFCNT_EN`
header is word 2 of each dump block and carries that 32-bit map. To enable a
single named counter, set the bit for its four-slot group; the other three
counters in the group are written too and can be ignored.

## Programming sequence

1. Allocate a counter buffer reachable by the GPU.
2. Write its base to `GPU_PERFCNT_BASE_LO/HI`.
3. Set `GPU_PERFCNT_CFG` to manual mode (`1`) with the address space number
   in bits 7:4 and the counter set in bits 9:8 (0 primary, 1 secondary,
   2 tertiary).
4. Enable the desired blocks and counter groups through the four `*_EN`
   registers; bit `n` enables slots `4n` to `4n+3`.
5. Issue `GPU_CMD_PERFCNT_CLEAR` (3), run the workload, then issue
   `GPU_CMD_PERFCNT_SAMPLE` (4).
6. Wait for `PERFCNT_SAMPLE_COMPLETED` (interrupt bit 16), clean the caches
   if the GPU is not coherent, and read the buffer.
7. Disable the counters and restore `GPU_PERFCNT_CFG` to mode 0.

The cycle counter is independent: `GPU_CMD_CYCLE_COUNT_START` (5), read
`GPU_CYCLE_COUNT_LO/HI` (`0x90`/`0x94`), then `GPU_CMD_CYCLE_COUNT_STOP` (6).
The timestamp registers are at `0x98`/`0x9c`. Starting the cycle counter made
`GPU_STATUS` read `0x41` (bit 0 and bit 6); stopping it returned the register
to `0`, so bit 6 is the cycle-count-active flag on this unit.

## Measured example

A 10-second `glxgears` run at 1920x1080, GPU at 800 MHz, with all blocks
enabled produced (selected counters):

| Block | Counter | Value |
|---|---|---|
| JM | `GPU_ACTIVE` | `0xffffffff` (saturated) |
| JM | `JS0_JOBS` | 5,469 |
| JM | `JS0_TASKS` | 8,051,426 |
| JM | `JS0_ACTIVE` | `0xffffffff` (saturated) |
| JM | `JS1_JOBS` | 90,708 |
| JM | `JS1_TASKS` | 187,037 |
| JM | `JS1_ACTIVE` | 367,836,080 |
| Tiler | `TI_TRIANGLES` | 54,270 |
| Tiler | `TI_QUADS` | 663,671 |
| Tiler | `TI_ACTIVE` | 77,836,184 |
| Tiler | `TI_PRIM_VISIBLE` | 551,106 |
| Tiler | `TI_PRIM_CULLED` | 701,764 |
| L2/MMU | `MMU_HIT` | 63,106,357 |
| L2/MMU | `MMU_NEW_MISS` | 7,908,822 |
| L2/MMU | `MMU_REQUESTS` | 63,077,221 |
| L2/MMU | `L2_EXT_READ_BEATS` | 1,133,398,504 |
| L2/MMU | `L2_EXT_WRITE_BEATS` | 795,961,829 |
| L2/MMU | `AXI_BEATS_WRITTEN` | 1,887,934,816 |
| SC0 | `FRAG_ACTIVE` | `0xffffffff` (saturated) |
| SC0 | `FRAG_THREADS` | 1,686,435,804 |
| SC0 | `TEX_WORDS` | 1,306,028,586 |
| SC0 | `LS_WORDS` | 1,656,669,789 |

The counter values are raw 32-bit counts. The four saturated entries show
that a 10-second run at 800 MHz already exceeds 2^32 cycles or events, so
long workloads need periodic dumps (roughly every 100 ms for heavy shader
loads) or a wrap-aware accumulation. There is no published prescaler; the
names indicate cycles, events or words. `L2_EXT_*_BEATS` and `AXI_BEATS_*`
are beats on the 128-bit AXI port, so multiplying by 16 gives bytes
(inferred from the SoC's 128-bit GPU AXI interface). In the example above the
AXI write counter implies about 3.0 GB/s, and the L2 external read counter
about 1.8 GB/s, over the 10-second window.

## Job manager (front end) counters

| Slot | Counter |
|---|---|
| 4 | `MESSAGES_SENT` |
| 5 | `MESSAGES_RECEIVED` |
| 6 | `GPU_ACTIVE` |
| 7 | `IRQ_ACTIVE` |
| 8 | `JS0_JOBS` |
| 9 | `JS0_TASKS` |
| 10 | `JS0_ACTIVE` |
| 12 | `JS0_WAIT_READ` |
| 13 | `JS0_WAIT_ISSUE` |
| 14 | `JS0_WAIT_DEPEND` |
| 15 | `JS0_WAIT_FINISH` |
| 16 | `JS1_JOBS` |
| 17 | `JS1_TASKS` |
| 18 | `JS1_ACTIVE` |
| 20 | `JS1_WAIT_READ` |
| 21 | `JS1_WAIT_ISSUE` |
| 22 | `JS1_WAIT_DEPEND` |
| 23 | `JS1_WAIT_FINISH` |
| 24 | `JS2_JOBS` |
| 25 | `JS2_TASKS` |
| 26 | `JS2_ACTIVE` |
| 28 | `JS2_WAIT_READ` |
| 29 | `JS2_WAIT_ISSUE` |
| 30 | `JS2_WAIT_DEPEND` |
| 31 | `JS2_WAIT_FINISH` |

## Tiler counters

| Slot | Counter |
|---|---|
| 3 | `TI_JOBS_PROCESSED` |
| 4 | `TI_TRIANGLES` |
| 5 | `TI_QUADS` |
| 6 | `TI_POLYGONS` |
| 7 | `TI_POINTS` |
| 8 | `TI_LINES` |
| 9 | `TI_VCACHE_HIT` |
| 10 | `TI_VCACHE_MISS` |
| 11 | `TI_FRONT_FACING` |
| 12 | `TI_BACK_FACING` |
| 13 | `TI_PRIM_VISIBLE` |
| 14 | `TI_PRIM_CULLED` |
| 15 | `TI_PRIM_CLIPPED` |
| 16 | `TI_LEVEL0` |
| 17 | `TI_LEVEL1` |
| 18 | `TI_LEVEL2` |
| 19 | `TI_LEVEL3` |
| 20 | `TI_LEVEL4` |
| 21 | `TI_LEVEL5` |
| 22 | `TI_LEVEL6` |
| 23 | `TI_LEVEL7` |
| 24 | `TI_COMMAND_1` |
| 25 | `TI_COMMAND_2` |
| 26 | `TI_COMMAND_3` |
| 27 | `TI_COMMAND_4` |
| 28 | `TI_COMMAND_5_7` |
| 29 | `TI_COMMAND_8_15` |
| 30 | `TI_COMMAND_16_63` |
| 31 | `TI_COMMAND_64` |
| 32 | `TI_COMPRESS_IN` |
| 33 | `TI_COMPRESS_OUT` |
| 34 | `TI_COMPRESS_FLUSH` |
| 35 | `TI_TIMESTAMPS` |
| 36 | `TI_PCACHE_HIT` |
| 37 | `TI_PCACHE_MISS` |
| 38 | `TI_PCACHE_LINE` |
| 39 | `TI_PCACHE_STALL` |
| 40 | `TI_WRBUF_HIT` |
| 41 | `TI_WRBUF_MISS` |
| 42 | `TI_WRBUF_LINE` |
| 43 | `TI_WRBUF_PARTIAL` |
| 44 | `TI_WRBUF_STALL` |
| 45 | `TI_ACTIVE` |
| 46 | `TI_LOADING_DESC` |
| 47 | `TI_INDEX_WAIT` |
| 48 | `TI_INDEX_RANGE_WAIT` |
| 49 | `TI_VERTEX_WAIT` |
| 50 | `TI_PCACHE_WAIT` |
| 51 | `TI_WRBUF_WAIT` |
| 52 | `TI_BUS_READ` |
| 53 | `TI_BUS_WRITE` |
| 59 | `TI_UTLB_HIT` |
| 60 | `TI_UTLB_NEW_MISS` |
| 61 | `TI_UTLB_REPLAY_FULL` |
| 62 | `TI_UTLB_REPLAY_MISS` |
| 63 | `TI_UTLB_STALL` |

## Shader core counters

| Slot | Counter |
|---|---|
| 4 | `FRAG_ACTIVE` |
| 5 | `FRAG_PRIMITIVES` |
| 6 | `FRAG_PRIMITIVES_DROPPED` |
| 7 | `FRAG_CYCLES_DESC` |
| 8 | `FRAG_CYCLES_ZS_REORDER_ACTIVE` |
| 9 | `FRAG_CYCLES_VERT` |
| 10 | `FRAG_CYCLES_TRISETUP` |
| 11 | `FRAG_CYCLES_FPKQ_ACTIVE` |
| 12 | `FRAG_THREADS` |
| 13 | `FRAG_DUMMY_THREADS` |
| 14 | `FRAG_QUADS_RAST` |
| 15 | `FRAG_QUADS_EZS_TEST` |
| 16 | `FRAG_QUADS_EZS_KILLED` |
| 17 | `FRAG_THREADS_LZS_TEST` |
| 18 | `FRAG_THREADS_LZS_KILLED` |
| 19 | `FRAG_CYCLES_NO_TILE` |
| 20 | `FRAG_NUM_TILES` |
| 21 | `FRAG_TRANS_ELIM` |
| 22 | `COMPUTE_ACTIVE` |
| 23 | `COMPUTE_TASKS` |
| 24 | `COMPUTE_THREADS` |
| 25 | `COMPUTE_CYCLES_DESC` |
| 26 | `TRIPIPE_ACTIVE` |
| 27 | `ARITH_WORDS` |
| 28 | `ARITH_CYCLES_REG` |
| 29 | `ARITH_CYCLES_L0` |
| 30 | `ARITH_FRAG_DEPEND` |
| 31 | `LS_WORDS` |
| 32 | `LS_ISSUES` |
| 33 | `LS_REISSUE_ATTR` |
| 34 | `LS_REISSUES_VARY` |
| 35 | `LS_VARY_RV_MISS` |
| 36 | `LS_VARY_RV_HIT` |
| 37 | `LS_NO_UNPARK` |
| 38 | `TEX_WORDS` |
| 39 | `TEX_BUBBLES` |
| 40 | `TEX_WORDS_L0` |
| 41 | `TEX_WORDS_DESC` |
| 42 | `TEX_ISSUES` |
| 43 | `TEX_RECIRC_FMISS` |
| 44 | `TEX_RECIRC_DESC` |
| 45 | `TEX_RECIRC_MULTI` |
| 46 | `TEX_RECIRC_PMISS` |
| 47 | `TEX_RECIRC_CONF` |
| 48 | `LSC_READ_HITS` |
| 49 | `LSC_READ_OP` |
| 50 | `LSC_WRITE_HITS` |
| 51 | `LSC_WRITE_OP` |
| 52 | `LSC_ATOMIC_HITS` |
| 53 | `LSC_ATOMIC_OP` |
| 54 | `LSC_LINE_FETCHES` |
| 55 | `LSC_DIRTY_LINE` |
| 56 | `LSC_SNOOPS` |
| 57 | `AXI_TLB_STALL` |
| 58 | `AXI_TLB_MISS` |
| 59 | `AXI_TLB_TRANSACTION` |
| 60 | `LS_TLB_MISS` |
| 61 | `LS_TLB_HIT` |
| 62 | `AXI_BEATS_READ` |
| 63 | `AXI_BEATS_WRITTEN` |

## L2 / MMU counters

| Slot | Counter |
|---|---|
| 4 | `MMU_HIT` |
| 5 | `MMU_NEW_MISS` |
| 6 | `MMU_REPLAY_FULL` |
| 7 | `MMU_REPLAY_MISS` |
| 8 | `MMU_TABLE_WALK` |
| 9 | `MMU_REQUESTS` |
| 12 | `UTLB_HIT` |
| 13 | `UTLB_NEW_MISS` |
| 14 | `UTLB_REPLAY_FULL` |
| 15 | `UTLB_REPLAY_MISS` |
| 16 | `UTLB_STALL` |
| 30 | `L2_EXT_WRITE_BEATS` |
| 31 | `L2_EXT_READ_BEATS` |
| 32 | `L2_ANY_LOOKUP` |
| 33 | `L2_READ_LOOKUP` |
| 34 | `L2_SREAD_LOOKUP` |
| 35 | `L2_READ_REPLAY` |
| 36 | `L2_READ_SNOOP` |
| 37 | `L2_READ_HIT` |
| 38 | `L2_CLEAN_MISS` |
| 39 | `L2_WRITE_LOOKUP` |
| 40 | `L2_SWRITE_LOOKUP` |
| 41 | `L2_WRITE_REPLAY` |
| 42 | `L2_WRITE_SNOOP` |
| 43 | `L2_WRITE_HIT` |
| 44 | `L2_EXT_READ_FULL` |
| 46 | `L2_EXT_WRITE_FULL` |
| 47 | `L2_EXT_R_W_HAZARD` |
| 48 | `L2_EXT_READ` |
| 49 | `L2_EXT_READ_LINE` |
| 50 | `L2_EXT_WRITE` |
| 51 | `L2_EXT_WRITE_LINE` |
| 52 | `L2_EXT_WRITE_SMALL` |
| 53 | `L2_EXT_BARRIER` |
| 54 | `L2_EXT_AR_STALL` |
| 55 | `L2_EXT_R_BUF_FULL` |
| 56 | `L2_EXT_RD_BUF_FULL` |
| 57 | `L2_EXT_R_RAW` |
| 58 | `L2_EXT_W_STALL` |
| 59 | `L2_EXT_W_BUF_FULL` |
| 60 | `L2_EXT_R_BUF_FULL` |
| 61 | `L2_TAG_HAZARD` |
| 62 | `L2_SNOOP_FULL` |
| 63 | `L2_REPLAY_FULL` |

## Test plan

- Program a known counter set, run a fixed workload (clear, triangle, textured
  quad), and record the raw counts for each block.
- Repeat with a measured `ACLK_GPU`; compare the `*_ACTIVE` counts with
  elapsed time rather than a nominal OPP.
- Verify the block order and counter slots against the tables; a zero count on
  an active block, or a selector that changes another block's value, is a
  failure.
- Keep unnamed counters raw and labelled by slot; do not derive units beyond
  the measured clock.

## Notes

- The 64 slot numbers are the Gator name-table indices. Bit `n` of each
  `*_EN` register enables slots `4n`-`4n+3`; the dump word at block slot 2
  read `0xffff` in the measured run, consistent with the `PRFCNT_EN` header.
- The dump order is JM, tiler, L2/MMU, then SC0-SC3. The shader-core table
  applies per core; the L2/MMU table applies to the single L2 instance.
- Some slots with no Gator name were nonzero in the measured L2/MMU block
  (for example slots 17-29). They are real counters, not stale padding;
  treat them as opaque until their selectors are identified.
- The job-manager block has no counter for the job manager throttle; use
  `GPU_ACTIVE`, the per-slot `*_ACTIVE`/`*_WAIT_*` counters and the tiler
  `TI_ACTIVE`/`TI_INDEX_WAIT` counters to see where time goes.
- The L2/MMU block exposes both MMU and L2 counters. `MMU_*` and `UTLB_*`
  are the translation path; `L2_*` are the cache and external bus.

## Open questions

These three residuals are hardware-private: the public material stops at the
Gator name table, and ARM's T86x counter chapter is not published. None of
them blocks a driver — the programming sequence, the block order and the
named counters are enough to instrument the GPU.

1. The counters are raw 32-bit counts with no prescaler, and the AXI/L2 beat
   counters are inferred to be 16 bytes from the 128-bit AXI port. The
   `*_ACTIVE` family is taken to be GPU clock cycles (the measured
   `GPU_ACTIVE` hit `0xffffffff` within a multi-second run at 800 MHz); the
   remaining units (events, threads, words) are inferred from the names.
   Convert a counter to time only by dividing by the measured `ACLK_GPU`
   rate, never by a nominal OPP value.
2. Which table gaps are unimplemented counters and which are reserved? The
   tiler block has a counter at slot 3 and gaps at 54-58; the shader block is
   contiguous from 4 to 63. Unnamed slots cannot be told apart from reserved
   ones, so leave them out of any derived metric.
3. What do the unnamed but nonzero counters in the L2/MMU block (slots 17-29)
   measure? They are real counters but have no published selector. Dump them
   raw and label them by slot number only.

