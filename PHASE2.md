# Phase 4 — Forced induction (turbo) + Barra validation

**Goal:** add forced induction with real boost-control behaviour, then validate the whole stack against real turbo Barra dyno data.

**Stack:** Rust, extending `enginesim-core` (air path) and `enginesim-ecu` (boost control).

## Scope

- **Turbo model:** compressor (pressure ratio vs corrected mass flow vs efficiency islands — a real **compressor map**), turbine, shaft inertia (→ spool lag), driven by exhaust energy.
- **Wastegate** + **intercooler** (effectiveness model dropping charge temp, with a pressure-drop penalty).
- **Boost control:** tunable **target-boost table** and a **closed-loop PID** on wastegate duty (must overshoot/oscillate if mis-tuned).
- Integrate boost into the existing air-path component network (it's just more nodes/edges feeding the plenum).
- Knock interaction: boost + IAT now strongly drive knock — the Phase 3 knock model must respond correctly (this is the real reason tuners chase intercooling and octane).

## Validation target: turbo Barra (XR6 Turbo)

Use real published dyno data for a turbo Barra (stock and a common mod state). **Look up and record the actual figures** for the variant modelled — do not rely on memorised numbers.

- Stock-ish target should land within **~15%** of the documented flywheel figure at the right rpm/boost.
- A boost increase should raise power realistically *and* bring on knock earlier if octane/IAT aren't addressed — verifying the cause-and-effect is physical, not scripted.

## Out of scope

1D gas dynamics (Phase 5), education layer (Phase 6).

## Acceptance criteria

1. Spool behaviour is visible: boost builds with rpm/load and lags transients (turbo inertia), not instant.
2. Boost-control PID holds a target-boost table; bad gains overshoot/oscillate, good gains hold flat — verified by a test.
3. Modelled turbo Barra lands within **~15%** of documented dyno figures at the validation point(s).
4. Raising boost without addressing octane/IAT brings on knock earlier and triggers knock-retard — confirmed physical, not scripted.
5. Intercooler effectiveness measurably lowers charge temp and knock tendency.

## Notes

- Sourcing a usable compressor map is the fiddly bit — allow loading map data from a file, and handle surge/choke regions gracefully (clamp + warn, don't NaN).
- Keep boost integration inside the node/edge air-path interface so Phase 5's 1D pipes still slot in.

When all criteria pass: tick Phase 4, log it, report (with the Barra comparison), and **stop for review.**
