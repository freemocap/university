---
title: "2002 - Calibration Theory and Practice"
module_id: "2002"
level: 2000
track: optimization
---

# 2002 - Calibration Theory and Practice

```{note}
Go beyond getting a calibration to pass: understand intrinsic/extrinsic geometry, ground-plane alignment, USB camera ID verification, and how to consistently hit sub-pixel (`< 1.0 px`) reprojection error.
```

## Learning Objectives

- Distinguish **intrinsic** camera parameters (focal length, principal point, lens distortion) from **extrinsic** parameters (6-DoF rotation & translation)
- Explain why physical ChArUco calibration is mandatory whenever veridical **SI millimeters** matter
- Align your capture volume to a gravity-referenced **ground plane** instead of arbitrary Camera 0 space
- Diagnose and fix high `reprojection_error_px`, orphan cameras, and reboot-shuffled USB IDs

## Intrinsic vs. Extrinsic Parameters

Every calibrated camera in a FreeMoCap `.toml` file carries two mathematical models:

1. **Intrinsics (`matrix`, `distortions`):** Describe how light passes through that specific lens onto its sensor—focal lengths `(fx, fy)`, principal point `(cx, cy)`, and radial/tangential distortion coefficients. Wide-angle webcams bend straight lines noticeably near image edges, which is why sweeping the board across the *corners* of each camera view matters.
2. **Extrinsics (`rotation`, `translation`):** Describe each camera's 3D orientation and position relative to the reference coordinate frame. Bundle adjustment refines all cameras' intrinsics and extrinsics jointly across hundreds of ChArUco board observations.

*(Historical note: Early FreeMoCap v0/v1 relied on `aniposelib` for ChArUco calibration; FreeMoCap v2 owns its independent calibration and 3D reconstruction machinery directly in `skellyforge`.)*

## Why ChArUco Calibration Grounds SI Metrology

While future self-calibration methods may estimate relative scale from human limb proportions, **physical ChArUco calibration remains essential whenever your millimeters must actually be millimeters** (`GZl0apGwnxY @ 01:18:04`). Checking that reconstructed board corners recover the true physical spacing (e.g., `58 mm`) is your empirical proof that the rig measures space honestly before a human ever steps into the volume.

## Ground-Plane Alignment (Inertial Reference Frame)

Raw triangulated 3D skeletons start in **Camera 0's arbitrary reference frame**—which is tilted relative to gravity whenever Camera 0 is angled downward or upward. Placing the ChArUco board flat on the floor during capture defines a **gravity-aligned ground plane**, transforming coordinates into a proper physical **inertial reference frame** where vertical (`+Z` or `+Y` per convention) truly points against gravity.

## Surviving USB Camera ID Shuffles

Operating systems frequently reorder USB webcam indices after reboots or replugging. FreeMoCap v2 guards against silent camera swaps by matching camera names/IDs and **verifying camera-to-calibration assignments via candidate triangulation permutations**, selecting the assignment that minimizes reprojection error (`kkj2Ba7TcHY @ 00:28:41`).

## Stringent 2000-Level Quality Standards

Aim for:
- **`reprojection_error_px <= 1.0 px`** (reference `freemocap_test_data` achieves `~0.35 px`; `> 2.0 px` requires recalibration)
- **Zero orphan cameras:** Every camera shares clean overlapping board detections with at least one neighbor
- **Broad volume coverage:** Board swept smoothly across foreground, midground, background, and frame edges with gentle rotation to defeat glare
- **Ruler-verified square length:** Physical black square side length measured in `mm` (never assumed from print presets)

## Prerequisites

- Completed [2001 - Mocap Technicals Overview](./2001-mocap-technicals.md)
- Completed [1002 - Calibration](../1000-intro/1002-calibration.md)

## Deliverable

1. **Stringent calibration recording folder (zip)** achieving `<= 1.0 px` reprojection error with full capture-volume coverage and ground-plane alignment.
2. **Bot chat** explaining intrinsics vs. extrinsics, why board glare/flex breaks bundle adjustment, and how ground-plane alignment fixes Camera 0 tilt.

## Primary Sources & Recommended Watching

- [FreeMoCap Dev Update 2026-10-15 — ChArUco Overlap & USB Permutation Verification](https://www.youtube.com/watch?v=kkj2Ba7TcHY&t=825s) (`00:13:45`, `00:28:41`)
- [2025-08-07 Livestream — ChArUco Ground-Plane Alignment & Veridical Millimeters](https://www.youtube.com/watch?v=GZl0apGwnxY&t=2120s) (`00:35:20`, `01:18:04`)
- [HMN25-03 — 58 mm Board Check & Inertial Reference Frame](https://www.youtube.com/watch?v=ezeMpNFrZ4c&t=2889s) (`00:48:09`, `01:18:27`)

## Next Steps

Continue to [2003 - Mocap Environment Optimization](./2003-environment-optimization.md).
