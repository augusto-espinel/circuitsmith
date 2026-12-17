# Schematic & SPICE Library Fixtures (`fixtures/schematics/`)

- `rectifier.kicad_sch` — Real KiCad schematic fixture used for deterministic parse, coordinate transform, and stub-based patch round-trip tests (`tests/test_circuit_engine.py`).
- `FUJI_2MBI1500XYF170.lib` — Reference IGBT + antiparallel freewheeling diode SPICE subcircuit library (`2MBI1500XYF170`) used to verify `Sim.Library` ingestion and `Sim.*` property inheritance.
