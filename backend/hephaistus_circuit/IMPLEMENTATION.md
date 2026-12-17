# Circuit Engine Implementation (`hephaistus_circuit`)

This document provides the deep implementation reference for the **HephAIstus** deterministic circuit engine (`backend/hephaistus_circuit/`), covering `.kicad_sch` S-expression parsing, coordinate transformations, SPICE property inheritance, behavioral source (`B-source`) synthesis, 4-gate patch validation, and stub-based net restructuring.

---

## 1. Schematic Parser (`parser.py`)

### 1.1 S-Expression to Canonical JSON Graph

`parse_schematic()` converts a KiCad `.kicad_sch` file into a normalized JSON state dictionary:

```json
{
  "components": [
    {
      "uuid": "...",
      "reference": "R1",
      "libId": "Device:R",
      "value": "10k",
      "pins": [
        {"number": "1", "name": "~", "uuid": "...", "net": "dc_plus", "position": {"x": 100.0, "y": 50.0}},
        {"number": "2", "name": "~", "uuid": "...", "net": "dc_minus", "position": {"x": 100.0, "y": 100.0}}
      ],
      "properties": {"Value": "10k", "Reference": "R1"},
      "spice": {"device": "", "library": "", "name": "", "pins": "", "params": ""},
      "position": {"x": 100.0, "y": 75.0, "angle": 0}
    }
  ],
  "nets": [
    {"name": "dc_plus", "pins": ["R1.1", "C1.1"]},
    {"name": "dc_minus", "pins": ["R1.2", "C1.2"]}
  ],
  "simulation_directives": [
    {"type": "tran", "text": ".tran 1u 10m", "parameters": {"step": "1u", "stop": "10m"}}
  ]
}
```

### 1.2 Coordinate Transformation (`Y-UP` Library → `Y-DOWN` Schematic)

**Architectural Challenge:** KiCad library symbol definitions (`lib_symbols`) define pin offsets in a standard Cartesian `Y-UP` coordinate system, whereas KiCad schematic sheets place instances in a screen-space `Y-DOWN` coordinate system. Without negating the local Y axis prior to rotation/mirroring, asymmetrical or rotated multi-pin symbols (such as 4-terminal IGBTs with collector, gate, emitter, and case-temperature pins) map to inverted schematic coordinates and bind to the wrong wire islands.

**Implementation:**
When transforming a library pin `(lib_x, lib_y)` onto a placed symbol instance at `(sym_x, sym_y, angle, mirror)`:
1. Apply the symbol rotation and mirror matrix in local coordinates.
2. Negate the resulting Y offset when projecting into schematic space:
   ```python
   schematic_x = symbol_x + rotated_x
   schematic_y = symbol_y - rotated_y  # Y-UP library → Y-DOWN schematic
   ```
Both `parser.py` (for pin-to-wire net discovery) and `text_apply.py` (for attaching new wire stubs during patch application) enforce this exact transformation.

### 1.3 Wire-Only Connectivity & KiCad-Compatible Net Naming

- **Wire-Island BFS:** KiCad's electrical connectivity model is strictly wire-and-junction based (components do not merge nets across their terminals). The parser discovers connected wire islands via Breadth-First Search (BFS) over wire endpoints, junctions, global/local labels, and power symbols, aggregating multiple disjoint wire islands when they share an explicit net label.
- **Canonical Unnamed Net Naming (`Net-(Ref-PadName)`):** Rather than emitting arbitrary synthetic net IDs (`N$1`, `N$2`), unnamed wire islands are named deterministically using KiCad's netlist convention:
  ```python
  # Example: Net-(C1-Pad1) or Net-(B_gate3-N+)
  net_name = f"Net-({reference}-{pin_electrical_name_or_number})"
  ```
  Because electrical pin names (`C`, `G`, `E`, `Tc`, `N+`, `N-`) are extracted from `lib_symbols`, the parsed JSON state matches `kicad-cli` SPICE netlist exports and `ngspice` operating-point logs 1:1.

---

## 2. SPICE Property Inheritance & Behavioral Source (`B-Source`) Synthesis

### 2.1 KiCad's Two-Level Property Model

KiCad separates symbol properties across two levels in a `.kicad_sch` file:
1. **Library Symbol (`lib_symbols` section):** Defines default symbol metadata, including all SPICE simulation properties (`Sim.Device`, `Sim.Library`, `Sim.Name`, `Sim.Pins`, `Sim.Type`, `Sim.Params`).
2. **Placed Instance (`symbol` section):** Stores only instance-specific properties (`Reference`, `Value`, `Footprint`, `Datasheet`) and explicit overrides.

For complex power-electronics subcircuits (e.g., an IGBT module `Traction_Power_Components:2MBI1500XYF170_Switch`), the placed instance `Q1` typically contains only `Reference` and `Value`, relying on KiCad to inherit `Sim.*` attributes from `lib_symbols` at netlist export time.

