---
title: "3214 - Jumping Data"
module_id: "3214"
level: 3210
track: science/biomechanics
---

# 3214 - Jumping Data

```{note}
Capture phasic repeated jumping, verify your gravity calibration during ballistic flight, and map cyclic dynamics in a 3D **state space** (`position × velocity × acceleration`).
```

## Learning Objectives

- Capture dynamic vertical jumping with low manual exposure (avoiding motion blur at takeoff/landing)
- Check physical validity via **ballistic free-fall acceleration** (`a_z ≈ -9.81 m/s²` while airborne)
- Construct and interpret a **state-space representation** (`position` vs. `velocity` vs. `acceleration`) of phasic repeated jumping
- Spot ground-plane tilt or empty-frame tracking spikes before computing numerical derivatives

## Why Jumping Is a Superpower Teaching Task (`BNCl8gE09rY`)

Repeated vertical jumping (phasic jumping) connects high-school physics directly to real human motor control:

1. **Built-in physics ground truth:** The instant your toes leave the floor, you are a ballistic projectile acted on solely by gravity. During flight, vertical COM acceleration **must** plateau near **`-9.81 m/s²`** (and horizontal velocity stays nearly constant). If your airborne vertical acceleration drifts or tilts cleanly onto `X`/`Y`, you immediately caught a tilted ground plane or bad metric scale!
2. **Dynamic motion-blur stress test:** Jumping moves limbs far faster than quiet standing—making manual low exposure and bright lighting mandatory.
3. **State-space geometry (`BNCl8gE09rY @ 01:21:50`):** Instead of only plotting height `z(t)` vs. linear time, plot coupled dynamical variables—**vertical position `z`**, **vertical velocity `vz`**, and **vertical acceleration `az`**—against *each other*. Each point on the resulting loop represents the instantaneous mechanical **state** of your Center of Mass, revealing an invariant cyclic attractor across repeated jumps (countermovement dip → propulsive impulse → ballistic parabolic arc → landing absorption).

## Analysis Checklist

1. **Inspect 3D observability first (`BNCl8gE09rY @ 00:34:45`):** Trim any empty entry/exit frames before the subject enters the capture volume so tracking spikes don't corrupt filter boundaries.
2. **Smooth before differentiating:** Apply a zero-lag Butterworth low-pass filter to vertical COM position `z(t)` *before* computing `vz(t)` and `az(t)` (remember `30 fps` gives `dt ≈ 33.3 ms`; keep cutoff sensible for your sampling rate).
3. **Plot both views:**
   - Time-series stack (`z(t)`, `vz(t)`, `az(t)`) highlighting takeoff, apex (`vz = 0`), and landing.
   - 2D/3D **state-space loop** (`z` vs. `vz`, and `z × vz × az`) across 5–10 consecutive jumps.

## Prerequisites

- Completed [3213 - BOS/COM Data](./3213-bos-com-data.md)
- Calibrated multi-camera setup with generous vertical headroom in **portrait orientation** so your head and hands stay in frame at jump apex!

## Deliverable

**Self-recording + State-Space Analysis:**
- Multi-camera FreeMoCap recording of 5–10 consecutive countermovement/phasic jumps
- Filtered `z(t)`, `vz(t)`, `az(t)` plots with airborne `-9.81 m/s²` sanity check
- State-space trajectory plot (`z` vs. `vz` or 3D `z × vz × az`) with brief commentary on cycle-to-cycle repeatability

## Primary Sources & Recommended Watching

- [HMN25-05 — State Spaces, Phasic Jumping & Pipeline Observability](https://www.youtube.com/watch?v=BNCl8gE09rY&t=2085s) (`00:34:45`, `01:16:53`, `01:21:50`)
- [Exploratory Kinematic Analysis — Filtering Before Differentiation](https://www.youtube.com/watch?v=-BW9weOyG4A&t=4918s) (`01:21:58`)

## Next Steps

Continue to [3215 - Gait Data](./3215-gait-data.md).
