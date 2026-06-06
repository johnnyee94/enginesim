# Roadmap

Work top to bottom. The **current phase is the first unchecked box.** Do not start a phase until the one above it is checked. Tick a box only when the phase's acceptance criteria all pass, then add a line to the Build log.

- [ ] **Phase 0** — Single-cylinder crank-angle thermodynamic cycle (Python). P-V diagram + MBT sweep. → `docs/phases/PHASE0.md`
- [ ] **Phase 1** — Multi-cylinder + friction + dyno; first torque/power curves; NA validation (Python). → `docs/phases/PHASE1.md`
- [ ] **Phase 2** — Port physics core to Rust; native egui dashboard; save/load configs. → `docs/phases/PHASE2.md`
- [ ] **Phase 3** — Real ECU layer: VE/ignition/lambda-target tables, injector model, closed-loop lambda, knock + retard, realistic sensors. → `docs/phases/PHASE3.md`
- [ ] **Phase 4** — Forced induction: turbo compressor map, wastegate, boost-control PID, intercooler; validate vs Barra dyno data. → `docs/phases/PHASE4.md`
- [ ] **Phase 5** — 1D gas dynamics: swap plenum/runner nodes for discretised pipes; runner/cam/scavenging effects. → `docs/phases/PHASE5.md`
- [ ] **Phase 6** — Education layer: guided scenarios, challenges, progression, optional engine-note audio. → `docs/phases/PHASE6.md`

---

## Build log

_(CC appends one line per completed phase: date — phase — key result, e.g. "2026-06-10 — Phase 0 — single-cyl NA, IMEP 10.4 bar, MBT at 28° BTDC")_
