# 50 — Adversarial Red-Team (T2)  ·  v1

A three-move protocol run on a grounded idea: **Killer → Advocate rebuttal → Adjudication**. The killer must be a **different model family** than the dossier's author (rotate per the cycle assignment). All three moves are grounded in the **T1 dossier's own evidence** — generic debate is not allowed (it rarely beats good single-pass reasoning). Input = the IdeaCard + its `DOSSIER`.

---

## MOVE 1 — KILLER (different family; depth tier)
Read the dossier. Build the **single most likely cause of death**, grounded in the dossier's own evidence. Pick the strongest of: buyer won't pay / incumbent absorbs it / distribution impossible / unit economics fail / regulatory block / platform-substitution. Cite the specific evidence items that support the kill.

```
KILLER:
  CAUSE_OF_DEATH: <one sentence — the single strongest objection>
  GROUNDING: <which DOSSIER evidence/sub-claims support it>
  SEVERITY: <fatal | serious | survivable>
```

## MOVE 2 — ADVOCATE REBUTTAL (depth tier)
The idea must answer the killer **using evidence**, or concede. No hand-waving — point to dossier evidence, a concrete mitigation, or a cheap test that would resolve it.

```
REBUTTAL:
  ANSWER: <does the evidence neutralize the objection? how?>
  CONCEDES: <yes | partially | no>
  TEST_THAT_WOULD_SETTLE_IT: <a cheap check, if applicable>
```

## MOVE 3 — ADJUDICATION (neutral)
Score whether the rebuttal actually neutralizes the strongest objection.

```
ADJUDICATION:
  SURVIVES: <yes | no>
  SURVIVABILITY: <0–1>
  REASON: <one line>
  DIVERGENCE_FLAG: <yes | no — set yes if T0 ranked this high but the dossier is THIN / the killer landed cleanly (probable slop that charmed the cheap judge)>
```

---

**Output.** All three blocks, written to `/redteams/<anon_id>.gdoc`. Be adversarial but honest: the goal is to kill weak ideas cheaply now, not to win an argument. A clean kill here is a success, not a failure.
