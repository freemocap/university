---
title: "3122 - Pose Models"
module_id: "3122"
level: 3120
track: technology
---

# 3122 - Pose Estimation Models & Empirical Tradeoffs

```{note}
Compare MediaPipe, RTMPose, ViTPose, DeepLabCut, and YOLO using real Qualisys validation numbers—and understand why maintaining a CPU-only option is a Foundation mission requirement.
```

## Learning Objectives

- Contrast CNN vs. Vision-Transformer 2D pose architectures in accuracy, scale bias, and speed
- Explain why FreeMoCap retains a **non-negotiable CPU-only post-hoc option** alongside CUDA/GPU backends
- Recognize computer-vision benchmark blindspots (skin-tone/body-type inclusivity, high-confidence false positives)

## Model Comparison Grounded in Validation (`qCC9H3csFxk`, `STdTP3u3E28`)

| Model | Strengths | Measured Caveats / Tradeoffs |
| --- | --- | --- |
| **RTMPose** | Fast GPU real-time + lowest dynamic gait position RMSE (`< 30 mm`); accurate anthropometric scale | Unsmoothed 2D jitter inflates quiet-standing COM path length unless filtered downstream (`qCC9H3csFxk @ 00:34:03`) |
| **MediaPipe** | Runs well on CPU without an NVIDIA GPU; built-in One-Euro filter preserved subtle mCTSIB balance sway (`00:38:30`) | Downscales inputs to `256×256` (`0k-jvAz8NDI @ 01:18:34`); One-Euro creates velocity-transition SPM errors at peak gait excursion (`00:21:01`); 468 face points add `6×` overhead when enabled |
| **ViTPose** | Strong whole-body transformer representations | Reconstructed subjects **`2%–4%` larger** (`~0.96` scale bias) with elevated vertical ankle/toe error (`00:25:45`) |
| **DeepLabCut** | Custom-trainable on arbitrary prosthetics, animals, or task-specific objects | Requires labeled training frames and crisp low-exposure capture |

## Accessibility & Algorithmic Equity

- **CPU-only accessibility is non-negotiable (`STdTP3u3E28 @ 00:59:09`):** No matter how fast CUDA/TensorRT inference becomes, FreeMoCap must always maintain a working CPU-only post-hoc path so classrooms and low-resource labs are never locked out.
- **Scrutinize CV blindspots (`kw3hYndzzac @ 00:34:17`):** Academic computer-vision benchmarks chase 3D/mobile speed leaderboards while treating 2D accuracy and inclusivity across diverse skin tones and body shapes as "solved." Open-source inspection exposes these biases publicly.

## Next Steps

Continue to [3123 - Output Formats](./3123-output-formats.md).