### 2.2 Dual-Stage Property Inheritance (`parser.py` & `text_apply.py`)

To ensure both accurate LLM context and self-contained schematic mutations, HephAIstus implements SPICE property inheritance at two boundaries:

1. **Read-Path Merge (`parser.py`):**
   During schematic ingestion, the parser merges default properties from `lib_symbols[lib_id]` with instance properties (where non-empty instance properties override library defaults):
   ```python
   lib_props = {p.key: p.value for p in lib_sym.properties} if lib_sym else {}
   merged_props = {**lib_props, **instance_props}
   spice_props = {
       "device": merged_props.get("Sim.Device", ""),
       "library": merged_props.get("Sim.Library", ""),
       "name": merged_props.get("Sim.Name", ""),
       "pins": merged_props.get("Sim.Pins", ""),
       "params": merged_props.get("Sim.Params", ""),
   }
   ```
   Additionally, `spice_library.py` resolves any referenced `Sim.Library` `.lib` files relative to the project directory, strips comment lines (`*`), and injects the complete `.SUBCKT` and `.MODEL` definitions into the Session context layer.

2. **Write-Path Copy (`text_apply.py` → `create_symbol_instance()`):**
   When `component.add` instantiates a SPICE component (detected via `Sim.Device` in its `lib_symbol` block), `create_symbol_instance()` copies `Sim.Device`, `Sim.Type`, `Sim.Params`, `Sim.Pins`, `Sim.Library`, and `Sim.Name` directly onto the new component instance. This guarantees that newly added components (e.g., adding `Q2` and `Q3` as replicas of `Q1`) are 100% self-contained for `ngspice` simulation.

### 2.3 Behavioral Sources (`B-Sources`) & Escaped Property Values

Behavioral voltage/current sources (`B-sources`, e.g., constant-power loads or gate-drive modulators) require special mapping between the LLM's semantic `value` field and KiCad's SPICE netlist exporter:

```
LLM Patch Operation:
  {"type": "component.update_value", "reference": "B1", "value": "I=V(out)*0.5"}
    ↓ text_apply.py
KiCad Instance Properties:
  Sim.Device = "SPICE"
  Sim.Params = "type=\"B\" model=\"I=V(out)*0.5\"" (visible, no `(hide yes)`)
```

**Key Invariants Enforced by `text_apply.py`:**
- **`Sim.Device = "SPICE"`:** KiCad's SPICE exporter requires `Sim.Device` to be set to `"SPICE"` (with `type=\"B\"` inside `Sim.Params`) so the netlister emits a valid behavioral source line rather than an unmapped pin prefix.
- **`Sim.Params` Visibility:** `Sim.Params` is emitted without `(hide yes)` so KiCad's exporter includes the behavioral equation in the generated netlist.
- **Escaped Quote Parsing (`replace_property_value`):** Because `Sim.Params` contains nested escaped quotes (`\"`), `replace_property_value()` scans past `\"` escape sequences when locating the closing S-expression quote, preventing string truncation during in-place formula updates.
- **Runtime Expression Syntax:** The System context layer instructs the LLM to write runtime node/branch expressions without curly braces (e.g., `V=V(in)*2`, whereas `{param}` braces are reserved strictly for static `.param` constants).

---

## 3. Patch Validation Engine (`engine.py`)

### 3.1 Four-Stage Validation Pipeline

Every `hephaistus/patch-plan/v1` plan is validated sequentially:

1. **Schema Validation:** Verifies `schema == "hephaistus/patch-plan/v1"`, non-empty `intent`, and valid parameters for the 7 canonical operations (`CANONICAL_OPS`).
2. **Semantic Validation:** Confirms that every target component (`reference`) and pin (`pin`) exists in the parsed schematic state, and that `component.add` references do not collide with existing symbols.
3. **State Integrity Validation (`validate_state_integrity`):** Applies the operations to an in-memory copy of the JSON state (`compute_delta`) and verifies that all component UUIDs, pin UUIDs, and references remain unique.
4. **Temporary-Copy Round-Trip Validation:** Copies the `.kicad_sch` file into a `tempfile.TemporaryDirectory()`, applies the S-expression text mutations (`apply_delta_to_schematic`), and re-parses the resulting file via `parse_schematic()` (and optionally runs `kicad-cli sch erc`). If re-parsing fails, the mutation is aborted before touching the user's file.

### 3.2 Error Code Contract

