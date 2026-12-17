# CircuitSmith & HephAIstus Architecture

Version: 3.2

## Overview

**CircuitSmith** (the user-facing AI copilot and companion application) is powered by **HephAIstus** (the deterministic circuit graph and simulation engine). The architecture enforces a strict neuro-symbolic boundary across four layers:

1. **Deterministic Backend (HephAIstus Core)** — KiCad `.kicad_sch` parsing, coordinate normalization, SPICE library inheritance, 4-gate patch validation, stub-based text mutation, and `ngspice` telemetry ingestion (`hephaistus_*` packages & `hephaistus-*` CLIs).
2. **Context & LLM Orchestration** — 5-layer token-budgeted context assembly (`hephaistus_context`), multi-provider LLM execution (`hephaistus_llm`), `<think>` reasoning extraction, and `hephaistus/patch-plan/v1` parsing.
3. **Companion UI (CircuitSmith)** — React 18 + TypeScript + Vite web/desktop interface (`companion/`) for chat, schematic inspection, diff preview, context debugging, and FTS5 history search.
4. **Future KiCad IPC Adapter** — Optional live selection and dock integration once upstream KiCad schematic IPC stabilizes.

```
KiCad Project Files (.kicad_sch + .lib) + Simulation Outputs (.raw / .csv / console)
    ↓ hephaistus_circuit.parser & hephaistus_simulation.ingestion
Canonical JSON Circuit Graph (components, pins, nets, Sim.*) + Summarized Waveforms
    ↓ hephaistus_context.context_service
Token-Budgeted 5-Layer Prompt (System → Session → History → Reasoning → Simulation)
    ↓ hephaistus_llm.orchestrator (Ollama / OpenRouter)
Assistant Explanation + Structured Patch Plan (hephaistus/patch-plan/v1)
    ↓ hephaistus_circuit.engine (Schema → Semantic → Integrity → Temp Round-Trip Parse)
Interactive Patch Approval Card (Companion UI) → Explicit Engineer Confirmation
    ↓ hephaistus_circuit.text_apply (Stub-Based Net Restructuring & Property Mutation)
Modified KiCad Schematic (.kicad_sch) + Updated Session State (.circuitsmith/)
```

---

## 1. Deterministic Backend Layer (`backend/`)

### 1.1 Schematic Parser (`hephaistus_circuit/parser.py`)

**Responsibility:** Parse `.kicad_sch` S-expressions into a canonical JSON circuit graph.

**Key Capabilities:**
- Extracts component instances (UUIDs, references, `libId`, values, footprints, coordinates, rotations) and electrical pins.
- **Coordinate System Normalization (`Y-UP` → `Y-DOWN`):** KiCad symbol libraries define pin coordinates in a Cartesian `Y-UP` frame, whereas schematic sheets use a screen-space `Y-DOWN` frame. The parser negates `library_y` during the symbol-to-schematic affine transformation (`schematic_y = symbol_y - library_y`) so rotated/mirrored multi-pin devices (such as IGBTs and op-amps) map every pin to its exact wire island.
- **KiCad-Compatible Net Naming:** Unnamed wire islands use KiCad's deterministic `Net-(Ref-PadName)` convention (e.g., `Net-(C1-Pad1)`, `Net-(B_gate3-N+)`) using electrical pin names extracted from `lib_symbols`, matching `ngspice` netlist exports 1:1.
- **SPICE Property Inheritance:** Merges default `Sim.*` properties from `lib_symbols` with instance-level overrides and loads external `.lib` subcircuit models (`spice_library.py`).

**Deep Dive:** See [`backend/hephaistus_circuit/IMPLEMENTATION.md`](../backend/hephaistus_circuit/IMPLEMENTATION.md).

### 1.2 Patch Validation Engine (`hephaistus_circuit/engine.py`)

**Responsibility:** Validate and execute `hephaistus/patch-plan/v1` plans.

**Supported Atomic Operations (7):**
- `pin.assign_net` — Re-assign a component pin to a target net
- `net.split` — Move specified pins from an origin net to a new net
- `component.add` — Instantiate a new component with explicit pin-to-net bindings
- `component.update_value` — Update a component's `Value` (or `Sim.Params` equation for behavioral `B-sources`)
- `component.remove` — Remove a component instance by reference/UUID
- `simulation.set_directive` — Add or update a SPICE directive (`.tran`, `.ac`, `.dc`, `.op`, `.options`, `.ic`, `.nodeset`, `.include`)
- `simulation.remove_directive` — Remove a SPICE directive by type

