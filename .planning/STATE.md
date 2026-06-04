# State — memory-os-repair

**Branch:** `memory-os-repair` (off `main` @ 598eaf1)
**Current phase:** PAUSED after Phase 2 — awaiting user review/go-ahead for Phases 3–6.
**Cadence:** Phases 0→1→2 done → pause for review (HERE).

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
