# Claude — Full DAEDALUS-Lite Setup for IdeaEngine

**Copy everything below the line into Claude with Google Drive write access (Workspace MCP).**  
Attach all files from `lite/prompts/*.v1.md` and `initialcontext/*.md` if you have repo access.

---

## VARIABLES (already filled in)

```
PARENT_FOLDER_ID: 1vXZOCiecWTiSmjnE9_RFHr1yplv8VVc4
PARENT_FOLDER_NAME: IdeaEngine
ROOT_FOLDER_NAME: DAEDALUS-Lite
SHARE_WITH_EDITORS:
  - (add founder emails when known — ask user if missing)

REPO_PROMPTS: lite/prompts/*.v1.md (attach or read from repo)
CONSTITUTION_SOURCE: initialcontext/*.md (attach if available)
GEMINI_API_KEY: NOT IN DRIVE — user adds to Script Properties manually after deploy
```

Create everything **inside** the existing Drive folder `IdeaEngine` (`1vXZOCiecWTiSmjnE9_RFHr1yplv8VVc4`) as a subfolder **`DAEDALUS-Lite`**, unless the user asks you to use the IdeaEngine root directly.

---

## YOUR MISSION

Set up the complete DAEDALUS-Lite workspace: Drive scaffold, Google Sheet database, prompt library, **container-bound Apps Script project** (all `.gs` source files), and a human-readable **`00_HOW_TO_USE`** guide with a daily schedule diagram.

When finished, write **`00_SETUP_REPORT`** listing every created asset with links and what the humans must still do (API key, Gems, Cycle 0).

---

## PART A — DRIVE SCAFFOLD

### A1. Folder tree

Under `IdeaEngine/DAEDALUS-Lite/`:

```
DAEDALUS-Lite/
├── 00_Context/
├── 00_HOW_TO_USE          (Google Doc — you write this in Part D)
├── 00_SETUP_REPORT        (Google Doc — fill at end)
├── 00_SETUP_CHECKLIST
├── 01_Prompts/
├── 02_Idea_Ledger         (Google Sheet)
├── 03_Cycles/
│   └── cycle01/
│       ├── raw_ideas/
│       ├── dossiers/
│       └── redteams/
├── 04_Playbook            (placeholder Doc)
├── 05_Backtest/
└── 06_Apps_Script_Source/ (backup .gs files on Drive — always create this)
```

### A2. Sheet `02_Idea_Ledger` — 10 tabs, row 1 = exact headers

**Ideas:**  
`id, cycle, anon_id, status, content_hash, name, concept, target_user, economic_buyer, problem, current_workaround, problem_evidence, solution, capability_required, capability_horizon, why_now, entry_advantage, gtm_first_five, smallest_test, risk_technical, risk_commercial, risk_distributional, risk_legal, risk_ethical, risk_competitive, risk_platform_substitution, assumptions, confidence, kill_conditions, niche_geography, niche_output_form, niche_buyer_type, niche_industry, niche_capital_tier, provenance_family, elo, fitness, divergence_flag, sensitive_flags`

**Niche_Map:**  
`cell_key, geography, output_form, buyer_type, industry, capital_tier, elite_idea_id, elite_fitness, occupied_cycle, updated_at`

**Judgments:**  
`id, cycle, idea_id, tier, judge_founder, judge_family, blinded, score, passed, rationale, payload_json, created_at, supersedes_id`

**Forecasts:**  
`id, cycle, idea_id, claim, probability, horizon, resolution_criteria, resolve_by, status, outcome, brier, resolved_by, created_at`

**Preferences:**  
`id, cycle, founder, idea_a, idea_b, winner, margin, note, reasons, created_at`

**MicroTests:**  
`id, cycle, idea_id, type, hypothesis, success_metric, kill_threshold, fronted_by, status, result_value, passed, resolves_forecast_ids, started_at, resolved_at`

**Playbook:**  
`id, type, title, triggers_json, action, magnitude, rationale, evidence_refs, confidence, status, times_fired, last_fired_at, created_at`

**Calibration:**  
`cycle, elo_pref_spearman, pref_pairwise_agreement, coverage, coverage_delta, mean_brier_resolved, slop_flag_count, n_ideas, n_survivors, notes, created_at`

**Audit:**  
`id, actor, action, entity_type, entity_id, summary, detail_json, created_at`

**Config:** columns `key` | `value`

### A3. Config seed rows

