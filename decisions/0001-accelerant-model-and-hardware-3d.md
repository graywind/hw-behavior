# 0001 — Accelerant model and the hardware 3D boundary

Status: proposed
Date: 2026-11-28
Scope: RenkuOS graphics architecture, first target Pinebook Pro (RK3399,
Mali-T860MP4)
Related: [`3d-stack.md`](../targets/pinebook-pro/3d-stack.md),
[`graphics-driver.md`](../targets/pinebook-pro/graphics-driver.md),
[`gpu-mali-t860.md`](../targets/pinebook-pro/gpu-mali-t860.md),
[`mali-midgard-isa.md`](../targets/pinebook-pro/mali-midgard-isa.md),
[`rga-rk3399.md`](../targets/pinebook-pro/rga-rk3399.md),
[`vop-rk3399.md`](../targets/pinebook-pro/vop-rk3399.md)

## Decision in one page

RenkuOS keeps the accelerant model it inherited from BeOS as the authority for
display, cursor, page flipping and the optional 2D hooks. Hardware 3D is added
as a separate GPU stack, not as a new accelerant feature:

- the kernel gets a native Mali device driver that owns power, clocks, the GPU
  MMU, job slots, buffer objects and fences; it needs no DRM, KMS or libdrm;
- the userland renderer is Mesa's panfrost Gallium driver and Midgard compiler
  (MIT), reached through a Haiku `pan_kmod` backend and a hardware path in
  Mesa's Haiku EGL platform;
- applications keep using the existing `BGLView`/OpenGL kit, which in the
  current tree is libglvnd's HGL implementation over EGL;
- the old `BGLRenderer` renderer add-ons remain a compatibility path for the
  Mesa 7.9.2 and 22 packages. They are not the interface to extend.

The display accelerant and the GPU driver are two drivers. They may need to
coordinate power and clocks, but neither owns the other's hardware.

## Why this needs a decision record

The repository contains enough hardware behaviour to start both a display
driver and a GPU driver. It does not yet record where the new code belongs in
the OS. Two mistakes are easy to make:

1. Treating the accelerant as a general graphics driver and adding Mali job
   submission to it, because the accelerant API has a `B_3D_ACCELERATION`
   engine-capability flag.
2. Importing Linux DRM/KMS so Mesa's existing Linux paths can be reused,
   which would replace the OS's display model rather than extend it.

Both would work in a narrow sense and both would drift away from what
RenkuOS already is. This record fixes the boundary before implementation
starts.

## The accelerant model

### Objects and ownership

The model has four layers:

| Layer | Owns | Runs in | Examples in the tree |
|---|---|---|---|
| Kernel graphics driver | The device node, shared information, frame-buffer clone, mode/DPMS/private ioctls, interrupts | Kernel | `framebuffer`, `vesa`, per-card drivers under `src/add-ons/kernel/drivers/graphics/` |
| Accelerant | Mode list, mode policy, frame-buffer view, cursor, DPMS, brightness, retrace, overlays, optional 2D engines | Userland add-on | `framebuffer.accelerant`, `vesa.accelerant`, `intel_extreme`, `radeon_hd`, `ati`, `nvidia`, `virtio` |
| `app_server` | Window management, drawing, clipping, cursor policy, page-flip policy, overlays | Userland server | `AccelerantHWInterface`, `HWInterface`, `DWindowHWInterface` |
| OpenGL kit / renderer | GL contexts and rendering | Userland | `BGLView` in libglvnd, Mesa EGL platform, legacy `BGLRenderer` add-ons |

The accelerant is not a kernel module. The kernel driver returns a signature
through `B_GET_ACCELERANT_SIGNATURE`; `app_server` loads
`/accelerants/<signature>` and calls the accelerant's entry point. The
accelerant receives the device file descriptor in `B_INIT_ACCELERANT`, clones
the shared information and frame buffer, and uses private ioctls for anything
the kernel must do. A second screen or a direct-screen application gets a
clone of the accelerant rather than a second driver.

This split is the part worth preserving. It lets a card driver expose modes and
a frame buffer without teaching the kernel about every GPU, and it lets the
display server own policy without owning hardware.

### Hook groups

The public contract is `headers/os/add-ons/graphics/Accelerant.h`. Its groups,
and what RenkuOS does with them today:

