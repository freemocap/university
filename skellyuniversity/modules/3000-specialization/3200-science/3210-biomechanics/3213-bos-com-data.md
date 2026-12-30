---
title: "3213 - BOS/COM Data"
module_id: "3213"
level: 3210
track: science/biomechanics
---

# 3213 - BOS/COM Data

```{note}
Record yourself performing constrained balance tasks (two-leg stance, single-leg stance, eyes open vs. eyes closed), verify world alignment via physical invariants, and measure subtle postural sway honestly.
```

## Learning Objectives

- Capture clean, gravity-aligned FreeMoCap recordings of standing balance and weight-shift transitions
- Use **COM projection inside the single-leg BOS** as an empirical sanity check on ground-plane orientation
- Measure postural sway metrics (95% confidence ellipse area, COM path length, sway velocity)
- Account for tracker-specific quiet-standing jitter discovered in Aaron Cherian's mCTSIB validation

## Experimental Protocol Ideas

Record 30–60 second trials across progressively constrained balance conditions:
1. **Two-leg quiet stance** (eyes open vs. eyes closed)
2. **Weight shift → single-leg stance** (watch the COM shift horizontally over the stance foot *before* the swing foot lifts off!)
3. **Optional mCTSIB challenge:** Eyes open vs. eyes closed on a firm floor vs. a compliant foam pad (ensure a safe clear area around you)

## Critical Validation Insight for Quiet-Standing Sway (`qCC9H3csFxk`)

Quiet standing produces tiny millimeter-scale sway—meaning **2D detector noise can easily drown out true biological sway** if you aren't careful! In Aaron Cherian's 60-second mCTSIB validation against Qualisys (`qCC9H3csFxk @ 00:34:03`, `00:38:30`):

- **MediaPipe** preserved true increases in COM path length across harder balance conditions (matching Qualisys sensitivity) thanks to its built-in temporal One-Euro smoothing.
- **Unsmoothed RTMPose**, despite being more accurate in dynamic walking, exhibited frame-to-frame 2D keypoint jitter that inflated quiet-standing COM path length and velocity—even while its **95% sway ellipse area** still agreed with Qualisys!

**Practical takeaway:** For quiet-standing balance analyses, always inspect raw vs. low-pass-filtered COM trajectories and report both **95% ellipse area** (robust to high-frequency jitter) and **filtered path length**.

## Physical Sanity Check on Your Orientation

Plot the top-down `(X, Y)` ground projection of your left foot, right foot, and whole-body COM during single-leg standing (`-BW9weOyG4A @ 01:13:16`). If your projected COM floats outside your stance foot even while you are visibly standing still, your recording is still tilted in Camera 0 space rather than aligned to gravity!

## Prerequisites

- Completed [3212 - Posture, COM, and Base of Support](./3212-posture-com.md)
- Ground-plane calibrated multi-camera FreeMoCap setup (bright room, contrasting socks/legs against the floor so ankles and feet stay unoccluded, `ezeMpNFrZ4c @ 01:04:15`)

## Deliverable

**Self-recording + Analysis Notebook:**
- Multi-camera FreeMoCap recording of yourself performing two-leg and single-leg balance (and/or eyes-open vs. eyes-closed sway)
- Top-down `(X, Y)` plot of your feet (BOS) and whole-body COM trajectory confirming physical alignment
- Comparison of sway area and filtered COM path length across conditions

## Primary Sources & Recommended Watching

- [Aaron Cherian Validation Dissertation — mCTSIB Balance & Quiet-Standing Jitter](https://www.youtube.com/watch?v=qCC9H3csFxk&t=2043s) (`00:34:03`, `00:38:30`)
- [HMN25-03 — Exposing Knees & Contrasting Legs/Socks for Balance Capture](https://www.youtube.com/watch?v=ezeMpNFrZ4c&t=3855s) (`01:04:15`)
- [Exploratory Kinematic Analysis — Single-Leg COM-in-BOS Alignment Check](https://www.youtube.com/watch?v=-BW9weOyG4A&t=4396s) (`01:13:16`)

## Next Steps

Continue to [3214 - Jumping Data](./3214-jumping-data.md).
