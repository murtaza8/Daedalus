# spec/meta — Loop 2: the Meta-Learner

*Deep spec for `daedalus/meta/`. Read per phase: **P9** (backtest + reweighting), **P10** (playbook), **P11** (taste), **P13** (strategy evolver). Entities: `Weights`, `PlaybookEntry`, `Forecast`, `Judgment`, `PreferencePair`, `MicroTest` (`specs/schema.md`).*

Loop 2 is what makes DAEDALUS *self-recalibrating* rather than a fixed pipeline. It watches Loop 1's proxy scores, compares them to ground truth as it arrives on the three feedback clocks, and improves five things: **proxy weights, the playbook, the taste model, generator prompts (bounded), and which channels to trust**. It never rewrites orchestration code (the Icarus rule).

The hard constraint it solves: a six-week sprint is too short to wait for slow outcome forecasts before learning. So it learns on the **fast clocks first** (retrodiction on day one; founder prefs + micro-tests within days) and treats slow outcomes as the long game.

---

## 1. Calibration ledger (P9 foundation; primitives from P1)

Not a new table — it's the **query layer** over append-only `Judgment` + `Forecast` joined to ground truth (`PreferencePair`, `MicroTest`, resolved `SubClaim`s). For every proxy score it answers: *did reality agree?*

What's logged when:
- T0–T3 write proxy `Judgment`s/`Forecast`s at evaluation time (`clock` set).
- T4 writes `PreferencePair` (HOURS_DAYS ground truth).
- T1/T3 short sub-claims resolve immediately (INSTANT ground truth).
- T5 resolves forecasts (HOURS_DAYS / WEEKS_PLUS ground truth).

The ledger groups (proxy, ground-truth) pairs **by clock** so fast signals are scored without waiting for slow ones.

## 2. Scoring math

- **Brier score** (probabilistic forecasts/sub-claims): `brier = mean((pᵢ − oᵢ)²)`, `oᵢ ∈ {0,1}`. Lower is better. Computed per `Forecast` on resolution and aggregated per tier/family/horizon.
- **ECE (Expected Calibration Error):** bin forecasts by predicted probability into B bins (default 10); `ECE = Σ_b (n_b/N)·|acc_b − conf_b|`. Tells us whether stated confidence means what it says (a "70%" should hit ~70%).
- **Rank correlation (Spearman ρ):** between a tier's ordering of ideas and the ground-truth ordering (founder preference rank / micro-test outcome). This is the key "does this proxy predict taste/market?" number per channel.
- **Pairwise agreement:** for T4, fraction of pairs where the proxy's higher-fitness idea matches the founder's pick (with position/tie handling).

All implemented in `daedalus/meta/metrics.py` with unit tests on fixtures (a known-Brier set, a known-ρ set).

## 3. Retrodiction backtest harness (P9) — the cold start

We can't wait for live outcomes to trust the evaluator, so we **test it against history first**.

