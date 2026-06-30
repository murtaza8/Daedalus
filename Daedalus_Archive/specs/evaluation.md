# spec/evaluation — Loop 1: the Evaluation Cascade (T0–T5)

*Deep spec for `daedalus/evaluation/`, `daedalus/governance/`, `daedalus/human/`, `daedalus/realworld/`. Read per phase: **P3** (T0), **P6** (T1), **P7** (T2), **P8** (T3), **P4** (T4), **P12** (T5). Writes `Judgment`/`Forecast`/`PreferencePair`/`MicroTest` (`specs/schema.md`).*

The cascade is the fitness signal. It must be (a) cheap at the top so we can run thousands, (b) grounded lower down so optimizing it doesn't produce slop, (c) producing multiple **independent** channels so there's no single proxy to game — and divergence between channels is itself an alarm.

Every tier implements the seam:

```python
class Tier(Protocol):
    tier: TierEnum
    async def evaluate(self, idea: IdeaCard, ctx: EvalContext) -> Judgment: ...

class EvalContext(BaseModel):
    batch_id: str
    weights: Weights                     # active learned weights
    playbook_hits: list[PlaybookEntry]   # entries whose triggers matched this idea (Loop 2 → cascade)
    panel: list[JudgeSpec]               # which (family, model_id) judges to use
    blinded: bool = True                 # provenance stripped (must be True for T0–T2 LLM judging)
```

**Cascade order & kill discipline:** T0 → T1 → T2 → T3 → T4 → T5. Each tier can KILL (idea status → `KILLED`) or PASS. Cheap kills first; ~90% die at T0. Note the deliberate ordering fix: **evidence (T1) precedes red-team (T2)** so the killer attacks a real dossier, not latent guesses — with an obvious-fatal-flaw reflex kept inside T0 to still kill cheaply.

---

## T0 — Multi-model blinded screen (P3)  ·  clock: — (proxy only)

**Goal:** rank a large batch cheaply and kill the obvious ~90%, with strong bias controls so the ranking isn't an artifact of position/verbosity/authorship/self-preference.

**Pre-checks (deterministic, before any LLM):**
The governance seam (MASTER_PLAN §6) is `ethics_screen.check(idea: IdeaCard) -> list[SensitiveCategory]` — `[]` means clear; a non-empty list sets `IdeaCard.sensitive_flags` and status `FLAGGED`. Hard-exclusions raise/kill rather than return. It runs as the first T0 pre-check:

1. **Ethics hard-filter** (`governance/ethics_screen.py`): hard-exclude gambling/betting and illegal/deceptive/coercive/exploitative/materially-harmful (Constitution §7). If matched → `KILLED` with reason; no spend.
2. **Sensitive-category classifier:** flag surveillance/manipulation/political/vulnerable/sensitive-data/weapons/addictive/employment-displacement → set `IdeaCard.sensitive_flags`, status `FLAGGED`; these are **routed to mandatory human review, never auto-killed and never auto-advanced**.
3. **Obvious-fatal-flaw reflex** (cheap LLM, single call): illegal · pure platform-substitution (whole value becomes a default ChatGPT/Claude/Gemini/Microsoft/Google feature) · no plausible buyer with budget. A confident kill here saves the rest of the cascade.

**Pairwise Elo screen:**
- Ideas in a batch are compared **pairwise** on the Constitution criteria (pain, buyer budget & accessibility, AI leverage, team advantage, distribution, speed-to-test, defensibility, platform-substitution risk, capital). A judge sees two **blinded** cards + the rubric and picks the winner with a one-line reason per criterion.
- **Elo update** (start every idea at R₀ = 1200, K = 32):

  ```
  Eₐ = 1 / (1 + 10^((R_b − R_a)/400))        # expected score for A
  R_a ← R_a + K · (S_a − Eₐ)                  # S_a = 1 win / 0.5 tie / 0 loss
  R_b ← R_b + K · (S_b − E_b)
  ```

- **Comparison sampling:** not all-pairs (O(n²)). Use **Swiss-style rounds** (~⌈log₂ n⌉ + 2 rounds, pair near-equal ratings each round) so each idea gets O(log n) comparisons; total ≈ n·rounds. Deterministic given `seed`.
- **Bias controls (all four, mandatory):**
  - **Position-swap:** run every comparison **both orders** (A,B) and (B,A); average the two outcomes. Disagreement between orders ⇒ low-confidence comparison (down-weighted).
  - **Cross-family panel:** each comparison judged by ≥2 of the 3 families; a family's vote on an idea it (blinded-unknown) generated is monitored for **self-preference** (track win-rate when judge_family == hidden generator_family vs. not; report drift).
  - **Identity-blinding:** `Provenance` stripped from the card the judge sees (enforced in `EvalContext.blinded`, asserted in code).
  - **Rubric-anchoring:** the judge must cite the specific criterion behind each pick (forces grounded comparison, curbs verbosity/authority bias).

