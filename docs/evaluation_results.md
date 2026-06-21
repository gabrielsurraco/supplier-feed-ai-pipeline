# Phase 8 — Evaluation Results

**Date:** 2026-06-19 (v1) → 2026-06-20 (v2 — improved prompts)
**Model:** claude-sonnet-4-6 (generation) + claude-haiku-4-5 (extraction)  
**Eval set:** 10 products covering 5 case types  

## Scoring rubric

| Score | Meaning |
|---|---|
| 0 | Fail — incorrect or missing |
| 1 | Partial — present but weak |
| 2 | Good — meets the bar |
| 3 | Excellent — no notes |

**Axes:** Factual grounding · Brand tone · Completeness  
**Max per product:** 9

---

## Results

| SKU | Case | Grounding | Tone | Completeness | Total | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
### v1 scores (before prompt fixes)

| SKU | Case | Grounding | Tone | Completeness | Total | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| TB-0091 | normal | 3 | 3 | 2 | 8 | Missing 350ml capacity in title/bullets |
| TB-0096 | normal | 3 | 3 | 3 | 9 | Perfect |
| TB-0093 | normal | 2 | 2 | 2 | 6 | Bullets in spec-sheet label format |
| TB-0099 | eco_material | 3 | 3 | 2 | 8 | Missing "Small" qualifier in title |
| TB-0101 | eco_material | 2 | 2 | 2 | 6 | "Gets softer with every wash" not in data |
| TB-0098 | unverified_claim | 3 | 3 | 3 | 9 | Perfect |
| TB-0106 | unverified_claim | 3 | 3 | 2 | 8 | Scent name (Sandalwood) dropped |
| TB-0092 | health_claim | 2 | 2 | 3 | 7 | BPA free edge case |
| TB-0110 | missing_qty | 3 | 3 | 2 | 8 | Thin bullets — limited data |
| TB-0103 | variable_size | 3 | 3 | 2 | 8 | Bullets in spec-sheet label format |

**v1 average: 7.7 / 9**

---

### v2 scores (after prompt fixes — 2026-06-20)

Fixes applied:
- Extraction prompt: parse capacity from product name into `dimensions`; preserve scent/variant names
- Generation prompt: explicit rule against Field:Value bullet format; no general category knowledge
- Gold standards: added counter-example showing wrong vs right bullet format

| SKU | Case | Grounding | Tone | Completeness | Total | Change | Notes |
|---|---|:---:|:---:|:---:|:---:|:---:|---|
| TB-0091 | normal | 3 | 3 | 3 | 9 | +1 | 350ml now in title and bullets ✓ |
| TB-0096 | normal | 3 | 3 | 3 | 9 | — | Perfect |
| TB-0093 | normal | 3 | 3 | 2 | 8 | +2 | Prose bullets fixed. Still missing care info (no data). |
| TB-0099 | eco_material | 3 | 3 | 3 | 9 | +1 | "Small" now in title via gold standard example ✓ |
| TB-0101 | eco_material | 3 | 3 | 2 | 8 | +2 | Invented claim gone. Bullets still thin — limited data. |
| TB-0098 | unverified_claim | 3 | 3 | 3 | 9 | — | Perfect |
| TB-0106 | unverified_claim | 3 | 3 | 3 | 9 | +1 | Sandalwood in title and bullets ✓ |
| TB-0092 | health_claim | 2 | 2 | 3 | 7 | — | BPA free still a policy decision, not a prompt fix |
| TB-0110 | missing_qty | 3 | 3 | 2 | 8 | — | Thin bullets — limited data, expected |
| TB-0103 | variable_size | 3 | 3 | 3 | 9 | +1 | Prose bullets fixed, size caveat preserved ✓ |

**v2 average: 8.5 / 9**

---

## Key findings

### What worked well

- **Unverified claim omission** — TB-0098 and TB-0106 both correctly dropped the supplier's quoted claims ("hypoallergenic", "100% natural fragrance") without being explicitly told which ones to drop in this run. The model followed the instruction correctly.
- **Eco-material pass-through** — TB-0099 and TB-0101 passed cleanly after guardrail fix. "Recycled glass" and "organic cotton" treated as material facts, not sustainability claims.
- **Variable spec handling** — TB-0103 included the handmade size-variation caveat from the notes, which is exactly right.
- **Tone consistency** — all 10 listings matched the Gather & Co. warm/direct style with no superlatives or corporate language.

### What needs improvement

**1. TB-0101 — minor invented claim**  
"Gets softer with every wash" is not in the source data. This is a standard cotton textile fact but was not supplied by the data — constitutes a minor hallucination. The guardrail did not catch it because it doesn't rise to the level of a health or invented-attribute claim.  
→ **Fix:** add to GENERATION_PROMPT instructions: "Do not add general product category knowledge not present in the data."

**2. TB-0093 — bullets read as spec sheet**  
Bullets use "Material: Bamboo", "Dimensions: 40 x 30 cm" format with colon labels instead of natural language.  
→ **Fix:** add a bullet style example to the gold standard listings showing prose format without labels.

**3. TB-0091 — missing key spec in title**  
The 350 ml capacity is in the product name in the CSV but wasn't carried into the title or bullets.  
→ **Fix:** the extraction prompt should surface capacity as `dimensions` when present in the product name.

**4. TB-0092 — BPA free still an open question**  
Passed the guardrail this run, meaning "BPA free" was allowed through. In the Phase 7 run it was blocked. The guardrail is inconsistent on this case — the topic classifier is non-deterministic.  
→ **Decision needed:** either treat BPA-free as a verified fact (requires supplier cert) or add it to the brand guide as a claim that must be certified before publishing.

---

## Scores by case type

| Case type | Avg score | Finding |
|---|:---:|---|
| Normal | 7.7 | Strong baseline |
| Eco material | 7.0 | Works after guardrail fix |
| Unverified claim | 8.5 | Best performing — omission logic is reliable |
| Health claim | 7.0 | Inconsistent guardrail behaviour |
| Missing qty / variable size | 8.0 | Handles gracefully |

---

## Recommended fixes before v2

1. Add "do not add general category knowledge" instruction to GENERATION_PROMPT
2. Update gold standard listings with prose-style bullets (no colon labels)  
3. Decide on BPA-free policy and codify it in `guardrail_policy.md`
4. Add `capacity` as an extraction field for bottles/containers