| Group | Hooks | Required | Current use |
|---|---|---|---|
| Lifecycle | init, uninit, clone info, clone, device info | yes | `app_server` loads and initialises the accelerant; `BWindowScreen` clones it |
| Modes | mode count, mode list, set/get mode, frame-buffer config, pixel-clock limits | yes | Normal desktop mode setting and frame-buffer access |
| Optional display | timing constraints, propose/preferred mode, monitor info, EDID, move display | optional | Used when the accelerant provides them; `B_MOVE_DISPLAY` is used for page flipping |
| Cursor | set shape, set bitmap, move, show | optional | Used when present; otherwise the cursor is drawn in software |
| DPMS and brightness | capabilities, get/set DPMS, get/set brightness | optional | Used when present |
| Retrace | retrace semaphore | optional | `WaitForRetrace()` uses it for page-flip pacing |
| Overlays | count, formats, allocate/release/configure | optional | `app_server` overlay path when the accelerant supports it |
| Engines | engine count, acquire, release, wait idle, get/sync token | required by the API | Normal `AccelerantHWInterface` does not require them; `BWindowScreen` direct mode does |
| 2D | blit, fill, invert, span, transparent blit, scaled filtered blit | optional | Implemented by several accelerants; not called by `app_server`'s normal drawing path |

Two details matter for the 3D decision:

- **The normal desktop path is software drawing.** `app_server` draws into a
  back buffer with its own rasteriser. `AccelerantHWInterface::_CopyBackToFront`
  delegates to `HWInterface::_CopyBackToFront`, which copies rectangles from
  the back buffer to the front buffer (`src/servers/app/drawing/HWInterface.cpp`).
  The accelerant contributes mode setting, the frame buffer, cursor, DPMS,
  retrace, overlays and page flipping, not per-primitive drawing.
- **Page flipping is the one accelerated presentation path in normal use.**
  When the accelerant supports a second page, `AccelerantHWInterface` uses a
  double-height virtual screen and `B_MOVE_DISPLAY` to switch pages at retrace.
  It still copies the frame into the hidden page first; the flip avoids
  tearing, not the copy.

### Direct screen and the 2D hooks

`BWindowScreen` is the heritage direct-access path. It clones the accelerant,
sets a mode, obtains the frame buffer, acquires a `B_2D_ACCELERATION` engine,
and exposes selected hooks to the application through `CardHookAt()`: fill
rectangles at several depths, screen-to-screen blit, scaled filtered blit and
a card-idle sync. `DWindowHWInterface` in `app_server` loads the same engine
and 2D hooks for the direct-screen path, but the calls in this tree come from
the game kit's helpers, not from `app_server`'s ordinary drawing.

This is where the accelerant's 2D capability is real. It is also where it
stops: the engine token is a 2D command-submission handle, the hooks are
rectangle operations, and there is no context, shader, buffer-object or fence
model.

### 3D in the heritage

The engine-capability enum declares `B_3D_ACCELERATION` next to
`B_2D_ACCELERATION`, so the BeOS API anticipated a 3D engine. No accelerant in
the RenkuOS tree advertises it; the in-tree accelerants declare a 2D engine or
no capability at all. The actual BeOS/Haiku 3D path was the OpenGL kit and its
renderer add-ons, not the accelerant engine hooks.

That distinction is the reason this decision does not extend the accelerant
for Mali. The flag is declared, but no in-tree accelerant implements it; it is
not a usable 3D contract.

### Heritage versus current RenkuOS

| Capability | BeOS heritage | RenkuOS today (2026-11) | Direction |
|---|---|---|---|
| Kernel display driver + accelerant signature | yes | yes, including the `framebuffer` fallback | Keep |
| Mode list and mode setting | yes | yes in accelerants that support it; the `framebuffer` accelerant is fixed-mode | Keep |
| Frame buffer and clone | yes | yes | Keep |
| Hardware cursor | yes | optional, accelerant-dependent | Keep |
| DPMS and brightness | yes | optional, accelerant-dependent | Keep |
| Retrace semaphore and page flip | yes | yes, used by `app_server` | Keep |
| Overlays | yes | hooks and `app_server` overlay path | Keep |
| 2D fill/blit engine | yes | implemented by several accelerants; used by direct-screen applications, not by normal `app_server` drawing | Keep as 2D, not as a 3D base |
| `B_3D_ACCELERATION` engine | declared | no accelerant advertises it | Do not build on it |
| `BGLRenderer` add-ons | yes | legacy Mesa 7.9.2 and 22 packages (`mesa_swrast`, `mesa_swpipe`); current GL is libglvnd HGL over EGL | Compatibility only |
| `BGLView` / OpenGL kit | yes | current, implemented by libglvnd's HGL over EGL | Preserve the API |
| Hardware 3D | no | no; Mesa is software (llvmpipe/lavapipe) | Add through Mesa, below this API |

