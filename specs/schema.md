# spec/schema — Data Model (canonical)

*Deep spec for `daedalus/schema.py` and `daedalus/storage/`. Read this for **Phase 1**; reference it from any phase that creates or reads a record. The spine (`MASTER_PLAN.md` §Data model) lists these entities one-line; this file is the full definition. If the spine and this file ever disagree, fix one — they must match.*

## Conventions

- **Language:** Python 3.12, full type hints. Pydantic v2 `BaseModel` for in-memory/validation; SQLModel (`table=True`) for persisted rows. Where a model is both, define the pydantic model and a thin SQLModel mirror, or use one SQLModel class — prefer **one SQLModel class per persisted entity** to avoid drift.
- **IDs:** every entity has `id: str` — a ULID (lexicographically sortable, time-ordered). Generate with a helper `new_id(prefix)` → `"idea_01J…"`, `"jdg_01J…"`. Prefixes below.
- **Timestamps:** `created_at: datetime` (UTC, set on insert), `updated_at: datetime | None`. Use timezone-aware UTC everywhere.
- **JSON columns:** structured sub-objects (lists, nested models) persist as JSON (SQLite `JSON` / Postgres `jsonb`). Keep them pydantic models in code; serialize at the storage boundary.
- **Append-only tables** (`AuditEvent`, `CostLedgerEntry`, `Judgment`, `Forecast`, `PreferencePair`): never `UPDATE`/`DELETE`. Corrections are new rows that reference the superseded `id`.
- **Enums:** `str`-valued `enum.StrEnum` so they serialize readably and compare as strings.
- **Money:** integer micro-USD (`cost_micro_usd: int`, 1 USD = 1_000_000) to avoid float drift. Render to dollars only at display.
- **Migrations:** SQLite for the sprint; keep models Postgres-compatible (no SQLite-only types). A `schema_version` row in a `meta` table; migrations are forward-only Python functions in `daedalus/storage/migrations/`.

## Enums

```python
class Tier(StrEnum):          # evaluation cascade stage
    T0 = "T0"; T1 = "T1"; T2 = "T2"; T3 = "T3"; T4 = "T4"; T5 = "T5"

class JudgeFamily(StrEnum):   # model family of a judge (for cross-family panels + neutrality)
    ANTHROPIC = "anthropic"; OPENAI = "openai"; GOOGLE = "google"

class ModelTier(StrEnum):     # breadth/depth role, family-independent
    BREADTH = "breadth"       # fast/cheap, divergent volume (e.g. haiku/flash/mini)
    MID     = "mid"
    DEPTH   = "depth"         # frontier, refinement/hard judging (e.g. opus/gpt-pro/gemini-pro)

class ClockType(StrEnum):     # which feedback clock a signal resolves on
    INSTANT     = "instant"       # retrodiction + verifiable sub-claims
    HOURS_DAYS  = "hours_days"    # founder prefs (T4) + fast micro-tests (T5)
    WEEKS_PLUS  = "weeks_plus"    # full outcome forecasts

class ForecastHorizon(StrEnum):
    SHORT = "short"   # resolvable within the sprint (feeds INSTANT/HOURS_DAYS)
    LONG  = "long"    # resolves weeks+ later (the long game)

class CapabilityHorizon(StrEnum):   # Constitution capability posture
    NOW = "now"; THREE_MONTHS = "three_months"; SIX_MONTHS = "six_months"

class IdeaStatus(StrEnum):    # lifecycle; advanced by the orchestrator
    PROPOSED   = "proposed"
    SCREENED   = "screened"      # passed/failed T0
    GROUNDED   = "grounded"      # T1 dossier built
    REDTEAMED  = "redteamed"     # T2 done
    FORECAST   = "forecast"      # T3 done
    SHORTLISTED= "shortlisted"   # surfaced to founders (T4 queue)
    PREFERRED  = "preferred"     # founder-chosen
    TESTING    = "testing"       # in a T5 micro-test
    RESOLVED   = "resolved"      # micro-test resolved
    KILLED     = "killed"
    ARCHIVED   = "archived"      # retained in QD archive as an elite/lineage parent
    FLAGGED    = "flagged"       # ethics/sensitive — awaiting mandatory human review

class ResolutionStatus(StrEnum):
    UNRESOLVED = "unresolved"; TRUE = "true"; FALSE = "false"; VALUE = "value"  # VALUE = numeric/string answer

class PlaybookEntryType(StrEnum):
    WIN = "win"; DEATH = "death"; FAILURE_MODE = "failure_mode"; CHANNEL_RESULT = "channel_result"

class PlaybookActionType(StrEnum):
    BOOST = "boost"; PENALIZE = "penalize"; REQUIRE_CHECK = "require_check"; REJECT = "reject"

class MicroTestType(StrEnum):
    LANDING_PAGE = "landing_page"   # CTR / signup rate
    COLD_OUTREACH = "cold_outreach" # reply / positive-reply rate
    PRE_SALE = "pre_sale"           # deposit / payment
    LOI = "loi"                     # letter of intent / pilot commitment

class SensitiveCategory(StrEnum):   # Constitution §7 review triggers (never auto-pursued)
    SURVEILLANCE = "surveillance"; MANIPULATION = "manipulation"; POLITICAL = "political"
    VULNERABLE = "vulnerable"; SENSITIVE_DATA = "sensitive_data"; WEAPONS = "weapons"
    ADDICTIVE = "addictive"; EMPLOYMENT_DISPLACEMENT = "employment_displacement"
```

