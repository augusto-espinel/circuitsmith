# CircuitSmith Vision

## One-Sentence Vision

**CircuitSmith** (powered by the **HephAIstus** core engine) is an AI copilot for KiCad schematic design and SPICE circuit simulation that eliminates manual copy/paste mediation between the electronics engineer, the design files, and the simulation environment.

---

## Problem Statement

Engineers increasingly use Large Language Models (LLMs) to reason about power electronics and analog/mixed-signal circuits, but conventional chat workflows remain manual, lossy, and error-prone:

- Copy raw `.kicad_sch` S-expression files or netlists into a chat window.
- Screenshot waveforms or schematic regions.
- Paste convergence errors from an `ngspice` console.
- Manually transcribe proposed component or wiring changes back into KiCad.
- Re-run Electrical Rules Checks (ERC) and simulations by hand.

That workflow wastes expert engineering attention on context transport rather than circuit analysis.

Initial power-electronics design experiments demonstrated the core value of LLM-assisted engineering: identifying multi-level rectifier wiring mistakes, tuning transient convergence parameters, and synthesizing behavioral constant-power-load (`B-source`) models. CircuitSmith automates the deterministic context and action loop around that capability.

---

## Product Concept

CircuitSmith is a companion application that sits beside KiCad. It pairs a conversational engineering interface with a deterministic circuit graph and simulation engine (**HephAIstus Core**).

The companion can:

- Ingest the active KiCad schematic hierarchy and embedded/external SPICE subcircuit libraries (`.lib`);
- Read ERC reports, `ngspice` console logs, DC operating points, and transient waveform data;
- Answer questions grounded in exact component references, pin assignments, and net names;
- Propose structured schematic or simulation changes (`hephaistus/patch-plan/v1`);
- Present an inspectable diff preview before modifying any file;
- Execute changes through a 4-stage deterministic validation gate (including round-trip re-parsing);
- Preserve a project-scoped audit trail and simulation archive in `<project>/.circuitsmith/`.

---

## Operating Principles

### 1. Human Owns Geometry and Engineering Judgment

The engineer remains responsible for schematic layout, visual organization, topology architecture, safety margins, and final acceptance. CircuitSmith assists with circuit analysis, parameter tuning, topology exploration, and validated patch application.

### 2. KiCad Files Are the Single Source of Truth

The canonical circuit graph is derived directly from `.kicad_sch` files on demand. No external database is allowed to drift from the underlying KiCad schematic.

### 3. LLM Proposes; Deterministic Backend Disposes

The LLM (**CircuitSmith**) may explain, diagnose, and propose a structured JSON patch plan (`hephaistus/patch-plan/v1`). The deterministic backend (**HephAIstus**) parses, validates, applies, and verifies. The LLM never performs free-form text rewriting on `.kicad_sch` files.

### 4. Every Mutation Is Previewable

Proposed schematic or simulation mutations are presented as inspectable approval cards showing:

- Engineering intent;
- Affected components, pins, nets, or simulation directives;
- Validation status (schema, semantic, integrity, and temporary-copy round-trip parse);
- Explicit **Apply** and **Reject** controls.

### 5. Deterministic Verification Follows Every Action

Every accepted mutation is verified by re-parsing the modified schematic and checking graph invariants. Schematic edits can additionally be validated via `kicad-cli sch erc`, and simulation edits can be cross-checked against subsequent simulation runs.

---

## Target Experience

An engineer can open a KiCad schematic in CircuitSmith and ask:

- *"Why is this rectifier or inverter stage wired incorrectly?"*
- *"Which net is connected to pin 4 (`Tc`) of IGBT `Q1`?"*
- *"Why is transient analysis failing to converge around `t = 1.2 ms`?"*
- *"What changed between the current simulation run and the previous run?"*
- *"How should I model the output stage as a behavioral constant-power load?"*
- *"Insert a `1 mΩ` current-sense shunt between `C1` and `R2`."*

CircuitSmith answers using exact schematic and simulation telemetry, proposes a validated `hephaistus/patch-plan/v1` card when a mutation is requested, and applies it only upon confirmation.

---

## Strategic Boundary

CircuitSmith is **not**:

- A replacement for formal electrical engineering sign-off;
- An autonomous agent that mutates schematics silently in the background;
- A generic chat wrapper detached from deterministic EDA state;
- An automatic PCB autorouter or geometric layout engine.

## Host Architecture Posture

Because upstream KiCad IPC API support is currently focused on the PCB editor (`pcbnew`) while schematic IPC matures, CircuitSmith operates as a standalone web/desktop companion (`FastAPI` + `React/Vite`, Tauri-ready) communicating directly with `.kicad_sch` files, SPICE libraries, and `ngspice` outputs. An optional KiCad IPC adapter is planned as a drop-in layer once schematic IPC stabilizes.

## Success Definition

CircuitSmith succeeds when an engineer can iterate through circuit diagnosis, schematic modification, and SPICE simulation analysis without manually copying files, screenshots, plots, or console logs into an external chat.
