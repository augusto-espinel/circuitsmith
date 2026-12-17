# Agent & Contributor Orientation Guide

This document provides technical orientation for software engineers and AI coding agents working on the **CircuitSmith** product and its **HephAIstus** backend engine.

---

## Core Architectural Invariants

1. **Schematic Is the Single Source of Truth:** The canonical circuit graph is derived from `.kicad_sch` files on demand (`hephaistus_circuit/parser.py`).
2. **LLM Proposes; Deterministic Backend Disposes:** The **CircuitSmith** copilot emits structured `hephaistus/patch-plan/v1` JSON objects. The **HephAIstus** backend validates and applies them via deterministic S-expression text operations (`hephaistus_circuit/engine.py`, `text_apply.py`).
3. **Every Mutation Is Previewable & Round-Trip Verified:** No schematic file is modified unless the proposed patch passes Schema, Semantic, Integrity, and Temporary-Copy Round-Trip validation and receives explicit user confirmation.
4. **Naming Boundary:**
   - **CircuitSmith:** User-facing brand, React companion UI (`companion/`), copilot persona, and project session folder (`.circuitsmith/`).
   - **HephAIstus:** Internal Python packages (`hephaistus_*`), CLI commands (`hephaistus-*`), and patch schema (`hephaistus/patch-plan/v1`).

---

## Repository Structure

```
circuitsmith/
├── backend/
│   ├── api/
│   │   └── server.py                # FastAPI HTTP server (hephaistus-api, port 8000)
│   ├── hephaistus_circuit/          # Deterministic KiCad parser & patch engine
│   │   ├── parser.py                # .kicad_sch → JSON graph (Y-UP→Y-DOWN, Net-(Ref-PadName))
│   │   ├── engine.py                # 4-stage patch-plan validation & delta computation
│   │   ├── text_apply.py            # Stub-based net restructuring & S-expression apply
│   │   ├── simulation_directive.py  # SPICE directive parsing & synthesis (.tran, .ic, .include...)
│   │   ├── spice_library.py         # External .lib SPICE subcircuit/model loader
│   │   └── IMPLEMENTATION.md        # Deep circuit-engine & SPICE inheritance reference
│   ├── hephaistus_context/          # 5-layer LLM context assembly & persistence
│   │   ├── context_service.py       # Priority-ordered layer orchestration
│   │   ├── token_budget.py          # Per-layer token budget enforcement
│   │   ├── persistence.py           # Project-scoped .circuitsmith/ session persistence
│   │   ├── history_store.py         # SQLite + FTS5 full-text conversation history
│   │   ├── layers/                  # System, Session, History, Reasoning, Simulation layers
│   │   └── IMPLEMENTATION.md        # Context service implementation details
│   ├── hephaistus_simulation/       # ngspice output ingestion & waveform compression
│   │   ├── parser.py                # Console, DC OP, and .raw waveform parsers
│   │   ├── ingestion.py             # CSV & console simulation import pipeline
│   │   ├── waveform.py              # Statistical, trend, overshoot & settling-time extractor
│   │   ├── archiver.py              # FIFO simulation run archive (.circuitsmith/simulations/)
│   │   └── README.md                # Simulation module documentation
│   └── hephaistus_llm/              # Multi-provider LLM orchestration
│       ├── orchestrator.py          # Prompt execution, <think> extraction, patch-plan parsing
│       ├── config.py                # Provider & timeout configuration
│       └── providers/               # Ollama (local) & OpenRouter (cloud) adapters
├── companion/                       # React 18 + TypeScript + Vite Companion UI (port 3000)
├── config/
│   └── llm-providers.json           # Default LLM provider and model definitions
├── docs/                            # Product & architectural specifications
├── examples/patches/                # Reference hephaistus/patch-plan/v1 payloads
├── fixtures/                        # Verification schematics, SPICE libraries, and simulation runs
└── tests/                           # Automated pytest suite (test_circuit_engine.py)
```

---

## LLM Output Contract (`hephaistus/patch-plan/v1`)

- **Input:** Assembled 5-layer prompt from `hephaistus_context/context_service.py`.
- **Output:** Markdown explanation plus an optional JSON block conforming to `hephaistus/patch-plan/v1`.
- **7 Supported Atomic Operations:**
  - `pin.assign_net` — Assign a component pin to a net
  - `net.split` — Move specified pins from an origin net to a new net
  - `component.add` — Instantiate a component with explicit pin-to-net mappings
  - `component.update_value` — Update a component's `Value` (or `Sim.Params` for `B-sources`)
  - `component.remove` — Remove a component instance
  - `simulation.set_directive` — Create or update a SPICE directive (`.tran`, `.ac`, `.dc`, `.op`, `.options`, `.ic`, `.nodeset`, `.include`)
  - `simulation.remove_directive` — Remove a SPICE directive by type

Full schema specification: [`docs/patch-plan-v1.md`](patch-plan-v1.md).

---

## Common Engineering Workflows

### Adding a New Patch Operation

1. Register the operation type in `CANONICAL_OPS` inside `backend/hephaistus_circuit/engine.py`.
2. Add structural normalization and semantic validation in `_normalise_operation()`.
3. Implement in-memory state mutation in `apply_operation_to_state()` and diff generation in `compute_delta()`.
4. Implement S-expression mutation in `backend/hephaistus_circuit/text_apply.py`.
5. Document the operation in [`docs/patch-plan-v1.md`](patch-plan-v1.md) and expose it to the LLM in `backend/hephaistus_context/layers/system_layer.py`.
6. Add round-trip unit tests in `tests/test_circuit_engine.py`.

### Modifying Context Layers or Token Budgets

1. Inspect or update the relevant layer in `backend/hephaistus_context/layers/<layer>_layer.py`.
2. Adjust default token allocations in `backend/hephaistus_context/token_budget.py`.
3. Verify the assembled prompt via `POST /api/context/assemble` or the Companion UI **Context Inspector** (`/context`).

### Debugging Schematic Parsing or Coordinate Geometry

1. Run `hephaistus-circuit parse <path/to/schematic.kicad_sch>` to inspect the extracted JSON graph.
2. Remember that KiCad library symbols use `Y-UP` coordinates while schematic sheets use `Y-DOWN` coordinates (`schematic_y = symbol_y - rotated_library_y`).
3. Ensure any change to `parser.py` or `text_apply.py` passes `python -m pytest tests/test_circuit_engine.py -v`.

---

## Related Documents

- [`CONTEXT.md`](../CONTEXT.md) — Quick-start and repository index
- [`docs/ARCHITECTURE.md`](ARCHITECTURE.md) — 4-layer architecture overview
- [`docs/patch-plan-v1.md`](patch-plan-v1.md) — Patch-plan JSON schema
- [`docs/LLM_CONTEXT.md`](LLM_CONTEXT.md) — 5-layer context assembly
- [`backend/hephaistus_circuit/IMPLEMENTATION.md`](../backend/hephaistus_circuit/IMPLEMENTATION.md) — Circuit engine & SPICE inheritance deep dive
