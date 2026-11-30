# RenkuOS hardware behaviour specifications and architecture decisions

Clean-room behaviour documents and architecture decisions for writing RenkuOS
drivers. The behaviour documents record what the hardware does — registers,
sequences, observed values, error handling and test plans — without
reproducing driver source. The decision records explain how those facts fit
the OS. `REQUIREMENTS.md` is the process; `TEMPLATE.md` is the document shape.

## Layout

- `REQUIREMENTS.md`, `TEMPLATE.md`, `TODO.md` — repo-wide process and index.
- `targets/<target>/<subsystem>.md` — the documents for one board or target.
- `targets/<target>/sources.md` — that target's source hierarchy, licences and
  GPL-facts boundary.
- `common/` — a document shared by more than one target, created only when a
  second target actually reuses one. Until then a document lives with its
  target.
- `decisions/` — numbered architecture decision records. They take the current
  RenkuOS tree as their authority, distinguish heritage from what is actually
  implemented, and link the behaviour documents they depend on. Start with
  [`decisions/0002`](decisions/0002-project-implementation-baseline.md), the
  project-wide implementation baseline. [`0001`](decisions/0001-accelerant-model-and-hardware-3d.md)
  fixes the accelerant and hardware 3D boundary; 0003–0007 cover platform and
  boot, provenance and compat layers, USB/storage/network, graphics/audio/media,
  and build/packaging. [`0008`](decisions/0008-gpu-kernel-interface.md) is a
  draft, unratified GPU kernel interface — not project direction — and its
  implementation gates are in
  [`gpu-bring-up-checklist.md`](targets/pinebook-pro/gpu-bring-up-checklist.md).

Current targets:

| Target | Directory | SoC |
|---|---|---|
| Pinebook Pro | `targets/pinebook-pro/` | RK3399 |
| Raspberry Pi 5 | `targets/raspberry-pi-5/` | BCM2712 + RP1 |

## Adding a target

Create `targets/<name>/`, add the documents (one per subsystem or aspect),
and add the target to `TODO.md` and this table. A document that two targets
both need moves to `common/` and is linked from both.

## Sources and licences

Every document lists its sources; facts taken from GPL sources are marked
`[GPL]`. No driver source, copied comments or firmware blobs are kept here.
