# Phase 0 — Single-cylinder crank-angle cycle (Python)

**Goal:** prove the core thermodynamic maths is sound, cheaply, before any Rust. Build a single-cylinder, naturally-aspirated, crank-angle-resolved cycle that draws a P-V diagram, reports key metrics, and produces a correct MBT spark sweep.

**Stack:** Python 3.11+, numpy, matplotlib. Create everything under `python/`.

## Scope (build exactly this)

- Slider-crank geometry → `V(θ)`.
- Single-zone crank-angle solver (RK4) tracking in-cylinder pressure, temperature, mass.
- Wiebe combustion heat release driven by spark timing.
- Woschni in-cylinder wall heat transfer.
- Gas exchange via the **node/edge component network** (see ARCHITECTURE §2), even though Phase 0 only needs: intake plenum (0D volume, fixed conditions) → intake valve (flow element) → cylinder → exhaust valve → exhaust (0D volume). Build the `Volume` and `FlowElement` interfaces properly now.
- Valve flow via compressible orifice equation with lift curves (a simple sinusoidal lift approximation is fine for Phase 0).
- Metrics: indicated work, IMEP (net), peak cylinder pressure, indicated torque & power.
- A spark-timing sweep utility.

## Out of scope (do NOT build yet)

Multiple cylinders, friction/FMEP, knock, a real ECU, forced induction, any GUI. Those are later phases.

## Reference engine config (use for validation)

```
bore            = 86 mm
stroke          = 86 mm        # ~0.50 L single cylinder
rod_length      = 143 mm
compression_ratio = 10.5
intake_valve:  Cd = 0.60, max_area ≈ 6.5e-4 m^2, open ~ -10° BTDC intake, close ~ 50° ABDC
exhaust_valve: Cd = 0.60, max_area ≈ 5.5e-4 m^2
fuel:          gasoline, LHV = 44 MJ/kg, stoich AFR = 14.7, run lambda = 1.0
intake conditions (WOT, NA): 100 kPa, 300 K
wall temperature: 450 K
combustion efficiency η_comb = 0.97
Wiebe: a = 5, m = 2, burn duration Δθ ≈ 45° (vary with spark in the sweep)
validation operating point: 3000 rpm, WOT
```

## Acceptance criteria (implement as runnable checks)

A `python/run_phase0.py` (or `python -m enginesim_proto.phase0`) must:

1. Run end-to-end without error and write `python/output/pv_diagram.png` (log-log P-V loop that visibly closes).
2. Print, for the reference config at 3000 rpm WOT MBT: IMEP_net (bar), peak cylinder pressure (bar), indicated torque (Nm), indicated power (kW).
3. **IMEP_net** lands in **~8–12 bar** (healthy NA SI engine WOT). _Outside this range = the maths is wrong; investigate, don't fudge._
4. **Peak cylinder pressure** lands in **~40–70 bar**.
5. **Energy balance closes within ~5%**: fuel energy in ≈ indicated work + wall heat loss + exhaust enthalpy out.
6. **P-V loop closes**: end state ≈ start state for the trapped mass over a full 720° cycle.
7. **MBT sweep**: sweeping spark advance (e.g. 5°–45° BTDC) produces a torque-vs-timing curve with a single clear peak. Retarding *or* advancing past the peak reduces torque. Write `python/output/mbt_sweep.png`. MBT should land in a sane window (~roughly 15–35° BTDC for this config).

## Notes for the implementer

- Validate against the **ranges above and the trends**, not a single number — a 0D model won't hit an exact figure.
- Keep `Volume` and `FlowElement` as clean abstractions; Phase 5 will add a `Pipe1D` that implements the same `FlowElement`/node contract. Don't hard-wire the plumbing.
- Comment every correlation with its name (Wiebe, Woschni, orifice flow) so it's auditable.

When all criteria pass: tick Phase 0 in `docs/ROADMAP.md`, add a build-log line, report the numbers, and **stop for review.**
