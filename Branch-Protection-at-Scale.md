# Branch Protection at Scale

> Securing 62 repositories with automated audit and remediation

---

## The Challenge

Managing branch protection rules across 62 GitHub repositories manually is unsustainable. Drift is inevitable — new repos get created without protection, existing repos have inconsistent settings. The only solution is automated audit and fleet-wide deployment.

---

## Audit Tooling (#694)

`github_protection_audit.py` probes every repository for:

| Check | What It Looks For |
|-------|-------------------|
| Branch protection | Enabled/disabled on default branch |
| Required PR reviews | Review count, dismiss stale reviews |
| Required status checks | Which checks, strict mode |
| Signed commits | Commit signature requirements |
| Admin enforcement | `enforce_admins` flag |
| Rulesets | Presence and configuration |
| Wiki exposure | Enabled but empty (latent disclosure risk) |

---

## Findings and Remediation

| Finding | Severity | Remediation | Issue | Status |
|---------|----------|-------------|-------|--------|
| No PR reviews required | Critical | Cerberus + required reviews fleet-wide | #703 | **CLOSED** |
| pr-sentinel check name mismatch | High | Exact match → contains matching | #704 | **CLOSED** |
| No rulesets on any repo | Medium | Fleet ruleset deployment via script | #706 | **CLOSED** |
| Signed commits not required | Low | Deferred — low risk for solo developer | #705 | **ACCEPTED** |
| Classic PAT enumerates secret names | Medium | Fine-grained PAT for all agent operations | #709 | **MITIGATED** |
| 24 repos with empty wikis | Info | Wikis disabled to close disclosure vector | #707 | **CLOSED** |

---

## Fleet Deployment

### `deploy_auto_reviewer_fleet.py` (#748)

Deploys the Cerberus caller workflow to all repositories:

| Feature | Details |
|---------|---------|
| **Ruleset support** | Creates rulesets where branch protection rules exist |
| **Fork skipping** | Can't set protection on forks — skipped gracefully |
| **Non-standard branches** | Handles repos with `master` or other default branches |
| **Patent-general handling** | Special case for repos with unique structure |

### `new_repo_setup.py` (#698, #734)

Ensures new repos get protection from day one:

| Step | What It Does |
|------|-------------|
| Create repo | `gh repo create` with correct license and settings |
| Set branch protection | Required reviews, status checks, admin enforcement |
| Deploy secret guards | `secret-guard.sh` and `secret-file-guard.sh` |
| Deploy Cerberus workflow | Auto-reviewer caller action |
| Set `pull.rebase = true` | Prevent merge commits |

### `git pull.rebase = true` (#723)

Set globally across all 62 repos AND added to `new_repo_setup.py` for future repos. Prevents merge commits from polluting history.

---

## Runbooks

| Runbook | Content | Issue |
|---------|---------|-------|
| **0926** | Branch protection setup for new repos — UI order, Cerberus fleet-wide, approvals fix | #719, #758 |
| **0927** | New repo human steps checklist — full `.pem` walkthrough for Cerberus secret deployment | #760, #765 |

---

## Related

- [Fleet Security Audit](Fleet-Security-Audit) — The audit that identified these gaps
- [Cerberus PR Governance](Cerberus-PR-Governance) — The auto-reviewer deployed fleet-wide
- [Security & Compliance](Security-Compliance) — Enterprise security posture