| key | value |
|-----|-------|
| prompt_versions | JSON map all prompts → v1 |
| niche_dims_active | industry,buyer_type,capability_horizon |
| t0_survivor_frac | 0.5 |
| swiss_rounds | 4 |
| form_pairs_max | 6 |
| current_cycle | 1 |
| channel_weights | {"problem":0.25,"evidence":0.25,"distinctiveness":0.25,"testability":0.25} |
| drive_root_folder_id | (ID of DAEDALUS-Lite folder) |
| cycle01_folder_id | (ID of cycle01) |
| raw_ideas_folder_id | (ID of raw_ideas) |
| parent_ideaengine_folder_id | 1vXZOCiecWTiSmjnE9_RFHr1yplv8VVc4 |

### A4. Niche_Map — ~24 starter rows (empty elites)

Spread across industry × buyer_type; `geography=both`, `output_form=software`, `capital_tier=under_5k`.  
`cell_key` = `{geography}|{output_form}|{buyer_type}|{industry}|{capital_tier}`

### A5. Prompt Docs in `01_Prompts/`

Create Google Docs from each `*.v1.md` in repo `lite/prompts/`.

### A6. Context Docs in `00_Context/`

- `House_IdeaCard_Format` — from `00_house_format.v1.md`
- `Constitution`, `Context_Pack`, `Standing_Instructions` — from `initialcontext/` or placeholders pointing to repo

---

## PART B — APPS SCRIPT (container-bound to `02_Idea_Ledger`)

Implement per `lite/APPS_SCRIPT_SPEC.md`. **Secrets never in code** — read `GEMINI_API_KEY` and optional `WHATSAPP_WEBHOOK_URL` from `PropertiesService.getScriptProperties()`.

### B1. How to deploy

1. Create the Sheet first.
2. **Preferred:** Use Google Apps Script API (or available Workspace tools) to create a **container-bound** project on `02_Idea_Ledger` and push all `.gs` files below.
3. **Fallback:** If you cannot bind/deploy via API, write every file to `06_Apps_Script_Source/` on Drive **and** include `06_Apps_Script_Source/INSTALL.md`:  
   *Open Sheet → Extensions → Apps Script → paste each file → Save → Run `onOpen` once → authorize.*
4. Always mirror source to `06_Apps_Script_Source/` on Drive regardless.

### B2. Script file layout (create exactly these files)

| File | Responsibility |
|------|----------------|
| **`Code.gs`** | `onOpen()` → custom menu **DAEDALUS**; menu handlers calling other modules |
| **`Config.gs`** | `getConfig_(key)`, `setConfig_(key,val)`, `getCycle_()`, folder IDs from Config tab |
| **`Utils.gs`** | `newId_(prefix)`, `sha256_(text)`, `getSheet_(tabName)`, `getHeaderMap_(sheet)`, row helpers |
| **`Audit.gs`** | `auditLog_(actor, action, entityType, entityId, summary, detailJson)` → append Audit tab |
| **`Gemini.gs`** | `geminiCall_(systemPrompt, userContent, opts)` — flash model, retry 3x, null on fail + audit |
| **`Parse.gs`** | `parseIdeaCardsFromDoc_(docId)`, `parseIdeaCardBlock_(text)`, `validateIdeaCard_(obj)`, provenance from filename |
| **`Blinding.gs`** | `ingestAndBlind()` — read raw_ideas, dedup, ethics (21), normalize (20), write Ideas rows + blinded_cards Doc |
| **`Ballots.gs`** | `buildT0Ballots()`, `tallyT0()` — Swiss pairs, ballot Docs per founder, Elo R₀=1200 K=32, survivors top 50% |
| **`Forms.gs`** | `buildT4Form()`, `tallyT4()` — diverse shortlist, FormApp, link to Preferences, margin-weighted tally, veto |
| **`Calibration.gs`** | `runCalibration()` — Spearman ρ, coverage delta, Brier on resolved forecasts, append Calibration row |
| **`Export.gs`** | `closeCycle()` — digest Doc, email founders (MailApp) with links + next-week tasks; optional WhatsApp if webhook set |
| **`Triggers.gs`** | `installTriggers()`, `removeTriggers()` — Mon/Tue/Thu/Fri time-driven; nudge functions |
| **`BriefPlaybook.gs`** | `draftCycleBrief()`, `extractPlaybookProposals()`, `renderPlaybookDoc()` — Gemini + Sheet state |

### B3. DAEDALUS menu (in `Code.gs`)

