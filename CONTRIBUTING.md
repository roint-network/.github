# Contributing to ROInt

Thanks for helping build ROInt (Real-time Olfactory Intelligence Network), an open
research project on low-cost electronic noses and a community sensor network on
Peaq. This guide applies to every repository in the
[roint-network](https://github.com/roint-network) organization unless a repository
has its own `CONTRIBUTING.md`.

## Repositories

| Repository | What it holds | Stack | Licence |
|---|---|---|---|
| `roint-user-dashboard` | Website and network server: join flow, explorer, rewards, AI, Open API | Next.js, TypeScript, MongoDB | Apache-2.0 |
| `roint-firmware` | ROInt Node firmware for ESP32 / ESP32-S3: device key, signed uploads | C++, PlatformIO | Apache-2.0 |
| `roint-sdk` | TypeScript SDK: API client, signature and proof verification, claims | TypeScript, viem | Apache-2.0 |
| `roint-sdk-python` | Python SDK `roint`: API client, proofs, datasets, pandas | Python | Apache-2.0 |
| `roint-network-core` | The ROInt Open API spec (OpenAPI 3.1) | YAML | Apache-2.0 |
| `roint-contracts` | NodeRegistry, tROINT, RewardDistributor (Peaq Agung) | Solidity, Hardhat 3 | Apache-2.0 |
| `docs` | Handbook, research plan, and protocols | Markdown | CC BY 4.0 |
| `hardware-design-files` | Node schematics and PCB designs (coming) | Not chosen yet | MIT |

The project is a **research prototype**. Please keep the "implemented vs.
proposed" distinction honest in code, UI copy, and docs. Don't describe
something as live, validated, or rewarded unless it is.

## Workflow

1. Open an issue first for anything larger than a small fix, so the approach
   can be discussed before you spend time on it.
2. Fork the repository and create a branch from `main` (see the names below).
3. Keep pull requests focused on one change. Include tests for behavior
   changes. Contract changes **must** include tests.
4. Make sure CI passes (see below).
5. Fill in the pull request template, including how you tested the change.
   Pull requests are squash-merged, so the title becomes the commit message:
   write it as a short, imperative summary ("Add sample export", not "fixes").

## Branches

`main` is the only long-lived branch. It is always releasable, protected (no
force pushes or deletion, changes through pull requests with passing CI), and
production deploys from it.

Work happens on short-lived branches from `main`, deleted after merge:

| Prefix | For |
|---|---|
| `feat/` | New features (`feat/sample-export`) |
| `fix/` | Bug fixes (`fix/offline-buffer-overflow`) |
| `docs/` | Documentation only |
| `chore/` | Dependencies, CI, tooling, refactors without behaviour change |
| `security/` | Security fixes (coordinate privately first, see [SECURITY.md](SECURITY.md)) |

## Versions and releases

Each repository is versioned on its own with [Semantic Versioning](https://semver.org):
`MAJOR.MINOR.PATCH`, and a `0.x` major while the project is a research
prototype (minor versions may change APIs).

- The version lives in the repository's manifest (`package.json`,
  `pyproject.toml`, the firmware's `ROINT_FIRMWARE_VERSION`, or the OpenAPI
  spec's `info.version`).
- A release is an annotated tag `vX.Y.Z` on a `main` commit whose CI passed,
  plus a GitHub Release with notes (what changed, anything to do when
  upgrading). Tags are never moved or deleted; a bad release is fixed by the
  next patch release.
- The website and the network server deploy continuously from `main`; they
  are tagged when they ship a notable change (for example a new API version).

## CI

Every push and pull request runs on [Woodpecker](https://ci.roint.network)
from the repository's `.woodpecker.yaml`:

1. **Secret scan** (gitleaks): any committed key, token, or password fails the
   run. A proven false positive (such as a public contract address) gets a
   `gitleaks:allow` comment on its line.
2. **Dependency and config scan** (Trivy): high and critical vulnerabilities
   that have a fix fail the run.
3. **Code scan** (Semgrep): reported for review.
4. The repository's own checks: types, lint, tests, build.

## Local checks

```sh
# TypeScript repositories
npm ci && npm run lint --if-present && npm test --if-present && npm run build

# Contracts
npm ci && npm test

# Python SDK
pip install -e ".[dev]" && pytest -q

# Firmware
pio run

# Secrets (any repository; https://github.com/gitleaks/gitleaks)
gitleaks git .
```

## Rules for secrets and data

- Never commit `.env` files, private keys, mnemonics, Wi-Fi credentials, or
  real passwords. `.env.example` files must contain placeholders only.
- Never put raw sensor readings, personal data, or precise locations on-chain.
- Testnet only: contracts in this organization are unaudited and must not be
  deployed to mainnet.

## Licensing

By contributing, you agree that your contribution is licensed under the license
of the repository you contribute to (see its `LICENSE` file).

## Security issues

Do **not** open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).
