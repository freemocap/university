---
title: "3130 - SkellyForge Overview"
module_id: "3130"
level: 3130
track: technology
---

# 3130 - SkellyForge: 3D Geometry, Generic Skeletons & Biomechanics

```{note}
SkellyForge owns all truth-preserving 3D computational geometry in FreeMoCap—calibration, triangulation, anatomical landmark definitions, filtering, rigidification, and biomechanical outputs—without ever importing Core or SkellyTracker.
```

## Learning Objectives

- Understand SkellyForge's standalone boundary and why v2 cleanly separated 3D geometry from Core and the Blender add-on
- Distinguish **data-agnostic signal cleaning** from **data-aware anatomical modeling**
- Explain FreeMoCap's core mathematical stance: **deterministic computation over learned hallucination**

## Why SkellyForge Was Refactored for Standalone Use

In FreeMoCap v1, SkellyForge had limited standalone utility because data splitting/exporting lived in Core (`WoqeG2nS8UM @ 00:18:50`) and kinematic calculations bled into the Blender add-on (`eVjpWXhVy-c @ 00:56:31`). In FreeMoCap v2, **SkellyForge** owns the entire deterministic 3D pipeline end-to-end:
- Camera calibration & bundle adjustment (independent of unmaintained `aniposelib`)
- Multi-view 3D triangulation & reprojection-error diagnostics
- Generic skeleton definitions (anatomical landmarks in segment local frames)
- Gap-filling, Butterworth filtering, rigidification, and Winter-anthropometry biomechanics

## Sub-Track Modules

- [3131 - Multi-View Triangulation & Reprojection Verification](./3131-triangulation.md)
- [3132 - Filtering, Rigidification & Stage Observability](./3132-filtering.md)
- [3133 - Skeleton Definitions & Configuration](./3133-configuration.md)

## Next Steps

Begin with [3131 - Triangulation](./3131-triangulation.md).
