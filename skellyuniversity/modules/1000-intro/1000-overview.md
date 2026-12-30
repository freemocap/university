---
title: "1000 - What is (Free) MoCap?"
module_id: "1000"
level: 1000
track: intro
---

# 1000 - Overview: What is (Free) MoCap?

```{note}
This module introduces motion capture, why FreeMoCap exists, and the open-science philosophy behind measuring human movement with ordinary cameras.
```

## Learning Objectives

- Explain what motion capture is and how markerless optical mocap differs from traditional marker-based labs
- Understand FreeMoCap's Universal Design mission (serving both research scientists and 13-year-old indie creators)
- Distinguish between scientific measurement ethics and artistic animation workflows
- Recognize why FreeMoCap standardizes on commodity RGB webcams and transparent, truth-preserving computation

## What Is Motion Capture?

> *"Life is movement, and the ability to move one's body comfortably through the world is central to an individual's experience and quality of life."*

Motion capture (mocap) turns physical movement into 3D numerical trajectories over time. Historically, research-grade optical motion capture required dedicated rooms costing **`$100,000–$250,000+`**, specialized infrared cameras, reflective markers glued to a participant's skin, and proprietary black-box software. Because of that barrier, almost all published human movement science happened inside tethered labs—and indie artists were left cobbling together discontinued depth sensors.

**FreeMoCap** (the flagship project of the 501(c)(3) non-profit **FreeMoCap Foundation**) flips that equation: it provides **free, open-source (AGPL), markerless 3D motion capture** capable of research-grade measurements using ordinary USB webcams—demonstrated against a `~$250,000` Qualisys optical system using six `$20` webcams (`$120` total hardware).

## The Core Tension & Covert Education

FreeMoCap deliberately refuses to split into a "toy version for beginners" and a "serious version for labs." Its **Universal Design** goal is to serve both:

1. **Research-grade empirical measurement:** transparent, reproducible 3D kinematics grounded in SI units (`mm` / `m`, `s`) where every step from camera pixels to 3D coordinates is inspectable.
2. **Radical accessibility:** usable by a 13-year-old animator, dancer, student, or clinician with ordinary hardware and no outside technical support.

Unlike commercial vendors whose business model relies on hiding how the software works behind a black box, FreeMoCap practices **covert education**: using the tool exposes the real mechanics of cameras, calibration, computer vision, and biomechanics from top to bottom.

## One Honest Pipeline, Two Ethical Workflows

FreeMoCap serves two major communities whose downstream workflows differ ethically:

- **Scientists & clinicians (research use only):** Bound by measurement ethics—you may inspect, filter transparently, and report uncertainty, but you must **never** hand-move a tracked joint to make a plot look prettier. *(Note: FreeMoCap is a non-clinical research and artistic tool, not FDA-cleared for medical diagnosis or treatment.)*
- **Animators & game developers:** Routinely exaggerate, clean up, and retarget motion in Blender or game engines to serve storytelling and feel.

By keeping core measurement strictly **truth-preserving** (isolating machine learning to visually verifiable 2D detection, followed by deterministic multi-view geometry) and delegating artistic stylization downstream to Blender, one transparent pipeline serves both worlds cleanly.

## Why Commodity RGB Webcams?

FreeMoCap intentionally builds around standard UVC RGB webcams (*"beautiful little cheapo cameras that turn light into a square of voltages 30 times per second"*) rather than proprietary depth/LiDAR sensors like Kinect or Intel RealSense. Vendors routinely discontinue specialized depth hardware; generic RGB cameras are ubiquitous and future-proof.

## Primary Sources & Recommended Watching

- [This is FreeMoCap (2022 Manifesto)](https://www.youtube.com/watch?v=WW_WpMcbzns&t=38s) — Dual-audience mission (`00:00:38`, `00:01:49`)
- [2026 State of the Skelly Address](https://www.youtube.com/watch?v=VJrwao11HwA&t=39s) — 501(c)(3) mission, sustainability (*"knowledge is free, labor is expensive"*), and v2 architecture (`00:00:39`, `00:11:24`, `01:02:56`)
- [VFX Futures Podcast — Transparent Pipelines vs. Black Boxes](https://www.youtube.com/watch?v=Bqt8ZC5C4h8&t=1565s) (`00:26:05`)
- [Planning & Roadmapping FreeMoCap — Scientist vs. Artist Ethics](https://www.youtube.com/watch?v=JKN0nhn5-s8&t=5643s) (`01:34:03`)

```{seealso}
- [FreeMoCap Documentation](https://docs.freemocap.org/)
- [FreeMoCap GitHub](https://github.com/freemocap/freemocap)
- [FreeMoCap Foundation](https://freemocap.org/)
```

## Prerequisites

None — this is the entry point to the curriculum!

## Next Steps

Proceed to [1001 - Baby's First Skeleton](./1001-single-camera.md) to capture your first 2D skeleton with a single camera.
