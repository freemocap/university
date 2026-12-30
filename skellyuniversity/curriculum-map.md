---
title: Curriculum Map
---

# Interactive Curriculum Map

Click any module to see its details, prerequisites, and deliverable.

```{note}
**Dev Server Note:** The visualization below requires running `make serve-dag` in a separate terminal first.

After running `make serve-dag`, the DAG will appear below. Alternatively, open [curriculum-dag.html directly](_static/curriculum-dag.html).
```

<iframe src="http://localhost:8080/curriculum-dag.html" width="100%" height="700" frameborder="0"></iframe>

---

## Color Legend

| Color | Meaning |
| --- | --- |
| 🟢 Green | 1000 Level - Intro Beginner |
| 🔵 Blue | 2000 Level - Optimization |
| 🟣 Purple | 3000 Level - Specialization |

## Track Borders

| Border | Track |
| --- | --- |
| Gray | 📚 Shared (required for all) |
| Cyan | 🔧 Technology |
| Green | 🔬 Science |
| Pink | 🎨 Art |

---

## Learning Path

**1000 and 2000 Levels** are shared by all learners. After completing Level 2000, choose a specialization track.

### 1000 Level: Intro Beginner (5 modules)

| Module | Title | Deliverable |
| --- | --- | --- |
| 1000 | What is (Free) MoCap? | Overview |
| 1001 | Baby's First Skeleton | Single camera recording (zip) |
| 1002 | Calibration | Calibration recording (zip) |
| 1003 | Multi-Camera Recording | Recording folder (zip) |
| 1004 | Data Output & Blender | Polished `.blend` file |

**Extra Credit Options:**
- Extra Credit 1: Jupyter notebook analysis
- Extra Credit 2: Blender rendered `.mp4`

### 2000 Level: Optimization & Troubleshooting (6 modules)

| Module | Title | Deliverable |
| --- | --- | --- |
| 2000 | Overview | — |
| 2001 | Mocap Technicals | Bot chat |
| 2002 | Calibration Theory & Practice | Stringent calibration (`<= 1.0 px`) + Bot chat |
| 2003 | Environment Optimization | Quiz, Bot chat, Optimized recording |
| 2004 | Data Output Details | Quiz, Jupyter notebook, Bot chat |
| 2005 | Blender Output Details | Quiz, `.blend` file, Bot chat |

### 3000 Level: Specialization Tracks

#### 🔧 3100 - Technology Track

| Module | Title | Deliverable |
| --- | --- | --- |
| 3100 | Tech Overview (Polyrepo Pantheon) | Quiz, Bot chat |
| 3110–3113 | SkellyCam & Cameras | Hardware audit, Timestamp analysis, Architecture diagram + Bot chat |
| 3120–3123 | SkellyTracker & CV | Mapping spec, Vectorization benchmark + Bot chat |
| 3130–3133 | SkellyForge & Geometry | Calibration & rigidification audit + Bot chat |
| 3140–3143 | SkellyBlender & 3D | Baked export workflow + Bot chat |
| 3150–3153 | FreeMoCap Core v2 | Capstone Whiteboard Defense + Bot chat |

#### 🔬 3200 - Science Track

| Module | Title | Deliverable |
| --- | --- | --- |
| 3200 | Science Overview | Bot chat |
| 3201 | Intro to Measurement (SI Units & Metrology) | Bot chat |
| 3202 | Intro to Data Analysis | Bot chat |

**3210 - Biomechanics Sub-Track:**

| Module | Title | Deliverable |
| --- | --- | --- |
| 3210 | Biomechanics Overview | — |
| 3211 | Kinematics, Joint Angles & Center of Mass | Notebook + Bot chat |
| 3212 | Posture, COM & Base of Support | Diagram + Bot chat |
| 3213 | BOS/COM Data | Self-recording + Sway analysis |
| 3214 | Jumping Data | Self-recording + State-space analysis |
| 3215 | Gait Data (+ Qualisys Validation Benchmarks) | Self-recording + Gait kinematics report |

**3220 - Neuroscience Sub-Track:**

| Module | Title | Deliverable |
| --- | --- | --- |
| 3220 | Neuroscience Overview | — |
| 3221 | Sensory-Motor Hierarchy, CPGs & Perception-Action Cycle | Concept map + Bot chat |
| 3222 | Active Vision, Eye Tracking & Task Dynamics | Task-dynamics analysis + Bot chat |
| 3223 | Rough-Terrain Locomotion & Retinal Optic Flow | Synthesis + Experimental design |
| 3224 | Predictive Brains, Trauma & Autonomic Regulation | Reflection + Bot chat |

#### 🎨 3300 - Art Track

| Module | Title | Deliverable |
| --- | --- | --- |
| 3300 | Art Overview | — |
| 3310–3314 | Animation Sub-Track (Cleanup, Rigging, Retargeting, Production) | Character animation shot (`.blend` + `.mp4`) |
| 3320–3324 | Game Dev Sub-Track (Godot `glTF`, Unreal/Unity, Real-Time) | Engine clip or live WebSocket prototype |

---

## Quick Links

- [FreeMoCap Documentation](https://docs.freemocap.org/)
- [FreeMoCap GitHub](https://github.com/freemocap)
- [HumanMovementNeuroscience GitHub](https://github.com/HumanMovementNeuroscience)
