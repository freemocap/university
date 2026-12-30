---
title: "3223 - Rough-Terrain Locomotion & Retinal Optic Flow"
module_id: "3223"
level: 3220
track: science/neuroscience
---

# 3223 - Rough-Terrain Locomotion & Retinal Optic Flow

```{note}
Dive directly into Jon Matthis's natural-terrain locomotion research—explaining why walking humans look ~2 steps (a constant `1.5–2.0 s`) ahead, how head stabilization shapes retinal optic flow, and how this research birthed FreeMoCap.
```

## Learning Objectives

- Critique classical "floating eyeball" models of ecological optics by integrating gravity, inverted-pendulum momentum, and discrete footholds
- Explain why walkers look roughly **`N+2` steps** ahead—and why spatial lookahead collapses onto a **constant `1.5–2.0 s` temporal horizon** across terrains
- Describe how transforming eye-tracked video into fixation-centered **retinal coordinates** exposes optic-flow **divergence** and **curl** steering cues
- Trace how the practical frustrations of outdoor IMU/Vicon locomotion research motivated FreeMoCap's creation

## Beyond "Eyeballs Floating Through Space"

Classical ecological optics studied visual steering as smooth flow past a disembodied eye floating at constant height—leaving out gravity, footfalls, and inverted-pendulum physics (`jA1pHcHoIfs @ 00:16:29`). Real human walking is a controlled fall: you vault over your stance leg like an inverted pendulum, harnessing passive momentum instead of fighting gravity with raw muscle power.

Because push-off force and initial conditions for step `N+2` must be set *before* the preceding swing foot even strikes the ground, walkers must inspect upcoming footholds roughly **two to two-and-a-half steps ahead** during a critical pre-swing control phase (`jA1pHcHoIfs @ 00:38:12`).

## The Constant `1.5–2.0 Second` Temporal Lookahead Law

When researchers recorded walkers wearing mobile eye trackers and full-body motion capture across flat trails, medium rocks, and steep rocky boulder fields (`jA1pHcHoIfs @ 01:09:43`; Matthis et al., 2018):
- In **distance**, gaze shifted closer to the feet as terrain grew rougher (and walkers slowed down), clustering reliably on the **`N+2` foothold**.
- Yet when normalized by walking speed into **time**, gaze lookahead across *all* terrain complexities aligned right on top of each other at a **constant `1.5–2.0 seconds` ahead**—matching the window of visuomotor working memory and inverted-pendulum planning!

## Head Stabilization & Retinal Optic-Flow Curl

Whole-body gait mechanics actively damp sharp heel-strike shocks before they reach the skull, while the VOR keeps gaze locked onto an upcoming foothold (`jA1pHcHoIfs @ 01:20:10`). Transforming head-mounted video into **fixation-centered retinal coordinates** reveals structured optic-flow fields whose **divergence and curl singularities** immediately specify whether the walker's current velocity vector will pass to the left or right of the fixated foothold.

## Why This Research Created FreeMoCap

Traditional six-figure Vicon rooms only allow ~5 steps over projected floor cues—remaining *"pseudo-ecological"* (`jA1pHcHoIfs @ 00:54:03`)—while outdoor IMU suits and IR eye trackers required backpacks, Shade-3 welding shields, and fragile calibration workarounds. When 2020 COVID lockdowns closed physical labs, those exact frustrations sparked FreeMoCap: an accessible, open-source markerless tool built so anyone can measure real-world movement where it actually happens (`jufdG2_tPdQ @ 00:24:45`).

## Key Reading

- Matthis, J. S., Yates, J. L., & Hayhoe, M. M. (2018). *Gaze and the control of foot placement when walking in natural terrain.* Current Biology, 28(8), 1224–1233.

## Prerequisites

- Completed [3222 - Active Vision, Eye Tracking & Task Dynamics](./3222-vision-and-eye-tracking.md)

## Deliverable

**Synthesis & Experimental Design (Bot Chat):** Explain why spatial lookahead shrinks on rocky ground while temporal lookahead stays constant at `1.5–2.0 s`, and design a small FreeMoCap experiment testing how visual occlusion or step targets alter stride timing and COM velocity.

## Primary Sources & Recommended Watching

- [HMN24#08 — Visual Control of Foot Placement in Rough Terrain (`jA1pHcHoIfs`)](https://www.youtube.com/watch?v=jA1pHcHoIfs&t=989s) — Floating eyeballs (`00:16:29`), `N+2` push-off control (`00:38:12`), pseudo-ecological labs (`00:54:03`), constant `1.5–2.0 s` lookahead (`01:09:43`), retinal optic-flow curl (`01:20:10`)
- [3rd Year Tenure Review (`jufdG2_tPdQ`)](https://www.youtube.com/watch?v=jufdG2_tPdQ&t=1485s) (`00:03:52`, `00:24:45`)

## Next Steps

Continue to [3224 - Predictive Brains, Trauma & Autonomic Regulation](./3224-prediction-and-autonomic-regulation.md).
