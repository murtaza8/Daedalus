# DAEDALUS — Master Plan (Canonical Source of Truth)

*A self-recalibrating innovation engine for Overhang Labs. v0.3 — 28 June 2026.*
*This is the canonical engineering **spine**. It supersedes the `initialcontext/` files for HOW we build. The Constitution still governs values, ethics, spending, and irreversible/public action. Deep per-area detail lives in `specs/`; this file is the map and the contracts.*

---

## 0. How to use the execution docs (document map)

Read this orientation first. The docs form a layered system — load the spine every session, load only the spec your current phase names.

```
            ┌─────────────────────────── values / ethics / spending (SUPREME) ──┐
            │  initialcontext/  →  Constitution, Context Pack, Standing Instr.   │
            └──────────────────────────────────────────────────────────────────┘
                                         ▲ governs
   ┌──────────────────┐   how-to-build   ┌──────────────────┐   deep detail   ┌──────────────┐
   │  MASTER_PLAN.md  │ ───────────────▶ │     PLAN.md      │ ──────────────▶ │   specs/*.md │
   │  (this spine)    │                  │  (live board)    │  phase → spec   │  (internals) │
   │ why · arch · data│ ◀─────────────── │ current phase +  │ ◀────────────── │ schema/gen/  │
   │ seams · phases   │   act on this    │ task checkboxes  │                 │ eval/meta/run│
   └──────────────────┘                  └──────────────────┘                 └──────────────┘
        rules of the road: AGENTS.md (all agents) · CLAUDE.md (Claude)   diary: CHANGES.md
```

| Doc | What it is | When you read it |
|---|---|---|
| **`MASTER_PLAN.md`** (this) | The spine: why, architecture, data model, **interface seams**, phase plan, glossary. | In full, every session. |
| **`specs/<area>.md`** | Deep internals (schemas, math, pseudocode, per-tier contracts). | **Only the spec(s) your current phase names** — not all of them (context hygiene). |
| **`PLAN.md`** | Live task board: current phase, task checkboxes, spec link per phase. | Every session; it's what you act on. |
| **`CHANGES.md`** | Ad-hoc change log (deviations, hotfixes). | Recent entries only. |
| **`AGENTS.md` / `CLAUDE.md`** | Working rules: one phase/session, the seams, neutrality, no secrets, bounded RSI. | Once per session. |
| **`initialcontext/`** | Governance. **Constitution is supreme** on values/ethics/spending/irreversible action. | When a values/ethics/scope question arises. |

**Precedence:** Constitution > MASTER_PLAN (incl. specs) for *how we build* > everything else.
**The per-phase loop:** *read spine → open current phase in PLAN.md → read that phase's spec → build to the interface seams (§6) → run the phase test → update PLAN.md (compress finished phase) + CHANGES.md (only if you deviated).*

---

## 1. Purpose & North Star

Generate, judge, test, and improve startup/business opportunities built **on or for** frontier AI — and improve the system's own taste and calibration as real feedback arrives. Output conforms to the Constitution's required **12-field opportunity format** (mapped field-by-field to `IdeaCard` in `specs/schema.md`).

**North Star.** The long arc is an engine that recognizes both the *polychromatic range of human affairs* and the *common threads* binding people. That is not decoration — it is the architecture: the **QD niche map** (§Loop 0) is the polychromatic range made countable; the **cross-niche heuristics** the meta-learner discovers are the common threads made machine-usable. For now this serves one concrete goal — find one profitable AI opportunity by 6 Aug 2026.

## 2. The core problem (why this design exists)

Every strong self-improving system in the literature — AlphaEvolve, FunSearch, the Darwin Gödel Machine, AI Scientist-v2, Karpathy's AutoResearch — works because it has a *cheap, automatic, objective* fitness function (tests pass / loss drops / theorem proves). **Startup-idea quality has no such oracle.** The "Ideation–Execution Gap" study (Jun 2025) showed LLM ideas judged more novel than experts' lost that edge entirely once executed. So a naive "evolution + LLM-judge-as-fitness" loop Goodharts into generic-AI-wrapper slop.

