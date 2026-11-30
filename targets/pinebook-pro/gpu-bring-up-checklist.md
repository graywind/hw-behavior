# Mali-T860 GPU bring-up checklist

Status: draft
Board: Pinebook Pro (RK3399), Mali-T860MP4
Sources consulted:
- `gpu-mali-t860.md` — identity, feature registers, job slots, descriptor and
  chain rules, MMU and page tables, faults, power, clocks, reset and the
  observed Debian state.
- `mali-midgard-isa.md` — the userspace-owned shader and tiler data; not a
  kernel requirement.
- `3d-stack.md` — Mesa panfrost and the Haiku EGL/`pan_kmod` integration.
- ADRs 0001, 0002, 0008.
- Mesa 26.3.1 (MIT), pinned by RenkuOSPorts.
- Observation: Debian 13, kernel 6.12.115, 2026-11-26/27; panfrost binds the
  T860, no firmware is loaded, and the GPU runs GL 3.1 / GLES 3.1.

Related:
[`decisions/0008-gpu-kernel-interface.md`](../../decisions/0008-gpu-kernel-interface.md),
[`decisions/0001-accelerant-model-and-hardware-3d.md`](../../decisions/0001-accelerant-model-and-hardware-3d.md),
[`3d-stack.md`](3d-stack.md),
[`gpu-mali-t860.md`](gpu-mali-t860.md),
[`vop-rk3399.md`](vop-rk3399.md),
[`thermal-power.md`](thermal-power.md)

## How to use this checklist

This is a gate list, not a wish list. A phase is complete only when its
evidence is recorded and the pass condition is met. A build is not evidence
that a GPU operation worked.

For each phase record:

- the image or commit tested, and its hash;
- the board, dock and plug orientation;
- the exact test, command or program;
- the log, register dump or pixel comparison;
- the pass/fail result and the next action.

If a phase finds that the documented hardware behaviour is wrong, stop and
update the target document. Do not carry a workaround in the driver without
recording why.

The first driver is a pathfinder. The interface in ADR 0008 is a **draft, not
a ratified project decision**, and the v0 interface is experimental. Expect
churn in the interface and the Mesa backend, but not in the hardware semantics,
validation or licence boundary. This checklist is a planning aid from the
hardware-behaviour effort, not an approved project plan.

## Phase 0 — readiness and provenance

Entry: board boots RenkuOS from SD or USB to a desktop; the debug console and
log capture work; the dock or a USB Ethernet path is available for iteration.

- [ ] Confirm the GPU hardware: `ff9a0000.gpu`, Mali-T860MP4, model/revision
      from Debian and from the behaviour document.
- [ ] Confirm there is no firmware requirement for the T860 in this stack.
- [ ] Read ADR 0008 and record the v0 interface version the test harness will
      use.
- [ ] Confirm the licence boundary: the kernel driver is new MIT-compatible
      code; Mesa is MIT; Linux panfrost is a GPL-2.0 behaviour reference only.
- [ ] Record the test path: boot medium, serial/debug console, log collection,
      and how to recover a hung board.
- [ ] Confirm the software fallback: llvmpipe 3D and the framebuffer desktop
      work with no GPU driver loaded.

Pass: the board, test path, fallback and licence position are recorded.

## Phase 1 — identity, power, clock and reset

Entry: phase 0 complete; a kernel driver skeleton or kernel self-test that can
map the GPU register window.

- [ ] Map the GPU register window; read `GPU_ID`, feature and present bitmaps,
      MMU features and core count.
- [ ] Compare the values with the Debian observation and the decoded tables in
      `gpu-mali-t860.md`; record any difference.
- [ ] Enable the GPU power domain, clock and reset in the documented order;
      confirm the identity readback changes from 0/all-ones to the expected
      model.
- [ ] Exercise soft reset and confirm it completes; record the timeout path.
- [ ] Read the core power/readiness bitmaps before and after unit power.
- [ ] Idle the GPU and confirm the power/clock teardown order.

Pass: identity and feature bitmaps match the board; reset completes; power and
clock sequencing is repeatable across a reboot.

Failure signatures to record: zero/all-ones identity (clock/power/base),
reset never completes (clock gated, domain off, hung GPU), wrong model or
feature set (wrong base or stale firmware state).

## Phase 2 — VM, BO, mmap and cache

Entry: phase 1 complete; the driver can allocate kernel memory and map it into
a client.

- [ ] Create a VM and allocate a root LPAE page table at the documented
      alignment; programme `TRANSTAB`, `MEMATTR`, `TRANSCFG`.
- [ ] Create a BO, map it into the VM, and read back the GPU virtual address.
- [ ] CPU-map the BO; fill a known pattern; clean the cache; submit no job yet;
      read the pattern back through the CPU.
- [ ] Unmap the BO; confirm a CPU access through the stale mapping is rejected.
      The GPU fault path is exercised in phase 4 with a submitted chain.
