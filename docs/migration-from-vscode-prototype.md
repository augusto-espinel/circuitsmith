# Migration from the VS Code Prototype

Historical Record Date: 2026-08-19

## Purpose

This document records how the initial VS Code extension prototype was archived and what the standalone **CircuitSmith** companion architecture (`main` branch) preserved, retired, and replaced.

## Archive Reference

The initial VS Code extension implementation is preserved in git history:

- **Archive Branch:** `archive/vscode-prototype`
- **Archive Tag:** `vscode-prototype-2026-08-19`

## Architectural Evolution

The product architecture evolved from a VS Code-hosted extension into a standalone web/desktop companion (`FastAPI` + `React/Vite`) sitting beside KiCad:

| Initial VS Code Prototype | CircuitSmith / HephAIstus Architecture |
|---------------------------|----------------------------------------|
| VS Code extension webview | Standalone React + TypeScript Companion UI (`companion/`) |
| Persisted `state.json` ledger | On-demand circuit graph derived directly from `.kicad_sch` |
| Extension-coupled LLM calls | Multi-provider Python orchestrator (`hephaistus_llm`) + 5-layer context service (`hephaistus_context`) |
| Manual text edits | 4-gate validated `hephaistus/patch-plan/v1` with stub-based net restructuring |
| Simulation placeholder | Full `ngspice` console, DC OP, and waveform compression module (`hephaistus_simulation`) |
| Global extension storage | Project-scoped `<project>/.circuitsmith/` persistence (`session.json`, FTS5 `history.db`, FIFO simulation archive) |

## Core Engineering Lessons Retained

1. **Round-Trip Fidelity Is the Critical Gate:** Every `.kicad_sch` mutation must preserve S-expression formatting, UUIDs, symbol instances, `lib_symbols`, and `Sim.*` properties, verified by a temporary-copy re-parse before touching the user's file.
2. **Stub-Based Restructuring Beats Wire Geometry Surgery:** Expressing topological edits as pin net re-assignments with short labeled wire stubs avoids corrupting human-authored wire routing.
3. **Neuro-Symbolic Separation:** The LLM proposes declarative JSON patch plans (`hephaistus/patch-plan/v1`); the deterministic backend validates and applies them.
4. **Structured Simulation Telemetry:** Simulator console logs, operating points, and waveforms are parsed and summarized deterministically rather than pasted as raw text or screenshots.
