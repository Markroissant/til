# Remotion WebCodecs rendering on AMD GPUs

Tested on 2026-12-09 (Windows 11, Ryzen 5 5600G, Radeon RX 6700 XT, 6-thread affinity cap).

## Problem

Standard headless Remotion rendering draws frames via Chrome screenshots and encodes at the end, keeping CPU load high. Under a 6-thread cap, Remotion 4.0.537 took 47s for a 90-frame (3s) composition (CPU 40% baseline to 75% avg, 98% peak) and 66s for a 150-frame (5s) composition (CPU 27% to 65% avg, 96% peak).

## Findings

Bundling the same compositions with `@remotion/web-renderer` (`renderMediaOnWeb` 4.0.537) in headless Chrome 158 using WebCodecs `hardwareAcceleration: "prefer-hardware"` offloaded encoding to the AMD AMF hardware encoder (`Video Codec` GPU engine):

- 90 frames (3s): 3.2s (~15x faster), CPU 25% to 45% (60% peak), Video Codec 21% peak, SSIM 0.964.
- 150 frames (5s): 4.1s (~16x faster), CPU 26% to 35% (42% peak), Video Codec 32% peak, SSIM 0.970.
- 1,530 frames (51s): 37.5s, CPU 15% to 38% (55% peak), Video Codec 43% peak, SSIM 0.89 to 0.99 across sampled frames.

## Limitations

- `<OffthreadVideo>` must be replaced with `<Video>` from `@remotion/media`, `getInputProps()` is unavailable (`inputProps` must be passed directly), and `objectFit` must be a component prop rather than a `style` property.
- `backdrop-filter` and `corner-shape` are unsupported, `repeating-linear-gradient` backgrounds shifted toward blue until replaced with a tiled data-URI PNG, and dim overlays over `<Video>` rendered brighter (`YAVG` 61.87 vs 44.15 baseline).