**Output (`Judgment`, tier=T0):** `score` = Elo normalized to 0–1 within batch; `passed` = top-X% or Elo ≥ cutoff (config `t0_survivor_frac`, default keep top 10%); `payload` = comparison records, per-criterion notes, order-agreement, panel composition. **clock = None** (T0 is a pure proxy; its predictive value is *audited* by Loop 2, never trusted as ground truth).

**Failure modes to guard:** verbosity bias (long cards winning) → rubric-anchoring + length-normalized prompt; herd/self-preference → cross-family + monitoring; position bias → swap; batch-relative inflation → Elo is within-batch only, never compared across batches without recalibration.

---

## T1 — Evidence grounding (P6)  ·  clock: INSTANT

**Goal:** replace assertion with evidence; resolve fast-checkable sub-claims *now* (the instant clock that feeds the meta-learner on day one).

**Pipeline:**
1. **Query generation:** from the idea, derive search queries for: competitors/incumbents, "is this already a platform feature?", price points / willingness-to-pay, existing workarounds, market-size signals, regulatory notes.
2. **Search + fetch** (`WebSearch`/`WebFetch` or provider tools): collect sources; extract `EvidenceItem`s (claim, url, snippet, confidence). **No source ⇒ explicitly `is_assumption=True`** (Constitution: evidence over eloquence; never launder a guess as a fact).
3. **Sub-claim resolution:** emit `SubClaim`s — verifiable yes/no/value questions with a `resolution_method`; resolve each via search to `TRUE/FALSE/VALUE` + source. These are the INSTANT-clock signals logged to the ledger immediately.
4. **Assemble `Dossier`** (`summary`, `evidence[]`, `sub_claims[]`, `overall_confidence`, `thinness_score`). `thinness_score` high when few/weak sources back a high-confidence idea — a slop tell.

**Output (`Judgment`, tier=T1):** `passed` = dossier meets minimum grounding (≥ k corroborated non-assumption evidence items AND no resolved sub-claim is a fatal disqualifier, e.g. "already a shipped platform feature" = TRUE → kill). `payload` = the `Dossier`. `clock = INSTANT`. Resolved sub-claims also written so Loop 2 can score T0's *prediction* of them.

---

## T2 — Evidence-grounded red-team (P7)  ·  clock: —

**Goal:** the strongest honest case **against** the idea, grounded in the T1 dossier (not generic debate, which the literature shows rarely beats good single-pass reasoning).

**Protocol:**
1. **Killer agent** (depth tier, different family than the dossier author where possible): reads the dossier, builds the single most likely cause of death with citations to the dossier's own evidence — typically buyer won't pay / incumbent absorbs it / distribution impossible / unit economics fail / regulatory block.
2. **Advocate rebuttal** (depth tier): the idea must answer the killer using evidence, or concede.
3. **Adjudication:** a judge scores survivability (does the rebuttal actually neutralize the strongest objection?).
4. **Channel-divergence flag:** if T0 was high but the dossier is thin / red-team lands cleanly → set an anomaly flag in `payload` (probable slop that charmed the cheap judge).

**Output (`Judgment`, tier=T2):** `passed` = survived the strongest objection; `payload` = killer case, rebuttal, adjudication, divergence flag.

---

## T3 — Calibrated forecasting (P8)  ·  clock: INSTANT (short) + WEEKS_PLUS (long)

**Goal:** turn "we think this is good" into **resolvable probabilistic claims**, decomposed so some resolve fast.

**Protocol:**
1. **Decompose** the idea's success into sub-forecasts, each with explicit `resolution_criteria` and `resolve_by`:
   - **short-horizon** (≤ sprint, INSTANT/HOURS_DAYS): e.g. "a cold-outreach test will get ≥ 5% positive-reply rate"; "≥ 3 of 10 target buyers confirm budget."
   - **long-horizon** (WEEKS_PLUS): e.g. "reaches first paid pilot within 3 months."
2. **Elicit probabilities** (depth tier; optionally a small cross-family panel averaged) for each `Forecast`.
3. **Persist `Forecast` rows**; short ones become the targets that T5 / sub-claim resolution will grade with **Brier** (`specs/meta.md`).

**Output (`Judgment`, tier=T3):** `score` aggregates the short-horizon probabilities; `passed` = above forecast cutoff; `payload` = the `Forecast` ids; `clock` set per forecast. The long-horizon log feeds the long game and the next sprint.