```
DAEDALUS
├── Ingest & Blind          → ingestAndBlind()
├── Build T0 Ballots        → buildT0Ballots()
├── Tally T0                → tallyT0()
├── Build T4 Form           → buildT4Form()
├── Tally T4                → tallyT4()
├── Run Calibration         → runCalibration()
├── Close Cycle             → closeCycle()
├── Draft Cycle Brief       → draftCycleBrief()
├── Extract Playbook        → extractPlaybookProposals()
├── Install Weekly Triggers → installTriggers()
└── Remove Triggers         → removeTriggers()
```

### B4. Implementation requirements

- Idempotent: check `content_hash` before re-ingesting; don't duplicate Audit rows for same action
- `provenance_family` NEVER appears in blinded_cards or ballot Docs shown to judges
- Append-only: Judgments, Forecasts, Audit — corrections = new rows with `supersedes_id`
- Failed Gemini call: log Audit, skip card, continue batch
- Load ethics/normalize prompt text from `01_Prompts/20_blind_normalize` and `21_ethics_screen` Docs on Drive (by name or Config doc IDs)
- After deploy: add comment at top of `Code.gs`: `// USER: Set Script Properties → GEMINI_API_KEY`

### B5. appsscript.json manifest

Include if deploying via API:

```json
{
  "timeZone": "Asia/Karachi",
  "dependencies": {},
  "exceptionLogging": "STACKDRIVER",
  "runtimeVersion": "V8",
  "oauthScopes": [
    "https://www.googleapis.com/auth/spreadsheets",
    "https://www.googleapis.com/auth/documents",
    "https://www.googleapis.com/auth/drive",
    "https://www.googleapis.com/auth/forms",
    "https://www.googleapis.com/auth/script.external_request",
    "https://www.googleapis.com/auth/gmail.send"
  ]
}
```

---

## PART C — WHAT YOU CANNOT DO (tell the user)

After setup, humans must:

1. **Script Properties** (Sheet → Extensions → Apps Script → Project Settings → Script Properties):  
   - `GEMINI_API_KEY` = from https://aistudio.google.com/apikey  
   - Optional: `WHATSAPP_WEBHOOK_URL`
2. **Authorize** the script once (Run → `onOpen` or any menu item)
3. **Each founder:** enable their AI's Drive write; create Gems (Seed, Screen, Killer, Forecast) pointing at `01_Prompts/`
4. **NotebookLM:** create cycle + backtest notebooks manually (no API)
5. **Cycle 0 dry run:** 6 test ideas before first real Monday

---

## PART D — CREATE `00_HOW_TO_USE` (Google Doc)

Write this guide on Drive for all founders. Include the content below verbatim (adapt links to actual created URLs).

---

### D1. What is this?

DAEDALUS-Lite is a **weekly startup idea filter**. Three founders (Abbas/GPT, Murtaza/Claude, Muji/Gemini) plus automation on Google Drive: generate ideas → blind-judge → research → red-team → vote → test 1–2 in the real world.

**Three things to remember:**
- **`02_Idea_Ledger`** = the database (Google Sheet)
- **`03_Cycles/cycleNN/raw_ideas/`** = where AIs drop Monday ideas
- **`Cycle_Brief`** = Monday instructions doc (what problems & niches to target)

---

### D2. Daily schedule (print this)

```
┌─────────┬──────────────────────────────────────────────────────────────────────────┐
│  DAY    │  WHAT HAPPENS                                                            │
├─────────┼──────────────────────────────────────────────────────────────────────────┤
│  MON    │  ① Driver AI writes Cycle_Brief (or: Sheet menu → Draft Cycle Brief)   │
│         │  ② All founders: Seed Gem → 5–8 IdeaCards → raw_ideas/<name>_seed        │
├─────────┼──────────────────────────────────────────────────────────────────────────┤
│  TUE    │  ① Sheet menu → DAEDALUS → Ingest & Blind (script + Gemini)              │
│         │  ② Sheet menu → Build T0 Ballots → each founder judges (Screen Gem)      │
│         │  ③ Sheet menu → Tally T0 → ~top 50% survive                             │
├─────────┼──────────────────────────────────────────────────────────────────────────┤
│  WED    │  ① Owner: Deep Research dossier → dossiers/                              │
│         │  ② Different founder: red-team → redteams/                              │
├─────────┼──────────────────────────────────────────────────────────────────────────┤
│  THU AM │  Owner: Forecast Gem → 2–3 testable claims → Forecasts tab               │
│  THU PM │  ★ ALL THREE: fill T4 Google Form (30–45 min) — CANNOT SKIP ★           │
├─────────┼──────────────────────────────────────────────────────────────────────────┤
│  FRI    │  ① Pick 1–2 ideas for real micro-test (landing page / outreach)          │
│         │  ② Menu → Tally T4 → Run Calibration → Close Cycle                       │
│         │  ③ Approve playbook proposals; add digest to NotebookLM                  │
└─────────┴──────────────────────────────────────────────────────────────────────────┘
```

