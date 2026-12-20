# Competitor Price Monitor with n8n + Apify

Scheduled Apify product/price scraping, diff against a stored baseline, threshold alerts to Slack or email, and a weekly digest — with hash-skip so unchanged listings cost nothing to process.

**Full guide:** https://compendrix.com/workflows/n8n-competitor-price-monitor

Import `workflow.json` into a self-hosted n8n instance, set the credentials/env vars named in the nodes, and adapt endpoints to your stack.

## Architecture

### Schedule Trigger

n8n Schedule Trigger fires the run: daily for catalogs, hourly only for hero SKUs. Frequency multiplies the actor bill linearly, so split SKUs into tiers.

### Apify actor run

HTTP node starts a pay-per-event product/price actor (~$2.30/1k results) with the competitor URL list, then polls the run until it succeeds.

### Fetch dataset

Pull the run dataset items: SKU, title, price, currency, availability, URL, scraped-at timestamp.

### Normalize + hash

Code node normalizes prices to minor units and hashes (sku, price, availability). Unchanged hashes are skipped downstream — hash-skip keeps diff/alert volume near zero.

### Diff vs baseline

Compare against the baseline table (Postgres or n8n Data Store): new SKU, price drop, price rise, stock-out, back-in-stock.

### Threshold alerts

Only changes beyond your threshold (e.g. >=5% or >=$2) alert to Slack/email immediately, with old -> new price and the product link.

### Weekly digest + baseline update

A weekly digest summarizes all moves; the baseline is upserted every run so tomorrow's diff is against today's truth.

### Make variant (same logic, different meter)

The identical flow works in Make: Scheduler -> HTTP module (Apify run) -> Iterator over dataset items -> Data Store lookup -> filter on threshold -> Slack/email module. Watch the meter: Make charges credits per module execution, and an Iterator over 500 items runs every downstream module 500 times per cycle — a daily 500-SKU run can burn ~2,000+ credits/day. Aggregate and filter early (hash-skip before per-item modules) or keep the diff in one Code/HTTP step. Respect robots.txt and rate limits on target stores, identify your crawler honestly, and cache aggressively: price monitoring does not need second-level freshness for most catalogs.

## Cost table

| Item | Traditional | This blueprint |
|---|---|---|
| 500 SKUs, 1x/day (15k results/mo) | Price-monitoring SaaS seat pricing | ~$34.50 pay-per-event + CU |
| 500 SKUs, 1x/hour (360k results/mo) | Enterprise monitoring contract | ~$828 pay-per-event + CU — tier SKUs first |
| 50 hero SKUs hourly + 450 daily (49.5k/mo) | - | ~$114 pay-per-event + CU |
| Orchestration + baseline DB | Hosted automation credits per operation | Self-hosted n8n + Postgres on one ~$12/mo VPS |

## Deploy this stack

[Run the scraper on Apify](https://compendrix.com/go/apify) · [Deploy on n8n](https://compendrix.com/go/n8n) · [Build it in Make](https://compendrix.com/go/make) · [Self-host on a VPS](https://compendrix.com/go/vps)

Some links are affiliate links — see https://compendrix.com/disclosure. It never changes your price.
