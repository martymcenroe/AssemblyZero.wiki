# March 2026 Velocity Report

> 206 issues closed in 21 days across 7 capability themes

---

## Summary

From February 28 to March 20, 2026, AssemblyZero closed **206 issues** with **182 commits** across 7 major capability themes. This was the most productive sprint in the project's 68-day history.

---

## Daily Velocity

```
Feb 28:  20 ####################
Mar 01:  29 #############################
Mar 02:  24 ########################
Mar 04:  13 #############
Mar 05:   5 #####
Mar 06:  21 #####################
Mar 07:  31 ############################### ← peak
Mar 08:  11 ###########
Mar 09:   5 #####
Mar 10:   8 ########
Mar 11:   1 #
Mar 13:   2 ##
Mar 15:   6 ######
Mar 16:   1 #
Mar 18:   9 #########
Mar 19:   9 #########
Mar 20:  11 ###########
```

---

## Themes

### 1. Security Hardening (#663–#714)

| What Shipped | Impact |
|-------------|--------|
| Secret guard hooks (2 layers) | 12 of 17 bypass vectors blocked |
| Bash-gate for destructive git | `git reset --hard`, `push --force`, `branch -D` blocked |
| Fleet deployment to 4 repos | All active repos protected |
| Category taxonomy (A–E) | Systematic bypass analysis |

**Wiki:** [Secret Guard Architecture](Secret-Guard-Architecture)

### 2. GitHub Protection Audit (#694–#712)

| What Shipped | Impact |
|-------------|--------|
| 62-repo automated probe | 6 critical findings identified |
| Classic vs fine-grained PAT comparison | Validated principle of least privilege |
| Branch protection fleet deployment | All repos protected |
| 24 empty wikis disabled | Latent exposure vector closed |

**Wiki:** [Fleet Security Audit](Fleet-Security-Audit) · [Branch Protection at Scale](Branch-Protection-at-Scale)

### 3. Governance Automation (#736–#749)

| What Shipped | Impact |
|-------------|--------|
| Cerberus GitHub App | Auto-approves PRs after CI passes |
| Fleet deployment script | All repos get Cerberus |
| Check name matching fix | Contains instead of exact match |
| Dependabot auto-pass | Bot PRs don't block on pr-sentinel |

**Wiki:** [Cerberus PR Governance](Cerberus-PR-Governance)

### 4. Cost Optimization (#625, #641–#655)

| What Shipped | Impact |
|-------------|--------|
| System prompt caching | 90% savings on files 2+ |
| Haiku routing for boilerplate | 60-70% savings on routed files |
| Batch generation | ~$0.20 savings per 10-file impl |
| implement_code.py split (1,814 → 7 modules) | Unblocked caching and routing |
| Tiered retry pruning | 50-60% savings on retries |

**Wiki:** [Prompt Economics](Prompt-Economics)

### 5. Workflow Reliability (#774–#842)

| What Shipped | Impact |
|-------------|--------|
| Structured output migration (regex → JSON schema) | Eliminated parsing failures |
| WorkspaceContext refactor | Eliminated path prop-drilling bugs |
| TDD postmortem and fixes | Identified and closed remaining gaps |
| Pydantic V1 deprecation filter | Stabilized LangChain stderr |
| Full LLM call instrumentation | Every call logged with cost/tokens |

**Wiki:** [Workflow Reliability](Workflow-Reliability)

### 6. Platform Engineering (#787, #768, #734–#755)

| What Shipped | Impact |
|-------------|--------|
| WinError 206 hack (temp dir CLAUDE.md) | Windows enterprise deployment unblocked |
| Context window optimization | CLAUDE.md deduplication, reduced token burn |
| new_repo_setup.py fixes | Secret guard deployment, PAT handling |

**Wiki:** [The WinError 206 Hack](The-WinError-206-Hack)

### 7. GTM Readiness (#812–#820)

| What Shipped | Impact |
|-------------|--------|
| 9 speedrun issues opened | Zero-human demo pipeline designed |
| Blueprint input abstraction | Offline, deterministic runs |
| Presentation-grade TUI | Not raw debug logs |
| Hollywood post-production | Authentic but engaging video |

**Wiki:** [Zero-Human Demo Pipeline](Zero-Human-Demo-Pipeline)

---

## Cumulative Project Metrics (March 20, 2026)

| Metric | Value |
|--------|-------|
| **Total issues** | 566 (492 closed, 74 open) |
| **Closure rate** | 86.9% |
| **Total commits** | 911 |
| **Tests** | 5,090+ across 134 test files |
| **Average velocity** | 7.2 issues/day |
| **Peak day** | 60 (Feb 3) |
| **Days of operation** | 68 (Jan 11 – Mar 20) |

---

## What Changed

This sprint transformed AssemblyZero from a workflow orchestration tool into a **governed, secured, cost-optimized platform** with autonomous PR governance and a demo-ready pipeline. Before March: workflows worked but secrets were exposed, PRs needed human approval, prompts were unoptimized, and Windows enterprise deployment was broken. After March: defense-in-depth security, autonomous governance, 90% prompt cost savings, and cross-platform reliability.

---

## Related

- [Metrics Dashboard](Metrics) — Full project metrics
- [For Enterprise Leaders](For-Enterprise-Leaders-Why-AssemblyZero) — Business case
