---
title: "3313 - Retargeting"
module_id: "3313"
level: 3310
track: art/animation
---

# 3313 - Skeleton Retargeting Onto Custom Characters

```{note}
Transfer motion from an imported FreeMoCap armature onto any custom rigged character—handling proportion scaling, rest-pose offsets, and clean animation baking.
```

## Learning Objectives

- Map FreeMoCap source bones onto target character bones (Rigify, Mixamo, VRM, or custom rigs)
- Scale pelvis/root translation proportionally when actor height differs from character height
- Bake retargeted motion into standalone actions ready for NLA layering or export

## Retargeting Pitfalls & Fixes

- **Rest-pose mismatch:** Always match source and target poses on frame 0 before binding rotation constraints, or arms and wrists will twist continuously.
- **Pelvis height scaling:** If a 1.8 m actor drives a 0.9 m stylized character, scale hip translation by leg-length ratio (`target_leg / actor_leg`) so feet still meet the floor instead of skating mid-air.
- **Bake cleanly before exporting:** Game engines ignore Blender-specific rigging constraints; always bake visual keying (`Pose → Animation → Bake Action` with *Clear Constraints* on a duplicate rig) before exporting.

## Next Steps

Continue to [3314 - Production Workflows](./3314-production-workflows.md).
