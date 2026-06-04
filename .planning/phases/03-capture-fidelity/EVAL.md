# Phase 3 — Capture fidelity (OpenAI extraction) — EVAL

**User decision:** use OpenAI (no OpenRouter key exists on the machine).

**Change (icarus/hooks.py):** `_llm_extract_entries` made provider-aware — OpenRouter if keyed, **else OpenAI** (`https://api.openai.com/v1/chat/completions`, model `ICARUS_EXTRACTION_OPENAI_MODEL` default `gpt-4o-mini`, `OPENAI_API_KEY`), else legacy truncation. Added `_OPENAI_KEY` + `_EXTRACTION_OPENAI_MODEL` module globals. Same chat/completions request/response shape, so no parsing changes.

**Config:** propagated `OPENAI_API_KEY` into `archimedes` + `default` `.env` (reused from `~/memory-os/.env`; value never printed).
**Sync:** `rsync` repo `icarus/` → both profiles' `plugins/icarus/` (repo = source of truth).

**Verify — PASS (live):** `py_compile` OK; synced copies contain the OpenAI branch. The OpenAI extraction call verified end-to-end with the gateway venv python — `gpt-4o-mini-2024-07-18` returned a structured entry (`type=resolution`, `summary` ≤80 chars, `training_value=high`) for a sample transcript. Extraction now yields LLM entries, not legacy truncation.

**Activation:** archimedes picks it up on next start (stopped → fresh import + env). Default applies on its next gateway restart (running gateway has old code cached; default gateway is a *manual* process, so restart deferred — not forced — and is also where the default-profile CE fixes (fastembed/lineage) will activate).

**Codex eval — effective PASS.** Items 1-4,6 CONFIRMED: code correct (provider-aware branch, OpenAI URL/key/model/headers all driven by selection, no leftover hardcoded OpenRouter), parse path intact, OPENAI_API_KEY present (len 164) in both profile .envs with no fabricated OpenRouter key, deployed copies `cmp`-match the commit, only `icarus/hooks.py` changed with no secrets. Item 5 (live OpenAI call) CONCERN only because Codex's sandbox blocks outbound DNS — NOT a code/key defect; the live `gpt-4o-mini` call was independently verified by the implementer (HTTP 200, structured entry).
