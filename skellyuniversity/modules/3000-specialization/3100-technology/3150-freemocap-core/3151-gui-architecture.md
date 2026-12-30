---
title: "3151 - GUI Architecture"
module_id: "3151"
level: 3150
track: technology
---

# 3151 - FreeMoCap v2 UI, Frame-Exact Playback & Stable Client Controls

```{note}
How FreeMoCap v2 replaced PyQt/PySide6's `gui_state` tendrils with a React/Electron desktop app talking to FastAPI over HTTP/WebSockets—governed by progressive disclosure, frame-exact playback, disk-path transparency, and error-proof recovery.
```

## Learning Objectives

- Explain why FreeMoCap v2 migrated from PySide6 to **React/Electron + FastAPI** with custom CSS (`STdTP3u3E28 @ 01:11:55`)
- Explain why browser `<video>` elements fail synchronized inspection (`Pk2EJZtMzyM @ 00:09:02`)
- Enforce the **Stable Client Controls & Recovery Invariant**
- Apply **progressive disclosure** and **disk-path transparency** (`STdTP3u3E28 @ 01:25:46`)

## Core v2 Frontend Invariants

1. **Single-click accessibility matters (`VJrwao11HwA @ 00:38:06`):** Requiring terminal commands eliminates roughly `90%` of potential users—shipping code-signed, single-click installers is a core mission pillar, not cosmetic polish.
2. **Progressive disclosure & honest paths (`Pk2EJZtMzyM @ 00:01:16`, `STdTP3u3E28 @ 01:25:46`):** Keep primary actions uncluttered above the fold while tucking cheat sheets and docs below the scroll line—and **always display real on-disk file paths and server PIDs** whenever the user interacts with files on disk (covert education in action!).
3. **No `<video>` tags for synchronized playback (`Pk2EJZtMzyM @ 00:09:02`):** HTML `<video>` abstracts away discrete frames and drifts by `4–6 frames` relative to 3D data. FreeMoCap v2 streams synchronized discrete image frames paired with matching 3D data blobs over WebSocket.
4. **Stable client controls (owner invariant):** Server and client can crash or restart independently. A remembered client error must **never** disable a control, swap a button label to "Retry", replay a stale failed request, or block recovery on the next click. Derive active UI state strictly from fresh server snapshots and ignore late responses from obsolete connections.

## Next Steps

Continue to [3152 - Processing Pipeline](./3152-pipeline.md).
