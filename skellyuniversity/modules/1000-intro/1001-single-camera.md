---
title: "1001 - Baby's First Skeleton"
module_id: "1001"
level: 1000
track: intro
---

# 1001 - Baby's First Skeleton: Single Camera Recording

```{note}
Before coordinating multiple cameras and 3D triangulation, verify the foundation of the entire pipeline: clean, visually verifiable 2D pose detection from a single camera.
```

## Learning Objectives

- Record a clean single-camera video in FreeMoCap (desk or full-body)
- Understand why a single camera produces **2D pixel coordinates** and cannot measure true 3D depth on its own
- Apply the **human single-frame inspection test** to evaluate lighting, motion blur, and contrast
- Verify that 2D skeleton overlays match real body joints smoothly

## Why Start With One Camera?

Every markerless optical motion capture pipeline rests on **2D keypoint detection**: a neural network looks at each video frame independently and predicts `(x, y)` pixel coordinates for anatomical landmarks (wrists, elbows, shoulders, hips, knees, ankles, hands, face).

FreeMoCap intentionally isolates stochastic machine learning to this **2D stage** because it is **visually verifiable**: you can inspect the stick-figure overlay drawn right on top of the raw video and immediately see with your own eyes whether the tracker locked onto your limbs or drifted onto the background.

A single camera **cannot** directly measure 3D depth (a large person far away projects to the same pixels as a small person up close). Single-camera "3D" tools have to *guess* depth using learned statistical priors—which FreeMoCap avoids in its core scientific pipeline (*"computation over inference"*). Getting clean 2D tracking here prepares you for true multi-camera 3D triangulation in [1003 - Multi-Camera Recording](./1003-multi-camera.md).

## Practical Setup Heuristics for Your First Capture

Even on a single camera, four quick habits make a dramatic difference:

1. **Bright light + crisp frames:** Indoor rooms feel bright to human eyes but look dim to cheap webcam sensors. Turn on lights so fast arm or hand movements don't smear into motion blur.
2. **The human single-frame test:** Pause a single recorded frame. If *you* cannot clearly pinpoint where your wrist or ankle is on that frame, the 2D neural network won't find it either.
3. **Keep your head & full silhouette in view:** Holistic detectors like MediaPipe anchor pose estimation off your face and upper body—framing only your legs or cropping your head degrades tracking sharply.
4. **High contrast & no mirrors:** Wear clothing that contrasts with the wall/floor (avoid black-on-black) and cover any mirrors so the detector doesn't lock onto your reflection.

## Recording Options

Choose either setup for your first test:
- **Desk recording:** Upper-body and hand movements seated in front of a webcam.
- **Full-body recording:** Standing/moving full-body capture (tip: rotate your webcam to **portrait orientation** for standing capture—humans are portrait-shaped, so vertical framing puts pixels on your body instead of empty walls).

## Prerequisites

- Completed [1000 - What is (Free) MoCap?](./1000-overview.md)
- A webcam or USB camera
- FreeMoCap installed

## Deliverable

**Single camera recording folder (zip file)**

Your deliverable should include:
- The complete recording session folder
- Verification that the subject is clearly detectable throughout the recording
- Visual confirmation that the 2D skeleton overlay tracks real joints smoothly

## Quality Checks

Before submitting, verify:
- [ ] Subject's head and target joints remain inside the frame throughout the clip
- [ ] Pausing any movement frame passes the **human single-frame test** (minimal motion blur)
- [ ] 2D tracking overlay stays locked on the person with no ghost detections on mirrors or background clutter

## Primary Sources & Recommended Watching

- [FreeMoCap Q&A with Kiley — Single-Frame Test & Clothing](https://www.youtube.com/watch?v=_OaMxPCoDO8&t=3825s) (`01:03:45`, `01:05:34`)
- [FreeMoCap Rough Cut Walkthrough — Portrait Orientation & Covering Mirrors](https://www.youtube.com/watch?v=GxKmyKdnTy0&t=850s) (`00:14:10`, `00:19:39`)
- [HMN25-04 — Why Visually Verifiable 2D Tracking Builds Scientific Trust](https://www.youtube.com/watch?v=hCSj2z25rJ8&t=3041s) (`00:50:41`)

## Next Steps

Proceed to [1002 - Calibration](./1002-calibration.md) to teach FreeMoCap where your cameras sit in 3D space.
