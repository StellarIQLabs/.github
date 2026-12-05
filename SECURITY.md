# Security Policy

## Supported Versions

| Project | Versions | Supported |
|---------|----------|-----------|
| `stellariq-app`, `stellariq-data`, `stellariq-contract`, `stellariq-infra`, `.github` docs | `main` | Yes - only `main` receives fixes until first tagged release |
| Tagged releases `v*` (post-MVP) | latest `v*` + previous minor | Yes |

## Reporting a Vulnerability

**Do NOT open a public issue.**

Use one of these private channels:

1.  **GitHub Private Reporting** - `Security` tab -> `Report a vulnerability` on any `StellarIQLabs/*` repo (preferred, gives you a private fork + advisory draft).
2.  Email the maintainers via the contact listed on the org profile.

Include:

* Repo and commit / tag
* Steps to reproduce (PoC if possible)
* Impact assessment (data integrity, key leakage, fund risk, availability)
* Suggested fix if you have one

### What happens next

```
  Report received
      |
      v
  Triage (<48h) -> confirm severity
      |
      v
  Private fix branch -> review -> tests
      |
      v
  Coordinated release + advisory + CVE if applicable
      |
      v
  Reporter credited (if desired)
```

* We will acknowledge within **48 hours**.
* We will keep you updated on triage and timeline.
* We will credit you in the advisory unless you prefer to remain anonymous.
* We ask for **90-day coordinated disclosure**; we will ship the fix and publish the advisory on the agreed date.

## Scope & Threat Model

StellarIQ Give is **non-custodial**: it never holds private keys, and the
donations contract never holds donated funds. The security boundary is:

```
  Donor wallet (private keys) ---> web app builds an unsigned donate tx
        | signs                       | no key material
        v                             v
  Stellar Network <--- signed tx submitted from the donor's browser
        |
        v
  donations contract: transfer donor -> beneficiary, store receipt
```

What we treat as high severity:

* Private key exfiltration or signing bypass
* Tampering with the unsigned donate transaction (amount, campaign, beneficiary) without the donor noticing
* Anything that moves donated funds anywhere but the campaign beneficiary
* Wrong campaign totals, donor counts or receipts that the app presents as real
* Auth bypass, rate-limit bypass, secret leakage from `terraform/` or `kubernetes/secrets/`
* Indexer input that corrupts stored donations or campaign totals
* Remote code execution in any Docker image

Known open risks in the contract are listed in
[`stellariq-contract/docs/security-review.md`](https://github.com/StellarIQLabs/stellariq-contract/blob/main/docs/security-review.md).

## Security Hardening In-Repo

* `dependabot` + `npm audit` / `cargo audit` + image scanning in CI (`.github/workflows/security-scan.yml` in `stellariq-infra`)
* `terraform` secrets via AWS Secrets Manager, synced to K8s by `ExternalSecrets` - no secrets in git (`kubernetes/secrets/external-secrets.yaml`)
* Branch protection on `main`, signed commits encouraged
* Pre-commit: `gitleaks` style secret scan via Husky where configured

## Past Advisories

None yet - first advisories will appear as GitHub Security Advisories linked from each repo.
