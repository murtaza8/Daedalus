# DAEDALUS-Lite — A Manual-First Idea Engine You Can Run Next Week

*Companion to `MASTER_PLAN.md`. A **parallel operating track**: the manual, human-in-the-loop way to run the DAEDALUS idea engine starting this week with only the tools the founders already have — while (and whether or not) the coded system in `MASTER_PLAN.md` + `specs/` gets built. Lite's Sheet schema mirrors `specs/schema.md`, so it is also the **data bootstrap** for the coded version. v0.1 — 28 June 2026.*

---

## Quick Start (read this first)

**Human guide:** open [`MASTER_PLAN_LITE_EXPLAINED.html`](MASTER_PLAN_LITE_EXPLAINED.html) — glossary, per-founder weekly schedule, prompts cheat sheet, setup steps.

**The loop in three sentences:** Each Monday, an AI writes a `Cycle_Brief` and all three founders' AIs seed 5–8 ideas into `raw_ideas/`. Tuesday–Thursday the Apps Script blinds and scores ideas; founders research, red-team, and vote on a Google Form. Friday you pick 1–2 real micro-tests and the playbook updates for next week.

**First-week checklist:**
1. All founders — enable AI → Google Drive **write**; verify with a test Doc.
2. Scaffold Drive — **fast path:** paste [`lite/DRIVE_SETUP_AGENT_PROMPT.md`](lite/DRIVE_SETUP_AGENT_PROMPT.md) into a Drive-connected coding agent (attach `lite/prompts/*.v1.md`); **manual path:** create §2 folder tree + Sheet tabs yourself.
3. Muji — implement Apps Script walking skeleton ([`lite/APPS_SCRIPT_SPEC.md`](lite/APPS_SCRIPT_SPEC.md) steps 1–4).
4. All — create Gems/Projects (Seed, Screen, Killer, Forecast); two NotebookLM notebooks.
5. **Cycle 0 dry run** — 6 ideas end-to-end before the first real Monday.

Full spec (§1–§8 below) is for reference and script build — don't block on reading it until after Cycle 0.

---

## Context

DAEDALUS as specified in `MASTER_PLAN.md` + `specs/` is a 14-phase Python system (SQLite, async multi-family clients, MAP-Elites, a meta-learner) that takes most of the six-week sprint just to build. The deadline is **6 Aug 2026**; today is **28 Jun 2026** — roughly **5 weekly cycles left**. The founders have no running code, no server, no API deployment — only **Google Drive (canonical repo), WhatsApp (comms), and personal AI subscriptions** (Abbas → GPT, Murtaza → Claude, Muji → Gemini), on **personal Gmail + Google AI Pro**, ~18–30 hrs/wk combined.

The need: an operating system that **starts producing validated opportunities this week**, preserves DAEDALUS's seven core mechanisms (multi-model diversity/anti-slop, blinded eval, adversarial red-team, human preference as ground truth, niche diversity, compounding memory, calibration over time), runs **per-founder without lockstep coordination**, and **minimizes human clerical work** via the most robust automation available.

**The governing constraint — and why this is not a simplified port.** The three founder AIs are **separate personal subscriptions** with no shared chat workspace, but they share one substrate they can all touch directly: **Google Drive**. Crucially, in 2026 **all three can both read and write Drive** — not just Gemini:

| AI (founder) | Read Drive | Write Drive (create/update Docs, Sheets, folders) | Setup |
|---|---|---|---|
| **Gemini** (Muji) | Native (Ask Gemini in Drive, Gemini in Sheets, Deep Research over Drive) | **Native** | ~zero |
| **ChatGPT** (Abbas) | Drive connector | **Yes** — the Google Drive *app/connector* creates Docs/Sheets/Slides, makes folders, grants access (approval-gated write *actions*) | Enable the Drive app/connector |
| **Claude** (Murtaza) | Native connector | **Yes — but** the *native* Workspace connector is read-only; **write requires MCP / a Tool Pack with write tools enabled** (Claude can then create & update files) | Add the Workspace MCP server / enable write tools |

So Drive is a genuine **shared blackboard all three AIs operate on directly** — no copy-paste tax. The architecture:

