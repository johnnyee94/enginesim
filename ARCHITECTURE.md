# Phase 2 — Port core to Rust + native app

**Goal:** port the validated physics core to a clean Rust crate and wrap it in a native desktop app with live gauges, plots, and save/load. This is where it becomes a real tool.

**Stack:** Rust (stable). Workspace under `rust/` with two crates:
- `enginesim-core` — the physics library (no UI, no I/O in hot path).
- `enginesim-app` — the desktop app (`eframe`/`egui` + `egui_plot`).

## Scope

- Port Phase 0–1 physics to `enginesim-core`, preserving the **node/edge gas-exchange interface** and the three-layer boundaries. Keep it deterministic and `#[test]`-covered.
- **Parity tests:** the Rust core must reproduce the Python dyno curve from Phase 1 within tight tolerance (it's the same maths). Add a test that asserts this against recorded Python reference values.
- **Threading:** run the sim on its own thread at a fixed timestep; the UI thread reads a shared snapshot (e.g. `Arc<Mutex<…>>` or a channel + triple-buffer). Sim rate decoupled from frame rate; support running pulls faster than real time.
- **UI (egui):** live gauges (rpm, MAP, lambda, torque, power, coolant/oil temp, EGT placeholder), a live plot panel, and a control to run a dyno pull and display the resulting curve.
- **Persistence (serde):** save/load engine configs as RON or TOML.

## Out of scope

The ECU calibration tables (Phase 3), forced induction (Phase 4), 1D gas dynamics (Phase 5). The dyno here can still drive the engine directly; the *tunable* ECU comes in Phase 3.

## Acceptance criteria

1. `cargo test` passes, including the **Python-parity test** (Rust dyno curve matches recorded Phase 1 output within ~2%).
2. `cargo run -p enginesim-app` opens a native window with live gauges updating from the sim thread.
3. A "run dyno pull" button produces a torque/power curve in-app matching the headless core output.
4. The UI stays responsive (no stalls) while the sim runs — confirms sim/UI thread decoupling.
5. An engine config round-trips through save → load → identical sim output.

## Notes

- Match Rust module structure to the Python modules so the port is auditable subsystem-by-subsystem.
- Do not pull in a game engine. `eframe`/`egui` only for UI.
- Keep `enginesim-core` free of any `egui`/file-system dependencies.

When all criteria pass: tick Phase 2, log it, report, and **stop for review.**
