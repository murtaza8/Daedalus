# CHANGES — Ad-hoc Change Log

Running log of changes made outside `PLAN.md` tasks (hotfixes, one-off experiments, dependency upgrades, config tweaks). Planned, phased work is tracked in `PLAN.md`, not here.

*Add an entry whenever an ad-hoc change is made, using the format below.*

<!--
## YYYY-MM-DD — Short title
**What changed:** ...
**Why:** ...
**Files affected:** ...
-->

## 2026-06-28 — Deepen blueprint (spine + specs) and add human explainer
**What changed:** Rewrote `MASTER_PLAN.md` from a strategy doc into an architectural **spine** (added §0 document map, architecture diagram + component table, canonical entity table, **§6 interface seams**, glossary, per-phase spec links). Added `specs/` with deep internals — `schema.md`, `generators.md`, `evaluation.md`, `meta.md`, `runtime.md` (typed schemas, Elo/Brier/ECE/MAP-Elites math, per-tier contracts, async/config/prompt conventions). Created `MASTER_PLAN_EXPLAINED.html`, a self-contained visual companion for humans. Wired the structure in: `AGENTS.md` gained a "Document map & workflow" section + `specs/` in the read-order; `CLAUDE.md` points to it; `PLAN.md` phases each name their spec.
**Why:** The original MASTER_PLAN was strong on strategy but thin on build detail — agents would have re-derived schemas/algorithms/interfaces each session. Spine + per-phase specs keeps per-session context lean (load spine + 1 spec) while making detail deep, per the context-hygiene rule. The HTML lets non-technical founders understand and navigate the project.
**Files affected:** `MASTER_PLAN.md`, `specs/*.md` (new), `MASTER_PLAN_EXPLAINED.html` (new), `AGENTS.md`, `CLAUDE.md`, `PLAN.md`, `CHANGES.md`. No application code; still Phase 0.
