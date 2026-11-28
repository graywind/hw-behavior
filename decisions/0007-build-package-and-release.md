# 0007 — Build, package and release

Status: accepted
Date: 2026-11-28
Scope: how RenkuOS builds, packages and publishes images; relationship to
D2, D4, D5 and D6
Related: [`0002`](0002-project-implementation-baseline.md),
[`0003`](0003-platform-boot-and-device-model.md),
[Source workflows](https://github.com/RenkuOS/Source/tree/main/.github/workflows),
[RenkuOSPorts bootstrap](https://github.com/RenkuOS/RenkuOSPorts/tree/main/renkuos),
[PlanAndGovernance decisions](https://github.com/RenkuOS/PlanAndGovernance/blob/main/DECISIONS.md)

## Context

RenkuOS needs a reproducible build, permissive package sources and images that
boot on the supported architectures. The project inherits Haiku's hpkg and
packagefs model and maintains a full HaikuPorts fork, RenkuOSPorts. The x86_64
build is the established target; the ARM64/Pinebook path is newer and still
Tier 2 in the CI plan.

This record fixes where build and packaging work belongs and which parts of
the current pipeline are implementation versus policy still awaiting a
decision. D2, D4 and D5 remain the authority; this record does not settle them.

## Decision

### 1. Keep hpkg and packagefs; do not assume a final package identity

- The build keeps Haiku's hpkg/packagefs model and the current package names
  while D2 is open.
- Do not bake a package identity, repository URL or `provides:` rewrite into
  new code without checking D2. The current image and package scripts are
  provisional in that respect.
- Package recipes live in RenkuOSPorts, not in Source. Source's image
  definitions choose which packages to include.
- RenkuOS-specific build and bootstrap scripts live under
  `RenkuOSPorts/renkuos/`; the recipe tree stays a HaikuPorts fork.

### 2. Build images through the existing Source workflows

- `toolchain.yml` builds the pinned cross-compiler images; every build
  consumes one rather than rebuilding the toolchain in the hot path.
- `pr-gate.yml` builds the Tier 1 targets and produces a bootable image for
  each. The current matrix is x86_64 (required) and x86_gcc2h (advisory
  hybrid); arm64 is not yet a per-PR leg.
- `image.yml` builds and boot-checks images for the requested architectures;
  `nightly.yml` calls it for x86_64, x86_gcc2h and arm64 and publishes the
  images that passed.
- The arm64 image is an MMC image with the U-Boot `boot.scr`; the x86 images
  are anyboot ISOs.
- `RenkuOSPorts/.github/workflows/arm64-packages.yml` rebuilds changed arm64
  recipes on a self-hosted arm64 runner and publishes the `arm64-packages`
  repository used by the arm64 build.

### 3. Bootstrap a new architecture natively, then move it into CI

- The arm64 package set is built natively in an arm64 Haiku guest under QEMU.
  The bootstrap scripts in `RenkuOSPorts/renkuos/bootstrap/arm64/` handle the
  guest, the boot script, source fetching, package extraction and repository
  publishing.
- A new architecture starts as a bootstrap project and becomes a normal CI leg
  only when the toolchain image, the package repository and a boot check
  exist.
- The current arm64 package repository and image are a rolling nightly, not a
  release guarantee. D4's Tier 2 rule applies: an arm64 failure does not block
  the x86 release.

### 4. Keep verification in the build, not in a separate manual pass

- Per-PR: build both current Tier 1 targets, boot headless under QEMU, run the
  relevant tests and smoke checks. A PR that claims a hardware fix still needs
  a hardware result; CI is necessary but not sufficient.
- Nightly: build and boot the image matrix, publish only images that booted,
  and publish the package repository alongside them.
- Lint: SPDX, `Signed-off-by`, provenance trailers and PR size are checked
  mechanically.
- The release policy in D5 (nightly/weekly, two dated releases, freeze) is not
  yet the operating release process; the nightly pipeline is the current
  implementation.

### 5. Keep test instrumentation out of release images

- The on-screen debug output, the boot watchdog, the extra register logging and
  the stall diagnostics are bring-up tools. They may be enabled in a test
  image; they must be disabled, opt-in or removed for a release image.
- The image definitions should make the distinction explicit rather than
  relying on a contributor to remember which setting was temporary.

## Implemented evidence

| Piece | Where | Evidence |
|---|---|---|
| Toolchain images | `Source/.github/workflows/toolchain.yml`, `.github/toolchain.pin` | cross-toolchain images for x86_64, x86_gcc2h and arm64 |
| Per-PR gate | `Source/.github/workflows/pr-gate.yml` | x86_64 build and boot required; x86_gcc2h advisory |
| Image and nightly pipeline | `Source/.github/workflows/image.yml`, `nightly.yml` | x86_64, x86_gcc2h and arm64 images; boot-pass gating |
| U-Boot boot script | boot platform and image rules, `695fd16028` | `boot.scr` in the arm64 MMC image |
| arm64 package bootstrap | `RenkuOSPorts/renkuos/bootstrap/arm64/` | native arm64 package builds under QEMU; 382 packages at the first nightly |
| arm64 package CI | `RenkuOSPorts/.github/workflows/arm64-packages.yml` | self-hosted runner rebuilds changed recipes and publishes `arm64-packages` |
| Package identity | inherited hpkg/packagefs | working image builds; D2 still open |
| Test image | `pinebook/test-image` and bring-up settings | on-screen debug output, watchdog, stall diagnostics |

## Alternatives considered

| Alternative | Why it was not chosen |
|---|---|
| Drop hpkg/packagefs for a simpler package model | The format and packagefs are inherited strengths, and D2 is specifically about identity and repository ownership, not replacing the model. |
| Cross-build arm64 packages on x86 | The bootstrap works natively under QEMU, and the package tools and recipes behave as they do on the target. Cross-building would add a second toolchain problem while the native path is still being stabilised. |
| Add a custom image builder beside the Source build | The Source build already produces the kernel, userland, packages and boot files. A second builder would duplicate the image definitions and drift. |
| Make arm64 a required per-PR leg before the toolchain and packages are stable | It would block x86 work on an emulated, slower target. The tiered gate keeps arm64 visible without making it the merge bottleneck. |
| Treat the nightly as a release | It has no freeze, no release checklist and no long-term support. D5's release process is separate. |

## Consequences and risks

- **D2 blocks the first ISO.** Package naming, `provides: haiku` and repository
  ownership are unresolved; the build works but is not the final identity.
- **Package pin drift.** The Source pin and the published arm64 repository can
  diverge (for example automake and wpa_supplicant versions). A build with
  downloads enabled can fail on a package the pinned tree still expects.
- **Self-hosted dependency.** The arm64 package CI depends on a specific
  runner and its local paths; it is not reproducible on a stock GitHub runner.
- **Long builds.** A gcc update can rebuild most of the arm64 set; the runner
  timeout reflects that.
- **Test instrumentation.** Debug-screen and watchdog settings can leak into a
  release image if the image definitions do not distinguish them.
- **Repository availability.** The package repository URL and server are part
  of the release infrastructure, not the source tree; an unavailable server
  breaks a `--no-downloads` build that depends on it.

## Test plan

- Toolchain: a pinned image builds the source tree for its architecture.
- Per-PR: x86_64 builds and boots under QEMU; x86_gcc2h builds; lint passes.
- Image: each architecture produces the expected image and boot files;
  `boot.scr` is present in the arm64 MMC image.
- Boot: QEMU boot check reaches the desktop and settles without a kernel
  debugger entry or new syslog error.
- Package repository: the arm64 nightly publishes `repo`, `repo.info`,
  `repo.sha256` and the packages; a clean image build with `--no-downloads`
  uses the pinned set.
- Release: D5's checklist, when adopted, runs the freeze and release steps; the
  nightly pipeline is not a substitute.
- Test image: the debug output and watchdog are present in the test image and
  absent or opt-in in a release image.

## Open questions

1. Who owns D2, and what package identity and repository layout will replace
   the provisional names?
2. Should the arm64 build become a required per-PR leg, and what is the CI
   budget for it?
3. How should the Source package pin and the RenkuOSPorts arm64 repository be
   kept in sync automatically?
4. Should the arm64 package runner be reproducible from a stock image, or is a
   documented self-hosted runner sufficient?
5. Which test-image settings become supported kernel settings, and which are
   removed before release?
6. Does RenkuRemoteDesktop ship in the base image or as a separate package?
