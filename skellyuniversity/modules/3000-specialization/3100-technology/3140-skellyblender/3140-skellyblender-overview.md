---
title: "3140 - SkellyBlender Overview"
module_id: "3140"
level: 3140
track: technology
---

# 3140 - SkellyBlender (`freemocap_blender_addon`): Visualization & Export Terminus

```{note}
Why the FreeMoCap Blender Add-on is deliberately kept thin—acting as a pure visualization, inspection, and downstream 3D export terminus with bundled dependencies compliant with the Blender Extensions Marketplace.
```

## Learning Objectives

- Explain the architectural separation between **SkellyForge** (math) and **SkellyBlender** (visualization & export)
- Understand how Blender Extensions Marketplace compliance eliminated brittle first-launch `pip install` steps
- Navigate Blender's `bpy` API for importing skeletons, armatures, and multi-format exports

## Architectural Boundary (`d7RFbnvCclk @ 00:13:35`, `kkj2Ba7TcHY @ 00:35:25`)

> *"You don't really want to be doing computational work in the visualization part of your pipeline—you want to be just representing the data that was already calculated."*

Keeping `freemocap_blender_addon` focused strictly on reading FreeMoCap's canonical recording outputs and driving Blender's native 3D viewport, armatures, and exporters (`FBX`, `glTF`, `USD`, `VRM`, `BVH`) prevents duplicated biomechanics logic and keeps dependencies minimal and self-contained.

## Sub-Track Modules

- [3141 - Blender Python API (`bpy`) & Add-on Structure](./3141-blender-api.md)
- [3142 - Armatures, Bones & Constraints](./3142-armatures.md)
- [3143 - Export Pipelines (FBX, glTF, USD & VRM)](./3143-export-pipelines.md)

## Next Steps

Begin with [3141 - Blender API](./3141-blender-api.md).
