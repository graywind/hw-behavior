# Midgard shader and tiler data for the Mali-T860

Status: draft
Board: Pinebook Pro (RK3399), Mali-T860MP4
Sources consulted:
- Mesa `src/panfrost/compiler/midgard/` (MIT): the Midgard IR, scheduler,
  emitter and disassembler. The VLIW bundle model, register conventions,
  instruction classes and branch/writeout rules.
- Mesa `src/panfrost/lib/pan_tiler.c` (MIT): the tiling model, polygon-list
  sizing, hierarchy-mask formula and tiler-heap behaviour.
- `gpu-mali-t860.md`: the kernel-side job descriptor, job types and tiler
  heap sizing.
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27; the GPU
  runs Mesa 25.0.7 panfrost with GL 3.1 / GLES 3.1.

Related: `gpu-mali-t860.md`, `3d-stack.md`, `mali-perfcnt-t860.md`.

## Scope

This document covers the **userspace-owned** data that the kernel driver does
not decode: the Midgard v5 shader bundle format and the tiler polygon-list
layout. The kernel treats a job chain as opaque, so none of this is needed to
bring up the GPU; it is needed to port Mesa's panfrost compiler and Gallium
driver, or to debug a userspace job.

Mesa's Midgard compiler is the authoritative implementation. This document
records the architectural facts a port needs, not the complete opcode table
or every control-word bit. Mesa is MIT-licensed and can be used directly.

## Execution model

The T860 is a Midgard v5 part. Its shader cores are VLIW machines with two
issue lines:

| Line | Units |
|---|---|
| 0 | VMUL, SADD |
| 1 | VADD, SMUL, VLUT |

Only scalar instructions can use SADD/SMUL. A bundle can contain up to six
instructions (vmul, sadd, vadd, smul, vlut, branch). Instructions on a line
execute in parallel; the two lines execute separately. Results can pass
directly between lines through the pipeline registers r24/r25, bypassing the
register file.

A bundle can carry one 128-bit constant block shared by all its instructions.
Bundles are quadwords: 16 bytes each. The scheduler tags bundles by size:
`alu/4` is one quadword, `alu/8` two, `alu/12` three and `alu/16` four.
Load/store instructions bundle in pairs; texture instructions are not
bundled. A fragment writeout must write its argument in full in the same
bundle as its branch, with no hanging dependency. A conditional branch or
select needs its condition written to r31 in the same bundle.

### Register file

The instruction register fields are five bits, giving 32 32-bit vector
registers. The architecture reserves:

| Register | Use |
|---|---|
| r0-r23 | general vector registers |
| r24/r25 | inter-line pipeline results |
| r26/r27 | load/store special base registers |
| r28/r29 | texture pipeline results |
| r31 | condition register for branches/selects |

r30 is not assigned by the compiler paths documented here.

A source or destination can be scalar or vector, with per-component masks,
swizzles, source modifiers (negate/absolute or shift), and a register/immediate
selector. The exact field encoding is in Mesa's `midgard.h` and
`midgard_emit.c`; the kernel never sees it.

## Instruction classes

| Class | Bundling | Notes |
|---|---|---|
| Vector ALU | VLIW bundle, up to six instructions | 8-bit opcode, register mode, two 13-bit source fields, shrink/outmod, 8-bit mask |
| Scalar ALU | Same bundle, SADD/SMUL units | 8-bit opcode, 6-bit source, 11-bit second source/immediate, output component |
| Load/store | Pairs | 8-bit opcode, register, mask, swizzle, index format/register/shift, 18-bit signed offset |
| Texture | Single instruction per bundle | Texture opcode, sampler, coordinate/derivative registers, result in r28/r29 |
| Branch | Bundle | Condition code plus a signed quadword offset; fixed-function writeout/discard variants |

Program counters and branch offsets are expressed in **quadwords** (16-byte
units). The fragment fixed-function branches include discard, tilebuffer
pending and tilebuffer writeout; they are part of the ISA, not separate
commands.

## Shader compilation flow

