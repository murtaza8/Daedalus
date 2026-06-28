# DAEDALUS — Live Task Board

*Single source of truth for what to build, in what order, and current state. Update task status as work happens. One phase ≈ one coding session. Status: `[ ]` not started · `[/]` in progress · `[x]` done (file path).*

## Current phase

**Phase 0 — Scaffolding & config.** No application code is built yet. The repo contains `initialcontext/`, the planning docs, and now the deepened blueprint: `MASTER_PLAN.md` (architectural **spine** — read fully) + `specs/` (deep internals — read only the spec your phase names) + `MASTER_PLAN_EXPLAINED.html` (human visual companion). First coding session stands up the skeleton (repo, `pyproject.toml`, config, empty module tree) only — the model client is Phase 0.5, deliberately split out to keep the first session from looping.

> **How to use the docs:** see `AGENTS.md → "Document map & workflow"`. Each phase below names the `specs/` file to read; build to the **interface seams in `MASTER_PLAN.md` §6**.

## Phases

### Phase 0 — Scaffolding & config  ·  spec: `specs/runtime.md` (§5 config, §9 tests)
- [ ] Initialize git repo + `.gitignore` + `pyproject.toml` (Python 3.12, deps: pydantic, sqlmodel, httpx, anthropic, openai, google-genai, streamlit, tenacity, python-dotenv)
- [ ] `.env.example` + config loader (`daedalus/config.py`); secrets never committed
- [ ] Directory skeleton per MASTER_PLAN module layout (empty `__init__.py`s)
- [ ] Sanity check: `pip install -e .` succeeds and `import daedalus` works

### Phase 0.5 — Multi-family model client  ·  spec: `specs/runtime.md` §1
- [ ] `daedalus/clients/` — multi-family client (Anthropic/OpenAI/Google) with breadth/depth tiers + retries (tenacity)
- [ ] Cost logging **in-memory / via standard `logging` only** for now — DB wiring deferred to Phase 1
- [ ] Verify Claude model IDs/API via the `claude-api` skill before writing the Anthropic client
- [ ] Smoke test: one prompt round-trips through each family

### Phase 1 — Schema & storage  ·  spec: `specs/schema.md` + `specs/runtime.md` §6
- [ ] `daedalus/schema.py` — IdeaCard, Judgment, Forecast, ArchiveEntry, PreferencePair, PlaybookEntry
- [ ] `daedalus/storage/` — SQLite via SQLModel, session management, migrations
- [ ] `daedalus/storage/audit.py` — append-only audit log + calibration-ledger primitives
- [ ] **Wire the Phase 0.5 client's in-memory cost logging into the DB** (cost-ledger table)
- [ ] Unit tests: round-trip every model; ledger append/read

### Phase 2 — Generators (Loop 0 propose)  ·  spec: `specs/generators.md` §1–5
- [ ] `daedalus/generators/ideation.py` — problem-first ideation → IdeaCard 12-field output
- [ ] Multi-family ensemble wiring (breadth volume + depth refine) with provenance
- [ ] Constitution-format validator (reject malformed IdeaCards)
- [ ] Test: generate N diverse IdeaCards, all schema-valid

### Phase 3 — T0 blinded screen  ·  spec: `specs/evaluation.md` (T0)
- [ ] `daedalus/evaluation/tier0_screen.py` — pairwise Elo on Constitution criteria
- [ ] Bias controls: position-swap, cross-family panel, identity-blinding, rubric anchoring
- [ ] `daedalus/governance/ethics_screen.py` — hard-exclude gambling/betting; flag sensitive categories
- [ ] Obvious-fatal-flaw reflex (illegal / pure platform-substitution / no buyer budget)
- [ ] Test: known-bad ideas killed; ranking stable under position swap

### Phase 4 — Human gate + walking skeleton  ·  spec: `specs/evaluation.md` (T4) + `specs/runtime.md` §8
- [ ] `daedalus/human/preference_app.py` — Streamlit pairwise A/B + structured notes → PreferencePair
- [ ] `daedalus/human/gating.py` — surface top diverse survivors to founders
- [ ] `scripts/drive_sync.py` — render artifacts to Markdown for Google Drive
- [ ] **Milestone: end-to-end generate → screen → human shortlist, fully logged**