---

## T4 — Human preference gate (P4)  ·  clock: HOURS_DAYS

**Goal:** capture the scarce, irreplaceable signal — founder taste — efficiently, as **pairwise A/B + structured notes** (pairwise is lower-bias and lower-effort than absolute scoring).

- **Selection:** surface the **top diverse survivors** — pull from distinct archive cells/islands so founders see a *varied* shortlist, not five flavors of one idea (uses `Archive.sample("elite")` per region once P5 exists; pre-P5, top by T0/T3). Pre-ranked by the taste model once P11 exists.
- **App:** `daedalus/human/preference_app.py` (Streamlit) shows two cards side by side → founder picks winner + margin (slight/clear/strong) + a structured note + optional tagged reasons. Writes `PreferencePair`. Google-Sheet fallback if Streamlit is unavailable.
- **Governance:** founder **unanimity/veto** respected (Constitution §4); per-founder identity recorded so taste can be modeled per founder and reconciled at decision time (open founder decision). Flagged (sensitive) ideas surface here for the mandatory review.

**Output:** `PreferencePair` rows + a summary `Judgment(tier=T4, clock=HOURS_DAYS)`. This is **ground truth** for calibrating T0–T3 on the fast clock.

---

## T5 — Real-world micro-test (P12)  ·  clock: HOURS_DAYS + WEEKS_PLUS

**Goal:** the smallest test that resolves the **biggest uncertainty** in days — the only true market signal, and what resolves T3's forecasts.

- **Test types** (`MicroTestType`): landing-page CTR/signup, cold-outreach reply rate, pre-sale/deposit, LOI/pilot commitment.
- **Discipline:** `success_metric` and `kill_threshold` are stated **before** running (Constitution §6.4). `fronted_by` records whose identity runs it (open founder decision; governance-gated, human-executed — reverse delegation: AI designs the test, a human makes real-world contact).
- **Resolution:** outcome → `MicroTest.result_value/passed`; resolves linked `Forecast`s (sets `outcome`, computes `brier`); both flow to the ledger → reweighting.

**Output:** `MicroTest` row + summary `Judgment(tier=T5)`. HOURS_DAYS for fast metrics (CTR/reply), WEEKS_PLUS for slower ones (pilot/revenue).

---

## Aggregate fitness (the scalar the archive uses)

Independent channels combine into one fitness via the active learned `Weights` — **learned and audited, not hand-guessed**:

```python
def aggregate_fitness(idea, judgments, weights) -> float:
    # per-channel normalized signal in [0,1]; missing channels (idea not yet that deep) omitted & renormalized
    channels = {
        "T0": elo_norm, "T1": grounding_score, "T2": survivability,
        "T3": short_forecast_mean, "T4": preference_score, "T5": microtest_score,
    }
    w = weights.channel_weights
    present = {k: v for k, v in channels.items() if v is not None}
    return sum(w[k] * present[k] for k in present) / sum(w[k] for k in present)
```

- Early in a run, weights are seeded by the **retrodiction backtest** (`specs/meta.md`); they shift toward whichever channels actually predict T4/T5 ground truth.
- **Channel-divergence anomaly:** `divergence = max_channel − min_channel` over present channels; high divergence (esp. high T0 vs low T1/T2) flags probable slop and is surfaced (not silently averaged away). Logged for Loop 2.

## Cost & concurrency

Each tier attributes `cost_micro_usd` to its `Judgment` and appends a `CostLedgerEntry` (P1+). Tiers run under the orchestrator's per-provider semaphores and the batch budget cap (`specs/runtime.md`). T0 is the cost-dominant tier by volume; keep its judge on the breadth/mid tier, reserve depth for T2/T3.

## Tests (per phase)

- **P3:** known-bad ideas (gambling, pure-wrapper, no-buyer) killed by pre-checks; Elo ranking **stable under position swap** (order-agreement ≥ threshold); self-preference monitor produces a number; blinding asserted (judge never receives provenance).
- **P6:** dossier cites real reachable sources; assumptions labeled; sub-claims resolve to boolean/value with a source; a "already a platform feature = TRUE" sub-claim kills.
- **P7:** red-team surfaces the strongest *dossier-grounded* objection; divergence flag fires on a high-T0/thin-dossier fixture.
- **P8:** every forecast has explicit criteria + `resolve_by`; Brier computes correctly on a resolved fixture; short vs long horizon separated.
- **P4:** pairwise app writes well-formed `PreferencePair`; diverse shortlist (cells differ); veto/unanimity honored.
- **P12:** a simulated micro-test result resolves the right forecasts, computes Brier, and updates the ledger.
