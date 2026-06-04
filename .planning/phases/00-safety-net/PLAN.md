# Phase 0 — Safety net

**Goal:** Make `HEAD == running system` before any repair, so every later change is diffable and revertable.

**Why:** The deployed Docker worker and live Icarus plugin already run the working-tree edits to 5 files, but they are uncommitted. A reset/rebuild from `HEAD` would silently regress the running system (conditional embedding auth, env-cascade, sys.path read-path fix). Committing them creates a clean rollback point.

## Requirements
- **R0.1** Work happens on a dedicated branch, not `main`.
- **R0.2** The 5 modified live files are committed verbatim (no content changes by us).
- **R0.3** After commit, `git status` shows none of the 5 as modified, and the deployed tree still equals `HEAD`.
- **R0.4** No runtime mutation, no restart, no secret printed.

## Tasks (single wave)
1. `git checkout -b memory-os-repair` (done).
2. `git add` the 5 files; commit with a message marking them as the safety baseline.
3. Verify R0.3 with `git status` + diff of deployed `~/memory-os/worker` vs repo `docker/worker` (already Codex-confirmed identical).

## Must-haves (verify gate)
- [ ] Branch is `memory-os-repair`.
- [ ] HEAD commit contains exactly the 5 files.
- [ ] `git status --short` no longer lists the 5 files as ` M`.
- [ ] Deployed worker == repo worker (no drift).

## Out of scope
Untracked `.serena/`, `docker/worker/tests/`, `scripts/install-memory-os-profile.sh` (→ Phase 6). The `learnship_commands` plugin (framework — never touched).
