---
title: "3121 - Tracker Abstraction"
module_id: "3121"
level: 3120
track: technology
---

# 3121 - Tracker Abstraction, Composition & Custom Anatomy

```{note}
How SkellyTracker wraps heterogeneous 2D pose estimators behind one uniform video-in / dense-2D-observations-out contract—enabling multi-model composition for prosthetics, hands/faces, and animals.
```

## Learning Objectives

- Design detector-agnostic tracker adapters that never leak model-specific index conventions into 3D code
- Compose multiple specialized detectors (e.g., full-body **RTMPose** + custom **DeepLabCut** limb model) via explicit mapping rules
- Understand why FreeMoCap generalizes natively to non-human subjects (juggling balls, cats, ferrets)

## Detector-Agnostic Since Day One (`JKN0nhn5-s8 @ 00:31:49`, `VJrwao11HwA @ 01:16:50`)

2D pose estimation models evolve every six months. From its 2021 prototype through v2, FreeMoCap has treated 2D detectors as **hot-swappable plugins**: video frames go in, dense 2D pixel coordinates come out, and explicit mapping rules bind raw detector indices to canonical anatomical landmark names.

## Detector Composition & Non-Human Generalizability

- **Prosthetics splicing (`qCC9H3csFxk @ 00:41:41`, `00:46:01`):** Because standard human models are trained on able-bodied datasets, Aaron Cherian composed full-body **RTMPose** with a custom **DeepLabCut** transfemoral-prosthesis tracker inside FreeMoCap—proving modular composition works in clinical biomechanics while highlighting the need to watch for error propagation at boundary joints like the hip.
- **Animal & object mocap (`BfF_z4Jpruk @ 00:21:02`, `00:33:27`):** Because 3D triangulation only requires 2D pixel observations, FreeMoCap tracked DeepLabCut juggling balls (2021) and Pooh the cat (2024)—rejecting generic pre-trained animal models (`SuperAnimal` / generic cat models not built with rigid skeletons in mind) in favor of custom anatomically rigid landmark sets.

## Deliverable

**Code Walkthrough + Bot Chat:** Inspect SkellyTracker's tracker interface and write a mapping spec translating a custom 6-point DeepLabCut model into canonical landmark names without modifying SkellyForge.

## Next Steps

Continue to [3122 - Pose Models](./3122-pose-models.md).
