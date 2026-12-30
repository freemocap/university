---
title: "3312 - Character Rigging"
module_id: "3312"
level: 3310
track: art/animation
---

# 3312 - Character Rigging for FreeMoCap

```{note}
Prepare clean humanoid and stylized character rigs in Blender (Rigify, Mixamo, VRM) so FreeMoCap skeletal rotations transfer smoothly without shoulder collapse or knee flips.
```

## Learning Objectives

- Align character rest poses (T-pose / A-pose), bone roll axes, and root height cleanly
- Understand why limb-proportion mismatches between actor and stylized character affect root motion and ground contact
- Configure clean FK/IK switching so artists can override hand/foot contacts after retargeting

## Rig Readiness Checklist

- **Clean world scale & transforms:** Apply `Ctrl+A` (Scale & Rotation) on meshes and armatures in SI meters before retargeting.
- **Consistent bone hierarchy & pole vectors:** Verify elbow and knee pole targets point naturally backward/forward so IK chains never snap abruptly during full extension.
- **Root-motion separation:** Keep a dedicated ground-projected `Root` bone below the pelvis (`Hips`) for clean walking loops and game-engine locomotion.

## Next Steps

Continue to [3313 - Retargeting](./3313-retargeting.md).