Mesa lowers GLSL/SPIR-V through NIR, then to Midgard IR, schedules it into
bundles, and emits the bundle stream. `compiler.h` defines the IR and bundle
structures; `midgard_schedule.c` does dependency scheduling and VLIW packing;
`midgard_emit.c` writes the control word, register words, ALU bodies, padding
and embedded constants; `disassemble.c` is the reference decoder. A port that
reuses Mesa gets all of this unchanged; the kernel interface only needs the
resulting shader/command buffers.

## Tiler and polygon list

The T860 is a **tiled** renderer. The screen is divided into tiles; the tiler
fixed-function block consumes vertex positions/varyings and writes a
**polygon list** describing which triangles touch each tile. The fragment
stage then consumes that list.

Midgard supports hierarchical tiling: a base tile of 16x16 and power-of-two
multiples up to 4096x4096. A hierarchy mask selects which levels are active.
The mask encoding is:

    hierarchy_mask = (log2(tile_height / 16) << 6) | log2(tile_width / 16)

For a non-hierarchical GPU the same field carries a direct tile-size code.
Tile selection rules:

- the smallest tile is 16x16;
- tile width/height is clamped to the framebuffer, with a 16-pixel floor;
- there must be no more than 64 tiles in either dimension;
- the tile size need not be square.

The polygon list has three parts:

| Part | Size | Notes |
|---|---|---|
| Prologue | 64 bytes | fixed header at the start |
| Per-tile header | 8 bytes per tile | across every active hierarchy level |
| Per-tile body | 512 bytes per tile | across every active hierarchy level |

The total is aligned to 512 bytes. The header and body sizes are computed by
`panfrost_tiler_header_size` and `panfrost_tiler_full_size`; the body is an
opaque hardware structure, not something Mesa decodes. The tiler also needs a
device-wide **tiler heap**, a growable slab; the job supplies its start and
end addresses. The heap is lazily populated by the hardware as tiling runs.

A job builder must therefore allocate:

1. the polygon list (prologue + header + body, 512-byte aligned);
2. the tiler heap;
3. the vertex/varying buffers that feed the tiler.

The GPU document records the kernel-side job descriptor fields that carry
these addresses. The userspace side chooses the hierarchy mask and tile size;
the kernel only maps and passes the buffers.

## What is not in this document

- The complete ALU opcode table and every control-word bit. Mesa's
  `midgard.h`, `midgard_ops.c` and `midgard_emit.c` are the reference.
- The exact per-tile body encoding. Mesa sizes and allocates it but does not
  interpret it; it is a hardware-private structure.
- The shader instruction encoding for Bifrost or later. The T860 is Midgard;
  Bifrost uses a different, wider encoding and a firmware-driven command
  stream.

## Test plan

- Compile a known shader with Mesa, decode the emitted bundle stream with the
  disassembler, and compare the control words and instruction sequence against
  the job that was submitted.
- Run a clear-only job and confirm a valid vertex/tiler job and a fragment job;
  the polygon list and heap must be mapped in the GPU address space.
- Confirm with the performance counters that the tiler and shader blocks are
  active (`TI_TRIANGLES`, `TI_ACTIVE`, `FRAG_ACTIVE`, `FRAG_THREADS`).
- A wrong decode shows as a job fault, no output, or counters stuck at zero.

## Verification notes

- Mesa's disassembler can decode a bundle stream produced by the compiler;
  use it when bringing up a new emitter path.
- A clear-only render should produce a valid vertex/tiler job and a fragment
  job; the polygon list and heap must be mapped in the GPU address space.
- The performance counters can confirm that the tiler and shader blocks are
  active (`TI_TRIANGLES`, `TI_ACTIVE`, `FRAG_ACTIVE`, `FRAG_THREADS`); see
  `mali-perfcnt-t860.md`.

## Open questions

1. What is the exact control-word bitfield layout for each Midgard v5 bundle
   tag? Mesa has the working encoding, but the hardware description is not
   public.
2. What does the 512-byte per-tile polygon-list body contain, and is any of it
   useful for debugging a tiler range fault?
3. Does the tiler heap ever need explicit reclamation, or does the hardware
   allocate monotonically until the job's heap end?
4. Are there tile-size or hierarchy-mask combinations that the T860 rejects
   even though they satisfy the Mesa constraints?
