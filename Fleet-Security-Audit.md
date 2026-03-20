# Fleet Security Audit

> 62-repository security probe and remediation

---

## Overview

In March 2026, a comprehensive security audit probed all 62 GitHub repositories under the `martymcenroe` account (#694). The audit used automated tooling (`github_protection_audit.py`) to check branch protection, PR review requirements, signed commits, rulesets, and latent exposure vectors.

Two probe runs were executed:
1. **Classic PAT probe** (#694) — discovered broad access surface
2. **Fine-grained PAT comparison** (#708) — validated the principle of least privilege

---

## Findings

| ID | Finding | Severity | Status |
|----|---------|----------|--------|
| **A04** | PR reviews not required on any repo | Critical | **REMEDIATED** — Cerberus + required reviews fleet-wide (#703) |
| **A06** | pr-sentinel check name mismatch | High | **FIXED** — exact match → contains (#704) |
| **A08** | No rulesets on any repo | Medium | **REMEDIATED** — fleet ruleset deployment (#706) |
| **A09** | Signed commits not required | Low | **ACCEPTED** — enforcement deferred for solo dev (#705) |
| **P02/P03** | Classic PAT can enumerate secret names | Medium | **MITIGATED** — fine-grained PAT for agents (#709) |
| **P16-P18** | Classic PAT has admin API access | High | **MITIGATED** — fine-grained PAT limits scope |
| **Info** | 24 repos with wikis enabled but no content | Info | **CLOSED** — wikis disabled (#707) |

**All critical findings closed within 48 hours.**

---

## Classic vs. Fine-Grained PAT (#708)

| Capability | Classic PAT | Fine-Grained PAT |
|------------|-------------|-------------------|
| Secret name enumeration | Yes | **No** |
| Admin API access | Yes | **No** |
| Workflow modification | Yes | **No** (deliberately excluded) |
| Check run creation | Yes | Yes (Cerberus needs this) |
| Repository read/write | Yes | Yes (scoped to specific repos) |

The fine-grained PAT deliberately **lacks `workflow` scope** — agents cannot modify GitHub Actions that enforce their own constraints. This is an air-gapped security model.

---

## Probe Tooling

`github_protection_audit.py` checks each repository for:

- Branch protection enabled/disabled
- Required PR reviews (count, dismiss stale reviews)
- Required status checks (which checks, strict mode)
- Signed commit requirements
- Admin enforcement (`enforce_admins`)
- Rulesets presence and configuration
- Wiki exposure (enabled but empty = latent risk)

---

## Remediation Tools

| Tool | Purpose | Issues |
|------|---------|--------|
| `deploy_auto_reviewer_fleet.py` | Deploy Cerberus workflow to all repos | #748 |
| `github_protection_audit.py` | Audit all repos for protection gaps | #694 |
| `new_repo_setup.py` | Ensure new repos get protection from day one | #698, #734 |

---

## Related

- [Branch Protection at Scale](Branch-Protection-at-Scale) — Fleet protection management details
- [Cerberus PR Governance](Cerberus-PR-Governance) — The auto-reviewer that closed A04
- [Secret Guard Architecture](Secret-Guard-Architecture) — Complementary secret protection
- [Security & Compliance](Security-Compliance) — Enterprise security posture
