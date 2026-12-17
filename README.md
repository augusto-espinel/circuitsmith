# CircuitSmith (powered by HephAIstus Core)

<p align="center">
  <img src="visuals/circuitSmith-logo.png" alt="CircuitSmith Logo" width="460" />
</p>

**CircuitSmith** is a neuro-symbolic AI copilot for KiCad schematic design and SPICE circuit simulation, powered by the **HephAIstus** deterministic circuit and simulation engine.

It operates beside KiCad, ingests live schematic topology and simulation telemetry, answers engineering questions, and executes previewable, multi-gate validated schematic mutations—without requiring the engineer to manually copy files, screenshots, netlists, or console logs into an external chat.

---

## Architectural Thesis: Neuro-Symbolic Guardrails for EDA

Generic LLMs struggle with Electronic Design Automation (EDA) because raw schematic files (`.kicad_sch` S-expressions) mix 2D Euclidean drawing coordinates, multi-level symbol library inheritance, and implicit wire-island connectivity. Allowing an LLM to directly rewrite `.kicad_sch` files causes coordinate corruption, broken net topologies, and hallucinated SPICE directives.

CircuitSmith solves this through a strict separation between **probabilistic reasoning (CircuitSmith Copilot)** and **deterministic execution (HephAIstus Core)**:

1. **Spatial & Topological Grounding (`hephaistus_circuit/parser.py`):**
   - Converts `.kicad_sch` S-expressions into a canonical circuit graph (components, pins, nets, and simulation directives).
   - Transforms library symbol coordinates (`Y-UP` Cartesian) into schematic space (`Y-DOWN` screen space) across arbitrary symbol rotations and mirrors.
   - Emits KiCad-compatible net names (`Net-(Ref-PadName)`) so unnamed schematic wire islands correlate 1:1 with `ngspice` netlists and operating-point logs.
   - Merges library-level and instance-level `Sim.*` properties so subcircuits (e.g., IGBTs, MOSFETs) and behavioral sources (`B-sources`) retain full simulation fidelity.
2. **Constrained Mutation Contract (`hephaistus/patch-plan/v1`):**
   - The LLM never edits `.kicad_sch` text directly. Instead, it emits a structured JSON patch plan restricted to **7 atomic operations** (`pin.assign_net`, `net.split`, `component.add`, `component.update_value`, `component.remove`, `simulation.set_directive`, `simulation.remove_directive`).
   - Topological insertions (such as inserting a series current-sense shunt) use **stub-based net restructuring**, re-assigning pin nets via labeled wire stubs rather than destructive geometric wire routing.
3. **Four-Gate Deterministic Verification (`hephaistus_circuit/engine.py`):**
   - Every proposed patch plan must pass **Schema Validation → Semantic Reference Validation → Graph Integrity Check → Temporary-Copy Round-Trip Parse (+ optional `kicad-cli sch erc`)** before human approval and file application.
4. **Token-Budgeted Multi-Layer Context & Waveform Compression (`hephaistus_context` & `hephaistus_simulation`):**
   - Compresses high-density `ngspice` transient waveforms and DC operating points into compact statistical, trend, overshoot, and settling-time descriptors (`WaveformConfig`), assembled alongside schematic state and FTS5-indexed decision history within strict token budgets.

### Naming & Architecture Boundary

- **CircuitSmith** — User-facing product brand, React companion UI (`companion/`), LLM copilot persona, and project-scoped session directory (`.circuitsmith/`).
- **HephAIstus** — Internal deterministic engine (`hephaistus_*` Python packages, `hephaistus-*` CLI entrypoints, and the `hephaistus/patch-plan/v1` schema contract).

---

## Documentation Guide

### Start Here

- **[`CONTEXT.md`](CONTEXT.md)** — Rapid technical orientation, system data flow, and CLI quick-reference.
- **[`docs/vision.md`](docs/vision.md)** — Problem statement, operating principles, and strategic boundaries.
- **[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)** — Four-layer system architecture, data flow, and safety invariants.

### By Task

