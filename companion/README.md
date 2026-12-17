# CircuitSmith Companion UI (`companion/`)

React 18 + TypeScript + Vite web/desktop interface for **CircuitSmith** (powered by the **HephAIstus** core engine).

---

## Development Quick Start

```bash
cd companion
npm install

# Start Vite dev server on http://localhost:3000
npm run dev

# Build production bundle
npm run build
```

---

## Frontend Architecture

- **Framework:** React 18 + TypeScript
- **Build Tool:** Vite (`port 3000` in development)
- **UI Primitives:** Radix UI + custom engineering dark/light theme (`src/styles/index.css`, `src/components/Layout.css`)
- **Math & Markdown:** `MarkdownRenderer.tsx` with KaTeX formula support and collapsible `<think>` reasoning traces
- **State Management:** `AppContext.tsx` and `DialogContext.tsx` with custom hooks (`useSession`, `useSchematic`, `useSimulation`, `useLLM`, `useLLMProviders`)

---

## Application Views (`src/pages/`)

| Route / View | Component | Purpose |
|--------------|-----------|---------|
| **Chat** (`/chat` or default) | `Chat.tsx` | Conversational engineering copilot, collapsible `<think>` blocks, inline `PatchApprovalCard` validation & one-click Apply/Reject |
| **Schematic View** (`/`) | `SchematicView.tsx` | Interactive browser for parsed schematic components, pin-to-net bindings, and SPICE directives |
| **Patch-Plan Diff** (`/diff`) | `PatchPlanDiff.tsx` | Side-by-side structural delta inspection (`DiffView.tsx`) before applying mutations |
| **Context Inspector** (`/context`) | `ContextInspector.tsx` | Live inspection of the 5-layer LLM prompt (`ContextView.tsx`) and per-layer token usage (`TokenBudgetView.tsx`) |
| **History Browser** (`/history`) | `HistoryBrowser.tsx` | Full-text search (`SQLite FTS5`) across project conversation history and past patch decisions |
| **Settings** (`/settings`) | `Settings.tsx` | LLM provider (`Ollama` / `OpenRouter`), model selection (`LLMSelector.tsx`), and request timeout configuration |

### Global Header Controls (`src/components/Layout.tsx`)

- **Load Schematic (`LoadSchematicDialog.tsx`):** Loads a `.kicad_sch` file and initializes/restores `<project>/.circuitsmith/`.
- **Import Simulation (`ImportSimulationDialog.tsx`):** Ingests `ngspice` CSV waveforms and/or console logs into `<project>/.circuitsmith/simulations/`.
- **Session & Freshness Badge (`SessionStatus.tsx`):** Displays active project, component/net count, and real-time simulation freshness (`current` vs. `stale`).

---

## Backend API Integration (`http://localhost:8000`)

The Companion UI communicates with the FastAPI backend (`backend/api/server.py`) across 20 endpoints:

### Session & Schematic Endpoints
- `GET /` — Health check (`{"status": "ok", "service": "hephaistus-companion-api"}`)
- `GET /api/session/status` — Active session metadata, schematic hash, SPICE libraries, and simulation freshness
- `POST /api/session/restore` — Restore persisted session from `<project>/.circuitsmith/session.json`
- `POST /api/schematic/load` — Parse `.kicad_sch` file, discover project root, and load `.lib` SPICE models
- `GET /api/schematic/state` — Full component, pin, net, and SPICE directive graph
- `GET /api/schematic/check-stale` — Check whether `.kicad_sch` has been modified on disk

### Simulation Endpoints
- `GET /api/simulation/state` — Active simulation run status, convergence, and staleness warning
- `POST /api/simulation/load` — Load existing simulation run from `.circuitsmith/simulations/`
- `POST /api/simulation/import` — Ingest new CSV waveform and/or `ngspice` console log (archiving prior runs via FIFO)

### Context, LLM & Patch Endpoints
- `GET /api/llm/providers` — Available `Ollama` and `OpenRouter` providers and models
- `POST /api/context/assemble` — Assemble 5-layer token-budgeted context for inspection
- `POST /api/llm/generate` — Execute LLM turn, extract `<think>` reasoning trace, and parse/validate `hephaistus/patch-plan/v1`
- `POST /api/patch/validate` — Run 4-stage validation on a candidate patch plan (`--dry-run`)
- `POST /api/patch/apply` — Apply validated patch plan to `.kicad_sch` and re-verify round-trip parse
- `GET /api/debug/last-prompt` — Retrieve `<project>/.circuitsmith/last_prompt.json`

### History Endpoints
- `GET /api/history/search` — Full-text FTS5 search over project conversation history
- `GET /api/history/recent` — Retrieve recent exchanges
- `GET /api/history/stats` — Conversation and token statistics
- `POST /api/summary/generate` — Condense older history exchanges
- `DELETE /api/history` — Clear current project conversation history
