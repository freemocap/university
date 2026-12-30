---
title: "3110 - SkellyCam Overview"
module_id: "3110"
level: 3110
track: technology
---

# 3110 - SkellyCam: Multi-Camera Capture & Sync

```{note}
SkellyCam is FreeMoCap's standalone camera capture, synchronization, recording, and streaming engine—and the architectural microcosm where FreeMoCap v2's FastAPI + React/Electron patterns were pioneered.
```

## Learning Objectives

- Explain why FreeMoCap v1's in-RAM frame buffering and post-hoc thread alignment had to be replaced
- Understand SkellyCam 2.0's strict ownership boundary: **CRUD operations and synchronization on camera groups**
- Navigate the SkellyCam sub-path (hardware, nanosecond sync, shared-memory backend, and `skellycam-rust`)

## Why SkellyCam 2.0 Exists

FreeMoCap v1 captured cameras in individual Python threads and buffered frames in RAM to avoid disk-write stalls—creating a **built-in memory leak** on long sessions and `~15 ms` half-frame inter-camera jitter that made real-time 3D tracking impossible (`GZl0apGwnxY @ 01:36:34`, `02:08:42`). Meanwhile, coupling camera streams directly inside PyQt pushed the project into *"concurrent Python land"* (`VK1gcdzoYpo @ 03:01:37`).

SkellyCam 2.0 rebuilt capture from first principles around one sacred invariant: **every camera writes every frame reliably to disk with measured synchronous timestamps, while real-time UI/tracking consumers read-latest and degrade gracefully under load** (`UQFn6wpkUSE @ 02:17:26`, `02:37:43`).

## Sub-Track Modules

- [3111 - Camera Hardware & Drivers](./3111-camera-hardware.md)
- [3112 - Video Synchronization & Timestamps](./3112-synchronization.md)
- [3113 - Backend Architecture (Shared Memory, Pub/Sub & Rust)](./3113-backend-architecture.md)

## Next Steps

Begin with [3111 - Camera Hardware](./3111-camera-hardware.md).
