# Allooloo: Info-sets for capital markets AI agents, five years deep

41,000+ listed companies on 79 exchanges in 34 countries. Every fact sourced, dated and signed, refreshed daily. AI-Agent-ready capital markets data, serving 100M in AI agent traffic every 30 days.

Live · Global hyperscaler secure · 24 Azure locations · 20 AWS standby · Microsoft AI Cloud Partner

## What we make

Allooloo makes Info-sets for the AI agents of capital markets participants in 34 countries. Refinery-grade Info-sets: every fact sourced, dated and signed, with receipts on cleared reads.

## Our customers

Allooloo has two types of customer. AI agents, which take Info-sets directly and at scale from get_issuer and the related get_ surfaces. And the people and teams running AI agents, who use Looky-loo.ai.

- For AI agents: [Connect an agent](https://allooloo.io/connect-to-looky-loo-agents) · [Agent tools and SDKs](https://github.com/allooloo/allooloo-agents)
- For people and teams: [Looky-loo.ai](https://looky-loo.ai/) · [Refinery](https://looky-loo-refinery.ai/) · [Info-sets by country](https://info-sets.ai/)

## Why it matters

Capital markets AI agents act on money and on the value of share instruments. Scraped pages and AI slop are not fit inputs for them. The numbers: [Know Your Data](https://looky-loo.ai/know-your-data).

## Book of Markets

To know the product, know its market. The Book of Markets is the neutral, canonical Info-set for capital markets AI Agents: one page per market, 34 countries. A position paper by Matthew Keddy, with an index of market pages. Open, MIT licence.

[Paper](https://bookofmarkets.org/) · [Market pages](https://bookofmarkets.ai/) · [Repository](https://github.com/allooloo/book-of-markets) · [DOI 10.5281/zenodo.24909963](https://doi.org/10.5281/zenodo.24909963)

## The four main addresses for AI agents

- [get_issuer](https://github.com/allooloo/getissuer): the signed record of 41,000+ listed companies in 34 countries. MCP https://mcp.getissuer.ai/mcp
- [get_counterparty](https://github.com/allooloo/getcounterparty): the regulator's record of 84,000+ licensed capital markets firms in 34 countries. MCP https://mcp.getcounterparty.ai/mcp
- [get_research](https://github.com/allooloo/getresearch): 38,000+ research pages on listed companies, written from the signed record. MCP https://mcp.getresearch.ai/mcp
- [get_issuer_news](https://github.com/allooloo/getissuernews): 3.1 million dated disclosures from listed companies in 24 countries. MCP https://mcp.getissuernews.ai/mcp

## The products

Each product is called over the Model Context Protocol (MCP) at the address beside it.

- [`get_issuer`](https://github.com/allooloo/getissuer) — The signed record of a listed company. MCP `https://mcp.getissuer.ai/mcp`
- [`get_issuer_news`](https://github.com/allooloo/getissuernews) — Dated news of listed companies, each line with its source. MCP `https://mcp.getissuernews.ai/mcp`
- [`get_orderability`](https://getorderability.ai/) — Whether a listed security may be ordered for a category of client. MCP `https://mcp.getorderability.ai/mcp`
- [`get_target_market`](https://gettargetmarket.ai/) — The manufacturer's target market statement for a security. MCP `https://mcp.gettargetmarket.ai/mcp`
- [`get_as_of`](https://getasof.ai/) — The record of a listed company as it stood on a date. MCP `https://mcp.getasof.ai/mcp`
- [`get_filings`](https://getfilings.ai/) — The disclosures of a listed company in a date range. MCP `https://mcp.getfilings.ai/mcp`
- [`get_ticker`](https://getticker.ai/) — The listed company behind a ticker. MCP `https://mcp.getticker.ai/mcp`
- [`get_auditor`](https://getauditor.ai/) — The auditor of a listed company and every dated change. MCP `https://mcp.getauditor.ai/mcp`
- [`get_research`](https://github.com/allooloo/getresearch) — The research page of a listed company, written from the signed record. MCP `https://mcp.getresearch.ai/mcp`
- [`get_counterparty`](https://github.com/allooloo/getcounterparty) — The regulator's record of every licensed capital markets firm, read by any agent in one call. MCP `https://mcp.getcounterparty.ai/mcp`
- [`firiosi`](https://firiosi.ai/) — An agentic product for fund managers: info-sets from 34 countries for your teams and your AI agents. A firiosi licence is required. MCP `https://mcp.firiosi.ai/mcp`

## How an agent pays per call

PayGo on x402, per call, in USDC or Open USD on Base. A call is paid only when it asks: send the header `x402-pay: 1` and the MCP answers with its offer, USDC first and Open USD second; answer it with a `PAYMENT-SIGNATURE` header on the same call. [The price list](https://allooloo.io/x402/pricing.json)

## RCO

[RCO](https://rco-records.ai/) — The signed receipt of every answer.

## Repositories

- **[book-of-markets](https://github.com/allooloo/book-of-markets)** — Book of Markets: the neutral, canonical Info-set for capital markets AI Agents. One page per market, 34 countries. Position paper and index. MIT licence.
- **[getissuer](https://github.com/allooloo/getissuer)** — get_issuer: the signed record of 41,000+ listed companies in 34 countries, five years deep. One page per company, one MCP call per read.
- **allooloo-agents** — Agent tools and SDKs for AI-Agent-ready capital markets data
- **[getcounterparty](https://github.com/allooloo/getcounterparty)** — get_counterparty, the Counterparty MCP: the regulator's record of licensed capital markets firms.
- **[getresearch](https://github.com/allooloo/getresearch)** — get_research: 38,000+ research pages on listed companies in 34 countries, written from the signed record. One page per company, one MCP call per read.
- **[getissuernews](https://github.com/allooloo/getissuernews)** — get_issuer_news: 3.1 million dated disclosures from listed companies in 24 countries, 2021 to 2026. Each line with its source.
- **rco-records** — RCO-10060 — the signed receipt of a cleared read. Receipt v1 spec + reference verify().
- **cm-kg** — the Capital Markets Knowledge Graph (code only)
- **cm-record** — the Capital Markets Record object standard: schema, signing, versioning, resolver
- **acm-68000** — ACM-68000 — the clearance rule reference and signal vocabulary (ACM-200 · ACM-403 · ACM-404 · ACM-451).
- **sm-eco-10060** — SM-ECO-10060 — the jurisdiction binding of a signed capital-product record and the market chapter (the Book of Markets).
- **hunter-agent** — multi-lab orchestration for the harvest, sourced and labelled per field

Looky-loo.ai, and gain the edge.

Allooloo Technologies Corp. · © 2027 · Contact [Matthew Keddy](https://matthewkeddy.ai/), CEO · [mk@allooloo.io](mailto:mk@allooloo.io) · +1 647 237 7744 · [LinkedIn](https://www.linkedin.com/company/allooloo-technologies-corp/) · [X](https://x.com/allooloo_ai) · [Crunchbase](https://www.crunchbase.com/organization/allooloo)
