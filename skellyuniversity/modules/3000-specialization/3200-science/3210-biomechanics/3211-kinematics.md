---
title: "3211 - Kinematics, Joint Angles, and Center of Mass"
module_id: "3211"
level: 3210
track: science/biomechanics
---

# 3211 - Kinematics, Joint Angles, and Center of Mass

```{note}
Bridge raw 3D markerless points to physical biomechanics: rigid body segments, anatomical joint angles, and anthropometry-weighted whole-body Center of Mass.
```

## Learning Objectives

- Distinguish **kinematics** (positions, orientations, velocities, accelerations) from **kinetics** (forces and joint torques)
- Explain why raw independently triangulated 3D keypoints stretch and distort without **rigidification**
- Compute whole-body **Center of Mass (COM)** using anthropometric segment mass tables rather than unweighted keypoint means
- Derive joint angles cleanly in gravity-aligned anatomical planes (sagittal, frontal, transverse)

## From Raw 3D Keypoints to Rigid Anatomical Segments

In raw triangulation, every anatomical keypoint is reconstructed independently on every frame—there is no geometric constraint enforcing that your thigh stays the same length from frame `t` to frame `t+1`, which is why raw skeletons can *"explode and wibble and wobble"* (`JKN0nhn5-s8 @ 00:42:26`).

FreeMoCap's biomechanical post-processing pipeline (`GZl0apGwnxY @ 00:53:27`) turns noisy raw trajectories into physically coherent mechanics through:
1. **Gap filling** short occlusion dropouts
2. **Non-causal Butterworth filtering** to suppress high-frequency jitter without time-shifting peaks
3. **Rigidification**—fixing inter-joint segment distances to stable subject-specific lengths across the recording
4. **Anatomical frame & joint angle extraction** (e.g., sagittal hip flexion/extension, knee flexion/extension, ankle dorsiflexion/plantarflexion)

## Computing Whole-Body Center of Mass (Winter Anthropometry)

> *"You can define the task of balance using these hyper-simplified models of the body which take the entire complexity of a human person and boil it down to a singular point mass."* (`T2CxbB5DrAs @ 01:21:36`)

To compute whole-body COM from a 3D skeleton (`-BW9weOyG4A @ 01:13:16`):
1. Define rigid body segments (head, trunk/pelvis, upper arms, forearms, hands, thighs, shanks, feet) from proximal and distal joint centers.
2. Locate each segment's local COM along the segment vector using physiological ratios (e.g., David Winter's anthropometric tables, `Winter 1995 / 2009`).
3. Take the **mass-weighted sum** of all segment COMs:

$$\mathbf{r}_{\text{COM}}(t) = \sum_{i=1}^{N} w_i \, \mathbf{r}_i(t), \quad \sum_{i=1}^{N} w_i = 1$$

**Never** average raw keypoints equally: a detector with 21 hand landmarks or 468 face landmarks would pull an unweighted mean straight into the hands and face!

## Prerequisites

- Completed [3210 - Biomechanics Overview](./3210-biomechanics-overview.md)

## Deliverable

**Notebook + Bot Chat:** Load a FreeMoCap recording in Python, verify segment-length stability before and after filtering/rigidification, compute Winter-weighted whole-body COM, and plot sagittal knee and hip angles over time.

## Primary Sources & Recommended Watching

- [Exploratory Analysis of FreeMoCap Kinematic Data — Winter COM & Differentiation](https://www.youtube.com/watch?v=-BW9weOyG4A&t=4396s) (`01:13:16`, `01:21:58`)
- [HMN25-02 — Condensing the Body to a Point Mass](https://www.youtube.com/watch?v=T2CxbB5DrAs&t=4896s) (`01:21:36`)
- [2025-08-07 Livestream — Gap-Fill, Butterworth, Rigidification & Winter COM](https://www.youtube.com/watch?v=GZl0apGwnxY&t=3207s) (`00:53:27`)
- [2021 Planning — Why Independently Tracked 3D Keypoints Distort](https://www.youtube.com/watch?v=JKN0nhn5-s8&t=2546s) (`00:42:26`)

## Next Steps

Continue to [3212 - Posture, COM, and Base of Support](./3212-posture-com.md).