**Per founder (~time):**

| Day | Abbas (GPT) | Murtaza (Claude) | Muji (Gemini) | Time |
|-----|-------------|------------------|---------------|------|
| Mon | Seed → raw_ideas | Seed | Draft/review Brief + Seed | 1–2 hr |
| Tue | Judge ballots | Judge ballots | Ingest & Blind + judge | 45–90 min |
| Wed | Dossier yours; attack others' | Same | Same | 1–2 hr |
| Thu | Forecast AM; **Form PM** | Same | Same | ~1 hr |
| Fri | Pick tests; approve playbook | Same | Close Cycle menu | 30–60 min |

---

### D3. How to use the Sheet menu

Open **`02_Idea_Ledger`** → menu bar **DAEDALUS**:

| Menu item | When | What it does |
|-----------|------|--------------|
| Ingest & Blind | Tuesday AM | Reads raw_ideas/, ethics check, anonymizes, writes blinded_cards |
| Build T0 Ballots | Tuesday | Creates ballot Docs for each founder |
| Tally T0 | Tuesday PM | Scores Elo, marks survivors |
| Build T4 Form | Thursday AM | Creates preference Google Form |
| Tally T4 | Friday AM | Aggregates founder votes |
| Run Calibration | Friday | Elo vs preference correlation |
| Close Cycle | Friday | Exports digest, emails task list |
| Draft Cycle Brief | Monday | AI draft from Sheet state |
| Extract Playbook | Friday | Proposes heuristics from cycle |
| Install Weekly Triggers | Once | Auto nudges Mon/Tue/Thu/Fri |

---

### D4. How to use prompts (Gems)

1. Open prompt Doc in `01_Prompts/` (e.g. `10_seed.v1`)
2. Create a Gem/Project/Custom GPT; paste as instructions
3. Add: *"Always read 00_Context and this cycle's Cycle_Brief from Drive before running."*

| Prompt | When | Who |
|--------|------|-----|
| 90_cycle_brief | Mon first | Driver |
| 10_seed | Mon | All |
| 30_pairwise_screen | Tue | All |
| 40_evidence_dossier | Wed | Owner |
| 50_redteam | Wed | Other founder |
| 60_forecast | Thu AM | Owner |
| 70_preference_note_guide | Thu PM | Humans (before Form) |

`20_blind_normalize` and `21_ethics_screen` run **inside the script** — not Gems.

---

### D5. Glossary

- **Cycle_Brief** — Monday doc: target problems, empty niches, per-founder assignments
- **raw_ideas/** — folder for Monday seed output (`abbas_seed`, `murtaza_seed`, `muji_seed`)
- **blinded_cards** — Tuesday output; judges only see these (anonymous IDs A-01, A-02…)
- **T0–T5** — Screen → Dossier → Red-team → Forecast → Human vote → Micro-test
- **IdeaCard** — one idea in 12-field format (see House_IdeaCard_Format)

---

### D6. First run checklist

- [ ] Script Properties: GEMINI_API_KEY set
- [ ] Run DAEDALUS → onOpen once; authorize
- [ ] Each founder: test Doc write to shared folder
- [ ] Each founder: Seed + Screen Gems created
- [ ] Cycle 0: 6 fake ideas through full loop
- [ ] Install Weekly Triggers (optional)

---

## PART E — FINISH

1. Share `DAEDALUS-Lite` folder with `SHARE_WITH_EDITORS` (ask user for emails if needed)
2. Write **`00_SETUP_REPORT`** with links to every asset
3. Reply to user with:
   - Root folder link
   - Sheet link
   - HOW_TO_USE link
   - Script deployed? (yes / fallback INSTALL.md)
   - **Exact next step:** "Open Sheet → Extensions → Apps Script → Project Settings → add GEMINI_API_KEY → run onOpen"

**Rules:** Idempotent. No API keys in Drive. Do not generate real startup ideas — setup only.

---

## END OF PROMPT — paste above into Claude