> **Drive (one Sheet + folders) = the shared database/blackboard, read AND written by all three AIs directly. Apps Script bound to the Sheet = the deterministic clerical engine** for the exact-cell, structured work the chat AIs do unreliably or approval-gated (blinding, ballots, Elo/Brier, Forms, digests). **NotebookLM = the institutional-memory / meta-learner brain.** Orchestration is *shared* — any founder's AI can compose the brief or propose playbook entries since all can read the full state; **Gemini is the default driver** only because its native path has the lowest friction.

Division of labor that matters: **the AIs write *artifacts*** (IdeaCards, dossiers, red-teams, briefs) directly to Drive folders; **Apps Script writes *structured rows and metrics*** to the Sheet (anon_ids, Elo, Brier, calibration) — because chat-AI writes are approval-gated and not reliable for exact-cell structured data. Humans are the model-runners and the preference oracle; the script removes the drudgery. **Design principle that makes the work non-throwaway:** the Sheet's columns mirror the `specs/schema.md` entities (`IdeaCard`, `Judgment`, `Forecast`, `PreferencePair`, `PlaybookEntry`), so every idea/judgment/preference collected by Lite **imports directly** into coded DAEDALUS if/when it's built — and meanwhile Lite generates exactly the founder-preference and outcome data that the coded meta-learner needs to cold-start. Lite *is* the bootstrap.

Confirmed constraints: personal Gmail + AI Pro; **lean into the most robust, valuable automation** (Muji maintains it); **all seven mechanisms matter** — protect them all.

---

## 1. The weekly loop, step by step

One DAEDALUS "batch" = one **weekly cycle**. The three nested loops collapse into a Mon→Fri rhythm. Each stage names **who runs which AI** and **what lands in the Sheet**. Founders act async against the shared Sheet; the script and Gemini-orchestrator remove the coordination tax.

| Day | Stage | Who / which AI | Action | Writes |
|---|---|---|---|---|
| **Mon** | **0. Frame & seed** | Default driver (any AI, Gemini lowest-friction), then all three | The driver AI reads `Niche_Map` + `Playbook` + last cycle's `Calibration` **directly from Drive**, picks 4–6 problem frames + the **sparsest niches** (curiosity), writes `Cycle_Brief` to Drive. Each founder's AI reads the brief + Context Pack from Drive and runs its **Seed Gem/prompt** → **5–8 problem-first IdeaCards** in the house 12-field format, **written directly into** `/cycleNN/raw_ideas/`. | ~18–24 `Ideas` rows (3 families) |
| **Tue** | **1. Blind & screen (T0)** | Apps Script, then all three judging | Script ingests raw ideas → assigns `anon_id`, computes `content_hash` (dedup), runs **ethics hard-filter + sensitive-flag** (Gemini call), **style-normalizes to one house voice** (kills authorship tells), emits **blinded cards**. Then **Swiss-paired blinded pairwise screen**: each founder judges their assigned ballots with the **Screen Gem** (cite the criterion per pick; position-swapped). Script computes Elo. | `Judgments(T0)`, Elo → `Ideas.fitness`; ~top 50% `passed` |
| **Wed** | **2. Ground (T1) + red-team (T2)** | Survivor's "owner" founder, then a *different* family | **Deep Research** per survivor → dossier (sources, sub-claims: *already a platform feature? incumbent? price point? workaround?*; unsourced claims labeled assumptions). Then **Killer Gem** (different family than dossier author) builds the single strongest cause of death from the dossier's own evidence → **Advocate rebuttal** → survivability verdict. Script auto-flags **channel divergence** (high T0 + thin dossier). | `Judgments(T1,T2)`, dossiers, `divergence_flag` |
| **Thu** | **3. Forecast (T3) + shortlist** | Owner founder; Script | Each top survivor gets **2–3 resolvable forecasts** with `resolution_criteria` + `resolve_by` (short-horizon, e.g. "cold-outreach ≥5% positive reply"). Script picks the **top *diverse* survivors** — best per niche region, not five of one kind — and **auto-builds the T4 preference Form** (blinded A/B). | `Forecasts`, shortlist |
| **Thu** | **4. Human preference (T4)** | All three (the irreplaceable 30–45 min) | Each founder fills the **Google Form**: pairwise pick + margin (slight/clear/strong) + **structured note** + tagged reasons. Flagged/sensitive ideas surface here for mandatory review. **Unanimity/veto honored.** | `Preferences` (ground truth) |
| **Fri** | **5. Decide & micro-test (T5)** | Founders pick; one founder fronts | Choose **1–2 ideas** to push to a **real-world micro-test** (landing page / cold outreach), `success_metric` + `kill_threshold` stated **before** running, `fronted_by` a named founder. | `MicroTests`, decisions |
| **Fri** | **6. Recalibrate & remember** | Apps Script + Gemini + 15 min review | Script computes cycle metrics: **Elo↔preference rank correlation**, **niche coverage delta**, any resolved forecasts → **Brier**. Gemini proposes **1–3 typed Playbook entries** from what died/won; founders approve. Script exports the whole cycle (blinded cards, dossiers, red-teams, prefs, decisions, playbook) to Markdown/Docs **and adds them as sources to the NotebookLM cycle notebook** → **Audio Overview = the weekly digest**. Playbook + calibration feed Monday's brief. | `Playbook`, `Calibration`, `Audit`, NotebookLM sources |

