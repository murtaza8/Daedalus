# 60 — Calibrated Forecasting (T3)  ·  v1

**Role.** Turn "we think this is good" into **resolvable probabilistic claims**, decomposed so some resolve *fast* (within the sprint) and feed calibration. Input = the IdeaCard + `DOSSIER` + `ADJUDICATION`.

**Procedure.** Decompose the idea's success into 2–3 sub-forecasts. Prefer **short-horizon** claims a micro-test can settle in days. Each needs explicit, unambiguous resolution criteria and a date.

**Output.** Exactly this block (the script logs each row to the `Forecasts` tab and computes Brier on resolution):

```
FORECASTS:
  - CLAIM: <the predicted event, e.g. "a cold-outreach test to 20 target buyers gets ≥5% positive-reply rate">
    PROBABILITY: <0–1, your calibrated estimate>
    HORIZON: <short | long>
    RESOLUTION_CRITERIA: <exactly what counts as TRUE — no ambiguity>
    RESOLVE_BY: <YYYY-MM-DD>
  - CLAIM: <e.g. "≥3 of 10 target buyers confirm they have budget for this">
    PROBABILITY: ...
    HORIZON: short
    RESOLUTION_CRITERIA: ...
    RESOLVE_BY: ...
  - CLAIM: <one long-horizon, e.g. "reaches a first paid pilot within 3 months">  (optional)
    PROBABILITY: ...
    HORIZON: long
    RESOLUTION_CRITERIA: ...
    RESOLVE_BY: ...
SHORT_FORECAST_MEAN: <mean PROBABILITY of the short-horizon claims — the T3 score>
```

**Rules.**
- At least one **short** forecast that the cycle's planned micro-test could actually resolve.
- Probabilities are honest, not optimistic; you will be scored by Brier `(p − outcome)²`. A confident wrong forecast is penalized hard — calibrate.
- Resolution criteria must be checkable by a non-expert reading the result. Avoid "is promising" / "shows traction".
