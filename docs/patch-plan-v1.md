# HephAIstus Patch Plan v1 Specification (`hephaistus/patch-plan/v1`)

`hephaistus/patch-plan/v1` is the deterministic JSON contract between the **CircuitSmith** AI copilot and the **HephAIstus** circuit engine (`backend/hephaistus_circuit/`).

Instead of allowing an LLM to edit `.kicad_sch` S-expression files directly, all schematic and simulation modifications must be expressed as a declarative patch plan containing a human-readable `intent` and an ordered list of atomic `operations`.

```json
{
  "schema": "hephaistus/patch-plan/v1",
  "intent": "Insert a 1mΩ current-sense shunt between C1 and R2",
  "operations": [
    {
      "type": "net.split",
      "origin_net": "dc_plus",
      "move_pins": ["R2.2"],
      "new_net": "dc_plus_shunt"
    },
    {
      "type": "component.add",
      "component": {
        "reference": "R3",
        "lib_id": "Device:R",
        "value": "0.001",
        "pins": {
          "1": "dc_plus",
          "2": "dc_plus_shunt"
        }
      }
    }
  ]
}
```

---

## Supported Atomic Operations (7)

### 1. `pin.assign_net`

Assign an existing component pin to a target net via stub-based net restructuring.

```json
{
  "type": "pin.assign_net",
  "reference": "R2",
  "pin": "2",
  "net": "dc_plus_shunt"
}
```

### 2. `net.split`

Move one or more existing pins from `origin_net` to `new_net`. The backend translates this into deterministic pin re-assignments and labeled wire stubs.

```json
{
  "type": "net.split",
  "origin_net": "dc_plus",
  "move_pins": ["R2.2"],
  "new_net": "dc_plus_shunt"
}
```

### 3. `component.add`

Instantiate a new component by reference designator, KiCad library ID (`lib_id`), value, and pin-to-net bindings. Missing library symbols are auto-embedded from `sym-lib-table`, and `Sim.*` properties are automatically inherited from the library symbol.

```json
{
  "type": "component.add",
  "component": {
    "reference": "R3",
    "lib_id": "Device:R",
    "value": "0.001",
    "pins": {
      "1": "dc_plus",
      "2": "dc_plus_shunt"
    }
  }
}
```

### 4. `component.update_value`

Update a component's KiCad `Value` property (or `Sim.Params` behavioral equation when the target component is a SPICE `B-source`).

```json
{
  "type": "component.update_value",
  "reference": "R2",
  "value": "1.2k"
}
```

### 5. `component.remove`

Remove a component instance from the schematic by reference designator.

```json
{
  "type": "component.remove",
  "reference": "R3"
}
```

### 6. `simulation.set_directive`

Create or update a SPICE simulation directive text block in the schematic.

```json
{
  "type": "simulation.set_directive",
  "directive": "tran",
  "parameters": {
    "step": "1u",
    "stop": "10m",
    "start": "0"
  }
}
```

**Supported Directive Types:**
- `tran` — Transient analysis (`.tran <step> <stop> [start] [max_step]`)
- `ac` — AC small-signal sweep (`.ac <dec|oct|lin> <points> <start> <stop>`)
- `dc` — DC transfer sweep (`.dc <source> <start> <stop> <step>`)
- `op` — DC operating point (`.op`)
- `options` — Simulator solver options (`.options key=value ...`)
- `ic` — Initial node conditions (`.ic V(<node>)=<val> ...`)
- `nodeset` — DC convergence nodesets (`.nodeset V(<node>)=<val> ...`)
- `include` — External SPICE library inclusion (`.include "<library_path>"`)

### 7. `simulation.remove_directive`

Remove an existing SPICE directive by type.

```json
{
  "type": "simulation.remove_directive",
  "directive": "tran"
}
```

---

## Four-Stage Validation Pipeline

Every patch plan is verified through four sequential gates in `backend/hephaistus_circuit/engine.py`:

1. **Schema Validation** — Verifies `schema`, `intent`, `operations` list, and required per-operation fields.
2. **Semantic Validation** — Confirms all referenced components and pin numbers exist in the parsed schematic state.
3. **Graph Integrity Validation** — Ensures zero duplicate UUIDs, zero duplicate component references, and valid pin-to-net mappings in the target state delta.
4. **Temporary-Copy Round-Trip Validation** — Applies the S-expression mutations to an isolated temporary copy of the `.kicad_sch` file and re-parses it (`parse_schematic()`) before any change is written to the original file.

---

## Result Envelope & Error Codes

Validation (`POST /api/patch/validate` or `--dry-run`) and application (`POST /api/patch/apply`) return a structured envelope:

```json
{
  "status": "validated",
  "schema": "hephaistus/patch-plan/v1",
  "intent": "Insert a 1mΩ current-sense shunt between C1 and R2",
  "plan_id": "...",
  "created_at": "...",
  "delta": {
    "connection_changes": [...],
    "added_components": [...]
  },
  "affected": {
    "components": ["R2", "R3"],
    "nets": ["dc_plus", "dc_plus_shunt"]
  },
  "changes": [...],
  "warnings": [],
  "round_trip": {
    "parse_ok": true,
    "erc_exit": null
  }
}
```

### Canonical Error Codes

| Error Code | Description |
|------------|-------------|
| `INVALID_SCHEMA` | Malformed JSON, unsupported schema string, or missing required fields |
| `UNSUPPORTED_OPERATION` | Operation `type` outside the 7 canonical v1 operations |
| `UNKNOWN_COMPONENT` | Referenced component designator does not exist in schematic |
| `UNKNOWN_PIN` | Referenced pin number does not exist on target component |
| `INTEGRITY_VIOLATION` | Duplicate component reference, duplicate UUID, or invalid graph state |
| `ROUND_TRIP_FAILED` | Temporary-copy write or re-parse validation failed |
| `APPLY_FAILED` | Final S-expression text mutation failed |

---

## CLI Usage

```bash
source .venv/bin/activate

# Validate a patch plan without touching the original file (--dry-run)
hephaistus-circuit apply-plan \
  fixtures/schematics/rectifier.kicad_sch \
  examples/patches/insert_shunt.json \
  --dry-run

# Apply a validated patch plan to a schematic copy
cp fixtures/schematics/rectifier.kicad_sch /tmp/rectifier_test.kicad_sch
hephaistus-circuit apply-plan \
  /tmp/rectifier_test.kicad_sch \
  examples/patches/insert_shunt.json
```
