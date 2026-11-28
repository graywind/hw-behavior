# RenkuOS hardware behaviour specifications

Clean-room behaviour documents for writing RenkuOS drivers. They record what
the hardware does — registers, sequences, observed values, error handling and
test plans — without reproducing driver source. `REQUIREMENTS.md` is the
process; `TEMPLATE.md` is the document shape.

## Layout

- `REQUIREMENTS.md`, `TEMPLATE.md`, `TODO.md` — repo-wide process and index.
- `targets/<target>/<subsystem>.md` — the documents for one board or target.
- `common/` — a document shared by more than one target, created only when a
  second target actually reuses one. Until then a document lives with its
  target.

Current targets:

| Target | Directory | SoC |
|---|---|---|
| Pinebook Pro | `targets/pinebook-pro/` | RK3399 |

## Adding a target

Create `targets/<name>/`, add the documents (one per subsystem or aspect),
and add the target to `TODO.md` and this table. A document that two targets
both need moves to `common/` and is linked from both.

## Sources and licences

Every document lists its sources; facts taken from GPL sources are marked
`[GPL]`. No driver source, copied comments or firmware blobs are kept here.
