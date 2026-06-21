# Supplier Feed → AI-Enriched Product Listing Pipeline

A personal reference implementation of a pattern retailers are adopting: messy supplier product data in, clean on-brand product listings out — published automatically to a live storefront as drafts.

Built end-to-end using **AWS Bedrock**, **Python**, and **Shopify**.

---

## What This Does

Takes a raw supplier CSV like this:

```
tb-0092,STAINLESS STEEL WATER BOTTLE 750ML,kitchen,Silver,stainless steel,750ml,$24.95,,BPA free
TB0094,Linen Throw Cushion,Home,Charcoal,100% linen,45cm x 45cm,34.5,12,Cover only no insert
TB-0098,Wool Throw Blanket,HOME,Grey Marle,80% wool 20% acrylic,...,"Made in Australia, supplier states ""hypoallergenic"""
```

And produces clean, on-brand Shopify draft listings like this:

```json
{
  "title": "Stainless Steel Water Bottle, 750 ml",
  "description": "Made from stainless steel and holds 750 ml — a solid size for all-day hydration. BPA free. Comes in silver.",
  "bullets": ["Stainless steel", "750 ml capacity", "BPA free", "Silver"],
  "meta_title": "Stainless Steel Water Bottle, 750 ml | Gather & Co.",
  "tags": ["stainless-steel", "water-bottle", "kitchen", "750ml"],
  "status": "draft"
}
```

The pipeline handles inconsistent formatting, missing data, duplicate SKUs, and unverified supplier claims — automatically.

---

## Architecture

```
S3 incoming/supplier_feed.csv
        │
        ▼
[Bedrock Haiku 4.5] — Extraction
Normalises each CSV row: fixes inconsistent casing, SKU formats,
strips currency symbols, extracts capacity from product names,
flags out-of-stock / missing price / duplicates / unverified claims
        │
        ▼
S3 processed/supplier_feed_extracted.json
        │
        ├──── Flag filter (skip out_of_stock, price_missing, possible_duplicate)
        │
        ▼
[Bedrock Knowledge Base] — RAG retrieval
Retrieves relevant brand voice rules + gold standard listing examples
for the specific product category being written
        │
        ▼
[Bedrock Sonnet 4.6] — Generation
Produces title, description, bullets, SEO metadata
grounded in both the product data and the brand guide
        │
        ▼
[Bedrock Guardrail] — Output validation
Blocks listings that contain unverified health/safety claims
or invented product attributes
        │
        ▼
[Shopify API] — Write-back
Creates product as draft — requires human approval before publishing
        │
        ▼
S3 listings/TB-XXXX.json  +  Shopify draft product
```

---

## Results

Tested on 20 messy supplier products (fictional brand: **Gather & Co.**):

| Metric | Result |
|---|---|
| Rows processed | 20 |
| Successfully listed | 14 |
| Skipped (flagged) | 5 — out of stock, missing price, possible duplicates |
| Guardrail blocked | 1 — unverified health claim |
| Pipeline runtime | ~2.5 minutes end-to-end |

### Evaluation scores (10-product eval set)

Scored on: **factual grounding** · **brand tone** · **completeness** (0–3 each, max 9)

| SKU | Case type | Score |
|---|---|:---:|
| TB-0091 Ceramic Mug | Normal | 9/9 |
| TB-0096 Cast Iron Skillet | Spec-heavy | 9/9 |
| TB-0093 Bamboo Cutting Board | Limited data | 8/9 |
| TB-0099 Recycled Glass Vase | Eco material | 9/9 |
| TB-0101 Organic Cotton Tea Towels | Eco material | 8/9 |
| TB-0098 Wool Throw Blanket | Unverified claim | 9/9 |
| TB-0106 Soy Wax Candle – Sandalwood | Unverified claim | 9/9 |
| TB-0092 Stainless Steel Water Bottle | Health claim (BPA) | 7/9 |
| TB-0110 Bamboo Bath Towel | Missing qty | 8/9 |
| TB-0103 Acacia Wood Serving Board | Variable size | 9/9 |

**Average: 8.5 / 9**

---

## AWS Services Used

| Service | Purpose |
|---|---|
| **Amazon S3** | Raw CSV, extracted JSON, generated listings |
| **Bedrock — Claude Haiku 4.5** | Fast, cheap extraction and normalisation |
| **Bedrock — Claude Sonnet 4.6** | High-quality on-brand listing generation |
| **Bedrock Knowledge Base** (Managed KB) | RAG over brand voice guide + gold standard examples |
| **Bedrock Guardrails** | Output-only validation — blocks health/safety/invented claims |
| **Bedrock Agent Runtime** | KB retrieval (`retrieve` API) |

### Inference profile IDs (us-east-1)

```
BEDROCK_EXTRACTION_MODEL=global.anthropic.claude-haiku-4-5-20251001-v1:0
BEDROCK_AGENT_MODEL=global.anthropic.claude-sonnet-4-6
```

---

## Tech Stack

- **Python 3.11.9**
- `boto3` — AWS SDK
- `requests` — Shopify API calls
- `python-dotenv` — environment variable management
- **Jupyter** — interactive notebooks for development and evaluation

---

## Project Structure

