# Phase 4 — Semantic layer (seed content) — EVAL

**User-chosen seed:** `/Volumes/Asylum/_Downloads/TheComputationalUnconsciousPreprint (1).pdf` (Deane et al., "The Computational Unconscious").

**Plan executed:** `pdftotext` → 19 word-boundary chunks (~6000 chars, under `MAX_TEXT_LEN`=8000) → `vault/wiki/raw/computational-unconscious-NN.md` with SCHEMA frontmatter → enqueued `process_wiki_file` per chunk (worker embeds OpenAI text-embedding-3-large @3072 dense + BM25 sparse → upsert `knowledge_base`).

**Verify gate — PASS (live):**
- [x] 19/19 chunks ingested (status `upserted`, dense+sparse); `knowledge_base` **9 → 28 points**.
- [x] Retrieval: query "narrative control / psychopathology / well-being" → **`hybrid`** level, 3 hits (paper parts 01/03/15, scores 0.67–0.75).
- [x] The "no relevant context found" message is **resolved** (real content now matches).

**Bug found (→ Phase 6):** `file_ingestion.py:upsert_with_dedup` pre-write search uses a raw `httpx` call with **no Qdrant api-key** → `401 Unauthorized` → dedup silently skipped (falls back to plain upsert). Harmless for unique chunks, but duplicates would accumulate. Fix = add api-key header; requires a **worker image rebuild** (worker code is baked, not mounted).

**Codex eval — effective PASS.** Checks 1-4 CONFIRMED (points_count=28; retrieval returns the chunks with high scores; chunks under MAX_TEXT_LEN; dedup-401 diagnosis correct & fallback-upsert safe). Check 5 "CONCERN" is a non-issue — Codex sought a Phase-4 commit boundary that correctly does not exist (Phase 4 is runtime-only seeding, no repo commit by design; Codex notes it is "not evidence of out-of-scope changes"). Real follow-up = the dedup-401 → Phase 6.
