# Simulation Fixtures (`fixtures/simulations/`)

Reference simulation outputs used for testing `hephaistus_simulation` ingestion, CSV waveform summarization, and console operating-point parsing:

- `rectifier.csv` — Multi-node transient waveform export for `fixtures/schematics/rectifier.kicad_sch`
- `test_transient.csv` — Compact time-series CSV fixture (`time`, `V(out)`, `I(R1)`) for settling/overshoot verification
- `test_op_console.txt` — `ngspice` DC operating point and component power dissipation console output

*(Additional low-level binary/raw parser fixtures—`transient.raw`, `transient_console.txt`, and `dc_op_output.txt`—are located in `fixtures/simulation/`.)*
