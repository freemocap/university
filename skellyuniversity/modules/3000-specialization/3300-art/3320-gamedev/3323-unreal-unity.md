---
title: "3323 - Unreal and Unity Integration"
module_id: "3323"
level: 3320
track: art/gamedev
---

# 3323 - Unreal Engine & Unity Integration

```{note}
Import baked FreeMoCap animations into Unreal Engine (IK Retargeter) and Unity (Humanoid Avatar) without scale explosions or rotated hips.
```

## Learning Objectives

- Configure Blender `FBX`/`USD` export settings for Unreal Engine (`centimeters`, `Z-up`) and Unity (`meters`, `Y-up`)
- Map imported skeletons onto Unreal's **IK Rig / IK Retargeter** and Unity's **Humanoid Avatar**
- Verify foot-IK contact and blend transitions inside engine animation blueprints/controllers

## Engine-Specific Gotchas

- **Unreal Engine:** Uses **centimeters** internally—export from Blender at `1.0` metric scale with FBX *Apply Scalings: FBX Units Scale* (or USD meters) and map source/target chains in an **IK Rig** so FreeMoCap clips drive Unreal Mannequin or MetaHuman rigs cleanly.
- **Unity:** Uses **Left-Handed Y-Up (meters)**—configure the imported rig's Animation Type as **Humanoid**, verify green bone mappings in the Avatar Inspector, and enable **Foot IK** on Animator states to suppress subtle residual foot slide.

## Next Steps

Continue to [3324 - Real-Time Applications](./3324-realtime-applications.md).
