# BOT OS Governance Model

BOT OS enforces a single principle: **no code change reaches a repository until it has been verified by automated safety checks and approved by a human.**

## 1. The Proof Ledger

Every governance event is appended to an immutable ledger entry. Each entry records:

- **Actor** and **actor type** (system, human, AI assistant, CI, external)
- **Action type** (proposal received, AI review, approved, rejected, merged, check result, write-capability proposed/approved/revoked, etc.)
- **Outcome** (passed, failed, rejected, pending, info)
- **Repository**, branch, and PR number, when applicable
- **Evidence** — links, verification data, or the human reviewer's note

Ledger entries are write-once. They are the source of truth for every audit, compliance report, and status dashboard.

## 2. The approval workflow

1. An AI assistant proposes a change as a pull request.
2. BOT OS ingests the proposal and runs an automated AI security review.
3. The proposal appears on the Approval Dashboard, sorted by risk level, with its branch-protection and CI status.
4. A human reviewer approves or rejects the change, recording a note and the target environment (test or production).
5. On approval, the change may be merged. The merge is recorded in the ledger.
6. Every human decision is written to the audit log with actor, repository, branch, and environment.

## 3. Automated safety verification

For every tracked repository, BOT OS continuously verifies:

- **Branch protection** on the default branch
- **Code scanning** (CodeQL / default setup) status
- **Not archived**

The first time a check transitions to failure, an alert is sent. Repositories are scored 0 to 100 based on the latest recorded check results.

## 4. Write-capability governance

The BOT OS GitHub App starts with read-only access. Each write capability (for example, `contents:write`, `pull_requests:write`) is:

1. **Proposed** — with a description and the specific scope it grants.
2. **Approved** — by a human reviewer.
3. **Activated** — and recorded in the ledger.
4. **Revocable** — at any time, with the revocation recorded.

Write access is never granted wholesale. Each capability is granted individually and recorded as immutable evidence.

## 5. Repository roles

- **Flagship (this repo)** — public, fully compliant, the monitored governance identity.
- **Blueprint** — private, the internal source. Kept private to protect intellectual property; monitored for posture but not exposed.
