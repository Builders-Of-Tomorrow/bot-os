# BOT OS

> A secure development governance layer that audits AI-proposed code changes through an immutable Proof Ledger and a human-in-the-loop approval gate, before any change reaches a repository.

## What is BOT OS?

BOT OS is the governance identity for the Builders of Tomorrow engineering practice. It sits between AI coding assistants and your repositories and verifies every proposed change before it can be merged.

Core capabilities:

- **Immutable Proof Ledger** — every governance event (proposal, AI review, human approval, rejection, merge, safety check) is recorded as tamper-evident evidence with a timestamp, actor, and outcome.
- **Human-in-the-Loop Approval** — no AI-proposed change is merged until a human reviewer explicitly approves it.
- **Automated Safety Verification** — branch protection and code-scanning status are continuously verified for every tracked repository, with failures surfaced immediately.
- **Write-Capability Governance** — GitHub App write access is granted one capability at a time, proposed, approved, and recorded before activation. Write access is never granted wholesale.

This repository is the **public flagship** for BOT OS. It demonstrates the governance posture and serves as the monitored identity. The internal blueprint source remains private.

## Repository posture

| Check | Status |
|---|---|
| Branch protection (`main`) | Enforced — 1 approving review, enforced on admins, no force pushes |
| Code scanning (CodeQL) | Default setup, GitHub-hosted |
| Visibility | Public |

## Governance model

See [GOVERNANCE.md](./GOVERNANCE.md) for the full governance model, the Proof Ledger, the approval workflow, and the write-capability lifecycle.

## Status

BOT OS is in active development. The governance layer, Proof Ledger, and approval surfaces are live; AI-agent write integration is gated behind human approval.