## The current 3D path, before any hardware driver

The current tree is further along than the historic renderer-add-on design,
and this is the part that must lead:

- **`BGLView` is libglvnd, over EGL.** RenkuOSPorts' `libglvnd` recipe
  describes it as translating the OpenGL kit to an EGL-based pipeline. Its
  HGL implementation in `src/HGL/GLView.cpp` creates an EGL display, surface
  and context, makes them current in `LockGL()`/`UnlockGL()`, swaps through
  EGL, and draws the resulting bitmap in `Draw()`. The renderer keeps a
  `BitmapHook` and a `BBitmap` for presentation.
- **Mesa 26.3.1 is the current Mesa package.** It builds with
  `-Dplatforms=haiku -Dgallium-drivers=llvmpipe -Dvulkan-drivers=swrast`,
  EGL and libglvnd enabled, and Vulkan through lavapipe. The EGL vendor is
  installed as `libEGL_mesa` under the OpenGL add-ons directory.
- **Mesa 22 is the heritage path.** It builds `-Dgallium-drivers=swrast`,
  installs `libswpipe.so` as the `opengl/Software Pipe` `BGLRenderer` add-on,
  and its patchset disables EGL. Mesa 7.9.2 is the older gcc2 `swrast` path.
- **Mesa's Haiku EGL platform is software-only by construction.**
  `src/egl/drivers/haiku/egl_haiku.cpp` creates its screen with
  `sw_screen_create(hgl_create_sw_winsys())`. `hgl_sw_winsys` allocates
  `BBitmap` display targets and hands them to the `BitmapHook` owned by
  `BGLView`. There is no hardware screen or hardware display-target path in
  this platform yet.

So the gap is not "write a renderer add-on". It is "teach the existing EGL
platform to create a hardware screen and present its output through the
existing bitmap hook".

## The Mesa-side integration point

Mesa's panfrost Gallium driver and the Midgard compiler are MIT. They encode
the shaders and job chains; the kernel driver does not. The OS-facing seam is
Mesa's `pan_kmod` abstraction, not the older `panfrost_winsys` language used in
some earlier notes:

- `src/panfrost/lib/kmod/pan_kmod.h` defines a `pan_kmod_ops` table for device
  creation, VM creation and binding, buffer allocation/import/export/mapping,
  waiting, labels, timestamps and performance counters.
- `src/panfrost/lib/kmod/pan_kmod.c` selects a backend by name from a table
  containing `panfrost`, `panthor` and, when enabled, virtio backends.
- Job submission is backend-specific: the panfrost path uses
  `panfrost_kmod_submit()` with the panfrost DRM submit structure. A Haiku
  backend therefore has to cover both the generic object operations and the
  submit path, either by implementing the same backend-private operation or by
  adding a generic submit operation to the abstraction.

The panfrost DRM UAPI header is MIT, not GPL. The *kernel implementation* in
Linux is GPL-2.0, which is why the kernel driver here is written from the
hardware documents rather than ported. The userland Gallium driver, compiler
and UAPI header are the reusable half.

A native `pan_kmod` backend is the best fit because it keeps the OS boundary
where Mesa already put it. The alternative, a fake DRM device plus the
existing panfrost backend, imports GEM handles, DRM ioctls and a file-descriptor
model the OS does not otherwise have. It is legally possible with the MIT UAPI
but adds a compatibility layer that will need maintenance for every Mesa
release.

## Decision

### 1. The accelerant remains the display and 2D authority

The display kernel driver and its accelerant keep ownership of:

- VOP/eDP mode setting, the frame buffer, cursor, DPMS, brightness and retrace;
- page flipping and overlays;
- the optional 2D hooks, including RGA2 or VOP-assisted operations if they are
  added later.

