# 3D stack for RenkuOS on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399), Mali-T860MP4, 1920x1080 eDP panel
Sources consulted:
- RenkuOS/Haiku source: `docs/develop/kits/opengl/readme` (the OpenGL kit
  and renderer add-on design), `src/tests/add-ons/opengl/fake_renderer`
  (`BGLRenderer` interface), `src/tests/kits/opengl/egl/EGLTest.cpp` (Mesa's
  Haiku EGL platform with a `BWindow` surface), `src/apps/glteapot`,
  `src/apps/haiku3d`, `src/libs/glut`, and the `framebuffer` accelerant
  interface used by `app_server`.
- `gpu-mali-t860.md`, `graphics-driver.md`, `vop-rk3399.md` in this repository.
- Mesa source (MIT), especially `src/gallium/drivers/panfrost` and the
  `panfrost` winsys. The portable renderer and the Midgard compiler.
- Linux `drivers/gpu/drm/panfrost` and `include/uapi/drm/panfrost_drm.h`
  (GPL-2.0). Reference for the job/MMU interface only; facts marked **[GPL]**.
- Observation: Debian 13, kernel 6.12.115, 2026-11-26: panfrost binds the
  T860, initialises the GPU and exposes a DRM render node; no firmware is
  loaded. The same board's display runs on VOPL at 1920x1080.

Related: `gpu-mali-t860.md`, `graphics-driver.md`, `vop-rk3399.md`.

Purpose: give applications that need 3D acceleration a hardware path on
RenkuOS. The concrete targets are 3D applications and demos, games, WebGL in a
browser, and the GPU-side conversion/composition step of video playback.
Hardware video decode is a separate block and is called out below so it is not
mistaken for part of this driver.

## What RenkuOS has today

RenkuOS inherits Haiku's graphics split:

- **`app_server`** is a 2D compositor. It talks to a graphics driver through
  an accelerant that offers fills, blits, cursor and mode setting. It has no
  3D path and no notion of a GPU command stream.
- **The OpenGL kit** is what applications use (`BGLView`, `BGLRenderer`,
  `libGL`). In Haiku's historic design, `libGL` loads a renderer **add-on**
  that does the real work; the add-on is a self-contained Mesa or Gallium
  renderer. The in-tree readme names `swrast` (classic Mesa software
  rasteriser) and `swpipe` (Gallium software pipe) as the existing add-ons,
  packaged separately as `mesa_swrast` and `mesa_swpipe`.
- **Mesa's Haiku platform** is a second, newer path: Mesa builds `libEGL`
  with a Haiku window-system platform, and `eglCreateWindowSurface` accepts a
  `BWindow *` as the native window type. The in-tree `EGLTest` builds against
  Mesa's Haiku `swrast` Gallium driver and clears a window through EGL.
- **GLUT** is in the tree and uses `BGLView`. `GLTeapot` and `Haiku3D` are
  the stock 3D demos.
- The **`framebuffer` accelerant** publishes the boot framebuffer and cannot
  change modes. There is no DRM, no KMS and no libdrm in the OS.

So today, 3D is software: Mesa rasterises on the CPU and the result reaches
the screen through `BGLView` and `app_server`. The hardware exists and works
under Linux, but RenkuOS has no kernel GPU driver and no hardware renderer
add-on.

The Debian reference proves the hardware path:

    panfrost ff9a0000.gpu: mali-t860 id 0x860 major 0x2 minor 0x0
    panfrost ff9a0000.gpu: shader_present=0xf l2_present=0x1
    [drm] Initialized panfrost 1.2.0 for ff9a0000.gpu on minor 1

No firmware blob is loaded. The Midgard job manager is driven directly by the
kernel, and Mesa's panfrost Gallium driver supplies the job chains and shaders.

Observed 2026-11-27 with the Debian XFCE session and Mesa 25.0.7:

- `glxinfo -B` reports `Mali-T860 (Panfrost)`, direct rendering, OpenGL 3.1
  core/compatibility and GLES 3.1.
