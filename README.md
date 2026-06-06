# Architecture

The source of truth for **how** the system fits together. Phase briefs say what to build; this says how it must be structured. If they conflict, stop and ask.

## 1. The three layers

```
        ┌─────────────────── INSTRUMENTATION ───────────────────┐
        │   dyno (inertia / steady-state) · gauges · plots       │
        └───────────────▲───────────────────────────────────────┘
                        │ reads channels
        ┌───────────────┴─────────── PHYSICS ───────────────────┐
        │   "the truth": thermo cycle, gas exchange, mechanics   │
        │   produces: P_cyl, lambda, knock, EGT, torque, ...     │
        └───────────────▲──────────────────────┬────────────────┘
              simulated  │ sensors   actuator   │ commands
              (lag/noise)│           demands     ▼
        ┌───────────────┴─────────────── ECU ───────────────────┐
        │  reads sensors → runs tables → commands injectors,     │
        │  spark, wastegate.  Tables = the user's guess.         │
        └────────────────────────────────────────────────────────┘
```

**The pedagogy is the gap between PHYSICS and ECU.** The physics is the answer key. The ECU's tables are the user's model of the engine. If the VE table is wrong, commanded fuel ≠ what the engine needs, so measured lambda drifts from target — exactly like a real car on a dyno. The ECU must only ever see the engine through **simulated sensors** (with realistic lag/noise/resolution), never by reading physics state directly. Enforce this with module boundaries.

## 2. The physics core

Pure, deterministic, unit-testable. SI units internally. Subsystems:

### Geometry / kinematics
Slider-crank. Instantaneous cylinder volume:
`V(θ) = V_clearance + A_piston · x(θ)`
`x(θ) = r(1 − cosθ) + l − √(l² − r²·sin²θ)`
with `r = stroke/2`, `l = rod length`, `A_piston = π·bore²/4`, `V_clearance = V_disp/(CR − 1)`.

### Crank-angle solver
Each cylinder is a control volume. First law per crank-angle step:
`dU = dQ_combustion − dQ_wall − p·dV + Σ(ṁ·h)`
Integrate with RK4, ~0.1–1.0° steps. Track in-cylinder pressure, temperature, mass, and gas composition (fresh charge / burned / residual).

### Combustion
Wiebe heat-release: `x_b(θ) = 1 − exp(−a·((θ − θ_soc)/Δθ)^(m+1))`, typical `a≈5`, `m≈2`.
`dQ_combustion = m_fuel · LHV · η_comb · dx_b`.
Burn duration `Δθ` and phasing follow spark timing and conditions → a spark sweep must produce a real **MBT** curve. Flame speed (hence `Δθ`) varies with AFR.

### Heat transfer & thermal
In-cylinder wall loss: Woschni correlation, `Q_wall = h_c·A·(T_gas − T_wall)`. Plus a slow-loop thermal model for coolant/oil temps and **EGT** (feed the ECU sensors; affect knock).

### Mechanical / friction
FMEP via Chen-Flynn-style correlation: `FMEP = a + b·p_max + c·v_piston + d·v_piston²`. Rotating inertia (crank + flywheel + dyno) for transients/ramps.
`BMEP = BTQ·4π/V_disp` (4-stroke); `Power = TQ·ω`.

### Knock
Livengood-Wu autoignition integral: knock when `∫ dt/τ(p,T) = 1`, `τ` an Arrhenius-type ignition delay dependent on **fuel octane** and in-cylinder p/T. Higher boost / more advance / lower octane / higher IAT must push the engine into knock.

### Gas exchange — component network (critical for the 1D upgrade)
Model the air path as a **graph of nodes (volumes) and edges (flow elements)**:

```
ambient → [throttle] → (plenum) → (runner) → [intake valve] → (CYLINDER)
        → [exhaust valve] → (header) → [exhaust] → ambient
```

- **Volume node:** holds gas state; 0D = uniform pressure (filling/emptying).
- **Flow element edge:** compressible orifice flow (choked/unchoked):
  `ṁ = C_d·A·(p_up/√(R·T_up))·Ψ(p_down/p_up)`.
- **Valve = flow element** whose effective area follows the lift curve (cam profile, duration, lift, overlap).

**Phase 5 upgrade is a localised swap:** replace a "runner volume" node with a "1D pipe" node — a duct discretised into N cells solving the 1D Euler equations so pressure waves propagate. Everything already talks through the node/edge interface, so this adds one node type instead of rewriting the solver. **Build the interface now (Phase 0) even though early phases only instantiate 0D volume nodes.**

## 3. The ECU layer (mirror a real standalone — Haltech/Link/MoTeC)

- **Fuelling — speed-density (VE-based):**
  `m_air = (VE(rpm,MAP) · MAP · V_cyl) / (R · IAT)`,
  fuel mass = `m_air / target_AFR` (target from a lambda/AFR target table),
  pulsewidth = `fuel_mass / injector_flow + deadtime` (fuel-pressure compensated).
  **Core teaching loop:** user tunes the VE table until *measured* lambda (from physics) matches *target* lambda across the map.
- **Ignition:** timing table (rpm × load), dwell. Knock feedback pulls timing (knock retard).
- **Boost control (Phase 4+):** target-boost table, wastegate duty, closed-loop PID.
- **Closed-loop lambda:** O2 feedback trim around the VE base map, with sensor lag.
- **Sensors:** model lag, noise, resolution (MAP, IAT, CLT, lambda, knock). Perfect sensors teach bad habits.

## 4. Instrumentation

- **Steady-state / brake dyno:** hold rpm, apply load, read stabilised torque (for mapping the table grid).
- **Inertia dyno:** known rotating inertia, WOT pull, `T = I·(dω/dt)` (the classic ramp run).
- **Output:** torque & power vs rpm, with overlaid channels — AFR/lambda, boost, timing, knock events, EGT.

## 5. Validation philosophy

Match the physics to **sane ranges and published data trends**, never a single magic number — a 0D model won't land exactly on a dyno sheet. Primary real-engine target: the **Barra** (NA Barra for Phase 1, turbo Barra for Phase 4) — abundant Aussie dyno data, and the same engine family across both. Always add a drivetrain-loss model before comparing to at-the-wheels figures.

## 6. Known hard parts (manage expectations)

- Predictive combustion/knock (vs tuned-to-fit) is the real science; Wiebe params shift with conditions — expect correlations and some bounded empiricism.
- 1D solver stability (CFL condition; scheme choice e.g. Lax-Wendroff + flux limiting, or a Riemann-based scheme) — the most demanding phase.
- Turbo compressor maps — sourcing/representing real data; handling surge/choke.
- Real-time once 1D is in — may decouple from wall-clock and run pulls faster-than-real-time.
