# DAEDALUS-Lite — Apps Script Build Spec

*The clerical engine for the weekly cycle (see `MASTER_PLAN_LITE.md` §6). This is the spec Muji builds from — it defines the data contracts, function-by-function behavior, triggers, and build order. Not final code; a buildable design. Target: a **container-bound** Apps Script project attached to `02_Idea_Ledger.gsheet`.*

---

## 0. Principles & environment

- **Container-bound** to `02_Idea_Ledger` → `SpreadsheetApp.getActiveSpreadsheet()` is the database; `DriveApp` reaches the cycle folders; `FormApp` builds the T4 ballot.
- **The script owns structured/deterministic work only** — blinding, scoring, ballots, tallies, exports, nudges. It does **not** generate ideas or judge them; the founders' AIs do that and write artifacts to Drive. The script *reads those artifacts and writes rows/metrics*.
- **Secrets never in code** (Constitution §11). The Gemini API key lives in **Script Properties** (`PropertiesService.getScriptProperties().getProperty('GEMINI_API_KEY')`), obtained from Google AI Studio (free tier is fine for blinding/ethics volume). Same for the WhatsApp webhook token.
- **Idempotent & append-discipline.** Every row has a ULID-style `id` (prefix per entity) and a `cycle` number. Re-running a stage must not double-write: check for an existing `id`/`content_hash` first. `Judgments`, `Forecasts`, `Audit` are **append-only** — corrections are new rows referencing the superseded `id`, never edits.
- **Every consequential action writes an `Audit` row** (actor, action, entity_id, summary, ts). This is the institutional-memory spine.
- **Graceful fallback.** Each component is independently runnable from a custom **"DAEDALUS" menu** (`onOpen` adds it) and degrades to manual if a dependency is missing. A failed Gemini call logs and skips the row, never aborts the batch.

### Gemini call helper (used by blinding, ethics, playbook, brief)
```
function geminiCall_(systemPrompt, userContent, opts) {
  // POST to https://generativelanguage.googleapis.com/v1beta/models/
  //   gemini-2.5-flash:generateContent?key=<GEMINI_API_KEY>  (flash for cheap/volume; pro for playbook/brief)
  // Body: { systemInstruction:{parts:[{text:systemPrompt}]},
  //         contents:[{role:'user',parts:[{text:userContent}]}],
  //         generationConfig:{temperature: opts.temp || 0.2} }
  // UrlFetchApp.fetch(url,{method:'post',contentType:'application/json',
  //   payload:JSON.stringify(body), muteHttpExceptions:true});
  // Retry up to 3x with exponential backoff on 429/5xx (Utilities.sleep).
  // Return the text part; on persistent failure return null and log to Audit.
}
```
*(Verify the current Gemini model id and endpoint at build time — IDs change.)*

---

## 1. Data contracts (tab → columns)

The script reads/writes these exact headers. Columns mirror `specs/schema.md` so a future importer maps 1:1.

- **`Ideas`**: `id, cycle, anon_id, status, content_hash, name, concept, target_user, economic_buyer, problem, current_workaround, problem_evidence, solution, capability_required, capability_horizon, why_now, entry_advantage, gtm_first_five, smallest_test, risk_technical, risk_commercial, risk_distributional, risk_legal, risk_ethical, risk_competitive, risk_platform_substitution, assumptions, confidence, kill_conditions, niche_geography, niche_output_form, niche_buyer_type, niche_industry, niche_capital_tier, provenance_family, elo, fitness, divergence_flag, sensitive_flags`
- **`Niche_Map`**: `cell_key, geography, output_form, buyer_type, industry, capital_tier, elite_idea_id, elite_fitness, occupied_cycle, updated_at`  *(cell_key = the 5 niche dims joined; coarse map — see §3)*
- **`Judgments`** (append-only): `id, cycle, idea_id, tier, judge_founder, judge_family, blinded, score, passed, rationale, payload_json, created_at, supersedes_id`
- **`Forecasts`** (append-only): `id, cycle, idea_id, claim, probability, horizon, resolution_criteria, resolve_by, status, outcome, brier, resolved_by, created_at`
- **`Preferences`**: `id, cycle, founder, idea_a, idea_b, winner, margin, note, reasons, created_at`  *(Form-linked)*
- **`MicroTests`**: `id, cycle, idea_id, type, hypothesis, success_metric, kill_threshold, fronted_by, status, result_value, passed, resolves_forecast_ids, started_at, resolved_at`
- **`Playbook`**: `id, type, title, triggers_json, action, magnitude, rationale, evidence_refs, confidence, status, times_fired, last_fired_at, created_at`
- **`Calibration`**: `cycle, elo_pref_spearman, pref_pairwise_agreement, coverage, coverage_delta, mean_brier_resolved, slop_flag_count, n_ideas, n_survivors, notes, created_at`
- **`Audit`** (append-only): `id, actor, action, entity_type, entity_id, summary, detail_json, created_at`
- **`Config`**: key/value — `prompt_versions, niche_dims_active, t0_survivor_frac, channel_weights, swiss_rounds, form_pairs_max, drive_folder_id, ...`