- `glxgears` runs on the GPU at about 1 600-1 950 frames/s in a 64x64 window,
  167 frames/s at 1920x1080, and 135-137 frames/s per window with four tiled
  960x540 windows. Those are toy workloads, not fill-rate benchmarks, but they
  prove the windowed GL path is hardware-accelerated and that multiple GPU
  clients are scheduled.
- During the run the GPU devfreq rose to 800 MHz and the GPU thermal zone read
  42 °C, while the CPU zone read 46 °C.

## What this stack is for

The target is applications that need 3D acceleration, not a faster desktop:

| Target | What it needs from this stack |
|---|---|
| 3D applications and demos | GL/GLES contexts and a window surface: `BGLView`, GLUT, GLTeapot, Haiku3D |
| Games | GL or GLES through SDL2/GLFW/GLUT, a window surface, vsync, and GLES 3.0-class fill rate and shader features |
| WebGL | GLES 2.0 (WebGL 1) and GLES 3.0 (WebGL 2) through the browser's EGL/GLES path, with offscreen and window surfaces and efficient buffer sharing with the browser's compositor |
| Video playback | only the GPU-side colour conversion, scaling and composition; hardware decode is a separate block and a separate driver |

The T860 is a GLES 3.0-class part, but the Debian Mesa 25.0.7 panfrost stack
exposes OpenGL 3.1 core/compatibility and GLES 3.1 on this board (`glxinfo -B`
reports `Mali-T860 (Panfrost)`, direct rendering, Mesa 25.0.7). Games and
applications that require desktop OpenGL 4.x features are still out of reach;
the realistic target is older or indie 3D titles, source ports and emulators,
not current AAA engines.

Two boundaries matter for planning:

- **WebGL is a browser project plus this stack.** WebGL 1 is GLES 2 and WebGL
  2 is GLES 3, so the GPU side is covered by the same driver and Mesa. What
  WebGL additionally needs is a browser that uses EGL/GLES, renders its
  compositor through the GPU, and can share textures or buffers between the
  page and the compositor without a full readback. The browser port is not
  part of this document; the acceptance test is a WebGL conformance run on
  whatever browser RenkuOS ships.
- **Video decode is not the GPU.** The RK3399 has separate video blocks, not
  part of the Mali GPU: a VPU at `0xff650000` with encoder/decoder interrupts
  114/113 and its own IOMMU at `0xff650800`, and a VDEC at `0xff660000` with
  interrupt 116 and its own IOMMU at `0xff660480` **[GPL]**. Hardware video
  playback needs a driver for those blocks plus a decode API and the media
  framework integration around it. The Mali GPU can convert, scale and
  compose the decoded frames, and the VOP can also scale them, but neither
  decodes. Treat video acceleration as a sibling project that reuses this
  stack's buffer sharing, not as a deliverable of the 3D driver. See
  `video-decode.md` for the two decoder blocks and that project's plan.

If video acceleration is pursued, the piece this stack must provide is the
shared-buffer contract: a kernel buffer object that the decode driver, the GPU
and the VOP can all map, with format, stride and colour-space metadata. A
decoded NV12/P010 frame is then either sampled by the GPU as two planes for
conversion and composition, or scanned out directly by the VOP if its format
and scaling are sufficient. Defining that object once, in the GPU driver's
buffer interface, avoids a second allocator when the video driver arrives.

The desktop compositor is also explicitly out of scope for the first version;
see the next section for why.

## Why `app_server` does not benefit

It is worth stating plainly, because "add a GPU driver" often carries an
expectation of a faster desktop:

- The accelerant interface is 2D. Its hooks are rectangle fill, screen-to-screen
  blit, invert, span fill and cursor. A Mali job chain does not map onto those
  hooks; the GPU has no 2D engine, and using it for fills means setting up a
  render pass per operation.