## NicheDescriptor (the QD behavioral coordinates)

Not a table of its own — embedded on `IdeaCard` (`niche: NicheDescriptor`) and used to compute the MAP-Elites cell key (see `specs/generators.md`). Six dimensions, each a small closed set so cells are countable:

```python
class NicheDescriptor(BaseModel):
    geography: Literal["pakistan", "international", "both"]
    output_form: Literal["software","ai_agent","productized_service",
                          "consulting_plus_product","data_or_research","marketplace",
                          "infrastructure","embedded_tool","new_service"]
    buyer_type: Literal["smb","enterprise","prosumer","consumer","government","developer"]
    capability_horizon: CapabilityHorizon           # now / 3mo / 6mo
    industry: str                                    # free-ish; normalized to a controlled list at tag time
    capital_tier: Literal["under_5k","5k_25k","25k_100k"]  # starting-capital band (Constitution ≤ $100k)
```

`cell_key()` → a tuple of these six (industry bucketed to the controlled list). Bin definitions and the controlled industry list live in `specs/generators.md` so the archive and the tagger stay in sync.

## IdeaCard  (prefix `idea_`)

The opportunity. Carries the Constitution's required 12 fields (Context Pack §8) as typed attributes, plus provenance and niche. **Provenance is recorded but blinded during judging** (see neutrality, `specs/evaluation.md`).

| # | Constitution field (Context Pack §8) | Attribute | Type |
|---|---|---|---|
| 1 | Name + one-sentence concept | `name`, `concept` | `str`, `str` |
| 2 | Target user & economic buyer | `target_user`, `economic_buyer` | `str`, `str` |
| 3 | Painful problem / job-to-be-done | `problem` | `str` |
| 4 | Current workaround + evidence it matters | `current_workaround`, `problem_evidence` | `str`, `str` |
| 5 | Proposed product/service/business model | `solution` | `str` |
| 6 | AI capability required (now/3mo/6mo) | `capability_required`, `capability_horizon` | `str`, `CapabilityHorizon` |
| 7 | Why economics/UX become newly attractive | `why_now` | `str` |
| 8 | Overhang Labs entry advantage | `entry_advantage` | `str` |
| 9 | Route to first five customers | `gtm_first_five` | `str` |
| 10 | Smallest decisive test (≤ 2 weeks) | `smallest_test` | `str` |
| 11 | Principal risks (7 named kinds) | `risks` | `Risks` (sub-model, below) |
| 12 | Assumptions, confidence, kill conditions | `assumptions`, `confidence`, `kill_conditions` | `list[str]`, `float 0–1`, `list[str]` |