This closes the meta-loop **every week**: Loop 0 (seed/vary) on Mon, Loop 1 (T0–T5 cascade) Tue–Fri, Loop 2 (recalibrate the brief, playbook, weights-as-judgment) on Fri feeding next Monday. From cycle 2 on, Stage 0 also runs **mutation / crossover / abstraction-jump** Gems on prior elites pulled from the `Niche_Map`, not just fresh seeds.

---

## 2. Google Drive folder & file structure

```
/Overhang Labs — DAEDALUS-Lite/
├── 00_Context/                     # the governance + format spec (read-only canon)
│   ├── Constitution / Context Pack / Standing Instructions   (existing)
│   └── House_IdeaCard_Format.gdoc  # the 12-field template every model must emit
├── 01_Prompts/                     # the versioned prompt library (§4) — the bounded-RSI surface
│   └── 10_seed.v1.gdoc … 90_cycle_brief.v1.gdoc
├── 02_Idea_Ledger.gsheet           # ★ THE DATABASE (tabs below) — schema mirrors specs/schema.md
├── 03_Cycles/
│   ├── cycle01/
│   │   ├── raw_ideas/              # each founder drops their generated cards here
│   │   ├── blinded_cards.gdoc      # script output — what judges see
│   │   ├── dossiers/ redteams/     # T1/T2 artifacts
│   │   ├── T4_preference_form (link) + responses
│   │   └── cycle01_digest.gdoc     # script-rendered cycle record (+ NotebookLM audio)
│   └── cycle02/ …
├── 04_Playbook.gdoc                # rendered FROM the Sheet's Playbook tab — never hand-edited
└── 05_Backtest/                    # post-mortems & case studies for retrodiction (NotebookLM source)
```

**`02_Idea_Ledger` (the database) — tabs = entities:**

| Tab | Mirrors | Holds |
|---|---|---|
| `Ideas` | `IdeaCard` | one row/idea: 12 fields as columns + `niche_*` + `anon_id` + `provenance` + `content_hash` + `status` + `fitness` |
| `Niche_Map` | `ArchiveEntry` (MAP-Elites) | one row per **coarse niche cell**; current elite `idea_id` + `fitness`; conditional-formatted by occupancy |
| `Judgments` | `Judgment` | **append-only** T0/T2/T3 verdicts (tier, judge-family, blinded, score, passed, rationale) |
| `Forecasts` | `Forecast` | **append-only** resolvable claims + `resolve_by` + `outcome` + `brier` |
| `Preferences` | `PreferencePair` | Form responses: founder, A, B, winner, margin, note, reasons |
| `MicroTests` | `MicroTest` | type, hypothesis, success_metric, kill_threshold, fronted_by, result |
| `Playbook` | `PlaybookEntry` | typed heuristics: type, triggers, action, magnitude, evidence_refs, confidence, status |
| `Calibration` | (meta) | per-cycle: Elo↔pref ρ, coverage, mean Brier, slop-flag count |
| `Audit` | `AuditEvent` | **append-only** consequential-action log |
| `Config` | config | niche taxonomy (controlled lists), channel weights, thresholds, prompt versions in use |

---

## 3. Tools beyond Drive worth adopting (and why)

