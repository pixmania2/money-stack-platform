# money-stack-platform

> Shared infrastructure for the **Money Stack**: a set of fintech services (ledger, AP agent, matching engine, MCP server, underwriting, ISO 20022, fraud) running inside a self-built, clearly **simulated** financial ecosystem that speaks real protocols.

**Status:** 🚧 setting up.

| Folder | Contents |
|--------|----------|
| `docker-compose.yml` | local stack: Postgres 16, Grafana LGTM (OTel), Redpanda (profile `events`) |
| `contracts/` | OpenAPI specs, event schemas (CloudEvents), port definitions shared by all services |
| `sim/` | simulated counterparties: scenario runner, banks, payment switch, market, clearing, AA, e-invoice portal |
| `worldgen/` | seeded synthetic population and businesses |
| `docs/adr/` | platform decisions |

## Quick start
```bash
cp .env.example .env
docker compose up -d                       # postgres + observability
docker compose --profile events up -d      # + redpanda and console
psql "postgresql://money:money@localhost:5433/money"
```
Grafana: http://localhost:3000 · Redpanda Console: http://localhost:8080

## Repositories
| Repo | What |
|------|------|
| bahi | double-entry ledger + reconciliation (Go) |
| munshi | AI accounts-payable agent + GST e-invoicing |
| tez | matching engine + pre-trade risk (Rust) |
| hisaab-mcp / fineval | finance MCP server / agent benchmark |
| saakh | Account Aggregator underwriting (sandbox) |
| sandesh | ISO 20022 payment processing |
| kavach | real-time fraud detection |

---
Everything here is synthetic and simulated, for learning and demonstration. No real institutions, customers or data.
