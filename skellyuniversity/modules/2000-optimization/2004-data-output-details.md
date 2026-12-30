---
title: "2004 - Data Output Details"
module_id: "2004"
level: 2000
track: optimization
---

# 2004 - Data Output Details

```{note}
Master FreeMoCap's v2 Parquet-first recording contract, derived CSV/NumPy exports, coordinate frames, and safe Python kinematic analysis habits.
```

## Learning Objectives

- Locate and interpret every artifact inside a FreeMoCap recording directory
- Explain why FreeMoCap v2 uses a **tidy long-format Parquet file** as its single source of truth
- Transform raw 3D coordinates into a gravity-aligned inertial frame and verify physical invariants
- Avoid the #1 Python analysis mistake: differentiating raw, unfiltered position signals

## Evolution From Monolithic `.npy` to Tidy Parquet SSOT

Early pre-alpha FreeMoCap packed 543+ body, hand, and face points into one giant unlabeled `.npy` array whose shape was *"damn near inscrutable for anybody else"* (`XpQGVqXCSMk @ 00:02:14`). FreeMoCap v2 replaces ad-hoc folder layouts with a clean, self-describing **Recording Contract**:

- **Canonical source of truth (`*.parquet`):** A tidy, dictionary-compressed long-format Parquet table storing 3D spatial coordinates, orientations (quaternions), sensor/skeleton groups, landmark identities, and non-destructive `run_id` provenance—so you can run multiple trackers or filter configs on the same raw videos without overwriting earlier results.
- **Derived exports (`exports/`):** Wide/tidy `.csv` tables (human-readable for spreadsheets, R, and pandas) and `.npy`/`.npz` arrays generated directly from the Parquet store.
- **Explicit provenance (`*_calibration.toml`, `config.yaml`):** Captures exact camera parameters, ChArUco board dimensions, and pipeline settings alongside the data.

## Four Golden Rules for Python Kinematic Analysis

Distilled directly from Jon Matthis's kinematic analysis workshops (`-BW9weOyG4A`):

1. **Check world orientation before trusting any vertical axis (`01:01:14`):** Unaligned triangulations live in Camera 0's tilted reference frame. Verify that your recording has been ground-plane aligned so gravity aligns cleanly with the vertical axis.
2. **Smooth and rigidify BEFORE differentiating (`01:21:58`):** Taking discrete derivatives (`np.diff`) of raw 3D positions dramatically amplifies frame-to-frame tracking jitter into unusable velocity and acceleration spikes. Always inspect raw trajectories, gap-fill, apply an appropriate low-pass Butterworth filter, and enforce rigid segment constraints before computing velocities or accelerations.
3. **Weight your Center of Mass anthropometrically (`01:13:16`):** Never compute whole-body Center of Mass (COM) as an unweighted mean of all keypoints (which biases heavily toward whichever body region has the most landmarks—like 468 face points!). Weight segment positions by physiological mass percentages (e.g., Winter's anthropometric tables).
4. **Sanity-check with physical invariants:** During single-leg standing, the vertical projection of your computed COM *must* fall inside the stance foot's Base of Support; during airborne jumping, vertical COM acceleration must hover near `-9.81 m/s²`. If it doesn't, check your units, orientation, or filter cutoff!

## Prerequisites

- Completed [2003 - Mocap Environment Optimization](./2003-environment-optimization.md)

## Deliverable

1. **Quiz** — Demonstrate knowledge of recording folder layout, Parquet SSOT vs. derived exports, and coordinate frames.
2. **Tweaked Jupyter notebook** — Load your optimized recording in Python, inspect raw vs. filtered landmark trajectories, and verify at least one physical invariant (e.g., ground height, segment length stability, or COM over Base of Support).
3. **Bot chat** — Explain why unweighted keypoint means fail for COM and why `np.diff` explodes on unfiltered 3D positions.

## Primary Sources & Recommended Watching

- [FreeMoCap Dev Update 2026-10-15 — Parquet Single Source of Truth](https://www.youtube.com/watch?v=kkj2Ba7TcHY&t=2053s) (`00:34:13`)
- [Exploratory Analysis of FreeMoCap Kinematic Data (`-BW9weOyG4A`)](https://www.youtube.com/watch?v=-BW9weOyG4A&t=3674s) — Camera-0 frame (`01:01:14`), Winter COM (`01:13:16`), and filtering before `np.diff` (`01:21:58`)
- [Live Coding — Moving Beyond Monolithic `.npy` Arrays](https://www.youtube.com/watch?v=XpQGVqXCSMk&t=134s) (`00:02:14`)

## Next Steps

Continue to [2005 - Blender Output Details](./2005-blender-output.md).
