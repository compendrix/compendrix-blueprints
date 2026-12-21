# Compendrix Blueprints

Production automation blueprints from [compendrix.com](https://compendrix.com) — sanitized n8n workflow JSON, cost tables and architecture notes. Full guides live on the site; this repo is the importable code.

## Blueprints

- [B2B Lead Enrichment Pipeline with n8n](n8n-pipeline/) — Replace $0.40/lead enrichment platforms with a self-hosted workflow at $0.018/lead. ([full guide](https://compendrix.com/workflows/n8n-pipeline))
- [n8n RAG Pipeline with Firecrawl](n8n-rag-pipeline/) — Crawl a docs site with Firecrawl, chunk the Markdown by headers, embed and upsert to a vector DB — refreshed on a cron, inside your own n8n. ([full guide](https://compendrix.com/workflows/n8n-rag-pipeline))
- [Competitor Price Monitor with n8n + Apify](n8n-competitor-price-monitor/) — Scheduled Apify product/price scraping, diff against a stored baseline, threshold alerts to Slack or email, and a weekly digest — with hash-skip so unchanged listings cost nothing to process. ([full guide](https://compendrix.com/workflows/n8n-competitor-price-monitor))
- [SEO Rank Monitor with n8n + Apify + x402 Audits](n8n-seo-rank-monitor/) — Daily SERP position tracking on a ~$5/month VPS: Apify Google SERP scraper in keyword tiers, position diff against a Postgres baseline, and on-page audits via Compendrix x402 only on pages that actually changed. Prices verified: Dec 2026. ([full guide](https://compendrix.com/workflows/n8n-seo-rank-monitor))

## Stack links

- n8n: https://compendrix.com/go/n8n
- Firecrawl: https://compendrix.com/go/firecrawl
- Apify: https://compendrix.com/go/apify
- Make: https://compendrix.com/go/make

Pay-per-call x402 micro-APIs for agents (no account, USDC on Base): https://docs.compendrix.com

MIT licensed. Some links are affiliate links — see https://compendrix.com/disclosure.
