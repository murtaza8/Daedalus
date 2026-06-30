# spec/runtime — Orchestration, Config, Storage, Prompts

*Deep spec for `daedalus/orchestrator.py`, `daedalus/clients/`, `daedalus/storage/`, `daedalus/config.py`, `prompts/`, `scripts/drive_sync.py`. Read for **P0** (config/scaffold), **P0.5** (clients), **P1** (storage), **P14** (orchestrator/scheduling/budgets); reference for prompt conventions in any LLM phase.*

---

## 1. Model clients (P0.5)

One uniform async client over three families, organized by **breadth/depth tier** so callers ask for a *role*, not a vendor — this is what makes origin-neutrality and family-rotation cheap.

```python
class ChatRequest(BaseModel):
    messages: list[Message]; tier: ModelTier; family: JudgeFamily
    temperature: float = 0.7; max_tokens: int = 2048
    response_schema: type[BaseModel] | None = None   # structured output where supported
    seed: int | None = None
    purpose: str = "general"                          # for cost attribution

class ChatResult(BaseModel):
    text: str; parsed: BaseModel | None
    family: JudgeFamily; model_id: str; model_tier: ModelTier
    input_tokens: int; output_tokens: int; cost_micro_usd: int
    latency_ms: int

class ModelClient(Protocol):
    async def chat(self, req: ChatRequest) -> ChatResult: ...

class Router:                      # picks concrete model_id from (family, tier) via config map
    def model_id(self, family: JudgeFamily, tier: ModelTier) -> str: ...
    async def chat(self, req: ChatRequest) -> ChatResult: ...   # dispatches + retries + cost-logs
```

- **Provider SDKs:** `anthropic`, `openai`, `google-genai`. Each wrapped behind `ModelClient`; the `Router` maps `(family, tier) → model_id` from config.
- **Model IDs:** resolved from config, **verified at build time** — examples (Claude): depth `claude-opus-4-8`, mid `claude-sonnet-4-6`, breadth `claude-haiku-4-5-20251001`. **Before writing the Anthropic client, confirm IDs/API via the `claude-api` skill**; check current OpenAI/Google IDs too. Never hardcode IDs in client code — they live in config so they're swappable.
- **Retries:** `tenacity` — exponential backoff + jitter on 429/5xx/timeout; cap attempts (config); distinguish retryable from fatal (e.g. 400 bad-request is fatal).
- **Cost logging:** compute `cost_micro_usd` from token counts × per-model price (price table in config). **P0.5: log in memory / via standard `logging` only** (no DB dependency — the deliberate split). **P1: the Router appends a `CostLedgerEntry`** per call. Keep the cost-calc function pure and unit-tested so the P1 wiring is trivial.
- **Structured output:** prefer native JSON/schema modes; fall back to "return JSON matching this schema" + a parse-and-repair-once step.
- **Smoke test (P0.5):** one prompt round-trips through each family at each available tier; tokens and cost computed; retry path exercised with a simulated 429.

## 2. Concurrency model (asyncio)

- **Single event loop**, `asyncio.gather` for fan-out (e.g. breadth generation across families; pairwise comparisons in a Swiss round).
- **Per-provider semaphores** to respect rate limits: `Semaphore(config.concurrency[family])`. Every `Router.chat` acquires its family's semaphore.
- **Global concurrency cap** to bound burst spend.
- **No threads for I/O**; CPU-bound bits (embeddings clustering) may use a small `ThreadPoolExecutor` via `run_in_executor`.
- **Determinism:** thread a `seed` through generation and comparison sampling so a batch is reproducible given `config_snapshot` + `seed`.

## 3. Batch/run lifecycle (P14 orchestrator)

A `Batch` (`specs/schema.md`) is the scheduled unit. Lifecycle:

```
create Batch (snapshot config + active Weights)
  → generate (Loop 0: seed/operators → schema-valid IdeaCards)
  → ethics pre-screen (governance)  → FLAGGED routed to humans
  → cascade per idea: T0 → [T1 → T2 → T3] for survivors → shortlist
  → T4 human gate (async, out-of-band; batch may checkpoint & wait)
  → T5 micro-test for preferred (human-executed)
  → resolutions → ledger → Loop 2 (reweight / playbook / taste / strategy)
  → archive update (P5+) → mark Batch complete
```

- **Checkpoint/resume:** state lives in the DB, not memory; the orchestrator is restartable. Each idea's furthest-resolved tier is queryable, so a resumed batch skips completed work (**idempotency:** tier evaluations are keyed by (idea_id, tier, attempt); re-running a completed tier is a no-op unless forced).
- **Human-in-the-loop tiers (T4/T5)** are asynchronous: the batch reaches a gate, persists, and continues when human input arrives (Streamlit/Sheet write or a resume command). The machine never blocks a thread waiting on a human.
- **Scheduling:** P14 supports a single batch and back-to-back generations; cron/daemon is out of sprint scope (could be a later phase).

## 4. Budgets & spend telemetry (P14, primitives P1)

