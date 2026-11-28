# <subsystem> on <board>

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- <datasheet / TRM section, if any>
- <BSD source file and licence>
- <observation: what was run on which system, when>
Related: <other documents, RenkuOS branches>

## Hardware overview

What the block is, how many instances the SoC has, which one this board wires up, and what
it is connected to. One or two paragraphs; the reader should know what they are programming
before reading any register.

## Register map

Only the registers and fields this board's use actually needs, grouped by block. Each entry:

| Offset | Name | Width | Access | Meaning |
|---|---|---|---|---|

Notes:

- State reset values where they matter.
- State which clock or bus a field's number is relative to.
- If a field's meaning is inferred rather than documented, mark it `(inferred)` and say from
  what: a test, an observed value, a source.

## Initialisation sequence

Numbered steps in the order the hardware requires, with the reason for each when it is not
obvious. Include:

- what the firmware may have left configured, and how to detect it
- delays and polling conditions with their bounds
- what can be skipped on this board and why

## Runtime operations

Per operation the driver must support: what the hardware needs, what it returns, what it does
on error, and what the caller must ensure first.

## Error handling

Every error condition the hardware can report, what it means, whether it is recoverable, and
what recovery requires (reset, re-init, retry). Include the failure modes that look like
something else: timeouts caused by a wrong clock, for example.

## Quirks and unknowns

The section that earns its keep. Known hardware oddities, revision differences, and open
questions. Mark each as `quirk (observed)` or `unknown`; an unknown with a suggested test is
better than a guess.

## Test plan

How to prove an implementation correct on hardware:

- observation: console output, device node, counters, register reads
- success condition, concretely
- failure modes and what each looks like from outside
- the minimum test that would catch a regression

## Open questions

Questions the implementer should not have to answer alone, and what would answer them.
