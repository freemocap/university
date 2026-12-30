---
title: "3120 - SkellyTracker Overview"
module_id: "3120"
level: 3120
track: technology
---

# 3120 - SkellyTracker: Standalone 2D Detection & Landmark Mapping

```{note}
SkellyTracker isolates stochastic machine learning strictly to visually verifiable 2D detection—enforcing a detector-agnostic contract so MediaPipe, RTMPose, ViTPose, DeepLabCut, and future models hot-swap cleanly without touching 3D geometry.
```

## Learning Objectives

- Distinguish **keypoints** (raw detector outputs owned by SkellyTracker) from **mappings** (rules translating keypoints into named anatomical landmarks) and **landmarks** (3D local-frame anatomical model points owned by SkellyForge)
- Explain why FreeMoCap v2 removes hard MediaPipe lock-in while preserving a **non-negotiable CPU-only option**
- Understand how SkellyTracker generalizes natively to prosthetics and non-human animal motion capture

## The Keypoint → Mapping → Landmark Ontology (`kkj2Ba7TcHY @ 00:21:28`)

A critical FreeMoCap v2 architectural boundary separates 2D computer vision from 3D biomechanics:
- **Keypoint (`skellytracker`):** Raw 2D pixel output emitted by a neural pose model (e.g., COCO-17 index `9`, MediaPipe index `15`, or a custom DeepLabCut label).
- **Mapping (`skellytracker`):** Explicit rules converting raw model keypoints into named anatomical observations.
- **Landmark (`skellyforge`):** A static anatomical feature defined in a 3D skeletal segment's local coordinate frame.

Keeping this contract crisp lets any new 2D tracker plug into FreeMoCap—and lets **SkellyTracker run 100% standalone** without importing Core, SkellyCam, or SkellyForge.

## Sub-Track Modules

- [3121 - Tracker Abstraction & Landmark Mappings](./3121-tracker-abstraction.md)
- [3122 - Pose Models & Empirical Tradeoffs](./3122-pose-models.md)
- [3123 - Dense Array Outputs & Hot-Path Performance](./3123-output-formats.md)

## Next Steps

Begin with [3121 - Tracker Abstraction](./3121-tracker-abstraction.md).