**The hard problem is the fitness signal, not the loop:** make it (a) cheap to run thousands of times, (b) grounded so optimizing it does not produce slop, (c) self-improving as real outcomes arrive. Everything below serves that.

## 3. Architecture at a glance

```
                        ┌──────────── Loop 2: META-LEARNER (slow) ────────────┐
                        │ calibration ledger · retrodiction backtest ·        │
                        │ proxy reweighting · playbook · taste · ADAS-lite    │
                        └───▲───────────────▲───────────────▲───────────▲─────┘
        learns from        │ weights        │ playbook hits │ taste     │ prompts (bounded)
        ground truth       │                │               │           │
   ┌────────────┐   ┌──────┴──────┐   ┌─────┴───────────────┴───────────┴─────┐
   │ GENERATORS │──▶│  QD ARCHIVE │──▶│   EVALUATION CASCADE (Loop 1)         │
   │ (Loop 0)   │   │ MAP-Elites  │   │  T0 screen → T1 evidence → T2 redteam │
   │ seed/mut/  │◀──│ + islands   │◀──│  → T3 forecast → T4 human → T5 market │
   │ cross/abst │   └─────────────┘   └───────┬───────────────────────────────┘
   └────────────┘     diverse elites          │ every score/forecast
        ▲   variation operators sample        ▼
        │   the archive                  CALIBRATION LEDGER  ──▶ ground truth (T4/T5, sub-claims)
        └──────────────── better prompts / weights / taste ◀──────────────────┘
```

**Component responsibilities:**

| Component (module) | Owns | Reads | Writes |
|---|---|---|---|
| Generators (`generators/`) | proposing ideas | archive, playbook, prompts | `IdeaCard` |
| QD archive (`archive/`) | diversity, elites, lineage | `IdeaCard`, fitness | `ArchiveEntry` |
| Cascade T0–T5 (`evaluation/`, `human/`, `realworld/`) | the fitness signal | `IdeaCard`, weights, playbook | `Judgment`, `Forecast`, `PreferencePair`, `MicroTest` |
| Governance (`governance/`) | ethics, neutrality, audit | `IdeaCard`, all events | `sensitive_flags`, `AuditEvent` |
| Meta-learner (`meta/`) | recalibration | ledger (all of the above) | `Weights`, `PlaybookEntry`, taste, new prompt versions |
| Orchestrator (`orchestrator.py`) | the loop, scheduling, budgets | config, all | `Batch`, drives everything |
| Storage (`storage/`) | persistence, audit chain, cost ledger | — | tables, `CostLedgerEntry` |

## 4. Three nested loops

- **Loop 0 (Object, fast — per generation):** ideas compete and evolve — propose / mutate / crossover / abstraction-jump, drawn from a quality-diversity archive. → `specs/generators.md`.
- **Loop 1 (Evaluator, per-batch):** the six-tier cascade — a fitness signal escalating in cost/fidelity, audited against ground truth. → `specs/evaluation.md`.
- **Loop 2 (Strategy, slow — on resolution):** the meta-learner — improves generators, rubric, taste, proxy weights, and the structured playbook, grounded by Loop 1's audit. → `specs/meta.md`.

**RSI scope (founder decision):** **evolve prompts, rubrics, taste, and weights — never silently self-rewrite orchestration code.** Code changes are human-approved, versioned, reversible (the **Icarus rule**, §8).

## 5. Data model (canonical entity list)

Full typed definitions, enums, and the 12-field → `IdeaCard` mapping in **`specs/schema.md`**. Spine summary:

| Entity | Purpose | Created in |
|---|---|---|
| `IdeaCard` | the opportunity (12 fields + provenance + niche) | P2 |
| `Judgment` | one tier's verdict on an idea (append-only) | P3+ |
| `Dossier`/`EvidenceItem`/`SubClaim` | T1 evidence + fast-resolving claims | P6 |
| `Forecast` | resolvable probabilistic claim + Brier | P8 |
| `ArchiveEntry` | elite occupying a (cell, island) | P5 |
| `NicheDescriptor` | the six QD coordinates (embedded on IdeaCard) | P2 |
| `PreferencePair` | founder A/B + structured note (ground truth) | P4 |
| `MicroTest` | real-world test + result (ground truth) | P12 |
| `PlaybookEntry` | typed, machine-matchable heuristic | P10 |
| `Weights` | learned tier/family/channel multipliers (append-only) | P9 |
| `CostLedgerEntry` | per-call spend (append-only) | P1 (logged in-mem P0.5) |
| `AuditEvent` | tamper-evident institutional memory (append-only) | P1 |
| `Batch` | one propose→evaluate cycle | P14 (primitive P1) |

