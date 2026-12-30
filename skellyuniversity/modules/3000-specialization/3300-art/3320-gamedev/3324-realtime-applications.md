---
title: "3324 - Real-Time Applications"
module_id: "3324"
level: 3320
track: art/gamedev
---

# 3324 - Real-Time Streaming & Interactive Applications

```{note}
Connect FreeMoCap v2's real-time 3D reconstruction stream directly into live avatars, interactive installations, VTubing/VMC pipelines, and game engines—understanding causal latency vs. smoothness tradeoffs.
```

## Learning Objectives

- Consume FreeMoCap v2's **self-describing WebSocket/CBOR 3D stream** without fragile stateful decoding (`kkj2Ba7TcHY @ 00:10:31`)
- Understand the **real-time vs. post-hoc tradeoff**: causal One-Euro filtering & GPU RTMPose for live responsiveness while full-rate video records simultaneously for post-hoc polish (`VJrwao11HwA @ 00:34:28`, `STdTP3u3E28 @ 00:32:24`)
- Design resilient interactive clients that tolerate dropped network frames gracefully (`read-latest` semantics)

## Live Streaming Architecture Tips

1. **Always consume `read-latest`:** In live interactive apps, rendering the *newest* 3D skeleton frame immediately matters far more than queuing old frames—never let a slow frame accumulate lag.
2. **Tune One-Euro parameters for your feel:** Lower `min_cutoff` smooths idle micro-jitter (great for VTubing/standing avatars), while higher `beta` keeps fast punches, dances, or gestures snappy with minimal lag.
3. **Keep recording full-rate video in the background:** FreeMoCap v2 lets you drive a live preview *and* save full-resolution video simultaneously, so if you nail a killer take during a live session you can reprocess it post hoc with zero-lag Butterworth filtering for final cinematics.

## Deliverable

**Game-Engine Clip or Live Prototype:** Import at least two clean FreeMoCap animations into Godot, Unreal, or Unity (or drive a live avatar from FreeMoCap v2's WebSocket stream) and record a short demo clip.

## 🎉 3300 Art Track Complete!

Congratulations on completing the **Art & Game Dev Track**! Share your creations in the FreeMoCap Discord community—and consider contributing rigs, shaders, or example scenes back to FreeMoCap University.
