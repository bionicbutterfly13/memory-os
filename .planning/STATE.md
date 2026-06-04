# State — memory-os-repair

**Branch:** `memory-os-repair` (off `main` @ 598eaf1)
**Current phase:** Resumed with user decisions (2026-06-04). Phase 4 DONE.
User decisions: (3) use OpenAI for extraction; (2) seed = TheComputationalUnconsciousPreprint.pdf; (3-doc) flip docs to OpenAI/3072; (#4) gitignore the installer (done).
Done: Phases 0-2; Archimedes; CE fixes; installer FASTEMBED; installer gitignored; **Phase 4 (semantic-layer) — 19 PDF chunks ingested, knowledge_base 9→28, hybrid retrieval verified**.
NEXT (decided, unblocked): **Phase 3** = adapt icarus hooks.py extraction to OpenAI (endpoint api.openai.com, model gpt-4o-mini default, OPENAI_API_KEY) + propagate OPENAI_API_KEY into gateway env (archimedes + default .env from ~/memory-os/.env) + sync plugin to profiles + restart (archimedes auto on next start; default needs restart w/ 0 sessions) + verify extraction. **Phase 6 docs** = reconcile architecture.md/install.md 4096→3072 + OpenRouter/qwen→OpenAI default. **Phase 6 also:** fix file_ingestion.py dedup 401 (add api-key header) — needs worker rebuild. Phase 5 cron now viable (wiki has content).
**Phase 3 DONE** (commit 5a4f7b5): icarus extraction provider-aware → OpenAI (gpt-4o-mini) verified live; OPENAI_API_KEY propagated to both profile .envs; plugin synced. Activates: archimedes on next start; default on next restart (manual process — deferred, optional).
NEXT: **Phase 6 docs** (reconcile install.md ~57/84/172 + architecture.md ~36/43/80: 4096→3072, OpenRouter/qwen→OpenAI default); **Phase 6 dedup** (add api-key header to file_ingestion.py upsert_with_dedup — needs worker rebuild, defer rebuild); **Phase 5** now viable (wiki has content) but cautious (decay needs backfill first). Optional: restart default gateway (0 sessions) to activate CE+extraction fixes there.
**Phase 6 (partial) DONE:** docs reconciled to OpenAI/3072 default (commit b3a2132); dedup api-key fix committed (b568259) — takes effect only after a worker rebuild (DEFERRED).
**ALL USER-DECIDED ITEMS COMPLETE:** OpenAI extraction ✅, PDF seed ✅, docs→OpenAI/3072 ✅, installer gitignored ✅.
Repair done: Phases 0,1,2,3,4 + Phase-6 (docs, CE fixes). REMAINING (consequential/optional — need user go-ahead, loop winding down):
- Phase 5 scheduling (cron for the 5 maintenance scripts; decay needs backfill --commit first; consequential — starts recurring jobs).
- Worker rebuild to activate the dedup fix (`docker compose build worker && up -d worker`).
- Default gateway restart to activate CE+OpenAI-extraction fixes on the default profile (manual process — finicky).
- Optional quality: qwen2.5:14b for reflection valid-JSON; hindsight cold-start timeout bump.
**Cadence:** core repair + all user decisions complete; loop stopping, remaining items surfaced for user.

## Phase status
- [x] 0 safety-net — commit d3d59c4 (5 files); Codex eval PASS
- [x] 1 hindsight (CRITICAL) — VERIFIED HEALTHY, no mutation; Codex eval PASS (live recall 200/94 results; "repoint" misdiagnosis rejected; cold-start hardening → Phase 6)
- [x] 2 reflection (CRITICAL) — FIXED: worker → local `llama3.2:latest`; job `8650570f` completed (no 403), reflection point `c6469332` created. Codex eval PASS. (Quality follow-up: qwen2.5:14b for valid JSON → Phase 6.)
- [ ] 3 capture-fidelity / 4 semantic-layer / 5 scheduling / 6 hardening — awaiting go-ahead.
- [ ] 3 capture-fidelity
- [ ] 4 semantic-layer
- [ ] 5 scheduling
- [ ] 6 hardening

## Resume hint
Interleaved work (driven by the user's Archimedes task, 2026-06-04): context-injection repaired out-of-order — fastembed wired via FASTEMBED_VENV→anaconda (commit), lineage table self-heals (commit), "exhausted" message calmed (commit). These were repair context-injection/Phase-6 items.

**Phase 3 (capture-fidelity) is BLOCKED:** there is NO OpenRouter key anywhere (`OPENROUTER_API_KEY` empty in ~/memory-os/.env, absent elsewhere). Only `OPENAI_API_KEY` exists. So "reuse the OpenRouter key" is impossible. icarus extraction (hooks.py) is OpenRouter-specific → needs a user decision: (a) provide an OpenRouter key, (b) adapt hooks.py extraction to use the existing OpenAI key (code change), or (c) accept legacy truncation. DEFER Phase 3 pending this.

Next repair step = **Phase 4 (semantic-layer)**: seed wiki + bulk ingest so Qdrant has real content (also makes the "no relevant context" message go away). Then 5 (scheduling), 6 (hardening: qwen2.5:14b reflection, hindsight cold-start, repo hygiene, FASTEMBED in installer + default lineage on restart). Each phase: implement → verify → Codex eval → commit.
