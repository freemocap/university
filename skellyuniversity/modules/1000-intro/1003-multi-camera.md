---
title: "1003 - Multi-Camera Recording and Processing"
module_id: "1003"
level: 1000
track: intro
---

# 1003 - Multi-Camera Recording and Processing

```{note}
Combine your calibrated cameras to record synchronized multi-view video and triangulate a real 3D human skeleton.
```

## Learning Objectives

- Arrange 3+ cameras with wide angular separation and direct host USB connections
- Explain why 3 cameras is the practical minimum (even though 2 cameras suffice geometrically)
- Record synchronized multi-camera video and run 3D reconstruction
- Understand why **well-lit, synchronized raw videos** are your irreplaceable primary record

## Camera Layout & USB Basics

1. **Use 3+ cameras if possible:** Geometrically, two calibrated views can triangulate a 3D point—but human limbs constantly hide behind the torso (*self-occlusion*). A third viewpoint preserves at least two clear views when one camera is blocked.
2. **Give cameras wide angular separation:** Avoid clustering cameras side-by-side at shallow angles, where tiny 2D pixel errors blow up into large 3D depth errors. In a bedroom or small lab, arrange cameras in an **amphitheater semi-circle arc** facing the capture area.
3. **Plug each webcam into its own host USB port:** Funneling multiple video streams through a single USB hub starves bandwidth and causes frame drops. Move low-bandwidth peripherals (mouse, keyboard, audio) onto a hub to free dedicated ports for your cameras.
4. **Stay at natural eye-level angles (not steep ceiling overhead):** 2D pose networks are trained mostly on eye-level photos of people; natural horizontal angles track far better than foreshortened top-down views.
5. **Label your cameras with colored tape (non-ordinal IDs):** OS reboots shuffle numeric USB indices (`0, 1, 2`); non-ordinal color tags help you isolate which physical camera, cable, or port acted up.

## Raw Video Is Your Primary Scientific Record

FreeMoCap v2 (**SkellyCam 2.0**) decouples live preview display from disk recording: even if real-time tracking or preview UI lags slightly under load, **every camera still writes full-rate synchronized video to disk**. Always treat those clean, well-lit, synchronized raw videos as your primary archive—you can always reprocess them later with newer 2D trackers or tighter filters without re-recording the participant.

And remember the golden rule of data collection: **if lighting, occlusion, or calibration spoiled a take, diagnose the setup lesson and re-record right away** instead of wasting hours trying to rescue bad data downstream.

## Prerequisites

- Completed [1002 - Calibration](./1002-calibration.md)
- 2+ (recommended 3+) calibrated cameras that have not moved since calibration

## Deliverable

**Recording folder (zip file)**

Your deliverable should include:
- The complete multi-camera recording session folder (synchronized videos, calibration file, and processed 3D outputs)
- Confirmation that the reconstructed 3D skeleton moves coherently without exploding or disappearing limbs

## Primary Sources & Recommended Watching

- [Steen Harsted Setup — Why 3 Cameras Minimum & Wide Angular Separation](https://www.youtube.com/watch?v=8G7x-bu2v9c&t=976s) (`00:16:16`, `00:22:24`, `01:05:44`)
- [FreeMoCap Rough Cut Walkthrough — Direct USB Ports & Amphitheater Arc](https://www.youtube.com/watch?v=GxKmyKdnTy0&t=589s) (`00:09:49`, `00:13:33`)
- [SkellyCam 2.0 Deep Dive — Never Dropping Recorded Frames](https://www.youtube.com/watch?v=UQFn6wpkUSE&t=8246s) (`02:17:26`)
- [HMN25-04 — Learn the Setup Lesson & Re-Record](https://www.youtube.com/watch?v=hCSj2z25rJ8&t=2255s) (`00:37:35`)

## Next Steps

Proceed to [1004 - Exploring Data Output and Blender Visualization](./1004-data-output.md) to inspect your 3D data on disk and bring your skeleton into Blender.