- **Dataset format** (`data/backtest/*.jsonl`): historical ideas/ventures with a known coarse fate label, e.g. `{idea_fields…, outcome_label: "succeeded|failed|abandoned", source}`. Seeded from public material (e.g. past startup cohorts, well-documented post-mortems, product launches that did/didn't survive becoming platform features). Each row carries the same 12 fields so it can run through the real cascade. Labels are coarse and noisy — used for **relative** calibration, not absolute truth.
- **Harness** `daedalus/meta/backtest.py`: run T0–T3 over the historical set (T4/T5 stubbed, since outcomes are known) → measure Brier/ρ/AUC of the proxy ordering vs. known fates.
- **Two uses:** (1) **gate** — the evaluator must beat a baseline correlation before its scores are trusted as authority (verification §1); (2) **cold-start** the meta-learner so `Weights` aren't uniform on day one.

Build-order note: the harness is small and self-contained; it can be developed against synthetic labels first, then fed real curated rows.

## 4. Proxy reweighting (P9)

Learns `Weights` (tier/family/channel multipliers) so the aggregate fitness leans on whatever actually predicts ground truth.

```python
def reweight(current: Weights, ledger: LedgerView, val: LedgerView) -> Weights:
    # 1. predictive validity per channel on the TRAIN slice (Spearman ρ vs ground truth, by clock)
    validity = {ch: max(0.0, spearman(ledger.proxy[ch], ledger.truth[ch])) for ch in CHANNELS}
    # 2. target weights ∝ validity, smoothed & floored so no channel is fully silenced
    target = normalize({ch: floor + validity[ch] for ch in CHANNELS})
    # 3. BOUNDED step from current toward target (no wild swings on thin data)
    new = {ch: current[ch] + clamp(target[ch]-current[ch], -max_step, +max_step) for ch in CHANNELS}
    candidate = Weights(channel_weights=normalize(new), ...)
    # 4. ROLLBACK guard: promote only if it improves held-out validation; else keep current
    return candidate if val_score(candidate, val) >= val_score(current, val) else current
```

- **Bounded step** (`max_step`, config) + **floor** (every channel keeps a minimum weight) prevent overfitting to a handful of early resolutions.
- **Regularization:** shrink toward the prior (backtest-seeded weights) when data is thin (few resolved pairs).
- **Rollback:** new `Weights` are promoted (a new append-only snapshot, `active=True`, supersedes prior) only if they beat the current on a **held-out** slice — Karpathy commit-or-rollback. Each promotion writes an `AuditEvent` with the validation metric.
- **Self-preference correction** lives in `family_weights`: if a family over-rates ideas it generated (monitored at T0), its judging weight is reduced.

## 5. Structured playbook (P10)

Typed, machine-matchable institutional memory (`PlaybookEntry`, `specs/schema.md`). Replaces lossy prose with retrievable rules; a Markdown view is **rendered from** the store.

- **Generation:** after resolutions, a meta-agent proposes entries from patterns ("ideas in niche X with thin distribution died 4/4" → `DEATH`, action `PENALIZE`/`REJECT`; "cold-outreach beat landing-page for B2B" → `CHANNEL_RESULT`). New entries start `status="proposed"` with `evidence_refs`; promoted to `active` once they hold on held-out data or a human approves.
- **Trigger matching** `Playbook.match(idea) -> list[PlaybookEntry]`:

  ```python
  def match(idea):
      hits = []
      for e in active_entries():
          if all(matches(cond, idea) for cond in e.triggers):   # AND over conditions
              e.times_fired += 1; e.last_fired_at = now(); hits.append(e)
      return hits
  ```

  `matches()` resolves a `TriggerCondition.field` dotted path against the idea + its niche + computed features and applies `op`.
- **Action application order in the cascade** (deterministic, to avoid ambiguity): `REJECT` (hard kill, logged) → `REQUIRE_CHECK` (force a specific sub-claim/red-team focus at T1/T2) → `BOOST`/`PENALIZE` (signed `magnitude` added to aggregate fitness, **bounded** so the playbook can't dominate live signal). Hits are passed into `EvalContext.playbook_hits`.
- **Confidence decay:** `confidence` decays with age and with disuse; entries that stop being corroborated drift below the active threshold and retire. Contradicted entries (new evidence reverses them) are retired with an audit trail, never silently deleted.
- **Render:** `render_markdown()` groups active entries by `type` for the Drive mirror (human institutional memory). This is the externalized *techne*.

## 6. Taste model (P11)

Turns accumulated `PreferencePair`s into a ranker that pre-orders shortlists so each week's T4 set is better-targeted to founders.

- **v1 (no fine-tuning):** retrieved-rubric + few-shot. Given a new idea, retrieve the most similar past preference decisions (by embedding) and the distilled rubric of what founders have favored; a depth model predicts pairwise preference. Cheap, interpretable, robust on small data.
- **Per-founder option:** maintain per-founder exemplar sets (taste vectors) so disagreement is modeled, not averaged away (ties to the open founder decision on taste ownership).
- **Held-out eval:** predict left-out `PreferencePair`s; must beat random (and ideally beat T0 ordering) before it's allowed to pre-rank. `Taste.rank(ideas) -> list[IdeaCard]` is the seam used before T4.
- **Upgrade path (only if data warrants):** a lightweight learned ranker (e.g. logistic on features/embeddings). Not fine-tuning a base model.

## 7. Bounded generator-strategy evolution — ADAS-lite (P13)

A meta-agent improves the *strategy*, within strict bounds.

- **Scope (allowed):** propose improved **generator prompts** (and operator-mix weights). **Not allowed:** editing orchestration code, schemas, or the evaluation cascade logic — those are human-approved, versioned, reversible (Icarus rule; enforced by the agent-writable file boundary in `MASTER_PLAN.md` §safety).
- **Loop:** inspect what survived deepest (T3–T5 winners) and what died → propose a prompt variant (new version under `prompts/generators/…vN+1.md`) → evaluate on a **held-out objective** (e.g. backtest correlation, or survival depth on a reserved idea set) → **commit if it beats the incumbent, else roll back**. Every adoption/rollback writes an `AuditEvent` and bumps the prompt version (never overwrites — Constitution §9 / versioned files).

## 8. The three feedback clocks (how Loop 2 compounds in six weeks)

| Clock | Sources | What Loop 2 does with it |
|---|---|---|
| **INSTANT** | retrodiction backtest; resolved sub-claims; short forecasts | seed + continuously correct `Weights` from day one |
| **HOURS_DAYS** | T4 founder prefs; fast micro-tests (CTR, reply rate) | primary in-sprint reweighting + taste model + fast playbook entries |
| **WEEKS_PLUS** | pilots, revenue, long forecasts | the long game; resolves slow `Forecast`s post-sprint; informs next phase |

## 9. Tests (per phase)

- **P9:** metrics correct on known fixtures (Brier, ECE, Spearman); backtest harness runs the cascade over historical rows and reports correlation; `reweight()` shifts weight toward a synthetically-predictive channel and **rolls back** a non-improving update; weights stay within bounds and floors.
- **P10:** a learned `DEATH` entry's triggers match a new idea in that niche and apply the penalty/REJECT; action ordering deterministic; confidence decays; `render_markdown()` produces grouped output; contradicted entry retires with audit.
- **P11:** held-out preference prediction beats random; `rank()` reorders a shortlist toward founder choices; per-founder vectors separable.
- **P13:** an improving prompt variant is committed (version bumped, audit written); a non-improving one is rolled back; no write occurs outside `prompts/` (boundary enforced).
