---
title: "3152 - Processing Pipeline"
module_id: "3152"
level: 3150
track: technology
---

# 3152 - Typed Data-Flow Pipelines & Self-Describing Transport

```{note}
FreeMoCap v2 models post-hoc processing as a typed data-flow graph (like Blender Geometry Nodes) and streams real-time state via **fully self-describing CBOR/WebSocket messages** so frontend and backend can never desynchronize.
```

## Learning Objectives

- Trace how FreeMoCap v2 models post-hoc stages as a **typed data-flow graph** with non-destructive `run_id` reprocessing
- Defend the **self-describing wire transport** tradeoff (redundant per-frame metadata vs. zero desync)
- Explain how real-time tracking, UI rendering, and full-rate disk recording stay strictly decoupled

## Typed Data-Flow Graph (`kkj2Ba7TcHY @ 00:24:28`)

Rather than v1's rigid monolithic script (*"the 1.0 logjam"*), FreeMoCap v2 composes post-hoc processing as a **typed data-flow graph** analogous to Blender Geometry Nodes:
- Nodes declare strict input and output data types, preventing invalid stage wiring at graph construction time.
- Reprocessing with a different 2D tracker (e.g., RTMPose vs. MediaPipe) or filter cutoff writes cleanly under a new `run_id` without destroying prior results.
- Real-time tracking runs concurrently on `read-latest` shared-memory frames while full-resolution synchronized video records uninterrupted (`sW4YLRE5aTA @ 00:34:50`).

## Self-Describing Transport (`kkj2Ba7TcHY @ 00:10:31`)

FreeMoCap v2 deliberately rejects stateful *"send schema once, then send raw delta arrays"* streaming protocols:
- Every server message carries everything needed to interpret it independently—no hidden reliance on prior connection state.
- Repeated wire metadata is an **intentional architectural tradeoff** that eliminates entire classes of reconnect and mid-stream desynchronization bugs. Never "optimize" it into delta-only stateful decoding!

## Next Steps

Continue to [3153 - Session Data & Governance](./3153-session-data.md).
