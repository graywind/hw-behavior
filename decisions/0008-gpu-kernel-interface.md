# 0008 — GPU kernel interface v0 (draft)

Status: draft — not ratified, and not a project-leadership decision
Date: 2026-11-28
Scope: the native RenkuOS Mali-T860 kernel interface consumed by Mesa's
panfrost driver; first implementation is a pathfinder, not a stable platform
ABI
Related: [`0001`](0001-accelerant-model-and-hardware-3d.md),
[`0002`](0002-project-implementation-baseline.md),
[`3d-stack.md`](../targets/pinebook-pro/3d-stack.md),
[`gpu-mali-t860.md`](../targets/pinebook-pro/gpu-mali-t860.md),
[`gpu-bring-up-checklist.md`](../targets/pinebook-pro/gpu-bring-up-checklist.md)

## Status and authority

This is a **working draft** prepared in the hardware-behaviour research effort
for review by the RenkuOS GPU and OS maintainers. It is not an official
RenkuOS project decision. It has not been approved by project leadership and
does not bind maintainers, contributors or downstream users.

Do not cite this record as an approved kernel ABI, a frozen interface, or
project direction. The authoritative project decisions remain D1–D6 in
[`PlanAndGovernance/DECISIONS.md`](https://github.com/RenkuOS/PlanAndGovernance/blob/main/DECISIONS.md);
this record is input to that process, not a substitute for it.

The record also assumes the proposed direction in ADR 0001, which is likewise
not a ratified project decision. If leadership or the GPU maintainers choose a
different direction, this draft is rewritten or rejected.

## Context

The GPU implementation layer is greenfield. The hardware contract is not:
`gpu-mali-t860.md` records the identity and feature registers, job slots, job
descriptor and chain rules, MMU and page-table format, faults, interrupts,
power, clocks, reset, cache behaviour and the observed working state. The
current draft direction in ADR 0001 is a native Mali driver, Mesa panfrost, a
Haiku `pan_kmod` backend, and no DRM/KMS.

What does not exist is the contract between the kernel driver and Mesa. The
first driver will discover software-interface friction: object lifetimes,
mmap and cache rules, fence semantics, reset recovery and how much of Mesa's
`pan_kmod` abstraction can be satisfied without changing the Gallium driver.
This record defines a deliberately small v0 interface, marks it experimental,
and states what may change and what must not.

## Decision

### 1. The interface is native, versioned and experimental

- The GPU driver exposes a native RenkuOS device interface. It does not expose
  DRM ioctls, GEM handles, dma-buf or libdrm.
- The interface carries a major/minor version and a capability query from the
  first commit. The version is how Mesa and the test harness detect a mismatch;
  it is not a promise of stability.
- v0 is consumed only by the in-tree Mesa backend and the bring-up test
  harness. It is not offered as a stable API to third-party add-ons, and no
  external SDK is built around it.
- Breaking changes are allowed while the interface is v0, provided the Mesa
  backend and the test harness change in the same series and the decision log
  records the reason. Once applications depend on the stack, the interface
  moves to a new major version rather than silently changing semantics.

### 2. Objects

| Object | Meaning | Lifetime |
|---|---|---|
| Device | One open file handle; the client's view of the GPU. Holds the handle table and the client's permissions. | Open to close; closing releases all objects |
| VM | A GPU address space with an LPAE page table and a GPU virtual-address range. One per GL context; a share group maps the same BOs into several VMs. | Explicit create/destroy; destroyed with the device if still open |
| BO | A GPU buffer object with a size, flags, a handle, an optional CPU mapping, and a GPU virtual address once mapped into a VM. | Reference counted; destroyed explicitly or with the device; in-flight references defer free |
| Fence | Completion state for one submission or one BO wait. | Explicit destroy or device close; signal/fail is one-way |
| Submission | One opaque job chain sent to one job slot, with the BOs it may touch and its input/output fences. | Bounded by slot completion, timeout or reset |

The VM is the security boundary. A BO is only reachable by a submission when
it is mapped into that submission's VM. A handle is only valid in the device
that created it; handles are not global kernel object names.

### 3. Operations

These are semantic operations, not a C ABI. The implementation chooses the
request encoding; it must preserve the inputs, results and validation rules.

| Operation | Inputs | Result / notes |
|---|---|---|
| Open / close | device | Per-client handle table; close releases VMs, BOs, fences and mappings |
| Query device | parameter or capability | Model, revision, feature bitmaps, MMU features, core count, VA/PA bits, thread limits, clock, ABI version, capability flags |
| Create / destroy VM | flags, requested VA range | VM handle; range may be narrowed by the driver |
| Map / unmap BO in VM | VM, BO, optional VA hint | GPU virtual address; unmapping waits for or fences in-flight users |
| Query VM fault | VM | Fault status, fault address, access type, source ID, whether the VM is still usable |
| Create / destroy BO | size, flags | BO handle; flags cover CPU-cacheable, GPU-cacheable, executable, and later scanout/export |
| Map / unmap BO for CPU | BO, protection | User pointer or offset; kernel tracks mappings for teardown |
| Sync BO | BO, range, clean/invalidate/flush | Explicit cache maintenance at the CPU/GPU boundary |
| Wait BO | BO, timeout, read-only or read-write | Completion or timeout; used before CPU access after a GPU write |
| Label BO | BO, short label | Debug only; no semantic effect |
| Submit | VM, slot hint or automatic, chain GPU address, BO list, input fences, output fence | Fence; validates the chain head and BO list, does not parse descriptors |
| Create / destroy / wait / query fence | fence, timeout | Signal on completion; fail on GPU fault or reset; wait is bounded |
| Reset | reason, scope | Global GPU reset; fails all in-flight fences; invalidates existing VMs and BOs |
| Timestamp | none | Monotonic GPU timestamp for profiling and fence diagnostics |
| Performance counters | optional session and configuration | v0 may return unsupported; `pan_kmod` performance operations are optional |

### BO CPU mappings and their lifetime (v0, implemented at ABI 0.4)

- A BO may be created with a CPU mapping that the driver clones into the
  calling team, or with the "no CPU map" flag for GPU-only buffers (the
  panfrost tiler heap is 128 MiB and never touched by the CPU).
- The driver owns the clone: it is removed when the BO is destroyed, not when
  userspace drops its last reference. Clients must not `munmap` it themselves.
  Mesa caches BOs after their last user, so a mapping must outlive ordinary
  reference drops but still end with the BO; letting userspace unmap on
  reference drop hands a stale pointer to the next cache reuse.
- Destroying a BO with in-flight users defers the free until completion, as
  above; the clone goes with it.

Power, clock, reset and DVFS are driver-owned in v0. Userspace does not set
them. The driver reports the current clock and power state in the device query
for diagnostics.

### 4. Submission and validation

- The chain is opaque. The kernel validates that the chain head lies inside a
  BO mapped into the submitting VM, that every BO in the submit belongs to that
  VM, and that the slot is free or queued. It does not parse job descriptors or
  shader payloads.
- The kernel bounds the submission: a chain that never completes is stopped by
  the watchdog, the slot is hard-stopped, and the outstanding fence fails.
- A submission pins or references its BOs until completion. Destroying a BO
  while it is in flight defers the free; it does not invalidate the GPU's view.
- A VM switch is not allowed under a running slot. The driver serialises slot
  use or rejects a submit that would require it.
- The driver owns the LPAE page tables and the IOVA allocator. Userspace never
  supplies a physical address or a translation-table base.
- The driver owns GPU interrupts, faults, watchdog and reset. A fault fails the
  affected fence and may escalate to a global reset; it never silently retries
  an opaque chain. For v0 the escalation is global: the fault fails every
  in-flight device fence, the slot is hard-stopped, and the GPU is reset and
  reinitialised when the slot cannot be cleared. Per-VM isolation is a later
  layer (see open question 4).

### 5. Cache and coherency

The board is not DMA-coherent. The interface therefore exposes explicit BO
synchronisation:

- after CPU writes and before submit: clean the range;
- after GPU writes and after the fence: invalidate the range before CPU reads;
- for a shared BO that both sides write: flush/invalidate at each handoff.

The kernel performs the maintenance on its own metadata and page tables. It
does not silently sweep every BO on every submit: that would hide incorrect
client behaviour and cost more than the first driver can afford. The test
harness is required to exercise the clean/invalidate path, and Mesa's existing
BO-sync expectations are the reference for where the calls belong.

### 6. Errors and reset

Errors are categories, not a frozen numeric list: invalid argument, bad handle,
out of memory, busy, timeout, GPU fault, reset, unsupported, I/O failure. A
fault reports the VM, fault status, fault address, access type and source ID
when the hardware supplies them.

Reset is global on this GPU. On reset:

- all in-flight fences fail;
- existing VMs and BOs are invalid and must be recreated;
- the device is reinitialised before a new open can use it;
- the client's recovery path is to destroy and recreate its GL context.

A client that does not recover cleanly must not leave the device unusable for
the next client.

### 7. `pan_kmod` mapping

Mesa 26.3.1, the pinned version, contains the `pan_kmod` abstraction and the
Haiku EGL platform. The backend mapping is:

| `pan_kmod` operation | v0 interface |
|---|---|
| Device create/destroy | Open/close and device query |
| User VA range query | Device query |
| BO alloc/free/import/export | BO create/destroy; import/export can be unsupported in the first milestone |
| BO mmap and wait | BO CPU map and wait |
| VM create/destroy/bind | VM create/destroy/map/unmap |
| Timestamp | Timestamp |
| Performance counters | Optional; report unsupported in v0 |
| Submit | Backend-specific submit; this is the part that may need a small Mesa patch because the generic `pan_kmod` operations do not carry it |

The Gallium driver and Midgard compiler are not forked. OS differences live in
the `pan_kmod` backend and the EGL platform. If the current Mesa API cannot be
satisfied without a Gallium change, the change is kept small, guarded and
recorded here; the fallback is a DRM-shaped shim, not a fork.

### 8. Presentation is not part of v0

The kernel interface does not own display modes, scanout or page flipping. The
display driver and accelerant remain the display authority (ADR 0001). v0
presents through the existing Mesa Haiku EGL platform and `BitmapHook`: the GPU
renders to a BO, the result is copied or shared into the view's `BBitmap`, and
`app_server` composites the window.

A BO export/import operation for zero-copy VOP scanout is a later addition. It
must use the same buffer object and a single shared-buffer contract for the
GPU, VOP and video decoder; it does not create a second allocator.

### 9. What stays flexible, and what does not

Flexible while v0:

- the request encoding and handle representation;
- mmap and cache-sync details;
- whether import/export exists yet;
- fence granularity and the exact submit arguments;
- internal queueing, power sequencing and profiling.

Not flexible:

- hardware semantics and register access rules;
- validation at the trust boundary: VM ownership, BO ownership, chain bounds,
  watchdog and reset;
- the licence boundary: no GPL kernel code, Mesa MIT/BSD with provenance;
- the app-facing `BGLView`/OpenGL API;
- the display/GPU split;
- the software fallback: llvmpipe and the framebuffer path must work without
  the GPU driver.

## Alternatives considered

| Alternative | Why it was not chosen |
|---|---|
| Implement the panfrost DRM UAPI and a libdrm shim | Reuses Mesa's existing Linux backend, but imports DRM/GEM/syncobj semantics the OS does not have. Keep as a fallback if the native `pan_kmod` backend cannot be made to work without a Gallium change. |
| Expose a stable ABI immediately | The first driver has not yet discovered the real object-lifetime and reset requirements. A premature stable ABI would freeze mistakes and make Mesa updates harder. |
| Put 3D submission in the accelerant | The accelerant is a display-side, per-screen module with no GL context, VM, BO or fence model. It would couple GL to `app_server`. |
| Let the kernel parse job chains | The chain is Mesa's Midgard format, not a kernel ABI. Parsing it duplicates Mesa, adds a second source of truth and slows every submit. Validate bounds; do not interpret. |
| Let the GPU driver own scanout | The display driver and accelerant own modes and the frame buffer. Ownership stays there; buffer sharing is an explicit later contract. |
| Make cache maintenance automatic for every BO | Hides incorrect client behaviour and costs a sweep per submit. Expose explicit sync, test it, and keep the option to add a debug check. |

## Consequences and risks

- **ABI churn.** The interface is expected to change during the first driver.
  The cost is confined to the in-tree Mesa backend and test harness, not to
  third-party applications.
- **Mesa coupling.** `pan_kmod` is a moving Mesa interface. The backend must
  track the pinned Mesa version; a Mesa update is a kernel-interface review,
  not an automatic bump.
- **Performance.** v0 may use one queue, synchronous waits and a bitmap
  presentation copy. Correctness comes first; zero-copy, multiple queues and
  DVFS follow.
- **Reset is harsh.** Existing VMs and BOs do not survive a reset. That is the
  hardware's global-reset model, not an interface shortcut. The client must
  recreate its context.
- **Coherency.** A client that omits BO sync gets stale or corrupt data. The
  interface documents the requirement; the test harness must prove the path.
- **Power/thermal.** v0 uses the existing OPP table and does not fight the
  governor. A production driver needs a power/thermal policy and coordination
  with the display driver.
- **No stable external API.** This is deliberate. The first driver is a
  pathfinder; making it a platform ABI before the spikes complete would be the
  expensive mistake.

## Evolution rules

- Add an operation: minor version, capability flag, no change to existing
  semantics.
- Change an operation's meaning or lifetime rules: major version; update the
  Mesa backend and test harness in the same series; record the change here.
- Remove an operation: keep it returning unsupported for one version, then
  remove it after the in-tree consumer stops using it.
- The interface becomes v1 only after the kernel spike, the Mesa spike and the
  first windowed triangle pass, and only with a written statement of what is
  now stable.
- Every change that invalidates a previously documented assumption updates
  this ADR, ADR 0002's baseline and the bring-up checklist.

## Test plan

- Interface loop: create/destroy VMs and BOs, map/unmap, submit and wait 10,000
  times; no handle leak, no stale fence, no kernel debugger entry.
- Validation: submit a chain address outside the VM, a BO from another VM, a
  destroyed handle and a looping chain; each is rejected or watchdog-stopped,
  and the device remains usable after reset.
- Cache: CPU fill → clean → submit → fence → invalidate → CPU read; compare
  with the expected pattern on a non-coherent board.
- Multiple contexts: two VMs, a shared BO in both, independent submissions;
  no cross-context corruption.
- Reset: fail every in-flight fence, recreate contexts, submit again.
- Suspend/resume: idle and active GPU; contexts either survive or fail cleanly;
  the display path is unaffected.
- Mesa: surfaceless/pbuffer clear matches llvmpipe; then a windowed triangle
  through `BGLView`/EGL.
- Regression: remove the GPU driver; llvmpipe and the framebuffer desktop still
  work.

## Open questions

1. Does Mesa accept a non-DRM `pan_kmod` backend, or does the Haiku backend
   need a small downstream patch? The spike answers this.
2. Is a per-open device handle, with VMs and BOs scoped to it, sufficient for
   Mesa's share groups, or is cross-process export needed in v0?
3. Should the kernel perform a debug-only cache sweep at submit to catch
   missing BO sync, or is the test harness enough?
4. Fault-to-fence escalation is resolved for v0 (provisional, 2026-11-28):
   global escalation. A fault fails all in-flight device fences; the driver
   hard-stops the slot, and if the slot cannot be cleared it resets and
   reinitialises the GPU. Per-VM isolation, where only the faulting VM's fences
   fail, is deferred until there is more than one live VM.
5. Does the first presentation path copy the whole frame into a `BBitmap`, or
   can the EGL platform share the BO directly with `app_server`?
6. When does the interface become v1, and which consumers are allowed to
   depend on it?
7. Who owns GPU power/clock sequencing once the display driver also needs
   clocks: the GPU driver, a platform service, or the device tree?

## Sources consulted

- `gpu-mali-t860.md` — identity, job slots, descriptor/chain rules, MMU, page
  tables, faults, power, cache and buffer sharing.
- `3d-stack.md` — the Mesa-side integration and presentation plan.
- ADR 0001 — accelerant/3D boundary; ADR 0002 — project baseline.
- Mesa 26.3.1 (MIT): `src/panfrost/lib/kmod/pan_kmod.h`,
  `panfrost_kmod.h`, `src/gallium/drivers/panfrost/`, `src/egl/drivers/haiku/`,
  `src/gallium/winsys/sw/hgl/`. The pinned tag contains `pan_kmod` and the
  Haiku EGL platform.
- Linux `drivers/gpu/drm/panfrost` is GPL-2.0 and remains a behaviour reference
  only; its facts are marked `[GPL]` in the target documents.
