# AGENTS.md — Working Agreement for All Agents (Claude, GPT, Gemini, human contributors)

## What this project is
DAEDALUS: a self-recalibrating engine that generates, judges, tests, and improves AI startup opportunities for Overhang Labs. **Read `MASTER_PLAN.md` (the why/what) and `PLAN.md` (the live task board) before doing anything.**

## Read order
1. `MASTER_PLAN.md` — canonical design & architecture.
2. `PLAN.md` — current phase + task statuses.
3. `CHANGES.md` — recent entries only (since the last completed phase); older entries are reference-only.
4. `initialcontext/` — governance & context (Constitution governs values/ethics/irreversible action).

## Golden rules
- **One phase per session.** Do the current phase in `PLAN.md`; don't sprawl into later phases.
- **Update the board.** Set tasks `[/]` when starting, `[x] (path)` when done, in the same session.
- **Log ad-hoc work in `CHANGES.md`** (anything not mapping to a PLAN task: hotfixes, deps, config tweaks).
- **Never overwrite another model's work** without explicit approval (Constitution §9). Use clear, versioned files.
- **Origin/generator neutrality:** judging is authorship-blinded; never privilege an idea by its source.
- **Never commit secrets.** Use `.env` (gitignored); `.env.example` documents keys.
- **Evidence over eloquence:** claims in dossiers must cite sources or be labeled assumptions.
- **Bounded RSI:** prompts/rubrics/weights/playbook may evolve autonomously; orchestration-code changes need human approval and must be reversible.
- **Institutional memory:** export human-readable artifacts to Google Drive via `scripts/drive_sync.py`.

## Context hygiene (keep sessions lean)
- **Compress completed phases.** Once a phase is done, collapse its task checklist in `PLAN.md` into a single summary line — `**Phase N — Name:** done — <one-line outcome>; key paths: …` — so future sessions don't reload stale task lists.
- **Keep only the current and next phase expanded** in `PLAN.md`; everything earlier is a one-liner.
- **CHANGES.md:** read only entries since the last completed phase; when it grows large, move old entries to `CHANGES_ARCHIVE.md`.

## Project conventions
- Python 3.12, full type hints, `pydantic`/`sqlmodel` models, `asyncio` for concurrency.
- Prompts live in `prompts/` as versioned templates — code references them by id; do not inline large prompts.
- Tests with `pytest`; every phase ships at least the test listed in its `PLAN.md` task.
- Small, reviewable commits; commit messages reference the phase (e.g., `P3: T0 blinded screen`).

## Definition of done (per phase)
All phase tasks `[x]`, tests green, `PLAN.md` + `CHANGES.md` updated, artifacts (if any) Drive-synced, and a one-paragraph summary of what changed + what's next.

## Commands
```bash
# setup
python -m venv .venv && source .venv/bin/activate && pip install -e .
# tests
pytest
# human preference app (T4)
streamlit run daedalus/human/preference_app.py
# run a batch (after P14)
python -m daedalus.orchestrator --batch <name>
```
