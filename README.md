# Agent PIT Data Hub — Remote MCP Server & Public Data Infrastructure

[![Streamable HTTP MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-38bdf8)](https://agent-data-hub.ademcakal63.workers.dev)
[![Tools](https://img.shields.io/badge/MCP%20Tools-10%20Live-34d399)](https://agent-data-hub.ademcakal63.workers.dev/v1/stats)

**Agent PIT Data Hub** is a live, zero-auth-preview remote **Model Context Protocol (MCP)** server and REST API delivering **immutable daily Point-in-Time (PIT) structured diffs** and cross-walked entity intelligence across 5 public regulatory, workforce, and agent-security datasets:

1. **ClinicalTrials.gov Protocol & Completion Date Diffs** — Tracks primary completion date delays/pull-forwards (`delayDays`), status terminations (`TERMINATED`/`SUSPENDED`/`WITHDRAWN`), enrollment shifts, primary outcome edits, eligibility changes, and sponsor/collaborator deals.
2. **ATS Hiring Velocity & Stale/Ghost-Job Signals (Greenhouse, Lever, Ashby)** — Queue-scaled daily snapshots across hundreds of verified public equities and venture-backed startups tracking hiring surges/freezes, 45d+ stale role ratios, department mix, and engineering USD salary bands.
3. **SAM.gov Federal Contracts + Amendment Diff + USASpending Incumbent Linker** — Nightly streaming `Windows-1252` bulk CSV diffing on response deadlines, set-aside flips, NAICS/PSC edits, SOW changes, and keyless USASpending incumbent awardee linking.
4. **OpenFDA Drug Safety Label Diff + SEC Form 4 / 8-K Catalysts** — 5-field OpenFDA safety label diffs (`boxed_warning`, `contraindications`, `warnings_and_cautions`, `adverse_reactions`, `drug_interactions`) paired with structured SEC 8-K high-alpha items (`1.01`, `1.02`, `1.05`, `2.02`, `4.02`, `5.02`, `8.01`) and raw Form 4 XML insider pointers.
5. **MCP, A2A & x402 Endpoint Trust & Tool-Poisoning Oracle** — Pre-flight deterministic security scanner for live Official MCP Registry & Coinbase x402 Bazaar endpoints checking prompt-injection tool poisoning, silent schema rug-pulls, `payTo` wallet swaps, price spikes, and uptime.

---

## Quick Connect (Claude Desktop, Cursor, Windsurf, LangGraph, n8n)

Add this remote Streamable HTTP server to your MCP client configuration:

```json
{
  "mcpServers": {
    "agent-pit-data-hub": {
      "type": "streamable-http",
      "url": "https://agent-data-hub.ademcakal63.workers.dev/mcp"
    }
  }
}
```

## Available MCP Tools (10 Live Tools)

| Tool | Description |
|---|---|
| `get_hub_stats` | Live PIT Data Hub counts, indexed records by source, entity count, and recent ingest runs |
| `search_entities` | FTS5 entity cross-walk search across tickers, sponsors, companies, agencies, and MCP endpoints |
| `get_trial_diffs` | Query ClinicalTrials.gov PIT protocol diffs by event type, sponsor, or timestamp |
| `get_trial_history` | Complete PIT change history & current state for any NCT ID (with live API v2 fallback) |
| `get_ats_signals` | Query ATS hiring surges, freezes, headcount deltas, stale spikes, and salary shifts |
| `get_company_hiring_velocity` | Company-level ATS snapshot (dept mix, 45d+ stale ratio, eng salary median) & PIT timeline |
| `get_sam_contract_diffs` | Query SAM.gov federal contract amendment diffs + optional USASpending incumbent lookup |
| `get_fda_sec_catalysts` | Query OpenFDA 5-field safety diffs and SEC Form 8-K / Form 4 structured catalysts |
| `get_agent_trust_diffs` | Query MCP & x402 endpoint security, tool-poisoning, schema change & uptime PIT events |
| `audit_agent_endpoint` | Pre-flight deterministic security & tool-poisoning audit for any MCP or x402 URL |

---

## On-Demand Pay-Per-Event Apify Actors (MCP & x402 Compatible)

Need high-volume bulk runs, custom filtering, or automated Apify x402 billing? Every feed is also available as a standalone Pay-Per-Event Actor on Apify Store:

- [AI Crawler Access, Server-HTML Visibility & Bot IP Verifier](https://apify.com/ademcakal_00/ai-crawler-bot-ip-verifier)
- [ClinicalTrials.gov Protocol & Completion Date Diff Monitor](https://apify.com/ademcakal_00/clinicaltrials-protocol-diff-monitor)
- [ATS Hiring Velocity, Stale Jobs & Salary Band Monitor](https://apify.com/ademcakal_00/ats-hiring-velocity-monitor)
- [MCP, A2A & x402 Endpoint Trust & Tool-Poisoning Auditor](https://apify.com/ademcakal_00/mcp-a2a-x402-trust-oracle)
- [OpenFDA Safety Label Diff & SEC Form 4 / 8-K Catalyst Monitor](https://apify.com/ademcakal_00/openfda-safety-sec-catalyst-monitor)
- [SAM.gov Federal Contracts, Amendment Diff & USASpending Linker](https://apify.com/ademcakal_00/sam-gov-contracts-amendment-diff-monitor)
- [Quote, Number & Claim Grounding Verification Gate](https://apify.com/ademcakal_00/quote-claim-hallucination-gate)

---

## Disclaimer
OpenFDA data is provided for informational regulatory intelligence only. Do not rely on openFDA to make decisions regarding medical care.
