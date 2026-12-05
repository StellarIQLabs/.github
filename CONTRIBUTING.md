# Contributing to StellarIQ

Thanks for helping make charity donations on Stellar transparent.

## Where to contribute

| Area | Repo | Issues |
|------|------|--------|
| Web app, API, SDK | `StellarIQLabs/stellariq-app` | `label: app` |
| Donation event indexer | `StellarIQLabs/stellariq-data` | `label: data` |
| Donations contract | `StellarIQLabs/stellariq-contract` | `label: contract` |
| Infra, K8s, CI/CD, monitoring | `StellarIQLabs/stellariq-infra` | `label: infra` |
| Org-wide docs & health files | `StellarIQLabs/.github` (this repo) | `label: docs` |

Each issue describes the change it wants. Comment on it to get assigned before you start, and ask there if anything is unclear.

## Development setup

See `docs/DEVELOPMENT_GUIDE.md` for per-repo quickstart. Summary:

```bash
# contract
git clone https://github.com/StellarIQLabs/stellariq-contract && cd stellariq-contract
cargo test && stellar contract build

# app
git clone https://github.com/StellarIQLabs/stellariq-app && cd stellariq-app
pnpm install && pnpm dev:api   # second terminal: pnpm dev:web

# data
git clone https://github.com/StellarIQLabs/stellariq-data && cd stellariq-data
cp .env.example .env && npm install && npm test

# infra local parity
git clone https://github.com/StellarIQLabs/stellariq-infra && cd stellariq-infra
docker compose up -d
```

Prereqs: Node `>=20`, pnpm `9.15.9` (app) / npm `>=10` (data), Docker, Terraform `>=1.6` (infra), Rust + `stellar` CLI `28` (contract repo).

## Branch & commit

* Branch from `main`: `feat/<scope>-<short>` / `fix/<scope>-<short>` / `docs/<short>` / `chore/<short>`.
* Commits: Conventional Commits. Examples:
  * `feat(web): show the token symbol on the donate form`
  * `feat(donations): emit goal_reached when a campaign meets its goal`
  * `test(indexer): cover receipts replayed after a restart`
  * `docs: document the donation event layout`
  * `fix(api): handle 429 retry-after header`
* One logical change per commit. No backdated timestamps - history must be verifiable.

## Pull requests

1.  Open against `main` of the target repo.
2.  Fill the PR template (`.github/pull_request_template.md`).
3.  Link the issue (`Fixes #123`).
4.  Ensure CI is green:
    * `lint` + `typecheck` + `test` + `build`
    * infra: `terraform fmt/validate`, `k8s` dry-run where applicable
5.  Request review; address comments with fixup commits, then squash on merge.

### PR checklist (enforced by CI)

* [ ] Tests added or updated
* [ ] Docs updated if API or architecture changed
* [ ] No secrets committed (`.env` files are gitignored)
* [ ] For contract changes: `DonationError` numbers and event fields unchanged, or the change is documented in `docs/events.md`
* [ ] For API changes: OpenAPI `openapi.json` regenerated

## Code style

* TypeScript strict. Shared configs live in each repo root (`tsconfig.base.json`, `.eslintrc.cjs`, `.prettierrc.json`).
* Run `pnpm lint && pnpm typecheck && pnpm test` (app) or `npm run ...` (data) or `cargo test` (contract) before pushing.
* Pre-commit: Husky runs `lint-staged` automatically.
* Never commit `.env`, `*.pem`, or Terraform state.

## Reporting issues

Use the issue templates in `.github/ISSUE_TEMPLATE/` (bug report, feature request). Include repo, version, repro steps, and expected vs actual behavior.

## Code of Conduct

By participating you agree to `CODE_OF_CONDUCT.md`.

## License

Contributions are MIT-licensed - same as each repo's `LICENSE`.
