# spec/generators — Loop 0: Propose (generators, variation, QD archive)

*Deep spec for `daedalus/generators/` and `daedalus/archive/`. Read for **Phase 2** (generators) and **Phase 5** (QD archive + variation operators). Entities: `IdeaCard`, `NicheDescriptor`, `ArchiveEntry`, `Provenance` — see `specs/schema.md`.*

Loop 0's job: keep the pipeline fed with a **diverse, high-potential** stream of `IdeaCard`s — diverse so the evaluator can't collapse onto one slop attractor (the anti-Goodhart structural mechanism), high-potential because depth models refine what breadth models scatter.

## 1. Generator protocol (the seam)

Every generator implements one interface so the orchestrator treats them uniformly and Loop 2 can swap their prompts:

```python
class Generator(Protocol):
    name: str
    async def propose(self, ctx: GenContext) -> list[IdeaCard]: ...

class GenContext(BaseModel):
    batch_id: str
    n: int                                  # how many cards to aim for
    model_tier: ModelTier                   # breadth | depth
    family: JudgeFamily                     # which family to call (neutrality: rotate across families)
    prompt_id: str                          # versioned template id (Loop 2 evolves this)
    target_niches: list[NicheDescriptor] = []   # for niche-directed mutation/seeding (P5)
    parents: list[IdeaCard] = []            # for crossover/mutation
    avoid_hashes: set[str] = set()          # dedup against existing content_hash
```

`propose()` returns **schema-valid** cards (it calls the validator; malformed cards are repaired-once-then-dropped). Provenance is filled in by the generator. The orchestrator, not the generator, assigns final `id`/`batch_id` and runs the ethics screen.

Generators in scope:
- **P2:** `SeedGenerator` (problem-first ideation).
- **P5:** `MutationOperator`, `CrossoverOperator`, `AbstractionJumpOperator`.

## 2. Problem-first seeding (`SeedGenerator`, P2)

The Constitution is explicit: **begin from important problems and existing spending, then derive solutions** — not from "here's an AI, what can it do." Procedure:

