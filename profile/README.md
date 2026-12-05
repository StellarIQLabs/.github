<p align="center">
  <img src="assets/logo.svg" width="96" alt="StellarIQ Give logo" />
</p>

# StellarIQ Labs

### Transparent charity donations on Stellar

**StellarIQ Give** lets anyone donate to a charity campaign from their own
wallet. The money goes straight to the charity's wallet in the same
transaction, and every donation leaves a public receipt on the Stellar network.
No middleman holds the funds, and anyone can check where they went.

### Live demo (testnet)

- **Web app:** https://stellariq-web.vercel.app
- **API docs (Swagger):** https://stellariq-api-p1hz.onrender.com/docs
- **Campaigns API:** https://stellariq-api-p1hz.onrender.com/v1/campaigns
- **Donations contract:** [`CBCHKIDR...F2KX`](https://stellar.expert/explorer/testnet/contract/CBCHKIDRFJ4KO2DGJEP75NJPYN65YVD6QOVVHC5IU7PRTHGHW75OF2KX)

### How it works

```
  Donor wallet (Freighter, Albedo, xBull, ...)
        |  signs one transaction
        v
  donations contract  --->  token moves donor -> charity wallet
        |                    receipt stored + donation_made event
        |
        +--> API reads campaigns and receipts --> web app
        +--> indexer stores events in Postgres for history and stats
```

### Repos

| Repo | Role |
|------|------|
| [`stellariq-contract`](https://github.com/StellarIQLabs/stellariq-contract) | Soroban donations contract, deploy and verify scripts, security review |
| [`stellariq-app`](https://github.com/StellarIQLabs/stellariq-app) | Web app, API, SDK and design system |
| [`stellariq-data`](https://github.com/StellarIQLabs/stellariq-data) | Indexer that stores donation events in Postgres |
| [`stellariq-infra`](https://github.com/StellarIQLabs/stellariq-infra) | Docker, Terraform and Kubernetes configuration |
| [`.github`](https://github.com/StellarIQLabs/.github) | Org health files and shared docs |

### Contributing

Issues labelled `good first issue` and `help wanted` are open across the repos.
Read [`CONTRIBUTING.md`](https://github.com/StellarIQLabs/.github/blob/main/CONTRIBUTING.md)
to get started.