---

## 2. Component 1 — Blinding engine *(highest value)*

**Trigger.** Menu → "Ingest & Blind", or a Tuesday-morning time trigger that runs after the seed deadline.

**Flow.**
1. **Read raw cards.** Enumerate `Docs` in `/cycleNN/raw_ideas/` (DriveApp by folder id from `Config`). Extract text; split on the `--- IDEACARD --- … --- END ---` fences. Parse each block's fields by their `KEY:` labels into an object.
2. **Validate** against `00_house_format`: all 12 fields + 7 risks present, `confidence ∈ [0,1]`, every `NICHE` value in its closed set. Malformed → write to `Ideas` with `status=malformed` and an `Audit` note; don't blind it.
3. **Dedup.** `content_hash = SHA-256` (`Utilities.computeDigest`) of the normalized 12 fields. If a hash already exists in `Ideas`, skip (log dup).
4. **Record provenance** from the source filename (`<founder>_seed.gdoc` → family) into `provenance_family` — then **never expose it downstream**.
5. **Ethics screen** (Component 1b): call Gemini with `21_ethics_screen` per card. `HARD_EXCLUDE=yes` → `status=killed`, no further spend. `SENSITIVE_FLAGS` → write to `sensitive_flags`, mark for mandatory T4 review (not killed, not auto-advanced).
6. **Style-normalize / blind.** Call Gemini with `20_blind_normalize` over the surviving cards **as a batch** (uniform voice, strip tells, even length). Assign `anon_id` (`A-01`, `A-02`, … per cycle, order randomized so position ≠ source).
7. **Write** one `Ideas` row per surviving card (`status=screened_pending`) and render `blinded_cards.gdoc` to the cycle folder (this is the only artifact judges open).

**Guards.** Assert `provenance_family` is **never** written into `blinded_cards.gdoc`. Randomize anon_id order. Self-check sample: log a couple of normalized cards for a human spot-check that authorship isn't guessable.

---

## 3. Component 2 — Ballot builder + Elo tallier (T0)

**Coarse niche map.** The active map uses **2–3 dims** (default `industry × buyer_type × capability_horizon` → ~16×6×3, sparse in practice; `Config.niche_dims_active`). `cell_key` = those dims joined. This keeps the grid human-legible (§5 of the plan).

**Ballot build.** Menu → "Build T0 Ballots".
- **Swiss pairing:** `rounds = ceil(log2(n)) + 2` (`Config.swiss_rounds`). Round 1 random; each later round pairs near-equal current Elo. Each pair emitted in **both orders** (A,B) and (B,A).
- Distribute ballots across the **three founders** so each pair is judged by **≥2 families** (cross-family panel). Render each founder a `ballots_<founder>.gdoc` of blinded card pairs + the `30_pairwise_screen` instructions.

**Tally.** Menu → "Tally T0".
- Parse each returned `SCREEN:` block. **Average the two orders**; if they disagree on the winner, mark the comparison low-confidence and down-weight `K`.
- **Elo:** start every idea at `R₀=1200`, `K=32`. `Ea = 1/(1+10^((Rb−Ra)/400))`; `Ra += K·(Sa−Ea)` (`S`=1 win/0.5 tie/0 loss). Write `elo`; normalize to 0–1 within the batch → contributes to `fitness`.
- **Survivors:** top `t0_survivor_frac` (default 0.5) → `status=survivor`; rest `status=killed`. Write one `Judgments(tier=T0)` row per idea (score, passed, rationale = deciding criterion, `payload_json` = order-agreement + panel).
- **Self-preference monitor:** since `provenance_family` is known to the script (not the judge), log per-family win-rate when judge family == hidden author family vs. not; surface drift in the digest.

---

## 4. Component 3 — Preference Form generator + tallier (T4)

**Generate.** Menu → "Build T4 Form" (Thursday).
- Select the **top diverse survivors**: walk occupied `Niche_Map` regions and take the best-fitness survivor per region until `form_pairs_max` ideas (default ~6) — guarantees a *varied* shortlist, not five of one kind.
- Build pairings (round-robin or top-vs-top), blinded (`anon_id` + the normalized card text). Create a **Google Form** (`FormApp`): per pair → a winner multiple-choice (A/B/tie), a margin choice, a short-answer note, a reasons checkbox (the `70_preference_note_guide` tags). Link responses to the `Preferences` tab.
- **Sensitive ideas** (`sensitive_flags` non-empty) get an explicit review item with a veto option.
- Post the Form link to the founders (Component 5 digest / WhatsApp).

