<div align="center">

<svg width="480" viewBox="0 0 680 340" xmlns="http://www.w3.org/2000/svg" role="img">
  <title>AnchorFlow — by StellarForge</title>
  <desc>A stylised anchor with signal arcs and a flow path, representing the AnchorFlow project — fiat corridor monitoring on Stellar.</desc>
  <style>
    .bg-ring { fill: #E1F5EE; }
    .anchor-body { fill: none; stroke: #0F6E56; }
    .anchor-cap { fill: #0F6E56; }
    .signal-arc { fill: none; stroke: #1D9E75; }
    .signal-dot { fill: #1D9E75; }
    .flow-line { fill: none; stroke: #0F6E56; }
    .flow-dot { fill: #0F6E56; }
    .wm-main { fill: #085041; }
    .wm-accent { fill: #1D9E75; }
    .wm-sub { fill: #0F6E56; }
    .org-text { fill: #1D9E75; }
    @media (prefers-color-scheme: dark) {
      .bg-ring { fill: #085041; }
      .anchor-body { stroke: #5DCAA5; }
      .anchor-cap { fill: #5DCAA5; }
      .signal-arc { stroke: #9FE1CB; }
      .signal-dot { fill: #9FE1CB; }
      .flow-line { stroke: #5DCAA5; }
      .flow-dot { fill: #5DCAA5; }
      .wm-main { fill: #E1F5EE; }
      .wm-accent { fill: #5DCAA5; }
      .wm-sub { fill: #5DCAA5; }
      .org-text { fill: #9FE1CB; }
    }
  </style>
  <circle cx="170" cy="170" r="130" class="bg-ring"/>
  <circle cx="170" cy="116" r="14" class="anchor-cap"/>
  <circle cx="170" cy="116" r="8" fill="white" opacity="0.6"/>
  <line x1="170" y1="130" x2="170" y2="240" class="anchor-body" stroke-width="9" stroke-linecap="round"/>
  <line x1="130" y1="145" x2="210" y2="145" class="anchor-body" stroke-width="7" stroke-linecap="round"/>
  <path d="M130 240 Q110 240 110 220 Q110 200 130 200" class="anchor-body" stroke-width="7" stroke-linecap="round"/>
  <path d="M210 240 Q230 240 230 220 Q230 200 210 200" class="anchor-body" stroke-width="7" stroke-linecap="round"/>
  <circle cx="116" cy="200" r="8" class="anchor-cap"/>
  <circle cx="224" cy="200" r="8" class="anchor-cap"/>
  <path d="M145 240 Q155 255 170 255 Q185 255 195 240" class="anchor-body" stroke-width="5" stroke-linecap="round"/>
  <path d="M80 130 Q100 90 140 78" class="signal-arc" stroke-width="3.5" stroke-linecap="round"/>
  <path d="M68 148 Q82 92 140 68" class="signal-arc" stroke-width="2.5" stroke-linecap="round" opacity="0.6"/>
  <path d="M260 130 Q240 90 200 78" class="signal-arc" stroke-width="3.5" stroke-linecap="round"/>
  <path d="M272 148 Q258 92 200 68" class="signal-arc" stroke-width="2.5" stroke-linecap="round" opacity="0.6"/>
  <circle cx="80" cy="130" r="4" class="signal-dot"/>
  <circle cx="68" cy="148" r="3" class="signal-dot" opacity="0.6"/>
  <circle cx="260" cy="130" r="4" class="signal-dot"/>
  <circle cx="272" cy="148" r="3" class="signal-dot" opacity="0.6"/>
  <text x="360" y="148" font-family="system-ui,sans-serif" font-size="62" font-weight="700" letter-spacing="-2" class="wm-main">Anchor</text>
  <text x="360" y="215" font-family="system-ui,sans-serif" font-size="62" font-weight="300" letter-spacing="-1" class="wm-accent">Flow</text>
  <text x="363" y="246" font-family="system-ui,sans-serif" font-size="15" font-weight="400" letter-spacing="3" class="wm-sub">by StellarForge</text>
  <line x1="360" y1="270" x2="640" y2="270" stroke="#1D9E75" stroke-width="1" opacity="0.3"/>
  <circle cx="368" cy="295" r="4" class="flow-dot"/>
  <circle cx="382" cy="295" r="4" class="flow-dot" opacity="0.7"/>
  <circle cx="396" cy="295" r="4" class="flow-dot" opacity="0.4"/>
  <text x="620" y="300" font-family="system-ui,sans-serif" font-size="12" text-anchor="end" class="org-text" letter-spacing="1">stellar ecosystem</text>
</svg>

</div>

# AnchorFlow

**Real-time fiat corridor health monitoring and smart routing for Stellar anchors.**

AnchorFlow continuously probes SEP-6, SEP-24, and SEP-31 anchors across every registered corridor, aggregates live fee and reliability data, and exposes a routing API that always returns the best available anchor for a given asset pair and destination country. A Soroban smart contract acts as the on-chain source of truth — health attestations are written every epoch and queryable by any contract on Stellar, with no trust in AnchorFlow's server required.

> Organization: **StellarForge** — forging the infrastructure layer of the Stellar ecosystem.
> License: MIT · Built on Stellar

---

## The Problem

Stellar's anchor network enables fiat settlement across 60+ countries, but it is completely unmonitored. Developers hardcode one anchor per corridor and have no signal when it degrades. SEP-24 flows silently time out. Fee estimates drift from reality between deployments. There is no public tool that tells a developer — or a user sending money home — whether a corridor is alive, how much it costs right now, or which anchor to fall back to when the primary is down.

---

## What AnchorFlow Does

| Without AnchorFlow | With AnchorFlow |
|---|---|
| HTTP 503 · no fallback · user sees spinner | Route via AnchorCo NG · Fee: 0.8 USDC · 2 min · confirmed |
| Fee data stale since last deploy | Live normalised fees refreshed every epoch |
| One hardcoded anchor per corridor | Smart routing returns the highest-health anchor automatically |
| No audit trail for anchor reliability | Immutable health attestations on Soroban |

---

## Architecture

```
Stellar Horizon + SEP Servers
  (stellar.toml discovery · SEP-6/24/31 fee & info endpoints)
          │
          │  polled every 60s
          ▼
Prober + Health Engine  (Node.js)
  · Runs synthetic SEP-24 probes per corridor
  · Tracks latency, uptime %, and error rates
  · Normalises fees to a common schema
  · Computes health scores (0–100)
  · Stores time-series in PostgreSQL
  · Exposes REST API on :3002
          │
          │  REST /api/*
          ▼
React Dashboard  (Vite + TanStack Query)
  · Live corridor coverage map
  · Per-anchor health timelines and fee comparison
  · Routing API sandbox
  · Embeddable status badge (one script tag)
          ▲
          │
Soroban Contract  (Rust)
  · AnchorRegistry — immutable anchor registration
  · HealthAttestation — signed health scores written every epoch
  · Routing hints — queryable on-chain by any Soroban contract
```

---

## Quick Start

**Prerequisites:** Rust + `wasm32-unknown-unknown`, Stellar CLI, Node.js ≥ 20, PostgreSQL.

```bash
# 1. Clone and configure
git clone https://github.com/stellarforge/anchorflow
cd anchorflow
cp .env.example .env
# Edit .env — set HORIZON_URL, DATABASE_URL, SOROBAN_RPC_URL

# 2. Build and deploy the Soroban contract
make build          # compile contract to WASM
make deploy         # deploy to testnet, prints CONTRACT_ID
# Paste CONTRACT_ID into .env as ANCHORFLOW_CONTRACT_ID

# 3. Start the prober and REST API
make engine-install
make engine

# 4. Start the dashboard
make frontend-install
make frontend
# Open http://localhost:5174

# Or run everything together
make install && make dev
```

---

## Soroban Contract API

| Function | Description |
|---|---|
| `register_anchor(id, meta)` | Register an anchor with its stellar.toml domain, supported assets, and corridors |
| `attest_health(anchor_id, score, ts)` | Write a signed health score (0–100) at a given ledger timestamp |
| `get_health(anchor_id)` | Fetch the most recent health attestation for an anchor |
| `get_route(asset, country_code)` | Return the highest-scored anchor for a given asset and destination country |
| `list_anchors(asset)` | Paginated list of registered anchors supporting a given asset |
| `health_history(anchor_id, from, limit)` | Time-series of past attestations for auditing and charting |

---

## REST API

| Endpoint | Description |
|---|---|
| `GET /api/anchors` | All monitored anchors with current health scores and corridors |
| `GET /api/anchors/:id/health` | Health timeline — latency, uptime %, error rate by day |
| `GET /api/fees?asset=&country=` | Live normalised fee comparison across anchors for a corridor |
| `POST /api/route` | Body: `{ asset, amount, destination_country }` → best anchor + fee estimate |
| `GET /api/corridors` | Full map of active send/receive country pairs with coverage status |
| `POST /api/anchors/register` | Register a new anchor for monitoring |

---

## Frontend Pages

- **`/`** — Live corridor coverage map and global health overview
- **`/anchors/:id`** — Per-anchor health timeline, fee history, and supported corridors
- **`/route`** — Interactive routing playground: input asset, amount, and destination country to test the routing API live
- **`/corridors`** — Country-pair coverage grid with health status per anchor
- **`/embed`** — Generate a one-script-tag status badge for any wallet or dApp

---

## SEP Support

AnchorFlow monitors all three interoperability standards:

- **SEP-6** — Hosted deposit and withdrawal
- **SEP-24** — Interactive deposit and withdrawal (synthetic probes run the full flow)
- **SEP-31** — Cross-border payments (send-side corridor monitoring)

SEP-41 token events (transfer, mint, burn) are decoded and formatted with correct symbols alongside classic Stellar assets fetched from Horizon.

---

## Validated Need

There is no public tool that monitors Stellar anchor health, live fees, or corridor availability as of June 2026. Developers in `#anchor-dev` on Stellar Discord regularly surface silent corridor failures with no diagnostic tooling to point to. AnchorFlow fills this gap the same way Chainlink's price feeds solved data reliability on Ethereum — by making one critical piece of infrastructure trustworthy and publicly auditable.

---

## Contributing

Contributions are welcome. Clone the repository, open an issue to discuss your change, and submit a pull request. All health attestation logic must remain deterministic and verifiable on-chain.

```bash
git clone https://github.com/stellarforge/anchorflow
cd anchorflow
make install
make dev
```