```python
class Risks(BaseModel):   # field 11 — all seven Constitution risk kinds, each explicit
    technical: str; commercial: str; distributional: str; legal: str
    ethical: str; competitive: str; platform_substitution: str

class EconomicEstimate(BaseModel):   # Context Pack §8 "for serious candidates"
    time_to_first_revenue: str | None = None
    initial_cash_usd: int | None = None
    founder_hours: str | None = None
    gross_margin_note: str | None = None
    evidence_to_justify_prototype: str | None = None
    capability_that_would_make_or_break: str | None = None

class Provenance(BaseModel):
    generator_family: JudgeFamily          # which family produced it
    generator_model_id: str
    generator_tier: ModelTier
    operator: Literal["seed","mutation","crossover","abstraction","human"]
    parent_ids: list[str] = []             # lineage (archive parents / crossover sources)
    prompt_id: str | None = None           # which versioned prompt produced it (Loop 2 traceability)
    seed: int | None = None

class IdeaCard(SQLModel, table=True):
    id: str            # idea_…
    created_at: datetime
    status: IdeaStatus = IdeaStatus.PROPOSED
    batch_id: str      # FK Batch.id
    # — the 12 fields —
    name: str; concept: str
    target_user: str; economic_buyer: str
    problem: str; current_workaround: str; problem_evidence: str
    solution: str
    capability_required: str; capability_horizon: CapabilityHorizon
    why_now: str; entry_advantage: str; gtm_first_five: str; smallest_test: str
    risks: Risks                 # JSON
    assumptions: list[str]       # JSON
    confidence: float            # 0–1 self-reported; calibrated against reality by Loop 2
    kill_conditions: list[str]   # JSON
    # — optional deep-dive —
    economics: EconomicEstimate | None = None   # JSON
    # — system metadata —
    niche: NicheDescriptor       # JSON
    provenance: Provenance       # JSON; STRIPPED before any judge sees the card
    sensitive_flags: list[SensitiveCategory] = []   # set by ethics screen; non-empty ⇒ human review
    content_hash: str            # sha256 of the 12 fields, for dedup
```

**Validator:** an `IdeaCard` is *schema-valid* only if all 12 fields are non-empty, `confidence ∈ [0,1]`, all seven `risks` present, and `niche` fully populated. The generator phase (P2) rejects malformed cards before they enter the pipeline.

## Judgment  (prefix `jdg_`, append-only)

One row per (idea, tier, judge-pass). T0–T3 write these; T4/T5 write `PreferencePair`/`MicroTest` but ALSO a summarizing `Judgment` for ledger uniformity.

```python
class Judgment(SQLModel, table=True):
    id: str            # jdg_…
    created_at: datetime
    idea_id: str       # FK
    batch_id: str
    tier: Tier
    judge_family: JudgeFamily | None      # None for deterministic checks (ethics/obvious-kill)
    judge_model_id: str | None
    blinded: bool                          # was provenance stripped? must be True for T0–T2 LLM judges
    score: float | None                    # tier-native scalar (e.g. T0 Elo delta-normalized 0–1)
    passed: bool                           # did the idea survive this tier?
    confidence: float | None               # judge's self-confidence 0–1
    clock: ClockType | None                # which clock this judgment's truth resolves on
    rationale: str                         # why; cited where applicable
    payload: dict                          # JSON — tier-specific detail (Elo record, dossier ref, redteam case…)
    cost_micro_usd: int = 0                # attributed model spend for this judgment
    supersedes_id: str | None = None       # if this corrects a prior judgment
```

Tier-specific `payload` shapes are defined in `specs/evaluation.md` (e.g. T0 stores the pairwise comparison list + Elo; T1 stores the `Dossier`; T2 the red-team case + rebuttal; T3 the `Forecast` ids).

## Dossier & EvidenceItem & SubClaim (embedded; T1/T3)

