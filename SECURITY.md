# Security Policy

## Reporting a vulnerability

Please report vulnerabilities **privately** using GitHub's
[private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability):
open the affected repository's **Security** tab and choose
**Report a vulnerability**.

If you can't use GitHub's reporting, email **hello@roint.network** with the subject
"Security" and we'll arrange a private channel. Don't put exploit details in the first email.

Do not open a public issue, pull request, or discussion for a vulnerability.

Please include:

- the affected repository, file, and commit or version;
- steps to reproduce or a proof of concept;
- the impact you expect (for example, unauthorized minting, device takeover,
  or admin access).

We aim to acknowledge reports within 5 business days and will keep you updated
while we investigate and fix the issue.

## Scope

All repositories in the [roint-network](https://github.com/roint-network) organization and the
services they run: `roint.network`, `app.roint.network`, and the Open API (`/v1`). Of particular
interest:

- `roint-contracts`: node registration, chip-signature verification, reward roots and claims;
- `roint-firmware`: the chip key, credential storage, and serial and setup-hotspot commands;
- `roint-user-dashboard`: upload signature checks, Sign-In with Ethereum sessions, API keys and
  rate limits, reward calculation;
- `roint-sdk` and `roint-sdk-python`: signature, Merkle-proof, and reward-tree verification.

Out of scope: denial of service by volume, findings that need a compromised device or wallet, and
reports from automated scanners without a demonstrated impact.

## Status

ROInt is pre-release research software. The contracts are **unaudited and
testnet-only** (Peaq Agung); tROINT has no monetary value. There is no bug bounty
at this time.

Every repository's CI scans each change for committed secrets (gitleaks) and
vulnerable dependencies (Trivy) before it can deploy.
