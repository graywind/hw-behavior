# Requirements for hardware behaviour documents and decisions

These rules exist so that RenkuOS can support hardware whose best documentation is GPL code
without that code, or its expression, entering the tree. They are process rules, not legal
advice; where they are ambiguous, be more conservative.

## Roles

- **Specification author** — may read anything: datasheets, TRMs, GPL drivers, BSD drivers,
  the running Linux install, hardware registers. Writes the behaviour documents here.
- **Implementer** — reads this repository and RenkuOS's own docs only. **Must not read GPL
  sources** for the subsystem being implemented, and must not be handed snippets from them.
  Implements against the document, in RenkuOS's own idioms.
- **Reviewer** — a separate session that has not written the implementation. Checks the
  document for copied expression and the implementation for facts it could only have learned
  from the original.

Keeping the implementer away from the source is the point. A document passed along with
"here, read this function" defeats the whole arrangement.

## What a document may contain

Allowed — these are facts or functional descriptions:

- register offsets, field widths, reset values, bit meanings
- state machines and the order of operations, described as steps in prose
- timing requirements, delays, polling conditions
- error conditions and what the hardware does about them
- observed behaviour on the board, with the test that showed it
- differences between revisions or variants
- file names, firmware formats, IDs, and other interface facts

Not allowed — this is expression, and it is what a licence protects:

- source code in any language, including fragments
- function or variable names, or a structure that mirrors the original's layout
- comments copied or lightly reworded from another project
- register tables copied verbatim, including their formatting and headings
- "pseudocode" that is a transcription of the original with syntax removed

Write the steps for the reader who has the datasheet open, not for the reader who is
porting a particular file.

## Sources, in order of preference

1. **Public datasheets and TRMs.** Best: no entanglement at all.
2. **BSD-licensed sources** (FreeBSD, NetBSD, OpenBSD; ISC/BSD-2/BSD-3). These can also be
   ported directly under D3 with `Ported-from:`/`Ported-from-license:` trailers, so a document
   drawn from them is a convenience rather than a necessity.
3. **Black-box observation**: what the board does under the working Linux install — `dmesg`,
   sysfs, debugfs regmap dumps, DT properties, timing. Facts.
4. **GPL sources.** Permitted for the author, and the only option for some subsystems. Record
   exactly which files were read in "Sources consulted". State plainly when a fact came from
   reading GPL code rather than a datasheet, so reviewers can weigh it.

If a fact is only available from a GPL source and is non-obvious (a quirk, a magic sequence),
say so in the document and in the eventual commit message. Hiding that is worse than having it.

## Document shape

Every document starts with metadata:

```
# <subsystem> on <board/SoC>

Status: draft | reviewed | implemented
Board: Pinebook Pro (RK3399) — note if other boards differ
Sources consulted: <list with licences>
Related: <other documents, RenkuOS branches, upstream issues>
```

Then, in this order: hardware overview → register map → initialisation sequence → runtime
operations → error handling → quirks and unknowns → test plan → open questions.

Rules of thumb:

- Every claim that is not obvious should be traceable: either a datasheet section, an observed
  test, or a named source. "It works this way" without any of those is a defect.
- Record **unknowns explicitly**. A document that hides a gap makes the implementer guess, and
  guessing produces code nobody can review.
- Describe what the hardware needs, never what a particular driver happens to do internally.
- Numbers in hex, with units, and say which clock or bus they are relative to.

## Test plan section

Each document ends with how to prove an implementation correct on hardware:

- what to observe (console output, device node, transfer counters, register reads)
- the success condition, in concrete terms
- known failure modes and what each looks like from outside

## Review

1. Reviewer searches the document for anything that looks transcribed: identical phrasing,
   identifier-shaped words, suspicious tables.
2. Reviewer checks that the document states its sources and marks GPL-derived facts.
3. Reviewer confirms the test plan can distinguish a correct implementation from a plausible
   one.
4. Only then does the status become `reviewed`, and implementation may start.

## Architecture decisions

`decisions/` records choices about how RenkuOS should use these documents. A
decision record is not a hardware specification and does not replace one; it
explains the integration shape and why the alternatives were rejected.

- Number records `NNNN-short-title.md`, one decision per file, with status
  `draft`, `proposed`, `accepted`, `superseded` or `rejected`. A draft is a
  working proposal with no project authority; only `accepted` records are
  project direction. `decisions/README.md` is the index and the format guide.
- `decisions/0002-project-implementation-baseline.md` is the project status
  snapshot and the starting point for new implementation work. Update it when
  a subsystem changes state.
- Take the current RenkuOS tree as the authority. Describe what the tree
  implements first; describe BeOS or other heritage separately and say plainly
  when a heritage feature is not implemented.
- A decision may name RenkuOS, Haiku and Mesa interfaces and source files.
  Those are MIT or BSD code and are the subject of the decision.
- Facts taken from GPL sources are marked `[GPL]`. No GPL code, comments or
  structure may be copied into a decision record, and a decision must not
  depend on linking GPL code into RenkuOS.
- Link the behaviour documents the decision depends on. A hardware fact the
  decision needs belongs in the target document first, not in the decision.

## Repository rules

- No `.c`, `.h`, `.cpp`, `.py` or other source files. Documents are Markdown.
- No firmware blobs, no dumps of GPL files.
- Register dumps from the running system are allowed if they are data, not code; say which
  device and when they were taken.
- Behaviour document filenames are `<subsystem>.md` or `<subsystem>-<aspect>.md` under
  `targets/<target>/`, matching `TODO.md`. A document shared by more than one
  target may be promoted to `common/` when the second target needs it.
  Architecture decision records are `decisions/NNNN-short-title.md` and follow
  `decisions/README.md`.