- `app_server` draws window contents into the framebuffer. To use the GPU for
  the desktop, the desktop would have to become a GL application: every window
  becomes a texture, the compositor renders quads, and the window manager's
  damage tracking changes. That is a separate project on the scale of the
  display driver, and it is not needed for 3D applications.
- A `BGLView` application renders off-screen or directly into its own view;
  only that view benefits. The rest of the desktop stays CPU-drawn.

The realistic first result is: GLTeapot, Haiku3D, GLUT programs and EGL/GLES
applications run on the GPU inside their windows; the desktop itself is no
faster. A GL compositor can be a later project, after the driver and Mesa
path are stable.

## The two halves

A hardware 3D stack needs a kernel driver and a userspace renderer. Only the
second is portable as-is.

### Kernel driver

The kernel driver owns the hardware described in `gpu-mali-t860.md`:

- power, clock and regulator;
- reset, feature detection and revision quirks;
- the GPU MMU: per-context LPAE page tables, buffer mapping, fault handling;
- the three job slots: queueing, start/stop, completion and error interrupts;
- buffer objects: allocation, pinning, CPU mapping, cache maintenance;
- fences for completion, and a reset/recovery path.

It is a native Haiku driver. It does not need DRM, KMS or libdrm; none of
those exist in RenkuOS, and the T860 needs none of them.

### Userspace renderer

Mesa's `panfrost` Gallium driver and its Midgard compiler are MIT-licensed and
are the portable half. They turn GL/GLES state into Midgard job chains and
shader binaries. What they need from the OS is small and well isolated:

- a **winsys**: open the device, query GPU parameters, allocate and map
  buffers, submit a job chain with input/output fences, wait, and reset;
- a **buffer object** implementation that can be shared between contexts in a
  share group;
- an **EGL/GL front end** to present into a `BWindow` or a `BGLView`.

The shader ISA and the tile-list/polygon-list body encoding live inside that
Mesa half: the Midgard v5 compiler is under `src/panfrost/compiler`, and the
tiler sizing/tile-list code under `src/panfrost/lib/pan_tiler.c`. The kernel
driver never decodes either; porting Mesa brings both. `gpu-mali-t860.md`
documents the job descriptor header, job types and heap sizing, and
`mali-midgard-isa.md` records the VLIW bundle model, register conventions and
polygon-list layout. The complete opcode/control-word bitfields and the
opaque per-tile body remain Mesa/hardware-private, a userspace port task
rather than a kernel interface fact.

Mesa's Linux panfrost winsys implements exactly that on top of the DRM
panfrost UAPI. There are two ways to reuse it:

| Option | What it means | Cost |
|---|---|---|
| A. Native winsys | Write a Haiku winsys that implements Mesa's `panfrost_winsys` hooks over a native device API; keep the Gallium driver and compiler untouched | One winsys and BO layer; no DRM emulation; the kernel API is ours to design |
| B. DRM UAPI shim | Implement the panfrost DRM ioctls in the Haiku driver and a minimal libdrm shim, then use Mesa's existing winsys | Reuses more Mesa code, but adds a fake DRM layer and a GEM/syncobj model the OS does not otherwise need |

Recommendation: **A**. The panfrost winsys interface is small, the OS has no
DRM to be compatible with, and a native API can expose exactly the four
operations Mesa needs. Option B is the fallback if the native winsys turns out
to need changes inside the Gallium driver; keeping it as a documented
alternative avoids a redesign later. Either way, the Gallium driver and the
Midgard compiler are used unchanged.

Licensing is compatible: Mesa is MIT. The kernel driver is written from the
hardware document, not from panfrost's GPL source. If the DRM UAPI header is
reused, it is GPL-2.0 with the Linux syscall note; a native interface avoids
the question entirely.

## Kernel interface

The smallest interface that satisfies Mesa and stays safe:

