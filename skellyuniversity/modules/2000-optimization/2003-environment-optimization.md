---
title: "2003 - Mocap Environment Optimization"
module_id: "2003"
level: 2000
track: optimization
---

# 2003 - Mocap Environment Optimization

```{note}
Better 3D data almost always starts in the physical room—not in post-processing code. Master lighting, manual exposure, camera geometry, subject contrast, and USB hygiene.
```

## Learning Objectives

- Tune room lighting and manual camera exposure to eliminate motion blur
- Design camera layouts for small rooms, full-body standing captures, and treadmills
- Eliminate common environmental traps (mirrors, dark-on-dark clothing, USB hubs, shallow camera angles)
- Measure your own **Time-to-Skeleton (TTS)** setup workflow

## Optical & Lighting Rules

1. **Brightest room, lowest usable exposure:** Auto-exposure is almost universally too bright and uses long shutter speeds that smear fast limbs into motion blur. Flood the capture area with bright, even light and switch cameras to **MJPG with manual low exposure**.
   - *SkellyCam heuristic (`-AfmVW1gZ9A @ 00:07:10`):* Find the exposure yielding an average pixel luminance of **`127`** (half of `255`), then drop **one stop darker** to freeze motion blur while preserving contrast.
   - *Platform quirk (`UQFn6wpkUSE @ 01:12:06`):* On macOS, AVFoundation often forces auto-exposure—compensate with extra room lighting!
2. **Apply the human single-frame wrist test:** Freeze a frame during rapid motion. If a human cannot pinpoint the wrist or ankle cleanly on that frame, the 2D pose model will struggle too.
3. **Cover mirrors & declutter backgrounds:** Pose detectors happily lock onto reflections or cluttered posters as false-positive "ghost skeletons."
4. **High-contrast, fitted attire:** Wear fitted clothing exposing major joints (e.g., tank top + shorts) with clear visual contrast against the carpet/floor and wall—never dark pants against a dark treadmill or black backdrop.

## Camera Placement & Resolution Nuances

- **Wide angular spacing (`3+` cameras):** Never pack cameras close together—narrow intersection angles magnify tiny 2D pixel noise into huge 3D errors. Use a semi-circle **amphitheater arc** in tight spaces.
- **Portrait orientation, eye-level height:** Rotate cameras to portrait for standing subjects so sensor pixels cover height instead of empty walls. Avoid steep ceiling-mounted top-down cameras that foreshorten the body away from eye-level training distributions.
- **Treadmill gait geometry (`O2f5M6oEzQc @ 00:57:04`):** Never mount all treadmill cameras purely front-on (causes heel trajectory hiccups during rear swing)—always include a clean **sagittal (side) camera** alongside oblique or rear views, and keep the subject's head above the treadmill console visible.
- **Resolution reality check (`0k-jvAz8NDI @ 01:18:34`):** Fast detectors like MediaPipe downscale full input frames to `256×256` internally—upgrading from `720p` to `4K` mostly helps only when subjects occupy a small fraction of a huge capture volume and are cropped.
- **USB & timestamp hygiene:** Plug each camera into its own host USB port (offload peripherals to hubs), label cameras with **non-ordinal colored tape**, and inspect post-capture timestamp plots to verify overlapping linear curves spaced tightly around the target period (e.g., `~33 ms` at 30 fps).

## Prerequisites

- Completed [2002 - Calibration Theory and Practice](./2002-calibration-theory.md)

## Deliverable

1. **Quiz** — Demonstrate mastery of optical, exposure, USB, and camera-geometry heuristics.
2. **Bot chat** — Walk through how you would diagnose motion blur, heel hiccups on a treadmill, and USB frame drops.
3. **Optimized multi-camera recording** meeting stringent quality checks below.

## Quality Standards

- Bright, crisp single frames passing the human wrist/ankle visibility test
- Linear, tightly overlapping camera timestamp curves (no USB hub starvation)
- `reprojection_error_px <= 1.0 px` with clean subject contrast and zero mirror reflections
- Minimal tracking dropouts across the full movement

## Primary Sources & Recommended Watching

- [FreeMoCap Q&A with Kiley — Bright Lighting, Low Exposure & Clothing](https://www.youtube.com/watch?v=_OaMxPCoDO8&t=3534s) (`00:58:54`, `01:03:45`, `01:05:34`)
- [In-Home Treadmill Capture & Review — Luminance-127 Heuristic & Sagittal Camera](https://www.youtube.com/watch?v=-AfmVW1gZ9A&t=430s) (`00:07:10`; [Review `00:57:04`](https://www.youtube.com/watch?v=O2f5M6oEzQc&t=3424s))
- [Steen Harsted Setup — Wide Angles, Eye-Level Framing & Head Anchoring](https://www.youtube.com/watch?v=8G7x-bu2v9c&t=1344s) (`00:22:24`, `00:25:33`, `01:05:44`)
- [FreeMoCap Rough Cut Walkthrough — Timestamp Linearity Diagnostic Plots](https://www.youtube.com/watch?v=GxKmyKdnTy0&t=1945s) (`00:32:25`)
- [Working on Time-to-Skeleton (TTS)](https://www.youtube.com/watch?v=ZKzBVvO3sUc&t=531s) (`00:08:51`)

## Next Steps

Continue to [2004 - Data Output Details](./2004-data-output-details.md).
