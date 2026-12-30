---
title: "3143 - Export Pipelines"
module_id: "3143"
level: 3140
track: technology
---

# 3143 - Export Pipelines (FBX, glTF, USD, BVH & VRM)

```{note}
Leverage Blender as FreeMoCap's universal downstream 3D export hub so Core never has to reimplement proprietary or rapidly changing 3D interchange formats.
```

## Learning Objectives

- Bake constrained FreeMoCap armatures cleanly into standalone keyframed actions
- Export production-ready character motion to **glTF/GLB**, **FBX**, **USD**, **BVH**, and **VRM**
- Verify scale (`meters` vs. `centimeters`), frame rate (`30`/`60 fps`), and axis conventions (`Z-up` vs. `Y-up`) across target tools

## Blender as the Format Hub (`BsIHmZYT_Vg @ 02:22:53`)

FreeMoCap keeps its core focus on turning camera images into accurate skeletons; Blender provides battle-tested exporters for every major 3D engine and virtual-avatar ecosystem:
- **glTF 2.0 / `.glb`:** Best modern open standard for Godot, web 3D (Three.js), and cross-tool pipelines.
- **FBX / USD:** Standard interchange formats for Unreal Engine, Unity, Maya, and Houdini.
- **VRM / BVH:** Virtual-avatar and skeletal motion archives.

## Deliverable

**Blender Add-on Workflow + Bot Chat:** Load a FreeMoCap recording into Blender, bake the skeleton to an armature action, export it to `.glb` or `.fbx`, and verify zero scale or axis-flip distortion on re-import.

## 🎉 SkellyBlender Sub-Path Complete!

Continue to [3150 - FreeMoCap Core Overview](../3150-freemocap-core/3150-core-overview.md) to see how Thin Core composes the entire pantheon.
