# AI-Agent-ready capital markets data — Allooloo

The issuer, its disclosures and whether it may be ordered, for every listed company Allooloo covers. AI-ready data for capital markets AI agents. Sourced, dated and signed. PayGo on x402, per call.

[Agent tools and SDKs](https://allooloo.io/agent-tools)

[allooloo-agents](https://github.com/allooloo/allooloo-agents)

[allooloo.io](https://allooloo.io)

## The products

- `get_issuer` — The signed record of a listed company. MCP `https://mcp.getissuer.ai/mcp`
- `get_issuer_news` — Dated news of listed companies, each line with its source. MCP `https://mcp.getissuernews.ai/mcp`
- `get_orderability` — Whether a listed security may be ordered for a category of client. MCP `https://mcp.getorderability.ai/mcp`
- `get_target_market` — The manufacturer's target market statement for a security. MCP `https://mcp.gettargetmarket.ai/mcp`
- `get_as_of` — The record of a listed company as it stood on a date. MCP `https://mcp.getasof.ai/mcp`
- `get_filings` — The disclosures of a listed company in a date range. MCP `https://mcp.getfilings.ai/mcp`
- `get_ticker` — The listed company behind a ticker. MCP `https://mcp.getticker.ai/mcp`
- `get_auditor` — The auditor of a listed company and every dated change. MCP `https://mcp.getauditor.ai/mcp`
- `get_research` — The research page of a listed company, written from the signed record. MCP `https://mcp.getresearch.ai/mcp`
- [`get_counterparty`](https://github.com/allooloo/getcounterparty) — The regulator's record of every licensed capital markets firm, read by any agent in one call. MCP `https://mcp.getcounterparty.ai/mcp`

## How an agent pays per call

PayGo on x402, per call, in USDC or Open USD on Base. A call is paid only when it asks: send the header `x402-pay: 1` and the MCP answers with its offer, USDC first and Open USD second; answer it with a `PAYMENT-SIGNATURE` header on the same call. [The price list](https://allooloo.io/x402/pricing.json)

## RCO

[RCO](https://rco-records.ai/) — The signed receipt of every answer.

## Repositories

- **allooloo-agents** — Agent tools and SDKs for AI-Agent-ready capital markets data
- **[getcounterparty](https://github.com/allooloo/getcounterparty)** — get_counterparty, the Counterparty MCP: the regulator's record of licensed capital markets firms.
- **rco-records** — RCO-10060 — the signed receipt of a cleared read. Receipt v1 spec + reference verify().
- **cm-kg** — the Capital Markets Knowledge Graph (code only)
- **cm-record** — the Capital Markets Record object standard: schema, signing, versioning, resolver
- **acm-68000** — ACM-68000 — the clearance rule reference and signal vocabulary (ACM-200 · ACM-403 · ACM-404 · ACM-451).
- **sm-eco-10060** — SM-ECO-10060 — the jurisdiction binding of a signed capital-product record and the market chapter (the Book of Markets).
- **hunter-agent** — multi-lab orchestration for the harvest, sourced and labelled per field

Allooloo Technologies Corp. · © 2027 · Contact Matthew Keddy, CEO · mk@allooloo.io · +1 647 237 7744 · [LinkedIn](https://www.linkedin.com/company/allooloo-technologies-corp/) · [X](https://x.com/allooloo_ai)
