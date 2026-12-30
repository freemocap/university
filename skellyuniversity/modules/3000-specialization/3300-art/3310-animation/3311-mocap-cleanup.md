---
title: "3311 - Mocap Cleanup"
module_id: "3311"
level: 3310
track: art/animation
---

# 3311 - Mocap Cleanup & Non-Destructive Layering

```{note}
Clean optical capture jitter, fix occlusion pops, and eliminate foot sliding in Blender's Graph Editor and NLA Editor without losing the natural weight of the live performance.
```

## Learning Objectives

- Distinguish upstream capture fixes (better lighting/calibration) from downstream animation cleanup
- Remove single-frame occlusion spikes and smooth F-curves selectively without turning motion "floaty"
- Use Blender's **NLA Editor** (additive override layers) to fix foot sliding, hand contacts, and silhouette arcs non-destructively

## Practical Cleanup Workflow

1. **Start with the cleanest upstream take:** Clean raw video and `< 1.0 px` calibration save ten times more time than wrestling messy curves in Blender (`hCSj2z25rJ8 @ 00:37:35`).
2. **Fix gross spikes first in the Graph Editor:** Delete single-frame occlusion jumps before applying decimation or smoothing—otherwise smoothing smears one giant spike across 10 neighboring frames.
3. **Preserve contact weight:** Over-smoothing removes crisp heel strikes and weight shifts. Use IK foot-locking or additive NLA adjustment layers so planted feet stay solidly anchored while upper-body energy stays natural.

## Next Steps

Continue to [3312 - Character Rigging](./3312-character-rigging.md).
