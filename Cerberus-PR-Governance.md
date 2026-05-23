# Cerberus: Autonomous PR Governance

> A GitHub App that closes the human bottleneck in agent workflows

> **⚙️ For the architectural details (component breakdown, full PR-open flow, failure modes A/B/C, current fleet state, deployer tools), see [PR-Approval-Pipeline](PR-Approval-Pipeline). This page is the policy summary; that page is the engineering reference.**
>
> **Sequence diagram below was simplified for the policy view — it depicts the conceptual flow, not the actual webhook/workflow mechanics. The accurate technical sequence (showing pr-sentinel and auto-reviewer running in parallel, not serially) is in [PR-Approval-Pipeline § Architecture](PR-Approval-Pipeline#architecture-sequence).**

---

## The Problem

Branch protection requires an approving review before merge. GitHub prevents self-approval — an agent cannot approve its own PR. Without automation, every agent PR blocks until a human reviews it, destroying the value of autonomous operation.

---

## The Solution

**Cerberus-AZ** is a GitHub App that auto-approves PRs after pr-sentinel (CI check) passes (#736).

```mermaid
sequenceDiagram
    participant Agent
    participant GitHub
    participant CI as CI (pr-sentinel)
    participant Cerberus

    Agent->>GitHub: Push branch, create PR
    GitHub->>CI: Trigger checks
    CI->>CI: Validate: issue refs, commit format, PR title
    CI->>GitHub: Check passes ✓
    GitHub->>Cerberus: Webhook: check_suite completed
    Cerberus->>GitHub: Submit approving review
    Agent->>GitHub: gh pr merge --squash
```

**Approval time:** Typically 10–30 seconds after checks pass.

---

## How It Works

### pr-sentinel Validation

Before Cerberus approves, pr-sentinel mechanically validates:

| Check | Rule | Example |
|-------|------|---------|
| **Issue reference** | Every commit must include `Closes #N` | `fix: handle edge case (Closes #842)` |
| **Banned format** | Naked `(#N)` is permanently banned | `fix: handle edge case (#842)` ← BLOCKED |
| **PR title** | Must not be empty or generic | "Update" ← BLOCKED |

### Commit Standards (#851, #852, #858)

The `Closes #N` format is enforced globally:

- `Fixes #N` — purged (#858)
- `Resolves #N` — purged (#858)
- `(#N)` — permanently banned (#851)
- `Closes #N` — the ONE allowed format

This isn't a convention. It's mechanically enforced by pr-sentinel, and Cerberus won't approve if it fails.

---

## The Merge Sequence

From CLAUDE.md — the exact commands agents use:

```bash
# 1. Watch checks
gh pr checks {NUMBER} --repo martymcenroe/{REPO} --watch

# 2. Poll for Cerberus approval
while [ "$(gh api repos/martymcenroe/{REPO}/pulls/{NUMBER}/reviews \
    --jq 'map(select(.state == "APPROVED")) | length')" = "0" ]; do
    sleep 5
done

# 3. Merge
gh pr merge {NUMBER} --squash --repo martymcenroe/{REPO}
```

### What's NOT Allowed

| Forbidden | Why |
|-----------|-----|
| `--admin` | `enforce_admins` is enabled fleet-wide; the fine-grained PAT can't toggle it |
| `gh pr review --approve` | GitHub prevents self-approving your own PR |
| Ask human to approve | Cerberus exists for this |
| `--auto` | `allow_auto_merge` is `false` on all repos |

**If merge fails with "base branch policy prohibits":** Cerberus hasn't approved yet. Poll for the review. Do NOT escalate.

---

## Fleet Deployment (#748)

`deploy_auto_reviewer_fleet.py` deploys the Cerberus caller workflow to all repositories:

| Feature | Details |
|---------|---------|
| Ruleset support | Creates rulesets where branch protection rules exist |
| Fork skipping | Can't set protection on forks — skipped gracefully |
| Non-standard branches | Handles repos with `master` or other default branches |
| Dependabot auto-pass | pr-sentinel auto-passes Dependabot PRs instead of skipping (#749) |

### Check Name Fix (#742)

Original implementation used exact match on CI check name. GitHub Actions can append suffixes (e.g., `pr-sentinel / validate` vs `pr-sentinel`). Fixed to use **contains** matching.

---

## Related

- [Branch Protection at Scale](Branch-Protection-at-Scale) — Fleet protection management
- [Fleet Security Audit](Fleet-Security-Audit) — The audit that identified the need
- [Governance Gates](Governance-Gates) — Gemini review gates (pre-Cerberus)
- [Agent Instruction Hierarchy](Agent-Instruction-Hierarchy) — How agents are constrained
