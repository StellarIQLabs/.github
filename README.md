<p align="center"><img src="profile/assets/logo.svg" width="88" alt="StellarIQ Give logo" /></p>

# StellarIQ Give - transparent charity donations on Stellar

> **Give to a cause and see exactly where the money went.**
> Donations move straight from the donor's wallet to the charity's wallet, and
> every gift leaves a public receipt on the Stellar network.

[![Stellar](https://img.shields.io/badge/Network-Stellar%20%7C%20Soroban-000000?logo=stellar)](https://stellar.org)
[![Status](https://img.shields.io/badge/Status-Testnet-blue)](./docs/ROADMAP.md)
[![License](https://img.shields.io/badge/License-MIT-green)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

This is the organization health repo for `github.com/StellarIQLabs`. Its
`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` and templates apply to
every repo in the org.

## Live demo

| Resource | Link |
| --- | --- |
| **Web app** | https://stellariq-web.vercel.app |
| **API docs (Swagger UI)** | https://stellariq-api-p1hz.onrender.com/docs |
| **API health** | https://stellariq-api-p1hz.onrender.com/health |
| **Campaigns API** | https://stellariq-api-p1hz.onrender.com/v1/campaigns |
| **Donations contract (testnet)** | [`CBCHKIDR...F2KX`](https://stellar.expert/explorer/testnet/contract/CBCHKIDRFJ4KO2DGJEP75NJPYN65YVD6QOVVHC5IU7PRTHGHW75OF2KX) |

> The API runs on Render's free tier. A scheduled pinger keeps it awake; if it
> has slept, the first request can take up to a minute.

## Why it exists

Donors to small charities rarely see what happens to their money, and
charities spend time proving that funds arrived. On Stellar a donation can be
its own proof:

- the token moves from the donor straight to the charity's wallet, in one
  transaction the donor signs
- the contract never holds funds, so there is nothing to drain or misplace
- every donation stores a receipt and publishes an event that anyone can check
  on a block explorer

## How it works

```
  Donor wallet (Freighter, Albedo, xBull, Rabet, Hana, LOBSTR)
        |  signs donate(donor, campaign, amount, memo)
        v
  +---------------------------+
  |  donations contract       |  token transfer: donor -> beneficiary
  |  (Soroban, stellariq-     |  campaign totals updated
  |   contract)               |  Receipt stored, donation_made event
  +---------------------------+
        |                         |
        | simulated reads         | events
        v                         v
  API (stellariq-app)       indexer (stellariq-data)
        |                         |
        v                         v
  web app: campaigns,       Postgres: campaigns, donations,
  progress, receipts        history for statistics
```

More detail: [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

## Repositories

| Repo | What it holds | Stack |
| --- | --- | --- |
| [`stellariq-contract`](https://github.com/StellarIQLabs/stellariq-contract) | donations contract, deploy and verify scripts, events reference, security review | Rust, Soroban SDK, stellar-cli |
| [`stellariq-app`](https://github.com/StellarIQLabs/stellariq-app) | Next.js web app, Fastify API, TypeScript SDK, design system | TypeScript, pnpm |
| [`stellariq-data`](https://github.com/StellarIQLabs/stellariq-data) | indexer from contract events to Postgres, backfill | TypeScript, npm, Postgres |
| [`stellariq-infra`](https://github.com/StellarIQLabs/stellariq-infra) | Docker, Terraform and Kubernetes configuration | Terraform, Kubernetes |

The live demo runs on Render (API) and Vercel (web); see
[`stellariq-app/DEPLOYMENT.md`](https://github.com/StellarIQLabs/stellariq-app/blob/main/DEPLOYMENT.md).

## Quickstart

```bash
# contract
git clone https://github.com/StellarIQLabs/stellariq-contract && cd stellariq-contract
cargo test && stellar contract build

# app (API on :4000, web on :3000)
git clone https://github.com/StellarIQLabs/stellariq-app && cd stellariq-app
pnpm install && pnpm dev:api   # second terminal: pnpm dev:web

# data
git clone https://github.com/StellarIQLabs/stellariq-data && cd stellariq-data
npm install && npm test
```

Prerequisites and environment variables: [`docs/DEVELOPMENT_GUIDE.md`](./docs/DEVELOPMENT_GUIDE.md).

## Documentation

| Topic | Where |
| --- | --- |
| System architecture | [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) |
| Local development | [`docs/DEVELOPMENT_GUIDE.md`](./docs/DEVELOPMENT_GUIDE.md) |
| Roadmap | [`docs/ROADMAP.md`](./docs/ROADMAP.md) |
| Glossary | [`docs/GLOSSARY.md`](./docs/GLOSSARY.md) |
| Contract design, events, integration | [`stellariq-contract/docs`](https://github.com/StellarIQLabs/stellariq-contract/tree/main/docs) |
| Contract security review | [`stellariq-contract/docs/security-review.md`](https://github.com/StellarIQLabs/stellariq-contract/blob/main/docs/security-review.md) |
| API reference | https://stellariq-api-p1hz.onrender.com/docs |
| Indexing pipeline | [`stellariq-data/docs/indexing.md`](https://github.com/StellarIQLabs/stellariq-data/blob/main/docs/indexing.md) |

## Contributing and support

- [`CONTRIBUTING.md`](./CONTRIBUTING.md): where to start, branch and commit rules, PR checklist
- [`SUPPORT.md`](./SUPPORT.md): how to ask for help
- [`SECURITY.md`](./SECURITY.md): private vulnerability reporting
- [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)

## License

MIT, see [`LICENSE`](./LICENSE).