## 6. Interface seams (cross-module contracts)

These signatures are the **integration contract**. Phases are built in separate sessions; they connect *only* because they honor these. Don't change a seam without updating every implementer and this table. Full semantics in the per-area specs.

```python
# Loop 0  (specs/generators.md)
Generator.propose(ctx: GenContext) -> list[IdeaCard]      # all returned cards schema-valid
Archive.add(idea: IdeaCard, fitness: float, island: int, generation: int) -> bool
Archive.sample(strategy: str, k: int, island: int | None) -> list[IdeaCard]   # "curiosity"|"elite"|"uniform"
niche.tag(idea: IdeaCard) -> NicheDescriptor

# Loop 1  (specs/evaluation.md)
Tier.evaluate(idea: IdeaCard, ctx: EvalContext) -> Judgment   # each tier; may PASS or KILL
aggregate_fitness(idea, judgments, weights) -> float          # the scalar the archive uses
ethics_screen.check(idea: IdeaCard) -> list[SensitiveCategory] # [] = clear; non-empty ⇒ human review

# Storage / governance  (specs/schema.md, specs/runtime.md)
Ledger.log(record) -> None                                   # append-only
audit.emit(actor, action, entity, detail) -> AuditEvent      # hash-chained

# Loop 2  (specs/meta.md)
MetaLearner.reweight(current, ledger, val) -> Weights        # bounded step + rollback guard
Playbook.match(idea: IdeaCard) -> list[PlaybookEntry]        # triggers AND-matched
Taste.rank(ideas: list[IdeaCard]) -> list[IdeaCard]          # pre-ranks before T4

# Clients  (specs/runtime.md)
Router.chat(req: ChatRequest) -> ChatResult                  # (family,tier)→model_id, retries, cost
```

**Aggregate fitness & channel divergence** (the anti-single-proxy mechanism) are defined in `specs/evaluation.md`: independent channels combine via learned `Weights`; `divergence = max_channel − min_channel` flags probable slop (e.g. high T0 + thin T1) instead of averaging it away.

## 7. The three feedback clocks (fixes the six-week bottleneck)

A six-week sprint can't wait for slow outcomes before learning, so signals are sorted by resolution speed:

- **Instant** — retrodiction backtest against historical outcomes (cold-start on day one) + verifiable sub-claims resolved in T1/T3. Gives the meta-learner data immediately.
- **Hours–days** — founder pairwise preferences (T4) + fast market micro-tests (T5: CTR, reply rate). The primary **in-sprint** compounding signal.
- **Weeks+** — full outcome forecasts (pilots, revenue). Resolve after the sprint; feed the long game.

→ How Loop 2 compounds on each clock: `specs/meta.md` §8.

## 8. Anti-Goodhart, safety & bounded RSI

- **Diversity resists collapse:** the QD archive keeps the best idea *per niche*, so optimization can't converge to one slop attractor.
- **Multiple independent reward channels:** no single proxy to hack; **channel divergence is an alarm**, surfaced not smoothed.
- **Ground-truth anchoring:** proxies are *audited* against T4/T5 reality and reweighted; drift triggers correction.
- **Neutrality:** authorship-blinded judging, cross-family panels, self-preference monitoring (Constitution §6.5 origin neutrality).
- **Ethics:** deterministic hard-exclude (gambling/betting, illegal/deceptive/harmful); sensitive categories **auto-flagged for mandatory human review, never auto-pursued or auto-killed**.
- **Bounded RSI — the Icarus rule:** the system may autonomously evolve **prompts, rubrics, weights, taste, playbook**. It may **not** modify orchestration code, schemas, or cascade logic without human approval. Enforced by the **agent-writable boundary**: *writable autonomously →* `prompts/`, `PlaybookEntry`/`Weights` rows, taste store; *human-approved + versioned →* everything in `daedalus/*.py`, `specs/`, `schema.py`. The strategy evolver (P13) writes only new `prompts/` versions and rolls back on a failed held-out gate.
- **Audit:** every consequential action is hash-chained in `AuditEvent` and mirrored to Drive as Markdown.

