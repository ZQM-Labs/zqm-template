# ZQM House Template
<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs — Z's Quests & Mischief</strong><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">GitHub</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

The **ZQM repository template for GitHub governance, documentation, and CI defaults** shared by ZQM Computing and ZQM Labs. It provides reusable repository scaffolding, security and community standards, and documentation checks so new projects begin with consistent contribution and validation practices. Template presence does not guarantee that every consuming repository has adopted or enabled each workflow.

## Repository role and status

**Status:** Active, public. Documented verdict (2026-10-19 estate audit): **KEEP**.

**What this repository is:** The shared starting point for new repositories in both ZQM accounts — governance and CI boilerplate, secret scanning, community standards, and the brand/README conventions every other repo is measured against.

**What it contributes:**

- The governance baseline for the estate: repos across ZQM-Labs and ZQM-Computing were created from, or aligned to, this template, and its `docs/CONTINUITY-BASELINE.md` defines the service, data, release, and recovery gates the estate follows.
- The community-health source the ZQM-Labs org profile links to directly: the org's Contributing Guidelines, Security Policy, and Code of Conduct links resolve to files in this repository.
- The prose/documentation CI conventions (including `scripts/check_docs.py`) reused across the estate's repositories.

**Why it is not a deletion candidate:** Deleting it would break the org profile's community links, remove the `gh repo create --template ZQM-Labs/zqm-template` flow, and orphan the documented governance baseline. It is a public brand/governance surface, not scaffolding.

**Placement:** ZQM-Labs (org-level template shared by both accounts).

**Canonical status (2026-11-16):** This repo is canonical for governance, community-health, prose/documentation, and brand/README conventions. CI and security templates canonicalize in the private `ZQM-Computing/zqm-github-templates` repository, which is the sole home of the vendored supply-chain scanner (`.github/scripts/zqm_supply_chain_scanner.py`) and its SARIF/code-security workflow. The inline dependency audits in this repo's `supply-chain-scan.yml` (direct `pip-audit`, `npm audit`, `govulncheck`) remain a separate, stricter gate for repos that want no vendored scanner.

## Included

- Conditional CI for Python, Node.js, and Go projects; tests run only when
  discoverable tests or configured test scripts exist.
- CodeQL that detects supported source languages and skips content-only repos.
- A single Gitleaks secret scan.
- Native dependency audits for declared Python, npm, and Go dependencies.
- Community standards, issue forms, pull-request guidance, and Dependabot.
- Brand and README conventions in [docs/BRAND-AND-README.md](docs/BRAND-AND-README.md).
- Service, data, release and recovery gates in [docs/CONTINUITY-BASELINE.md](docs/CONTINUITY-BASELINE.md).

This template intentionally does not include a generic GitHub Pages deploy:
production sites must define their own deployment target and workflow.

It also intentionally excludes generic payment or fulfillment automation. A product
repository must implement and review its own payment-provider webhook, verify payment
state server-side, enforce idempotency, and deliver downloads through an authorized
private path. Do not use issue labels or issue comments as proof of payment, and do
not add a fulfillment workflow until its end-to-end path has been tested in the
provider's test mode.

## Quick start

```bash
gh repo create ZQM-Computing/my-new-repo --template ZQM-Labs/zqm-template --public
```

## Usage

Create a new repository from this template (Use this template → Create a
new repository), then replace the placeholder content with your project —
keep the structure, community-health files, and workflows intact so the
new repo starts at the house standard.

## Related repositories

- [ZQM Computing](https://github.com/ZQM-Computing)
- [ZQM Labs](https://github.com/ZQM-Labs)
- [zqmlabs.com](https://zqmlabs.com)

## Installation

Use this template to create a new repository (GitHub 'Use this template'); no installation.

## Validation

The CI workflow runs `python scripts/check_docs.py` to check the root README,
relative Markdown links, hard-coded repository counts, and workflow badge
identity. Run the same check locally before opening a pull request:

```bash
python scripts/check_docs.py
```

The optional `.zqm-repo.yml` manifest records the canonical GitHub slug, display name, and any intentional aliases; CI checks it against the actual repository and README title. Update that manifest when creating a repository from this template.

The checker uses only the Python standard library. It does not fetch external
URLs or prove that external services are live; review deployment and external
links separately when they are operationally important.

## License

MIT — see LICENSE.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. The private institutional source is intentionally not linked from this public repository. If the required context is unavailable, affected work is blocked. Preserve this repository's published contribution guidance; use branches and pull requests for material changes. No merge or deployment is implied by this notice.
