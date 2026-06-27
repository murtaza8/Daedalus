# DAEDALUS — Master Plan (Canonical Source of Truth)

*A self-recalibrating innovation engine for Overhang Labs. v0.2 — 28 June 2026.*
*This is the canonical engineering reference. It supersedes the `initialcontext/` files for HOW we build. The Constitution still governs values, ethics, spending, and irreversible/public action.*

## Purpose

Generate, judge, test, and improve startup/business opportunities built **on or for** frontier AI — and improve the system's own taste and calibration as real feedback arrives. Output conforms to the Constitution's required 12-field opportunity format.

## The core problem (why this design exists)

Every strong self-improving system in the literature — AlphaEvolve, FunSearch, the Darwin Gödel Machine, AI Scientist-v2, Karpathy's AutoResearch — works because it has a *cheap, automatic, objective* fitness function (tests pass / loss drops / theorem proves). **Startup-idea quality has no such oracle.** The "Ideation–Execution Gap" study (Jun 2025) showed LLM ideas judged more novel than experts' lost that edge entirely once executed. So a naive "evolution + LLM-judge-as-fitness" loop Goodharts into generic-AI-wrapper slop.

**The hard problem is the fitness signal, not the loop:** make it (a) cheap to run thousands of times, (b) grounded so optimizing it does not produce slop, (c) self-improving as real outcomes arrive. Everything below serves that.

## Three nested loops

- **Loop 0 (Object, fast):** ideas compete and evolve — propose / mutate / crossover, drawn from a quality-diversity archive.
- **Loop 1 (Evaluator, per-batch):** the evaluation cascade — a fitness signal that escalates in cost/fidelity and is audited against ground truth.
- **Loop 2 (Strategy, slow):** the meta-learner — improves generators, rubric, taste model, proxy weights, and the structured playbook, grounded by Loop 1's audit.

RSI scope (founder decision): **evolve prompts, rubrics, taste, and weights — never silently self-rewrite orchestration code.** Code changes are human-approved, versioned, reversible (the Icarus rule).

## Loop 0 — Propose

- **Multi-family ensemble** (origin/generator-neutral): breadth tier (fast models) for divergent volume; depth tier (frontier models) to refine. Provenance recorded, **blinded during judging**.
- **Variation operators:** mutation (vary one niche dimension), crossover (combine complementary archived ideas), abstraction jump, and **problem-first seeding** (start from painful/expensive/expertise-dependent workflows, derive solutions).
- **Quality-Diversity archive (MAP-Elites + islands):** keep the best idea *per behavioral niche*, not the global top-k. Niches = `{geography PK/intl, output form, buyer type, AI-capability horizon now/3mo/6mo, industry, capital tier}`. Islands evolve semi-independently and exchange migrants. This is the structural anti-collapse / anti-slop mechanism, and it is the technical embodiment of the North Star: the niche map = the "polychromatic range," the learned cross-niche heuristics = the "common threads."

## Loop 1 — Evaluation cascade

Six tiers, escalating cost/fidelity, kill cheaply. Synthetic panel removed (correlated-bias trap); red-team runs *after* evidence grounding.

| Tier | What it does | Clock it feeds |
|---|---|---|
| **T0 — Multi-model blinded screen** | Pairwise Elo on Constitution criteria; bias controls (position-swap, cross-family panel, identity-blinded, rubric-anchored); **ethics hard-filter + obvious-fatal-flaw reflex** (illegal / pure platform-substitution / no buyer budget). Kills ~90%. | — |
| **T1 — Evidence grounding** | Real web research → evidence dossier with sources + confidence; **resolves verifiable sub-claims now** (competitor exists? already a platform feature? price points? real workarounds?). | Instant |
| **T2 — Evidence-grounded red-team** | "Killer" agent builds the strongest case *against the dossier*; idea must rebut. Grounded, not generic debate. | — |
| **T3 — Calibrated forecasting** | Short-horizon resolvable forecasts + decomposed verifiable sub-claims; long-horizon outcome forecasts logged separately for the long game. | Instant + Weeks+ |
| **T4 — Human preference gate** | Founders see top diverse survivors; capture **pairwise A/B + structured notes**. The fast, irreplaceable taste signal. | Hours–days |
| **T5 — Real-world micro-test** | Smallest test resolving the biggest uncertainty in days: landing-page CTR / cold-outreach reply rate / pre-sale / LOI. Resolves T3 forecasts. | Hours–days + Weeks+ |