## 9. Human governance (Constitution mapping)

**Reverse delegation:** AI runs T0–T3 autonomously at scale; humans spend their scarce 18–30 hrs/wk at **T4** (preference) and **T5** (real-world contact + ethics) — the irreplaceable parts. **Unanimity/veto** respected at T4/T5 (Constitution §4). **Origin neutrality** enforced by blinding. **Evidence over eloquence:** dossier claims cite sources or are labeled assumptions. **Repo discipline:** GitHub = code; Drive = canonical human-readable artifacts; no silent overwrites of another model's work (§9). The 12-field opportunity format is the `IdeaCard` contract.

## 10. Module layout

```
daedalus/orchestrator.py     # main propose-test-evaluate loop, scheduling, budgets   → specs/runtime.md
daedalus/schema.py           # all entities + enums                                    → specs/schema.md
daedalus/config.py           # typed settings, model-ID map, thresholds, flags         → specs/runtime.md
daedalus/prompts.py          # versioned-template loader (get by id+version)           → specs/runtime.md
daedalus/clients/            # Router + per-family ModelClient, breadth/depth tiers     → specs/runtime.md
daedalus/storage/            # SQLModel db, repos, migrations, audit chain, cost ledger → specs/schema.md + runtime.md
daedalus/generators/         # seed (problem-first), mutation, crossover, abstraction, niche tagger → specs/generators.md
daedalus/archive/            # MAP-Elites + island model (add/sample/migrate/coverage) → specs/generators.md
daedalus/evaluation/         # tier0_screen, tier1_evidence, tier2_redteam, tier3_forecast, aggregate → specs/evaluation.md
daedalus/meta/               # metrics, backtest, proxy_weights, playbook, taste, strategy_evolver → specs/meta.md
daedalus/governance/         # ethics_screen, origin_neutrality, audit                 → specs/evaluation.md + schema.md
daedalus/human/              # streamlit preference_app, T4/T5 gating                   → specs/evaluation.md
daedalus/realworld/          # T5 micro-test harness (landing page, outreach tracking)  → specs/evaluation.md
prompts/                     # VERSIONED prompt templates (what Loop 2 evolves)         → specs/runtime.md §7
data/                        # sqlite db, archive snapshots, backtest datasets
scripts/drive_sync.py        # Markdown mirror → Google Drive                           → specs/runtime.md §8
```

## 11. Phased build

Each phase ≈ one comfortable coding session. Authoritative task status + the spec link per phase live in **`PLAN.md`**. Every phase: *build to the §6 seams, ship its test, then update the board.* Spec to read shown in brackets.

- **P0** Scaffolding, config, `pyproject.toml`, empty module tree. `[runtime]`
- **P0.5** Multi-family model client, breadth/depth tiers, retries; cost in-memory only. `[runtime §1]`
- **P1** Schema + storage + audit/ledger; wire P0.5 cost logging into `CostLedgerEntry`. `[schema, runtime §6]`
- **P2** Generators (problem-first ideation → `IdeaCard`, ensemble, niche tagger). `[generators §1–5]`
- **P3** T0 blinded screen (Elo, four bias controls, ethics + obvious-kill). `[evaluation T0]`
- **P4** T4 human gate + Streamlit app + Drive/Markdown export → **WALKING SKELETON COMPLETE**. `[evaluation T4, runtime §8]`
- **P5** QD archive + islands + variation operators. `[generators §3–7]`
- **P6** T1 evidence grounding + verifiable sub-claim resolution. `[evaluation T1]`
- **P7** T2 evidence-grounded red-team + channel-divergence flag. `[evaluation T2]`
- **P8** T3 forecasting (short + long horizon) + Brier infra. `[evaluation T3, meta §2]`
- **P9** Meta: retrodiction backtest (cold-start) + proxy reweighting. `[meta §1–4]`
- **P10** Meta: structured playbook store + retrieval into cascade + Markdown render. `[meta §5]`
- **P11** Meta: taste model + pre-ranking. `[meta §6]`
- **P12** T5 real-world micro-test harness + forecast resolution. `[evaluation T5, meta §1]`
- **P13** Bounded generator-strategy evolution (ADAS-lite, commit-or-rollback). `[meta §7]`
- **P14** Full orchestrator, scheduling, budget caps, governance/ethics integration, end-to-end hardening. `[runtime §2–4]`

