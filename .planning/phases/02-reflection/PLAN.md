# Phase 2 — Reflection engine (CRITICAL) — REFINED DIAGNOSIS

**Goal (DONE-when):** `cron:process_reflection` completes (j_complete increments) and a reflection point lands in Qdrant.

## Diagnosis (re-verified live 2026-06-04 12:00 — differs from BOTH the audit and Codex)
- Reflection IS genuinely failing now: `j_failed=21, j_complete=0`.
- Error is NO LONGER `ConnectError` — the audit/Codex "Ollama bound to 127.0.0.1 → unreachable / rebind to 0.0.0.0" claim is **outdated**. It is now **403 Forbidden** from `host.docker.internal:11434/api/generate`.
- Disambiguated from inside the worker container:
  - `GET /api/tags` → **200** (connection + origin fine).
  - `POST /api/generate {model: llama3.2:latest}` → **200**.
  - `POST /api/generate {model: deepseek-v4-flash:cloud}` → **403** *"this model requires a subscription, upgrade for access"*.
- **Root cause: the worker targets the CLOUD model `deepseek-v4-flash:cloud` (llm.py default) with no subscription/key.** Local models (`llama3.2:latest`, `qwen2.5:14b`, `deepseek-r1`) are pulled and reachable from the container.

## Requirements
- **R2.1** Point the worker reflection LLM at a LOCAL Ollama model (no cloud subscription).
- **R2.2** Reversible config (worker env) only — no host Ollama restart, no Hermes gateway restart, no `OLLAMA_ORIGINS` change.
- **R2.3** `process_reflection` completes (no 403; `j_complete` increments).
- **R2.4** Keep repo compose and deployed compose identical; default to a LOCAL model so the cloud default can't silently return.

## Plan (next iteration)
1. Verify repo `docker/docker-compose.yml` == deployed `~/memory-os/docker-compose.yml`; add `OLLAMA_BASE_URL` + `OLLAMA_MODEL` passthrough to `worker.environment` in BOTH (default `OLLAMA_MODEL` to a local model, never the cloud one).
2. Set `OLLAMA_MODEL=llama3.2:latest` in `~/memory-os/.env`.
3. Recreate the worker container (`docker compose up -d worker`) — background worker, not a Hermes session.

## Verify gate
- [ ] Worker env shows `OLLAMA_MODEL=llama3.2:latest`.
- [ ] Enqueue one `process_reflection` → worker log shows completion, NO 403, `j_complete` increments.
- [ ] A reflection point lands in Qdrant. NOTE: depends on source memories with `reflection_count<3`; collection is ~6 smoke-test points, so if reflection no-ops for lack of source, mark the LLM path fixed and defer point-landing validation to after Phase 4 content seeding.

## Decisions
- Model = `llama3.2:latest` (fast, low-RAM, confirmed 200 within the 300s ARQ timeout) over `qwen2.5:14b` (heavier, RAM/timeout risk). Reversible via `OLLAMA_MODEL`. qwen2.5:14b noted as an optional quality upgrade.
- No Ollama host restart / no `OLLAMA_ORIGINS` — origin already works (tags 200); only the model was wrong.