**Four-Stage Validation Pipeline:**
1. **Schema Validation (`INVALID_SCHEMA`, `UNSUPPORTED_OPERATION`)** — Structural check against `hephaistus/patch-plan/v1`.
2. **Semantic Validation (`UNKNOWN_COMPONENT`, `UNKNOWN_PIN`)** — Confirms all target references and pin numbers exist in the current schematic state.
3. **Graph Integrity Validation (`INTEGRITY_VIOLATION`)** — Verifies zero duplicate UUIDs, zero duplicate component references, and valid pin-net mappings after computing the state delta.
4. **Round-Trip Validation (`ROUND_TRIP_FAILED`)** — Applies the text delta to an isolated temporary copy of the `.kicad_sch` file and re-parses it via `parse_schematic()` (plus optional `kicad-cli sch erc`) before mutating the user's file.

**Schema Reference:** See [`docs/patch-plan-v1.md`](patch-plan-v1.md).

### 1.3 Deterministic Text Apply (`hephaistus_circuit/text_apply.py`)

**Responsibility:** Apply validated state deltas directly to `.kicad_sch` S-expressions while preserving formatting, UUIDs, and human-authored geometry.

**Key Mechanisms:**
- **Stub-Based Net Restructuring:** Series insertions are executed without geometric wire-cutting. When a net loses member pins, connected wires/junctions/labels on that island are stripped via `kiutils` BFS, and each re-assigned pin receives a short wire stub + net label carrying its new net name.
- **Library Symbol Embedding:** Missing `lib_id` symbols are resolved via KiCad's `sym-lib-table` and embedded into the schematic's `lib_symbols` section automatically.
- **Self-Contained SPICE Instance Creation:** Copies `Sim.Device`, `Sim.Library`, `Sim.Name`, `Sim.Pins`, `Sim.Type`, and `Sim.Params` from the library symbol onto newly created component instances; synthesizes behavioral sources (`B-sources`) with `Sim.Device = "SPICE"` and visible, quote-escaped `Sim.Params`.
- **Origin-Only Staging Bounds:** Computes the staging area for newly added components strictly from symbol origin coordinates (`find_existing_symbols_bounds`), ignoring offset text properties.

**Deep Dive:** See [`backend/hephaistus_circuit/IMPLEMENTATION.md`](../backend/hephaistus_circuit/IMPLEMENTATION.md).

### 1.4 Simulation Telemetry Engine (`hephaistus_simulation/`)

**Responsibility:** Ingest `ngspice` simulation outputs and compress waveforms for LLM reasoning.

- **Input Formats:** Simulator console logs (`stdout`/`stderr`), DC operating point reports (`.op`), raw binary/ASCII waveforms (`.raw`), and KiCad CSV exports (`.csv`).
- **Waveform Post-Processing (`waveform.py`):** Summarizes time-series signals via `WaveformConfig` into min/max/mean/final statistics, qualitative trend classification (`stable`, `settling`, `rising`, `falling`, `oscillating`), percentage overshoot, 1% settling time, local extrema (peaks), and zero-crossings.

**Reference:** See [`backend/hephaistus_simulation/README.md`](../backend/hephaistus_simulation/README.md).

### 1.5 Project-Scoped Persistence (`hephaistus_context/persistence.py`)

**Location:** `<project>/.circuitsmith/` (with automatic fallback to legacy `.hephaistus/` if present).

```
<project>/.circuitsmith/
├── session.json          # Active schematic path, SHA-256 hash, SPICE library metadata
├── history.db            # Conversation & patch history (SQLite + FTS5 full-text index)
├── last_prompt.json      # Last assembled 5-layer prompt for Context Inspector debugging
└── simulations/
    ├── current/          # Active simulation run metadata & summarized waveforms
    └── history/          # FIFO archive (retains last 5 runs for run-to-run diffing)
```

---

## 2. Context & LLM Orchestration Layer

### 2.1 Layered Context Service (`hephaistus_context/context_service.py`)

Assembles a token-budgeted prompt across 5 priority-ordered layers:

| Layer | Priority | Default Budget | Content |
|-------|----------|----------------|---------|
| **0. System** | Critical | `2,500` tokens | CircuitSmith identity, `hephaistus/patch-plan/v1` schema, B-source rules, error codes |
| **1. Session** | Critical | `1,500` tokens | Component/net/directive graph, embedded `.lib` SPICE subcircuits, simulation staleness flag |
| **2. History** | High | `2,000` tokens | Recent conversation turns in full + LLM-condensed summaries of older exchanges |
| **3. Reasoning** | Medium | `1,000` tokens | Key architectural/design decisions and engineering rationale |
| **4. Simulation** | Low | `500` tokens | DC operating points, convergence status, and compressed transient signal metrics |

**Reference:** See [`docs/LLM_CONTEXT.md`](LLM_CONTEXT.md) and [`backend/hephaistus_context/IMPLEMENTATION.md`](../backend/hephaistus_context/IMPLEMENTATION.md).

### 2.2 LLM Orchestrator (`hephaistus_llm/orchestrator.py`)

- **Providers:** Local models via `Ollama` (`providers/ollama.py`) and cloud frontier/reasoning models via `OpenRouter` (`providers/openrouter.py`).
- **Reasoning Extraction:** Separates internal chain-of-thought (`<think>...</think>` blocks or provider `reasoning` fields) from the user-facing response so the UI can render collapsible reasoning traces without polluting JSON extraction.
- **Deterministic Extraction:** Extracts candidate JSON blocks, normalizes operation parameters, and runs `validate_patch_plan()` against the active schematic before returning the response to the UI.

---

## 3. CircuitSmith Companion UI (`companion/`)

- **Stack:** React 18 + TypeScript + Vite (`port 3000`), communicating with the FastAPI backend (`port 8000`).
- **Primary Views (`companion/src/pages/`):**
  - `Chat.tsx` — Conversational workspace with Markdown/KaTeX rendering, collapsible reasoning blocks, and inline `PatchApprovalCard` validation/apply controls.
  - `SchematicView.tsx` — Interactive table of parsed components, pins, nets, and SPICE directives.
  - `PatchPlanDiff.tsx` — Side-by-side structural delta viewer (`DiffView.tsx`).
  - `ContextInspector.tsx` — Live inspection of the 5-layer prompt and per-layer token usage (`TokenBudgetView.tsx`).
  - `HistoryBrowser.tsx` — Full-text search (`FTS5`) over project conversation history.
  - `Settings.tsx` — LLM provider, model, and timeout configuration.

---

## 4. Safety & Verification Invariants

1. **Zero Direct LLM File Access:** The LLM has no filesystem write tools; it can only emit declarative `hephaistus/patch-plan/v1` JSON objects.
2. **Pre-Flight Round-Trip Gate:** No patch card can be applied unless the temporary-copy write + re-parse cycle succeeds with zero graph integrity errors.
3. **Explicit Human-in-the-Loop Confirmation:** All mutating operations require manual approval in the Companion UI (or explicit CLI invocation without `--dry-run`).
4. **Cross-Artifact Staleness Tracking:** Schematic SHA-256 hashes are compared against simulation run hashes on every query, automatically flagging stale simulation data in both the UI badge and the LLM Session context layer.

---

## 5. Related Documents

| Document | Purpose |
|----------|---------|
| [`CONTEXT.md`](../CONTEXT.md) | Repository quick-start and module index |
| [`docs/AGENT.md`](AGENT.md) | Developer and AI agent contributor guide |
| [`docs/patch-plan-v1.md`](patch-plan-v1.md) | Formal `hephaistus/patch-plan/v1` JSON specification |
| [`docs/LLM_CONTEXT.md`](LLM_CONTEXT.md) | Multi-layer context assembly architecture |
| [`backend/hephaistus_circuit/IMPLEMENTATION.md`](../backend/hephaistus_circuit/IMPLEMENTATION.md) | Circuit parser, text apply, and SPICE property inheritance deep dive |
| [`backend/hephaistus_context/IMPLEMENTATION.md`](../backend/hephaistus_context/IMPLEMENTATION.md) | Context service, FTS5 history, and token budget implementation |
| [`backend/hephaistus_simulation/README.md`](../backend/hephaistus_simulation/README.md) | Simulation ingestion and waveform compression |
| [`companion/README.md`](../companion/README.md) | React Companion UI architecture and API mapping |