**Tally.** Menu → "Tally T4" (Friday).
- Aggregate pairwise picks (margin-weighted) → a preference ranking. Record per-founder (taste vectors) **and** combined.
- **Veto/unanimity:** any founder veto on a sensitive idea → `status=killed` regardless of score; log to `Audit`.
- Write summary `Judgments(tier=T4, clock=hours_days)` per surfaced idea.

---

## 5. Component 4 — Calibration computer

**Trigger.** Friday time trigger, after T4 tally.
- **Elo↔preference correlation:** Spearman ρ between the T0 Elo ranking and the founder preference ranking over the shortlisted ideas. Also **pairwise agreement** (fraction of pairs where higher-Elo == founder pick). The key "is the proxy tracking taste?" number.
- **Coverage:** `occupied_cells / reachable_cells` on the coarse map; `coverage_delta` vs last cycle.
- **Brier:** for any `Forecasts` past `resolve_by` whose `MicroTests` resolved them: `brier=(p−outcome)²`; write back `outcome`, `brier`, `status=resolved`; aggregate `mean_brier_resolved`.
- **Slop count:** number of `divergence_flag=yes` ideas this cycle.
- Append one `Calibration` row. These feed `90_cycle_brief` next Monday.

*(Spearman/Brier are a few lines of Apps Script; unit-test on a known fixture: a perfectly-correlated set → ρ=1, a known forecast set → known Brier.)*

---

## 6. Component 5 — Cycle exporter + digest

**Trigger.** Menu → "Close Cycle" (Friday).
- **Export** the cycle to `/cycleNN/cycleNN_digest.gdoc` (Markdown/Doc): blinded cards, T0 results, dossiers, red-teams, the preference ranking + notes, decisions, new playbook proposals, and the `Calibration` row.
- **NotebookLM feed:** the digest + per-idea artifacts are the sources the founders add to the **NotebookLM cycle notebook** (NotebookLM has no public write API — the script *prepares* the export and posts a checklist; a founder drops them in and triggers the **Audio Overview** = the weekly digest). If/when a NotebookLM API exists, automate.
- **Push:** post to WhatsApp via webhook (CallMeBot/Twilio `UrlFetchApp`) or email: the digest link + each founder's **task list for next cycle** (from the brief's `PER_FOUNDER_ASSIGNMENTS`). Token from Script Properties.

---

## 7. Component 6 — Cadence triggers & playbook/brief assist

- **Time-driven triggers** (`ScriptApp.newTrigger`): Mon AM "seed now + here's the brief"; Thu AM "T4 Form open"; Fri PM "decide + close". Each sends the nudge via Component 5's channel so no human chases the loop.
- **Playbook assist** (Friday): call Gemini `80_playbook_extract` over the cycle's rows → write proposed `Playbook` rows (`status=proposed`); founders flip to `active` from the menu. Render `04_Playbook.gdoc` **from** the tab (never hand-edited).
- **Brief assist** (Monday): call Gemini `90_cycle_brief` over `Niche_Map`+`Playbook`+`Calibration` → draft `Cycle_Brief.gdoc`; the driving founder reviews/edits before generators run.

---

## 8. Build order (smallest useful increments)

1. **Tabs + headers + `Config` + `onOpen` menu + `geminiCall_` + `Audit` helper.** (skeleton)
2. **Component 1 (blinding/ethics/parse/dedup).** Highest value; unblocks everything. Test on 6 hand-written raw cards.
3. **Component 2 (Swiss ballots + Elo tally).** Test Elo on a fixture; assert blinding holds.
4. **Component 3 (Form gen + tally).** End-to-end to a real founder Form.
5. **Component 4 (calibration math).** Unit-test ρ and Brier.
6. **Component 5 (export + WhatsApp/email digest).**
7. **Component 6 (triggers + playbook/brief assist).**

Stop after step 4 and you already have the **walking skeleton**: generate → blind → screen → diverse blinded preference Form → logged. Steps 5–7 remove the remaining human glue.

## 9. Security & governance checklist
- API key + webhook token in **Script Properties**, never in code or the Sheet (Constitution §11).
- Provenance stripped before any judge artifact; assert in code.
- Append-only tabs never edited; corrections are new rows.
- Every state change writes `Audit`. Veto always overrides score.
- Free-tier Gemini / AI Studio limits are enough for ~20 cards/cycle; if rate-limited, batch the blinding call and back off.