| Tool | Role in Lite | Why this one |
|---|---|---|
| **Google Forms** | The **T4 preference UI** (replaces the speced Streamlit app) | Zero-infra, mobile, blinded A/B, auto-writes to the Sheet. Removes the single biggest friction in human evaluation. |
| **NotebookLM (Plus, via AI Pro)** | **Institutional memory + meta-learner brain + retrodiction substrate** | Grounded, **cited** Q&A over *all* cycle artifacts ("what patterns killed ideas in fintech?", "which of these 4 would founders have picked, given past prefs?"). **Audio Overview = the weekly digest** founders actually consume. A `05_Backtest` notebook of post-mortems gives a lightweight cold-start. Shared team notebooks + ~5× source limits on Plus. |
| **Google Apps Script** (bound to the Sheet) | **The orchestrator/clerical engine** (§6) | The one place code earns its keep: blinding, ballots, Elo/Brier, exports, digests — work humans can't do reliably or cheaply. Personal-Gmail-compatible; calls Gemini via an AI Studio API key (`UrlFetchApp`). |
| **Drive connectors / MCP** (all three AIs) | Let **each founder's AI read & write the shared Drive directly** | Removes the copy-paste tax: AIs pull the brief/cards/niche-map and write their artifacts straight to the cycle folder. Gemini native; ChatGPT via the Drive app; Claude via the Workspace MCP / write-enabled Tool Pack (one-time setup). |
| **Custom roles** (Gems / Projects / Custom GPTs) | Standardized **roles** (Seed/Screen/Killer/Forecast/Orchestrator) | Each role is a model-neutral prompt Doc in `01_Prompts/`; each founder instantiates it in their own AI (Gemini Gem, Claude Project, ChatGPT Project/Custom GPT) pointed at the shared Drive. Same instructions, three families. |
| **Deep Research** (each AI's own) | **T1 evidence grounding** | Gemini Deep Research grounds in Drive + web with visible sources; GPT/Claude have equivalents. The dossier tier with citations. |
| **WhatsApp** (existing) | **Push channel** for the digest + "your tasks this cycle" | Apps Script posts via a webhook (e.g. CallMeBot/Twilio) or falls back to email. Keeps the loop alive without anyone checking Drive. |

No Airtable/Notion/n8n: they'd add a tool the team doesn't live in. The Sheet + Forms + Apps Script triad covers the same ground inside the canonical repo.

---

## 4. Prompt library outline (`01_Prompts/`, versioned)

Each is a **model-neutral Doc** (pastes into any AI) + the basis for a Gem. Versioned `vN` filenames — **this folder is the bounded-RSI surface**: prompts evolve as founders see what works; nothing else self-modifies (the Icarus rule).

- **`00_house_format`** — the 12-field IdeaCard spec every model must emit (so blinding/normalizing is mechanical).
- **`10_seed`** — problem-first ideation; consumes `Cycle_Brief` (target frames + **sparse niches**); separates problems from solutions; **anti-wrapper constraint**; self-tags niche; outputs N cards.
- **`11_mutate` / `12_crossover` / `13_abstraction_jump`** — variation operators on prior elites (cycle 2+): perturb one niche dim / fuse two complementary elites / re-instantiate the general job in a distant industry.
- **`20_blind_normalize`** — rewrite all cards to one house voice, strip provenance (run by Gemini/Script).
- **`21_ethics_screen`** — hard-exclude (gambling/illegal/deceptive/harmful) + sensitive-category flagger.
- **`30_pairwise_screen`** — blinded A vs B on the Constitution criteria; **cite the criterion per pick**; position-swap; length-normalized.
- **`40_evidence_dossier`** — Deep Research query set (incumbents, platform-feature check, price/WTP, workarounds, market size) + dossier format + sub-claims; **unsourced ⇒ labeled assumption**.
- **`50_redteam_killer` / `51_advocate_rebuttal` / `52_adjudicate`** — strongest dossier-grounded cause of death → rebuttal → survivability verdict.
- **`60_forecast`** — decompose success into resolvable claims with `resolution_criteria`, `resolve_by`, probability.
- **`70_preference_note_guide`** — how founders write consistent structured T4 notes.
- **`80_playbook_extract`** — orchestrator proposes typed heuristics from the cycle's deaths/wins.
- **`90_cycle_brief`** — orchestrator composes next cycle's brief from `Niche_Map` + `Playbook` + `Calibration`.

---

## 5. Where Lite diverges from DAEDALUS — and what it costs

| Divergence | What we give up | Why it's acceptable |
|---|---|---|
| **Niche map coarsened** 23,328 cells → **~50–100** (2–3 dims, e.g. industry × buyer × capability-horizon) | Fine-grained diversity structure | A human can *see* a 50-cell grid fill; 23k cells are only legible to code. Coverage pressure still works. |
| **Volume ~20 ideas/cycle, not thousands** | Autonomous scale; the archive fills slowly; thin calibration data | Fundamental to human-in-the-loop. The real fitness signal is founder preference, which doesn't need thousands. |
| **Elo screen is light** (n≈20, few comparisons) | A noisier proxy | Backed by a **3-family panel** (built-in cross-family) + human ground truth as the actual authority. |
| **Retrodiction is informal** (NotebookLM case-study notebook, not a scored Brier harness) | Quantitative cold-start calibration | Qualitative "would this have died?" beats nothing in week 1; the real calibration is within-sprint. |
| **Meta-learner is human-curated** (Gemini proposes playbook entries; founders approve) | Auto-promotion on held-out gates | Keeps founders in the loop and trusting the system; avoids overfitting on tiny data. |
| **No gradient weight-learning** | Learned channel weights | Weights are a `Config` judgment, nudged by the Elo↔preference correlation each cycle. Coarse but honest. |
| **Taste model = NotebookLM retrieval**, not a trained ranker | A learned preference model | Retrieval over past `Preferences` ("given these, which would founders pick?") is interpretable and robust on small data. |

**Net cost:** Lite trades **scale and statistical rigor** for **legibility and zero-infra**. The fitness signal leans *harder* on human preference (the ground truth anyway) and *less* on a deep automated proxy cascade. All seven mechanisms survive in spirit; none survive at coded-system fidelity.

**Mechanism preservation at a glance:**

| DAEDALUS mechanism | Lite realization |
|---|---|
| Multi-model diversity & anti-slop | 3 families seed every cycle; problem-first Gems; anti-wrapper constraint; style-normalization prevents one voice dominating |
| Blinded evaluation | Script assigns `anon_id`, strips provenance, normalizes voice; judges never see the source |
| Adversarial red-team | Killer Gem (different family) attacks the dossier; advocate rebuts; survivability scored |
| Human preference = ground truth | Weekly blinded pairwise Google Form; unanimity/veto; structured notes |
| Niche diversity | Coarse `Niche_Map` MAP-Elites; curiosity-sampled briefs push into white space; best-per-cell elites |
| Compounding institutional memory | NotebookLM over all artifacts + typed `Playbook` rendered to Drive; audit log |
| Calibration over time | `Calibration` tab tracks Elo↔preference ρ + Brier on resolved forecasts, cycle over cycle |

---

## 6. Automation that gives the most leverage (Apps Script, bound to `02_Idea_Ledger`)

Ranked by value. Muji owns it; each is independently optional (graceful manual fallback), but together they remove ~80% of the clerical load. The AIs write their *artifacts* (ideas, dossiers) to Drive directly via their connectors; the script's job is the **structured, deterministic** work — blinding, scoring, Forms, exports — that chat-AI writes do unreliably or behind per-action approval. Gemini calls from the script use an **AI Studio API key** via `UrlFetchApp` (personal-Gmail compatible).

1. **Blinding engine** *(highest value — humans can't do this reliably)*. On idea intake: assign `anon_id`, compute `content_hash` (dedup), call Gemini to **style-normalize to house voice + strip provenance**, write `blinded_cards`. Also runs the **ethics hard-filter + sensitive-flag** Gemini call.
2. **Ballot builder + Elo tallier.** Generate **Swiss-paired, position-swapped** blinded pair lists per judge; ingest verdicts; compute Elo (R₀=1200, K=32) → `Ideas.fitness`; mark `passed` (top X%).
3. **Preference Form generator + tallier.** Auto-build the T4 Google Form from the **top diverse survivors** (best per niche region); ingest responses → ranking; flag unanimity/veto.
4. **Calibration computer.** Each Friday: Spearman ρ(Elo, preference), niche **coverage** delta, **Brier** on any forecasts past `resolve_by`; append to `Calibration`; surface **channel-divergence** slop flags.
5. **Cycle exporter + digest.** Render the cycle to Markdown/Docs, push artifacts as **NotebookLM sources**, trigger an **Audio Overview**, and **post the digest + per-founder task list to WhatsApp** (webhook) or email.
6. **Cadence triggers.** Time-driven triggers send the Mon "seed now" / Thu "preferences open" / Fri "decide" nudges so no human chases the loop.

---

## 7. Honest assessment — realistic volume & quality

**Volume per cycle (funnel):** ~18–24 raw ideas in → ~8–12 survive T0 → ~4–6 get dossier + red-team → ~3–4 reach the founder Form → **1–2 reach a real micro-test.** Over the remaining ~5 cycles: **~100–120 ideas generated, ~10–12 seriously evaluated, ~5–10 micro-tested.**

**Quality — what to expect, stated plainly:**
- **Real gains over "three founders brainstorm in their own chats":** blinding + a 3-family panel + an evidence-grounded red-team measurably cut slop and self-preference; the niche map genuinely **prevents convergence** on one idea type; the playbook + briefs make each cycle better-targeted than the last.
- **What it will *not* deliver:** statistically significant calibration claims. With ~20 ideas and a handful of resolutions per cycle, the Elo proxy is noisy and Brier samples are tiny. Expect **qualitative compounding** — sharper playbook, cleaner briefs, visibly less wrapper-slop, an explicit *shared founder taste* — not "forecasts improved 12%."
- **The actual win this system can produce:** the Constitution's success metric — **≥1 opportunity reaching a real-world decisive test with evidence by 6 Aug**, plus a portfolio funnel three founders + three AIs can *sustain* at 18–30 hrs/wk. That is squarely achievable.
- **Failure modes to guard:** (a) loop decays to "Gemini does it all, founders rubber-stamp" → the mandatory blinded Form + unanimity keep humans on the irreplaceable step; (b) clerical script breaks → manual fallbacks for every stage; (c) Deep Research dossiers run shallow → treat T1 as the weakest tier and lean on the red-team and the real micro-test, which is the only true signal anyway.

---

## 8. Rollout (a 1–2 day setup, not a software project)

1. **This doc:** circulate `MASTER_PLAN_LITE.md` for team approval before building anything. Lite is a **parallel operating track** (and the data-bootstrap) for the coded DAEDALUS — not a replacement of the phased `PLAN.md`, which can continue or pause per founder decision.
2. **Connectors + Drive scaffold:** each founder enables their AI's Drive write path (Gemini native; Abbas enables the ChatGPT Drive app; Murtaza adds the Claude Workspace MCP / write-enabled Tool Pack). Create the §2 folder tree; build `02_Idea_Ledger` with the 10 tabs (columns = `specs/schema.md` fields); add `00_Context` + the §4 prompt Docs; each founder instantiates the role prompts in their own AI (Gem / Project / Custom GPT) pointed at the shared Drive.
3. **NotebookLM:** create the cycle notebook + the `05_Backtest` retrodiction notebook (seed with 10–20 startup post-mortems/case studies).
4. **Apps Script (Muji):** implement §6 items 1–6 against the Sheet; get an AI Studio Gemini API key; set the cadence triggers + WhatsApp/email webhook.
5. **Dry-run cycle 0:** 6 ideas end-to-end (seed → blind → screen → 1 dossier+redteam → mini Form → digest) to shake out the glue before the first real Monday.

### Verification
- **End-to-end smoke (cycle 0):** an idea flows generate → blinded screen → dossier+red-team → preference Form → digest, **fully logged in the Sheet**, with provenance never visible to a judge (open a blinded card and confirm).
- **Anti-slop/diversity:** `Niche_Map` shows ideas landing in **≥3 distinct regions**; founders spot-check "is this a generic wrapper?".
- **Blinding integrity:** style-normalized cards are not attributable to their source family on a quick read.
- **Calibration wiring:** at least one forecast gets a `resolve_by` and, when a micro-test resolves it, **Brier computes**; `Calibration` shows Elo↔preference ρ for the cycle.
- **Compounding:** by cycle 2, the `Cycle_Brief` cites a `Playbook` entry learned in cycle 1 — proof the loop closes.
- **Ultimate metric (6 Aug):** ≥1 opportunity at a real decisive test with a clear continue/kill, and visibly sharper shortlists across cycles.
