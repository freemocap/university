---
title: "3131 - Triangulation"
module_id: "3131"
level: 3130
track: technology
---

# 3131 - Multi-View Triangulation & Geometric Outlier Rejection

```{note}
Turn calibrated 2D rays into metric 3D coordinates using projective geometry—rejecting corrupted 2D views via reprojection error instead of unreliable neural-network confidence scores.
```

## Learning Objectives

- Formulate multi-view linear triangulation (DLT / SVD) from calibrated camera projection matrices
- Explain why narrow inter-camera angles amplify 2D pixel noise into large 3D depth error
- Implement geometric outlier rejection via **3D→2D reprojection error**
- Understand how candidate triangulation permutations catch shuffled USB camera IDs

## Computation Over Inference (`eVjpWXhVy-c @ 00:47:03`)

Given a 2D pixel observation `(u_i, v_i)` in camera `i` with solved projection matrix `P_i = K_i [R_i | t_i]`, each view defines a 3D ray through the capture volume. Intersecting rays from `>= 2` views via Direct Linear Transform (DLT / SVD) yields the 3D point `X` minimizing algebraic error—a **purely deterministic, truth-preserving calculation** with zero learned motion hallucination.

## Why Reprojection Error Beats 2D Confidence (`8G7x-bu2v9c @ 00:39:34`, `FryuMnOwOvU @ 00:42:41`)

Projecting a triangulated 3D point `X` back through every camera matrix `P_i` produces predicted pixels `(û_i, v̂_i)`. The pixel distance `||(u_i, v_i) - (û_i, v̂_i)||` is the **reprojection error**:
- If 3 cameras agree tightly and 1 camera hallucinated a wrist onto the background (even with `0.95` neural confidence!), the outlier camera immediately stands out with huge reprojection error and can be excluded cleanly.
- The same geometric check rescues reboot-shuffled USB cameras by testing candidate camera-to-calibration permutations and picking the lowest-reprojection-error match (`kkj2Ba7TcHY @ 00:28:41`).

## Next Steps

Continue to [3132 - Filtering & Rigidification](./3132-filtering.md).
