# Pipeline TODO

## Done
- [x] Create S3 bucket (`elasticbeanstalk-us-east-1-388977431257`)
- [x] Upload `messy_supplier_feed.csv` to S3
- [x] Configure IAM user with S3 + Bedrock permissions
- [x] Set up `.env` with AWS credentials
- [x] Pin Python 3.11.9 via `.python-version`
- [x] Install dependencies (`boto3`, `python-dotenv`, `jupyter`)
- [x] Verify S3 connection from notebook

## In Progress
- [x] Organize bucket prefixes: move CSV to `incoming/`, create `processed/`, `listings/`, `knowledge/`

## Pending

### Phase 2 — Extraction
- [x] Set up Bedrock Data Automation to extract fields from `incoming/` CSV
- [x] Define output schema: `product_name`, `category`, `material`, `dimensions`, `price`, `raw_notes`
- [ ] Write Lambda to trigger extraction on S3 upload and write JSON to `processed/`

### Phase 3 — Knowledge Base
- [x] Write brand voice guide (tone, banned phrases, formatting conventions)
- [x] Write 3–5 gold standard example listings
- [x] Upload both to `knowledge/` prefix
- [x] Create Bedrock Knowledge Base pointing at `knowledge/` (ID: B2NGDLZQGT)
- [x] Sync KB data source and test with a sample query in console

### Phase 4 — Bedrock Agent
- [x] Create Bedrock Agent with Claude Sonnet
- [x] Write agent instructions (generate title, description, bullets, SEO; never invent claims)
- [x] Attach Knowledge Base to agent
- [x] Test agent in console with a `processed/` JSON sample

### Phase 5 — Guardrails
- [x] Create Guardrail: block unverified health/safety/sustainability claims (ID: rwpfrg0rdmyq)
- [x] Attach Guardrail to Agent (output-only via apply_guardrail)
- [x] Test with deliberately incomplete product — normal passes, bad product blocked

### Phase 6 — Storefront Write-Back
- [x] Set up Shopify dev store (qebf7n-jx.myshopify.com)
- [x] Generate API credentials (client credentials flow, token stored in .env)
- [x] Write Shopify write-back function — creates products as draft
- [ ] Add Lambda as Action Group on Agent (deferred — using notebook for now)

### Phase 7 — End-to-End Wiring
- [x] Wire full pipeline into single `run_pipeline(s3_key)` function
- [x] End-to-end test: 20 rows → 14 published to Shopify as draft, 5 skipped, 1 guardrail blocked
- [ ] S3 event trigger → Lambda (deferred)

### Phase 8 — Evaluation
- [x] Build eval set of 10 products (normal + edge cases)
- [x] Score each on: factual grounding, brand tone, completeness
- [x] Document failures and fixes → docs/evaluation_results.md
- [x] Improve prompts (v2) → average score: 8.5/9

---

## Production Readiness

### Critical — pipeline doesn't work reliably without these

- [ ] **Lambda + S3 trigger** — replace notebook with a Lambda function; S3 event on `incoming/` fires the full pipeline automatically (covers deferred Phase 2 Lambda + Phase 7 wiring)
- [ ] **Idempotency** — before creating a Shopify product, check if the SKU already exists; update if yes, create if no — prevents duplicates on re-runs
- [ ] **Shopify token at runtime** — ensure `get_shopify_token()` is always called fresh in Lambda; no cached token in environment variables
- [ ] **Promote guardrail from DRAFT** — publish guardrail `rwpfrg0rdmyq` to a numbered version (`1`) so policy changes don't affect live traffic mid-run

### Security — required before touching real product data

- [ ] **AWS Secrets Manager** — move all secrets out of `.env`: AWS credentials, Shopify client ID/secret, guardrail ID → Lambda reads at runtime via `boto3`
- [ ] **IAM role for Lambda** — replace long-lived IAM user access keys with a least-privilege Lambda execution role; no `AWS_ACCESS_KEY_ID` in env vars
- [ ] **Rotate Shopify client secret** — the secret was exposed in chat; rotate it in the Shopify Dev Dashboard before production use
- [ ] **BPA-free policy decision** — TB-0092 is non-deterministically blocked/allowed by the guardrail; make a business decision and codify it in the brand guide or extraction schema

### Reliability

- [ ] **Retry + dead-letter queue** — add exponential backoff on `invoke_model` for Bedrock throttling; route permanently failed products to an SQS dead-letter queue
- [ ] **Error alerting** — CloudWatch Logs for Lambda + SNS alert to email/Slack when a run fails or guardrail block rate spikes above threshold

### Observability

- [ ] **Run-level audit log** — write a JSON summary per run to `logs/YYYY-MM-DD-HHMMSS.json` with counts of extracted / skipped / blocked / published and which SKUs landed in each bucket
- [ ] **Shopify draft review workflow** — Shopify webhook → email/Slack notification when new draft products are ready for human approval

### Lower priority (polish)

- [ ] **PDF spec-sheet support** — extend extraction to handle PDF supplier files (v2 scope, deferred from v1)
- [ ] **Eval in CI** — GitHub Actions job that runs the eval notebook on every change to prompts or gold standards
- [ ] **AWS Billing alert** — set a monthly spend threshold alert so costs don't creep silently
- [ ] **Package the pipeline** — extract notebook functions into a proper Python package for cleaner Lambda deployment

### Estimated effort

| Work | Time |
|---|---|
| Lambda + S3 trigger | ~1 day |
| Secrets Manager + IAM role | ~0.5 day |
| Idempotency + retry logic | ~0.5 day |
| Guardrail versioning + BPA policy | ~0.5 day |
| CloudWatch logging + SNS alerting | ~1 day |
| **Total to production-ready** | **~3.5 days** |
