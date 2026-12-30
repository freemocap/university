---
title: "3322 - Godot Integration"
module_id: "3322"
level: 3320
track: art/gamedev
---

# 3322 - Open-Source Pipeline: FreeMoCap → Blender → Godot

```{note}
Build a 100% free, open-source end-to-end game-animation stack combining FreeMoCap, Blender, and Godot via `glTF 2.0` (`.glb`) and Godot's `SkeletonProfileHumanoid` retargeter.
```

## Learning Objectives

- Export baked FreeMoCap character animations from Blender as **`.glb` (`glTF 2.0`)**
- Configure Godot's `BoneMap` and `SkeletonProfileHumanoid` to retarget clips across multiple characters
- Wire imported clips into an `AnimationPlayer` and `AnimationTree` blend state machine

## Why `glTF 2.0` + Godot?

Just as FreeMoCap partners with Blender for 3D authoring, **Godot** + **glTF 2.0 (`.glb`)** completes a completely open, royalty-free indie pipeline:
- Export `.glb` from Blender with **+Y Up** enabled (glTF standard), **Apply Modifiers**, and **Bake All Objects Animations**.
- Inside Godot's Advanced Import dialog, attach a `SkeletonProfileHumanoid` `BoneMap` once so every future FreeMoCap `.glb` clip retargets automatically onto any humanoid character in your project.

## Next Steps

Continue to [3323 - Unreal & Unity Integration](./3323-unreal-unity.md).
