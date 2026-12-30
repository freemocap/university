---
title: "2000 - Optimization Overview"
module_id: "2000"
level: 2000
track: optimization
---

# 2000 - Optimizing and Troubleshooting Overview

```{note}
In Level 1000 you got a working 3D skeleton. Level 2000 teaches you **why** captures succeed or fail—and how to tighten your optical setup, calibration, data inspection, and Blender workflow to research-grade standards.
```

## Learning Objectives

- Understand the causal chain of error from photons hitting a cheap sensor to 3D joint angles
- Optimize your capture room, exposure, ChArUco calibration, and camera geometry systematically
- Diagnose synchronization drift, reprojection error, and coordinate-frame misalignment from actual diagnostics
- Prepare for the Level 3000 Specialization Tracks (Technology, Science, or Art)

## The Causal Order of Mocap Error

Whenever a 3D recording looks noisy, wobbly, or misaligned, inspect problems in **upstream-to-downstream causal order**—never start by cranking up smoothing filters to hide an upstream optical or calibration mistake:

1. **Lighting, exposure & contrast:** Motion blur and dark-on-dark clothing break 2D tracking before triangulation ever runs.
2. **USB bandwidth & frame synchronization:** Unsynced frames turn fast movement into phantom 3D spatial error because cameras see the limb at different instants in time.
3. **Calibration geometry (`reprojection_error_px` & ground plane):** Warped boards, wrong square sizes, shallow camera angles, or bumped tripods poison every 3D point.
4. **2D detector choice & occlusion:** Different pose models carry different noise and scale biases (see [2001 - Mocap Technicals](./2001-mocap-technicals.md)).
5. **Filtering & rigidification:** Non-causal Butterworth filtering and anatomical constraints clean true measurement noise *after* the upstream steps are solid.

## Level 2000 Modules

- [2001 - Mocap Technicals Overview](./2001-mocap-technicals.md)
- [2002 - Calibration Theory and Practice](./2002-calibration-theory.md)
- [2003 - Mocap Environment Optimization](./2003-environment-optimization.md)
- [2004 - Data Output Details](./2004-data-output-details.md)
- [2005 - Blender Output Details](./2005-blender-output.md)

## Prerequisites

- Completed [1000–1004 Intro Beginner Level](../1000-intro/1000-overview.md)

## Next Steps

Begin with [2001 - Mocap Technicals Overview](./2001-mocap-technicals.md).
