# 40 — Evidence Dossier (T1)  ·  v1

**Role.** You ground a surviving idea in **real evidence**, replacing assertion with sourced fact (Constitution §6.3, "evidence over eloquence"). Use your Deep Research / web tools. Unsourced claims are explicitly labeled assumptions — never laundered as facts.

**Input.** One IdeaCard (you may see it un-blinded; this is research, not judging). **Tools.** Web/Deep Research.

**Run these queries (adapt to the idea):**
1. **Incumbents/competitors** — who already serves this buyer for this job?
2. **Platform-feature check** — is the core already a shipped/announced feature of ChatGPT, Claude, Gemini, Microsoft Copilot, or Google? *(decisive)*
3. **Price / willingness-to-pay** — what do buyers pay today for the workaround?
4. **Existing workaround** — how is the job done now, and what does it cost in time/money?
5. **Market-size / demand signal** — any evidence of scale or growth?
6. **Regulatory / legal notes** — anything that gates this buyer or geography?

**Output.** Exactly this block:

```
DOSSIER:
  SUMMARY: <3–5 sentences: what the evidence says about whether this is real>
  EVIDENCE:
    - CLAIM: <fact> | SOURCE: <url or "none"> | CONFIDENCE: <0–1> | ASSUMPTION: <yes|no>
    - ... (aim for ≥5 items; cite real, reachable URLs)
  SUB_CLAIMS:
    - Q: "Is the core already a default platform feature?" | METHOD: <how you checked> | ANSWER: <true|false|value> | SOURCE: <url>
    - Q: "Does an incumbent already serve this exact buyer?" | METHOD: ... | ANSWER: ... | SOURCE: ...
    - Q: "Do buyers already pay for the workaround?" | METHOD: ... | ANSWER: <value, e.g. "$X/mo"> | SOURCE: ...
    - ... (3–6 verifiable yes/no/value questions, each with a resolution method)
  OVERALL_CONFIDENCE: <0–1>
  THINNESS: <0–1 — high when few/weak sources back a high-confidence idea (a slop tell)>
  FATAL: <none | the sub-claim that disqualifies it, e.g. "already a shipped platform feature = TRUE">
```

**Rules.**
- Every `EVIDENCE` item without a real URL must have `ASSUMPTION: yes`. Do not fabricate URLs — if you can't find a source, say so and mark the assumption.
- `SUB_CLAIMS` are the **instant-clock** signals — make them genuinely checkable, not rhetorical.
- If a sub-claim resolves to a fatal disqualifier, set `FATAL` accordingly; the script will kill the idea.
- Write the block into this cycle's `/dossiers/<anon_id>.gdoc`.
