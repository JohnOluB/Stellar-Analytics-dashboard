# stellar-analytics-dashboard

> An open-source, real-time analytics dashboard for the Stellar network —
> track TVL, active accounts, contract invocations, fees, and top dApps in one place.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Drips Wave Program](https://img.shields.io/badge/Drips-Wave%20Program-8B5CF6)](https://drips.network)

---

## Overview

`stellar-analytics-dashboard` is the missing public analytics layer for the Stellar
ecosystem. Built on Next.js 14 and powered by Stellar's Horizon API and CDP data
pipeline, it gives developers, investors, and ecosystem researchers a clean, queryable
view of network health — without needing to run their own indexer or parse raw XDR.

Self-hostable, fully open-source, and designed to be extended with new metrics by
community contributors.

---

## Technical Architecture

- **Framework:** Next.js 14 App Router with TypeScript — React Server Components
  handle data fetching and static generation for SEO-friendly metric pages;
  client components power interactive charts and filters
- **Data Sources:** Stellar Horizon REST API (`/ledgers`, `/transactions`,
  `/operations`, `/fee_stats`) and Soroban RPC for contract-specific metrics;
  Stellar CDP for historical batch data ingestion
- **Caching Layer:** Optional PostgreSQL via Prisma ORM for persisting aggregated
  metrics and reducing Horizon rate limit pressure; Redis for short-lived
  dashboard query caching
- **Charting:** Recharts for time-series visualizations (ledger close times,
  fee trends, account growth); TanStack Table for sortable paginated data tables
- **Deployment:** Vercel-ready with `next.config.js` optimized for edge caching;
  Docker Compose available for self-hosted deployments

---

## 💧 Drips Wave Program

This repository is an active participant in the
**[Drips Wave Program](https://drips.network)** — a funding mechanism that rewards
open-source contributors for resolving scoped GitHub issues with on-chain streaming
payments.

### How to Contribute & Earn

**Step 1 — Register on Drips**
Visit [drips.network](https://drips.network) and connect your Ethereum-compatible wallet
(MetaMask, Rainbow, etc.). Your wallet address is where reward streams will be sent.

**Step 2 — Browse Open Issues**
Head to the [Issues tab](../../issues). Issues are labeled by complexity tier:

| Label           | Complexity | Typical Scope                                                              |
|-----------------|------------|----------------------------------------------------------------------------|
| `drips:trivial` | Trivial    | Fix a chart label, add a loading skeleton, improve mobile layout           |
| `drips:medium`  | Medium     | New metric card, new data table, Horizon endpoint integration              |
| `drips:high`    | High       | CDP data pipeline integration, PostgreSQL caching layer, export to CSV     |

**Step 3 — Claim an Issue**
Comment `/claim` on the issue you want to work on. The maintainer will assign it.
Only one contributor may hold a claim at a time.

**Step 4 — Submit Your Work**
Open a Pull Request referencing `Closes #XX`. Ensure CI passes, components are
responsive, and new data fetching logic includes error and loading states.

**Step 5 — Get Paid**
Once your PR is merged, your wallet is registered in the Drips stream for the bounty
tied to that issue's complexity tier. Payments stream continuously.

---

## Project Structure
```
stellar-analytics-dashboard/
├── src/
│   ├── app/
│   │   ├── dashboard/        # Main overview page (TVL, accounts, fees summary)
│   │   ├── contracts/        # Soroban contract invocation metrics
│   │   ├── accounts/         # Active account growth, new account trends
│   │   └── fees/             # Fee stats, surge pricing history, base fee trends
│   ├── components/
│   │   ├── charts/           # Recharts wrappers (LineChart, BarChart, AreaChart)
│   │   ├── tables/           # TanStack Table implementations
│   │   ├── cards/            # Metric stat cards with trend indicators
│   │   └── layout/           # Sidebar, Navbar, PageHeader, ThemeToggle
│   ├── hooks/                # useHorizonStats, useContractMetrics, useFeeHistory
│   ├── lib/                  # Horizon client, RPC client, Prisma client
│   ├── utils/                # Number formatters, date helpers, XLM price fetcher
│   └── styles/               # Tailwind config, global CSS
├── scripts/                  # CDP ingestion scripts, DB seed, backfill
├── tests/
│   ├── unit/                 # Hook logic, formatters, API client mocks
│   └── integration/          # Page render tests, data fetching integration
├── public/                   # Stellar logo, favicon, OG images
├── config/                   # Zod env schemas
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

---

## Quick Start
```bash
cp .env.example .env
# Fill in: HORIZON_URL, SOROBAN_RPC_URL, DATABASE_URL (optional)

npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the dashboard.

### Key Pages
```
/dashboard          → Network overview: TVL, ledger stats, fee summary
/contracts          → Top Soroban contracts by invocation count
/accounts           → Active accounts, new signups, growth trends
/fees               → Fee history, surge pricing events, base fee tracker
```

---

## License

MIT © stellar-analytics-dashboard contributors
