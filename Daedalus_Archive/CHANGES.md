# CHANGES — Ad-hoc Change Log

Running log of changes made outside `PLAN.md` tasks (hotfixes, one-off experiments, dependency upgrades, config tweaks). Planned, phased work is tracked in `PLAN.md`, not here.

*Add an entry whenever an ad-hoc change is made, using the format below.*

<!--
## YYYY-MM-DD — Short title
**What changed:** ...
**Why:** ...
**Files affected:** ...
-->

## 2026-06-28 — Add DAEDALUS-Lite operating track (branch: daedalus-lite)
**What changed:** Added `MASTER_PLAN_LITE.md` — a manual, human-in-the-loop way to run the idea engine starting this week using only the tools the founders already have (Google Drive as the shared blackboard all three AIs read/write directly, Apps Script as the deterministic clerical engine, NotebookLM as institutional memory, Google Forms as the T4 preference UI). Added `lite/prompts/` (the versioned role-prompt library — the bounded-RSI surface) and `lite/APPS_SCRIPT_SPEC.md` (the build spec for Muji's clerical engine). Lite preserves all seven DAEDALUS mechanisms at reduced fidelity, runs per-founder without lockstep, and its Sheet schema mirrors `specs/schema.md` so collected data imports into the coded system later.
**Why:** The coded DAEDALUS (`MASTER_PLAN.md` + `specs/`) takes most of the six-week sprint to build; the founders need to start generating validated opportunities now. Lite is a **parallel operating track** and **data bootstrap** for the coded system — not a replacement for the phased `PLAN.md`. On its own branch pending team approval before the Drive scaffold + Apps Script are built.
**Files affected:** `MASTER_PLAN_LITE.md`, `lite/prompts/*` (new), `lite/APPS_SCRIPT_SPEC.md` (new), `CHANGES.md`. No application code in the coded repo; still Phase 0.

## 2026-06-28 — Deepen blueprint (spine + specs) and add human explainer
**What changed:** Rewrote `MASTER_PLAN.md` from a strategy doc into an architectural **spine** (added §0 document map, architecture diagram + component table, canonical entity table, **§6 interface seams**, glossary, per-phase spec links). Added `specs/` with deep internals — `schema.md`, `generators.md`, `evaluation.md`, `meta.md`, `runtime.md` (typed schemas, Elo/Brier/ECE/MAP-Elites math, per-tier contracts, async/config/prompt conventions). Created `MASTER_PLAN_EXPLAINED.html`, a self-contained visual companion for humans. Wired the structure in: `AGENTS.md` gained a "Document map & workflow" section + `specs/` in the read-order; `CLAUDE.md` points to it; `PLAN.md` phases each name their spec.
**Why:** The original MASTER_PLAN was strong on strategy but thin on build detail — agents would have re-derived schemas/algorithms/interfaces each session. Spine + per-phase specs keeps per-session context lean (load spine + 1 spec) while making detail deep, per the context-hygiene rule. The HTML lets non-technical founders understand and navigate the project.
**Files affected:** `MASTER_PLAN.md`, `specs/*.md` (new), `MASTER_PLAN_EXPLAINED.html` (new), `AGENTS.md`, `CLAUDE.md`, `PLAN.md`, `CHANGES.md`. No application code; still Phase 0.
