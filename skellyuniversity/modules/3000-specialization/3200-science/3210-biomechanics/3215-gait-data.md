---
title: "3215 - Gait Data"
module_id: "3215"
level: 3210
track: science/biomechanics
---

# 3215 - Gait Data

```{note}
Capture and analyze human walking (treadmill or overground), applying camera-geometry lessons and interpreting your gait kinematics against Aaron Cherian's Qualisys validation dissertation.
```

## Learning Objectives

- Position multi-camera rigs cleanly for treadmill or overground gait (including a dedicated **sagittal** side view)
- Extract standard gait cycle kinematics (sagittal hip, knee, and ankle angles; heel-strike / toe-off cadence)
- Evaluate your results honestly against **Aaron Cherian's Qualisys validation benchmarks** (`qCC9H3csFxk`)
- Understand modular tracker splicing (e.g., **DeepLabCut + RTMPose**) for non-standard or prosthetic anatomy

## Empirical Validation Benchmarks (Aaron T. Cherian's Dissertation)

In Aaron Cherian's validation dissertation (`qCC9H3csFxk`), six healthy adults walked up to a light jog on a treadmill while recorded simultaneously by **six `$20` FreeMoCap webcams (`$120` total)** and a **`~$250,000` Qualisys** marker-based optical lab:

| Metric | FreeMoCap vs. Qualisys Benchmark (`qCC9H3csFxk`) | Practical Interpretation |
| --- | --- | --- |
| **Lower-limb 3D joint position RMSE** | **`< 30 mm`** (largest at hip; RTMPose lowest error) | Within published 15–50 mm markerless range and comparable to marker-based soft-tissue error (`20–30 mm` vs. biplanar videoradiography) |
| **Sagittal joint angles (hip, knee, ankle)** | **`2°–5°` RMSE** (ViTPose ankle up to `~6°` at top speed) | Within McGinley's clinically acceptable `< 5°` threshold |
| **Spatiotemporal agreement (ICC)** | **Excellent** overall; good-to-moderate at fastest jog | `30 fps` webcams impose a **`33 ms`** temporal resolution floor |
| **Tracker-specific caveats** | MediaPipe: One-Euro transition error at peak hip/knee excursion; ViTPose: `2%–4%` larger scale bias + vertical ankle/toe error | Always document which 2D tracker and filter produced your gait waveforms |

## Practical Gait Capture & Foot-Contact Pitfalls

1. **Always include a clear sagittal (side) view (`O2f5M6oEzQc @ 00:57:04`):** Placing all treadmill cameras front-on causes heel trajectory hiccups during rear swing. Pair a sagittal side camera with oblique/rear angles, and keep the subject's head above the treadmill console in view.
2. **Don't rely blindly on naive foot-height thresholds (`GZl0apGwnxY @ 00:30:21`):** A simple `0–2 cm` vertical threshold for heel-strike/stance detection wobbles when legs cross over in 2D views—prefer velocity/kinematic gait-event criteria (e.g., heel/toe relative velocity or Zeni's coordinate method) checked visually against video.
3. **Prosthetics & custom anatomies (`qCC9H3csFxk @ 00:41:41`, `00:46:01`):** Standard 2D models trained on able-bodied humans fail on prosthetic limbs. FreeMoCap's detector-agnostic pipeline allowed splicing a custom **DeepLabCut** transfemoral-prosthesis model onto full-body **RTMPose**, resolving `6.35 mm` length, `2.8°` ankle, and `3°` foot-progression changes in rank order—while honestly noting that hip-center errors still propagate from the adjacent spliced leg.

## Prerequisites

- Completed [3214 - Jumping Data](./3214-jumping-data.md)
- Ground-plane calibrated multi-camera setup with a clear sagittal camera view

## Deliverable

**Self-recording + Gait Kinematics Report:**
- Multi-camera FreeMoCap recording of treadmill or overground walking (at least 6–10 strides)
- Time-normalized gait-cycle plots (`0–100%` stride) of sagittal hip, knee, and ankle angles
- Brief audit reporting your camera frame rate (and resulting `ms` temporal ceiling), 2D tracker used, and calibration `reprojection_error_px`

## Primary Sources & Recommended Watching

- [Aaron Cherian Validation Dissertation (`qCC9H3csFxk`)](https://www.youtube.com/watch?v=qCC9H3csFxk&t=875s) — Protocol (`00:14:35`), `< 30 mm` RMSE (`00:17:05`), `2°–5°` angles (`00:19:43`), `33 ms` ceiling (`00:24:30`), Prosthetics splice (`00:41:41`), `$120` vs `$250k` (`00:49:57`)
- [In-Home Treadmill Review — Why Front-Only Cameras Cause Heel Hiccups](https://www.youtube.com/watch?v=O2f5M6oEzQc&t=3424s) (`00:57:04`)
- [2025-08-07 Livestream — Foot-Contact Threshold Pitfalls](https://www.youtube.com/watch?v=GZl0apGwnxY&t=1821s) (`00:30:21`)

## 🎉 Biomechanics Sub-Specialization Complete!

Congratulations on completing the **3210 Biomechanics** sub-track! Continue to [3220 - Neuroscience Overview](../3220-neuroscience/3220-neuroscience-overview.md) to connect these whole-body mechanics back to spinal CPGs, active vision, and predictive neural control.
