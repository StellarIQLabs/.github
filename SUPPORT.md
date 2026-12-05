# Support

## Getting Help

| Channel | Use for |
|---------|---------|
| **Docs** - [`README.md`](./README.md) + [`docs/`](./docs/) | Architecture, quickstart, API, deployment |
| **GitHub Issues** - `StellarIQLabs/<repo>` with templates | Bugs and feature requests |
| **GitHub Discussions** - `StellarIQLabs/.github` (enable per org) | Questions, ideas, show-and-tell |
| **Security** - [`SECURITY.md`](./SECURITY.md) | Private vulnerability reports only |

Before filing, check:

1.  [`docs/DEVELOPMENT_GUIDE.md`](./docs/DEVELOPMENT_GUIDE.md) - workspace + env issues
2.  [`stellariq-app/DEPLOYMENT.md`](https://github.com/StellarIQLabs/stellariq-app/blob/main/DEPLOYMENT.md) - deploying the API and web app
3.  [API reference](https://stellariq-api-p1hz.onrender.com/docs) - endpoints and rate limit tiers

## Filing an Issue - What to Include

* Repo (`stellariq-app` / `stellariq-data` / `stellariq-contract` / `stellariq-infra` / `.github`) + commit SHA
* Node / pnpm / Rust / stellar-cli versions
* `.env` keys present (never paste values) + error log excerpt
* Steps to reproduce + expected vs actual behavior

Issue templates live in `.github/ISSUE_TEMPLATE/` - they pre-fill this checklist.

## Response Expectations

* Community issues and PRs: maintainer triage within **2-3 business days**.
* Security reports: acknowledgment within **48 hours** per `SECURITY.md`.

## Versioning

`main` is active until first tagged `v*`. After MVP, releases follow `vMAJOR.MINOR.PATCH` and are noted in each repo's `CHANGELOG.md`.