`app_server` keeps ownership of window management, drawing and compositing.
The normal desktop remains software-drawn. A GL compositor is a separate
project and is not required for hardware 3D applications.

### 2. The GPU is a separate kernel driver

The Mali driver owns:

- GPU power, clocks and reset;
- the GPU MMU, per-context address spaces and fault handling;
- the job slots, submission, completion interrupts and watchdog;
- buffer objects, CPU mapping, cache maintenance and fences;
- global reset and recovery.

It does not own display modes, the scanout frame buffer, the cursor or DPMS.
It does not expose DRM device nodes and does not require libdrm. If the GPU and
display drivers need to coordinate a shared clock or power domain, that
coordination belongs in a small platform/clock service or in device-tree
description, not in direct calls from one driver into the other.

### 3. Hardware 3D enters through Mesa's existing Haiku path

Implementation order:

1. Add `panfrost` to the Mesa build alongside `llvmpipe`, for the architectures
   that have the GPU driver. Keep llvmpipe as the fallback.
2. Implement a Haiku `pan_kmod` backend over the native GPU device API. Keep
   the Gallium driver and Midgard compiler unchanged; isolate OS-specific
   changes in the backend and, if unavoidable, in small guarded hooks.
3. Extend the Haiku EGL platform so it can select a hardware `pipe_screen` and
   present through the existing `BitmapHook`. The first version may render to
   a GPU buffer object and copy it into the view's `BBitmap`; a zero-copy path
   can follow once buffer sharing with the display driver is defined.
4. Keep `BGLView` and the OpenGL kit API unchanged. Applications, GLUT,
   GLTeapot and Haiku3D must not need source changes.
5. Keep the Mesa 7.9.2 and 22 `BGLRenderer` packages as compatibility
   packages. Do not add new hardware support to that ABI.

### 4. Boundary rules

These are the rules that keep the implementation from drifting:

- Do not add Mali job submission, shader loading or GL contexts to the
  accelerant. `B_3D_ACCELERATION` is not an implemented contract.
- Do not make the GPU driver set display modes or own the scanout buffer.
- Do not import DRM/KMS or libdrm to make Mesa's Linux path fit.
- Do not fork the panfrost Gallium driver or the Midgard compiler; put OS
  differences behind `pan_kmod` and the EGL platform.
- Do not make the desktop depend on the GPU driver. With the GPU driver absent
  or unloaded, llvmpipe and the software desktop must still work.
- Do not make 2D acceleration a prerequisite for 3D. RGA2 and VOP scaling are a
  separate 2D project and require their own `app_server` integration decision.

## Alternatives considered

| Alternative | Why it was not chosen |
|---|---|
| New `BGLRenderer` add-on for panfrost | The current `BGLView` is libglvnd HGL over EGL, not the old renderer-add-on loader. A new add-on would fork the GL stack, duplicate context and presentation code, and leave the EGL path without a hardware driver. It remains useful only if a compatibility requirement for the Mesa 7.9.2/22 ABI appears. |
| Extend the accelerant with private 3D hooks | The accelerant is a per-display userland module with clone, mode and 2D-engine semantics. It has no GL context, buffer-object, VM or fence model, and its lifetime is the display server's. This would couple GL to `app_server` and break context isolation. |
| Fake DRM device plus Mesa's existing panfrost backend | Reuses more of Mesa's current backend but adds a foreign kernel ABI, GEM handles, DRM ioctls and syncobj semantics to an OS with no DRM. The UAPI is MIT, so the licence is not the blocker; the architectural cost and maintenance burden are. Keep as a fallback if the native `pan_kmod` backend proves impossible without changing the Gallium driver. |
| Import Linux/BSD DRM/KMS wholesale | RenkuOS has no linuxkpi or KMS device model, and its display server owns the frame buffer. This would replace the accelerant model rather than extend it, and the Mali kernel driver it would bring is GPL-2.0. |
| Stay software-only | Does not meet the hardware 3D goal. It remains the fallback and the regression baseline, not the target. |

## Consequences

Positive:

- The display architecture stays recognisably RenkuOS/BeOS. Existing
  accelerants, `app_server`, `BGLView`, GLUT and the demos keep working.
- The reusable 3D half is MIT Mesa: the panfrost Gallium driver, the Midgard
  compiler and the UAPI header. No GPL kernel code enters the tree.
