---
title: "3153 - Session Data Management"
module_id: "3153"
level: 3150
track: technology
---

# 3153 - Session Data, Parquet SSOT, MCP & Contributor Governance

```{note}
Close the Technology Track by mastering FreeMoCap v2's Parquet-first recording contract, institutional MCP/logging diagnostics (`skellylogs` + `freemocap-mcp`), SKEPs governance, and the Whiteboard Defense.
```

## Learning Objectives

- Explain FreeMoCap v2's breaking shift to a **tidy long-format Parquet single source of truth** (`VJrwao11HwA @ 00:39:54`, `kkj2Ba7TcHY @ 00:34:13`)
- Use structured `skellylogs` levels (`LOOP`, `TRACE`, `SUCCESS`, `API`, `WARNING`, `ERROR`) and **`freemocap-mcp`** for reproducible session triage
- Understand FreeMoCap's contributor governance (**SKEPs**, **BDFSPoT**, AGPL-3.0, and the **Whiteboard Defense**)

## Recording Contract & Derived Exports

Every v2 recording centers on one tidy, dictionary-compressed **Parquet** table uniformly capturing spatial coordinates, quaternions, sensor groups, and `run_id` provenance—paired with `config.yaml` and `*_calibration.toml`. Wide CSVs, `.npy`/`.npz` arrays, and Blender scenes are reproducible derived exports generated from that single source of truth.

## Diagnostics, `freemocap-mcp` & Autological AI

FreeMoCap ships `skellylogs` for structured diagnostics and **`freemocap-mcp`** (mountable directly on the running FastAPI server at `/mcp` and `/mcp/ui`) so both humans and AI agents can inspect live logs, evaluate calibration `reprojection_error_px`, query federated docs, and read core invariants (`freemocap://invariants`) before proposing code changes.

## Governance & Engineering Culture

- **SKEPs & BDFSPoT (`VJrwao11HwA @ 00:42:20`, `00:43:32`):** Major design proposals invite public review via Python-style **Skelly Enhancement Proposals (SKEPs)** under time-bounded founder stewardship (**Benevolent Dictator for a Set Period of Time**, targeting gradual decentralization around ~2031).
- **Whiteboard Defense (`kkj2Ba7TcHY @ 00:02:02`):** Contributors using AI tools must be able to draw and defend every architectural layer they ship on a whiteboard—and eliminate scalar loops via explicit vectorization passes (`00:14:50`).
- **Open ecosystem over Core bloat (`sW4YLRE5aTA @ 01:03:25`):** Maintainers keep Core interfaces clean so specialized tools (face tracking, custom sensors, Gaussian splatting) thrive as independent plugins rather than bloating Core.

## Deliverable

**Capstone Architecture Review + Bot Chat:** Pick one real issue or feature across the FreeMoCap polyrepo, identify its owning repository, list the invariants governing it, and pass a full **Whiteboard Defense** walkthrough.

## 🎉 3100 Technology Track Complete!

Congratulations on completing the full **FreeMoCap Technology Track**! Check out the open issues across `skellycam`, `skellytracker`, `skellyforge`, and `freemocap`, or explore the [3200 Science Track](../../3200-science/3200-science-overview.md).
