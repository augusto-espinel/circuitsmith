# Multi-Layer LLM Context Assembly

This document describes how **CircuitSmith** (`backend/hephaistus_context/`) assembles a token-budgeted, priority-ordered engineering prompt for the LLM.

---

## Overview

Raw KiCad schematics and `ngspice` waveform files can easily exceed tens of thousands of tokens while burying critical connectivity details in S-expression boilerplate or raw time-series arrays. The Context Service (`ContextService`) transforms project artifacts into a **5-layer priority-ordered prompt** governed by strict per-layer token budgets.

```
┌───────────────────────────────────────────────────────────┐
│ Layer 0: System Context (Critical — Always Present)      │  ~2,500 tokens
│   - CircuitSmith identity & operating principles          │
│   - hephaistus/patch-plan/v1 schema & 7 atomic ops        │
│   - B-source formula syntax & validation error codes      │
├───────────────────────────────────────────────────────────┤
│ Layer 1: Session State (Critical — Dynamic per Request)  │  ~1,500 tokens
│   - Active schematic components, pin-net bindings, hash   │
│   - Active SPICE directives & embedded .lib subcircuits   │
│   - Simulation freshness / staleness status               │
├───────────────────────────────────────────────────────────┤
│ Layer 2: Conversation History (High — Windowed)          │  ~2,000 tokens
│   - Recent user/assistant turns in full                   │
│   - Condensed summaries of older exchanges (SQLite/FTS5)  │
├───────────────────────────────────────────────────────────┤
│ Layer 3: Reasoning Trace (Medium — Condensed Audit)      │  ~1,000 tokens
│   - Key topological decisions & engineering rationale     │
├───────────────────────────────────────────────────────────┤
│ Layer 4: Simulation Telemetry (Low — Compressed)         │    ~500 tokens
│   - Convergence status & DC operating points              │
│   - Waveform summaries (range, trend, overshoot, settling)│
└───────────────────────────────────────────────────────────┘
```

---

## Layer Specifications

### Layer 0: System Context (`layers/system_layer.py`)

**Always included. Never truncated.** Defines the CircuitSmith persona, the deterministic neuro-symbolic boundary, and the exact syntax rules for `hephaistus/patch-plan/v1`:

- **Identity:** AI copilot for KiCad schematic design and SPICE simulation.
- **Action Schema:** The 7 canonical `hephaistus/patch-plan/v1` operations (`pin.assign_net`, `net.split`, `component.add`, `component.update_value`, `component.remove`, `simulation.set_directive`, `simulation.remove_directive`).
- **SPICE & B-Source Rules:** Behavioral source equations use runtime node expressions without curly braces (`V=V(in)*2`), while static parameters use `{param}` braces; single actionable recommendation discipline.
- **Validation Contract:** Error codes (`INVALID_SCHEMA`, `UNKNOWN_COMPONENT`, `UNKNOWN_PIN`, `INTEGRITY_VIOLATION`, `ROUND_TRIP_FAILED`).

### Layer 1: Session State (`layers/session_layer.py`)

**Refreshed on every request from the active `.kicad_sch` state:**

- **Component & Net Topology:** Component references, `libId`, values, pin-to-net mappings (using KiCad-compatible `Net-(Ref-PadName)` names), and active SPICE directives.
- **SPICE Library Models (`spice_library.py`):** When schematic symbols reference external `.lib` files via `Sim.Library` (e.g., `FUJI_2MBI1500XYF170.lib`), comment lines (`*`) are stripped and the complete `.SUBCKT` and `.MODEL` definitions are injected so the LLM has full visibility into internal subcircuit topology (such as antiparallel freewheeling diodes or thermal pins).
- **Simulation Staleness Warning:** Compares the current schematic SHA-256 hash against the hash recorded in the latest simulation run, injecting an explicit staleness alert if the schematic was modified after the last simulation.

### Layer 2: Conversation History (`layers/history_layer.py`)

**Backed by project-scoped SQLite + FTS5 (`<project>/.circuitsmith/history.db`):**

- Retains the most recent conversation turns in full up to the layer token budget.
- Summarizes older turns via `/api/summary/generate` so multi-hour debugging sessions preserve continuity without overflowing the context window.

### Layer 3: Reasoning Trace (`layers/reasoning_layer.py`)

**Condensed decision log (`reasoning_trace.py`):**

- Tracks key engineering decisions and rationale across the session (e.g., *"Split `dc_plus` into `dc_plus_shunt` to insert `1 mΩ` sense resistor `R3`"*).

### Layer 4: Simulation Telemetry (`layers/simulation_layer.py`)

**Loaded when simulation results exist in `<project>/.circuitsmith/simulations/current/`:**

- **Convergence & Console Diagnostics:** Analysis type (`tran`, `op`, `ac`, `dc`), convergence status, and simulator warnings/errors.
- **DC Operating Points:** Node voltages and source/branch currents.
- **Compressed Transient Waveforms:** Rather than dumping thousands of raw CSV/`.raw` time steps, waveforms are summarized into range (`[min, max]`), mean, final value, qualitative trend (`stable`, `settling`, `rising`, `falling`, `oscillating`), percentage overshoot, and 1% settling time.

---

## Token Budget Enforcement (`token_budget.py`)

```python
DEFAULT_BUDGETS = {
    "system": 2500,
    "session": 1500,
    "history": 2000,
    "reasoning": 1000,
    "simulation": 500,
}
MAX_TOTAL_TOKENS = 8000  # Configurable per model context window
```

1. Each layer is assembled and measured via `tiktoken` (with character-ratio fallback when offline).
2. If total tokens exceed `max_tokens`, lower-priority layers (`Simulation` → `Reasoning` → `History`) are progressively trimmed while preserving `System` and `Session` context intact.
3. The exact assembled prompt and per-layer token breakdown are saved to `<project>/.circuitsmith/last_prompt.json` and can be inspected live in the Companion UI **Context Inspector** (`/context`).

---

## Project-Scoped Session Persistence (`persistence.py`)

All context and history artifacts are stored inside the KiCad project directory:

```
<project>/.circuitsmith/
├── session.json          # Active schematic metadata, hash, and loaded SPICE libraries
├── history.db            # SQLite + FTS5 conversation history
├── last_prompt.json      # Most recent assembled prompt & token breakdown
└── simulations/
    ├── current/          # Active simulation metadata & waveform summaries
    └── history/          # FIFO archive of the last 5 simulation runs
```

> **Backward Compatibility:** `persistence.py` automatically detects and falls back to legacy `<project>/.hephaistus/` directories if present.

---

## Related Documents

- [`docs/ARCHITECTURE.md`](ARCHITECTURE.md) — System-wide 4-layer architecture
- [`backend/hephaistus_context/IMPLEMENTATION.md`](../backend/hephaistus_context/IMPLEMENTATION.md) — Context service code reference
- [`backend/hephaistus_simulation/README.md`](../backend/hephaistus_simulation/README.md) — Simulation ingestion and waveform compression
