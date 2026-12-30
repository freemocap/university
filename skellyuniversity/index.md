---
title: FreeMoCap Curriculum
---

# FreeMoCap University Curriculum

Welcome to **FreeMoCap University**—the open-source curriculum for learning markerless 3D motion capture, movement science, and the FreeMoCap v2 software ecosystem.

```{note}
Grounded in Jon Matthis's *Neural Control of Real-World Human Movement* (HMN24/HMN25) courses, Aaron T. Cherian's Qualisys validation dissertation, and FreeMoCap v2 engineering deep dives—every module includes clickable timestamped links back to primary lectures and walkthroughs.
```

## Curriculum Structure

### 🟢 1000 Level: Intro Beginner
Get started from zero experience to your first 3D Blender skeleton:
- **1000** — What is (Free) MoCap? *(Universal Design, ethics, commodity webcams)*
- **1001** — Baby's First Skeleton *(single-camera 2D tracking & human single-frame test)*
- **1002** — Calibration *(rigid matte ChArUco boards, millimeter scale, `reprojection_error_px`)*
- **1003** — Multi-Camera Recording and Processing *(3+ camera geometry, direct USB ports)*
- **1004** — Exploring Data Output and Blender Visualization *(Parquet SSOT, Blender terminus)*

[Start the Intro Level →](./modules/1000-intro/1000-overview.md)

---

### 🔵 2000 Level: Optimization & Troubleshooting
Master the causal chain of mocap accuracy:
- **2000** — Overview
- **2001** — Mocap Technicals Overview *(real-time vs. post-hoc, computation over inference)*
- **2002** — Calibration Theory & Practice *(intrinsics/extrinsics, ground plane, `< 1.0 px`)*
- **2003** — Mocap Environment Optimization *(luminance-127 exposure, portrait arcs, treadmill sagittal view)*
- **2004** — Data Output Details *(Parquet SSOT, filter-before-`np.diff`, Winter COM)*
- **2005** — Blender Output Details *(camera-overlay verification, multi-format export)*

[Start the Optimization Level →](./modules/2000-optimization/2000-overview.md)

---

### 🟣 3000 Level: Specialization Tracks

- **🔧 [3100 - Technology Track](./modules/3000-specialization/3100-technology/3100-tech-overview.md):** Fractal polyrepo pantheon — **SkellyCam 2.0**, **SkellyTracker**, **SkellyForge**, **SkellyBlender**, and **FreeMoCap Core v2** (typed data-flow graphs, self-describing transport, Parquet SSOT, Whiteboard Defense).
- **🔬 [3200 - Science Track](./modules/3000-specialization/3200-science/3200-science-overview.md):** Epistemology, SI metrology, **3210 Biomechanics** (COM/BOS, jumping state spaces, gait + Qualisys validation), and **3220 Neuroscience** (neuromotor hierarchy & spinal CPGs, active eye tracking, rough-terrain optic flow, predictive brains & autonomic regulation).
- **🎨 [3300 - Art Track](./modules/3000-specialization/3300-art/3300-art-overview.md):** **3310 Animation** (Blender cleanup, rigging, retargeting, production polish) and **3320 Game Dev** (Godot `glTF`, Unreal/Unity, live WebSocket streaming).

## Interactive Curriculum Map

[View Interactive Curriculum Map →](./curriculum-map.md)

## Resources

- [FreeMoCap Documentation Hub](https://docs.freemocap.org/)
- [FreeMoCap GitHub](https://github.com/freemocap)
- [FreeMoCap Foundation](https://freemocap.org/)
- [HumanMovementNeuroscience GitHub](https://github.com/HumanMovementNeuroscience)