| Operation | Inputs | Result |
|---|---|---|
| open / close | device | per-process GPU context or file handle |
| query | parameter id | GPU model, revision, feature bits, AS count, VA/PA bits, thread limits, clock |
| buffer create | size, flags (cacheable, scanout) | handle, GPU virtual address, mmap offset |
| buffer destroy | handle | - |
| buffer map / unmap | handle | user pointer or offset; cache maintenance |
| submit | address space, job slot, chain GPU address, buffer handle list, input fence, output fence | fence |
| wait | fence, timeout | completion or timeout |
| reset | - | GPU and all contexts reset |
| timestamp | - | GPU cycle count / monotonic timestamp **[GPL]** |

Design points:

- **One address space per GL context.** Mesa contexts are independent; a
  share group maps the same buffer objects into several address spaces.
  Address spaces are the scarce resource (8 on this GPU, 3 job slots).
- **GPU virtual addresses, not physical.** The kernel owns the LPAE tables
  and the IOVA allocator. Userspace never writes a page table or a translation
  base register.
- **The job chain is opaque but bounded.** The kernel validates that the chain
  address lies inside a buffer mapped into the submitting context, and that
  every buffer handle in the submit belongs to that context. It does not
  parse descriptors. The GPU can only reach memory mapped in the current
  address space, so a malformed chain causes a GPU or MMU fault, not arbitrary
  DMA.
- **A chain can loop.** A self-referential descriptor sequence keeps the slot
  busy forever. The kernel needs a watchdog: hard-stop the slot after a
  timeout, reset the GPU, and fail the fence. Do not rely on userspace to be
  well behaved.
- **Cache maintenance is the kernel's job at the boundaries.** The board is
  not DMA-coherent. Clean the CPU cache for buffers the CPU wrote before
  submit; invalidate or flush for buffers the GPU wrote before the CPU reads
  them. Buffers mapped write-combining or non-cacheable avoid some of this at
  a performance cost.
- **Fences.** One timeline per context plus a global one is enough. The
  completion interrupt runs the signal; a wait queue or Haiku semaphore
  carries it to userspace.
- **Reset is global.** A GPU fault stops every context. The driver must fail
  all in-flight fences, reset, and let userspace recreate contexts. There is
  no per-context reset on this hardware.
- **The display driver is a separate owner.** Buffer sharing with the VOP
  means mapping the same pages into the GPU MMU and the VOP MMU, or using
  physically contiguous scanout buffers. The two drivers must agree on who
  owns the pages and when they are freed; that is a small kernel-side
  allocator contract, not a Mesa concern.

## Presentation paths

There are two ways a rendered frame reaches the screen, and they can coexist.

### EGL window surface (recommended first)

Mesa's Haiku EGL platform already accepts a `BWindow *` as
`EGLNativeWindowType` (the in-tree `EGLTest` does exactly this). With a
hardware Gallium driver behind it, the platform allocates a colour buffer,
lets the GPU render into it, and presents it to the window. The presentation
step is the open question: `app_server` expects pixels in a bitmap or the
framebuffer, so the platform either copies the rendered buffer into a
`BBitmap` and draws it, or uses a direct buffer if the accelerant provides
one. For 1920x1080 RGBA the copy is about 8 MiB per frame; at 60 Hz that is
about 500 MB/s, which the memory system can carry but which is not free.

This path reuses Mesa's Haiku platform and the existing `EGLTest` shape, and
does not require changing the OpenGL kit. It is the lowest-risk way to get a
hardware-rendered triangle into a window.

On the Debian reference, a panfrost buffer object exported as a dma-buf was
imported by the VOP and page-flipped successfully, so the kernel-side
zero-copy presentation path works. The Mesa/GBM `kmscube` route also works:
with stdin held open it showed a stable spinning cube for about 45 seconds,
and a dumb-buffer colour-bar pattern held for 40 seconds. The remaining work
for RenkuOS is the `BWindow`/BGLView presentation step, not the VOP, dma-buf
or GL rendering path.

### `BGLView` renderer add-on

The OpenGL kit loads a `BGLRenderer` add-on. A hardware renderer add-on would:

- create an EGL or Gallium context for the view;
- render in `Draw()` or on demand;
- present via `SwapBuffers()`, either into the view's direct buffer
  (`DirectConnected()` gives the frame buffer pointer, stride, colour space
  and clip list) or through a bitmap and `app_server`;
- handle `EnableDirectMode()` and resize.

The `fake_renderer` test shows the interface; the existing `swrast` add-on
shows the packaging. A panfrost add-on could reuse the Mesa Haiku platform
internally, or call the Gallium driver directly. This path keeps GLTeapot and
GLUT working unchanged, because they already use `BGLView`.

Recommendation: build the EGL window path first, then wrap it in a
`BGLRenderer` add-on so `BGLView` applications get hardware rendering without
changing their code. Do not change the `BGLView` API.

### What about direct rendering into the framebuffer?

`BGLView`'s direct mode in BeOS handed the renderer the accelerant's direct
buffer. RenkuOS's `framebuffer` accelerant has no direct-buffer engine, so
direct mode currently has nothing to connect to. A future VOP accelerant
could provide one; until then, present through a bitmap/copy. The copy cost is
the price of not having a compositor.

## Milestones

Each milestone is testable on its own and leaves the previous one working.

1. **Register-level GPU driver.** Clock, power, reset, identity, unit power,
   one address space, one trivial job, fault handling. Test: a kernel
   self-test that clears a buffer through the GPU and reads the expected
   pattern back.
2. **Buffer and submit interface.** Device node, buffer create/map, submit,
   fences, reset. Test: a command-line program submits a clear job and reads
   the buffer; a second program triggers an MMU fault and observes recovery.
3. **Mesa build.** Build Mesa for RenkuOS/arm64 with the panfrost Gallium
   driver and the native winsys; keep llvmpipe/swrast as the fallback. Test:
   `eglinfo` and `es2_info` report panfrost, the GPU is opened, and a
   surfaceless/pbuffer clear renders.
4. **First hardware triangle.** EGL surfaceless or pbuffer, a known triangle,
   readback compared with llvmpipe. Test: pixel-exact or within the documented
   tolerance; no MMU faults; fences complete.
5. **Window presentation.** EGL window surface on a `BWindow`, then a
   `BGLRenderer` add-on for `BGLView`. Test: GLTeapot and Haiku3D render on
   the GPU; resizing, expose and quit behave.
6. **Applications.** Run the GLES test programs and a GLUT demo, then one real
   game through SDL2/GL or GLES, and, if a browser with an EGL/GLES path is
   available, a WebGL 1 and WebGL 2 page. Test: the game is playable at the
   panel's 60 Hz, WebGL contexts are created and a known scene renders, and
   the software fallback still works when the driver is not loaded.
7. **Performance and power.** Measure GLTeapot FPS and a game's frame time
   against llvmpipe, GPU utilisation, clock and temperature; confirm the
   desktop and display path are unaffected. The panel is fixed at 1920x1080
   60 Hz, so the useful target is a stable frame time under 16.7 ms at that
   resolution, not a synthetic benchmark score.

WebGL and games are acceptance targets, not new driver work: once Mesa and the
window path work, they exercise the same interface. A browser port and a video
decode driver are separate projects; the video blocks named above are not the
Mali GPU and do not share its driver.

Do not start with the compositor. The driver and Mesa milestones are already a
complete 3D stack; the compositor reuses it but changes `app_server`, and it
should be judged on its own.

## Test plan

