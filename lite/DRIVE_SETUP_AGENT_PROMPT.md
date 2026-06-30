# DAEDALUS-Lite — Drive Workspace Setup (Agent Prompt)

**Copy everything below the line into a coding agent with Google Drive create/update access** (Claude + Workspace MCP, Gemini in Drive, or ChatGPT with the Drive connector). Attach the files in `lite/prompts/*.v1.md` from the repo, or give the agent read access to the repo path.

---

## VARIABLES — fill in before running

```
PARENT_FOLDER: My Drive root
  # Or a folder ID / path where "Overhang Labs — DAEDALUS-Lite" should be created

SHARE_WITH_EDITORS:
  - abbas@example.com
  - murtaza@example.com
  - muji@example.com

REPO_PROMPTS: attached lite/prompts/*.v1.md files (or local path if agent can read files)

CONSTITUTION_SOURCE: skip
  # Or paths to initialcontext/ docs to upload into 00_Context/
```

---

## YOUR TASK

You are setting up the **DAEDALUS-Lite** workspace on Google Drive for Overhang Labs — a manual, weekly startup-idea engine. Create the full folder tree, the database Sheet, prompt Docs, and a setup checklist. **Do not write Apps Script code or store API keys.**

### Rules

1. **Idempotent:** If a folder or file already exists with the expected name, skip creation and note it in the checklist.
2. **Exact names:** Tab names, column headers, and folder names must match this spec — a future Apps Script depends on them.
3. **No secrets:** Never put API keys, tokens, or passwords in Drive or the Sheet.
4. **Out of scope:** Apps Script implementation, NotebookLM notebooks, AI Gems/Projects, WhatsApp webhooks — list these as human follow-ups in the checklist.

---

### Phase 1 — Folder tree

Create this structure under `PARENT_FOLDER`:

```
Overhang Labs — DAEDALUS-Lite/
├── 00_Context/
├── 01_Prompts/
├── 02_Idea_Ledger          (Google Sheet — create in Phase 2)
├── 03_Cycles/
│   └── cycle01/
│       ├── raw_ideas/
│       ├── dossiers/
│       └── redteams/
├── 04_Playbook             (Google Doc placeholder)
└── 05_Backtest/
```

---

### Phase 2 — Idea Ledger (Google Sheet)

Create **`02_Idea_Ledger`** in the root folder. Add **10 tabs** with **row 1 = exact headers** (comma-separated below). Leave rows 2+ empty except Config and Niche_Map (Phases 3–4).

**Tab: Ideas**
```
id, cycle, anon_id, status, content_hash, name, concept, target_user, economic_buyer, problem, current_workaround, problem_evidence, solution, capability_required, capability_horizon, why_now, entry_advantage, gtm_first_five, smallest_test, risk_technical, risk_commercial, risk_distributional, risk_legal, risk_ethical, risk_competitive, risk_platform_substitution, assumptions, confidence, kill_conditions, niche_geography, niche_output_form, niche_buyer_type, niche_industry, niche_capital_tier, provenance_family, elo, fitness, divergence_flag, sensitive_flags
```

**Tab: Niche_Map**
```
cell_key, geography, output_form, buyer_type, industry, capital_tier, elite_idea_id, elite_fitness, occupied_cycle, updated_at
```

**Tab: Judgments**
```
id, cycle, idea_id, tier, judge_founder, judge_family, blinded, score, passed, rationale, payload_json, created_at, supersedes_id
```

**Tab: Forecasts**
```
id, cycle, idea_id, claim, probability, horizon, resolution_criteria, resolve_by, status, outcome, brier, resolved_by, created_at
```

**Tab: Preferences**
```
id, cycle, founder, idea_a, idea_b, winner, margin, note, reasons, created_at
```

**Tab: MicroTests**
```
id, cycle, idea_id, type, hypothesis, success_metric, kill_threshold, fronted_by, status, result_value, passed, resolves_forecast_ids, started_at, resolved_at
```

**Tab: Playbook**
```
id, type, title, triggers_json, action, magnitude, rationale, evidence_refs, confidence, status, times_fired, last_fired_at, created_at
```

**Tab: Calibration**
```
cycle, elo_pref_spearman, pref_pairwise_agreement, coverage, coverage_delta, mean_brier_resolved, slop_flag_count, n_ideas, n_survivors, notes, created_at
```

**Tab: Audit**
```
id, actor, action, entity_type, entity_id, summary, detail_json, created_at
```

**Tab: Config** — two columns: `key` | `value`

---

### Phase 3 — Config seed rows

Add these rows to the **Config** tab (after creating folders in Phase 1, fill in folder IDs):

