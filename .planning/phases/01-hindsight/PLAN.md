# Phase 1 — Hindsight (CRITICAL) — CORRECTED DIAGNOSIS

**Goal (DONE-when):** a live `hindsight_recall` succeeds (not a load-time check).

## Diagnosis correction (deviation from the goal's framing)
The goal states: *"daemon targets a profile 'hermes' that doesn't exist; repoint to default."* Investigation shows this is a **misdiagnosis**:
- `hermes` is the intended **data-isolation namespace / bank**, not a Hermes agent profile. The pg0 instance `~/.pg0/instances/hindsight-embed-hermes/` **exists** and holds **78 MB** of real memory data.
- The daemon is **healthy and running**: PID listening on `127.0.0.1:9177`; `GET /health` → 200; startup log *"✓ Daemon started successfully (hermes @ :9177)"* at 08:23 today.
- The audit's *"Failed to start daemon"* / 344s error was a one-time slow **pg0 cold-start**; the *"unreachable → retry → connected"* pattern is normal **idle-timeout (3600s)** behavior that self-heals via the client's built-in single retry.
- "Repoint to default" would **abandon the 78 MB `hermes` instance** and create an empty one → harmful. **REJECTED.**

## Requirements
- **R1.1** Verify a live recall returns real results from bank `hermes`.
- **R1.2** Make NO destructive change (no profile repoint, no data loss).
- **R1.3** (optional/deferred → Phase 6) reduce post-idle cold-start friction.

## Verify gate (must-haves)
- [x] `POST /v1/default/banks/hermes/memories/recall {"query":"memory os hermes"}` → **HTTP 200, 80 results** (keys: results, trace, entities, chunks, source_facts) — exercises the live DB query path.
- [x] Daemon `/health` 200; pg0 `hermes` instance 78 MB intact.

## Decision
**Phase 1 resolved by verification — NO mutation required.** Hindsight is operational.
Deferred optional hardening (Phase 6): raise client `timeout` (120→300s) and/or `idle_timeout` in `~/.hermes/hindsight/config.json` so post-idle cold-starts don't surface transient errors. Reversible config + gateway restart; not urgent (recall works and self-heals).
