# 0004 — Driver provenance and compatibility layers

Status: accepted
Date: 2026-11-28
Scope: every imported driver, compat layer and board port in RenkuOS
Related: [`0002`](0002-project-implementation-baseline.md),
[`0005`](0005-usb-storage-and-networking.md),
[`REQUIREMENTS.md`](../REQUIREMENTS.md),
[PlanAndGovernance decisions](https://github.com/RenkuOS/PlanAndGovernance/blob/main/DECISIONS.md),
[GPL provenance audit](https://github.com/RenkuOS/PlanAndGovernance/blob/main/GPL-AUDIT-2026-11-27.md)

## Context

RenkuOS is a Haiku fork with a permissive-licence policy. Its hardware support
comes from three sources: inherited Haiku code, permissively licensed BSD
drivers, and new code written for RenkuOS. The most useful references for some
hardware, especially the RK3399 and Mali blocks, are GPL-2.0 Linux drivers,
which cannot be linked into the kernel.

The project also carries compatibility layers that let FreeBSD and OpenBSD
network drivers build against Haiku. Those layers are the difference between a
portable driver and a rewrite, but they cover a narrow part of the kernel.

This record fixes the rule for choosing a source and the scope of the compat
layers, so a new driver does not start by discovering the licence boundary.

## Decision

### 1. D3 governs; this record does not relax it

- New RenkuOS code is MIT-compatible permissive. "MIT" includes equivalent
  BSD and ISC terms, per D3.
- Inherited Haiku code keeps its existing licence. It is not relicensed.
- An import must carry an SPDX identifier and the pair
  `Ported-from:` / `Ported-from-license:`. CI checks both.
- A non-MIT addition needs a stated reason and a council decision. If a
  copyleft exception is granted, the code ships as a loadable add-on in its own
  package, never statically linked into the core image.
- GPL code may be read for facts, register offsets, bit fields and behaviour.
  Its code, comments and expression may not be copied.

### 2. Prefer BSD and ISC sources; adapt them to Haiku APIs

- FreeBSD, NetBSD and OpenBSD are the first choice where they cover the
  hardware. Examples already in the tree: FreeBSD 12.0 `ure` (BSD-2) and the
  RK3399 Type-C PHY sequence from NetBSD `rk_tcphy.c` (BSD-2). The `ure` port
  is a provenance/import example; it is not the dock's data path
  ([`0005`](0005-usb-storage-and-networking.md)).
- A BSD driver is still adapted to Haiku's driver model. It is not dropped in
  unchanged unless a compat layer covers its API.
- Linux drivers are the reference for behaviour when no BSD driver exists.
  The Mali kernel driver is the clearest case: the hardware facts are
  documented in `targets/`, and the implementation is written from them.

### 3. Use the existing compat layers only where they apply

The tree carries five compat families:

| Layer | Covers | Does not cover |
|---|---|---|
| `freebsd_iflib` | FreeBSD network interface helpers | General FreeBSD kernel APIs |
| `freebsd_network` | FreeBSD network stack, MII, USB network helpers (`freebsd_usb.a`, `freebsd_mii.a`) | A general USB host stack |
| `freebsd_wlan` | FreeBSD 802.11/net80211 | Non-network drivers |
| `openbsd_network` | OpenBSD network drivers | General OpenBSD kernel APIs |
| `openbsd_wlan` | OpenBSD 802.11 | Non-network drivers |

Consequences:

- A FreeBSD or OpenBSD **network** driver can often be ported with modest
  adaptation, as `ure` was.
- A FreeBSD or OpenBSD **USB, MMC, graphics, audio or platform** driver has no
  general shim. It must be translated into Haiku's APIs, or the missing
  compat surface must be added deliberately and reviewed as kernel
  infrastructure.
- Do not grow a compat layer by accident to make one driver compile. Add the
  smallest missing surface, document why, and keep it separate from the driver
  import.

### 4. Record the provenance of the whole project, not only new files

The GPL audit of 2026-11-27 found no GPL-only expressive reuse in RenkuOS's own
additions. It did find inherited GPL-2.0-or-later add-ons (for example NTFS,
ReiserFS, ramfs and sb16) that are built but not listed in `License.md`, and a
pair of inherited RISC-V files whose SPDX lines say GPL although their bodies
are permissive.

The follow-up is part of this decision:

- list the inherited GPL add-ons in `License.md` or a third-party notice;
- correct the RISC-V SPDX lines to the permissive option;
- keep the audit method and its result available for future imports;
- do not treat "it was already in Haiku" as a reason to stop recording it.

### 5. Device trees are licensed files, not configuration data

Many Rockchip `.dts`/`.dtsi` files are dual-licensed, but not all. A board port
that carries a DTB must record the source file's licence in the same way as a
driver import. A DTB extracted from firmware is a separate case; record where
it came from and whether it may be redistributed.

## Implemented evidence

| Import or layer | Licence | Where | Evidence |
|---|---|---|---|
| FreeBSD 12.0 `ure` | BSD-2 | `Source/src/add-ons/kernel/drivers/network/ether/ure/` | builds and binds the vendor-specific interface; not the dock's CDC-ECM data path and not shipped in the current image |
| RK3399 Type-C PHY | BSD-2 (NetBSD) | `Source/src/add-ons/kernel/busses/usb/usb_rk3399_tcphy.h` | USB3 SuperSpeed comes up on hardware |
| FreeBSD network/MII/USB network compat | BSD-2/BSD-3/ISC mix | `Source/src/libs/compat/freebsd_network/` | `ure` builds and binds its vendor interface; dock Ethernet is `usb_ecm` |
| FreeBSD WLAN compat | BSD-2/BSD-3/ISC mix | `Source/src/libs/compat/freebsd_wlan/` | inherited network drivers build |
| OpenBSD network/WLAN compat | ISC/BSD mix | `Source/src/libs/compat/openbsd_network/`, `openbsd_wlan/` | inherited network drivers build |
| `brcmfmac` | ISC notices retained | `Source/src/add-ons/kernel/drivers/network/wlan/brcmfmac/` | builds for its Raspberry Pi/BCM2711 target; not a Pinebook driver |

## Alternatives considered

| Alternative | Why it was not chosen |
|---|---|
| Port Linux drivers directly | GPL-2.0 code cannot be linked into the core kernel. Behaviour may be read; implementation must be independent. The Mali kernel driver is the worked example. |
| Grant a general GPL exception | D3 permits only a per-case council decision, and even then the code must be a separate loadable add-on. A general exception would make the licence boundary unenforceable. |
| Write everything clean-room | Correct for a subsystem whose only reference is GPL, but wasteful where a BSD driver or an existing compat layer already covers the hardware. Use the cheapest permissible source. |
| Grow the compat layers into a general BSD kernel shim | That is a kernel portability project, not a driver port. It would add a second kernel API surface and a large maintenance burden. Add only the surface a reviewed driver needs. |
| Ignore inherited GPL add-ons because they are inherited | D3 grandfathered the code, not the disclosure obligation. The audit found the gap; the project should close it. |

## Consequences and risks

- Permissive imports are faster but still require adaptation and review. The
  compat layer is not a free pass.
- The licence rule adds work at the start of every driver port. The audit and
  CI make it visible before merge rather than after release.
- A driver that needs a new compat surface can pull in a large amount of
  kernel behaviour. That change needs its own design review, not a driver PR.
- The inherited GPL add-ons remain in the image until the disclosure and any
  replacement decision are complete. That is a known, recorded risk.

## Test plan

- CI lint: every added source file has an SPDX identifier; every commit has a
  valid `Signed-off-by`; `Ported-from:` and `Ported-from-license:` are present
  together.
- Review: the imported file's licence and the adaptation diff are both
  inspected; the driver is not a verbatim copy with a new name.
- Build: the driver builds for the target architecture with the compat layer
  it claims to use.
- Hardware: the device enumerates and performs its function on the named
  board; record the model and IDs.
- Audit: re-run the provenance scan after a batch of imports and after any
  compat-layer expansion.

## Open questions

1. Does D2's package identity change how third-party licence notices are
   packaged, and who owns that update?
2. Should the compat layers be split into a separately versioned package, or
   stay part of the kernel build?
3. What is the review path for a new compat surface that is larger than the
   driver it enables?
4. How should firmware blobs and device trees be tracked when their licences
   differ from the driver's?
5. Who owns the inherited GPL add-on disclosure, and by when?
