---
title: "3212 - Posture, COM, and Base of Support"
module_id: "3212"
level: 3210
track: science/biomechanics
---

# 3212 - Posture, COM, and Base of Support

```{note}
Why standing still is actually an active, continuous control problem—modeled as an unstable inverted pendulum whose Center of Mass must stay over a push-only Base of Support.
```

## Learning Objectives

- Explain upright human standing as a passively unstable **inverted pendulum**
- Define the **Base of Support (BOS)** and explain why unanchored ground contact can only *push*, never *pull*
- Explain why the nervous system controls COM **without** having a dedicated COM sensor
- Understand why constraining a motor task (e.g., single-leg stance) makes balance behavior easier to interpret scientifically

## The Inverted Pendulum & Push-Only Ground Contact

Standing upright looks effortless, yet mechanically a human is a tall **passively unstable inverted pendulum** balanced atop small feet (`iROSFpum15A @ 00:50:45`, `ezeMpNFrZ4c @ 00:17:16`).

- **Base of Support (BOS):** The convex polygon on the floor enclosing all ground-contact points (both feet during quiet stance, one foot during single-leg stance, or feet + cane/wall when touching an external support).
- **The push-only rule (`iROSFpum15A @ 00:28:56`):** Because your feet (or hands in a handstand) are not bolted to the floor, ground reaction forces can **only push** on your body. If the vertical projection of your Center of Mass drifts outside the BOS boundary, gravity creates an unrecoverable tipping torque—you cannot pull yourself back without doing something dramatic like **taking a step** to relocate the BOS under the falling COM.

## No Dedicated "COM Detector" in the Nervous System

Crucially, **humans do not have a Center of Mass organ** (`iROSFpum15A @ 01:12:56`). Instead, the nervous system continuously fuses:
- **Vestibular** sensing (head linear acceleration and angular rotation in the inner ear)
- **Proprioception** (muscle spindles, Golgi tendon organs, joint angle and foot-sole pressure receptors)
- **Vision** (retinal slip / optic flow relative to the stationary world)

That multi-sensory fusion is exactly what clinical balance protocols like the **Modified Clinical Test of Sensory Interaction on Balance (mCTSIB)** probe by systematically removing vision (eyes closed) and degrading foot proprioception (standing on foam).

## Harder Tasks Constrain Redundant Degrees of Freedom

In quiet two-leg standing, a healthy person has a huge BOS and enormous redundancy—many subtle postures all succeed equally well. Making the task harder (**single-leg stance**, tandem stance, eyes closed on foam) shrinks the BOS, constrains redundant degrees of freedom, and sharpens behavioral predictions—making the neural control strategy far easier to read from kinematic data (`hCSj2z25rJ8 @ 01:22:10`).

## Prerequisites

- Completed [3211 - Kinematics, Joint Angles, and Center of Mass](./3211-kinematics.md)

## Deliverable

**Diagram + Bot Chat:** Sketch the inverted-pendulum COM/BOS relationship for two-leg vs. single-leg stance, explain why ground contact is push-only, and predict how COM sway area and path length should shift across the four mCTSIB conditions (firm/foam × eyes open/closed).

## Primary Sources & Recommended Watching

- [HMN24-03 — Intro to Balance (COM Proxy, Push-Only Contact, Inverted Pendulum, No COM Sensor)](https://www.youtube.com/watch?v=iROSFpum15A&t=1333s) (`00:22:13`, `00:28:56`, `00:50:45`, `01:12:56`)
- [HMN25-03 — Standing Posture as Inverted Pendulum](https://www.youtube.com/watch?v=ezeMpNFrZ4c&t=1036s) (`00:17:16`)
- [HMN25-04 — Why Harder Tasks Are Easier to Interpret](https://www.youtube.com/watch?v=hCSj2z25rJ8&t=4930s) (`01:22:10`)

## Next Steps

Put theory into empirical practice in [3213 - BOS/COM Data](./3213-bos-com-data.md).
