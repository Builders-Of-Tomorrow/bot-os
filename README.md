# BOT OS

**Secure development governance for AI-assisted software engineering.**

BOT OS is a governance layer that verifies AI-proposed code changes through an immutable Proof Ledger and a human-in-the-loop approval gate before any repository update occurs.

## Principles

- **Immutable Proof Ledger** — every governance action (proposals, reviews, approvals, rejections, merges, verifications) is recorded as tamper-evident evidence.
- **Human-in-the-loop** — no AI-proposed change reaches a repository without explicit human approval.
- **Phase 0 verification** — before the GitHub App is registered, baseline checks (Claude connection, branch protection) must pass and be recorded as immutable evidence.
- **Least-privilege writes** — write capabilities are proposed, approved, and revoked individually, never granted wholesale.
- **Auditable autonomy** — automated safety checks run on a schedule and surface failures in real time.

## Status

This repository is the **public identity and governance surface** for BOT OS. The governance engine, Proof Ledger, and blueprint source are operated privately.

## Verification

This repository is continuously verified for:
- Branch protection on `main`
- Code scanning (CodeQL)

A live governance dashboard reports the current status across all monitored repositories.

---

© Builders Of Tomorrow
