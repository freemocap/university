---
title: "3141 - Blender API"
module_id: "3141"
level: 3140
track: technology
---

# 3141 - Blender Python API (`bpy`) & Extension Packaging

```{note}
Build clean, Blender-Extensions-compliant add-on panels and data handlers that ingest FreeMoCap recordings without mutating or recomputing upstream math.
```

## Learning Objectives

- Navigate `freemocap_blender_addon`'s split between `freemocap_data_handler/`, `core_functions/`, and `blender_ui/`
- Package add-on dependencies cleanly to comply with the **Blender Extensions Marketplace** (`kkj2Ba7TcHY @ 00:35:25`)
- Avoid blocking Blender's UI thread or coupling geometry computation into `bpy.types.Panel` draw loops

## Clean Add-on Architecture

- **`freemocap_data_handler/`:** Pure Python readers parsing FreeMoCap Parquet/CSV/calibration artifacts into clean in-memory arrays before touching `bpy`.
- **`core_functions/`:** Deterministic `bpy` builders that spawn empties, armatures, camera frustums, synchronized image/video planes, and Center of Mass visuals.
- **`blender_ui/`:** Declarative `bpy.types.Panel` and `bpy.types.Operator` controls keeping user workflows transparent and responsive.
- **Bundled dependencies:** Ship only minimal bundled wheels directly with the extension manifest rather than running `pip install` inside Blender's embedded Python at runtime.

## Next Steps

Continue to [3142 - Armatures](./3142-armatures.md).
