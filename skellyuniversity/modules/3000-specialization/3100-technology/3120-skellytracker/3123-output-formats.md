---
title: "3123 - Output Formats"
module_id: "3123"
level: 3120
track: technology
---

# 3123 - Dense Array Outputs & Hot-Path Performance

```{note}
Why FreeMoCap v2 bans per-keypoint Python dictionaries and scalar frame loops on numerical hot paths—keeping 2D observations in contiguous NumPy arrays with prepared indices.
```

## Learning Objectives

- Understand SkellyTracker's dense array output contract `(n_cameras, n_frames, n_landmarks, ...)`
- Spot and eliminate AI-generated per-frame scalar loops and dictionary allocations on hot paths
- Explain why model-specific 2D confidence values are recorded as metadata rather than universal rejection thresholds

## Dense Contiguous Arrays Over Per-Keypoint Dictionaries

AI coding agents frequently emit readable-looking frame-by-frame Python loops building per-keypoint dictionaries (`{"left_wrist": {"x": ..., "y": ...}}`)—which quietly turns millisecond batch transforms into multi-second stalls (`kkj2Ba7TcHY @ 00:14:50`).

FreeMoCap enforces a strict numerical hot-path rule across `skellytracker` and `skellyforge`:
1. Prepare landmark-to-index lookup tables **once** outside the frame loop.
2. Store 2D observations and 3D trajectories in **dense, contiguous NumPy arrays** (`float32`/`float64`) with explicit missing-value `NaN` semantics.
3. Preserve raw detector confidence scores for inspection, while delegating outlier rejection to **multi-view geometric reprojection error** downstream (`FryuMnOwOvU @ 00:42:41`).

## Deliverable

**Benchmark Exercise + Bot Chat:** Run SkellyTracker standalone on `freemocap_test_data` (222 frames @ 6 fps), inspect the dense array shapes and landmark mapping metadata, and benchmark a vectorized NumPy operation against a naive Python frame loop.

## 🎉 SkellyTracker Sub-Path Complete!

Continue to [3130 - SkellyForge Overview](../3130-skellyforge/3130-skellyforge-overview.md) to dive into 3D calibration, triangulation, and biomechanics.
