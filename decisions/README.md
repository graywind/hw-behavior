# Architecture decisions

This directory records decisions about how RenkuOS should use the hardware
behaviour documents in this repository. They are not hardware specifications:
the documents under `targets/` remain the authority for register facts,
initialisation order and test plans. A decision record explains how those
facts are to be used, and why one integration shape was chosen over another.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-accelerant-model-and-hardware-3d.md) | Accelerant model and the hardware 3D boundary | proposed |

## Rules

- One decision per file, numbered `NNNN-short-title.md`.
- Status is one of `proposed`, `accepted`, `superseded` or `rejected`.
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
