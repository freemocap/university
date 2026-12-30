---
title: "3132 - Filtering"
module_id: "3132"
level: 3130
track: technology
---

# 3132 - Filtering, Rigidification & Stage Observability

```{note}
Separate generic time-series smoothing from anatomical rigid-body constraints, match filter causality to real-time vs. post-hoc execution, and emit inspectable observables at every stage.
```

## Learning Objectives

- Contrast **causal real-time filtering (One-Euro)** with **non-causal post-hoc filtering (zero-lag Butterworth)**
- Separate **data-agnostic cleaning** (gap fill, low-pass filter) from **data-aware anatomical cleaning** (rigidification, virtual landmarks)
- Design **stage observables** (*"show me if it worked"*) so every processing pass leaves verifiable diagnostics

## Causal vs. Non-Causal Filtering (`STdTP3u3E28 @ 00:32:24`)

- **Real-time (causal):** Only past and current frames exist; adaptive causal filters like the **One-Euro filter** trade slight lag during velocity transitions for low-latency responsiveness.
- **Post-hoc (non-causal):** The full recording is already on disk, enabling **forward-backward Butterworth filtering (`filtfilt`)** that removes high-frequency jitter with **zero phase shift**—essential for accurate timing of gait events and ballistic jump takeoff.

## Rigidification & Stage Observability

Raw triangulated markers still drift independently in bone length frame-to-frame (`JKN0nhn5-s8 @ 00:42:26`). **Rigidification** fits consistent subject-specific segment lengths across frames (`GZl0apGwnxY @ 00:53:27`) before computing Winter-anthropometry COM and joint angles.

Every stage in SkellyForge follows FreeMoCap's observability invariant (`FryuMnOwOvU @ 01:22:42`): *"I don't really care how you did it—just show me if it worked."* Emit before/after residuals, gap-fill counts, and reprojection histograms so failures are never silent.

## Next Steps

Continue to [3133 - Configuration](./3133-configuration.md).