| Task | Read |
|------|------|
| Product scope & workflows | [`docs/vision.md`](docs/vision.md) → [`docs/spec.md`](docs/spec.md) |
| System architecture & layers | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) |
| Patch-plan schema (`hephaistus/patch-plan/v1`) | [`docs/patch-plan-v1.md`](docs/patch-plan-v1.md) |
| Circuit engine & SPICE property inheritance | [`backend/hephaistus_circuit/IMPLEMENTATION.md`](backend/hephaistus_circuit/IMPLEMENTATION.md) |
| Multi-layer LLM context assembly | [`docs/LLM_CONTEXT.md`](docs/LLM_CONTEXT.md) → [`backend/hephaistus_context/IMPLEMENTATION.md`](backend/hephaistus_context/IMPLEMENTATION.md) |
| Simulation ingestion & waveform compression | [`backend/hephaistus_simulation/README.md`](backend/hephaistus_simulation/README.md) |
| Companion web/desktop UI | [`companion/README.md`](companion/README.md) |
| Engineering use cases (`UC-01` – `UC-10`) | [`docs/use_cases_blueprint.md`](docs/use_cases_blueprint.md) |
| Agent contributor guide | [`docs/AGENT.md`](docs/AGENT.md) |
| End-to-end API & manual test procedures | [`docs/TEST-MANUAL.md`](docs/TEST-MANUAL.md) |
| Archive history (VS Code prototype reset) | [`docs/migration-from-vscode-prototype.md`](docs/migration-from-vscode-prototype.md) |

---

## Implementation Status

| Subsystem | Key Capabilities | Status |
|-----------|------------------|--------|
| **KiCad Schematic Parser** | S-expression parsing, `Y-UP` → `Y-DOWN` pin rotation transform, `Net-(Ref-PadName)` net naming | ✅ Complete |
| **Deterministic Patch Engine** | 7 atomic operations, 4-gate validation pipeline, round-trip verification | ✅ Complete |
| **Stub-Based Net Restructuring** | Series insertions, net splits, power-symbol anchoring, staging bounds calculation | ✅ Complete |
| **SPICE Property & B-Source Engine** | Library-to-instance `Sim.*` inheritance, `.lib` subcircuit ingestion, `Sim.Device="SPICE"` B-source synthesis | ✅ Complete |
| **Simulation Telemetry Parser** | `ngspice` console/log diagnostics, DC operating point extraction, transient waveform summarization | ✅ Complete |
| **Project Session Persistence** | Project-scoped state, FTS5 SQLite conversation history, and FIFO simulation archive in `<project>/.circuitsmith/` | ✅ Complete |
| **Layered LLM Context Service** | 5-layer priority token budgeting (`System`, `Session`, `History`, `Reasoning`, `Simulation`) | ✅ Complete |
| **Multi-Provider LLM Orchestrator** | Local (`Ollama`) and cloud (`OpenRouter`) providers, reasoning trace extraction, patch-plan validation | ✅ Complete |
| **CircuitSmith Companion UI** | React 18 + TypeScript + Vite interface (Chat, Schematic View, Patch Diff/Approval, Context Inspector, History, Settings) | ✅ Complete |
| **Direct KiCad IPC Adapter** | Live selection sync and embedded dock (awaiting upstream KiCad schematic IPC stabilization) | ⏳ Planned |

---

## Quick Start (Running CircuitSmith Locally)

You need two terminals: one for the **HephAIstus FastAPI Backend** (`port 8000`) and one for the **CircuitSmith Companion UI** (`port 3000`).

### 1. Terminal 1 — Start the Backend API (`port 8000`)

```bash
git clone https://github.com/augusto-espinel/circuitsmith.git
cd circuitsmith

python3 -m venv .venv
source .venv/bin/activate
pip install -e .

# Start the API server:
hephaistus-api
# Or directly: python backend/api/server.py
```

> **LLM Providers:**
> - **Ollama (local):** Ensure `ollama serve` is running locally (`http://localhost:11434`).
> - **OpenRouter (cloud):** Set `OPENROUTER_API_KEY=<your_key>` in `.env` at the repository root or export it in your shell.

### 2. Terminal 2 — Start the Companion Web UI (`port 3000`)

```bash
cd companion
npm install
npm run dev
```

### 3. Open in Browser

- **CircuitSmith Companion UI:** `http://localhost:3000`
- **FastAPI OpenAPI / Swagger Docs:** `http://localhost:8000/docs`

Click **Load** in the top header to open a `.kicad_sch` schematic (for example, `fixtures/schematics/rectifier.kicad_sch`). Session state, FTS5 conversation history, and simulation archives are automatically persisted in `<project>/.circuitsmith/`.

---

## Branch & Repository Lineage

- **Default branch:** `main`
- **Historical prototype archive:** `archive/vscode-prototype` (tag: `vscode-prototype-2026-08-19` — see [`docs/migration-from-vscode-prototype.md`](docs/migration-from-vscode-prototype.md))

## License

MIT License. See [`LICENSE`](LICENSE) for details.
