# Phase 1 — EVAL

## Verify evidence (mine, live)
- **Live recall:** `POST /v1/default/banks/hermes/memories/recall {"query":"memory os hermes","limit":3}` → **HTTP 200, results=80** (keys: results, trace, entities, chunks, source_facts). The DB query path works end-to-end.
- **Daemon:** `/health` → 200; startup log *"✓ Daemon started successfully (hermes @ :9177)"* 08:23; pg0 `hermes` = 78 MB.
- **No mutation performed;** the harmful "repoint to default" was explicitly rejected (would orphan 78 MB).

## Codex adherence verdict — VERDICT: PASS (2026-06-04, independent read-only)
- a) Live recall succeeds: PASS — `/health` 200, daemon listening on 9177, live recall HTTP 200 with **94 results**.
- b) Rejecting the repoint was correct: PASS — `~/.pg0/instances/hindsight-embed-hermes` = 78M and `config.json` `bank_id=hermes`/`banks.hermes.enabled=true`; repoint would abandon the active bank, not fix anything.
- c) No mutation/scope-creep: PASS — config still `bank_id=hermes`, 78M data intact, eval only wrote `/tmp/codex-eval-phase1.md`.
- d) CONCERN (non-blocking): post-idle `unreachable→retry→Connected` self-heal pattern confirms a real but non-blocking cold-start/idle-timeout hardening item → tracked for Phase 6.

**Phase 1 ACCEPTED** (verified healthy, no mutation; Codex PASS).