- The GPU driver can be developed and tested independently of the VOP
  accelerant, using off-screen rendering and a bitmap presentation path.
- The same `pan_kmod` backend and buffer-object interface can later serve
  video decode and a VOP zero-copy path without redesigning the GPU driver.

Negative:

- Two kernel drivers must coordinate power and clocks. That coordination is a
  real design task, not a one-line call.
- Mesa's Haiku EGL platform currently hardcodes a software screen. It must grow
  a screen-selection and hardware-presentation abstraction before panfrost can
  present.
- The first presentation path copies a full frame from the GPU buffer to a
  `BBitmap`. At 1920x1080 RGBA that is about 8 MiB per frame, roughly 500 MB/s,
  which is affordable but not free.
- `pan_kmod` is a moving Mesa interface. The Haiku backend will need to track
  Mesa releases and, ideally, be upstreamable.
- The board is not DMA-coherent. Every shared buffer needs explicit cache
  maintenance at the CPU/GPU boundary.
- The GPU has global reset only. A fault stops every context; recovery means
  failing all in-flight fences and letting clients recreate their contexts.

## Implementation direction

This is the order that keeps each step testable and the software path intact.

1. **Confirm the display baseline.** Keep the current `framebuffer` or VOP
   accelerant as the display owner. No GPU work depends on changing it.
2. **Kernel GPU driver, registers first.** Power, clocks, reset, identity,
   feature readback, one address space, one clear job, fault capture. Test
   with a kernel self-test that writes a pattern through the GPU and reads it
   back.
3. **Buffer and submit API.** Device open/close, query, buffer create/destroy,
   map/unmap, VM bind, submit, wait, reset, timestamp. Test with a userland
   program that submits a clear job, waits on a fence, and survives a deliberate
   MMU fault.
4. **Mesa backend and build.** Build Mesa for RenkuOS/arm64 with panfrost and
   llvmpipe. Implement the Haiku `pan_kmod` backend. Test with `eglinfo`,
   `es2_info`, and a surfaceless or pbuffer clear that matches llvmpipe.
5. **Hardware EGL presentation.** Extend the Haiku EGL platform to create the
   hardware screen and present through `BitmapHook`. Test a single triangle
   in a `BGLView`/EGL window and compare it with llvmpipe.
6. **Applications.** GLTeapot, Haiku3D, GLUT programs and the EGL test on the
   GPU; then a real GL/GLES application. Confirm the software fallback still
   works when the GPU driver is not loaded.
7. **2D, separately.** RGA2/VOP-assisted 2D and a GL compositor are separate
   decisions. Do not make either a prerequisite for the 3D driver.

## Test plan

Architecture-level tests, independent of the GPU hardware:

- The software desktop and llvmpipe still work with the GPU driver absent,
  unloaded or failed.
- Loading the GPU driver does not change display modes, the frame buffer,
  cursor, DPMS or retrace behaviour.
- The GPU driver creates no DRM device nodes and requires no libdrm.
- `BGLView`, GLUT and the OpenGL kit API are source-compatible; no application
  change is needed to use hardware rendering.
- The accelerant contract is unchanged: an accelerant without 3D hooks still
  brings up the desktop; a direct-screen application still gets its 2D hooks.

Hardware tests:

| Level | Test | Success |
|---|---|---|
| Identity and power | Register readback, clock and power enable/disable | Expected model and revision; no hangs; GPU idle current returns to baseline |
| MMU | Map, access, unmap, access again | Correct data; fault at the unmapped address; driver recovers |
| Job | No-op and clear chains | Completion interrupt, correct buffer contents, no error |
| Fault | Malformed chain and bad address | Fault captured, GPU reset, all fences failed, driver usable afterwards |
| Mesa | `eglinfo`, `es2_info`, pbuffer clear, triangle | panfrost renderer selected; pixels match llvmpipe within tolerance |
| Window | GLTeapot, Haiku3D, GLUT demo, EGL window | Visible, stable, resizes, exposes, exits cleanly |
| Multiple clients | Two or more GL applications, shared contexts | Independent contexts; share groups work; no cross-context corruption |
| Load | 30 minutes of sustained rendering | No GPU hang, no thermal surprise, no display corruption |
| Suspend/resume | GPU idle and active | Contexts survive or fail cleanly; display unaffected |

## Open questions

