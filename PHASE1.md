# Phase 5 — 1D gas dynamics

**Goal:** upgrade the air path from 0D filling/emptying to **1D gas dynamics**, so pressure waves propagate in the runners and pipes. This is the big fidelity payoff — runner length, cam timing/overlap, and exhaust scavenging start to matter the way they do in reality.

**Stack:** Rust, extending `enginesim-core`.

> This brief is deliberately lighter than Phases 0–4 because it's further out and the numerical-scheme choice is best finalised with the working core in front of you. Refine it (and re-confirm with the user) when you reach it. It is the most demanding phase.

## Scope

- Implement a **`Pipe1D` node** that satisfies the same node/edge contract as the existing `Volume` node (this is the payoff of building the component network from Phase 0 — it should be an addition, not a rewrite).
- Discretise the duct into N cells; solve the **1D Euler equations** (mass, momentum, energy) along the pipe.
- Pick and document a numerical scheme (candidates: Lax-Wendroff with flux limiting, or a Riemann/Godunov-based scheme). Respect the **CFL condition** for stability; allow sub-stepping the pipe solver relative to the crank-angle step if needed.
- Boundary conditions: junctions to volume nodes (plenum, cylinder via valve, ambient). Handle valve open/close as moving boundary conditions.
- Let the user configure **runner/primary lengths and diameters**; demonstrate that changing them shifts the torque curve (resonant tuning peaks).

## Out of scope

The education layer (Phase 6). Don't gold-plate the scheme — get a stable, physically-correct solver first.

## Acceptance criteria

1. Swapping a runner's `Volume` node for a `Pipe1D` node requires **no change to the solver or the cylinder/valve code** — confirms the interface held. (If it doesn't, the Phase 0 abstraction failed and needs addressing.)
2. The 1D solver is **stable** across the rpm range (no blow-up, CFL respected) and conserves mass/energy to tolerance in a closed-pipe test.
3. Changing runner length **measurably shifts the torque curve** (a tuned-length peak appears and moves with length) — the headline 1D effect.
4. Cam overlap now produces visible **scavenging** effects on trapped mass / residuals.
5. With 1D enabled, the engine still validates within tolerance against the same real-engine targets (it should improve, not break, fidelity).

## Notes

- Real-time will get expensive here. It's fine to decouple from wall-clock and run dyno pulls faster/slower than real time; just keep results deterministic.
- Confirm the scheme choice and cell count vs. accuracy/performance tradeoff with the user before committing heavily.

When all criteria pass: tick Phase 5, log it, report, and **stop for review.**
