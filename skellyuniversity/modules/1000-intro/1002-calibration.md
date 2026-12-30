---
title: "1002 - Calibration"
module_id: "1002"
level: 1000
track: intro
---

# 1002 - Calibration

```{note}
Calibration solves where your cameras are positioned, how their lenses distort light, and what "one millimeter" physically means inside your capture space.
```

## Learning Objectives

- Explain why multi-camera 3D triangulation is impossible without calibration
- Prepare a rigid, matte **ChArUco** board and measure its true square size in millimeters
- Record a clean calibration capture with pairwise camera overlap and minimal glare
- Evaluate basic calibration quality using **`reprojection_error_px`**

## What Is Calibration (and Why Does It Matter)?

Each camera only sees a flat 2D image. To reconstruct a true 3D point where rays from multiple cameras intersect, FreeMoCap must know two sets of numbers for every camera:

- **Intrinsics:** The camera's internal optics (focal length, optical center, and lens distortion).
- **Extrinsics:** Each camera's 6-DoF position and orientation in 3D space relative to the other cameras.

FreeMoCap solves both using a **ChArUco board**—a checkerboard with unique ArUco fiducial codes inside the white squares so partial views still identify every corner unambiguously. Because you measure and enter the physical side length of one black square in **millimeters** (for example, `58 mm` on the FreeMoCap reference board), calibration grounds your entire 3D coordinate system in real **SI units**.

## Practical Board & Recording Rules

1. **Mount matte paper onto a rigid flat backing:** Never wave a floppy sheet of paper or tape it loosely to bent cardboard—even slight bending corrupts corner geometry. Avoid glossy lamination, which creates specular glare that blinds ArUco detection.
2. **Measure the printed square with a real ruler:** Printer *"Fit to Page"* scaling silently shrinks squares! Always measure the printed black square in `mm` and enter that exact number.
3. **Prefer fewer, larger squares (`3×5` over dense `7×5`) at longer distances:** Larger squares remain crisp and detectable farther from the cameras.
4. **You only need pairwise overlap—not every camera at once:** Every camera must share views of the board with at least one other camera so the rig forms one connected graph (no "orphan" cameras).
5. **Sweep and gently rotate the board ("paint" the capture volume):** Move the board smoothly across the full area where you will stand, rotating it slightly to defeat directional light glare and sample lens distortion across the frame.
6. **Do not bump the cameras afterward:** A saved calibration can be reused across many recordings and subjects indefinitely—*as long as the cameras do not move or refocus*.

## Checking Your Calibration Result

After running calibration, check **`reprojection_error_px`** (how accurately the solved 3D board corners project back onto the original 2D camera images):

| `reprojection_error_px` | Assessment | Guidance |
| --- | --- | --- |
| **`<= 1.0 px`** | **Good** | Ready for research & clean 3D capture (reference `freemocap_test_data` achieves `~0.35 px`) |
| **`1.0 – 2.0 px`** | **Acceptable** | Usable for 1000-level intro & exploratory tests; tighten in 2002 |
| **`> 2.0 px`** | **Poor** | Re-record calibration—check board flatness, glare, motion blur, or wrong square dimensions |

## Prerequisites

- Completed [1001 - Baby's First Skeleton](./1001-single-camera.md)
- A rigid, matte printed ChArUco calibration board (measured in `mm`)
- Multiple cameras mounted securely (minimum 2, **strongly recommended 3+**)

## Deliverable

**Calibration recording folder (zip file)**

Your deliverable should include:
- The complete calibration recording session folder and generated calibration `.toml` file
- Your reported `reprojection_error_px` and measured board square size (`mm`)

## Primary Sources & Recommended Watching

- [This is FreeMoCap — Moving the ChArUco Board Dynamically](https://www.youtube.com/watch?v=WW_WpMcbzns&t=1s) (`00:00:01`)
- [FreeMoCap Rough Cut Walkthrough — Pairwise Overlap & Rotating Against Glare](https://www.youtube.com/watch?v=GxKmyKdnTy0&t=1812s) (`00:30:12`, `00:31:27`)
- [In-Home Treadmill Capture — Why 3×5 Boards Print Larger & Track Farther](https://www.youtube.com/watch?v=-AfmVW1gZ9A&t=1243s) (`00:20:43`)
- [HMN25-03 — Verifying Known 58 mm Board Geometry Before Measuring Humans](https://www.youtube.com/watch?v=ezeMpNFrZ4c&t=2889s) (`00:48:09`)

## Next Steps

Proceed to [1003 - Multi-Camera Recording](./1003-multi-camera.md) to capture and triangulate your first true 3D skeleton!
