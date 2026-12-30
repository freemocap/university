---
title: "2005 - Blender Output Details"
module_id: "2005"
level: 2000
track: optimization
---

# 2005 - Blender Output Details

```{note}
Understand how the FreeMoCap Blender Add-on acts as a pure visualization and export terminus—and how to inspect skeletons, synchronize reference videos, align origins, and export cleanly to downstream 3D tools.
```

## Learning Objectives

- Explain the architectural boundary between **SkellyForge** (upstream geometry & biomechanics) and the **FreeMoCap Blender Add-on** (downstream visualization & export terminus)
- Inspect imported skeletons, empties/armatures, Center of Mass markers, and synchronized camera planes in Blender
- Verify world-origin transforms (`4×4` ground alignment) visually inside Blender
- Export clean animations to standard 3D formats (`FBX`, `glTF`, `USD`, `BVH`)

## Blender as FreeMoCap's Visualization & Export Terminus

FreeMoCap deliberately keeps heavy mathematical geometry, triangulation, filtering, and biomechanical computation **upstream in `skellyforge`**, treating the **FreeMoCap Blender Add-on** (`freemocap_blender_addon`) as a clean visualization and export terminus (`d7RFbnvCclk @ 00:13:35`):

- **Zero runtime `pip install` hacks:** Modern add-on builds bundle their minimal dependencies directly to comply with the official **Blender Extensions Marketplace** (`kkj2Ba7TcHY @ 00:35:25`).
- **Format hub without Core bloat:** Instead of reimplementing FBX, USD, glTF, and BVH exporters inside Python Core, FreeMoCap hands clean 3D skeletons to Blender and leverages Blender's battle-tested production exporters (`BsIHmZYT_Vg @ 02:22:53`).
- **Shared tool, distinct ethics:** Researchers use Blender for 3D visual observability (verifying floor alignment, video-overlay correspondence, and COM trajectories without altering measured joints), while artists use Blender to clean up, rig, stylize, and retarget captured motion onto custom characters.

## Inspecting Your Scene Like a Pro

When you open an imported FreeMoCap recording in Blender:

1. **Check the synchronized camera frustums and video planes:** Scrub frames while looking *through* a calibrated camera—do the 3D skeleton points project right onto the person in the video? Misalignment signals a calibration or frame-sync error.
2. **Inspect origin & ground alignment:** Confirm the floor plane sits horizontally at `Z = 0` and feet contact the ground cleanly during stance rather than hovering or sinking.
3. **Inspect rigid segment lengths & COM:** Toggle the Center of Mass marker and watch whether bone lengths stay stable or stretch anomalously during fast swings.

## Prerequisites

- Completed [2004 - Data Output Details](./2004-data-output-details.md)
- Blender + FreeMoCap Blender Add-on installed

## Deliverable

1. **Quiz** — Explain why heavy geometry belongs upstream in SkellyForge rather than inside Blender, and how to spot calibration/sync errors in a Blender camera view.
2. **Tweaked `.blend` file** — A cleanly organized Blender scene showing your optimized 3D skeleton, camera alignment check, and at least one exported animation asset (e.g., `.glb`/`.fbx` or rendered camera-overlay `.mp4`).
3. **Bot chat** — Discuss how Blender bridges FreeMoCap's scientific visualization and artistic animation pipelines.

## Primary Sources & Recommended Watching

- [Adding Visualization Tool Panels to the FreeMoCap Blender Add-on](https://www.youtube.com/watch?v=d7RFbnvCclk&t=815s) (`00:13:35`)
- [FreeMoCap Dev Update 2026-10-15 — Blender Extensions Marketplace Compliance](https://www.youtube.com/watch?v=kkj2Ba7TcHY&t=2125s) (`00:35:25`)
- [State of the Skelly 2022 — Using Blender as FreeMoCap's Downstream Export Hub](https://www.youtube.com/watch?v=BsIHmZYT_Vg&t=8573s) (`02:22:53`)

## Next Steps

🎉 **Congratulations!** You have completed the **2000-level Optimization** curriculum.

Continue to [3000 - Specialization Tracks](../3000-specialization/3000-overview.md) to choose your path across **Technology (3100)**, **Science (3200)**, or **Art (3300)**.
