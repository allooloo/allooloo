# Allooloo Technologies Corp.

AI agent products for financial services. Allooloo runs the zones of record — the datasets agents at banks, brokerages and AI labs read when they have to show where a fact came from. Where agents read the market.

## The doors, live

FOR DESKS `get_issuer` · `get_orderability` · `get_target_market` · `get_as_of` · `get_filings` · `get_ticker` · `get_auditor` · `get_research`

**get_issuer** — the capital markets issuer record. Every listed company in every market on the roster, every field sourced and read-dated, served in the issuer's own jurisdiction, callable by any agent over the Model Context Protocol (MCP) and the Agent-to-Agent protocol (A2A).

Door: `https://mcp.getissuer.ai/mcp` · Page: https://getissuer.ai

**Issuerwire** — agentic news coverage of the same issuers. Every filing and release as a signed row an agent can read, cite and pay for per call.

Door: `https://mcp.issuerwire.ai/mcp` · Page: https://issuerwire.ai

**get_research** — Data Research. One research page per listed company on the record, written from the signed record, with its as-of date and its receipt. The first line of every research page: "the record's research on the issuer — no analyst, no rating, no view."

Door and page store: https://getresearch.ai (`https://mcp.getresearch.ai/mcp`; `get_research` is also on `https://mcp.getissuer.ai/mcp`) · Shelf page: https://data-equityresearch.ai

Forwards (301, whole zone): getresearch.io · get-research.ai · get-research.com · get-research.org · get-research.io → getresearch.ai; data-equityresearch.com · data-equityresearch.org · data-equityresearch.io · dataequityresearch.ai · dataequityresearch.com · dataequityresearch.org · dataequityresearch.io → data-equityresearch.ai.

Router 0.27.0 (`get_research` on the tool list since 0.26.0) · estate build 2026-11-11.1 or later.

## The record

| | |
|---|---|
| Markets | the roster of record: `list_nodes` on `https://mcp.getissuer.ai/mcp` |
| Counts | read from the record: https://getissuer.ai · https://issuerwire.ai/facts.json · https://getresearch.ai/facts.json |
| Cadence | every week, after the Friday close — every market, Canada and Issuerwire on the same schedule |
| Residency | Microsoft Azure, one region per market, in-country; locked second copy on Amazon Web Services |

Counts move every week, after the Friday close. The live figures are at https://getissuer.ai and https://issuerwire.ai/facts.json. Public-record only. No prices, no quotes, no licensed market data.

## The duty it serves

One record, twelve names for the same duty: Know Your Product (KYP) in Canada, Regulation Best Interest in the United States, product governance in the United Kingdom and the European Union, FinSA in Switzerland, the Design and Distribution Obligations in Australia, product due diligence in Singapore. An agent that recommends, approves or trades a product cites the record it read.

- **Duty doors:** agent-kyp.ai · agent-regbi.ai · agent-prod.ai · agent-mifid.ai · agent-finsa.ai · agent-ddo.ai
- **Sovereign node pages:** ca-issuer.ai · us-issuer.ai · uk-issuer.ai · de-issuer.ai · fr-issuer.ai · nl-issuer.ai · ch-issuer.ai · au-issuer.ai · sg-issuer.ai · jp-issuer.ai · kr-issuer.ai · hk-issuer.ai
- **Standards:** kyp-model.org · issuerwire.org

## The stack

MCP — how an agent calls the record. A2A — how agents hand off. x402 — how they pay per read.

Registry: `io.github.allooloo/cm-kg` · `io.github.allooloo/issuerwire` · `io.github.allooloo/getresearch`

## Repositories

- **cm-kg** — the Capital Markets Knowledge Graph (code only)
- **cm-record** — the Capital Markets Record object standard: schema, signing, versioning, resolver
- **hunter-agent** — multi-lab orchestration for the harvest, sourced and labelled per field
- **issuerwire-door** — the Issuerwire MCP door

## Keywords

AI agents financial services · capital markets knowledge graph · MCP server · Model Context Protocol · A2A · x402 · issuer record · get_issuer · Issuerwire · agentic news coverage · KYP · Regulation Best Interest · product governance · MiFID II · DDO · continuous disclosure · ISIN · LEI · listed companies dataset · investment dealer compliance · agentic fintech · zones of record

Vancouver & Toronto, Canada · https://allooloo.ai · X: https://x.com/allooloo_ai · Microsoft AI Cloud Partner