1. **Sample a problem frame** from a rotating set (keeps batches diverse): expensive/slow/error-prone/expertise-dependent workflows; tasks with costly poor workarounds; neglected markets where global tools fit local language/regulation poorly; capabilities reliable-now-but-underused; near-term (3–6mo) capability unlocks. (Mirrors Context Pack §7 "look especially for".)
2. **Draft (breadth tier, high temperature):** ask the model for *problems first* — painful job, who has it, current workaround, evidence of spend — separated from any solution. Generate volume.
3. **Derive solutions:** for each kept problem, propose 1–2 solutions that become candidate `IdeaCard`s, filling all 12 fields.
4. **Self-tag niche** (see §5) and compute `content_hash`.
5. **Constraint pass:** drop pure "AI wrappers" with no buyer/workaround/economic benefit (the Context Pack's explicit anti-slop instruction); these would die at T0 anyway but cheaper to never emit.

**Ensemble orchestration (breadth → depth):**
- Breadth tier across **all three families** in parallel (`asyncio.gather`), temperature ≈ 0.9–1.1, large `n`. Rotating family assignment keeps origin neutrality and avoids one family's stylistic monoculture.
- **Dedup/cluster:** embed concepts (cheap embedding model) → cluster by cosine ≥ τ (default 0.85); keep the best-articulated card per cluster (or merge complementary ones — Constitution §8 step 5 "combine complementary").
- **Depth refine:** pass the top-k surviving clusters to a depth model (temperature ≈ 0.4) to tighten the 12 fields, sharpen `smallest_test` and `kill_conditions`, and stress `why_now`/`platform_substitution`.
- Record full `Provenance` (family, model, tier, operator, prompt_id, seed) on every card — **then blind it before judging.**

P2 ships without the archive (it doesn't exist until P5): P2's ensemble just produces a batch of diverse, valid, deduped cards. P5 wires archive sampling into `GenContext.parents`/`target_niches`.

## 3. Variation operators (P5)

Each is a `Generator` that draws `parents` from the archive (§6) and returns new cards with `parent_ids` set.

- **`MutationOperator`** — take one elite; perturb **exactly one** niche dimension or one core field (e.g. change `buyer_type` enterprise→SMB, or push `capability_horizon` now→3mo and re-justify `why_now`). Goal: explore the neighborhood of a working idea, fill an adjacent empty cell.
- **`CrossoverOperator`** — take two elites from **different cells** with complementary strengths (e.g. one with a strong buyer, one with strong AI-leverage); synthesize a child combining them. This is the engine of the North Star "common threads" — recombination across niches.
- **`AbstractionJumpOperator`** — take an elite; ask "what is the *general* job here?", then re-instantiate that job in a **distant** industry/geography. Goal: escape local optima, reach unoccupied regions of the niche map.

All three run on depth tier (recombination is a refinement task), rotate families, and self-tag the child's niche.

## 4. Selection of parents & operator mix

Per generation (P5+), the orchestrator builds a generation budget, e.g. default split: 40% fresh seed, 30% mutation, 20% crossover, 10% abstraction-jump (tunable in config; Loop 2 may reweight via strategy evolution, bounded). Parents are sampled from the archive to **bias toward under-explored cells** (curiosity), not just top fitness — that's what preserves diversity.

## 5. Niche-descriptor computation (keep tagger ⇄ archive in sync)

`NicheDescriptor` (six dims, `specs/schema.md`) is computed by a **hybrid tagger** `daedalus/generators/niche.py::tag(idea) -> NicheDescriptor`:
- **Rule-first** where determinable from structured hints (capital_tier from `economics.initial_cash_usd`; geography from explicit market mentions).
- **LLM-tag** the rest (output_form, buyer_type, industry) with a constrained prompt that must return one value from the controlled list — never free text for closed dims.

**Bin / controlled-list definitions (authoritative; the archive imports these):**
- `geography`: `{pakistan, international, both}`
- `output_form`: the 9 values in `specs/schema.md`
- `buyer_type`: `{smb, enterprise, prosumer, consumer, government, developer}`
- `capability_horizon`: `{now, three_months, six_months}`
- `capital_tier`: `{under_5k, 5k_25k, 25k_100k}` from `initial_cash_usd` thresholds (<5_000 / <25_000 / ≤100_000)
- `industry`: a **controlled list of ~16** buckets defined in `daedalus/generators/niche.py::INDUSTRIES` (e.g. media_publishing, legal, healthcare, education, govtech, fintech, ecommerce_retail, logistics, real_estate, agriculture, manufacturing, professional_services, software_dev, creative_media, customer_support, research). Free-text industry is normalized to the nearest bucket at tag time.

Total cells = 3 × 9 × 6 × 3 × 16 × 3 = **23,328** possible cells (sparse in practice). That's the granularity of the "polychromatic range."

## 6. QD archive — MAP-Elites + islands (P5)

State table `ArchiveEntry` (`specs/schema.md`). The archive keeps **the best idea per (cell, island)**, not a global top-k — so a brilliant fintech idea never crowds out the best agritech idea.

```python
class Archive:
    M: int                      # number of islands (default 4)
    migrate_every: int          # generations between migrations (default 5)
    migrants: int               # top-e elites exchanged per migration (default 2)

    def add(self, idea: IdeaCard, fitness: float, island: int, generation: int) -> bool:
        key = idea.niche.cell_key()
        cur = self.get(key, island)
        if cur is None or fitness > cur.fitness:
            self.upsert(ArchiveEntry(cell_key=str(key), island=island,
                                     idea_id=idea.id, fitness=fitness,
                                     generation=generation, updated_at=now()))
            self.audit("archive.elite_set", idea.id, {"cell": key, "island": island})
            return True            # newly occupied or improved
        return False

    def sample(self, strategy: str, k: int, island: int | None = None) -> list[IdeaCard]:
        # strategies:
        #   "curiosity"  -> bias toward sparsely populated neighborhoods (diversity pressure)
        #   "elite"      -> highest-fitness occupants (exploitation)
        #   "uniform"    -> uniform over occupied cells
        ...

    def migrate(self, generation: int) -> None:
        # every `migrate_every` gens: copy top-`migrants` elites between islands so good
        # building blocks spread without homogenizing all islands at once.
        ...

    def coverage(self) -> float:
        # occupied_cells / reachable_cells  -> the QD coverage metric (verification §anti-slop)
        ...
```

**Island model:** M semi-independent populations evolve in parallel; periodic migration spreads strong building blocks while preserving divergence (prevents the whole archive collapsing to one style — the FunSearch lesson). Islands are just an `island` int on `ArchiveEntry`; operators sample within an island, migration crosses them.

**Fitness fed to `add()`** is the aggregate scalar from the evaluation cascade (`specs/evaluation.md` §aggregate-fitness), computed after an idea has run as far down the cascade as the batch took it. Pre-cascade (P2-only) there is no fitness yet, so P2 does not populate the archive; P5 onward does, after T0+ scores exist.

## 7. Tests (per phase)

- **P2:** generate N cards → all schema-valid; conceptual diversity above a threshold (≥ X distinct clusters); no card is a bare wrapper (heuristic check); provenance present and complete.
- **P5:** `add()` keeps the higher-fitness occupant per cell; coverage rises across generations on a synthetic stream; lineage (`parent_ids`) tracked; migration moves elites between islands; each operator changes the intended dimension and nothing else (mutation), or sets two `parent_ids` (crossover).

## 8. Interaction with Loop 2

Prompts for every generator live in `prompts/generators/*.vN.md` (see `specs/runtime.md`). The strategy evolver (P13) may propose improved generator prompts; they are adopted only if they beat a held-out objective (commit-or-rollback). Operator-mix weights (§4) are config and may be reweighted (bounded). Orchestration code is **not** self-modified (the Icarus rule).
