# Phase 6 — Education layer

**Goal:** turn the simulator into a teaching tool — guided scenarios, challenges, progression — plus optional engine-note audio. This is what makes it usable to teach people tuning and dyno work.

**Stack:** Rust, in `enginesim-app` (+ optional `cpal` for audio).

> Lighter brief by design — scope the exact lessons with the user when you reach this phase, informed by how the tuning loop actually feels by then.

## Scope

- **Scenario/lesson framework:** a scenario defines a starting engine + (intentionally imperfect) tune + an objective + pass criteria. Examples:
  - "The engine is lean up top — fix the VE table so lambda hits target across the rpm range."
  - "Tune ignition to MBT without knocking on 98 octane."
  - "Same engine on E85 — re-tune fuel and advance; explain why you can run more timing."
  - "Add boost safely: raise target boost, manage IAT/knock, keep it alive."
- **Guided feedback:** detect common mistakes (lean WOT, over-advanced into knock, oscillating closed-loop) and surface teaching hints.
- **Progression:** ordered lessons from NA fuelling basics → ignition/MBT → knock limits → boost/forced induction.
- **Difficulty:** use the tunable sensor lag/noise from Phase 3 — clean sensors for beginners, noisy/laggy for realism.
- **Optional engine-note audio:** synthesise the engine note from cylinder-pressure pulses (à la AngeTheGreat) using `cpal`. Pure nice-to-have; ship lessons first.

## Acceptance criteria

1. At least 3 working scenarios with objectives and automatic pass/fail detection.
2. The framework cleanly loads a scenario (engine + tune + objective) and evaluates the user's result against pass criteria.
3. Teaching hints fire correctly for the common-mistake cases.
4. (If audio attempted) engine note changes believably with rpm/load and is derived from sim pressure data, not a sample.

## Notes

- Lessons should teach *transferable* skills (real VE-based tuning, MBT, knock limits) — that's the whole point of mirroring a real ECU.
- This phase is open-ended; agree the lesson list with the user before building all of it.

When the agreed scope passes: tick Phase 6, log it, report. That completes the planned roadmap — discuss next directions with the user.
