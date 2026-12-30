---
title: "3321 - Exporting to Game Engines"
module_id: "3321"
level: 3320
track: art/gamedev
---

# 3321 - Exporting Mocap Clips for Game Engines

```{note}
Game engines demand clean baked keyframes, exact scale/axis conversions, seamless walk/run loop endpoints, and explicit root-motion decisions.
```

## Learning Objectives

- Convert cleanly between Blender's **Right-Handed Z-Up (meters)** convention and target engine axes (Godot/Unity `Y-Up`, Unreal `Z-Up centimeters`)
- Decide between **in-place** locomotion clips and **root-motion** clips driven by ground-projected pelvis motion
- Trim and blend loop boundaries cleanly (matching foot-contact phase at start and end frames)

## Export Checklist Before Leaving Blender

1. **Bake all constraints** onto the export armature so the engine receives pure bone rotation/translation curves.
2. **Choose in-place vs. root motion:** For responsive arcade movement, lock horizontal `X/Y` root displacement to zero and let engine physics drive movement; for weight-heavy realistic locomotion, project horizontal hip motion cleanly onto the `Root` bone on `Z = 0`.
3. **Match clip loop endpoints:** Trim cyclic walk/idle clips from one heel-strike to the next matching heel-strike so state-machine loops never pop.

## Next Steps

Continue to [3322 - Godot Integration](./3322-godot-integration.md).
