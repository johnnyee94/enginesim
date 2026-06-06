# Phase 3 — Real ECU layer (the heart of the product)

**Goal:** build a tunable ECU that mirrors a real standalone (Haltech/Link/MoTeC), so skills transfer to a real car. This is the phase that makes it a *tuning* simulator.

**Stack:** Rust. New crate `enginesim-ecu` (or module) sitting between the dyno and the core, talking to the core **only through simulated sensors and actuator commands** — never reaching into physics state (enforce per ARCHITECTURE §1).

## Scope

- **Simulated sensors** with realistic lag, noise, and resolution: MAP, IAT, CLT, wideband lambda, knock, rpm/crank position.
- **Speed-density fuelling:** tunable **VE table** (rpm × MAP), tunable **lambda/AFR target table**, injector model (flow rate, deadtime, fuel-pressure compensation) → pulsewidth.
- **Closed-loop lambda:** O2 feedback trim around the VE base map, with sensor lag (must be able to oscillate/hunt if mis-tuned — that's realistic).
- **Ignition:** tunable **timing table** (rpm × load), dwell, and **knock retard** logic that pulls timing when the core reports knock.
- **Knock in the core:** implement the Livengood-Wu autoignition model (ARCHITECTURE §2) so knock genuinely emerges from boost/advance/octane/IAT — the ECU reacts to *real* knock, not scripted events.
- **Tuning UI:** editable 2D tables (VE, target lambda, ignition) with a heatmap view; live overlay of *commanded* vs *measured* lambda during a pull so the user can see where the VE table is off.

## The core teaching loop (must work end-to-end)

1. User loads an engine with an imperfect VE table.
2. They run a dyno pull.
3. Measured lambda (from physics) diverges from target where the VE table is wrong (lean spots, rich spots).
4. User edits the VE table; re-runs; convergence toward target is visible.
5. They tune ignition up toward the knock limit; pushing past it triggers knock and knock-retard.

If this loop feels like real dyno tuning, the phase is a success.

## Out of scope

Forced induction and boost control (Phase 4), 1D gas dynamics (Phase 5), guided lessons (Phase 6).

## Acceptance criteria

1. A deliberately-wrong VE table produces measured lambda that **diverges from target** in the expected cells; correcting those cells brings measured lambda to target (±~0.02 lambda) — verified by a test.
2. Closed-loop lambda trims around a base map and can be made to **hunt/oscillate** with bad gains (realistic) and settle with good gains.
3. Advancing ignition increases torque up to MBT, then **knock appears** and knock-retard pulls timing — torque/knock behave physically with octane and IAT.
4. The tuning UI shows editable VE/target/ignition tables and a live commanded-vs-measured lambda overlay during a pull.
5. The ECU never reads core physics state directly (architecture check — grep/inspect for boundary violations).

## Notes

- This is the most important phase. Spend the effort on making sensor behaviour and the VE-tuning feedback loop *feel real*.
- Sensor lag/noise must be tunable so it can be dialled to "easy mode" for teaching beginners later (Phase 6).

When all criteria pass: tick Phase 3, log it, report, and **stop for review.**
