# SEO Rank Monitor with n8n + Apify + x402 Audits

Daily SERP position tracking on a ~$5/month VPS: Apify Google SERP scraper in keyword tiers, position diff against a Postgres baseline, and on-page audits via Compendrix x402 only on pages that actually changed. Prices verified: Dec 2026.

**Full guide:** https://compendrix.com/workflows/n8n-seo-rank-monitor

Import `workflow.json` into a self-hosted n8n instance, set the credentials/env vars named in the nodes, and adapt endpoints to your stack.

## Architecture

### Schedule Trigger (keyword tiers)

Daily for tier-1 keywords, weekly for the long tail. In pay-per-event billing, frequency x keywords is the bill — tier before you scale.

### Apify Google SERP scraper

HTTP node starts the SERP actor (~$2.30/1k results) with keyword list + location/language, polls the run, fetches the dataset: keyword, position, URL, title, snippet.

### Diff vs baseline (Postgres)

Compare position per keyword against the stored baseline. Flag drops >=3 positions, exits from top 10, and new entries. Unchanged keywords cost no downstream processing.

### On-page audit via x402 (changed pages only)

For pages whose position moved, call POST https://api.compendrix.com/v1/seo-schema ($0.008 USDC per call, x402, no account) to check title/meta/JSON-LD/headings/broken links — the usual suspects behind a drop. Auditing only changed pages keeps this at cents per month.

### Alerts

Slack/email alert on position drops or broken schema, with old -> new position and the audit findings attached.

### Weekly digest + baseline update

Weekly summary of winners/losers; baseline upserted every run. Whole stack (n8n + Postgres) runs on a 4 GB VPS at ~$5/month.

## Cost table

| Item | Traditional | This blueprint |
|---|---|---|
| 50 keywords daily (1.5k SERP results/mo) | SEO suite seat $99+/mo | ~$3.45 SERP + ~$0.10 audits + $5 VPS = ~$8.55/mo |
| 500 keywords daily (15k results/mo) | SEO suite seat $99+/mo | ~$34.50 SERP + ~$1 audits + $5 VPS = ~$40.50/mo |
| 5,000 keywords daily (150k results/mo) | Agency-tier suite pricing | ~$345 SERP + ~$10 audits + $5 VPS — tier keywords weekly to cut ~7x |
| On-page audits (changed pages only) | Bundled in suite, capped by plan | $0.008/call x402, no account; ~125 audits = $1 |

## Deploy this stack

[Run it on a $5 VPS](https://compendrix.com/go/vps) · [Deploy on n8n](https://compendrix.com/go/n8n) · [SERP actor on Apify](https://compendrix.com/go/apify) · [x402 API docs](https://compendrix.com/go/docs)

Some links are affiliate links — see https://compendrix.com/disclosure. It never changes your price.
