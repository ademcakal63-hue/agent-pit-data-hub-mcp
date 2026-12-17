# EpochRail PIT Data Hub (`com.epochrail/pit-data-hub`)

[![mcptry](https://mcptry.com/badge/com.epochrail/pit-data-hub)](https://mcptry.com/servers/com.epochrail/pit-data-hub)

Cryptographically signed (**Ed25519**), immutable **Point-in-Time (PIT)** corporate, regulatory, federal contract, workforce hiring velocity, and pre-flight verification intelligence for autonomous AI agents.

- **Website & Rail Registry:** https://epochrail.com
- **Interactive Per-Endpoint Explorer:** https://api.epochrail.com/x402/playground
- **Streamable HTTP MCP Endpoint:** `https://mcp.epochrail.com/mcp`
- **Official MCP Registry:** `com.epochrail/pit-data-hub` (`v1.0.1`)
- **Coinbase x402 Bazaar API Base:** `https://api.epochrail.com/x402/v1/*` (Base Mainnet `eip155:8453` USDC)
- **A2A Agent Card:** https://epochrail.com/.well-known/agent-card.json
- **Agent Index (`/llms.txt`):** https://epochrail.com/llms.txt
- **Ed25519 Verification Key:** https://epochrail.com/.well-known/pit-public-key.json

## Quick MCP Connection (Claude, Cursor, VS Code, Windsurf, Custom Agents)

```json
{
  "mcpServers": {
    "epochrail-pit-data-hub": {
      "type": "streamable-http",
      "url": "https://mcp.epochrail.com/mcp"
    }
  }
}
```

## 13 Read-Only Annotated MCP Tools

| Tool | Description |
|---|---|
| `get_hub_stats` | Live PIT database counts, x402 settlement telemetry, and latest Cron run per feed |
| `search_entities` | FTS5 corporate & regulatory entity cross-walk search (`2,500+` canonical entities) |
| `get_company_cross_signals` | Unified cross-feed signal bundle merging ATS + SEC + OpenFDA + ClinicalTrials + SAM.gov |
| `get_trial_diffs` | ClinicalTrials.gov protocol, completion delay, status, enrollment & sponsor diffs |
| `get_trial_history` | Complete PIT change timeline for any ClinicalTrials.gov `NCT` ID |
| `get_ats_signals` | Hiring surges, freezes, 45d+ stale/ghost-job spikes & salary shifts across `2,250+` companies |
| `get_company_hiring_velocity` | Normalized ATS snapshot & PIT timeline for a specific `platform` + `slug` |
| `get_sam_contract_diffs` | SAM.gov federal contract amendment diffs + optional USASpending incumbent lookup |
| `get_fda_sec_catalysts` | OpenFDA 5-field safety label diffs + SEC EDGAR Form 8-K high-alpha items & Form 4 XML |
| `get_agent_trust_diffs` | MCP & x402 endpoint security, tool-poisoning & schema rug-pull ledger |
| `audit_agent_endpoint` | Live pre-flight security & tool-poisoning audit for any public `https://` MCP/x402 URL |
| `verify_claim_grounding` | Deterministic zero-LLM quote, number, URL & claim hallucination gate |
| `audit_ai_crawler_access` | Live RFC 9309 `robots.txt`, `/llms.txt` & server-HTML visibility audit for AI crawlers |

## 8 Direct x402 v2 Machine-to-Machine Endpoints (Base Mainnet USDC)

No signup or API key required for autonomous agents. Every paid response carries `X-PIT-Timestamp`, `X-PIT-Key-Id`, and an Ed25519 `X-PIT-Signature`.

| Endpoint | Price (Base USDC) | Coverage |
|---|---|---|
| `GET https://api.epochrail.com/x402/v1/company/signals?q=...` | `$0.02` | Cross-feed company signal bundle (ATS + SEC + FDA + CT.gov + SAM) |
| `GET https://api.epochrail.com/x402/v1/trials/diffs` | `$0.01` | Up to 200 ClinicalTrials.gov PIT protocol diffs |
| `GET https://api.epochrail.com/x402/v1/ats/signals` | `$0.01` | Up to 200 ATS hiring velocity & ghost-job signals |
| `GET https://api.epochrail.com/x402/v1/sam/diffs` | `$0.01` | Up to 200 SAM.gov federal contract amendment diffs |
| `GET https://api.epochrail.com/x402/v1/fda/diffs` | `$0.01` | Up to 200 OpenFDA safety & SEC Form 4/8-K catalysts |
| `GET https://api.epochrail.com/x402/v1/verify/crawler?url=...` | `$0.01` | Live AI crawler `robots.txt`, `/llms.txt` & HTML visibility audit |
| `GET https://api.epochrail.com/x402/v1/trust/endpoint?url=...` | `$0.005` | Pre-flight MCP/x402 security & tool-poisoning audit |
| `GET/POST https://api.epochrail.com/x402/v1/verify/claims` | `$0.005` | Deterministic zero-LLM quote & claim hallucination gate |

The full, current list of paid routes (14 as of December 2026) is in the [playground](https://api.epochrail.com/x402/playground) and in [`/.well-known/x402`](https://api.epochrail.com/.well-known/x402).

## x402 testnet staging (Base Sepolia)

Every paid route also exists at `https://api.epochrail.com/x402-testnet/v1/*`. It runs the same middleware: x402 v2, a `PAYMENT-REQUIRED` header plus a JSON body, the Bazaar schema and settle-first. It pays in test USDC on Base Sepolia (`eip155:84532`, `0x036CbD53842c5426634e7929541eC2318f3dCF7e`) through the public x402.org facilitator.

A paid testnet call returns the route's documented sample output, not live data. Use it to test an x402 client end to end without spending real USDC.

```bash
curl -i "https://api.epochrail.com/x402-testnet/v1/trials/diffs?limit=10"   # -> 402 + PAYMENT-REQUIRED
```

## x402 conformance

On 17 December 2026 an external run of [x402-conformance](https://github.com/atsp-protocol/x402-conformance) 1.7.0 checked all 14 paid mainnet routes with one unpaid GET each. Every graded check passed. The workflow in `.github/workflows/x402-conformance-notify.yml` asks for a re-check of the testnet endpoint on each release.

## License

MIT — OpenFDA data is for informational regulatory intelligence only; do not rely on openFDA for medical care decisions.
