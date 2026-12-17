# CircuitSmith Product Specification

Version: 2.4
Status: Core Complete

## 1. Scope

**CircuitSmith** (powered by the **HephAIstus** core engine) provides AI-assisted schematic analysis, topological patching, and SPICE simulation workflows for KiCad projects.

The system consists of four layers:

1. **Deterministic Backend (`hephaistus_circuit`, `hephaistus_simulation`)** — KiCad `.kicad_sch` parsing, 4-gate patch validation, stub-based net restructuring, and `ngspice` telemetry ingestion;
2. **Context & LLM Orchestration (`hephaistus_context`, `hephaistus_llm`)** — 5-layer token-budgeted context assembly, provider abstraction (`Ollama` / `OpenRouter`), and `hephaistus/patch-plan/v1` extraction;
3. **Companion UI (`companion/`)** — React + TypeScript interface for conversational diagnosis, context inspection, patch diff/approval, and session history;
4. **Future KiCad IPC Adapter** — Optional live selection and dock integration when upstream KiCad schematic IPC matures.

---

## 2. User Roles

### Primary User

An electronics or power-systems engineer working in KiCad who wants context-aware AI assistance for schematic debugging and SPICE simulation without surrendering control of schematic geometry, netlist integrity, or acceptance decisions.

### Secondary User

An AI systems researcher or developer running HephAIstus CLI tools (`hephaistus-circuit`, `hephaistus-simulation`, `hephaistus-context`) in headless validation, benchmarking, or CI pipelines.

---

## 3. Supported Workflows

### 3.1 Ask Mode (Read-Only Analysis)

The engineer queries the copilot without authorizing schematic mutations:

- Explain how a schematic stage operates;
- Diagnose wiring or pin-assignment errors (including rotated/mirrored symbols);
- Inspect embedded or external SPICE `.lib` subcircuit definitions;
- Diagnose `ngspice` convergence failures or timestep issues;
- Summarize DC operating points or transient waveform metrics (overshoot, settling time, ripple);
- Recommend topology changes or damping/snubber parameter values.

**Expected System Behavior:**
- Assemble token-budgeted context from the active schematic, SPICE libraries, and simulation runs;
- Cite exact component references (`R1`, `Q1`), pin identifiers (`Q1.1`, `Net-(C1-Pad1)`), and waveform metrics;
- Never mutate project files during read-only queries.

### 3.2 Act Mode (Validated Mutation)

The engineer requests a concrete schematic or simulation change:

- Add, remove, or update a component value (`component.add`, `component.remove`, `component.update_value`);
- Insert a series element (e.g., current-sense shunt or damping resistor) via `net.split` and `pin.assign_net`;
- Add or update a behavioral SPICE source (`B-source` with `Sim.Device = "SPICE"` and `Sim.Params`);
- Add, update, or remove SPICE simulation directives (`simulation.set_directive`, `simulation.remove_directive` for `.tran`, `.ac`, `.dc`, `.op`, `.options`, `.ic`, `.nodeset`, `.include`).

**Expected System Behavior:**
- Emit a structured `hephaistus/patch-plan/v1` JSON object alongside the engineering explanation;
- Run the 4-stage validation gate (`Schema → Semantic → Integrity → Temp Round-Trip Parse`);
- Render an interactive Patch Approval Card (`PatchApprovalCard.tsx`) with affected components/nets;
- Apply the mutation to the `.kicad_sch` file only after explicit user confirmation;
- Record the exchange and decision rationale in the project session history.

---

## 4. Context Sources

### 4.1 Schematic Project (`hephaistus_circuit`)

- Root `.kicad_sch` file parsed via `kiutils` and deterministic S-expression walkers;
- Symbols, UUIDs, values, footprints, and coordinate-transformed pin positions (`Y-UP` library → `Y-DOWN` schematic);
- Wire-island connectivity with canonical KiCad net naming (`Net-(Ref-PadName)` for unnamed nets);
- Library symbol definitions (`lib_symbols`) and inherited `Sim.*` properties;
- External SPICE `.lib` files referenced by `Sim.Library` properties (`spice_library.py`).

### 4.2 Project-Scoped Session Persistence (`<project>/.circuitsmith/`)

- `.circuitsmith/session.json` — Active session state, schematic hash, and loaded SPICE library metadata;
- `.circuitsmith/history.db` — SQLite + FTS5 full-text searchable conversation history;
- `.circuitsmith/simulations/current/` — Active simulation run metadata, DC OP, and summarized waveforms;
- `.circuitsmith/simulations/history/` — FIFO archive of the last 5 simulation runs for run-to-run comparison;
- Automatic project-root discovery from `.kicad_pro` or schematic directory, with backward-compatible fallback to legacy `.hephaistus/` directories.

### 4.3 Simulation Telemetry (`hephaistus_simulation`)

- `ngspice` console output (`stdout`/`stderr`, analysis type, convergence diagnostics, warnings/errors);
- DC operating point tables (`V(node)` and branch currents);
- Transient waveforms from `.raw` or exported `.csv` files, compressed via `WaveformConfig` into range, mean, trend (`stable`, `settling`, `rising`, `falling`, `oscillating`), overshoot, settling time, peaks, and zero-crossings;
- Hash-based staleness detection comparing the schematic hash at simulation time against the current `.kicad_sch` hash.

