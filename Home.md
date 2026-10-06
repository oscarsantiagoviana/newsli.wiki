# new-sli wiki

A research proof-of-concept that offloads NVIDIA's DLSS-NR neural denoise
(the ray-reconstruction-class model, NGX feature 18) to a **second GPU in
a separate process**, and composes its correction back onto the game's
frame — around the game's own DLSS Super Resolution, never replacing it.

This is a personal laboratory. It is not a product, not tuned for optimal
performance, and not affiliated with NVIDIA. The [repository
README](https://github.com/oscarsantiagoviana/newsli) covers the project
pitch, install, licensing and the proprietary-NVIDIA-components table;
**this wiki is the technical documentation**: architecture, pipelines,
measurement, and the round-by-round engineering history.

## How it works (in one screen)

Every presented frame keeps its **own** denoise. The finished (upscaled)
frame is sealed into cross-adapter shared buffers right after the game's
DLSS evaluate, a worker process (`sli_engine.exe`) on the second GPU runs
the NR model, and the resulting display-domain correction is multiplied
onto **that same frame** inside Present — a same-frame gate. If anything
fails anywhere, the correction is neutral (gain 1.0): the game's frame
ships untouched — fail-open, never a stale verdict from an older frame.

```
game (GPU 1)                      engine (GPU 2, own process)
├─ DX12 render + game's DLSS SR   ├─ receives sealed frame + guides
├─ Evaluate: seal copy into  ────► │   (cross-adapter shared heap)
│  shared transport               ├─ DLSS-NR model (vendor runtime)
├─ Present gate:                  ├─ decode -> display-domain GAIN
│  wait for THIS frame's gain ◄───┤
│  multiply over backbuffer       └─ fail -> unity gain (frame untouched)
└─ real Present
```

Key properties:

- **One interception point** — the SuperSampling evaluate. Every other
  NGX call is forwarded untouched to the real driver NGX.
- **Same-frame gate at Present** — the frame shown always carries its own
  NR verdict (no stale verdicts, no frame skipping).
- **Fail-open** — any failure anywhere degrades to the native game frame.
- **Live, explained control** — the panel exposes every parameter bounded,
  with plain-language help (what it does / what the engine really
  receives / the side effect of deviating). F6 panel, F7 offload⇄native
  A/B, F8 reset.

## Quick start (summary)

1. Build (or take a release) and run `sli_installer.exe` → pick the
   game's folder. **Zero trace**: no registry, no system state, nothing
   outside the chosen folder — and uninstall removes everything deployed
   and deletes itself.
2. Provide the two NVIDIA runtime DLLs (user-provided; see the README's
   *Proprietary NVIDIA components* table for files, hashes, placement).
3. Launch the game, launch `sli_panel.exe`, F6 → enable **Offload to
   second GPU** and **Neural rendering**.
4. **F7** toggles the offload⇄native A/B; the built-in **Test split**
   paints the NR edit against native across a movable seam.

Details, hotkeys and troubleshooting: [Runbook](13-runbook).

## Where to read what

| Topic | Page |
|---|---|
| Why the project exists, goals, ground rules | [01 vision-and-goals](01-vision-and-goals) |
| System architecture (host proxy, engine, transport, FSM) | [02 architecture](02-architecture) |
| The NR pipeline (encode → model → decode → compose) | [04 nr-pipeline](04-nr-pipeline) |
| Running the vendor DLSS-NR runtime in-process | [07 vendor-nr-runtime](07-vendor-nr-runtime) |
| Performance numbers | [09 benchmarks](09-benchmarks) |
| Fidelity and verification method | [10 fidelity-validation](10-fidelity-validation), [17 verification](17-verification) |
| Known-bug catalog with root causes | [08 bug-catalog](08-bug-catalog) |
| Operating the panel / ctl | [16 panel-design](16-panel-design) |
| Glossary of terms | [14 glossary](14-glossary) |
| Engineering history, round by round | [05 historical-worklog](05-historical-worklog) |
| Reference projects and what was adopted | [15 fork-reference](15-fork-reference) |
| Publishing/licensing stance | [18 publishing-and-licensing](18-publishing-and-licensing) |
| Retired lines (own weights / TRT) | [03 weights-extraction](03-weights-extraction), [06 tensorrt-engine](06-tensorrt-engine) |

Round-specific deep dives (R78 present gate, R82 stabilization, R84 ghost
round, R89/R90 audits, …) are pages 17-28 — see the sidebar.