Multiple *independent* reward channels mean no single proxy to hack, and **channel divergence is itself an anomaly flag** (high T0 + thin T1 dossier = probable slop).

*Optional (non-scoring): synthetic persona agents may help draft interview questions and surface likely objections to test with real humans — they never produce a score and never touch the ledger.*

## The three feedback clocks (fixes the six-week bottleneck)

- **Instant** — retrodiction backtest against historical startup outcomes (cold-start training on day one) + verifiable sub-claims resolved during T1/T3. Gives the meta-learner data immediately.
- **Hours–days** — founder pairwise preferences (T4) + fast market micro-tests (T5: CTR, reply rate). The primary in-sprint compounding signal.
- **Weeks+** — full outcome forecasts (pilots, revenue). Resolve after the sprint; feed the long game and the next phase.

## Loop 2 — Meta-learner

1. **Calibration ledger** — every T0–T3 score/forecast stored with idea ID; scored against T4/T5 ground truth (Brier / rank correlation) per feedback clock.
2. **Retrodiction backtest harness** — labeled historical outcomes (e.g., past YC cohorts, ideas with known fates) calibrate the evaluator *before* it is trusted, and seed the meta-learner cold.
3. **Proxy reweighting** — down-weight tiers/judges/model-families that don't predict reality; up-weight those that do. The aggregate fitness is *learned and audited*, not hand-guessed.
4. **Structured playbook (machine-readable)** — typed records: `pattern_id, type (win/death/failure-mode/channel-result), trigger_conditions (machine-matchable on niche + idea features), action (boost/penalize/require-check/reject), evidence_refs, confidence, status, timestamps`. Retrieved into the cascade by matching triggers to a candidate's features; a human-readable Markdown view is *rendered from* the store (institutional memory). This is the externalized techne.
5. **Taste model** — accumulated T4 pairwise preferences as a lightweight ranker; implemented first as retrieved-rubric + few-shot exemplars of past founder choices (no fine-tuning). Pre-ranks shortlists so each week's is better.
6. **Bounded generator-strategy evolution (ADAS-lite)** — a meta-agent proposes improved generator prompts based on what survived deepest; adopted only if it beats a held-out objective, else rolled back (Karpathy commit-or-rollback). Prompt/rubric/weight changes autonomous; orchestration-code changes human-approved.

## Anti-Goodhart, safety & alignment

QD diversity resists collapse; multiple independent reward channels (no single gameable target; divergence flagged); ground-truth anchoring with drift-triggered reweighting; generator/judge neutrality (cross-family judging, authorship blinding, self-preference monitoring); ethics screen auto-flags Constitution-sensitive categories for mandatory human review (hard-excludes gambling/betting; never auto-pursues/auto-kills flagged items); bounded self-modification; full audit trail mirrored to Google Drive as Markdown.

## Human governance (Constitution mapping)

Reverse delegation: AI runs T0–T3 autonomously at scale; humans spend scarce 18–30 hrs/wk at T4 (preference) and T5 (real-world contact + ethics) — the irreplaceable parts. Unanimity/veto respected at T4/T5. Origin neutrality enforced (blinded judging). Repo discipline: GitHub = code; Drive = canonical human-readable artifacts; no silent overwrites of another model's work.

## Data model

`IdeaCard` (Constitution 12-field + provenance + niche descriptors); `Judgment` (tier, scores, confidence, judge model+family, blinded flag); `Forecast` (claim, probability, resolution criteria/date, outcome, Brier); `ArchiveEntry` (idea, niche cell, island, lineage, fitness); `PreferencePair` (founder A/B + notes); `PlaybookEntry` (typed structured heuristic, above).

## Tech stack

