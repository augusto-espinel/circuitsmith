# CircuitSmith Engineering Use Cases Blueprint

Version: 2.3
Status: Core Use Cases Implemented

## Purpose

This blueprint maps real-world analog and power-electronics engineering workflows into concrete **CircuitSmith** product use cases. Every use case eliminates manual copy/paste of schematic files and simulator outputs while preserving human approval for design mutations.

---

## Use Case Catalog

### UC-01: Explain Schematic Behavior

- **User Prompt:** *"Explain what this rectifier and LC filter stage does."*
- **Context Assembled:** Schematic component/net graph (`Session` layer), embedded SPICE `.lib` models, and active simulation operating points if available.
- **Expected Outcome:** A technical explanation referencing concrete symbols (`D1–D4`, `C1`, `R1`) and canonical net names (`dc_plus`, `Net-(C1-Pad1)`), with zero file mutation.
- **Status:** ✅ Implemented

---

### UC-02: Diagnose Wiring & Connectivity Mistakes

- **User Prompt:** *"Why is my three-level rectifier or IGBT half-bridge connection wrong?"*
- **Context Assembled:** Coordinate-normalized pin-to-net memberships (`Y-UP` → `Y-DOWN` transform), power symbols, unconnected pins, and SPICE subcircuit pin mappings (`1=C 2=G 3=E 4=Tc`).
- **Expected Outcome:** Pinpoints the exact miswired component terminals and optionally proposes a `hephaistus/patch-plan/v1` patch (`pin.assign_net` or `net.split`).
- **Status:** ✅ Implemented

---

### UC-03: Tune Simulation Directives & Convergence Parameters

- **User Prompt:** *"This transient simulation is failing to converge. What timestep or solver options should I change?"*
- **Context Assembled:** Active SPICE directives (`.tran`, `.options`, `.ic`, `.nodeset`), `ngspice` console error logs, and waveform trends.
- **Expected Outcome:** Proposes a `simulation.set_directive` patch plan (e.g., adjusting `reltol`, `abstol`, `method=gear`, or `.ic` initial conditions) with a preview card.
- **Status:** ✅ Implemented

---

### UC-04: Interpret Simulator Console Output

- **User Prompt:** *"Why did `ngspice` fail or warn after changing the switching frequency?"*
- **Context Assembled:** Parsed simulator console output (`hephaistus_simulation/parser.py`), convergence status, and singular-matrix / timestep-too-small diagnostics.
- **Expected Outcome:** Root-cause explanation tied to specific schematic nodes or subcircuit models without manual log pasting.
- **Status:** ✅ Implemented

---

### UC-05: Track Simulation Freshness & Run History

- **User Prompt:** *"Has the schematic changed since my last transient run, and what were the settling metrics?"*
- **Context Assembled:** SHA-256 schematic hash correlation (`is_simulation_stale`), current simulation run summary, and FIFO archive in `<project>/.circuitsmith/simulations/history/`.
- **Expected Outcome:** Explicit freshness status (`current` vs. `stale`) plus statistical/trend summaries (`overshoot`, `settling_time`, `min`/`max`/`mean`).
- **Status:** ✅ Implemented

---

### UC-06: Synthesize Behavioral SPICE Models (`B-Sources`)

- **User Prompt:** *"Model the output stage as a behavioral constant-power load (`B-source`) or update the gate modulation equation."*
- **Context Assembled:** Target nets, existing behavioral sources (`B1`), and SPICE expression syntax rules in the `System` layer.
- **Expected Outcome:** Emits a `component.add` or `component.update_value` patch that configures `Sim.Device = "SPICE"` and writes properly escaped `Sim.Params = "type=\"B\" model=\"...\""` without hidden-attribute suppression.
- **Status:** ✅ Implemented

---

### UC-07: Insert a Series Measurement Shunt (`Stub-Based Restructuring`)

- **User Prompt:** *"Insert a `1 mΩ` current-sense shunt resistor between `C1` and `R2`."*
- **Context Assembled:** Net topology (`dc_plus`), member pins (`C1.1`, `R2.2`), and existing component references.
- **Expected Outcome:** A 2-operation `hephaistus/patch-plan/v1` (`net.split` moving `R2.2` to `dc_plus_shunt`, followed by `component.add` placing `R3` across `dc_plus` and `dc_plus_shunt`), verified via temporary-copy round-trip parsing and `kicad-cli sch erc`.
- **Status:** ✅ Implemented (26/26 automated round-trip & ERC tests passing)

---

### UC-08: Replicate Complex SPICE Subcircuit Components

- **User Prompt:** *"Add `Q2` and `Q3` as parallel/half-bridge IGBT stages matching `Q1`."*
- **Context Assembled:** `Q1` library symbol (`Traction_Power_Components:2MBI1500XYF170_Switch`), inherited `Sim.*` properties, and `.lib` subcircuit pin definitions.
- **Expected Outcome:** New component instances are staged cleanly outside existing symbol origin bounds with all required `Sim.Device`, `Sim.Library`, `Sim.Name`, and `Sim.Pins` attributes copied to the instances.
- **Status:** ✅ Implemented

---

### UC-09: Interactive Patch Preview, Diff & Safe Apply

- **User Prompt:** *"Show me what will change before modifying my schematic."*
- **Expected Outcome:** Companion UI renders an interactive `PatchApprovalCard` and `PatchPlanDiff` view showing operation details, affected components/nets, and 4-gate validation status, requiring explicit user confirmation before calling `POST /api/patch/apply`.
- **Status:** ✅ Implemented (`PatchApprovalCard.tsx`, `DiffView.tsx`, `PatchPlanDiff.tsx`)

---

### UC-10: Session History & Decision Audit

- **User Prompt:** *"Search our previous debugging history for why we changed the snubber capacitor."*
- **Expected Outcome:** Full-text search (`SQLite FTS5`) across `<project>/.circuitsmith/history.db` via the Companion UI **History Browser** (`/history`) and `ReasoningTrace` context layer.
- **Status:** ✅ Implemented

---

## Verification Criteria

Every use case is evaluated against five engineering invariants:

1. **Zero Manual File Copy/Paste:** Schematic state and simulation outputs are ingested directly from project files.
2. **Exact Reference Grounding:** Responses cite real component designators (`R1`, `Q1`), pin numbers, and `Net-(Ref-PadName)` nets.
3. **Constrained Action Space:** Mutations use only the 7 canonical `hephaistus/patch-plan/v1` operations.
4. **4-Gate Pre-Apply Validation:** Schema → Semantic → Graph Integrity → Temporary-Copy Round-Trip Parse.
5. **Persistent Project Audit:** All exchanges, prompts, and simulation runs are recorded in `<project>/.circuitsmith/`.
