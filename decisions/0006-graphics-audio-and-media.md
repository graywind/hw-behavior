# 0006 — Graphics, audio and media baseline

Status: accepted
Date: 2026-11-28
Scope: display ownership beyond the 3D decision, the framebuffer/accelerant
baseline, audio and media frameworks on RenkuOS
Related: [`0001`](0001-accelerant-model-and-hardware-3d.md),
[`0002`](0002-project-implementation-baseline.md),
[`graphics-driver.md`](../targets/pinebook-pro/graphics-driver.md),
[`vop-rk3399.md`](../targets/pinebook-pro/vop-rk3399.md),
[`edp-rk3399.md`](../targets/pinebook-pro/edp-rk3399.md),
[`rga-rk3399.md`](../targets/pinebook-pro/rga-rk3399.md),
[`audio-es8316.md`](../targets/pinebook-pro/audio-es8316.md),
[`video-decode.md`](../targets/pinebook-pro/video-decode.md)

## Context

RenkuOS inherits Haiku's userland graphics and media architecture. `app_server`
owns windows and drawing; a kernel graphics driver plus a userland accelerant
owns modes and the frame buffer; the OpenGL kit and Mesa provide 3D. The media
kit and `multi_audio` provide audio and media services.

The Pinebook currently runs on the firmware framebuffer. The Mali 3D decision is
recorded separately in ADR 0001. This record covers the rest: what display,
audio and media support exists, and which layer new work should use.

## Decision

### 1. Display stays on the accelerant model; the framebuffer is the baseline

- The `framebuffer` driver and `framebuffer.accelerant` map the firmware
  framebuffer, expose its one mode and report EDID when present. They cannot
  change modes. This is the working baseline on the Pinebook.
- `app_server` draws with its software rasteriser and copies to the frame
  buffer. Page flipping, cursor, DPMS, brightness, retrace and overlays are
  accelerant hooks when the accelerant supports them; the normal 2D blit/fill
  hooks are not called by `app_server`.
- A VOP/eDP driver and a VOP accelerant are the next display step: mode setting,
  plane setup, the panel's fixed timing, backlight and the handover from the
  firmware framebuffer. They must keep the framebuffer and debug console as the
  fallback until the VOP path has survived hardware testing.
- There is no DRM, KMS or libdrm in the OS, and none is to be added for display.
- RGA2 and VOP scaling are the RK3399 2D engines. They are a separate project:
  the normal `app_server` path does not call the accelerant 2D hooks, so using
  them requires an `app_server`/accelerant change. Do not make them a
  prerequisite for 3D or for the VOP display driver.
- A GL compositor is a separate project. It is not required for the VOP
  driver, the framebuffer fallback or hardware 3D applications.

### 2. 3D follows ADR 0001

- The app-facing API is the current libglvnd `BGLView` over Mesa's Haiku EGL
  platform.
- Hardware 3D is a separate native Mali driver plus Mesa panfrost and a Haiku
  `pan_kmod` backend, not an accelerant extension.
- Software Mesa (llvmpipe/lavapipe) remains the fallback and the regression
  baseline.

### 3. Audio uses `multi_audio` and the media kit

- The inherited `multi_audio` driver model and media kit are the audio
  architecture. New codec drivers implement the existing multi-audio interface;
  they do not introduce a second audio framework.
- Inherited HDA and USB audio drivers remain. The dock's USB audio device loads
  through the USB audio driver, which is a useful test of the USB stack.
- The Pinebook's ES8316/I2S path has no driver. It is a future `multi_audio`
  driver plus the I2S controller and the board's speaker/headphone routing.
- The USB audio path is not a substitute for the internal codec; both should
  coexist.

### 4. Media decode uses the existing media kit and a decoder plugin

- The media kit and its decoder/encoder plugin model are the integration point
  for hardware decode.
- The RK3399 VPU and VDEC have behaviour documents and no driver. Hardware
  decode is a separate project, not part of the 3D driver.
- A future decoder driver should expose decoded frames through the same
  buffer-sharing contract the GPU and VOP will use; do not invent a second
  allocator.
- Until then, software decode through the existing media path is the baseline.

## Implemented evidence

