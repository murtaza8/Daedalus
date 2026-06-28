# DAEDALUS-Lite — Prompt Library (`01_Prompts/`)

The versioned, **model-neutral** role prompts that drive the weekly cycle (see `MASTER_PLAN_LITE.md` §4). Each pastes into any AI (Gemini Gem, Claude Project, ChatGPT Project/Custom GPT) and assumes the AI has read the shared Drive's `00_Context/` (Constitution, Context Pack, `House_IdeaCard_Format`).

**This folder is the bounded-RSI surface** (the Icarus rule): prompts may evolve as founders see what works; nothing else self-modifies. Evolve by **bumping the version** (`...v1.md` → `...v2.md`), never overwriting — the `Config` tab records which version each cycle used.

| File | Role | Stage (cycle) | Run by |
|---|---|---|---|
| `00_house_format.v1.md` | The 12-field IdeaCard contract every model must emit | reference | all |
| `10_seed.v1.md` | Problem-first ideation from the Cycle Brief | 0 Seed | all 3 families |
| `11_variation_operators.v1.md` | Mutation / crossover / abstraction-jump on prior elites | 0 Seed (cycle 2+) | all 3 families |
| `20_blind_normalize.v1.md` | Strip provenance + rewrite to one house voice | 1 Blind | script/Gemini |
| `21_ethics_screen.v1.md` | Hard-exclude + sensitive-category flag | 1 Blind | script/Gemini |
| `30_pairwise_screen.v1.md` | Blinded A vs B on Constitution criteria | 1 Screen (T0) | all 3 families |
| `40_evidence_dossier.v1.md` | Deep-research dossier + verifiable sub-claims | 2 Ground (T1) | owner founder |
| `50_redteam.v1.md` | Killer → advocate rebuttal → adjudication | 2 Red-team (T2) | different family |
| `60_forecast.v1.md` | Decompose into resolvable forecasts | 3 Forecast (T3) | owner founder |
| `70_preference_note_guide.v1.md` | How founders write consistent T4 notes | 4 Preference | the humans |
| `80_playbook_extract.v1.md` | Propose typed heuristics from the cycle | 6 Remember | driver AI |
| `90_cycle_brief.v1.md` | Compose next cycle's brief from state | 0 Frame | driver AI |

**Conventions for all prompts.** Output the exact structure each prompt specifies, nothing else (so the Apps Script can parse it). When a field has no evidence, write `ASSUMPTION:` before it — never present a guess as fact (Constitution §6.3). Respect origin neutrality: never reveal or infer which model authored a card you are judging.
