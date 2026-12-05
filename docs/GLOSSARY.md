# Glossary

| Term | Meaning |
| --- | --- |
| **Campaign** | A fundraiser in the donations contract with a beneficiary, token, goal and deadline. |
| **Beneficiary** | The wallet that receives a campaign's donations, directly from the donor. |
| **Creator** | The account that opened a campaign. It can close the campaign. |
| **Receipt** | The on-chain record of one donation: campaign, donor, amount, memo, time and ledger. Ids are sequential across all campaigns. |
| **Raised** | A campaign's running total, updated by every donation. |
| **Allowlist** | The tokens the admin lets new campaigns accept. Starts with native XLM. |
| **Admin** | The account set at deploy time. It can pause donations, close campaigns and manage the allowlist, but cannot move funds. |
| **SAC** | Stellar Asset Contract: the Soroban contract for a classic Stellar asset, such as native XLM. |
| **Soroban** | Stellar's smart contract platform. |
| **Soroban RPC** | The API used to simulate and submit contract calls and to read contract events. |
| **Simulation** | Running a contract call without submitting it. Used for reads and to fill in fees before signing. |
| **Event retention** | How long RPC keeps contract events, about seven days on testnet. |
| **Indexer** | The `stellariq-data` service that copies donation events into Postgres. |
| **Cursor** | The RPC position the indexer stopped at, saved with each batch. |
| **Friendbot** | The testnet faucet that funds new accounts with test XLM. |
| **Stellar Expert** | A public block explorer used for receipt and contract links. |
