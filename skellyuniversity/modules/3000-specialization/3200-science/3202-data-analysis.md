---
title: "3202 - Intro to Data Analysis"
module_id: "3202"
level: 3200
track: science
---

# 3202 - Intro to Data Analysis

```{note}
Turn raw 3D FreeMoCap recordings into defensible biomechanical time series—using observability checks, data-agnostic vs. data-aware cleaning, proper filtering, and honest task-dependent tracker awareness.
```

## Learning Objectives

- Distinguish **data-agnostic signal cleaning** from **data-aware anatomical cleaning**
- Inspect 3D observability diagnostics before running quantitative scripts
- Explain why differentiating raw noisy positions (`np.diff`) destroys velocity and acceleration estimates
- Choose and interpret 2D pose backends honestly based on task dynamics (gait vs. quiet standing vs. non-standard bodies)

## Rule Zero: Don't Rescue Garbage Data Post Hoc

> *"If you record some data and it's not good data, learn the lesson and record it again—don't spend a lot of time trying to fix bad data if you can at all avoid it."* (`hCSj2z25rJ8 @ 00:37:35`)

Before writing analysis code, perform **visual observability checks** (`BNCl8gE09rY @ 00:34:45`):
1. Watch the 2D stick-figure overlays to confirm zero ghost skeletons or limb swaps (never trust neural-network confidence scores alone—use **multi-view reprojection error** instead, `8G7x-bu2v9c @ 00:39:34`).
2. Inspect the 3D skeleton in Blender or FreeMoCap's 3D viewer to catch tilted ground planes, swapped axes, or empty-frame tracking spikes *before* computing derivatives.

## Two Layers of Post-Processing (`FryuMnOwOvU @ 00:11:18`)

1. **Data-agnostic signal cleaning:** Operations that work on *any* 3D time series without knowing anatomy—gap-filling short occlusions and **non-causal Butterworth low-pass filtering** (zero phase lag because the entire recording is available post hoc, `STdTP3u3E28 @ 00:32:24`).
2. **Data-aware anatomical cleaning:** Operations that require knowing skeletal semantics (e.g., shoulder connects to elbow)—**rigidification** (enforcing constant bone segment lengths across frames, `GZl0apGwnxY @ 00:53:27`), virtual anatomical markers, and anthropometric segment mass weighting.

## Why You Must Filter Before Differentiating

Position tracking always carries small high-frequency jitter. Taking finite differences (`np.diff(pos) / dt`) multiplies high-frequency noise by frequency `f` for velocity and `f²` for acceleration—turning millimeter jitter into giant artificial acceleration spikes (`-BW9weOyG4A @ 01:21:58`). Always filter and rigidify *before* differentiating, and match your filter cutoff frequency to the actual movement bandwidth and sampling rate.

## Task-Dependent Tracker Nuances (From Validation Benchmarks)

Aaron Cherian's dissertation (`qCC9H3csFxk`) proved there is **no single universally "best" 2D tracker** without matching post-processing to the task:

- **RTMPose:** Lowest dynamic gait position RMSE and accurate anthropometric scale—*but* unsmoothed 2D jitter inflates quiet-standing COM path length/velocity unless filtered (`00:34:03`).
- **MediaPipe:** Preserved subtle quiet-standing sway increases on the mCTSIB balance test thanks to its built-in One-Euro adaptive filter—*but* that adaptive filter introduces velocity-transition SPM error clusters at peak gait excursion (`00:21:01`, `00:38:30`).
- **ViTPose:** Vision-transformer architecture reconstructed subjects **`2%–4%` larger** (`~0.96` scale factor) with elevated vertical ankle/toe error (`00:25:45`).

## Prerequisites

- Completed [3201 - Intro to Measurement](./3201-measurement.md)
- Basic Python (`numpy`, `pandas`, `matplotlib` / `scipy`)

## Deliverable

**Bot chat:** Explain the difference between data-agnostic and data-aware cleaning, why `np.diff` blows up on raw positions, and why RTMPose and MediaPipe behaved differently on gait vs. quiet standing in Aaron Cherian's validation study.

## Primary Sources & Recommended Watching

- [Exploratory Analysis of FreeMoCap Kinematic Data (`-BW9weOyG4A`)](https://www.youtube.com/watch?v=-BW9weOyG4A&t=4918s) (`01:21:58`)
- [HMN25-04 & 05 — Re-Recording Bad Data & 3D Observability](https://www.youtube.com/watch?v=hCSj2z25rJ8&t=2255s) (`00:37:35`; [HMN25-05 `00:34:45`](https://www.youtube.com/watch?v=BNCl8gE09rY&t=2085s))
- [FreeMoCap Pipeline Planning 1 — Data-Agnostic vs. Data-Aware Cleaning](https://www.youtube.com/watch?v=FryuMnOwOvU&t=678s) (`00:11:18`)
- [Aaron Cherian Validation Dissertation — Tracker Tradeoffs](https://www.youtube.com/watch?v=qCC9H3csFxk&t=1261s) (`00:21:01`, `00:25:45`, `00:34:03`)

## Next Steps

Choose your sub-specialization:
- [3210 - Biomechanics](./3210-biomechanics/3210-biomechanics-overview.md)
- [3220 - Neuroscience](./3220-neuroscience/3220-neuroscience-overview.md)