| key | value |
|-----|-------|
| prompt_versions | `{"00_house_format":"v1","10_seed":"v1","11_variation_operators":"v1","20_blind_normalize":"v1","21_ethics_screen":"v1","30_pairwise_screen":"v1","40_evidence_dossier":"v1","50_redteam":"v1","60_forecast":"v1","70_preference_note_guide":"v1","80_playbook_extract":"v1","90_cycle_brief":"v1"}` |
| niche_dims_active | `industry,buyer_type,capability_horizon` |
| t0_survivor_frac | `0.5` |
| swiss_rounds | `4` |
| form_pairs_max | `6` |
| current_cycle | `1` |
| channel_weights | `{"problem":0.25,"evidence":0.25,"distinctiveness":0.25,"testability":0.25}` |
| drive_root_folder_id | *(ID of Overhang Labs — DAEDALUS-Lite folder)* |
| cycle01_folder_id | *(ID of 03_Cycles/cycle01 folder)* |
| raw_ideas_folder_id | *(ID of cycle01/raw_ideas folder)* |

---

### Phase 4 — Niche_Map starter grid

Populate **~24 empty cells** — one row each — covering a spread of `industry` × `buyer_type` (use `geography=both`, `output_form=software`, `capital_tier=under_5k` unless varied). Leave `elite_idea_id`, `elite_fitness`, `occupied_cycle`, `updated_at` blank.

**Industries (pick a diverse subset):** media_publishing, legal, healthcare, education, govtech, fintech, ecommerce_retail, logistics, agriculture, manufacturing, professional_services, software_dev, creative_media, customer_support, research

**Buyer types:** smb, enterprise, prosumer, consumer, government, developer

**cell_key format:** `{geography}|{output_form}|{buyer_type}|{industry}|{capital_tier}`

---

### Phase 5 — Prompt Docs (`01_Prompts/`)

For each attached `lite/prompts/*.v1.md` file, create a **Google Doc** in `01_Prompts/` with the same basename (e.g. `10_seed.v1` → Doc title `10_seed.v1`). Body = full markdown content of the file.

Expected files:
- 00_house_format.v1
- 10_seed.v1
- 11_variation_operators.v1
- 20_blind_normalize.v1
- 21_ethics_screen.v1
- 30_pairwise_screen.v1
- 40_evidence_dossier.v1
- 50_redteam.v1
- 60_forecast.v1
- 70_preference_note_guide.v1
- 80_playbook_extract.v1
- 90_cycle_brief.v1

---

### Phase 6 — Context Docs (`00_Context/`)

1. **`House_IdeaCard_Format`** — create from `00_house_format.v1.md` content (same as prompt; this is the canonical reference for generators).

2. **`Constitution`** — if `CONSTITUTION_SOURCE` provided, upload content; else create a placeholder Doc:
   > Upload from repo: `initialcontext/Overhang Labs Constitution — Draft 0.2.md`

3. **`Context_Pack`** — same pattern:
   > Upload from repo: `initialcontext/Overhang Labs — Model-Neutral Context Pack — Draft 0.2.md`

4. **`Standing_Instructions`** — same pattern:
   > Upload from repo: `initialcontext/Overhang Labs — Standing Instructions for AI Systems — Draft 0.2.md`

---

### Phase 7 — Placeholder Playbook Doc

Create **`04_Playbook`** (Google Doc) with body:

```
This document is RENDERED from the Playbook tab on 02_Idea_Ledger.
Do not edit this file by hand — the Apps Script updates it from Sheet rows.
```

---

### Phase 8 — Share & checklist

1. Share the root folder **`Overhang Labs — DAEDALUS-Lite`** with every email in `SHARE_WITH_EDITORS` as **Editor**.

2. Create **`00_SETUP_CHECKLIST`** (Google Doc) in the root folder:

```markdown
# DAEDALUS-Lite Setup Checklist

## Created by agent
- [ ] Root folder: [link]
- [ ] 02_Idea_Ledger (10 tabs, headers verified): [link]
- [ ] 01_Prompts (12 prompt Docs): [link to folder]
- [ ] 00_Context (House format + governance placeholders): [link]
- [ ] 03_Cycles/cycle01/raw_ideas, dossiers, redteams: [links]
- [ ] Config tab seeded (folder IDs filled in)
- [ ] Niche_Map starter grid (~24 cells)
- [ ] Shared with all founders (editor)

## Still needed (humans)
- [ ] Upload Constitution + Context Pack from initialcontext/ (if not done)
- [ ] Each founder: enable AI → Drive write; verify with a test Doc
- [ ] Each founder: create Gems/Projects for Seed, Screen, Killer, Forecast (paste prompt Docs)
- [ ] Muji: implement Apps Script per lite/APPS_SCRIPT_SPEC.md (bound to Sheet)
- [ ] All: create NotebookLM cycle notebook + Backtest notebook
- [ ] Run Cycle 0 dry run (6 ideas end-to-end) before first real Monday

## Quick reference
- Human guide: MASTER_PLAN_LITE_EXPLAINED.html (in repo)
- Weekly spec: MASTER_PLAN_LITE.md
- Script spec: lite/APPS_SCRIPT_SPEC.md
```

---

### Phase 9 — Report back

Reply with:
1. Link to root folder
2. Link to `02_Idea_Ledger`
3. Link to `00_SETUP_CHECKLIST`
4. Any skipped existing assets
5. Confirmation that Config `drive_root_folder_id`, `cycle01_folder_id`, and `raw_ideas_folder_id` are set

**Done.** Do not start Cycle 1 or generate ideas — setup only.
