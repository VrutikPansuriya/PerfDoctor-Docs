# PerfDoctor v1.0 — Unreal Engine 5.8 Performance, Memory & GPU Intelligence Suite

**PerfDoctor** is a native C++ real-time performance profiler, GPU Intelligence & Optimization Center, RAM/VRAM Memory Intelligence & Leak Detective, PULSE perceptual-utility & occlusion optimizer, hitch forensics recorder, 7-tab Editor optimizer suite, UE 5.6–5.8 Next-Gen renderer auditor, and shipping-safe runtime NPC/Actor optimizer built for Unreal Engine 5.8 (Win64).

- **Author:** Vrutik Pansuriya ([Portfolio](https://vrutikpansuriya.github.io/vrutik-portfolio/))
- **Version:** `1.0.0`
- **Documentation:** [GitHub Docs](https://github.com/VrutikPansuriya/PerfDoctor-Docs) | **Support:** [Issue Tracker](https://github.com/VrutikPansuriya/PerfDoctor-Docs/issues)

---

## Table of Contents
1. [Compatibility, Requirements & First-Time Setup](#1-compatibility-requirements--first-time-setup)
2. [Live 8-Tab Profiler, Platform Budgets & Recommended Keybinds](#2-live-8-tab-profiler-platform-budgets--recommended-keybinds)
3. [GPU Optimizer 2.0 — GPU Intelligence, Governor & Visual Validation](#3-gpu-optimizer-20--gpu-intelligence-governor--visual-validation)
4. [RAM Manager 2.1 — Memory Intelligence, Attribution & Leak Detective](#4-ram-manager-21--memory-intelligence-attribution--leak-detective)
5. [Health Score Formula & Grading Transparency](#5-health-score-formula--grading-transparency)
6. [Auto-Triage Technical Specification & Manual Tests](#6-auto-triage-technical-specification--manual-tests)
7. [Seven Dedicated Editor Optimizer Tabs & Project Clean Up](#7-seven-dedicated-editor-optimizer-tabs--project-clean-up)
8. [Shipping-Safe Runtime Optimizer Components & Presets](#8-shipping-safe-runtime-optimizer-components--presets)
9. [Multiplayer & Dedicated-Server Architecture](#9-multiplayer--dedicated-server-architecture)
10. [Console Commands, CVars & Emergency Overrides](#10-console-commands-cvars--emergency-overrides)
11. [Overhead, Saved Logs, Edge Cases, Troubleshooting & Updates](#11-overhead-saved-logs-edge-cases-troubleshooting--updates)
12. [Recommended Optimization Workflow, FAQ & Changelog](#12-recommended-optimization-workflow-faq--changelog)

---

## 1. Compatibility, Requirements & First-Time Setup

| Requirement | Specification |
| :--- | :--- |
| **Unreal Engine Version** | Unreal Engine 5.8 (`EngineVersion: "5.8.0"`) |
| **Target Platform** | `Win64` (Editor & Runtime; Console/Deck presets are profiling budget guards evaluated in PC PIE, not console/Deck binary builds) |
| **Compiler / Toolchain** | Visual Studio 2022 / MSVC toolchain matching UE 5.8 C++20 |
| **Modules** | `PerfDoctor` (Runtime, `PostConfigInit`), `PerfDoctorCrowd` (Runtime, `Default`), & `PerfDoctorEditor` (Editor, `PostEngineInit`) |
| **Required Plugins** | `Niagara`, `MassGameplay`, `MassCrowd` |
| **Optional Integrations (Zero Hard Dependency)** | `AnimationBudgetAllocator` (auto-detected; budgeted meshes are automatically skipped by `UPerfDoctorUniversalOptimizer`) and `Paper2D` (auto-detected via reflection for `PaperFlipbookComponent` and `PaperSpriteComponent` in `UPerfDoctorNpcOptimizerComponent`) |
| **UE 5.6–5.8 Next-Gen Renderer Auditor** | Targets UE 5.6–5.8 renderer features (Nanite Programmable Raster, WPO Disable Distance, Nanite Shading Bins, MegaLights, Lumen Lite, RDG Async Compute Guard, VSM Nanite Tessellation); packaged and compiled for UE 5.8. |

### First-Time Setup Checklist
1. Install PerfDoctor into your project (`<Project>/Plugins/PerfDoctor/`) or via Fab's **Install to Engine** (`<UE_5.8>/Engine/Plugins/Marketplace/PerfDoctor/`).
2. Confirm the built-in **Niagara**, **MassGameplay**, and **MassCrowd** plugins are enabled in **Edit → Plugins**.
3. *(C++ projects using runtime components directly)* Add `"PerfDoctor"` to `PublicDependencyModuleNames` in `<YourProject>.Build.cs` (not `.Target.cs`).
4. Restart Unreal Editor and verify the **PerfDoctor** toolbar button and consolidated **Tools → PerfDoctor ▸** submenu load cleanly.

### Architecture Split (Non-Shipping vs. Shipping-Safe)
- **Non-Shipping (`#if !UE_BUILD_SHIPPING`)**: Live 8-tab Slate profiler, GPU Optimizer 2.0, RAM Manager 2.1, Hitch Forensics recorder, 8-second Auto-Triage isolation benchmark, 3D Viewport Pins, Mini-HUD Pill, UE 5.6–5.8 Next-Gen Renderer Auditor, and all 7 standalone Editor optimizer tabs. Completely compiled out of Shipping builds (`0 ms` profiler overhead in Shipping).
- **Shipping-Safe (All Build Configurations)**: `UPerfDoctorUniversalOptimizer`, `UPerfDoctorNpcOptimizerComponent`, `UPerfDoctorOptPreset` DataAssets, `PerfDoctorCrowd` runtime systems, global `pd.*` console variables, and automated CSV/JSON A/B benchmark capture.

---

## 2. Live 8-Tab Profiler, Platform Budgets & Recommended Keybinds

Launch PerfDoctor from the **PerfDoctor** Level Editor toolbar button or the consolidated **Tools → PerfDoctor ▸** hover submenu.

### Platform Budget Presets (`FPerfBudgetProfile`)
> **Important Hardware Note:** PC PIE frame timings do **not** represent actual Steam Deck or Console hardware performance. Selecting `Console 60` or `Deck 40` in PC PIE evaluates your scene against stricter draw-call, tick, light, particle, and frame-time budgets as an early guard; always validate final timings on target hardware. `MemoryBudgetMB` is a total process memory budget target (not a texture streaming pool cap); `Console 60`'s `10240 MB` targets 16 GB consoles (PS5 / Xbox Series X)—projects targeting Xbox Series S (~8 GB usable game memory) should budget closer to `6144–8192 MB`.

| Preset | Target FPS | Frame Budget | Draw Calls | Every-Frame Ticks | Active Particles | Dynamic Shadow Lights | Active Decals | Process Memory Budget |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PC 60** | `60` | `16.67 ms` | `2000` | `60` | `2500` | `6` | `40` | `8192 MB` |
| **Comp 120** | `120` | `8.33 ms` | `1400` | `40` | `1500` | `4` | `25` | `8192 MB` |
| **Console 60** | `60` | `16.67 ms` | `1800` | `50` | `2200` | `5` | `35` | `10240 MB` *(16 GB consoles)* |
| **Deck 40** | `40` | `25.00 ms` | `1000` | `35` | `1000` | `3` | `20` | `6144 MB` |

### Recommended Optional Keybinds
No default keyboard shortcut (such as `F9`) is bound out of the box to avoid colliding with Unreal's built-in bindings. You can optionally assign custom shortcuts in **Edit → Editor Preferences → Keyboard Shortcuts** or bind console aliases:

| Action | Suggested Binding | Console Equivalent |
| :--- | :--- | :--- |
| **Toggle PerfDoctor Window** | `Ctrl+Shift+Alt+P` | *(Toolbar / Tools → PerfDoctor ▸)* |
| **Toggle 3D Viewport Pins (PIE)** | `Ctrl+Shift+V` | `PerfDoctor.Pins` |
| **Toggle Mini-HUD Pill (PIE)** | `Ctrl+Shift+H` | `PerfDoctor.MiniHud` |
| **Run Manual Audit** | `Ctrl+Shift+A` | `PerfDoctor.Audit` |
| **Restore All Overrides** | `Ctrl+Shift+R` | `PerfDoctor.Restore` |

### Eight Live Profiler Tabs
| Tab | Sub-Tabs / Filters | Capabilities |
| :--- | :--- | :--- |
| **Overview** | Role filter (`All`, `Programmer`, `TechArt`, `Environment`, `VFX`, `LeadQA`) | Bottleneck verdict banner, UE5 **four-lane frame pipeline** (Game, Render, and RHI CPU threads + GPU hardware lane), clickable timeline with hitch markers, 8-second **Auto-Triage Wizard** (`Baseline → HalfRes → Shadows → Lumen → Fog → VFX`), **Manual Isolation Tests**, and department-tagged Diagnosis & Action Plan cards. |
| **Hitches** | Hover-frozen forensics list | Records every frame spike (`>= 1.75x` budget, `0.5s` cooldown) with root cause (GC pause, actor spawns, UObject allocations, VFX bursts, PSO/shader compilation), duration, spawned actor names, and click-to-jump from the Overview timeline. |
| **CPU** | `Ticks` · `Anim / URO` · `Crowd Custom` | **Ticks:** Audits every-frame Actor & Component ticks with live `0.1s` throttling, class muting, and delta Game ms tracking. **Anim / URO:** Audits URO, Fixed Bounds, Offscreen ticking, MT AnimBPs, Root Motion, 1-LOD meshes, VSM shadow casters, AnimBudget (`1.0 ms` / `2.0 ms`), and live 4-wave Crowd modes (**`Low`**, **`Balanced`**, **`Max`**, **`Custom`**) with `.ini` export. |
| **GPU** | `Intelligence` · `Meshes` · `Decals` · `Textures` · `Lighting` · `VRAM & Streaming` | **Intelligence:** GPU Optimizer 2.0 bottleneck classifier, pass attribution, PSO/shader hitch tracking, runtime diagnostic viewmodes, Bottleneck-Aware GPU Governor, GPU A/B Experiment Lab, and Visual Before/After Validator. **Meshes:** Repeated HISM candidates, high material-slot meshes, missing LODs, small shadow casters. **Decals:** Active count, infinite-lifespan decals, large overdraw (`>= 250 cm`). **Textures:** Pixel format + Resident vs. Full-Mip size breakdown, In-Level vs. All Loaded scope, 4K+, Raw uncompressed, No Mips, NPOT, RT2D. **Lighting:** Dynamic shadow lights, overlapping light spheres, missing `MaxDrawDistance`, movable VSM invalidators, Next-Gen summary banner. **VRAM & Streaming:** Dedicated RHI VRAM telemetry, pool saturation/over-budget diagnostics, and texture streaming pool controls. |
| **RAM** | `Overview & Guard` · `Snapshots & Diff` · `Leak Detective` · `Asset Auditor` · `Time Machine & Lab` | **RAM Manager 2.1:** Live process RAM & allocator telemetry, 90s OLS + R² memory forecasting, Auto-RAM Guard, Snapshot Checkpoints with Automatic Asset Memory Diff, Bounded Read-Only Reference Chain Inspector, Advanced Leak Survivor Analysis, Quick/Standard/Extended Memory A/B Lab, Self-Overhead Monitor, and filterable Memory Time Machine. |
| **VFX** | `All`, `No EffectType`, `Lights`, `Overdraw`, `Unpooled` | Profiles active Niagara & Cascade systems, CPU/GPU emitter counts, exact reconciled particle totals, missing EffectTypes, particle lights, overdraw radii, and unpooled components with per-system live mute + GPU/Game ms delta banner. |
| **PULSE** | `Range: 20m / 30m / 50m` · Occlusion & Freeze Camera controls | Perceptual-Utility LOD & Occlusion Engine (`PerfDoctor.PULSE.*`) with live culling camera preview, frustum/occlusion cone toggles, GPU occlusion HZB visualization, and real-time tier distribution telemetry. |
| **Reports** | Auto-saves at `30s` to `Saved/PerfDoctor/` | Session averages, 1% Low FPS, peak Game/Render/GPU ms, peak draw calls, VFX/RAM peaks, Save/Open Log, Reset Session, and complete live Console Commands & CVars quick reference. |

---

## 3. GPU Optimizer 2.0 — GPU Intelligence, Governor & Visual Validation

Integrated into **GPU → Intelligence** (preserving all existing Meshes, Decals, Textures, Lighting, and VRAM & Streaming sub-tabs):

- **GPU Bottleneck Classifier & Pass Attribution:** Classifies live GPU status into *Healthy*, *CPU / Thread Limited (GPU Waiting)*, *Pixel / Shader / Overdraw Bound*, *Geometry / Draw-Submission Bound*, *Shadows / Lighting / GI Bound*, *VRAM Pool / Bandwidth Bound*, or *PSO / Shader Compilation Hitching*, alongside GPU Mean, P95, P99, and 1% Low FPS. Displays **Measured** pass attribution from Auto-Triage when completed and clearly labels scene-risk heuristics as **Estimated** (never fabricating per-pass timings).
- **Shader & PSO Hitch Intelligence + Runtime Viewmodes:** Tracks `FShaderPipelineCache::NumPrecompilesRemaining()`, editor shader jobs (`GShaderCompilingManager`), `r.PSOPrecaching`, and `r.ShaderPipelineCache.Enabled`; separates PSO/shader compilation hitches from GPU-overload hitches. Includes 1-click PIE/Standalone viewmode switching (`Lit (Reset)`, `Shader Complexity`, `Quad Overdraw`, `Nanite Overview`, `Lumen Overview`, `Lightmap Density`) applied directly through `UGameViewportClient` ShowFlags and console commands.
- **Bottleneck-Aware GPU Performance Governor:** 3-step reversible CVar ladder (`Step 1: r.ScreenPercentage=85` → `Step 2: r.VolumetricFog.GridPixelSize=16 & sg.ShadowQuality-1` → `Step 3: Lumen Lite`) with cooldown/hysteresis and automatic restoration on PIE exit. Explicitly pauses (`PAUSED (CPU-BOUND)`) whenever the Game, Render, or RHI thread is limiting FPS so visuals are never degraded without an FPS gain.
- **GPU A/B Experiment Lab:** Runs controlled reversible 4s Baseline + 4s Treatment tests (`ScreenPct 80%`, `Lumen Lite`, `Shadows -1`, `Fog Grid 16`, `VSM Tess Off`, `AsyncCompute Off`) reporting GPU Mean/P95/P99, Frame Mean, 1% Low FPS, and CPU-limited verdicts.
- **Visual Before/After Viewport Validator:** One-shot on-demand `FViewport::ReadPixels` comparison (`64x36` downsampled grid) with automatic camera position/rotation and viewport resolution drift checks, reporting Mean Pixel Delta %, Max Delta %, and PSNR (dB).
- **GPU → VRAM & Streaming:** Dedicated RHI texture memory telemetry (`DedicatedVideoMB`, `AllocatedVramMB`, `StreamingTextureMB`, `NonStreamingTextureMB`, `TexturePoolBudgetMB`, headroom/over-budget alerts) kept strictly separate from System RAM, with reversible `r.Streaming.PoolSize` and mip-flush controls.

---

## 4. RAM Manager 2.1 — Memory Intelligence, Attribution & Leak Detective

Integrated into the **RAM** tab (positioned ahead of VFX so **Reports** remains last):

- **Overview & Guard:** Live process RAM, peak RAM, allocator stats (`FGenericMemoryStats`), 90-second median-filtered OLS + R² growth forecast with separate Process Budget vs. System RAM headroom and 5-second pressure hysteresis, 1-click reclamation (`Purge Unused & GC`, `Trim Allocator`, `Flush Streaming Mips`, `Audit Heavy Assets`), configurable **Auto-RAM Guard**, reversible memory CVars, `.ini` export, and **PerfDoctor Self-Overhead Monitor** (`Light`, `Balanced`, `Deep`, `Full` profiling levels).
- **Snapshots & Automatic Asset Memory Diff:** Capture labeled checkpoints (`Initial PIE`, `Level Load`, `Gameplay`, `Combat`, `UI / Menus`, `Custom`) and run side-by-side Asset Memory Diffs with filtering (`All`, `Added`, `Grew`, `Shrunk`, `Removed`), category filters, and sorting (`Abs Delta`, `Growth`, `Size`).
- **Asset Auditor & Reference Chain Inspector:** Audits loaded heavy assets across textures, meshes, animations, audio, and blueprints with a bounded, read-only `FReferencerFinder` Reference Chain Inspector (`Texture ← Material ← SkelMesh ← Actor`) to explain *why* an asset stays resident.
- **Leak Detective (Repeated Cycle Survivor Analysis):** Run baseline → spawn/unload cycles → survivor analysis to isolate assets and UObject classes that persist across repeated GC cycles.
- **Memory Time Machine & A/B Experiment Lab:** Filterable chronological timeline (`All`, `Spikes & Alerts`, `GC`, `Snapshots`, `Optimizations`) with automatic Spike Attribution (correlating RAM spikes with `OnActorSpawned`, GC pauses, and UObject deltas) plus Quick (`6s`), Standard (`15s`), and Extended (`30s`) reversible Memory A/B experiments reporting P95/P99 frame times and hitch counts.

---

## 5. Health Score Formula & Grading Transparency

PerfDoctor computes a live 0–100 Health Score (`FPerfHealthScores`) and maps it to a **GRD S–D** letter grade (`GetGradeLetter()`):

| Grade | Score Range | Severity Band |
| :--- | :--- | :--- |
| **S** | `>= 92` | Good |
| **A** | `82 – 91` | Good |
| **B** | `70 – 81` | Good (`>= 80`) / Warning (`70 – 79`) |
| **C** | `55 – 69` | Warning |
| **D** | `< 55` | Critical |

### Weighted Overall Formula & Frame-Budget Cap
```text
Overall = (CPU * 0.28) + (GPU * 0.28) + (Stability * 0.18) + (Scene * 0.14) + (VFX * 0.12)
```
- **Frame-Budget Cap (`<= 81`):** If `FrameBudgetPct > 115%`, `Overall` is capped at `Clamp(100 - (FrameBudgetPct - 100) * 0.75, 15, 81)`. Because Grade `A` starts at `82`, capping at `81` guarantees that a scene exceeding 115% of its frame budget (for example, 50 FPS on PC 60) can never receive an `A` or `S` grade.

### Sub-Score Deduction Breakdown (Each Starts at 100, Clamped 0–100)
| Sub-Score | Weight | Deductions Applied |
| :--- | :--- | :--- |
| **CPU** | `28%` | `MaxCpuPct > 65%` (`-0.85` per % over), Every-Frame Tickers over `EveryFrameTickBudget` (up to `-25`), `AlwaysTickOffscreen >= 5` (up to `-12`). |
| **GPU** | `28%` | `GPUBudgetPct > 65%` (`-0.90` per % over), `DynamicShadowLights` over `DynamicShadowLightBudget` (up to `-20`), `OverlappingShadowPairs >= 2` (up to `-14`), Texture + RT2D memory `> 95%` of streaming pool (`-10`). |
| **Stability** | `18%` | `RecentHitches * 12` (up to `-45`), `WorstSpikeMs / BudgetMs > 1.5` (`(ratio - 1.5) * 14`, up to `-45`). |
| **Scene** | `14%` | `DrawCalls` over `DrawCallBudget` (up to `-38`), HISM savings potential (`* 0.10`, up to `-18`), `HighMaterialMeshes` (up to `-12`), `MissingLODMeshes` (up to `-14`), `SmallPropShadowCasters` (up to `-12`), `InfiniteLifespanDecals >= 10` (up to `-12`), `Uncompressed + NoMip >= 3` (up to `-10`). |
| **VFX** | `12%` | Active particles over `ActiveParticleBudget` (up to `-35`), `SystemsWithParticleLights * 8` (up to `-24`), `SystemsMissingEffectType * 3` (up to `-18`), `UnpooledComponents >= 4` (up to `-20`), `LargeOverdrawRiskComponents * 4` (up to `-15`). |

---

## 6. Auto-Triage Technical Specification & Manual Tests

The **Auto-Triage Wizard** runs 6 sequential isolation stages during PIE in exact state-machine order:

| Stage | Name | CVars / ShowFlags Modified | Subsystem Isolated |
| :--- | :--- | :--- | :--- |
| 1 | `Baseline` | None (clean reference read) | Unmodified Frame, Game, and GPU ms baseline |
| 2 | `HalfRes` | `r.ScreenPercentage = 50.0` | Pixel fill-rate and shader-bound GPU cost |
| 3 | `Shadows` | `sg.ShadowQuality = 0` | VSM / CSM shadow depth and projection cost |
| 4 | `Lumen` | `r.DynamicGlobalIlluminationMethod = 0`, `r.ReflectionMethod = 0` | Lumen Global Illumination & Reflections |
| 5 | `Fog` | `r.Fog = 0` | Volumetric & Exponential Height Fog |
| 6 | `VFX` | `Viewport->EngineShowFlags.SetParticles(false)` + active VFX mute | Niagara & Cascade particle systems |

- **Measurement Methodology:** Each stage discards frames during its warmup window (`AutoTriageStageWarmupSec`) before averaging raw Frame, Game, and GPU ms samples. False hitch spikes triggered by CVar/shader transitions are suppressed via `SuppressHitchesForSeconds(CVarTransitionSuppressSec)`. Completed Auto-Triage results automatically feed into **GPU → Intelligence** as measured pass attribution.
- **Failure & Cancel Recovery:** `FinalizeCurrentAutoTriageStage()` restores each stage's original saved CVar immediately on exit. Canceling Auto-Triage or ending PIE invokes `CancelAutoTriage()` / `RestoreAllIsolationTests()` to cleanly restore all saved CVars and ShowFlags.
- **Manual Isolation Tests:** The Overview tab also provides individual reversible A/B toggles for HalfRes, Shadows, Lumen, Fog, and VFX so you can isolate one subsystem interactively without running the full 8-second sequence.

---

## 7. Seven Dedicated Editor Optimizer Tabs & Project Clean Up

Accessible under **Tools → PerfDoctor ▸ Editor Optimizers**, six tabs provide undoable **Preview → Select → Apply** fixes wrapped in `FScopedTransaction`, and one tab (**Material & Overdraw Auditor**) is a read-only diagnostic auditor.

| Editor Tab (1–7) | Target Scope | Undo (`Ctrl+Z`) | Key Limitations & Notes |
| :--- | :--- | :--- | :--- |
| **1. HISM Batcher** | Level Actors (`AStaticMeshActor` → HISM) | Full `Ctrl+Z` + Unbatch | Classifies each group (`Nanite (Auto)`, `HISM (N LODs)`, `ISM (1 LOD)`) and shows exact `Saved (Before->After)` draw calls; static mobility meshes only. |
| **2. Texture Optimizer** | Content Assets (`.uasset`) | Full `Ctrl+Z` (marks dirty) | Review Virtual Textures, UI icons, and LUTs before batch-capping max size. |
| **3. Lighting & Shadow Optimizer** | Level Actors | Full `Ctrl+Z` | Edits placed light instances (not Blueprint CDOs); verify hero/cinematic lights first. |
| **4. Mesh LOD, Nanite & Collision** | Content Assets (`.uasset`) | Full `Ctrl+Z` (marks dirty) | Nanite excludes unsupported translucent/deformable shaders; verify walkable ramps before simplifying collision. |
| **5. Actor Tick & Hard-Ref Auditor** | Level Actors (edits) + Blueprints (read-only diagnostics) | Full `Ctrl+Z` (actor ticks) | Blueprint hard-reference cleanup (Soft Object References) is advisory and performed in BP/C++. |
| **6. Material & Overdraw Auditor** | Read-Only Diagnostic | Non-destructive | Shader instruction counts reflect the active preview feature level. |
| **7. Animation & Skeletal Mesh Optimizer** | Level / PIE `USkeletalMeshComponent` | Full `Ctrl+Z` (Editor); temporary (PIE) | Fixed Bounds auto-skip physics-simulating meshes; Player Pawns are excluded by default. |

### Project & Editor Audit — Findings Catalog
| Finding Check | Severity & Default Threshold | Owner Scope | Undoable Auto-Fix (Single & Batch) |
| :--- | :--- | :--- | :--- |
| **Excessive Triangles / Nanite Candidate** | Critical (`> 50k` tris, non-Nanite; `MaxMeshTriangles`) / Minor (`>= 15k` tris; `NaniteCandidateMinTris`) | Asset (`StaticMesh`) | Yes — `EnableNanite` (`FScopedTransaction`; save asset) |
| **Nanite on Low-Poly / Nanite + Translucent** | Minor (`1–500` tris; `NaniteLowPolyMaxTris`) / Major (Translucent, Additive, or Modulate material on Nanite) | Asset (`StaticMesh`) | Yes — `DisableNanite` (`FScopedTransaction`; save asset) |
| **Missing LODs (1 LOD above MinTris)** | Critical (`>= 15k` tris) / Major (`>= 2,500` tris; `MissingLodMinTriangles`, non-Nanite, `<= 1` LOD) | Asset (`StaticMesh`) | Yes — `GenerateLODs` (4 LODs; save asset) |
| **Complex-As-Simple Collision** | Major (`>= 5,000` LOD0 tris) / Minor (`< 5,000` tris; `CTF_UseComplexAsSimple`) | Asset (`StaticMesh`) | Yes — `GenerateSimpleCollision` (save asset) |
| **Empty Static Mesh Actor(s)** | Minor (`>= 1` `AStaticMeshActor` with null StaticMesh; aggregated) | Actor (Level) | Yes — `DeleteEmptyStaticMeshActors` (save level) |
| **Repeated Mesh (`>= MinRepeatedForHISM`)** | Major (`>= 25` placements) / Minor (`>= 8` non-instanced placements; `MinRepeatedForHISM`) | Actor (Level) | Yes — `ConvertRepeatedToHISM` (save level) |
| **Oversized / NPOT / Missing Mips Texture** | Oversized: Major (`>= 4096` px) / Minor (`> 2048` px; `MaxTextureSize`); NPOT: Major (`>= 256` px, non-UI); No Mips: Major (`>= 512` px, `<= 1` mip, non-UI) | Asset (`Texture2D`) | Yes — `CapTextureMaxSize` / `FixNPOT` / `EnableMipmaps` (save) |
| **Incorrect Normal Compression / sRGB on Data Tex** | Normal: Major (non-`TC_Normalmap`); Data sRGB: Major (mask/roughness/metallic/normal with `sRGB = true`) | Asset (`Texture2D`) | Yes — `FixNormalMapCompression` / `DisableSRGB` (save) |
| **Texture Streaming Disabled in Project** | Critical (`bTextureStreaming = false` with `>= 15` audited textures) | Project Settings | Yes — `EnableTextureStreaming` (writes `DefaultEngine.ini`) |
| **Excessive Material Slots / Two-Sided Translucent / High Samplers** | Mat Slots: Critical (`>= 8`) / Major (`>= 5`; `MaxMaterialSlots`); Two-Sided Translucent/Additive: Major; Samplers: Minor (`> 12`; `MaxMaterialTextureSamps`) | Asset (Mesh / Material) | Advisory — Locate in Content Browser |
| **Excessive Movable Lights / High Lightmap Res / Empty or Dup Slots** | Movable Lights: Major (`> 8`/level; `MaxMovableLightsPerLvl`); Lightmap Res: Major (`>= 1024`) / Minor (`> 512`; `MaxLightmapResolution`); Empty/Dup Slots: Minor | Actor (Level) | Advisory — Focus actor in Level Viewport |
| **Blueprint Tick Enabled / Large BP Dependency Chain** | BP Tick: Minor (`bStartWithTickEnabled = true`); BP Deps: Major (`>= 70`, 2×) / Minor (`>= 35` refs; `MaxBpDependencies`) | Asset (`Blueprint`) | Advisory — Locate Blueprint in Content Browser |

### Separate Quick-Fix & Project Config Actions (`Tools → PerfDoctor ▸ Analysis & Next-Gen`)
- **Live / Menu Undoable Quick Fixes:** `Fix URO`, `Fix Light`, `Fix Small-Prop Shadows`, `Fix Decal Fade`, `Fix Missing Nanite WPO Disable Distance (35m)`, `Fix MegaLights Tiny Point Lights & Bounds`, and `Delete Empty Static Mesh Actors` apply `Ctrl+Z` undoable changes in Editor (or reversible live changes in PIE).
- **Project Configuration Action:** **Enable Project Texture Streaming** enables `r.TextureStreaming` and writes to `DefaultEngine.ini` (not one of the 7 optimizer tabs; reload level or restart Editor for a full streaming pool rebuild).
- **Read-Only Audits:** **Analyze Loaded Levels & Project**, **Run Memory Analyzer** (Textures / RT2D / StaticMeshes), **Scan Project Clean Up (`/Game`)**, and **Audit Nanite ProgRaster, WPO & MegaLights**.

---

## 8. Shipping-Safe Runtime Optimizer Components & Presets

### Choosing Between `UPerfDoctorUniversalOptimizer` and `UPerfDoctorNpcOptimizerComponent`
> **Important:** Attach only **one** runtime optimizer component per Actor/Character—never add both to the same Actor.

| Feature | `UPerfDoctorNpcOptimizerComponent` | `UPerfDoctorUniversalOptimizer` |
| :--- | :--- | :--- |
| **Best For** | Lightweight drop-in NPC & 2D/3D character crowds | Any Actor, Prop, Vehicle, or complex 3D/AAA Combat Character |
| **Tier System** | Fixed 4 waves (`Close`, `Mid`, `Far`, `Offscreen`) with direct distance fields (`15 m / 30 m / 60 m`) | Unlimited custom tiers via `UPerfDoctorOptPreset` DataAssets or 4 built-in presets (`OpenWorld`, `Horde`, `RpgTown`, `DedicatedServerShooter`) |
| **Stability & Anti-Flapping** | Direct distance/visibility checks + `1.0s` BeginPlay warmup guard | Hysteresis band (`HysteresisMeters`), Min Dwell Time (`MinDwellTimeSec`), and per-frame transition budget (`pd.TransitionBudgetPerFrame`) |
| **Optimized Systems** | Skeletal Meshes, Paper2D Flipbooks/Sprites, `CharacterMovement` (`MOVE_NavWalking`), `PathFollowing`, Actor Tick, Audio/Notifies | Everything in NPC Optimizer plus generic ticking components, `UTimelineComponent`, opt-in Distant AI Brain pause, `NetUpdateFrequency` scaling, opt-in Net Dormancy, and `bEnablePhysicsInteraction` reduction |
| **Safety & Compatibility** | Skips LeaderPose meshes; restores on `EndPlay` | Foreign-Write Guard (permanently yields externally modified properties) + automatic exclusions for GAS (`AbilitySystemComponent`), LeaderPose, Animation Budget Allocator, Motion Matching Hz floor, and Montage policies |
| **Combat & Important Events** | Distance-driven only | `WakeForImportantActivity()` (instant wake on damage/combat) + `bNotifyCritical` flag |
| **Multiplayer Sync** | Replicates 1 single `bool bIsOptimized` (server → clients) + optional local client visual refinement | Dynamic `NetUpdateFrequency` scaling per tier (`EPerfNetPillarStatus`) + `DedicatedServerShooter` preset |
| **Global Shipping CVars** | Controlled via component `bOptimizationEnabled` | Controlled globally in Shipping via `pd.Enabled` and 7 individual `pd.Pillar.*` CVars (`Anim`, `Tick`, `Movement`, `AI`, `Net`, `Audio`, `Physics`) |
| **Paper2D Support** | Built-in auto-detection (`PaperFlipbookComponent` / `PaperSpriteComponent`, zero hard dependency) | Not included (3D / general Actors) |
| **Built-In Debug / Benchmarking** | `bDebugMode` (non-destructive overlay material tint + 3D wave marker) | `StartABBenchmarkCapture()` (automated Baseline vs. Optimized CSV + JSON median/P95 export) |
| **AnimNotify Check Node** | `Can Trigger Close Range Notifies` (`CanTriggerCloseRangeNotifies()`) | `Should Fire Close Range Notifies` (`ShouldFireCloseRangeNotifies()`) |

### `UPerfDoctorUniversalOptimizer`
Attach to any Actor or Character Blueprint (all child Blueprints inherit it; attach only ONE optimizer component per actor).
- **Zero Tick Cost:** Runs on staggered `FTimerHandle` (`EvaluationIntervalSec = 0.25f`) with per-frame transition budgets (`pd.TransitionBudgetPerFrame = 24`).
- **Foreign-Write Guard:** Snapshots every property before first write; if gameplay code modifies a property externally, PerfDoctor permanently yields control of that property (`GetForeignWriteCount()`).
- **Built-In Exclusions:** Automatically skips `UAbilitySystemComponent` (GAS), LeaderPose chains, and Animation Budget Allocator meshes.
- **Physics Pillar (`pd.Pillar.Physics`):** Controls `UCharacterMovementComponent::bEnablePhysicsInteraction` (sets it to `false` when the active preset tier's `bDisablePhysicsInteraction` flag is `true`).

### Creating & Customizing `UPerfDoctorOptPreset` Data Assets
1. In the Content Browser, right-click → **Miscellaneous → Data Asset** → choose **`PerfDoctorOptPreset`**.
2. Configure global settings (`SignificanceSource`, `MontagePolicy`, `HysteresisMeters`, `MinDwellTimeSec`, `CombatRadiusMeters`, `MotionMatchingMinHz`) and add ordered `Tiers` (from closest Tier 0 to farthest). `ValidateAndSanitize()` automatically clamps and orders tier distances on edit.
3. Assign your asset to `PresetAsset` on `UPerfDoctorUniversalOptimizer` (if unassigned, `BuiltInPreset` is used automatically).

### Built-In Preset Tier Matrix
| Preset | Tier | Max Dist | Anim Hz | LOD | Tick / Move (s) | Net Hz | Shadows / Audio / Special |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenWorld** | `Hero` | `<= 15 m` | `Full (0)` | `LOD0` | `0.00 / 0.00` | `30 Hz` | Shadows ON, Audio ON |
| **OpenWorld** | `Near` | `<= 35 m` | `24 Hz` | `LOD1` | `0.03 / 0.03` | `20 Hz` | Shadows ON, NavWalk |
| **OpenWorld** | `Mid` | `<= 65 m` | `15 Hz` | `LOD2` | `0.06 / 0.06` | `10 Hz` | NavWalk, Freeze Offscreen |
| **OpenWorld** | `Far` | `<= 110 m` | `8 Hz` | `LOD2` | `0.12 / 0.10` | `5 Hz` | NavWalk, Freeze Offscreen |
| **OpenWorld** | `Horizon` | `> 110 m` | `3 Hz` | `LOD3` | `0.25 / 0.16` | `2 Hz` | NavWalk, Freeze Offscreen |
| **Horde** | `Near` | `<= 10 m` | `Full (0)` | `LOD0` | `0.00 / 0.00` | `30 Hz` | Shadows ON, Audio ON |
| **Horde** | `Mid` | `<= 22 m` | `20 Hz` | `LOD1` | `0.03 / 0.03` | `15 Hz` | NavWalk |
| **Horde** | `Far` | `<= 45 m` | `10 Hz` | `LOD2` | `0.08 / 0.08` | `8 Hz` | NavWalk, Freeze Offscreen |
| **Horde** | `Crowd` | `> 45 m` | `4 Hz` | `LOD3` | `0.15 / 0.12` | `4 Hz` | NavWalk, Freeze Offscreen |
| **RpgTown** | `Social` | `<= 25 m` | `Full (0)` | `LOD0` | `0.00 / 0.00` | `20 Hz` | Shadows ON, Audio ON |
| **RpgTown** | `Street` | `<= 60 m` | `18 Hz` | `LOD1` | `0.05 / 0.05` | `10 Hz` | NavWalk, Freeze Offscreen |
| **RpgTown** | `District` | `> 60 m` | `5 Hz` | `LOD2` | `0.20 / 0.15` | `3 Hz` | NavWalk, Freeze Offscreen, **Pause AI ON** |
| **DedicatedServerShooter** | `Combat` | `<= 25 m` | `Full (0)` | `LOD0` | `0.00 / 0.00` | `60 Hz` | Shadows ON, Audio ON |
| **DedicatedServerShooter** | `Engage` | `<= 60 m` | `30 Hz` | `LOD1` | `0.02 / 0.02` | `30 Hz` | Shadows ON, NavWalk |
| **DedicatedServerShooter** | `Support` | `<= 110 m` | `12 Hz` | `LOD2` | `0.06 / 0.06` | `12 Hz` | NavWalk, Freeze Offscreen |
| **DedicatedServerShooter** | `Distant` | `> 110 m` | `5 Hz` | `LOD3` | `0.12 / 0.10` | `5 Hz` | NavWalk, Freeze Offscreen |

### C++ Implementation Example (`UPerfDoctorUniversalOptimizer`)

#### `YourProject.Build.cs`
```csharp
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "PerfDoctor" });
```

#### `MyEnemyCharacter.h`
```cpp
#pragma once

#include "GameFramework/Character.h"
#include "PerfDoctorUniversalOptimizer.h"
#include "MyEnemyCharacter.generated.h"

UCLASS()
class AMyEnemyCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    AMyEnemyCharacter();
    virtual void BeginPlay() override;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Optimization")
    TObjectPtr<UPerfDoctorUniversalOptimizer> PerfOptimizer;

    UFUNCTION()
    void HandlePerfTierChanged(int32 NewTierIndex, FName TierName);

    UFUNCTION(BlueprintCallable, Category = "Combat")
    void OnEnterCombatOrTakeDamage();

    UFUNCTION(BlueprintCallable, Category = "Audio")
    void PlayFootstepFX();

    UFUNCTION(BlueprintCallable, Category = "Benchmark")
    void RunBenchmark();
};
```

#### `MyEnemyCharacter.cpp`
```cpp
#include "MyEnemyCharacter.h"

AMyEnemyCharacter::AMyEnemyCharacter()
{
    PrimaryActorTick.bCanEverTick = false;

    PerfOptimizer = CreateDefaultSubobject<UPerfDoctorUniversalOptimizer>(TEXT("PerfOptimizer"));
    PerfOptimizer->BuiltInPreset = EPerfBuiltInPreset::DedicatedServerShooter;
    PerfOptimizer->EvaluationIntervalSec = 0.25f;
    PerfOptimizer->PerActorDistanceScale = 1.0f;
}

void AMyEnemyCharacter::BeginPlay()
{
    Super::BeginPlay();

    if (PerfOptimizer)
    {
        PerfOptimizer->OnTierChanged.AddDynamic(this, &AMyEnemyCharacter::HandlePerfTierChanged);
    }
}

void AMyEnemyCharacter::HandlePerfTierChanged(int32 NewTierIndex, FName TierName)
{
    // Optional: toggle custom gameplay VFX or overhead widgets per tier
}

void AMyEnemyCharacter::OnEnterCombatOrTakeDamage()
{
    if (PerfOptimizer)
    {
        PerfOptimizer->WakeForImportantActivity();
    }
}

void AMyEnemyCharacter::PlayFootstepFX()
{
    if (!PerfOptimizer || PerfOptimizer->ShouldFireCloseRangeNotifies())
    {
        // Spawn close-range footstep sound / decal
    }
}

void AMyEnemyCharacter::RunBenchmark()
{
    UPerfDoctorUniversalOptimizer::StartABBenchmarkCapture(this, 5.0f);
}
```

### `UPerfDoctorNpcOptimizerComponent`
Lightweight 4-wave NPC optimizer with defaults `Close <= 15m`, `Mid <= 30m` (`20 Hz`, `LOD1`), `Far <= 60m` (`8 Hz`, `LOD2`), and `Offscreen > 60m`:
- Scales Skeletal Mesh URO, Forced LODs, Fixed Bounds, Dynamic Shadows, `MOVE_NavWalking`, and Movement Tick intervals while keeping Behavior Trees running.
- Gates close-range Anim Notifies (`CanTriggerCloseRangeNotifies()` / `OnCloseRangeNotifiesChanged`) and mutes distant `UAudioComponent` loops.
- **Paper2D:** Auto-detects `PaperFlipbookComponent` and `PaperSpriteComponent` with zero hard Paper2D plugin dependency.
- **Debug Mode (`bDebugMode`):** Applies a non-destructive overlay tint (`DebugOverlayMaterial`) and optional 3D wave marker without modifying base materials.

---

## 9. Multiplayer & Dedicated-Server Architecture

- **Server-Authoritative Sync (`UPerfDoctorNpcOptimizerComponent`):** The server evaluates distance and replicates a single `bool bIsOptimized` (`GetLifetimeReplicatedProps`) to clients for negligible network bandwidth. With `bRefineVisualWavesLocallyOnClients = true`, each client refines visual waves (`Mid`, `Far`, `Offscreen`) relative to its own local camera while AI and movement remain server-authoritative.
- **Dynamic Network Scaling (`UPerfDoctorUniversalOptimizer`):** The `DedicatedServerShooter` preset keeps combat responsive (`60 Hz` net updates in `Combat <= 25m`) while dynamically stepping down `NetUpdateFrequency` (`30 → 12 → 5 Hz`) at distance (`GetNetPillarStatus()` returns `EPerfNetPillarStatus`). Call `WakeForImportantActivity()` on damage, aggro, or weapon fire to wake immediately from opt-in net dormancy.
- **Dedicated-Server Checklist:** Keep the `PerfDoctor` runtime module enabled in `.uproject` (and `"PerfDoctor"` in `<YourProject>.Build.cs` for C++), verify `bReplicates = true` on networked NPCs, test under Multi-Process PIE / Dedicated Server PIE, and use `pd.Enabled 0` or `pd.Pillar.Net 0` for instant live-server emergency overrides.

---

## 10. Console Commands, CVars & Emergency Overrides

### Core Profiler, Next-Gen & Crowd Commands (Non-Shipping)
| Command / CVar | Default | Description & Values | Reset / Example |
| :--- | :--- | :--- | :--- |
| `PerfDoctor.Pins` | Off | Toggle 3D viewport pins over offending PIE actors. | `PerfDoctor.Pins` / `PerfDoctor.Restore` |
| `PerfDoctor.AutoTriage` | — | Run 8s 6-stage automated isolation benchmark (`Baseline → HalfRes → Shadows → Lumen → Fog → VFX`). | Auto-restores on completion/cancel |
| `PerfDoctor.Audit` | — | Trigger immediate full-world department audit. | `PerfDoctor.Audit` |
| `PerfDoctor.ClearHitches` | — | Clear recorded hitch forensics history. | `PerfDoctor.ClearHitches` |
| `PerfDoctor.SaveLog` | — | Write timestamped optimization summary to `Saved/PerfDoctor/`. | `PerfDoctor.SaveLog` |
| `PerfDoctor.ResetSession` | — | Reset session averages & hitches for clean A/B testing. | `PerfDoctor.ResetSession` |
| `PerfDoctor.Restore` | — | Restore all muted ticks, VFX, isolation tests, and CVar overrides. | `PerfDoctor.Restore` |
| `PerfDoctor.MiniHud` | Off | Toggle top-center FPS & Health Score pill during PIE. | `PerfDoctor.MiniHud` |
| `PerfDoctor.CrowdAnim` | `0` | Live 4-wave crowd optimizer: `0=Off`, `1=Low`, `2=Balanced`, `3=Max (100+)`, `4=Custom`. | `PerfDoctor.CrowdAnim 2` / Reset: `0` |
| `PerfDoctor.LumenLite` | Off | Reversible live A/B toggle for Lumen Lite settings. | Toggle again or `PerfDoctor.Restore` |
| `PerfDoctor.MegaLights` | Off | Reversible live A/B toggle for MegaLights. | Toggle again or `PerfDoctor.Restore` |
| `PerfDoctor.AsyncCompute` | Off | Reversible live A/B toggle for RDG Async Compute Guard. | Toggle again or `PerfDoctor.Restore` |
| `PerfDoctor.LiveWpo` | `0` | Live reversible Nanite WPO Disable Distance override in cm (e.g., `2500`). | `PerfDoctor.LiveWpo 2500` / `PerfDoctor.Restore` |
| `PerfDoctor.SmallPropRadiusCm` | `45.0` | Bounding-radius threshold (cm, clamped `5–500`) for small shadow-caster flagging. | `PerfDoctor.SmallPropRadiusCm 45` |
| `PerfDoctor.VfxOverdrawRadiusCm` | `350.0` | Bounding-radius threshold (cm, clamped `50–5000`) for VFX overdraw flagging. | `PerfDoctor.VfxOverdrawRadiusCm 350` |
| `PerfDoctor.SessionLogDurationSec` | `30.0` | Auto-save interval (seconds) for session logs in `Saved/PerfDoctor/`. | `PerfDoctor.SessionLogDurationSec 30` |

### GPU Optimizer 2.0 Commands (Non-Shipping)
| Command | Default | Description & Values | Reset / Example |
| :--- | :--- | :--- | :--- |
| `PerfDoctor.GPU.Status` | — | Print GPU Optimizer 2.0 bottleneck classification, percentiles (Mean/P95/P99, 1% Low), PSO state, and Governor status. | `PerfDoctor.GPU.Status` |
| `PerfDoctor.GPU.Governor [0\|1]` | `0` | Enable or disable the Bottleneck-Aware GPU Governor (acts only when GPU-bound; pauses when CPU-bound). | `PerfDoctor.GPU.Governor 1` / Reset: `0` |
| `PerfDoctor.GPU.Restore` | — | Restore all GPU Governor CVars and reset the viewport diagnostic viewmode to `Lit`. | `PerfDoctor.GPU.Restore` |

### RAM Manager 2.1 Commands (Non-Shipping)
| Command | Default | Description & Values | Reset / Example |
| :--- | :--- | :--- | :--- |
| `PerfDoctor.RAM.GC` | — | Purge unused assets and run full Garbage Collection with freed-MB delta tracking. | `PerfDoctor.RAM.GC` |
| `PerfDoctor.RAM.Trim` | — | Trim allocator caches (`GMalloc->Trim`) and log recovered memory. | `PerfDoctor.RAM.Trim` |
| `PerfDoctor.RAM.Audit` | — | Run heavy loaded-asset memory audit across Textures, Meshes, Animations, Audio, and Blueprints. | `PerfDoctor.RAM.Audit` |
| `PerfDoctor.RAM.Snapshot [Label]` | — | Capture a labeled RAM & asset residency checkpoint for Automatic Asset Memory Diff. | `PerfDoctor.RAM.Snapshot Combat` |
| `PerfDoctor.RAM.Profile [0\|1\|2]` | `0` | Apply reversible memory optimization profile (`0=Default`, `1=Balanced`, `2=Memory Saver`). | `PerfDoctor.RAM.Profile 1` |
| `PerfDoctor.RAM.Restore` | — | Restore all PerfDoctor-managed RAM & Streaming CVars safely (conflict-aware). | `PerfDoctor.RAM.Restore` |

### PULSE Perceptual-Utility & Occlusion Commands
| Command / CVar | Scope | Syntax / Default | Description |
| :--- | :--- | :--- | :--- |
| `PerfDoctor.PULSE` | **Shipping-Safe** | `1\|0` | Enables/disables PULSE crowd scheduling on any non-player `ACharacter` actor in the active world (alongside `MassCrowd` entities). |
| `PerfDoctor.PULSE.Range` | **Shipping-Safe** | `20\|25\|30` (def `25`) | Sets PULSE 360-degree near visibility radius in meters (clamped `10–120m`). |
| `PerfDoctor.PULSE.Occlusion` | Non-Shipping | `0\|1\|hzb\|hw` | Toggles dynamic occlusion culling or switches `r.HZBOcclusion` between HZB and hardware queries. |
| `PerfDoctor.PULSE.DebugCam` | Non-Shipping | *(command)* | Toggles UE WASD Debug Camera and locks PULSE frustum + occlusion cutout to Player Camera. |
| `PerfDoctor.PULSE.InspectFrustum` | Non-Shipping | *(command)* | Locks PULSE culling to Player Camera and draws frustum wedge + occlusion cutout. |
| `PerfDoctor.PULSE.Stats` | Non-Shipping | *(command)* | Prints current PULSE crowd scheduling telemetry summary to Output Log. |
| `PerfDoctor.PULSE.DumpCSV` | Non-Shipping | *(command)* | Exports up to 600 frames of PULSE telemetry to `Saved/PerfDoctor/PULSE_Benchmark.csv`. |

### Shipping-Safe Runtime Optimizer CVars (All Build Configurations)
| CVar | Default | Build Scope | Description | Reset |
| :--- | :--- | :--- | :--- | :--- |
| `pd.Enabled` | `1` | **Shipping-Safe** | Master switch for `UPerfDoctorUniversalOptimizer`; `0` synchronously restores all non-foreign properties. | `pd.Enabled 1` |
| `pd.Pillar.Anim` | `1` | **Shipping-Safe** | Enable/disable skeletal animation URO, LOD, and offscreen freeze pillar. | `pd.Pillar.Anim 1` |
| `pd.Pillar.Tick` | `1` | **Shipping-Safe** | Enable/disable Actor, generic component, and Timeline tick throttling pillar. | `pd.Pillar.Tick 1` |
| `pd.Pillar.Movement` | `1` | **Shipping-Safe** | Enable/disable `CharacterMovement` / `PathFollowing` throttling and `MOVE_NavWalking`. | `pd.Pillar.Movement 1` |
| `pd.Pillar.AI` | `1` | **Shipping-Safe** | Enable/disable opt-in distant AI `BrainComponent` pausing. | `pd.Pillar.AI 1` |
| `pd.Pillar.Net` | `1` | **Shipping-Safe** | Enable/disable dynamic `NetUpdateFrequency` scaling and opt-in net dormancy. | `pd.Pillar.Net 1` |
| `pd.Pillar.Audio` | `1` | **Shipping-Safe** | Enable/disable distant `UAudioComponent` volume muting and notify gating. | `pd.Pillar.Audio 1` |
| `pd.Pillar.Physics` | `1` | **Shipping-Safe** | Enable/disable distant `UCharacterMovementComponent::bEnablePhysicsInteraction` reduction. | `pd.Pillar.Physics 1` |
| `pd.TransitionBudgetPerFrame` | `24` | **Shipping-Safe** | Caps distant tier demotions per frame for smooth frame pacing (promotions closer to player are never throttled). | `pd.TransitionBudgetPerFrame 24` |

### Persisting Runtime Settings in `DefaultEngine.ini`
- Add Shipping-safe runtime optimizer CVars (`pd.*`) and persistent threshold CVars (`PerfDoctor.SmallPropRadiusCm`, `PerfDoctor.VfxOverdrawRadiusCm`, `PerfDoctor.SessionLogDurationSec`) plus streaming/GC CVars under `[SystemSettings]` in `Config/DefaultEngine.ini` (most `PerfDoctor.*` entries above are interactive DEV/PIE console commands, not `.ini` CVars).
- Project-level Unreal renderer flags (such as `r.TextureStreaming=True`) belong under `[/Script/Engine.RendererSettings]`; editor analysis thresholds save separately to `Config/DefaultEditorPerProjectUserSettings.ini`.

### Emergency & Debug Overrides
- **Instant Live Rollback (Shipping or Dev):** Run `pd.Enabled 0` to synchronously restore all non-foreign actor properties, or disable a single pillar (e.g., `pd.Pillar.Net 0` or `pd.Pillar.Anim 0`) while keeping other pillars active.
- **Editor / PIE Reset:** Run `PerfDoctor.Restore`, `PerfDoctor.GPU.Restore`, or `PerfDoctor.RAM.Restore` to revert isolation CVars, ShowFlags, diagnostic viewmodes, muted VFX, and throttled ticks.
- **Visual Debug Overlay:** Enable `bDebugMode = true` on `UPerfDoctorNpcOptimizerComponent` to visualize waves via non-destructive overlay material tint + 3D world marker.

---

## 11. Overhead, Saved Logs, Edge Cases, Troubleshooting & Updates

### Diagnostic vs. Shipping Runtime Overhead
- **Non-Shipping Diagnostics (`#if !UE_BUILD_SHIPPING`):** Stripped completely from Shipping builds (`0 ms` / `0 bytes`). In Editor/PIE, Auto Audit runs a periodic world scan every `5.0s`; turning Auto Audit **OFF** switches to manual **Audit** clicks for near-zero idle overhead. RAM Manager 2.1 includes a live **Self-Overhead Monitor** (`Light`, `Balanced`, `Deep`, `Full`) so you can verify PerfDoctor's own sampling cost directly.
- **Shipping-Safe Runtime Components:** `UPerfDoctorUniversalOptimizer` and `UPerfDoctorNpcOptimizerComponent` have **zero `TickComponent` cost**, running on staggered `FTimerHandle` intervals (`0.25s` default) with `pd.TransitionBudgetPerFrame = 24`. Live crowd mode processes meshes in time-sliced batches (`64 meshes/frame`). Measure exact ms impact on your own scene and target hardware using `StartABBenchmarkCapture()`.

### Saved Log & Benchmark Export Formats
- **Session Logs (`Saved/PerfDoctor/`):** Auto-saved every `PerfDoctor.SessionLogDurationSec` (`30s`) as plain-text timestamped summaries containing FPS, 1% Low, peak Game/Render/GPU ms, draw calls, VFX, RAM peaks, and hitch counts.
- **Runtime A/B Capture (`StartABBenchmarkCapture`):** Exports structured CSV + JSON files (`FPerfABCaptureResult`: `BaselineMedianMs`, `BaselineP95Ms`, `OptimizedMedianMs`, `OptimizedP95Ms`, `ImprovementPct`, `ExportedCsvPath`, `ExportedJsonPath`).

### Edge Cases & Engine System Interactions
- **World Partition / Level Streaming:** Runtime components register timers in `BeginPlay` and clean up automatically in `EndPlay` as cells stream in and out.
- **Chaos Physics:** `bComponentUseFixedSkelBounds` automatically skips physics-simulating meshes; `pd.Pillar.Physics` only toggles `UCharacterMovementComponent::bEnablePhysicsInteraction`.
- **GAS, LeaderPose & Animation Budget Allocator:** Automatically detected and excluded by `InspectOwnerAndCompatibility()` so abilities and modular character chains remain intact.
- **Custom `USkeletalMeshComponent` / AnimBPs:** Compatible out of the box; if custom C++/BP code modifies a tracked property externally, the **Foreign-Write Guard** detects it and permanently yields control of that property (`GetForeignWriteCount()`).

### Troubleshooting & Recovery
- **CVars or Viewmodes stuck after a crash or interrupted PIE session:** Run `PerfDoctor.Restore` and `PerfDoctor.GPU.Restore` (or restart PIE).
- **NPCs do not appear in Animation & Skeletal Mesh Optimizer:** Check **Exclude Player Pawns (Safety)** and scan filters; for runtime-spawned NPCs, run the scan while PIE is active.
- **Gameplay code conflicts with runtime optimizer:** Inspect `GetForeignWriteCount()` or call `RestoreAllSynchronously()` / `pd.Enabled 0`.
- **Reverting Editor Optimizer asset changes:** Press `Ctrl+Z` (**Revert / Undo Last**) immediately in the Editor, or revert modified `.uasset` files in Git/Perforce before saving.

### Safe Upgrades, Backups & Uninstalling
- **Upgrading (Project or Fab Engine Install):** Commit or back up your project in Git/Perforce, close Unreal Editor, replace the plugin at `<Project>/Plugins/PerfDoctor/` **or** `<UE_5.8>/Engine/Plugins/Marketplace/PerfDoctor/`, delete `Intermediate/`, regenerate Visual Studio project files, and rebuild.
- **Uninstalling:** Remove `UPerfDoctorUniversalOptimizer` / `UPerfDoctorNpcOptimizerComponent` components and any `UPerfDoctorOptPreset` references from Blueprints and C++ first, remove `"PerfDoctor"` from `<YourProject>.Build.cs` (if added), disable `PerfDoctor` in `.uproject`, and delete the plugin folder from `<Project>/Plugins/PerfDoctor/` or `<UE_5.8>/Engine/Plugins/Marketplace/PerfDoctor/`.

---

## 12. Recommended Optimization Workflow, FAQ & Changelog

### Recommended Optimization Workflow
1. **Measure (~2 min):** Open **Tools → PerfDoctor ▸ PerfDoctor Window**, select your target budget preset, and start PIE.
2. **Diagnose Bottleneck (~2 min):** Check **Overview** and **GPU → Intelligence** to confirm whether you are CPU-limited or GPU-limited, then run the 8-second **Auto-Triage Wizard** to measure exact GPU pass attribution.
3. **Validate GPU & Memory Changes (~3 min):** Use the **GPU A/B Experiment Lab** + **Visual Validator** (keeping camera fixed) to verify GPU ms wins and PSNR quality, and use **RAM → Snapshots & Diff** / **Leak Detective** to catch memory growth or retained assets.
4. **Fix Static/Editor Bottlenecks (~5 min):** Open the relevant undoable tabs under **Tools → PerfDoctor ▸ Editor Optimizers** (HISM Batcher, Lighting & Shadow Optimizer, Texture Optimizer, Mesh LOD/Nanite) and apply fixes via **Preview → Select → Apply**.
5. **Optimize Runtime Crowds (~2 min):** Attach `UPerfDoctorUniversalOptimizer` (or `UPerfDoctorNpcOptimizerComponent`) to your base NPC/Enemy Blueprint and select a preset.
6. **Verify (~2 min):** Run `StartABBenchmarkCapture` to compare Baseline vs. Optimized median and P95 frame times in CSV/JSON.

### Frequently Asked Questions
- **Does PerfDoctor add profiler overhead to my Shipping build?** No. All profiler UI, GPU Intelligence, RAM Manager, hitch forensics, and editor modules compile out under `#if !UE_BUILD_SHIPPING`. Only the lightweight Shipping-safe runtime components and `pd.*` CVars remain.
- **Will PerfDoctor overwrite my gameplay code's custom tick rates or LODs?** No. The Foreign-Write Guard snapshots each property before first write and permanently yields any property modified externally by your game code.
- **Does the GPU Governor degrade visuals when my game is CPU-bound?** No. The Bottleneck-Aware GPU Governor monitors Game, Render, and RHI thread timings and automatically pauses (`PAUSED (CPU-BOUND)`) whenever the CPU is limiting FPS.
- **Which tools actually modify assets, levels, or config files?** Six of the seven standalone Editor Optimizer tabs apply `Ctrl+Z` undoable changes (Material & Overdraw Auditor is read-only). Quick fixes (`Fix URO`, `Fix Light`, `Fix Small-Prop Shadows`, `Fix Decal Fade`, `Delete Empty Static Mesh Actors`) also apply undoable Editor edits (or reversible PIE changes), while `Enable Project Texture Streaming` writes to `DefaultEngine.ini`.
- **Does it support World Partition and large open worlds?** Yes. Runtime components manage timers cleanly in `BeginPlay`/`EndPlay` as cells stream in and out, and the `OpenWorld` preset scales across 5 tiers from `15 m` to `150+ m`.
- **Can I use Unreal's `AnimationBudgetAllocator` alongside PerfDoctor?** Yes. `UPerfDoctorUniversalOptimizer` auto-detects meshes managed by `AnimationBudgetAllocator` and skips animation overrides on them while still optimizing other pillars (Tick, Movement, Net, Audio, Physics).
- **Is full C++ source code included?** Yes. PerfDoctor ships as a C++ plugin (`PerfDoctor`, `PerfDoctorCrowd`, and `PerfDoctorEditor` modules) with full source code you can inspect or extend.

### Changelog — v1.0.0
- **Live 8-Tab Slate Profiler:** `Overview | Hitches | CPU | GPU | RAM | VFX | PULSE | Reports` with four-lane frame pipeline telemetry, `GRD S–D` Health Score (capped at `<= 81` above 115% frame budget), platform budget presets (`PC 60`, `Comp 120`, `Console 60`, `Deck 40`), 6-stage Auto-Triage Wizard, Manual Isolation Tests, and exact-frame Hitch Forensics.
- **GPU Optimizer 2.0 (`GPU → Intelligence` & `VRAM & Streaming`):** Real-time GPU bottleneck classification, measured vs. estimated pass attribution, Shader & PSO hitch correlation, PIE/Standalone diagnostic viewmode toggles, Bottleneck-Aware GPU Governor, 4s+4s GPU A/B Experiment Lab, Visual Before/After Viewport Validator (PSNR + camera drift check), and dedicated RHI VRAM diagnostics separate from System RAM.
- **RAM Manager 2.1 (`RAM` Tab):** Live process RAM & allocator telemetry, 90s median-filtered OLS + R² forecasting, Auto-RAM Guard, Snapshot Checkpoints with Automatic Asset Memory Diff, bounded read-only Reference Chain Inspector, Leak Survivor Analysis, Quick/Standard/Extended Memory A/B Lab, Self-Overhead Monitor, and filterable Memory Time Machine.
- **Crowd Animation & PULSE:** Updated 4-wave Crowd modes (`Low`, `Balanced`, `Max`, `Custom`) plus PULSE perceptual-utility LOD & occlusion controls.
- **Consolidated Editor Suite (`Tools → PerfDoctor ▸`):** Seven standalone Editor Optimizer tabs (including upgraded HISM Batcher with `Nanite (Auto)` / `HISM` / `ISM` classification and accurate Before→After draw-call counts), Editor Analysis & Clean Up audits, and UE 5.6–5.8 Next-Gen Renderer Auditor.
- **Shipping-Safe Runtime Optimization:** `UPerfDoctorUniversalOptimizer` (4 built-in presets + custom `UPerfDoctorOptPreset` DataAssets, Foreign-Write Guard, GAS/LeaderPose/AnimBudget exclusions, `pd.*` CVars, CSV/JSON A/B benchmark capture) and `UPerfDoctorNpcOptimizerComponent` (4-wave NPC/Paper2D optimizer with single-bool multiplayer sync and non-destructive Debug Mode).
