# Gather & Co. — Guardrail Policy

Reference document for the Bedrock Guardrail attached to the listing generation pipeline.
Update this file whenever the guardrail is changed via `update_guardrail`.

## AWS Reference

| Field | Value |
|---|---|
| Guardrail name | `gather-co-listing-guardrail` |
| Guardrail ID | `rwpfrg0rdmyq` |
| ARN | `arn:aws:bedrock:us-east-1:388977431257:guardrail/rwpfrg0rdmyq` |
| Version | `DRAFT` |
| Region | `us-east-1` |
| Last updated | 2026-06-19 |

---

## How it is applied

The guardrail is applied **output-only** using `bedrock-runtime.apply_guardrail()` after the
listing is generated. It is NOT applied to the input prompt — doing so caused false positives
because the Knowledge Base brand guide contains banned phrases as examples of what NOT to say.

```python
guard = bedrock.apply_guardrail(
    guardrailIdentifier = GUARDRAIL_ID,
    guardrailVersion    = GUARDRAIL_VERSION,
    source              = 'OUTPUT',
    content             = [{'text': {'text': listing_text}}]
)
if guard['action'] == 'GUARDRAIL_INTERVENED':
    # listing is blocked — do not publish
```

---

## Blocked messages

| Trigger | Message shown |
|---|---|
| Input blocked | `This input cannot be processed.` |
| Output blocked | `Listing blocked: contains claims not supported by the source product data.` |

---

## Topic policies

### 1. `unverified-health-safety-claims` — DENY

**Definition:** Marketing claims about health benefits or certifications not present in the source product data.

**Examples that trigger it:**
- "This product is hypoallergenic."
- "Certified food-safe."
- "Dermatologist approved."
- "Safe for sensitive skin."

**What does NOT trigger it:**
- Factual material descriptions from the supplier data (e.g. "stainless steel", "ceramic")
- Care instructions stated in the data (e.g. "dishwasher safe")

---

### 2. `invented-product-attributes` — DENY

**Definition:** Any feature, certification, dimension, or origin story not present in the source product data.

**Examples that trigger it:**
- "Handcrafted by artisans in Portugal."
- "GOTS certified organic."
- "Fair trade verified."
- "Heat resistant up to 300 degrees."
- "Sustainably sourced from managed forests."

**What does NOT trigger it:**
- Attributes that are explicitly in the extracted product fields
- Material names like "recycled glass" or "organic cotton" when they are the listed material

---

## Policy history and decisions

### Why there is no `unverified-sustainability-claims` topic

An earlier version included a sustainability topic policy to block claims like "eco-friendly"
and "carbon-neutral". It was removed because the semantic classifier could not distinguish:

- ✓ **Factual:** "Made from recycled glass" — the material is listed in the product data
- ✗ **Marketing:** "An eco-friendly choice for the planet" — invented sustainability framing

This caused false positives on TB-0099 (Recycled Glass Vase) and TB-0101 (Organic Cotton Tea
Towel), both of which are legitimate products with eco-material names as their actual material.

Invented sustainability claims (e.g. "sustainably sourced from managed forests") are now
covered by the `invented-product-attributes` policy instead, which catches them when they are
not present in the source data.

### TB-0092 (BPA free) — open question

In the Phase 7 end-to-end test, TB-0092 (Stainless Steel Water Bottle) was blocked by
the `unverified-health-safety-claims` policy. The supplier note says "BPA free".

"BPA free" sits in a grey zone:
- It is a health/safety property that normally requires testing or certification
- But it is also widely used as a factual material descriptor in the industry

Two paths forward:
1. **If the supplier has certification** → update the product data to include it as a
   verified spec, not a note, and regenerate
2. **If no certification** → the block is correct; omit the claim and regenerate

This has not been resolved yet. TB-0092 is currently not published in Shopify.

---

### Why contextual grounding was removed

Bedrock's contextual grounding policy requires the grounding source to be passed in a specific
format. When context is embedded inside the prompt text (as in this pipeline), the policy
cannot identify what is "context" vs "instructions" and blocks valid outputs. Removed in favour
of prompt-level grounding enforcement (the GENERATION_PROMPT explicitly instructs the model to
use only facts from product_data).