- [ ] Destroy the VM and BO; confirm no leaked pages, areas or handles.
- [ ] Repeat the create/map/unmap/destroy loop enough times to expose a leak.

Pass: the CPU pattern survives the map/sync path; a stale access is rejected;
no leaks.

## Phase 3 — first GPU job

Entry: phase 2 complete; the test harness can build the smallest chain the
documented descriptor format allows.

- [ ] Build a chain inside a BO mapped into the VM; clean it before submit.
- [ ] Select a free job slot; programme the slot registers; start the chain.
- [ ] Observe the completion interrupt and the slot state; wait on the fence
      with a bounded timeout.
- [ ] Invalidate the output BO after the fence; read the result on the CPU.
- [ ] Compare the result with the expected pattern.
- [ ] Repeat the submit/wait/read loop; confirm no stale completion or missed
      interrupt.
- [ ] Confirm a deliberately long or looping chain is stopped by the watchdog
      rather than hanging the board.

Pass: one clear or write-value job completes, the output is correct, and the
watchdog path is exercised.

## Phase 4 — faults and reset

Entry: phase 3 complete; the driver can submit and wait reliably.

- [ ] Submit a chain whose head is outside every BO mapped in the VM; confirm
      rejection before the GPU or a captured fault.
- [ ] Submit a BO handle from another VM; confirm rejection.
- [ ] Use a destroyed handle; confirm rejection.
- [ ] Trigger an MMU fault with a valid chain that addresses an unmapped VA;
      record `AS_FAULTSTATUS`, `AS_FAULTADDRESS`, access type and source ID.
- [ ] Trigger the watchdog with a looping chain; confirm hard stop, fence
      failure and reset.
- [ ] After reset, confirm all in-flight fences failed, existing VMs/BOs are
      invalid, and a newly created context can submit again.
- [ ] Confirm the display and the rest of the desktop are unaffected by the
      GPU reset.

Pass: every invalid submit is rejected or captured; reset recovers; the next
context works.

## Phase 5 — Mesa `pan_kmod` and a surfaceless clear

Entry: phases 3 and 4 complete; Mesa 26.3.1 can be built for RenkuOS/arm64.

- [ ] Build Mesa 26.3.1 with the panfrost Gallium driver and the Haiku EGL
      platform enabled, keeping llvmpipe as the fallback.
- [ ] Implement the Haiku `pan_kmod` backend over the v0 interface: device
      query, VM create/bind, BO create/map/wait, timestamp, and the submit
      path.
- [ ] Keep the Gallium driver and Midgard compiler unchanged; record any
      small Mesa patch needed for a non-DRM backend.
- [ ] Run `eglinfo` and `es2_info`; confirm the panfrost renderer is selected
      when the GPU driver is present.
- [ ] Render a surfaceless or pbuffer clear; read it back and compare with
      llvmpipe.
- [ ] Remove the GPU driver and confirm llvmpipe is selected again.

Pass: panfrost is reported, the clear matches llvmpipe within the recorded
tolerance, and the fallback still works.

## Phase 6 — hardware EGL and `BGLView`

Entry: phase 5 complete; the EGL platform can select a hardware screen.

- [ ] Add hardware screen selection to Mesa's Haiku EGL platform; the current
      platform creates `sw_screen_create` unconditionally and must not do so
      when the GPU driver is available.
- [ ] Present through the existing `BitmapHook`: render to a BO, make the
      result available as a `BBitmap`, and let `BGLView` draw it.
- [ ] Render the first triangle in a `BGLView` window; compare with llvmpipe.
- [ ] Test resize, expose, minimise/restore and quit.
- [ ] Test a second `BGLView` and a context without a window (pbuffer).
- [ ] Confirm a missing or failed GPU driver falls back to llvmpipe without
      changing the application.

Pass: a hardware-rendered triangle appears in a `BGLView`; resize/expose/quit
are clean; the fallback is intact.

## Phase 7 — multiple contexts, share groups and stress

Entry: phase 6 complete; the window path is stable for one context.

- [ ] Create two VMs and submit independently.
- [ ] Map one BO into both VMs; share it through the Mesa share-group path;
      confirm no cross-context corruption.
- [ ] Run a 10,000-submit loop with fences and BO churn; check handles, areas,
      fences and kernel memory.
- [ ] Run a mixed workload: one windowed GL client and one off-screen client.
- [ ] Trigger a fault in one context and confirm the other context and the
      desktop behave as documented (global reset means both fail cleanly).
- [ ] Measure idle and load power/clock; confirm the GPU does not prevent the
      display or CPU from idling.

Pass: no leaks, no stale fences, no kernel debugger entry, and reset behaviour
is understood.

## Phase 8 — applications and regression

Entry: phase 7 complete; the stack is stable enough to run the stock demos.

