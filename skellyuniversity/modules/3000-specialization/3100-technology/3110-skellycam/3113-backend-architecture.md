---
title: "3113 - Backend Architecture"
module_id: "3113"
level: 3110
track: technology
---

# 3113 - SkellyCam Backend Architecture (Shared Memory, Pub/Sub & Rust)

```{note}
Inside SkellyCam 2.0's zero-pickle multiprocess architecture: N+2 daemon workers, contiguous NumPy shared-memory ring buffers, read-latest backpressure, per-worker disk writing, and `skellycam-rust`.
```

## Learning Objectives

- Explain why Python `multiprocessing.Queue` and per-frame Pydantic models stall video hot loops
- Trace SkellyCam 2.0's split IPC: **ROS2-inspired pub/sub** for control + **shared-memory ring buffers** for frames
- Explain **`read-latest` backpressure** and **per-worker disk recording**
- Understand how `skellycam-rust` (PyO3 + OpenPNP Capture) eliminates hot-loop JPEG decoding overhead

## Key Architectural Invariants (`UQFn6wpkUSE`, `dKnQUlS2J0g`, `STdTP3u3E28`)

1. **Split IPC (`UQFn6wpkUSE @ 02:05:13`, `02:26:14`):**
   - Python multiprocessing queues cannot keep up with raw video pickling, and Pydantic model validation is far too slow on per-frame hot loops.
   - SkellyCam 2.0 uses a lightweight **ROS2-style pub/sub network** for control/status topics and **contiguous `align=True` NumPy record arrays inside OS shared-memory ring buffers** for pixel + metadata transfer.
2. **Per-worker disk encoding (`UQFn6wpkUSE @ 02:09:30`):**
   - A centralized recorder process created an `O(N)` I/O bottleneck that backed up frames into RAM as camera counts grew. Moving video encoding directly into each camera daemon worker scales linearly across cameras with flat memory usage.
3. **`read-latest` self-limiting consumers (`UQFn6wpkUSE @ 02:37:43`):**
   - UI WebSocket previews and real-time 3D trackers read from shared memory via **`read-latest`** (never `read-next`), so downstream CPU/GPU load drops preview frames gracefully while **never stalling capture or dropping recorded disk frames**.
4. **Transport neutrality & Nuitka packaging (`dKnQUlS2J0g @ 00:06:13`, `00:18:57`):**
   - React/Electron talks to FastAPI/Uvicorn over plain HTTP + WebSockets (avoiding Electron-only IPC lock-in so shells like Tauri remain viable), and standalone executables favor **Nuitka** over PyInstaller to prevent antivirus trojan false positives.
5. **The Rust horizon (`skellycam-rust`, `STdTP3u3E28 @ 01:44:30`):**
   - Pairing Rust (via PyO3) with OpenPNP Capture copies raw MJPEG byte buffers in nanoseconds without decoding bitmaps in the hot loop—sidestepping Python GIL and multiprocessing complexity altogether.

## Prerequisites

- Completed [3112 - Video Synchronization](./3112-synchronization.md)

## Deliverable

**Annotated Architecture Diagram + Bot Chat:** Draw SkellyCam 2.0's `N + 2` process topology showing control pub/sub, shared-memory ring buffers, per-worker disk writers, and `read-latest` consumers, and defend every boundary on a whiteboard.

## 🎉 SkellyCam Sub-Path Complete!

Continue to [3120 - SkellyTracker Overview](../3120-skellytracker/3120-skellytracker-overview.md) to explore detector-agnostic 2D tracking.
