# CircuitSmith / HephAIstus Context

## Entry Point for Engineers & AI Agents

Start here for a high-density map of the **CircuitSmith** product and its underlying **HephAIstus** deterministic circuit engine.

---

## Project Summary

**CircuitSmith** is a neuro-symbolic AI copilot for KiCad schematic design and SPICE circuit simulation, powered by the **HephAIstus** deterministic backend engine. It:

- Parses `.kicad_sch` S-expression files into a structured, coordinate-normalized JSON circuit graph (`hephaistus_circuit/parser.py`).
- Answers engineering questions across schematics, SPICE subcircuit libraries (`.lib`), `ngspice` operating points, and transient waveforms (`hephaistus_context/` & `hephaistus_simulation/`).
- Proposes previewable, constrained mutation plans (`hephaistus/patch-plan/v1`) and validates them through a 4-stage deterministic gate before any file write (`hephaistus_circuit/engine.py`).
- Persists project-scoped session state, FTS5-indexed conversation history, and FIFO simulation archives in `<project>/.circuitsmith/` (with automatic fallback to legacy `.hephaistus/` directories).

**Core Principle:** The KiCad schematic is the single source of truth. The LLM (**CircuitSmith**) proposes; the deterministic backend (**HephAIstus**) disposes.

**Naming Boundary:**
- **CircuitSmith:** User-facing product brand, React companion UI (`companion/`), LLM copilot persona, and project session directory (`.circuitsmith/`).
- **HephAIstus:** Internal Python packages (`hephaistus_*`), CLI tools (`hephaistus-*`), and protocol schema (`hephaistus/patch-plan/v1`).

---

## Architecture Pipeline

```
KiCad Schematic (.kicad_sch) + SPICE Libraries (.lib) + Simulation Outputs (.raw / .csv / logs)
    ↓ hephaistus_circuit.parser & hephaistus_simulation.ingestion
Normalized Circuit Graph (components, pins, nets, Sim.* properties) + Summarized Waveforms
    ↓ hephaistus_context.context_service
Token-Budgeted 5-Layer Prompt (System → Session → History → Reasoning → Simulation)
    ↓ hephaistus_llm.orchestrator (Ollama / OpenRouter)
Structured Response + Optional Patch Plan (hephaistus/patch-plan/v1)
    ↓ hephaistus_circuit.engine (Schema → Semantic → Integrity → Temp Round-Trip Parse)
Preview Card in CircuitSmith Companion UI → Explicit Engineer Confirmation
    ↓ hephaistus_circuit.text_apply (Stub-Based Net Restructuring & Property Mutation)
Updated KiCad Schematic (.kicad_sch)
```

---

## Key Codebase Modules

| Path | Responsibility |
|------|----------------|
| `backend/api/server.py` | FastAPI HTTP server (`hephaistus-api`, 20 endpoints across session, schematic, simulation, context, LLM, patch, and history) |
| `backend/hephaistus_circuit/parser.py` | `.kicad_sch` → JSON circuit graph (`Y-UP` → `Y-DOWN` coordinate transform, `Net-(Ref-PadName)` net naming, `Sim.*` inheritance) |
| `backend/hephaistus_circuit/engine.py` | 4-stage validation and execution of `hephaistus/patch-plan/v1` operations |
| `backend/hephaistus_circuit/text_apply.py` | Deterministic S-expression text mutation, stub-based net restructuring, library embedding, and B-source escaping |
| `backend/hephaistus_circuit/simulation_directive.py` | Parsing and synthesis of `.tran`, `.ac`, `.dc`, `.op`, `.options`, `.ic`, `.nodeset`, and `.include` directives |
| `backend/hephaistus_context/context_service.py` | 5-layer priority-ordered LLM context assembly and token budgeting |
| `backend/hephaistus_simulation/` | `ngspice` console/operating-point/waveform parser, trend/settling-time extractor, and FIFO run archiver |
| `backend/hephaistus_llm/orchestrator.py` | Multi-provider LLM client (`Ollama`, `OpenRouter`), `<think>` trace extraction, and JSON patch-plan parser |
| `companion/src/` | React 18 + TypeScript + Vite companion UI (`Chat`, `SchematicView`, `PatchPlanDiff`, `ContextInspector`, `HistoryBrowser`, `Settings`) |

---

## Document Map

| Task | Documents |
|------|-----------|
| **Understanding the product** | [`docs/vision.md`](docs/vision.md) → [`docs/spec.md`](docs/spec.md) |
| **System architecture & safety** | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) |
| **Circuit engine & SPICE inheritance** | [`backend/hephaistus_circuit/IMPLEMENTATION.md`](backend/hephaistus_circuit/IMPLEMENTATION.md) |
| **LLM context & token budgeting** | [`docs/LLM_CONTEXT.md`](docs/LLM_CONTEXT.md) → [`backend/hephaistus_context/IMPLEMENTATION.md`](backend/hephaistus_context/IMPLEMENTATION.md) |
| **Simulation ingestion & waveforms** | [`backend/hephaistus_simulation/README.md`](backend/hephaistus_simulation/README.md) |
| **Patch-plan contract (`v1`)** | [`docs/patch-plan-v1.md`](docs/patch-plan-v1.md) |
| **Companion UI architecture** | [`companion/README.md`](companion/README.md) |
| **Contributor / agent workflows** | [`docs/AGENT.md`](docs/AGENT.md) |
| **API & manual verification** | [`docs/TEST-MANUAL.md`](docs/TEST-MANUAL.md) |

---

## Running CircuitSmith Locally

```bash
# Terminal 1: Backend API (port 8000)
source .venv/bin/activate
hephaistus-api   # or: python backend/api/server.py

# Terminal 2: Companion UI (port 3000)
cd companion
npm run dev
```

- **Companion UI:** `http://localhost:3000`
- **API Docs (Swagger):** `http://localhost:8000/docs`

---

## Quick CLI Verification

```bash
source .venv/bin/activate

# Run deterministic circuit engine unit & round-trip tests
python -m pytest tests/test_circuit_engine.py -v

# Parse a KiCad schematic to JSON state
hephaistus-circuit parse fixtures/schematics/rectifier.kicad_sch

# Validate a patch plan without modifying the schematic (--dry-run)
hephaistus-circuit apply-plan fixtures/schematics/rectifier.kicad_sch examples/patches/insert_shunt.json --dry-run
```