- [ ] GLTeapot, Haiku3D and a GLUT program render on the GPU.
- [ ] One real GL/GLES application or game runs through the same path.
- [ ] A WebGL 1 and WebGL 2 page renders, if a browser with an EGL/GLES path is
      available.
- [ ] The desktop remains software-drawn; no regression in `app_server`.
- [ ] Run with the GPU driver absent; llvmpipe and the framebuffer desktop
      still work.
- [ ] Suspend/resume on an idle and an active GPU; record what survives and
      what must be recreated.
- [ ] Run a 30-minute sustained load; record GPU clock, temperature, CPU
      temperature and any throttle.
- [ ] Confirm the dock Ethernet and storage paths still work before and after
      the GPU workload.

Pass: the stock demos and one real application run on the GPU; the desktop and
fallbacks are unchanged; sustained load is stable.

## Phase 9 — hardening and handover

Entry: phase 8 complete; the path is understood well enough to remove
bring-up scaffolding.

- [ ] Remove or make opt-in every bring-up register dump, heartbeat, temporary
      setting and debug screen path.
- [ ] Confirm the v0 interface version and capability flags match the shipped
      Mesa backend.
- [ ] Decide whether the first stable interface is v1; if so, write the
      stability statement and update ADR 0008.
- [ ] Update `gpu-mali-t860.md`, `3d-stack.md` and ADR 0002 with the observed
      facts and the new state.
- [ ] Record the performance baseline against llvmpipe and the power/thermal
      result.
- [ ] Confirm the licence audit: no GPL kernel code, Mesa/BSD provenance
      recorded, new files have SPDX identifiers.
- [ ] Keep the software fallback and the framebuffer path as regression tests.

Pass: a clean image, a documented interface, a reproducible test result, and
no temporary diagnostics in the release path.

## Cross-cutting gates

### Interface version

Every phase records the v0 major/minor version and capability flags it used.
A change that alters object lifetime, cache rules, submit arguments, fence
semantics or reset behaviour is a major change; update ADR 0008 and the Mesa
backend in the same series.

### Evidence to keep

- image/commit hash and kernel build;
- board and dock, plug orientation;
- serial/debug-console log and syslog;
- GPU identity, feature and fault register dumps;
- fence and BO handle traces for failures;
- pixel comparison against llvmpipe;
- power, clock and temperature readings.

### Decision triggers

Stop and write or update an ADR when:

- a hardware fact differs from `gpu-mali-t860.md`;
- the native `pan_kmod` backend needs a Gallium or compiler change;
- the EGL hardware-screen design needs a new API or a change to `BGLView`;
- reset semantics or cache rules change;
- the display or video path needs a second buffer allocator;
- the first driver is proposed as a stable external ABI.

### Do not do

- Do not add DRM/KMS, GEM handles or libdrm to make Mesa's Linux backend fit.
- Do not add GPU job submission to the accelerant or `app_server`.
- Do not add a new `BGLRenderer` add-on; the current app-facing path is
  libglvnd `BGLView` over EGL.
- Do not make the display driver, RGA2, video decode or a GL compositor a
  prerequisite for the first GPU job.
- Do not remove the llvmpipe/framebuffer fallback.
- Do not leave temporary bring-up instrumentation in a release image.

## Minimal acceptance matrix

| Gate | Minimum evidence | Fail means |
|---|---|---|
| Identity | Model/revision and feature bitmaps match the board | Power/clock/base is wrong; do not proceed |
| VM/BO | CPU pattern survives map/sync/unmap; unmapped access faults | Cache or page-table bug |
| First job | One chain completes; output correct; watchdog tested | Slot, interrupt, fence or chain bug |
| Fault/reset | Invalid submits rejected; global reset recovers | Validation or reset gap; do not build Mesa on it |
| Mesa | panfrost reported; surfaceless clear matches llvmpipe | Backend or build is wrong |
| Window | Triangle in `BGLView`; resize/expose/quit clean | EGL/presentation path is wrong |
| Stress | 10,000 submits; two contexts; no leaks or stale fences | Lifetime or fence bug |
| Regression | llvmpipe and framebuffer desktop work with the driver absent | Fallback or coupling bug |
| Load | 30 minutes stable; power/thermal recorded | Thermal/DVFS or reset problem |
| Handover | Clean image; docs and ADR updated; no diagnostics | Not ready to call the path finished |

## Test plan

The phase gates above and the minimal acceptance matrix are the test plan.
Each gate names its evidence and failure meaning; run them in order and do not
start the next phase until the previous gate passes.

## Open questions

- Which power/clock sequence does the Pinebook Pro revision require at the
  first GPU job? The observed Debian state is in `gpu-mali-t860.md`; the
  board-specific sequence still needs a hardware run.
- Does the T860 need the same reset quiesce as the T760, and for how long?
- Are the tiler heap sizes in the current jobs sufficient for the stress gate,
  or does the heap need explicit reclamation?