## 12. Six-week calendar (to 6 Aug 2026)

- **Wk1:** P0, P0.5, P1–P4 (walking skeleton; first founder shortlist).
- **Wk2:** P5–P7 (grounded, diverse, red-teamed shortlists).
- **Wk3:** P8–P9 + first T5 micro-test (fast signal starts flowing).
- **Wk4:** P10–P11 (meta-loop closes; fitness becomes learned; taste pre-ranking live).
- **Wk5:** P12–P13 (real-world feedback wired; bounded strategy evolution on).
- **Wk6:** P14 + harvest — drive 2–3 opportunities to decisive tests; produce continue/combine/revise/pause/kill recommendations + retro + Constitution amendment proposals.

## 13. Verification

1. **Retrodiction first** — the evaluator must correlate with known historical outcomes (Brier/AUC/Spearman ρ) before its scores are trusted as authority. `[meta §3]`
2. **Anti-slop/diversity** — track QD **coverage** (occupied/reachable cells); founder spot-check "is this a generic wrapper?".
3. **Calibration-over-time (key meta-metric)** — proxy-vs-ground-truth correlation must *improve* across iterations on the fast clocks; ECE should fall. This is the evidence Loops 1–2 self-improve.
4. **End-to-end smoke** — one full cycle: generate → cascade → diverse formatted shortlist → founder preferences → one micro-test → resolution → observe weights/playbook update.
5. **Ultimate success metric** — not elegance, but (a) ≥1 opportunity reaching a real-world decisive test with a clear continue/kill by 6 Aug, and (b) measurable improvement in founder-rated shortlist quality and forecast calibration across the run.

## 14. Glossary

- **RSI** — recursive self-improvement: a system that improves its own components. Here bounded to prompts/rubrics/weights/taste/playbook (not code).
- **Quality-Diversity (QD)** — optimizing for a *diverse set* of high performers across niches, not one global best.
- **MAP-Elites** — a QD method: a grid of behavioral cells, keep the best ("elite") per cell.
- **Island model** — several semi-independent populations that occasionally exchange migrants; preserves diversity.
- **Niche / cell** — a coordinate in the behavioral map (here: geography × output-form × buyer × capability-horizon × industry × capital-tier).
- **Elo** — a pairwise rating: beating strong opponents raises your score more than beating weak ones.
- **Brier score** — accuracy of probabilistic forecasts: `mean((prob − outcome)²)`; lower is better.
- **ECE** — Expected Calibration Error: gap between stated confidence and actual hit-rate.
- **Spearman ρ** — rank correlation; "does this proxy order ideas like reality does?"
- **Retrodiction** — testing a predictor against *known historical* outcomes (backtesting).
- **ADAS** — Automated Design of Agentic Systems; a meta-agent improves agents. Here "ADAS-lite" = evolve prompts only, with a held-out gate.
- **Goodhart's law** — "when a measure becomes a target, it ceases to be a good measure"; the slop risk we engineer against.
- **Dossier** — the evidence package T1 builds for an idea.
- **Sub-claim** — a small verifiable question resolved fast (instant clock).
- **Channel divergence** — disagreement between independent evaluation signals; a slop alarm.
- **Walking skeleton** — a thin end-to-end version of the whole system, built early (here: P4).

## 15. Open founder decisions

Real-world test budget/identity (who fronts landing pages/outreach, under whose name — needed by P12); autonomous-run API spend cap (config knob exposed, conservative default — set before heavy P14 runs); taste ownership when founders disagree (unanimity vs. per-founder taste vectors reconciled at decision time — P11). None block P0.
