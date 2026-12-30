---
title: "3201 - Intro to Measurement"
module_id: "3201"
level: 3200
track: science
---

# 3201 - Intro to Measurement

```{note}
Before computing a single joint angle or p-value, understand epistemology, SI base units, truth-preserving chains, reference frames, and what FreeMoCap's empirical accuracy actually looks like against a `$250,000` lab.
```

## Learning Objectives

- Distinguish **epistemology** (our empirical models) from **metaphysics** (underlying reality)
- Build and audit a **truth-preserving epistemological chain** from raw pixels to 3D kinematics
- Ground measurements in **SI base units** (`m`, `kg`, `s`) and a gravity-aligned **inertial reference frame**
- Distinguish **accuracy vs. precision** (comparing cameras vs. IMUs) and understand realistic markerless error budgets

## Epistemology, Metaphysics & Truth-Preserving Chains

An essential gap separates **epistemology** (our knowledge and simplified scientific "cartoons" of the world) from **metaphysics** (what actually exists)—the two never fully touch (`F4FNNmuAq74 @ 00:28:43`). Science progresses by building models that become successively *less wrong*.

To trust a biomechanical result, every link in your measurement pipeline must form a **truth-preserving chain** (`T2CxbB5DrAs @ 00:11:13`):

1. **Physical transduction:** Photons reflect off a moving body into cheap (`$10–$20`) camera sensors at measured `time.perf_counter_ns()` timestamps.
2. **Metric calibration (SI grounding):** Proper science uses **SI base units**—meters (`m`), kilograms (`kg`), seconds (`s`)—and derived units (`N`, `J`), never inches or arbitrary pixel lengths (`T2CxbB5DrAs @ 00:44:20`). Measuring a rigid ChArUco board of known `58 mm` squares proves your rig recovers real physical lengths before measuring a human (`ezeMpNFrZ4c @ 00:48:09`).
3. **Visually verifiable 2D detection:** FreeMoCap isolates stochastic ML to 2D keypoint detection specifically because stick-figure overlays on raw video are *visually verifiable* (`hCSj2z25rJ8 @ 00:50:41`).
4. **Deterministic 3D geometry & inertial alignment:** Multi-view triangulation converts 2D rays into 3D coordinates, which must then be transformed from Camera 0's tilted pixel frame into a gravity-aligned **inertial reference frame** (`ezeMpNFrZ4c @ 01:18:27`).

## Accuracy vs. Precision & Realistic Error Budgets

- **IMUs:** High precision (kilohertz smoothness), lower positional accuracy (double-integration drift and magnetic distortion).
- **Optical cameras:** Lower frame-to-frame precision (small jitter), high positional accuracy (*"it jitters, but it jitters around the true answer"*, `UQFn6wpkUSE @ 03:00:52`).
- **Even "gold-standard" marker labs aren't zero-error:** Marker-based optical systems like Qualisys exhibit **`20–30 mm`** of soft-tissue and marker-placement error relative to biplanar videoradiography (`qCC9H3csFxk @ 01:13:21`).
- **FreeMoCap's empirical benchmark (`qCC9H3csFxk @ 00:17:05`, `00:19:43`, `00:49:57`):** Using six `$20` webcams (`$120` total) vs. a `~$250,000` Qualisys lab, Aaron Cherian's dissertation measured **`< 30 mm`** lower-limb gait position RMSE and **`2°–5°`** sagittal joint angle RMSE (within McGinley's clinically acceptable threshold), while reminding us that `30 fps` cameras impose a hard **`33 ms`** ceiling on resolving temporal timing differences (`00:24:30`).

## Prerequisites

- Completed [3200 - Science Track Overview](./3200-science-overview.md)

## Deliverable

**Bot chat:** Walk through the full truth-preserving chain of a FreeMoCap measurement—from photons to SI meters in an inertial frame—and explain why `30 fps` cameras cap temporal resolution at `33 ms`.

## Primary Sources & Recommended Watching

- [HMN25-01 — Epistemology vs. Metaphysics](https://www.youtube.com/watch?v=F4FNNmuAq74&t=1723s) (`00:28:43`)
- [HMN25-02 — Truth-Preserving Chains & SI Base Units](https://www.youtube.com/watch?v=T2CxbB5DrAs&t=673s) (`00:11:13`, `00:44:20`)
- [HMN25-03 — 58 mm ChArUco Confidence & Inertial Reference Frame](https://www.youtube.com/watch?v=ezeMpNFrZ4c&t=2889s) (`00:48:09`, `01:18:27`)
- [Aaron Cherian Validation Dissertation — Qualisys Reference vs. Biplanar Error & 33 ms Ceiling](https://www.youtube.com/watch?v=qCC9H3csFxk&t=1470s) (`00:24:30`, `01:13:21`)

## Next Steps

Continue to [3202 - Intro to Data Analysis](./3202-data-analysis.md).
