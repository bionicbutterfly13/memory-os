# Milestone: memory-os-repair

Stabilize and repair the **Memory OS / Hermes production runtime**. Fix verified issues in criticality order; each phase carries a PLAN, a verify gate (real command evidence), and a Codex adherence verdict (EVAL.md) before its commit is accepted.

**Scope:** the production runtime only — `~/.hermes` runtime, the `~/memory-os` Docker stack, and production code under `/Volumes/Asylum/repos/memory-os`.
**Out of scope (never touched):** the development framework and its `learnship_commands` plugin — adhered to as process, never altered or audited.
**Artifacts:** this `.planning/` tree (dev workspace) only; never written into `~/.hermes`.

## Phases

| # | Phase | Criticality | Done-when |
|---|-------|-------------|-----------|
| 0 | safety-net | precondition | HEAD == running system (5 live files committed on a branch) |
| 1 | hindsight | CRITICAL | live `hindsight_recall` succeeds (not the load-time false-green) |
| 2 | reflection | CRITICAL | `cron:process_reflection` completes; a reflection point lands in Qdrant |
| 3 | capture-fidelity | high | a new fabric entry is LLM-extracted, not legacy-truncated |
| 4 | semantic-layer | high | `knowledge_base` grows past smoke-test points; `qdrant_search` returns real hits |
| 5 | scheduling | medium | all 5 maintenance jobs registered and each fires once cleanly |
| 6 | hardening | medium | gateway launchd-managed; healthchecks; telemetry/lineage recorded; docs reconciled |

**Cadence:** run Phases 0→1→2, then PAUSE for user review; on go-ahead run 3→6 continuously, pausing only at hard gates.

## Hard gates (stop and ask)
New/rotated secret · restart while a user Hermes session is active · irreversible/destructive op · real spend / outbound publishing · a verify gate failing twice.
