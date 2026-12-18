# B2B Lead Enrichment Pipeline with n8n

Replace $0.40/lead enrichment platforms with a self-hosted workflow at $0.018/lead.

**Full guide:** https://compendrix.com/workflows/n8n-pipeline

Import `workflow.json` into a self-hosted n8n instance, set the credentials/env vars named in the nodes, and adapt endpoints to your stack.

## Architecture

### 1. HubSpot webhook trigger

A new demo request in HubSpot fires a webhook into your self-hosted n8n instance. No polling, no wasted credits.

### 2. Domain research via Sonar API

The corporate email domain goes to the Perplexity Sonar API for verified funding, headcount and tech stack.

### 3. LLM qualification with strict JSON schema

Raw context is passed to a frontier LLM with structured output: ICP tier, fit score and a personalized sales brief.

### 4. Write back to HubSpot in under 3 seconds

Tier, score and brief land on the contact record before your rep even opens the notification.

## Cost table

| Item | Traditional | This blueprint |
|---|---|---|
| Enrichment platform (turnkey SaaS) | $0.40 / lead | - |
| Sonar API domain lookup | - | ~$0.005 / lead |
| LLM qualification (structured output) | - | ~$0.008 / lead |
| Self-hosted n8n on a small VPS | - | ~$0.005 / lead amortized |
| Total per enriched lead | $0.40 | $0.018 |

## Deploy this stack

[Get n8n (self-hosted, free)](https://compendrix.com/go/n8n) · [1-Click Self-Host VPS](https://compendrix.com/go/vps) · [APIs for your agents](https://compendrix.com/go/docs)

Some links are affiliate links — see https://compendrix.com/disclosure. It never changes your price.
