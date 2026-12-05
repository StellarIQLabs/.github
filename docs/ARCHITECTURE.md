# Architecture

StellarIQ Give has one on-chain component and three off-chain ones.

```
                    Donor wallet (Stellar Wallets Kit)
                               |
                 signs donate(donor, campaign, amount, memo)
                               v
  +-----------------------------------------------------------+
  |  donations contract (Soroban)            stellariq-contract |
  |  - transfer: donor -> campaign beneficiary (same call)      |
  |  - campaign totals, unique donor count                      |
  |  - Receipt stored, events: campaign_created, donation_made, |
  |    campaign_closed, goal_reached                            |
  +-----------------------------------------------------------+
         |  simulateTransaction (reads)        |  getEvents
         v                                     v
  +----------------------+          +--------------------------+
  | API (Fastify)        |          | indexer        stellariq- |
  | stellariq-app        |          | data: events -> Postgres  |
  | /v1/campaigns, ...   |          | campaigns, donations      |
  +----------------------+          +--------------------------+
         |
         v
  +----------------------+
  | web app (Next.js)    |
  | campaigns, donate,   |
  | receipts             |
  +----------------------+
```

## Responsibilities

| Concern | Owner | Why there |
| --- | --- | --- |
| Moving funds, campaign totals, receipts | donations contract | must be trust-minimized and verifiable by anyone |
| Building and signing the donate transaction | web app and the donor's wallet | private keys never leave the wallet |
| Current campaign and receipt data | API, read from the contract | the API is never a second source of truth |
| History, per-donor views, statistics | indexer and Postgres | scanning the chain for history on every request is slow |

## A donation, step by step

1. The web app reads the campaign from the API and shows its goal, total and deadline.
2. The donor connects a wallet. The app builds a `donate` call and simulates it
   with Soroban RPC, which fills in fees and surfaces contract errors early.
3. The wallet signs. The app submits the transaction and polls for the result.
4. The contract transfers the token from the donor to the beneficiary, updates
   the campaign, stores a `Receipt` and publishes `donation_made` (plus
   `goal_reached` when the donation meets the goal).
5. The transaction's return value is the receipt id, and the app opens the
   receipt page with a link to the transaction on Stellar Expert.
6. The indexer picks up the event and writes the donation to Postgres.

## Trust and safety

- The contract never holds funds and has no withdraw path.
- The admin can pause new campaigns and donations, and choose which tokens new
  campaigns may use. The admin cannot move anyone's funds.
- Known open risks, such as campaigns naming any beneficiary, are listed in the
  [contract security review](https://github.com/StellarIQLabs/stellariq-contract/blob/main/docs/security-review.md).

## Where to read more

| Topic | Document |
| --- | --- |
| Contract storage, errors, lifecycle | [`stellariq-contract/docs/architecture.md`](https://github.com/StellarIQLabs/stellariq-contract/blob/main/docs/architecture.md) |
| Event layout | [`stellariq-contract/docs/events.md`](https://github.com/StellarIQLabs/stellariq-contract/blob/main/docs/events.md) |
| Building donation transactions | [`stellariq-contract/docs/integration.md`](https://github.com/StellarIQLabs/stellariq-contract/blob/main/docs/integration.md) |
| Indexer guarantees and limits | [`stellariq-data/docs/indexing.md`](https://github.com/StellarIQLabs/stellariq-data/blob/main/docs/indexing.md) |
| API reference | https://stellariq-api-p1hz.onrender.com/docs |
| Deployment | [`stellariq-app/DEPLOYMENT.md`](https://github.com/StellarIQLabs/stellariq-app/blob/main/DEPLOYMENT.md) |
