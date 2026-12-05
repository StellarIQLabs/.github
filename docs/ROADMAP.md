# Roadmap

StellarIQ Give runs on testnet today. This page lists what is done and what
comes next. Issue numbers refer to the repo named in each section.

## Done

- Donations contract on testnet: campaigns, direct-to-beneficiary donations,
  receipts, pause switch.
- Web app with multi-wallet donations (Freighter, Albedo, xBull, Rabet, Hana,
  LOBSTR) and public receipt pages.
- API that reads campaigns and receipts live from the contract, with OpenAPI
  docs, API keys and rate limits.
- Contract hardening in source: admin token allowlist so totals cannot be
  inflated with a fake token, and a `goal_reached` event.
- Indexer that stores donation events in Postgres, resumes from a saved cursor
  and never double counts.

## Next: testnet

| Item | Repo |
| --- | --- |
| Redeploy the contract with the allowlist and `goal_reached`, and point the app and indexer at it | contract, app, data |
| Campaign creation page and "My donations" page | app #11, #13 |
| Let creators close their campaign from the app | app #14 |
| Show the campaign token instead of hardcoded XLM | app #1 |
| Live donation feed over the WebSocket gateway | app #22 |
| SDK methods for campaigns, receipts and stats | app #9 |
| Serve donation history from the indexer | data #17 |
| Consistency check and receipt gap detection | data #18, #19 |

## Before mainnet

| Item | Repo |
| --- | --- |
| Beneficiary consent or a verified charity registry | contract #5 |
| Upgrade path and two-step admin rotation | contract #1, #2 |
| Keep campaigns and receipts from being archived | contract #9 |
| Authorization tests without mocked auth, property tests | contract #16, #24 |
| External security review | contract |