| Piece | State | Where / evidence |
|---|---|---|
| Framebuffer driver and accelerant | implemented | `Source/src/add-ons/kernel/drivers/graphics/framebuffer/`, `src/add-ons/accelerants/framebuffer/`; Pinebook desktop on the firmware framebuffer |
| EDID and 30-bit RGB support | implemented | framebuffer commits `37e1b12911`, `c216360337`; EDID reported when the firmware provides it |
| Debug console | implemented, temporary | framebuffer console and on-screen debug output; used for bring-up |
| Accelerant model | implemented | `Accelerant.h`, `AccelerantHWInterface`, `HWInterface`; see ADR 0001 |
| libglvnd / Mesa software 3D | implemented | RenkuOSPorts `libglvnd` and Mesa 26.3.1; llvmpipe/lavapipe |
| Hardware 3D | not implemented | ADR 0001 |
| VOP/eDP, backlight | not implemented | `vop-rk3399.md`, `edp-rk3399.md`; framebuffer fallback in use |
| RGA2 2D | not implemented | `rga-rk3399.md`; no driver and no `app_server` call path |
| `multi_audio`, media kit | inherited | `Source/src/add-ons/media/media-add-ons/multi_audio`, `src/add-ons/kernel/drivers/audio/`, media kit; inherited drivers |
| ES8316 / I2S | not implemented | `audio-es8316.md`; no driver |
| USB audio | implemented, inherited | dock USB audio device loads through the USB audio driver; useful USB regression test |
| VPU/VDEC decode | not implemented | `video-decode.md`; no driver |

## Alternatives considered

| Alternative | Why it was not chosen |
|---|---|
| Import DRM/KMS for display | RenkuOS has no linuxkpi or KMS device model; the display server owns the frame buffer. It would replace the accelerant model, not extend it. |
| Make `app_server` a GL compositor now | A separate project that changes window management and damage tracking. It is not needed for a working desktop, the VOP driver or 3D applications. |
| Add RGA2 2D before the VOP driver | The normal `app_server` path does not call the 2D hooks, and at 1080p the software copy is not the main bottleneck. The VOP and storage are higher value. |
| New audio framework for the ES8316 | The inherited `multi_audio` model already covers codecs and routing. A new framework would duplicate it and break existing audio drivers. |
| Hardware decode inside the 3D driver | The VPU/VDEC are separate blocks with their own power domains, interrupts and IOMMUs. They need a decoder driver and media-kit integration, not a GPU job. |
| A second allocator for decoded frames | The GPU, VOP and decoder should share one buffer-object contract. A second allocator makes zero-copy composition impossible. |

## Consequences and risks

- The desktop is software-drawn and runs on the firmware framebuffer until the
  VOP driver exists. A broken VOP mode set can leave a black panel, so the
  framebuffer/debug console fallback stays.
- No internal audio until the ES8316 driver exists; dock USB audio is the
  current working path.
- No hardware video decode; software decode remains the baseline.
- RGA2 and a GL compositor are separate projects with their own decisions.
- The 3D path has no display dependency: it can be developed with off-screen
  rendering and bitmap presentation, as ADR 0001 describes.

## Test plan

- Framebuffer: boot to the desktop on the Pinebook; confirm the firmware mode
  and EDID reporting; remove the VOP driver and confirm the fallback.
- VOP/eDP: stable mode set at 1920x1080, no blank frame on handover, backlight
  and DPMS, retrace semaphore at 60 Hz, fallback to framebuffer on failure.
- 2D: no `app_server` regression; if RGA2 is added, compare accelerated and
  software fills and verify clipping and colour formats.
- Audio: internal speaker/headphone via ES8316 when implemented; dock USB audio
  as the current working test; suspend/resume and jack detect where supported.
- Media: software decode baseline; when a decoder driver exists, compare
  decoded output with software and verify buffer sharing with the GPU/VOP.
- 3D: ADR 0001's test plan; llvmpipe remains the fallback when the GPU driver is
  absent.

## Open questions

1. Which display driver owns the panel backlight and the eDP link: the VOP
   driver, a separate eDP driver, or a shared display driver?
2. Does the VOP accelerant expose a direct buffer, or present through the
   existing framebuffer/bitmap path first?
3. Is RGA2 worth a driver after the VOP and storage work, or does VOP scaling
   cover the practical 2D cases?
4. Which audio routing model does the ES8316 need: `multi_audio` controls,
   a UCM-like configuration, or a board-specific mixer?
5. Which media-kit decoder interface should the VPU/VDEC driver implement, and
   what is the buffer-sharing contract with the GPU and VOP?
6. Is a GL compositor in scope after 3D, and what does it do to the accelerant
   and `app_server` ownership model?
