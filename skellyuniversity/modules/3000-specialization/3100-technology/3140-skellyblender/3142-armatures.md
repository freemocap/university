---
title: "3142 - Armatures"
module_id: "3142"
level: 3140
track: technology
---

# 3142 - Armatures, Bones & Coordinate Alignment in Blender

```{note}
Map FreeMoCap's 3D landmarks and segment quaternions onto Blender armatures, preserve anatomical bone orientations, and verify world-origin alignment (`4×4` ground transforms).
```

## Learning Objectives

- Distinguish raw point-cloud empties (scientific inspection) from constrained hierarchical **Armatures** (animation & retargeting)
- Apply `4×4` world-origin alignment transforms cleanly when inspecting unaligned or ground-plane-aligned sessions (`-BW9weOyG4A @ 01:01:14`)
- Preserve consistent bone roll, rest-pose hierarchy, and constraint stability for downstream character retargeting

## From 3D Landmarks to Clean Armatures

- **Point-cloud empties:** Directly visualize every triangulated landmark and the Winter-weighted Center of Mass without introducing IK/constraint bias—ideal for scientific verification against calibrated camera planes.
- **Hierarchical armatures:** Drive bone heads, tails, and local segment rotations from FreeMoCap's rigidified segments and quaternions stored in v2 Parquet outputs, allowing smooth baking onto standard rigs (Rigify, Mixamo, VRM humanoid skeletons).

## Next Steps

Continue to [3143 - Export Pipelines](./3143-export-pipelines.md).