```python
class EvidenceItem(BaseModel):
    claim: str
    source_url: str | None        # None ⇒ explicitly labeled assumption (Constitution: evidence over eloquence)
    source_title: str | None
    snippet: str | None
    confidence: float             # 0–1
    is_assumption: bool = False

class SubClaim(BaseModel):        # a verifiable, fast-resolving question (INSTANT clock)
    id: str                       # sub_…
    question: str                 # e.g. "Does an incumbent already ship this as a feature?"
    resolution_method: str        # how to check (search query / API / observation)
    status: ResolutionStatus = ResolutionStatus.UNRESOLVED
    answer: str | None = None
    source_url: str | None = None
    resolved_at: datetime | None = None

class Dossier(BaseModel):         # T1 output, stored in Judgment.payload for tier=T1
    summary: str
    evidence: list[EvidenceItem]
    sub_claims: list[SubClaim]
    overall_confidence: float
    thinness_score: float         # 0–1; low evidence/high-confidence ⇒ slop signal (see channel divergence)
```

## Forecast  (prefix `fc_`, append-only; T3 + resolved by T5)

```python
class Forecast(SQLModel, table=True):
    id: str            # fc_…
    created_at: datetime
    idea_id: str
    batch_id: str
    claim: str                     # the predicted event
    probability: float             # 0–1 at time of forecast
    horizon: ForecastHorizon
    clock: ClockType
    resolution_criteria: str       # exactly what counts as true
    resolve_by: datetime           # when it should be decided
    status: ResolutionStatus = ResolutionStatus.UNRESOLVED
    outcome: bool | None = None    # set on resolution
    resolved_at: datetime | None = None
    brier: float | None = None     # (probability - outcome)^2, computed on resolution
    source_judgment_id: str | None = None
    resolved_by: str | None = None # e.g. micro-test id / founder decision id
```

## ArchiveEntry  (prefix `arc_`; the QD archive)

One row per occupied (cell, island) slot — the current elite there. Updated in place when a better idea arrives (this table MAY be updated; it is state, not ledger). Lineage is preserved via `IdeaCard.provenance.parent_ids` and a separate append-only `archive_history` audit.

```python
class ArchiveEntry(SQLModel, table=True):
    id: str            # arc_…
    cell_key: str      # serialized NicheDescriptor.cell_key() tuple
    island: int        # 0..M-1
    idea_id: str       # the current elite occupying this (cell, island)
    fitness: float     # aggregate fitness at insertion (see specs/evaluation.md §aggregate)
    generation: int    # which generation it entered
    updated_at: datetime
```

## PreferencePair  (prefix `pref_`, append-only; T4)

```python
class PreferencePair(SQLModel, table=True):
    id: str            # pref_…
    created_at: datetime
    batch_id: str
    founder: str                   # "abbas" | "murtaza" | "muji" (per-founder taste vectors possible)
    idea_a_id: str; idea_b_id: str
    winner_id: str | None          # None ⇒ explicit tie/skip
    margin: Literal["slight","clear","strong"] | None
    note: str                      # structured free text (the irreplaceable signal)
    reasons: list[str] = []        # optional tagged reasons (e.g. "distribution","buyer_budget")
```

## MicroTest  (prefix `mt_`; T5)

```python
class MicroTest(SQLModel, table=True):
    id: str            # mt_…
    created_at: datetime
    idea_id: str; batch_id: str
    type: MicroTestType
    hypothesis: str                # the biggest uncertainty it resolves
    success_metric: str            # stated up front (Constitution: success criteria before the test)
    kill_threshold: str            # stated up front
    fronted_by: str | None         # which founder/identity runs it (open founder decision)
    status: ResolutionStatus = ResolutionStatus.UNRESOLVED
    result_value: float | None = None   # e.g. CTR, reply rate
    passed: bool | None = None
    resolves_forecast_ids: list[str] = []   # which Forecasts this resolves
    started_at: datetime | None = None
    resolved_at: datetime | None = None
```

## PlaybookEntry  (prefix `pb_`; Loop 2 — see specs/meta.md for matching/lifecycle)

```python
class TriggerCondition(BaseModel):    # machine-matchable against an IdeaCard + its niche/features
    field: str                        # dotted path, e.g. "niche.output_form" or "feature.platform_substitution_risk"
    op: Literal["eq","in","gte","lte","contains","regex"]
    value: object

class PlaybookEntry(SQLModel, table=True):
    id: str            # pb_…
    created_at: datetime; updated_at: datetime | None
    type: PlaybookEntryType
    title: str
    triggers: list[TriggerCondition]  # ALL must match (AND) for the entry to fire
    action: PlaybookActionType
    magnitude: float = 0.0            # for boost/penalize: signed weight on fitness
    rationale: str
    evidence_refs: list[str] = []     # idea_/jdg_/fc_/mt_ ids that justify it
    confidence: float                 # 0–1; decays over time/disuse (see meta spec)
    status: Literal["active","retired","proposed"] = "proposed"
    times_fired: int = 0
    last_fired_at: datetime | None = None
```

