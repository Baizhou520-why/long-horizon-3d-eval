# Long-Horizon 3D Eval

Evaluation harness for long-horizon agents in AI-assisted 3D scene pipelines (Fin de Siècle Lab).

## What it measures
- State consistency across dozens of tool calls (blockout → geometry → materials → lighting → render)
- Silent drift from signed-off blockout
- Re-verification overhead: share of agent turns spent re-checking state

## How
- Versioned scene files, fixed cameras and frame sets
- Automated frame-level QA: pixel-diff vs reference frames, geometry/material checklists, render-time budgets
- Physics and render simulation scoring
- Per-stage pass/fail rubric, report in minutes

## Also covered
- Hardware-in-the-loop: assets to fabrication, PCB/embedded control, sensor calibration
- Long-horizon software engineering with automated tests and acceptance checks

Structured failure logs from real runs are published with results.
