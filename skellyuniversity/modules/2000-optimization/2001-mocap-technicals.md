---
title: "2001 - Mocap Technicals Overview"
module_id: "2001"
level: 2000
track: optimization
---

# 2001 - Mocap Technicals Overview

```{note}
Look under the hood of FreeMoCap's end-to-end pipeline—from camera exposure and synchronized frames through hot-swappable 2D pose models, multi-view triangulation, and causal vs. non-causal filtering.
```

## Learning Objectives

- Trace the complete FreeMoCap pipeline: **Capture → 2D Detection → Calibration/Triangulation → Filtering/Rigidification → Export**
- Explain why FreeMoCap isolates ML to visually verifiable 2D detection (*"computation over inference"*)
- Compare **real-time** vs. **post-hoc** processing tradeoffs (One-Euro vs. Butterworth filtering; RTMPose vs. MediaPipe vs. ViTPose)
- Understand why neural-network confidence scores cannot be trusted alone to reject bad keypoints

## The Five-Stage Truth-Preserving Pipeline

1. **Synchronized Capture (`SkellyCam`):** Records full-rate multi-camera video with measured `time.perf_counter_ns()` timestamps. Even when real-time tracking runs live, full-resolution videos are always written to disk so weaker hardware can disable real-time tracking and reprocess offline identically.
2. **2D Keypoint Detection (`SkellyTracker`):** Runs a 2D pose model (MediaPipe, RTMPose, ViTPose, DeepLabCut, YOLO) per camera frame, outputting pixel `(x, y)` coordinates mapped onto named anatomical landmarks.
   - **Why no monocular 3D lifting in Core?** *"In this house we prefer computation to inference a thousand days of the week."* Isolating stochastic ML to 2D overlays lets human eyeballs verify detections directly against raw video before deterministic 3D geometry runs.
3. **Multi-View Triangulation (`SkellyForge`):** Intersects calibrated camera rays to compute 3D `(X, Y, Z)` positions in SI units (`mm`/`m`).
4. **Cleaning & Biomechanical Modeling (`SkellyForge`):** Separates **data-agnostic signal cleaning** (gap-filling, Butterworth low-pass filtering) from **data-aware anatomical cleaning** (rigidification fixing segment lengths across frames, virtual markers, anthropometric Center of Mass).
5. **Visualization & Export (`SkellyBlender` / Parquet / CSV):** Renders and exports already-computed 3D trajectories without re-running heavy geometry in visualization code.

## Real-Time vs. Post-Hoc Processing Tradeoffs

| Mode | 2D Tracker & Filtering | Why It Exists |
| --- | --- | --- |
| **Real-time pipeline** | Fast GPU tracker (e.g., RTMPose) + **causal** frame-by-frame filtering (One-Euro) | Instant visual feedback during setup—critical because `>90%` of new users walk away on silent failure rather than asking for help |
| **Post-hoc pipeline** | Accuracy-maximized trackers (plus a **non-negotiable CPU-only option**) + **non-causal** Butterworth filtering & rigidification | Has the entire recording in hand, eliminating phase lag and maximizing scientific fidelity |

## Why You Cannot Trust 2D Confidence Scores Alone

Deep pose networks are famously poorly calibrated about when they are wrong—they routinely emit high confidence (`0.8+`) on hallucinated "ghost skeletons" or swapped limbs, and MediaPipe's `0.8` does not mean the same thing as OpenPose's or DeepLabCut's `0.8`. Instead, FreeMoCap relies on **multi-view geometric reprojection error** to identify and reject corrupted 2D observations.

## Cameras vs. IMUs (Precision vs. Accuracy)

- **IMUs** offer **high precision, low accuracy**: kilohertz sampling undermined by double-integration drift and magnetic/EMF distortion.
- **Optical cameras** offer **low precision, high accuracy**: frame-to-frame jitter centered tightly around the true physical position in space.

## Prerequisites

- Completed [2000 - Optimization Overview](./2000-overview.md)

## Deliverable

**Bot chat interaction**

Explain in your own words:
1. Why FreeMoCap separates real-time causal filtering from post-hoc Butterworth filtering.
2. Why multi-view geometric reprojection error beats 2D confidence thresholding.
3. Why raw 3D triangulated points "wibble and wobble" until rigid-body constraints are applied.

## Primary Sources & Recommended Watching

- [FreeMoCap v2 Update 2026-05-16 — Real-Time vs. Post-Hoc & CPU Accessibility](https://www.youtube.com/watch?v=STdTP3u3E28&t=1944s) (`00:32:24`, `00:59:09`)
- [FreeMoCap Pipeline Planning 0 & 1 — Computation Over Inference & Stage Observability](https://www.youtube.com/watch?v=eVjpWXhVy-c&t=2823s) (`00:47:03`; [Part 1 `00:11:18`, `00:42:41`](https://www.youtube.com/watch?v=FryuMnOwOvU&t=678s))
- [SkellyCam 2.0 Deep Dive — IMUs vs. Cameras (Precision vs. Accuracy)](https://www.youtube.com/watch?v=UQFn6wpkUSE&t=10852s) (`03:00:52`)

## Next Steps

Continue to [2002 - Calibration Theory and Practice](./2002-calibration-theory.md).
