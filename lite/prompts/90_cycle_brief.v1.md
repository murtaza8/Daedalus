# 90 — Cycle Brief (the orchestrator's Monday job)  ·  v1

**Role.** You are the cycle driver (any founder's AI; Gemini has the lowest-friction Drive path). Each Monday you read the engine's state and write the **`Cycle_Brief`** that aims this week's generation — the mechanism that makes the loop *compound* instead of repeat. You write directly to the shared Drive.

**Inputs (read from `02_Idea_Ledger`):**
- `Niche_Map` — which cells are occupied, which are **sparse/empty** (the white space), and the current elites.
- `Playbook` — `active` heuristics (what wins, what dies, what to require).
- `Calibration` — last cycle's Elo↔preference correlation, coverage delta, slop-flag count, any resolved Brier.
- Last cycle's `Preferences` notes — what the founders actually valued.

**Produce `Cycle_Brief` (write to `/cycleNN/Cycle_Brief.gdoc`):**

```
CYCLE_BRIEF (cycle NN)
TARGET_PROBLEM_FRAMES: <4–6 frames to seed from, chosen from Context Pack §7 and biased by what won last cycle>
SPARSE_NICHES_TO_FILL: <5–10 specific empty/under-explored Niche_Map cells, e.g. "government × agriculture × embedded_tool", "developer × research × infrastructure">
ELITES_FOR_VARIATION: <which current elites to mutate/cross/abstraction-jump, and which operator each founder runs>
OPERATOR_MIX: <e.g. 40% fresh seed, 30% mutation, 20% crossover, 10% abstraction-jump>
PLAYBOOK_REMINDERS: <2–4 active heuristics generators must respect this cycle, with the entry ids>
AVOID: <patterns that died last cycle, so we don't regenerate them>
CALIBRATION_NOTE: <one line: is the proxy tracking founder taste better or worse than last cycle, and what to watch>
PER_FOUNDER_ASSIGNMENTS:
  abbas (GPT): <frames/niches/operator>
  murtaza (Claude): <frames/niches/operator>
  muji (Gemini): <frames/niches/operator>
```

**Rules.**
- **Push into white space.** The single most important job is steering generation toward sparse niches so the engine doesn't converge — name specific empty cells, not "be diverse".
- **Cite the playbook.** At least one `PLAYBOOK_REMINDERS` item must reference an entry learned in a previous cycle (this is the visible proof the loop closes).
- Keep assignments non-overlapping so founders work independently without coordinating.
- Be concrete enough that a generator can act on it without asking questions.
