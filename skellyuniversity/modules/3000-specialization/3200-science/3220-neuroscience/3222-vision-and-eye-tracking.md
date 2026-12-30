---
title: "3222 - Active Vision, Eye Tracking & Task Dynamics"
module_id: "3222"
level: 3220
track: science/neuroscience
---

# 3222 - Active Vision, Eye Tracking & Task Dynamics

```{note}
Why human eyes are active information-foraging organs rather than passive cameras—covering foveated cortex, the vestibulo-ocular reflex, deterministic eye tracking, and Mary Hayhoe's task-dynamics framework.
```

## Learning Objectives

- Explain why foveated vision makes eye tracking a direct readout of what task-critical information the nervous system is actively seeking
- Describe how the **vestibulo-ocular reflex (VOR)** prevents retinal motion blur during natural head movement
- Apply **Mary Hayhoe's task-dynamics** approach to make noisy real-world behavioral data interpretable
- Understand why classical deterministic computer vision can be preferable to stochastic ML inside sensitive eye-tracking pipelines

## The Fovea & Active Information Gathering

Human eyes do not capture uniform high-resolution frames like a webcam. Roughly **half of human primary visual cortex** is devoted to the tiny high-acuity **fovea** at the center of gaze (`t6IwA1P6gYY @ 01:01:33`). Because you must physically point your eyes to see detail, eye tracking provides more than a geometric vector—it gives a direct behavioral readout of *where in the environment the central nervous system decided it needed information next*.

## Why the Vestibulo-Ocular Reflex (VOR) Exists

Retinal opsin photochemistry takes tens of milliseconds to transduce incoming light (`TQuf8NJgkkA @ 00:47:25`). If your eyeballs jiggled passively every time your head bounced during walking, the world would smear into unusable motion blur. The ancient **vestibulo-ocular reflex (VOR)** forms an ultra-fast feedback loop connecting inner-ear vestibular sensors (head rotation and linear acceleration) straight to extraocular muscles, counter-rotating the eyes opposite head motion to lock gaze stably onto targets.

## Mary Hayhoe's Task-Dynamics Framework

Record someone making a sandwich or walking down a street without context, and their eye and body trajectories look chaotic. Following **Mary Hayhoe's task-dynamics approach** (`t6IwA1P6gYY @ 00:42:40`):

> Ask: *What task is the organism actually trying to solve, and what defines success or failure on that task?*

The moment you align gaze and kinematics to task sub-goals (locate mug → guide grasp → monitor pour height), seemingly noisy real-world behavior snaps into crisp, lawful patterns.

## Deterministic CV vs. Stochastic ML in Eye Tracking

Just as in FreeMoCap's 3D pipeline, whenever a core tracking algorithm relies on black-box machine learning, it introduces inherent stochasticity (`TQuf8NJgkkA @ 00:23:15`). Understanding classical, transparent computer vision (pupil ellipse fitting, glint geometry, explicit calibration) lets researchers audit exactly *when* and *why* a tracker succeeds or fails.

## Prerequisites

- Completed [3221 - Sensory-Motor Hierarchy & the Perception-Action Cycle](./3221-sensory-motor.md)

## Deliverable

**Task-Dynamics Analysis + Bot Chat:** Pick an everyday natural action (making coffee, catching a ball, stepping over clutter). Decompose it into task sub-goals, predict where gaze fixations must occur *before* each hand or foot action, and explain how you would synchronize eye tracking with FreeMoCap's multi-camera skeleton (`STdTP3u3E28 @ 00:57:22` soft camera-group sync).

## Primary Sources & Recommended Watching

- [HMN24-05 — Intro to Eye Tracking (Deterministic CV & Vestibulo-Ocular Reflex)](https://www.youtube.com/watch?v=TQuf8NJgkkA&t=1395s) (`00:23:15`, `00:47:25`)
- [HMN24-06 — Intro to Eyeballs (Hayhoe Task Dynamics & Foveated Visual Cortex)](https://www.youtube.com/watch?v=t6IwA1P6gYY&t=2560s) (`00:42:40`, `01:01:33`)

## Next Steps

Continue to [3223 - Rough-Terrain Locomotion & Retinal Optic Flow](./3223-locomotion-and-optic-flow.md).
