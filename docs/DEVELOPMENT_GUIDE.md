# Development guide

## Prerequisites

| Tool | Version | Needed for |
| --- | --- | --- |
| Rust | stable, 1.84 or newer | `stellariq-contract` |
| `stellar` CLI | 28 | building and deploying the contract |
| Node.js | 20 or newer | `stellariq-app`, `stellariq-data` |
| pnpm | 9.15.9 | `stellariq-app` |
| npm | 10 or newer | `stellariq-data` |
| Docker | optional | Postgres for the indexer, image builds |

Everything targets **testnet** by default, and the testnet contract id is
built into each repo, so no configuration is needed to start.

## stellariq-contract

```bash
rustup target add wasm32v1-none
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
stellar contract build
```

Check the live testnet deployment without spending anything:

```bash
STELLAR_SOURCE_ACCOUNT=<any identity> ./scripts/verify.sh testnet
```

## stellariq-app

```bash
pnpm install
pnpm dev:api      # http://localhost:4000, docs at /docs
pnpm dev:web      # http://localhost:3000
pnpm lint && pnpm typecheck && pnpm test
pnpm test:e2e     # Playwright, boots the API and a production web build
```

Env templates: `apps/api/.env.example`, `apps/web/.env.example`.

## stellariq-data

```bash
cp .env.example .env
npm install
npm run lint && npm run typecheck && npm test   # tests use PGlite, no Docker needed
docker compose up -d postgres                   # for running the indexer
npm run build && node dist/apps/indexer/src/index.js
```

## Getting test XLM

The web app has a **Get test XLM** button (Friendbot). From the CLI:

```bash
stellar keys generate me --network testnet --fund
```

## Before opening a PR

Run the same checks CI runs in the repo you changed, and follow
[`CONTRIBUTING.md`](../CONTRIBUTING.md).