| Level | Test | Success |
|---|---|---|
| Registers | identity/reset/power readbacks | model `0x860`, revision known, units ready, no faults |
| MMU | map, render, unmap, access | expected data; fault at the unmapped address after unmap |
| Job | no-op chain and clear chain | done interrupt, no error, buffer contents correct |
| Fault | malformed chain and bad address | fault captured, GPU reset, driver still usable |
| Interface | buffer create/map/submit/wait/reset loops | no leaks, no stale fences, survives 10 000 submits |
| Mesa | `eglinfo`, `es2_info`, clear, triangle | panfrost renderer, correct pixels against llvmpipe |
| Window | GLTeapot, Haiku3D, a GLUT demo, EGL window test | visible, stable, resizes, exits cleanly |
| Game | one SDL2/GL or GLES game, or a source port | playable at 1920x1080, stable frame time under 16.7 ms, no corruption |
| WebGL | a WebGL 1 and WebGL 2 conformance page and a known scene | contexts created, correct rendering, no full-frame readback per frame |
| Regression | remove the GPU driver | Mesa software renderer still brings up 3D and the desktop |
| Load | sustained rendering for 30 minutes | no GPU hang, no thermal throttle surprise, no display corruption |

The regression row matters: the software path must remain the fallback, and
the display driver must not depend on the GPU driver being present.

## Quirks and unknowns

- **quirk (observed):** Mesa's Haiku EGL platform accepts a `BWindow *` as
  the native window, so EGL window surfaces are viable without a new window
  system protocol.
- **quirk (observed):** the current in-tree GL path is software-only
  (`swrast`/`swpipe`), and the EGL test is built against Mesa's Haiku
  `swrast`. There is no existing hardware renderer add-on to copy.
- **quirk (inferred):** `BGLView` direct mode has no direct buffer to connect
  to on the `framebuffer` accelerant, so the first hardware path must present
  through a bitmap or EGL surface.
- **quirk (hardware):** the GPU is non-coherent with the CPU, so every shared
  buffer needs explicit cache maintenance; this is a correctness requirement,
  not an optimisation.
- **unknown:** whether the current arm64 OpenGL kit loads external renderer
  add-ons or links Mesa directly, and what ABI version it expects. The
  in-tree readme describes the historic x86/gcc2 design. Confirm on the
  target build before choosing the add-on route.
- **unknown:** the Mesa version and configuration that RenkuOSPorts will
  ship, and whether its Gallium build includes panfrost for arm64. The
  Midgard compiler is mature but the packaging may disable it.
- **unknown:** the exact cost of the window-present copy at 1920x1080, and
  whether a direct-buffer path through the VOP accelerant is worth adding.
- **unknown:** how buffer sharing with the VOP should work: map the same
  pages into both MMUs, or allocate physically contiguous scanout buffers.
  Either is possible; the allocator contract is the design work.
- **unknown:** the watchdog policy for looping job chains. A hard timeout is
  simple but can kill a legitimately long compute job; a progress check is
  better but the job manager exposes limited progress information.

## Open questions

1. Native winsys or DRM UAPI shim? (Recommendation: native.)
2. Which front end first: EGL window surfaces or a `BGLRenderer` add-on?
   (Recommendation: EGL first, add-on second.)
3. Does the target Mesa build enable panfrost for arm64, and which Mesa
   version does RenkuOSPorts pin? Debian's Mesa 25.0.7 arm64 build does include
   panfrost and runs panfrost on this GPU with GL 3.1 / GLES 3.1, so the
   upstream build system supports it; the RenkuOSPorts pin is still open.
4. Should the 3D stack be part of the base image or an optional package?
5. Is a GL compositor in scope at all, and if so, after which milestone?
6. Who owns scanout buffers shared between the GPU and VOP drivers?
7. What is the acceptable failure mode when the GPU hangs: reset the whole
   GPU (all contexts) and let applications recover, or kill the offending
   client first? The hardware only offers the former.
8. Which browser is the WebGL target, and does its port use EGL/GLES or its
   own software compositor? That decides whether WebGL exercises this stack
   or only the CPU.
9. Which game or source port is the acceptance title, and what GL/GLES
   features does it need? A title that needs desktop GL 4.x is not a valid
   test on this hardware.
10. Is hardware video decode funded as a separate project, and does its output
    need to reach the GPU for conversion, or can the VOP scan it out directly?
    For a 1080p panel, the VOP's own scaler and colour conversion may make the
    GPU copy unnecessary. The VPU and VDEC are in separate power domains, so
    they do not constrain the GPU's power management.
