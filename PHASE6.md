# Phase 1 — Multi-cylinder + friction + dyno (Python)

**Goal:** turn the single-cylinder cycle into a complete engine that produces **torque and power curves** across an rpm range, and validate it against a real naturally-aspirated engine.

**Stack:** continue in Python under `python/`.

## Scope

- Generalise to **N cylinders** with a configurable firing order; sum/phase their contributions on a shared crankshaft.
- **Friction:** Chen-Flynn-style FMEP correlation → BMEP, brake torque, brake power.
- **Rotating inertia** of crank + flywheel (sets up transient behaviour for the inertia dyno later).
- A **speed-density airflow** path (VE-based airmass) feeding fuelling at a fixed target lambda (no ECU tables yet — just stoich or a fixed power lambda).
- **Steady-state dyno:** sweep rpm at WOT, record brake torque + power at each point → curve.
- Plot torque & power vs rpm with AFR/lambda overlay.

## Out of scope

Tunable ECU tables (Phase 3), knock (Phase 3), forced induction (Phase 4), GUI (Phase 2).

## Reference engine config (validation target)

Use a documented NA engine so the curve can be checked against reality. **Recommended: the naturally-aspirated Barra (4.0 L inline-6)** — abundant published data and the same family as the turbo Barra you'll validate in Phase 4.

```
layout          = inline-6, 4-stroke
displacement    ≈ 4.0 L  (bore/stroke per the real NA Barra spec — look these up and record them in the config)
compression_ratio ≈ 10.3
firing order    = 1-5-3-6-2-4
fuel/lambda     = gasoline, lambda ~1.0 cruise / ~0.88 at WOT for power
rpm range       = 1000–6500
```

**Before validating, confirm the published figures** for the exact NA Barra variant you model (peak kW, peak Nm, and the rpm they occur at) and record them in the phase output. Do not rely on memorised numbers.

## Acceptance criteria

A `python/run_phase1.py` must:

1. Produce a full-load **torque & power curve** vs rpm and write `python/output/dyno_curve.png`.
2. Peak **flywheel power** within **~15%** of the documented figure for the chosen reference engine, occurring at roughly the right rpm.
3. Peak **torque** within **~15%** of the documented figure, occurring in roughly the right rpm band, with a believable curve shape (torque rising then tapering, not flat or spiky).
4. **BMEP** at the torque peak lands in a sane NA range (**~10–12 bar**).
5. **BSFC** at a mid-load cruise point lands in a sane range (**~250–320 g/kWh**).
6. Adding a drivetrain-loss model (configurable %, ~15% default) yields a plausible **at-the-wheels** figure for cross-checking against dyno sheets.

## Notes

- This is the last Python phase. Keep the physics modules clean and well-separated — Phase 2 ports them to Rust, so a tidy module boundary now saves pain.
- If the curve shape is wrong (e.g. no torque taper at high rpm), the airflow/VE or valve-flow model is the likely culprit — fix the physics, don't curve-fit.

When all criteria pass: tick Phase 1, log it, report the curve + numbers, and **stop for review.**
