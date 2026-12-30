---
title: "3133 - Configuration"
module_id: "3133"
level: 3130
track: technology
---

# 3133 - Generic Skeleton Definitions & Validation Harnesses

```{note}
How SkellyForge defines anatomical models independently of any 2D tracker—supporting humans, prosthetics, and animals—and validates every mathematical change against reference and Qualisys ground-truth datasets.
```

## Learning Objectives

- Structure declarative anatomical skeleton definitions (segments, local-frame landmarks, parent-child topology, anthropometric mass ratios)
- Adapt skeleton definitions cleanly for non-human or prosthetic biomechanics
- Validate SkellyForge changes against `freemocap_test_data`, `freemocap_sample_data`, and Qualisys ground-truth benchmarks

## Generic Skeleton Definitions (`skellyforge/definitions/`)

Because landmarks are defined as static anatomical points in each segment's local coordinate frame (`kkj2Ba7TcHY @ 00:21:28`), SkellyForge is not hard-coded to MediaPipe's 33-point human layout. Swapping or defining a new anatomical model—whether a full human clinical gait model, a prosthetic limb configuration, or a quadruped rigid-body skeleton for a cat (`BfF_z4Jpruk @ 00:33:27`)—requires data definitions rather than rewriting triangulation math.

## Ground-Truth Regression Testing (`kkj2Ba7TcHY @ 00:04:27`)

FreeMoCap validates pipeline changes at two levels:
1. **Fast canonical reference recordings:** `freemocap_test_data` (222 frames @ 6 fps) and `freemocap_sample_data` (1,108 frames @ 30 fps) via `poe test-reference`.
2. **Clinical ground-truth baselines:** Folding Aaron Cherian's simultaneous **Qualisys** treadmill and posture recordings into automated validation harnesses so refactors prove they preserve or improve real empirical accuracy.

## Deliverable

**Calibration & Rigidification Audit + Bot Chat:** Run SkellyForge standalone on `freemocap_test_data`, inspect segment-length variance pre- vs. post-rigidification, and explain how ground-truth regression catches silent accuracy regressions.

## 🎉 SkellyForge Sub-Path Complete!

Continue to [3140 - SkellyBlender Overview](../3140-skellyblender/3140-skellyblender-overview.md).