- **Caps:** `Batch.budget_cap_micro_usd` and a global daily cap (config). Before each call the orchestrator checks projected spend; on breach it **stops scheduling new work, finishes in-flight, and marks the batch `aborted` with a clear reason** (never silently drops results).
- **Telemetry:** `spend_micro_usd` updated per batch from `CostLedgerEntry`; a `scripts/spend_report.py` (or orchestrator summary) breaks spend down by tier/family/purpose.
- The **autonomous-run spend cap is an open founder decision** — config exposes the knob; the default is conservative until founders set it.

## 5. Configuration (P0)

`daedalus/config.py` — a typed `Settings` (pydantic-settings) loaded from env + a `config.toml`; secrets only from env (`.env`, gitignored).

Keys (representative):
```
[models]                          # (family, tier) -> model_id
anthropic.depth = "claude-opus-4-8"
anthropic.mid   = "claude-sonnet-4-6"
anthropic.breadth = "claude-haiku-4-5-20251001"
openai.*  = ...    google.* = ...                 # verify IDs at build time
[prices]  <model_id> = {input_per_mtok=…, output_per_mtok=…}   # for cost calc
[concurrency]  anthropic=4  openai=4  google=4  global=12
[evaluation]  t0_survivor_frac=0.10  elo_k=32  elo_start=1200  swiss_rounds_extra=2
              t1_min_evidence=3  forecast_cutoff=…
[archive]     islands=4  migrate_every=5  migrants=2  dedup_cosine=0.85
[meta]        reweight_max_step=0.10  weight_floor=0.05  ece_bins=10
[budget]      batch_cap_usd=…  daily_cap_usd=…
[features]    enable_archive=false enable_t1=false … enable_meta=false   # per-phase flags
```

- **Per-phase feature flags** let later capabilities ship dark and turn on when their phase lands — the walking skeleton (P4) runs with most flags off.
- `.env.example` (committed) documents required keys **without values**: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GOOGLE_API_KEY`, optional `GOOGLE_DRIVE_*`. Real `.env` is gitignored (never commit secrets — Constitution §11).

## 6. Storage (P1)

- **SQLModel over SQLite** for the sprint; models kept Postgres-compatible (no SQLite-only types; JSON columns work on both). `daedalus/storage/db.py` owns the engine + session factory; callers use a `with session_scope() as s:` context.
- **Repository write seams** (`daedalus/storage/repos.py`): each append-only table exposes a single writer, surfaced uniformly as `Ledger.log(record) -> None` (the MASTER_PLAN §6 seam) — used for `Judgment`/`Forecast`/`PreferencePair`/`MicroTest`/`CostLedgerEntry`/`Weights`. The audit table's writer is `audit.emit(actor, action, entity, detail) -> AuditEvent`, which computes the hash chain. State tables (`ArchiveEntry`, `IdeaCard`, `Batch`) expose ordinary upsert repos.
- **Append-only enforcement** for ledger/audit tables at the repository layer (no update/delete methods exposed).
- **Audit hash chain:** `AuditEvent.hash = sha256(prev_hash + canonical_json(row))`; a `verify_chain()` checks integrity. Tamper-evidence for institutional memory.
- **Migrations:** forward-only functions under `daedalus/storage/migrations/`, tracked by a `schema_version` row; run on startup if behind.
- **Snapshots:** `data/snapshots/` holds archive/ledger exports per generation for reproducibility and rollback.

## 7. Prompt management (`prompts/`, used from P2 on)

Prompts are **versioned templates referenced by id** — code never inlines large prompts, and versioning is what lets Loop 2 evolve them safely.

- **Path:** `prompts/<area>/<name>.vN.md` (areas: `generators/`, `evaluation/`, `meta/`). Example: `prompts/generators/seed.v1.md`.
- **Front-matter** (YAML) per template:
  ```yaml
  id: generators.seed          # stable id code references
  version: 1
  model_tier: breadth          # intended tier
  inputs: [problem_frame, n]   # named template variables
  owner: claude
  notes: problem-first ideation
  ```
- **Loader:** `daedalus/prompts.py::get(id, version="latest") -> PromptTemplate`; render with typed inputs (missing/extra input ⇒ error).
- **Evolution (Loop 2 / P13):** a new version is a **new file** (`…v2.md`); promotion flips which version is "latest" via config/registry after the held-out gate; old versions are retained (never overwritten — Constitution §9). Every `IdeaCard.provenance.prompt_id` records exactly which template+version produced it, for full traceability.

## 8. Drive sync (`scripts/drive_sync.py`, P4)

Renders human-readable artifacts (shortlists, dossiers, the playbook Markdown, batch summaries) to Markdown and mirrors them to Google Drive — the canonical human repository (Constitution §9; GitHub stays code-only). Idempotent (re-render overwrites the generated mirror, not source-of-truth DB). Auth via env (never committed); degrade gracefully (write to `data/drive_outbox/` if Drive is unreachable).

## 9. Tests

- **P0:** `pip install -e .` succeeds; `import daedalus` works; `Settings` loads from a sample env; module skeleton importable.
- **P0.5:** round-trip per family/tier; cost calc correct on known token counts; retry on simulated 429; **no DB import** in the client (the split is real).
- **P1:** every model round-trips through storage; append-only enforced; audit chain verifies; cost logging now lands in `CostLedgerEntry`.
- **P14:** end-to-end batch runs, checkpoints, resumes; budget cap aborts cleanly; spend report reconciles with `CostLedgerEntry` totals.