A human-readable Markdown view is **rendered from** this table (`daedalus/meta/playbook.py::render_markdown`), never hand-edited.

## Weights  (prefix `w_`, append-only snapshots; Loop 2)

```python
class Weights(SQLModel, table=True):
    id: str            # w_…
    created_at: datetime
    # learned multipliers used by the aggregate-fitness function
    tier_weights: dict[str, float]      # {"T0":…, "T1":…, …}
    family_weights: dict[str, float]    # per JudgeFamily, for self-preference correction
    channel_weights: dict[str, float]   # per reward channel
    rationale: str                      # why this snapshot (which validation moved it)
    validation_metric: float            # held-out predictive score that justified promotion
    active: bool                        # exactly one row active at a time
    supersedes_id: str | None = None
```

## CostLedgerEntry  (prefix `cost_`, append-only)

Phase 0.5 logs cost **in memory / standard logging only**; **Phase 1 adds this table and wires the client to it** (the cost-logging dependency split). Every model call appends one row.

```python
class CostLedgerEntry(SQLModel, table=True):
    id: str            # cost_…
    created_at: datetime
    batch_id: str | None
    idea_id: str | None
    tier: Tier | None
    family: JudgeFamily
    model_id: str
    model_tier: ModelTier
    input_tokens: int; output_tokens: int
    cost_micro_usd: int
    purpose: str       # "generate" | "screen" | "evidence" | ... for spend attribution
```

## AuditEvent  (prefix `aud_`, append-only)

The tamper-evident spine of institutional memory; mirrored to Drive as Markdown.

```python
class AuditEvent(SQLModel, table=True):
    id: str            # aud_…
    created_at: datetime
    actor: str         # model id / "human:murtaza" / "system"
    action: str        # "idea.proposed" | "tier.passed" | "weights.promoted" | "playbook.fired" | "human.veto" …
    entity_type: str; entity_id: str
    summary: str
    detail: dict       # JSON
    prev_hash: str | None    # sha256 chain over (prev_hash + this row's canonical json) → tamper-evidence
    hash: str
```

## Batch / Run  (prefix `batch_`)

A single propose→evaluate cycle. The unit the orchestrator schedules; everything above carries `batch_id`.

```python
class Batch(SQLModel, table=True):
    id: str            # batch_…
    created_at: datetime
    label: str
    generation: int                 # monotonic across the run; used by archive/strategy-evolver
    config_snapshot: dict           # JSON — the resolved config used (reproducibility)
    weights_id: str                 # which Weights snapshot was active
    status: Literal["running","complete","aborted"] = "running"
    budget_cap_micro_usd: int | None = None
    spend_micro_usd: int = 0
    notes: str | None = None
```

## Relationships (quick map)

```
Batch 1─* IdeaCard 1─* Judgment        (T0–T3, + summary rows for T4/T5)
IdeaCard 1─* Forecast 1─? MicroTest    (micro-test resolves forecasts)
IdeaCard 1─? ArchiveEntry              (an idea may be the elite of a (cell,island))
Batch  1─* PreferencePair, MicroTest, CostLedgerEntry
PlaybookEntry *─* IdeaCard             (via trigger matching, not FK)
Weights, AuditEvent                    global, append-only
```

## Phase ownership

- **P1** creates `schema.py` (all models above) + storage + audit/ledger primitives + wires P0.5 cost logging into `CostLedgerEntry`.
- Later phases populate: P2 `IdeaCard`; P3 `Judgment`(T0); P4 `PreferencePair`; P5 `ArchiveEntry`; P6 `Judgment`(T1)+`Dossier`/`SubClaim`; P7 `Judgment`(T2); P8 `Forecast`; P9 `Weights`; P10 `PlaybookEntry`; P12 `MicroTest`.
