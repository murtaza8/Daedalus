# DAEDALUS-Lite — Prompt Library

Versioned, **model-neutral** role prompts for the weekly cycle. See [`MASTER_PLAN_LITE.md`](../../MASTER_PLAN_LITE.md) §4 and the human guide [`MASTER_PLAN_LITE_EXPLAINED.html`](../../MASTER_PLAN_LITE_EXPLAINED.html).

## How to use these (3 steps)

1. **Upload to Drive** — copy each `*.v1.md` into Google Docs under `01_Prompts/` on the shared Drive (or run [`lite/DRIVE_SETUP_AGENT_PROMPT.md`](../DRIVE_SETUP_AGENT_PROMPT.md) to do this automatically).
2. **Wire a Gem/Project** — create a Seed, Screen, Killer, or Forecast role in your AI; paste the Doc content as instructions. Add: *"Always read `00_Context/` and the current cycle's `Cycle_Brief` from Drive."*
3. **Run on schedule** — see the **When** column below; match the day in the weekly schedule.

**Repo → Drive:** edit prompts here in git (bump `v1` → `v2` when improving). Drive copies are what AIs read at runtime. Record active versions in the Sheet `Config` tab.

**This folder is the bounded-RSI surface** (Icarus rule): only prompts may evolve autonomously; never overwrite — add a new version file.

## Prompt index

| File | When | Stage | Run by | Founder-facing? |
|---|---|---|---|---|
| `00_house_format.v1.md` | Reference | — | All generators | Yes (read) |
| `10_seed.v1.md` | Monday | 0 Seed | All 3 AI families | Yes |
| `11_variation_operators.v1.md` | Monday (cycle 2+) | 0 Variation | All 3 families | Yes |
| `20_blind_normalize.v1.md` | Tuesday | 1 Blind | Apps Script / Gemini | **Script only** |
| `21_ethics_screen.v1.md` | Tuesday | 1 Blind | Apps Script / Gemini | **Script only** |
| `30_pairwise_screen.v1.md` | Tuesday | 1 Screen (T0) | All 3 families | Yes |
| `40_evidence_dossier.v1.md` | Wednesday | 2 Ground (T1) | Owner founder | Yes |
| `50_redteam.v1.md` | Wednesday | 2 Red-team (T2) | Different family | Yes |
| `60_forecast.v1.md` | Thursday AM | 3 Forecast (T3) | Owner founder | Yes |
| `70_preference_note_guide.v1.md` | Thursday PM | 4 Preference | Humans (before Form) | Yes |
| `80_playbook_extract.v1.md` | Friday | 6 Remember | Driver AI + approve | Yes |
| `90_cycle_brief.v1.md` | Monday first | 0 Frame | Driver AI | Yes |

## Conventions

- Output the exact structure each prompt specifies (Apps Script parses IdeaCards mechanically).
- No evidence → prefix `ASSUMPTION:` — never present guesses as fact.
- When judging: origin-neutral — never reveal or infer which model authored a card.
