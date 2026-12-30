---
title: "3112 - Video Synchronization"
module_id: "3112"
level: 3110
track: technology
---

# 3112 - Video Synchronization & Measured Nanosecond Timestamps

```{note}
How SkellyCam 2.0 achieves sub-millisecond (~260–570 µs) median grab synchronization across cheap unsynced USB webcams—and why hard vs. soft camera-group sync enables multimodal capture.
```

## Learning Objectives

- Explain why commodity camera firmware timestamps cannot be trusted
- Trace SkellyCam 2.0's two-phase **`grab()` vs. `retrieve()`** synchronization loop
- Interpret measured `time.perf_counter_ns()` lifecycle timestamps and inter-camera skew plots
- Distinguish **hard sync within a camera group** from **soft sync across heterogeneous sensor groups**

## Trustworthy Measured Timestamps (`UQFn6wpkUSE @ 00:59:51`)

Most `$20` USB webcams either omit hardware timestamps or report drifted/fabricated values. SkellyCam 2.0 ignores untrustworthy driver clocks and records monotonic **`time.perf_counter_ns()`** integer timestamps synchronously at every stage of a frame's lifecycle:
1. `grab()` (buffer latch)
2. `retrieve()` (frame decode)
3. Shared-memory ring-buffer write
4. Disk video write

## Decoupling `grab()` From `retrieve()` (`UQFn6wpkUSE @ 01:58:32`)

OpenCV's combined `read()` blocks while decoding pixels, causing cameras to drift apart sequentially. SkellyCam 2.0 runs each camera in its own daemon worker process and separates **non-blocking `grab()`** from **CPU-intensive `retrieve()`**—synchronizing the grab trigger across workers to achieve **`~260–570 µs` median inter-camera grab synchronization** (dramatically beating v1's `~15 ms` half-frame post-hoc jitter).

## Hard Sync vs. Soft Sync Across Camera Groups (`STdTP3u3E28 @ 00:57:22`)

SkellyCam organizes cameras into **camera groups**:
- **Within a group (hard sync):** Fixed mocap webcams share one synchronized frame cadence for clean 3D triangulation.
- **Across groups (soft sync):** Heterogeneous sensors running at different rates (e.g., a 120 Hz eye tracker or face camera alongside 30 fps body cameras) align cleanly by matching real-world `perf_counter_ns` time slices.

## Deliverable

**Timestamp Analysis Report:** Capture a multi-camera session, plot frame-number-vs-time linearity and inter-frame delta distributions (`~33.3 ms` at 30 fps), and compute median inter-camera timestamp spread.

## Next Steps

Continue to [3113 - Backend Architecture](./3113-backend-architecture.md).
