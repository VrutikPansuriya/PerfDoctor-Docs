# PerfDoctor

Real-time Unreal Engine 5 PIE profiler, 8-second Auto-Triage isolator, exact-frame hitch forensics, 7 department auditors, 3D viewport pins, and undoable auto-fixes.

> **Shipping Safety:** All profiling logic, Slate overlays, and diagnostic hooks are stripped from Shipping builds.

## Compatibility & Requirements
* **Engine Versions:** Unreal Engine 5.5 – 5.8 *(verify per-version builds on your Fab release)*
* **Platforms:** Windows (Win64)
* **Dependencies:** Built-in **Niagara** plugin
* **Modules:** `PerfDoctor` (Runtime), `PerfDoctorEditor` (Editor)

## Quick Start
1. Enable the **Niagara** plugin in your project.
2. Extract `PerfDoctor` into `<YourProject>/Plugins/PerfDoctor/`.
3. Restart Unreal Editor and confirm **PerfDoctor** is active in **Edit > Plugins**.
4. Open the **PerfDoctor** Nomad tab from the toolbar or run `PerfDoctor.Toggle` in PIE.

## Core Workflows
* **Live Telemetry & Health Score:** Monitor Game, Render, GPU, and RHI timings, FPS budget presets, spike timeline markers, and `PerfDoctor.MiniHud`.
* **Auto-Triage (8s):** Isolate screen scale, shadows, Lumen, fog, and VFX costs automatically with full CVar restoration.
* **Hitch Forensics:** Inspect GC pauses, per-frame spawns, UObject deltas, and unpooled VFX bursts on spike frames.
* **Department Auditors:** Audit Ticks (with live throttle/mute), Animation/URO, Static Meshes, Decals, Textures/VRAM, Lighting/VSM, and VFX.
* **3D Pins & Auto-Fixes:** Toggle `PerfDoctor.Pins`; run **Fix URO**, **Fix Shadows**, **Fix Fade**, or **Fix Light** with **Ctrl+Z** undo support.
* **Session Reports:** Auto-saves timestamped `.txt` summaries to `Saved/PerfDoctor/`.

## Console Commands
| Command | Purpose |
| :--- | :--- |
| `PerfDoctor.Toggle` | Open or close the in-viewport drawer |
| `PerfDoctor.MiniHud` | Toggle the top-center HUD pill |
| `PerfDoctor.Pins` | Toggle 3D diagnostic pins in PIE |
| `PerfDoctor.AutoTriage` | Run the 8-second isolation benchmark |
| `PerfDoctor.Audit` | Run an immediate world audit |
| `PerfDoctor.Restore` | Restore muted ticks, VFX, and overrides |
| `PerfDoctor.SaveLog` | Write a report to `Saved/PerfDoctor/` |
| `PerfDoctor.ResetSession` / `PerfDoctor.ClearHitches` | Reset session stats or hitch history |

## Troubleshooting & Support
* **Plugin fails to load:** Confirm `Niagara` is enabled and remove stale `Binaries`/`Intermediate` folders before rebuilding.
* **No logs in `Saved/PerfDoctor/`:** Run at least one PIE session or trigger `PerfDoctor.SaveLog` manually.
* **Support:** Use the support contact linked on the PerfDoctor Fab listing.