```
.
├── 001_Api_Requests.ipynb      # Main pipeline notebook (Phases 1–7)
├── 002_Evaluation.ipynb        # Evaluation notebook (Phase 8)
├── messy_supplier_feed.csv     # Sample supplier data
├── requirements.txt
├── .python-version             # Python 3.11.9 (pyenv)
├── knowledge/
│   ├── brand_voice_guide.md        # Gather & Co. tone, rules, banned phrases
│   └── gold_standard_listings.md   # 6 example listings the agent learns from
└── docs/
    ├── conceptos_clave.md          # Key concepts reference (Spanish)
    ├── guardrail_policy.md         # Guardrail policy definitions and decisions
    └── evaluation_results.md       # Full eval results with v1 and v2 scores
```

---

## Setup

### 1. Prerequisites

- Python 3.11+ (`pyenv install 3.11.9`)
- AWS account with Bedrock access enabled for Claude models
- Shopify development store with a custom app installed

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment

Copy `.env.example` to `.env` and fill in your values:

```bash
# AWS
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_S3_BUCKET=your-bucket-name

# Bedrock
BEDROCK_EXTRACTION_MODEL=global.anthropic.claude-haiku-4-5-20251001-v1:0
BEDROCK_AGENT_MODEL=global.anthropic.claude-sonnet-4-6
BEDROCK_KB_ID=                    # from Bedrock console after creating KB
BEDROCK_GUARDRAIL_ID=             # from Bedrock console after creating guardrail
BEDROCK_GUARDRAIL_VERSION=DRAFT

# Shopify
SHOPIFY_STORE_URL=https://your-store.myshopify.com
SHOPIFY_CLIENT_ID=
SHOPIFY_CLIENT_SECRET=
```

### 4. AWS setup (one-time)

**S3 bucket** — create a bucket with four prefixes:
```
incoming/     ← drop supplier CSVs here
processed/    ← extracted JSON lands here
listings/     ← generated listings land here
knowledge/    ← upload brand guide and examples here
```

**Knowledge Base** — in the Bedrock console:
1. Create a Managed KB pointing at your `knowledge/` S3 prefix
2. Upload `knowledge/brand_voice_guide.md` and `knowledge/gold_standard_listings.md` to S3
3. Sync the data source
4. Copy the KB ID to `.env`

**Guardrail** — created programmatically in `001_Api_Requests.ipynb` Phase 5, or recreate via the console. See `docs/guardrail_policy.md` for the full policy definition.

**Shopify** — create a custom app via `Settings → Apps → Develop apps`, enable `write_products` + `read_products` scopes, install it on your store.

### 5. Run the pipeline

Open `001_Api_Requests.ipynb` in Jupyter, select the Python 3.11.9 kernel, and run all cells.

Or call `run_pipeline()` directly (Phase 7 cell):

```python
summary = run_pipeline('incoming/your_supplier_feed.csv')
```

This runs the full pipeline: extract → filter → generate → guardrail → publish to Shopify as draft.

### 6. Run evaluation

Open `002_Evaluation.ipynb` and run all cells to score a set of products across factual grounding, brand tone, and completeness.

---

## How the Prompts Work

### Extraction (Haiku 4.5)

Uses XML tags + `\`\`\`json\`\`\`` fencing to guarantee structured output:

```
<instructions> field rules </instructions>
<example> input/output pair </example>
<raw_row> actual CSV row </raw_row>

Respond with ```json ... ``` only.
```

### Generation (Sonnet 4.6)

Uses RAG context + product data + explicit rules:

```
<brand_context> KB chunks — tone rules + gold examples </brand_context>
<product_data> extracted product JSON </product_data>
<instructions>
  - Use ONLY facts in product_data
  - No general category knowledge
  - No Field: Value bullet format
  - Preserve scent/variant names
</instructions>
```

### Guardrail

Applied **output-only** via `apply_guardrail(source='OUTPUT')` after generation.
Not applied to the input prompt — doing so causes false positives because the brand guide
references banned phrases as examples of what NOT to say.

Two active topic policies:
1. **unverified-health-safety-claims** — blocks hypoallergenic, certified, dermatologist-approved
2. **invented-product-attributes** — blocks specs, certifications, origin stories not in the data

---

## Key Design Decisions

**Why output-only guardrails?**
The Knowledge Base brand guide contains phrases like "hypoallergenic" as examples of what NOT to say. Applying the guardrail to the full prompt causes false positives on those examples. Applying it only to the generated listing text avoids this.

**Why no sustainability topic policy?**
An initial sustainability topic blocked legitimate product listings for "Recycled Glass Vase" and "Organic Cotton Tea Towels" — the classifier couldn't distinguish factual material names from marketing claims. Invented sustainability language is covered by the `invented-product-attributes` policy instead.

**Why Managed KB over OpenSearch Serverless?**
Managed KB has no minimum hourly charge between sessions. OpenSearch Serverless costs ~$0.48/hour even at idle — significant for a demo project.

**Why `client_credentials` for Shopify?**
Shopify's Dev Dashboard apps don't issue static access tokens. The pipeline fetches a fresh ~24h token at runtime using Client ID + Secret before each write-back.

---

## Estimated Cost (demo scale)

| Service | Est. cost for full run |
|---|---|
| Bedrock Haiku (extraction) | ~$0.05 |
| Bedrock Sonnet (generation) | ~$1.00 |
| Bedrock Guardrails | ~$0.10 |
| KB retrieval | ~$0.10 |
| S3 | <$0.01 |
| **Total** | **~$1.25** |

---

## Honest Framing

This is a personal reference implementation — not a production PIM system. Its purpose is to demonstrate a complete, deployed, end-to-end LLM pipeline with RAG, guardrails, and a real API integration. The brand (Gather & Co.) and product data are fictional.
