# Architecture decisions

This directory records decisions about how RenkuOS should use the hardware
behaviour documents in this repository and how the implemented project is put
together. They are not hardware specifications: the documents under `targets/`
remain the authority for register facts, initialisation order and test plans. A
decision record explains how those facts are to be used, and why one
integration shape was chosen over another.

Project governance decisions D1–D6 live in
[PlanAndGovernance/DECISIONS.md](https://github.com/RenkuOS/PlanAndGovernance/blob/main/DECISIONS.md).
They remain authoritative for policy. These records cite the D-numbers and do
not restate or override them.

The touchstone is [0002 — Project implementation baseline](0002-project-implementation-baseline.md):
read it before starting new implementation work, then the target document for
the subsystem, then the code.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-accelerant-model-and-hardware-3d.md) | Accelerant model and the hardware 3D boundary | proposed |
| [0002](0002-project-implementation-baseline.md) | Project implementation baseline | accepted |
| [0003](0003-platform-boot-and-device-model.md) | Platform, boot and device model | accepted |
| [0004](0004-driver-provenance-and-compat-layers.md) | Driver provenance and compatibility layers | accepted |
| [0005](0005-usb-storage-and-networking.md) | USB, storage and networking bring-up | accepted |
| [0006](0006-graphics-audio-and-media.md) | Graphics, audio and media baseline | accepted |
| [0007](0007-build-package-and-release.md) | Build, package and release | accepted |
| [0008](0008-gpu-kernel-interface.md) | GPU kernel interface v0 | **draft — not ratified** |

## Drafts and authority

`accepted` records are project direction. `draft` and `proposed` records are
not. A draft is a working proposal prepared for review; it carries no project
authority, binds no maintainer or contributor, and must not be cited as an
approved ABI or policy. The project's authoritative decisions remain D1–D6 in
[PlanAndGovernance/DECISIONS.md](https://github.com/RenkuOS/PlanAndGovernance/blob/main/DECISIONS.md).

ADR 0008 is a draft prepared by the hardware-behaviour research effort for the
RenkuOS GPU/OS maintainers. It is not a leadership decision.

## Rules

- One decision per file, numbered `NNNN-short-title.md`.
- Status is one of `draft`, `proposed`, `accepted`, `superseded` or `rejected`.
  A draft is not a project decision; only `accepted` records are direction.
- Take the current RenkuOS tree as the authority. Describe what the tree
  implements before describing the BeOS heritage; mark anything that exists
  only in the heritage as heritage, and do not assume it is present.
- A decision may name RenkuOS, Haiku and Mesa interfaces and source files.
  Those are MIT or BSD code and are the subject of the decision.
- Facts taken from GPL sources are marked `[GPL]`. No GPL code, comments or
  structure may be copied into a decision record, and a decision must not
  depend on linking GPL code into RenkuOS.
- Link the behaviour documents the decision depends on. If a decision needs a
  hardware fact that is not documented, add it to the relevant target document
  first rather than inventing it here.
- Update [0002](0002-project-implementation-baseline.md) when a subsystem
  changes state: implemented, partial, blocked or not implemented.
