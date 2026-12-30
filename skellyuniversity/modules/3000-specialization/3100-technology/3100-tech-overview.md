---
title: "3100 - Technology Track Overview"
module_id: "3100"
level: 3100
track: technology
---

# 3100 - Technology Track: The FreeMoCap v2 Polyrepo Pantheon

```{note}
Learn how FreeMoCap v2 decomposes a complex markerless motion capture stack into clean, independently usable repositories composed by a thin Core—designed from the ground up to welcome outside contributors and protect maintainer energy.
```

## Learning Objectives

- Explain **why** FreeMoCap refactored from the monolithic v0/v1 codebase into a **fractal polyrepo**
- Map exact ownership boundaries across **SkellyCam**, **SkellyTracker**, **SkellyForge**, **SkellyBlender**, and **FreeMoCap Core**
- Understand FreeMoCap's non-negotiable contributor invariants: **Thin Core**, **standalone sub-skellies**, **self-describing transport**, **dense array hot paths**, and the **Whiteboard Defense**

## Why the Fractal Polyrepo Exists

FreeMoCap v1 hit a *"1.0 logjam"* (`WoqeG2nS8UM @ 00:20:02`): one singular central pipeline coupled to a PySide6 GUI (`gui_state` tendrils threaded across 17 files, `tJiyBXOABZk @ 00:17:04`), making it hard for contributors to change one subsystem without breaking the entire app.

FreeMoCap v2 solves this with a **fractal polyrepo architecture** (`CNtzmHqmimU @ 00:04:19`, `GZl0apGwnxY @ 01:30:29`) where every sub-repository shares clean testing/documentation conventions and **must remain independently usable** (never importing Core or sibling sub-skellies):

| Sub-Track | Repository | Core Responsibility |
| --- | --- | --- |
| [311x](./3110-skellycam/3110-skellycam-overview.md) | **`skellycam`** | Synchronized multi-camera capture, camera-group CRUD, shared-memory ring buffers, `perf_counter_ns` timestamps, Rust capture backend |
| [312x](./3120-skellytracker/3120-skellytracker-overview.md) | **`skellytracker`** | Detector-agnostic 2D keypoint detection (RTMPose, MediaPipe, ViTPose, DeepLabCut) & keypoint → landmark mapping rules |
| [313x](./3130-skellyforge/3130-skellyforge-overview.md) | **`skellyforge`** | Calibration, multi-view 3D triangulation, generic skeleton definitions, filtering, rigidification & biomechanics |
| [314x](./3140-skellyblender/3140-skellyblender-overview.md) | **`freemocap_blender_addon`** | Pure downstream 3D visualization, armature/mesh inspection, and multi-format export terminus (FBX/glTF/USD) |
| [315x](./3150-freemocap-core/3150-core-overview.md) | **`freemocap`** | **Thin Core:** Composes sub-skellies into real-time & post-hoc typed data-flow graphs, FastAPI/CBOR server, Parquet SSOT & Electron/React UI |

## Contributor Engineering Norms

- **Whiteboard Defense (`kkj2Ba7TcHY @ 00:02:02`):** AI coding tools are welcome, *but* you must be able to draw and defend every architectural layer you touch on a whiteboard—and run explicit vectorization passes to eliminate AI-generated scalar frame loops (`00:14:50`).
- **Readable, net-negative PRs (`tJiyBXOABZk @ 00:56:43`, `01:05:21`):** Use full self-explanatory names (no cryptic `p3d_s` abbreviations), explicit types, and prize PRs that delete boilerplate and dead code.
- **Test on real reference data first:** Always validate changes against `freemocap_test_data` (222 frames @ 6 fps) and `freemocap_sample_data` (1,108 frames @ 30 fps) before touching live cameras.

## Prerequisites

- Completed [3000 - Specialization Overview](../3000-overview.md)
- Working familiarity with Python, Git, and command-line environments (`uv`)

## Deliverable

**Quiz + Bot Chat:** Explain why `skellycam`, `skellytracker`, and `skellyforge` must never import one another or Core, and describe how the Whiteboard Defense applies to AI-assisted PRs.

## Next Steps

Begin with [3110 - SkellyCam Overview](./3110-skellycam/3110-skellycam-overview.md).
