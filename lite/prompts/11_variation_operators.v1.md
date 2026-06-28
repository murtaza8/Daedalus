# 11 — Variation Operators (cycle 2+)  ·  v1

From cycle 2 on, part of each batch is not fresh seeds but **variations on prior elites** — the ideas that scored best per niche (read them from the `Niche_Map` + `Ideas` tabs; the Cycle Brief lists which elites and which empty cells to aim at). This is how the engine recombines and escapes local optima. Run the operator the brief assigns you. Emit cards in `00_house_format`, set nothing in the card about lineage (the script records `parent_ids` from your filename: `<op>_<parentAnonIds>.gdoc`).

---

## MUTATION — explore the neighbourhood of a winner
Take **one** elite. Change **exactly one** thing and re-justify everything that depends on it:
- one niche dimension (e.g. `buyer_type` enterprise→smb, or `geography` international→pakistan), **or**
- one core field (e.g. push `capability_horizon` now→three_months and rewrite `WHY_NOW`).
Keep the rest of the idea recognizably the same. Goal: fill an **adjacent empty cell** with a variant that might be stronger there.

## CROSSOVER — fuse two complementary winners
Take **two** elites from **different cells** with complementary strengths (e.g. one with a strong, reachable buyer; one with strong AI-leverage). Synthesize **one child** that inherits the buyer/distribution of one and the capability/wedge of the other. The child must be a coherent single business, not a list of two. Goal: combine "common threads" across niches.

## ABSTRACTION-JUMP — escape to distant white space
Take **one** elite. Ask: *what is the general job-to-be-done here, stripped of its industry?* Then re-instantiate that job in a **distant** industry or geography (one far from the parent on the `Niche_Map`). Goal: reach an unoccupied region the seed prompts keep missing.

---

**Output.** 2–4 child cards (per the brief's quota) in the exact `00_house_format` structure, written to `/raw_ideas/`. Each must be schema-valid and self-tagged. If a variation collapses into the parent or into slop, discard it rather than padding the batch.
