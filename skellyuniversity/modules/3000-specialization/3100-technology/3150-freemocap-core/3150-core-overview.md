---
title: "3150 - Core Overview"
module_id: "3150"
level: 3150
track: technology
---

# 3150 - FreeMoCap Core (`freemocap`): Thin Composition Over Sub-Skellies

```{note}
FreeMoCap Core is deliberately **thin**: code belongs in `freemocap` ONLY when it inherently coordinates multiple sub-skellies—composing SkellyCam, SkellyTracker, and SkellyForge into real-time and post-hoc pipelines served to the React/Electron UI and MCP agents.
```

## Learning Objectives

- Enforce the **Thin Core** invariant—knowing when code belongs in Core vs. an owning sub-skelly
- Understand Core's CRUD ownership over **real-time** and **post-hoc** processing pipelines (`STdTP3u3E28 @ 00:28:05`)
- Apply FreeMoCap's **self-describing transport** and **stable client controls** invariants

## What Belongs in Thin Core (`freemocap`)?

- **Belongs in Core:** Cross-repo pipeline composition (`freemocap/core/pipeline/{realtime,posthoc}/`), FastAPI/CBOR streaming endpoints (`freemocap/api/`), recording session orchestration, the Electron/React desktop app (`freemocap-ui/`), and cross-repo integration tests (including `MockCameraGroup` playing `freemocap_test_data` into real shared memory and worker processes!).
- **Does NOT belong in Core:** Standalone camera drivers (`skellycam`), 2D detector adapters & mappings (`skellytracker`), 3D calibration/triangulation/biomechanics (`skellyforge`), or Blender panels (`freemocap_blender_addon`).

## Sub-Track Modules

- [3151 - UI & Client Recovery Architecture](./3151-gui-architecture.md)
- [3152 - Typed Data-Flow Pipelines & Self-Describing Transport](./3152-pipeline.md)
- [3153 - Session Data, Parquet SSOT & Governance (SKEPs / Whiteboard Defense)](./3153-session-data.md)

## Next Steps

Begin with [3151 - GUI Architecture](./3151-gui-architecture.md).
