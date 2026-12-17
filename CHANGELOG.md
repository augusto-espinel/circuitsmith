# Changelog

All notable changes to **CircuitSmith** and the **HephAIstus** core engine are documented in this file.

## [2.4.0] - 2026-10-14

### Added
- **CircuitSmith Product Rebrand & Architecture Boundary:**
  - Established **CircuitSmith** as the user-facing product brand, React companion UI, and project session directory (`.circuitsmith/`), while retaining **HephAIstus** for the internal deterministic Python packages (`hephaistus_*`), CLI tools (`hephaistus-*`), and patch-plan schema (`hephaistus/patch-plan/v1`).
  - Added automatic backward-compatible fallback in `backend/hephaistus_context/persistence.py` for existing `.hephaistus/` project directories.
- **Extended SPICE Directive Support:**
  - Added `.ic`, `.nodeset`, and `.include` directive parsing and synthesis in `hephaistus_circuit/simulation_directive.py`.
- **Reasoning Trace Extraction & Configurable LLM Timeouts:**
  - Captured structured reasoning traces (`<think>` blocks and OpenRouter reasoning fields) with collapsible rendering in the Companion UI (`MarkdownRenderer.tsx`).
  - Added configurable per-provider request timeouts (up to 300s for deep-reasoning models).

### Fixed
- **Behavioral Source (`B-Source`) SPICE Synthesis (`hephaistus_circuit/text_apply.py`):**
  - Updated behavioral sources to emit `Sim.Device = "SPICE"` (instead of `"B"`) and visible `Sim.Params` blocks (without `(hide yes)`) for valid KiCad netlist export.
  - Fixed escaped quote parsing (`\"`) in `replace_property_value` when updating `Sim.Params` behavioral equations.
- **Component Staging Bounding-Box Calculation:**
  - Restricted `find_existing_symbols_bounds` to symbol origin coordinates (first `(at x y angle)` block) rather than offset property labels, eliminating wire-stub offset drift on newly added components.
- **Companion UI Dialog Lifecycle:**
  - Fixed race condition in `LoadSchematicDialog.tsx` and replaced native browser `prompt()` calls with managed React dialog state.

## [2.3.0] - 2026-09-04

### Fixed
- **Critical: Y-Coordinate Inversion in Pin Position Calculation (`hephaistus_circuit/parser.py`, `text_apply.py`):**
  - KiCad library symbols use `Y-UP` (Cartesian) coordinates, whereas schematics use `Y-DOWN` (screen) coordinates.
  - Negated `library_y` during the symbol-to-schematic affine transformation (`schematic_y = symbol_y - library_y`), resolving swapped pin-to-net assignments on rotated/mirrored symbols such as IGBTs.
- **KiCad-Compatible Net Naming for Unnamed Nets:**
  - Replaced synthetic net names (`N$1`, `N$2`) with KiCad's canonical `Net-(Ref-PadName)` format (e.g., `Net-(C1-Pad1)`, `Net-(B_gate3-N+)`), ensuring 1:1 cross-referencing between parsed schematic state and `ngspice` simulation logs.
- **Library Pin Electrical Name Extraction:**
  - Extracted electrical pin names from `lib_symbols` (`C`, `G`, `E`, `Tc`) to support canonical net naming and SPICE pin mapping.

### Changed
- **Wire-Only Connectivity Model:**
  - Removed post-processing net merges across two-terminal components so parser output matches KiCad's strict wire-island netlist model.

## [2.2.0] - 2026-08-24

### Added
- **SPICE Property Inheritance (`parser.py`, `text_apply.py`):**
  - Merged `lib_symbols` properties with instance overrides during parsing and copied `Sim.Device`, `Sim.Library`, `Sim.Name`, `Sim.Pins`, `Sim.Type`, and `Sim.Params` to newly created SPICE instances.
- **Stub-Based Net Restructuring (`30414da`):**
  - Implemented deterministic series insertions, chained net splits, power-symbol anchoring, and automatic `sym-lib-table` symbol embedding.

### Fixed
- **Net Coverage Accumulation:**
  - Aggregated disjoint wire islands sharing identical net labels rather than overwriting with last-wins semantics.

## [2.1.0] - 2026-08-20

### Added
- **Simulation Telemetry Module (`hephaistus_simulation`):**
  - Added parsers for `ngspice` console output, DC operating points, CSV exports, and `.raw` waveforms.
  - Implemented waveform post-processing (`WaveformConfig`) with trend detection, settling time, and overshoot extraction.
  - Added project-scoped session persistence and FIFO simulation archiving.

## [2.0.0] - 2026-08-18

### Added
- FastAPI backend (`backend/api/server.py`) with schematic, context, LLM, and patch endpoints.
- React + TypeScript + Vite companion UI (`companion/`).
- Deterministic KiCad schematic parser (`kiutils`) and `hephaistus/patch-plan/v1` validation engine.
- Multi-provider LLM orchestration (`Ollama` and `OpenRouter`).