---

## 5. Deterministic Patch & Schematic Mutation Policy

### 5.1 Patch Plan Contract (`hephaistus/patch-plan/v1`)

Every mutation plan must specify:
- Schema version (`"hephaistus/patch-plan/v1"`);
- Human-readable `intent`;
- Ordered list of `operations` restricted to the 7 canonical operation types (see [`docs/patch-plan-v1.md`](patch-plan-v1.md)).

### 5.2 Stub-Based Net Restructuring (`text_apply.py`)

To preserve engineer-authored schematic layout while permitting topological modifications, the backend uses **stub-based net restructuring**:

- **Series insertions** are expressed as pin net re-assignments (e.g., `R2.2: dc_plus → dc_plus_shunt`) combined with `component.add`;
- **Net cleanup:** When a net loses member pins, connected wires, junctions, and labels on the modified island are cleanly stripped via `kiutils` island BFS;
- **Stub attachment:** Re-assigned pins receive a short outward wire stub and a net label carrying their updated net name;
- **Power symbol anchoring:** Power symbols (`GND`, `+12V`, etc.) anchor their nets; attempts to move power symbol pins are rejected with a validation warning;
- **Symbol staging & library embedding:** Newly added components are placed in a clean staging column outside existing symbol origin bounds (`find_existing_symbols_bounds`), with missing `lib_id` definitions automatically embedded from KiCad's `sym-lib-table` and `Sim.*` properties copied to the instance.

---

## 6. Validation Gates

Before a mutation can be applied:

1. **Schema Gate (`INVALID_SCHEMA`, `UNSUPPORTED_OPERATION`):** Valid JSON conforming to `hephaistus/patch-plan/v1`.
2. **Semantic Gate (`UNKNOWN_COMPONENT`, `UNKNOWN_PIN`):** All referenced components and pin numbers exist in the parsed schematic state.
3. **Integrity Gate (`INTEGRITY_VIOLATION`):** No duplicate component references, duplicate UUIDs, or orphaned pin mappings in the target delta state.
4. **Round-Trip Gate (`ROUND_TRIP_FAILED`):** The delta is applied to an isolated temporary copy of the `.kicad_sch` file and re-parsed via `parse_schematic()` (plus optional `kicad-cli sch erc`) before touching the user's file.

---

## 7. Companion UI Architecture (`companion/`)

Implemented as a React 18 + TypeScript + Vite web/desktop application (`http://localhost:3000`) communicating with the FastAPI backend (`http://localhost:8000`):

- **Chat (`Chat.tsx`)** — Markdown/KaTeX rendering, collapsible `<think>` reasoning traces, inline `PatchApprovalCard` previews, and one-click Apply/Reject controls;
- **Schematic View (`SchematicView.tsx`)** — Component, pin, net, and SPICE directive browser;
- **Patch-Plan Diff (`PatchPlanDiff.tsx`)** — Detailed before/after delta inspection;
- **Context Inspector (`ContextInspector.tsx`)** — Live view of the 5-layer assembled LLM prompt and per-layer token budget consumption (`TokenBudgetView.tsx`);
- **History Browser (`HistoryBrowser.tsx`)** — FTS5 full-text search across past engineering queries and applied patches;
- **Settings (`Settings.tsx`)** — Provider (`Ollama` / `OpenRouter`) and model configuration;
- **Header Controls (`Layout.tsx`)** — Load Schematic dialog (`LoadSchematicDialog.tsx`), Import Simulation dialog (`ImportSimulationDialog.tsx`), and real-time session/simulation freshness badge (`SessionStatus.tsx`).

---

## 8. Implementation Status

| Capability | Status | Reference |
|------------|--------|-----------|
| KiCad `.kicad_sch` S-expression parser & JSON graph | ✅ Complete | `backend/hephaistus_circuit/parser.py` |
| `Y-UP` → `Y-DOWN` coordinate transform & `Net-(Ref-PadName)` naming | ✅ Complete | `backend/hephaistus_circuit/parser.py` |
| Stub-based net restructuring & 4-gate patch validation | ✅ Complete | `backend/hephaistus_circuit/engine.py`, `text_apply.py` |
| SPICE library `Sim.*` inheritance & `B-Source` (`Sim.Device="SPICE"`) synthesis | ✅ Complete | `backend/hephaistus_circuit/IMPLEMENTATION.md` |
| Simulation output ingestion (`ngspice` console, DC OP, `.raw`/`.csv` waveforms) | ✅ Complete | `backend/hephaistus_simulation/` |
| Project-scoped session persistence & FIFO simulation archive (`.circuitsmith/`) | ✅ Complete | `backend/hephaistus_context/persistence.py` |
| 5-layer token-budgeted LLM context assembly | ✅ Complete | `backend/hephaistus_context/context_service.py` |
| Multi-provider LLM orchestration (`Ollama` + `OpenRouter`) & `<think>` extraction | ✅ Complete | `backend/hephaistus_llm/orchestrator.py` |
| React + TypeScript Companion UI (6 views + dialogs) | ✅ Complete | `companion/src/` |
| Native KiCad schematic IPC plugin | ⏳ Future | Pending upstream KiCad schematic IPC API |
