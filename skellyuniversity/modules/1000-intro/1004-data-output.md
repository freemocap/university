---
title: "1004 - Exploring Data Output and Blender Visualization"
module_id: "1004"
level: 1000
track: intro
---

# 1004 - Exploring Data Output and Blender Visualization

```{note}
Open your recording folder on disk, see how FreeMoCap structures 3D outputs, and visualize your captured skeleton in Blender.
```

## Learning Objectives

- Navigate a FreeMoCap recording folder on disk and identify its core artifacts
- Distinguish between FreeMoCap v2's **Parquet single source of truth** and derived exports (tidy CSVs, NumPy arrays, Blender scenes)
- Import and inspect your 3D skeleton in Blender using the FreeMoCap Blender Add-on
- Use 3D visualization for **observability**—spotting tilted floors, swapped cameras, or tracking spikes immediately

## What Lives Inside a Recording Folder?

FreeMoCap intentionally surfaces real file paths on disk rather than hiding your data inside an opaque database—learning where your files live is part of understanding the pipeline.

- **Synchronized raw videos (`videos/synchronized/`):** The original multi-camera recordings.
- **Calibration file (`*_calibration.toml`):** Solved intrinsics, extrinsics, ChArUco board metadata, and `reprojection_error_px`.
- **Canonical v2 data store (`*.parquet`):** In FreeMoCap v2, a tidy, dictionary-compressed long-format **Parquet** file serves as the single source of truth (storing 3D coordinates, quaternions, sensor groups, and non-destructive `run_id` provenance).
- **Derived exports (`exports/`):** Wide/tidy CSV tables (easy to open in Python/pandas/R/Excel), NumPy arrays (`.npy`/`.npz`), and 3D assets. *(Note: legacy FreeMoCap v1 recordings stored primary outputs directly in `output_data/` as `.npy` and `.csv` files.)*

## Why Blender?

FreeMoCap focuses its core engineering strictly on **turning camera images into accurate skeletons**, and partners with **Blender**—the gold-standard free, open-source 3D suite—as its visualization and downstream export hub (FBX, USD, glTF, BVH, rendered animations).

In the **FreeMoCap Blender Add-on**, Blender acts as a **pure visualization and export terminus** with bundled dependencies (compliant with the Blender Extensions Marketplace)—heavy math stays upstream in FreeMoCap/SkellyForge, while Blender lets you inspect your skeleton from every angle, check ground-plane alignment, overlay synchronized videos, or retarget motion onto characters.

## 3D Visualization as Scientific Observability

Before running any code or animations on your data, *look at it in 3D*:
- Does the floor match gravity, or is the skeleton tilted/floating in Camera 0's frame?
- Do both feet stay grounded cleanly without sudden spikes or "exploding" limbs?
- Does the whole-body Center of Mass sit roughly over the feet during standing?

Your eyes catch coordinate-frame or calibration bugs in two seconds that can hide in raw tables for hours.

## Prerequisites

- Completed [1003 - Multi-Camera Recording](./1003-multi-camera.md)
- [Blender](https://www.blender.org/) installed (free & open source)
- [FreeMoCap Blender Add-on](https://github.com/freemocap/freemocap_blender_addon) installed

## Deliverable

**Polished Blender file (`.blend`)**

Your deliverable should include:
- A Blender scene with your FreeMoCap 3D skeleton imported cleanly
- Camera angle and floor/lighting framed so the captured movement is clearly inspectable

## Extra Credit Options

- **Extra Credit 1 — Jupyter Notebook Analysis:** Load your recording's Parquet or CSV export in Python (`pandas` / `matplotlib`) and plot vertical trajectories of your hands, feet, or center of mass over time.
- **Extra Credit 2 — Rendered Video:** Render a short `.mp4` clip directly from your Blender scene showcasing your 3D skeleton.

## Primary Sources & Recommended Watching

- [2026 State of the Skelly — v2 Tidy CSVs & Parquet Data Model](https://www.youtube.com/watch?v=VJrwao11HwA&t=2394s) (`00:39:54`)
- [FreeMoCap Dev Update 2026-10-15 — Parquet SSOT & Blender Extensions Marketplace](https://www.youtube.com/watch?v=kkj2Ba7TcHY&t=2053s) (`00:34:13`, `00:35:25`)
- [HMN25-05 — 3D Visualization as Pipeline Observability](https://www.youtube.com/watch?v=BNCl8gE09rY&t=2085s) (`00:34:45`)
- [State of the Skelly 2022 — Why FreeMoCap Uses Blender as Its Downstream Hub](https://www.youtube.com/watch?v=BsIHmZYT_Vg&t=8573s) (`02:22:53`)

## Next Steps

🎉 **Congratulations!** You have completed the **1000-level Intro** curriculum.

Continue to [2000 - Optimizing and Troubleshooting](../2000-optimization/2000-overview.md) to master optical hygiene, calibration theory, and research-grade data quality.