1. **Does upstream Mesa accept a non-DRM `pan_kmod` backend, or should the
   Haiku backend live in a small downstream patch?** This decides how much of
   the Mesa change can be upstreamed.
2. **How should the EGL platform select a hardware screen?** Options include
   an EGL platform attribute, an environment/debug override, or device
   discovery with llvmpipe fallback. The choice affects testability and the
   default when the GPU driver is missing.
3. **What is the first presentation contract?** A GPU buffer copied into the
   view's `BBitmap` is simple and works with the current `BitmapHook`. A
   zero-copy path needs a buffer-sharing agreement with the display driver.
4. **Who owns power and clock sequencing?** The GPU and VOP are separate
   blocks but may share a power domain or clock parent. A platform service or
   device-tree description is preferable to direct calls between drivers.
5. **What is the shared-buffer contract for video decode?** The video driver,
   GPU and VOP all need to map the same pages. Define the object once in the
   GPU driver's buffer interface so the video driver does not invent a second
   allocator.
6. **Is there any remaining consumer of the `BGLRenderer` ABI?** If not, the
   compatibility packages can be frozen and documented as legacy. If yes,
   their needs must not shape the new backend.
7. **What is the 2D decision?** RGA2 and VOP scaling are the right RK3399 2D
   engines, but `app_server` currently does not call the accelerant 2D hooks.
   A separate decision should cover whether to change `app_server`, use the
   direct-screen path, or leave 2D software-drawn.

## Sources consulted

RenkuOS/Haiku source (MIT, except where noted):

- `headers/os/add-ons/graphics/Accelerant.h` — hook groups, engine
  capabilities, 2D operations.
- `headers/os/device/graphic_driver.h` — `B_GET_ACCELERANT_SIGNATURE`.
- `src/add-ons/kernel/drivers/graphics/framebuffer/` and
  `src/add-ons/accelerants/framebuffer/` — minimal kernel driver and
  accelerant.
- `src/servers/app/drawing/HWInterface.cpp`,
  `src/servers/app/drawing/interface/local/AccelerantHWInterface.cpp`,
  `src/servers/app/drawing/interface/virtual/DWindowHWInterface.cpp` — the
  normal and direct-screen paths.
- `src/kits/game/WindowScreen.cpp` — direct-screen accelerant cloning and
  `CardHookAt()`.
- `docs/develop/kits/opengl/readme` and
  `docs/develop/kits/opengl/accelerant-interfaces` — the OpenGL kit's
  renderer-add-on design and the BeOS engine-synchronization notes.

RenkuOSPorts (recipes and patches):

- `sys-libs/libglvnd/libglvnd-1.7.0.recipe` and its patchset — HGL `BGLView`
  over EGL.
- `sys-libs/mesa/mesa-7.9.2.recipe`, `mesa-22.0.5.recipe`,
  `mesa-26.3.1.recipe` and their patchsets — the legacy renderer add-ons and
  the current EGL/glvnd build.

Mesa (MIT):

- `src/egl/drivers/haiku/egl_haiku.cpp` — Haiku EGL platform.
- `src/gallium/frontends/hgl/`, `src/gallium/winsys/sw/hgl/` — HGL front end
  and software winsys, including `BitmapHook`.
- `src/panfrost/lib/kmod/pan_kmod.h`, `pan_kmod.c`,
  `panfrost_kmod.h`, `panfrost_kmod.c` — backend table and operations.
- `src/gallium/drivers/panfrost/`, `src/panfrost/compiler/midgard/` — the
  Gallium driver and Midgard compiler.
- `src/gallium/winsys/panfrost/drm/` — the existing DRM backend, used as a
  reference for what a native backend must provide.

Hardware behaviour in this repository:

- `targets/pinebook-pro/3d-stack.md`, `graphics-driver.md`,
  `gpu-mali-t860.md`, `mali-midgard-isa.md`, `rga-rk3399.md`,
  `vop-rk3399.md`.

Licence boundary:

- Linux `drivers/gpu/drm/panfrost` is GPL-2.0. It is a reference for behaviour
  only, and its facts are marked `[GPL]` in the target documents.
- `include/uapi/drm/panfrost_drm.h` is MIT. The kernel driver in RenkuOS is
  nevertheless written from the hardware behaviour documents, not ported from
  the GPL implementation.
