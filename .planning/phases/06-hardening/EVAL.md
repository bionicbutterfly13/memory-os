# Phase 6 — Hardening (partial) — EVAL

**Done this pass:**
- **Docs reconciliation (commit b3a2132):** `setup/install.md` + `infrastructure/architecture.md` flipped to document **OpenAI text-embedding-3-large @ EMBEDDING_DIMS=3072** as the default backend, with OpenRouter qwen3-embedding-8b @4096 as the noted alternative; documented `ICARUS_EXTRACTION_OPENAI_MODEL` (gpt-4o-mini); fixed the troubleshooting + architecture key/dims tables. `ICARUS_EXTRACTION_MAX_TOKENS=4096` left intact (correct).
- **Dedup auth fix (commit b568259):** `file_ingestion.py upsert_with_dedup` now sends the Qdrant `api-key` header on its pre-write search (added `QDRANT_API_KEY` env). py_compile OK. **Takes effect only after a worker image rebuild** (`docker compose build worker && up -d worker`) — DEFERRED (heavier action; confirm/ask).

**Deferred / optional (need user go-ahead):**
- Phase 5 scheduling (cron for maintenance scripts; decay needs `backfill_decay_metadata.py --commit` first).
- Worker rebuild (activates dedup fix).
- Default-profile gateway restart (activates CE + OpenAI-extraction on default; manual-process restart is finicky).
- qwen2.5:14b reflection (valid JSON); hindsight client timeout bump (cold-start).

**Codex eval — VERDICT: PASS** (all 4 confirmed): docs flip OpenAI/3072 default with OpenRouter/4096 as labeled alternative (no stray 4096-as-default; gpt-4o-mini documented); dedup adds QDRANT_API_KEY + api-key header, py_compile OK, worker uses `build:` so rebuild is correctly required; scope clean (only the 3 intended files, no secrets); no regression (upsert fallback logic unchanged).
