---
title: "3111 - Camera Hardware"
module_id: "3111"
level: 3110
track: technology
---

# 3111 - Camera Hardware, USB Bandwidth & Driver Quirks

```{note}
Why FreeMoCap bets on commodity UVC RGB webcams instead of proprietary depth sensors—and the real-world USB, MJPG, exposure, and OS driver quirks every SkellyCam engineer must handle.
```

## Learning Objectives

- Explain FreeMoCap's commodity RGB hardware philosophy (*"the world's worst cameras"*)
- Diagnose USB host-controller bandwidth starvation and OS camera ID shuffling
- Configure MJPG compression and manual exposure across Windows, Linux, and macOS quirks

## Why Commodity UVC Webcams Over Depth Sensors

Proprietary depth/LiDAR cameras (Microsoft Kinect, Intel RealSense) get discontinued regularly, stranding labs and creators (`BsIHmZYT_Vg @ 02:40:08`). Standard UVC RGB webcams—turning light into voltage grids at 30–60 fps—are cheap, globally available, and resilient. Better industrial/hardware-triggered cameras can always plug into the same camera-group contract without locking out `$20` rigs.

## Real-World Hardware & OS Quirks

- **USB host bandwidth (`GxKmyKdnTy0 @ 00:09:49`, `qCC9H3csFxk @ 00:10:27`):** Multiple uncompressed or high-bitrate streams choke a single USB host controller. Plug each camera into its own host port, move mice/keyboards onto hubs, and prefer **MJPG** pixel format over raw YUY2 to multiply camera capacity per bus.
- **Manual low exposure vs. OS overrides (`UQFn6wpkUSE @ 01:12:06`):** Always disable auto-exposure when supported to stop motion blur; note that **macOS AVFoundation** frequently forces auto-exposure regardless of software requests.
- **Non-ordinal physical labeling (`VK1gcdzoYpo @ 00:19:06`):** OS reboots shuffle integer device indices (`0, 1, 2`). Label physical cameras with colored tape, and never assume device index `0` today is the same physical lens tomorrow (which is why FreeMoCap v2 verifies camera-to-calibration mapping via reprojection-error permutation checks).
- **Deterministic shutdown (`dKnQUlS2J0g @ 00:23:10`):** Dirty process exits leave zombie OS camera locks; SkellyCam tracks top-level PIDs and enforces process-tree termination (`tree-kill`).

## Deliverable

**Hardware Audit Report:** Inspect your own rig's USB topology, pixel format (`MJPG` vs `YUY2`), achievable fps across all cameras simultaneously, and manual exposure range.

## Next Steps

Continue to [3112 - Video Synchronization](./3112-synchronization.md).
