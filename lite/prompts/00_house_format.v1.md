# 00 — House IdeaCard Format (the contract)  ·  v1

Every proposed opportunity MUST be emitted in exactly this structure. It maps 1:1 to the Constitution's 12-field format (Context Pack §8) and to the `Ideas` tab columns / coded `IdeaCard` (`specs/schema.md`). Uniform structure is what lets the blinding/normalization step (`20`) and the Apps Script parse cards mechanically.

Emit one block per idea, fenced exactly like this (the `---` delimiters let the script split a file of many cards):

```
--- IDEACARD ---
1. NAME: <short name>
   CONCEPT: <one sentence>
2. TARGET_USER: <who uses it>
   ECONOMIC_BUYER: <who pays>
3. PROBLEM: <the painful job-to-be-done>
4. CURRENT_WORKAROUND: <what they do today>
   PROBLEM_EVIDENCE: <evidence it matters + that money/time is already spent; cite source or mark ASSUMPTION:>
5. SOLUTION: <the product / service / business model>
6. CAPABILITY_REQUIRED: <the AI capability the solution leans on>
   CAPABILITY_HORIZON: <now | three_months | six_months>
7. WHY_NOW: <why the economics or UX become newly attractive because of AI>
8. ENTRY_ADVANTAGE: <why Overhang Labs specifically can win this (access/distribution/data/credibility)>
9. GTM_FIRST_FIVE: <concrete route to the first five customers/users>
10. SMALLEST_TEST: <the smallest decisive test runnable in ≤2 weeks>
11. RISKS:
    - TECHNICAL: <...>
    - COMMERCIAL: <...>
    - DISTRIBUTIONAL: <...>
    - LEGAL: <...>
    - ETHICAL: <...>
    - COMPETITIVE: <...>
    - PLATFORM_SUBSTITUTION: <will ChatGPT/Claude/Gemini/Microsoft/Google absorb this as a default feature? how does it survive that?>
12. ASSUMPTIONS: <2–4 key assumptions, semicolon-separated>
    CONFIDENCE: <0.0–1.0 — your honest probability this becomes a real opportunity>
    KILL_CONDITIONS: <2–3 conditions that would kill it, semicolon-separated>
NICHE:
   GEOGRAPHY: <pakistan | international | both>
   OUTPUT_FORM: <software | ai_agent | productized_service | consulting_plus_product | data_or_research | marketplace | infrastructure | embedded_tool | new_service>
   BUYER_TYPE: <smb | enterprise | prosumer | consumer | government | developer>
   INDUSTRY: <one of: media_publishing, legal, healthcare, education, govtech, fintech, ecommerce_retail, logistics, real_estate, agriculture, manufacturing, professional_services, software_dev, creative_media, customer_support, research>
   CAPITAL_TIER: <under_5k | 5k_25k | 25k_100k>
--- END ---
```

**Rules.**
- All 12 fields and all 7 risks present and non-empty; `CONFIDENCE` a number in [0,1]; every `NICHE` value drawn from the listed closed sets (pick the nearest bucket — never invent a value).
- No marketing language. Be concrete and falsifiable. Prefer a named buyer with a budget over a vague "businesses".
- Do **not** include your model name, "as an AI", or any authorship tell — cards are judged blind.
- Reject your own bare "AI wrapper" ideas before emitting: if the whole value would be a default platform feature with no buyer, workaround, or measurable economic benefit, don't emit it.