Python (Muji's stack; matches every OSS reference). Lean `asyncio` orchestrator; optional LangGraph for agentic sub-workflows. Multi-family model access (Anthropic / OpenAI / Google) with breadth/depth tiers — verify current model IDs at build time (Claude examples: depth `claude-opus-4-8`, mid `claude-sonnet-4-6`, breadth `claude-haiku-4-5-20251001`; use the `claude-api` skill for API specifics). SQLite → Postgres for archive + ledger. Web search/fetch for T1. Streamlit pairwise-preference app for T4 (Google Sheet fallback). Artifacts auto-export to Markdown → Google Drive.

## Module layout

```
daedalus/orchestrator.py        # main propose-test-evaluate loop
daedalus/schema.py              # IdeaCard, Judgment, Forecast, ArchiveEntry, PreferencePair, PlaybookEntry
daedalus/clients/               # multi-family model clients, breadth/depth tiers
daedalus/storage/               # sqlite/SQLModel, migrations, audit log, calibration ledger
daedalus/generators/            # ideation (problem-first), mutation, crossover, abstraction-jump
daedalus/archive/               # MAP-Elites + island model
daedalus/evaluation/            # tier0_screen, tier1_evidence, tier2_redteam, tier3_forecast
daedalus/meta/                  # calibration_ledger, backtest, proxy_weights, playbook, taste, strategy_evolver
daedalus/governance/            # ethics_screen, origin_neutrality, audit
daedalus/human/                 # streamlit preference app, T4/T5 gating
daedalus/realworld/             # T5 micro-test harness (landing page, outreach tracking)
prompts/                        # VERSIONED prompt templates (what Loop 2 evolves)
data/                           # sqlite db, archive snapshots, backtest datasets
scripts/drive_sync.py           # Markdown mirror → Google Drive
```

## Phased build (each phase ≈ one comfortable coding session)

Authoritative task status lives in `PLAN.md`. Summary:

- **P0** Scaffolding, config, `pyproject.toml`.
- **P0.5** Multi-family model client (breadth/depth tiers, retries; cost logging in-memory until P1).
- **P1** Schema + storage + audit/ledger primitives (incl. wiring client cost logging into the DB).
- **P2** Generators (problem-first ideation → IdeaCard, ensemble).
- **P3** T0 blinded screen (Elo, bias controls, ethics + obvious-kill reflex, neutrality).
- **P4** T4 human gate + Streamlit preference app + Drive/Markdown export → **WALKING SKELETON COMPLETE**.
- **P5** QD archive + islands + variation operators (mutation/crossover/abstraction).
- **P6** T1 evidence grounding + verifiable sub-claim resolution.
- **P7** T2 evidence-grounded red-team.
- **P8** T3 forecasting (fast-resolving + decomposed) + Brier infra.
- **P9** Meta: retrodiction backtest harness (cold-start) + proxy reweighting.
- **P10** Meta: structured playbook store + retrieval into cascade + Markdown render.
- **P11** Meta: taste model + pre-ranking.
- **P12** T5 real-world micro-test harness + forecast-resolution feedback.
- **P13** Bounded generator-strategy evolution (ADAS-lite, commit-or-rollback).
- **P14** Full orchestrator, scheduling, budget caps, governance/ethics integration, end-to-end hardening.

## Six-week calendar (to 6 Aug 2026)

- Wk1: P0, P0.5, P1–P4 (walking skeleton; first founder shortlist).
- Wk2: P5–P7 (grounded, diverse, red-teamed shortlists).
- Wk3: P8–P9 + first T5 real-world micro-test (fast signal starts flowing).
- Wk4: P10–P11 (meta-loop closes; fitness becomes learned; taste pre-ranking live).
- Wk5: P12–P13 (real-world feedback wired; bounded strategy evolution on).
- Wk6: P14 + harvest — drive 2–3 opportunities to decisive tests; produce continue/combine/revise/pause/kill recommendations + retro + Constitution amendment proposals.

## Verification

1. **Retrodiction first** — evaluator must correlate with known historical outcomes (Brier/AUC) before it is trusted as authority.
2. **Anti-slop/diversity** — measure QD coverage; founder spot-check "is this a generic wrapper?".
3. **Calibration-over-time (key meta-metric)** — proxy-vs-ground-truth correlation must *improve* across iterations on the fast clocks. This is the evidence Loops 1–2 self-improve.
4. **End-to-end smoke** — one full cycle: generate → cascade → diverse formatted shortlist (dossiers, forecasts, kill conditions) → founder preferences → one micro-test → resolution → observe weights/playbook update.
5. **Ultimate success metric** — not elegance, but (a) ≥1 opportunity reaching a real-world decisive test with a clear continue/kill by 6 Aug, and (b) measurable improvement in founder-rated shortlist quality and forecast calibration across the run.

## Open founder decisions

Real-world test budget/identity (who fronts landing pages/outreach, under whose name); autonomous-run API spend cap; taste ownership when founders disagree (unanimity vs. per-founder taste vectors reconciled at decision time).