| Error Code | Trigger Condition | Recovery Path |
|------------|-------------------|---------------|
| `INVALID_SCHEMA` | Malformed JSON or missing required operation keys | Fix JSON structure to match `hephaistus/patch-plan/v1` |
| `UNSUPPORTED_OPERATION` | Operation `type` not in the 7 canonical operations | Express change using supported atomic operations |
| `UNKNOWN_COMPONENT` | Target component reference does not exist in schematic | Query session state for exact component reference |
| `UNKNOWN_PIN` | Target pin number does not exist on component | Use valid pin number from component state |
| `INTEGRITY_VIOLATION` | Duplicate reference or UUID collision in target state | Choose a unique reference designator |
| `ROUND_TRIP_FAILED` | Modified temporary schematic failed `parse_schematic()` | Inspect S-expression formatting or library symbol block |
| `APPLY_FAILED` | Filesystem or text-level mutation error | Verify file permissions and schematic syntax |

---

## 4. Deterministic Text Apply (`text_apply.py`)

### 4.1 Stub-Based Net Restructuring

Rather than attempting fragile 2D geometric wire routing when inserting series components or splitting nets, HephAIstus uses **stub-based net restructuring**:

1. **Detect Modified Nets:** Identify any net whose member pin set changes (`old_pins - new_pins`).
2. **Island Wire Cleanup:** Use `kiutils` BFS over connected wire segments, junctions, and local labels to strip the obsolete wire island cleanly while leaving unrelated nets untouched.
3. **Power-Symbol Anchoring:** Power symbols (`power:...`) anchor their nets; attempts to reassign a power symbol pin are rejected with a warning.
4. **Wire-Stub + Label Attachment:** For every pin on a restructured net (and every pin on a newly added component), `text_apply.py` computes the exact schematic pin coordinates (applying the `Y-UP` → `Y-DOWN` transform), emits a short outward wire stub, and attaches a KiCad `(label "<net_name>" ...)` at the stub endpoint.

### 4.2 Symbol Staging & Bounding-Box Calculation (`find_existing_symbols_bounds`)

When `component.add` places new symbols onto the schematic, they are staged in a clean vertical column to the right of existing circuitry (`max_x + margin`).

- **Origin-Only Bounding Box:** `find_existing_symbols_bounds()` extracts only the **first** `(at x y angle)` block inside each `(symbol ...)` S-expression (the symbol's geometric origin), ignoring subsequent `(at ...)` blocks belonging to offset text properties (`Reference`, `Value`, `Footprint`). This ensures tight, predictable staging coordinates and exact pin-to-stub alignment.

### 4.3 Library Symbol Embedding

When `component.add` specifies a `lib_id` (e.g., `Device:R` or `Simulation_SPICE:VDC`) that is not yet present in the schematic's `(lib_symbols ...)` section:
1. `text_apply.py` resolves the symbol library file via KiCad's global or project `sym-lib-table`.
2. Extracts the complete `(symbol "<lib_id>" ...)` S-expression definition.
3. Embeds it into the schematic's `(lib_symbols ...)` header before inserting the component instance.

---

## 5. Simulation Directives (`simulation_directive.py`)

SPICE directives are stored as KiCad schematic `(text ...)` elements and managed through `simulation.set_directive` and `simulation.remove_directive`:

| Directive Type | Syntax Emitted | Structured Parameters |
|----------------|----------------|-----------------------|
| `tran` | `.tran <step> <stop> [start] [max_step]` | `step`, `stop`, `start`?, `max_step`? |
| `ac` | `.ac <type> <points> <start> <stop>` | `type` (`dec`/`oct`/`lin`), `points`, `start`, `stop` |
| `dc` | `.dc <source> <start> <stop> <step>` | `source`, `start`, `stop`, `step` |
| `op` | `.op` | *(none)* |
| `options` | `.options <key=value ...>` | Key-value dictionary (e.g., `reltol`, `abstol`, `method`) |
| `ic` | `.ic V(<node>)=<val> ...` | Initial condition node-voltage pairs |
| `nodeset` | `.nodeset V(<node>)=<val> ...` | DC convergence nodeset pairs |
| `include` | `.include "<library_path>"` | External SPICE `.lib` / `.sub` file path |

---

## 6. Verification & Testing

- **Automated Test Suite (`tests/test_circuit_engine.py`):** Covers schematic parsing, coordinate rotation invariance, no-op round-trips, series shunt insertion (`net.split` + `component.add`), chained net splits, library symbol embedding, SPICE property inheritance, and duplicate-UUID rejection.
- **Test Schematics (`fixtures/schematics/`):**
  - `rectifier.kicad_sch` — Full-bridge rectifier + filter stage with `FUJI_2MBI1500XYF170.lib` SPICE subcircuit models.

---

## Related Documents

- [`docs/ARCHITECTURE.md`](../../docs/ARCHITECTURE.md) — System-wide 4-layer architecture
- [`docs/patch-plan-v1.md`](../../docs/patch-plan-v1.md) — Formal `hephaistus/patch-plan/v1` JSON schema
- [`docs/AGENT.md`](../../docs/AGENT.md) — Developer & AI agent orientation