### Phase 5 — QD archive & variation  ·  spec: `specs/generators.md` §3–7
- [ ] `daedalus/archive/` — MAP-Elites cells (niche descriptors) + island model + migration
- [ ] `daedalus/generators/{mutation,crossover,abstraction}.py`
- [ ] Wire archive sampling → variation operators → back into generation
- [ ] Test: archive maintains diversity; lineage tracked

### Phase 6 — T1 evidence grounding  ·  spec: `specs/evaluation.md` (T1)
- [ ] `daedalus/evaluation/tier1_evidence.py` — web research → dossier with sources + confidence
- [ ] Verifiable sub-claim resolver (competitor exists? platform feature? price? workaround?) → instant clock
- [ ] Test: dossier cites real sources; sub-claims resolve to booleans/values

### Phase 7 — T2 evidence-grounded red-team  ·  spec: `specs/evaluation.md` (T2)
- [ ] `daedalus/evaluation/tier2_redteam.py` — killer agent attacks the dossier; idea rebuts
- [ ] Channel-divergence flag (high T0 + thin dossier)
- [ ] Test: red-team surfaces the strongest real objection, grounded in T1 evidence

### Phase 8 — T3 forecasting  ·  spec: `specs/evaluation.md` (T3) + `specs/meta.md` §2
- [ ] `daedalus/evaluation/tier3_forecast.py` — short-horizon resolvable forecasts + decomposed sub-claims
- [ ] Brier/ECE scoring infra; separate long-horizon log
- [ ] Test: forecasts have explicit resolution criteria/dates; Brier computes on resolution

### Phase 9 — Meta: backtest + reweighting  ·  spec: `specs/meta.md` §1–4
- [ ] `daedalus/meta/backtest.py` — labeled historical-outcome dataset + retrodiction harness (cold-start)
- [ ] `daedalus/meta/proxy_weights.py` — learn tier/judge/family weights vs. ground truth
- [ ] Test: evaluator correlates with historical outcomes; weights shift toward predictive tiers

### Phase 10 — Meta: structured playbook  ·  spec: `specs/meta.md` §5
- [ ] `daedalus/meta/playbook.py` — typed store + matchable trigger conditions + actions
- [ ] Retrieval into cascade (match triggers → apply boost/penalize/require-check/reject)
- [ ] Markdown render of playbook for human institutional memory
- [ ] Test: a learned death-pattern penalizes a matching new idea

### Phase 11 — Meta: taste model  ·  spec: `specs/meta.md` §6
- [ ] `daedalus/meta/taste.py` — preference ranker from PreferencePairs (retrieved-rubric + few-shot)
- [ ] Pre-rank shortlists before T4
- [ ] Test: held-out preference prediction beats random; shortlist order shifts toward founder taste

### Phase 12 — T5 real-world micro-test  ·  spec: `specs/evaluation.md` (T5) + `specs/meta.md` §1
- [ ] `daedalus/realworld/` — landing-page + cold-outreach tracking harness
- [ ] Forecast-resolution wiring (micro-test outcomes → ledger → reweighting)
- [ ] Test: a simulated micro-test result resolves the right forecasts and updates weights

### Phase 13 — Bounded strategy evolution  ·  spec: `specs/meta.md` §7
- [ ] `daedalus/meta/strategy_evolver.py` — meta-agent proposes generator-prompt improvements
- [ ] Held-out objective gate + commit-or-rollback + version archive
- [ ] Test: an improving prompt is committed; a non-improving one is rolled back

### Phase 14 — Orchestrator & hardening  ·  spec: `specs/runtime.md` §2–4
- [ ] `daedalus/orchestrator.py` — full propose-test-evaluate loop, scheduling
- [ ] Budget caps + spend telemetry; governance/ethics integrated end-to-end
- [ ] End-to-end run on a real batch; verification checklist (MASTER_PLAN §Verification)
