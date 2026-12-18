# n8n RAG Pipeline with Firecrawl

Crawl a docs site with Firecrawl, chunk the Markdown by headers, embed and upsert to a vector DB — refreshed on a cron, inside your own n8n.

**Full guide:** https://compendrix.com/workflows/n8n-rag-pipeline

Import `workflow.json` into a self-hosted n8n instance, set the credentials/env vars named in the nodes, and adapt endpoints to your stack.

## Architecture

### 1. Schedule trigger (cron)

An n8n Schedule node fires the refresh (nightly or weekly). Only changed pages need re-embedding: Firecrawl returns Markdown you can hash per URL and compare with the stored hash before spending embedding tokens.

### 2. Firecrawl map + crawl

Map the target domain to list URLs, filter to the docs subtree, then start a Firecrawl crawl (1 credit per page, JS rendering included). The crawl endpoint is asynchronous: POST /v1/crawl returns a job id, so the workflow polls GET /v1/crawl/{id} until status=completed (or uses a webhook) before chunking — never pipe the job response straight into the chunker. For single pages, /v1/scrape is synchronous.

### 3. Chunk by Markdown headers

Split each page on H2/H3 headers so chunks keep topical coherence; cap chunks at ~800 tokens with 100-token overlap. Header paths (H1 > H2 > H3) go into chunk metadata for citation-grade retrieval.

### 4. Embed

Batch-embed chunks with your provider of choice. At ~5 chunks/doc and typical embedding prices this is fractions of a cent per doc; unchanged hashes skip this step entirely.

### 5. Upsert to vector DB

Upsert vectors with URL, header path and content hash as metadata into Qdrant/pgvector/Pinecone. Delete vectors whose URL disappeared from the crawl so retrieval never cites dead pages.

### 6. Query path

A separate n8n webhook embeds the question, retrieves top-k chunks with metadata filters, and answers with citations back to the source URLs.

### 7. Limitations and failure modes

Buffering 1,000 pages in one n8n execution is memory-heavy on a 2GB VPS: process the crawl in batches (Split In Batches, 50 pages) and set execution timeouts generously. Crawl jobs can stall on slow sites — cap limit, set a poll timeout, and alert instead of retrying forever. Hash-skip unchanged pages to keep embedding spend near zero on refresh.

## Cost table

| Item | Traditional | This blueprint |
|---|---|---|
| Firecrawl crawl, 1,000 docs (short pages) | - | 1,000 credits = $0.99-$3.80 by plan |
| Firecrawl crawl, 1,000 docs (JS-heavy) | - | Same 1 credit/page, JS included |
| Embeddings, ~5 chunks/doc | - | ~$0.10-$1.00 per 1,000 docs by model |
| Vector DB (self-hosted Qdrant/pgvector) | Managed vector SaaS $25+/mo | $0 marginal on the same VPS |
| Orchestration | Hosted RAG platform seats | Self-hosted n8n, flat ~$12/mo VPS |
| Total refresh, 1,000 docs | - | ~$1.10-$4.80 (Firecrawl $0.99-$3.80 + embeddings $0.10-$1.00) |

## Deploy this stack

[Deploy on n8n](https://compendrix.com/go/n8n) · [Crawl with Firecrawl](https://compendrix.com/go/firecrawl) · [APIs for your agents](https://compendrix.com/go/docs)

Some links are affiliate links — see https://compendrix.com/disclosure. It never changes your price.
