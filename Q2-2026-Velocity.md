# Q2 2026 Velocity Report

> 398 issues closed and 321 pull requests merged from April through June 2026

---

## Summary

Across Q2 2026 (April 1 – June 30), AssemblyZero closed **398 issues** and merged **321 pull requests**, while **459 new issues** were opened. The quarter's signature was not raw throughput but a shift in *what* the fleet was building: from a workflow that produces code to an **autonomous orchestrator** that carries an idea end to end — and the session skills, governance, and hygiene needed to run it unattended.

May was the peak month by a wide margin: **224 issues closed** against April's 63 and June's 111.

---

## Monthly Velocity

```
April:  63 closed  ██████████░░░░░░░░░░░░░░░░░░░░░░░░░░░  61 PRs
May:   224 closed  ████████████████████████████████████ 176 PRs  ← peak
June:  111 closed  ██████████████████░░░░░░░░░░░░░░░░░░░  84 PRs
```

Busiest single days (issues closed): **June 1 (30)**, **May 26 (30)**, **May 31 (29)**, **May 12 (19)**, **May 10 (19)**.

---

## Themes

Theme weights below are derived from clustering the 398 closed-issue titles; an issue can touch more than one theme, so the counts overlap rather than sum.

### 1. The Orchestrator — end-to-end autonomy (~132 issues)

The dominant story of the quarter. The pipeline grew from individual workflows into a single orchestrator that runs the full chain — LLD, spec, tests, implementation, docs, and cleanup — as connected nodes. Late-quarter work hardened its weakest seam: **artifact lifecycle.** LLDs, specs, and reports were being written and filesystem-archived but never committed; worktrees persisted after merge because there was no terminal cleanup node.

| What shipped | Impact |
|---|---|
| N-node end-to-end orchestrator | Idea → merged PR without hand-offs between workflows |
| Artifact-lifecycle ADR (#1629) | LLD/spec permanent, landed via merged PR, not left untracked |
| Terminal cleanup node (#1628) | Worktrees no longer persist after PR merge |
| Finalize-stage commits (#1624–#1626) | Spec/test/LLD outputs commit to the worktree instead of vanishing |

### 2. Session Skills, Standards & Hooks (~96 issues)

The human-facing surface matured: `onboard`/pickup, `handoff`, `park`, and `cleanup` became reliable, event-ordered, and self-committing. Skills that write tracked files now commit their own writes. A family of banned-command landmines was mapped and defused across the skill templates.

| What shipped | Impact |
|---|---|
| Event-ordered pickup + read-log | "Did we work from the latest version" is now answerable |
| Skills commit their own tracked writes | No more deferred commits lost when there is no next session |
| Banned-command taxonomy (#1649, #1647, #1637) | Cleanup/handoff templates stop emitting `git branch -D` |

### 3. Gemini Verification & the Subscription Migration (~82 issues)

Cross-vendor adversarial verification stayed central, and its plumbing was simplified: multi-account API-key rotation was **removed** in favor of a subscription-only Gemini client (#1605, #1607), eliminating a whole class of credential-rotation failure modes.

### 4. Documentation & GTM (~72 issues)

The wiki, the dispatch blog pipeline, and the zero-human demo continued to fill out — including this report's predecessor, and the hardening that keeps AZ-internal content out of target repos.

### 5. Governance & Self-Authorization (~53 issues)

Cerberus auto-approval and pr-sentinel were refined, and the self-authorization loop was closed by separating the identity that opens a PR from the identity that approves it — AI-safe PR governance rather than an agent rubber-stamping itself.

### 6. Dependency Hygiene & Reliability (~47 + ~45 issues)

The Dependabot review-and-merge pipeline (test-then-approve, author-gated) matured, and reliability work absorbed retries, crash recovery, hangs, timeouts, and stagnation detection across the orchestrator.

### 7. Security & Secrets (~42 issues)

Secret-guard hardening continued, a CloudFlare Access-protected app reference architecture landed (#1663), and sensitive fleet-auth standards were pulled out of the public repo (#1665) to keep the membrane intact.

---

## Cumulative Project Metrics (June 30, 2026)

| Metric | Value |
|---|---|
| **Total issues closed** | 962 |
| **Currently open** | 146 |
| **Closure rate** | 86.8% |
| **Pull requests merged** | 658 |
| **Tests** | 6,121 across 268 test files |
| **Q2 issues closed** | 398 |
| **Q2 PRs merged** | 321 |
| **Q2 peak month** | May (224 closed) |

---

## What Changed

Q1 built AssemblyZero into a governed, secured, cost-optimized platform. Q2 pointed that platform at itself: the orchestrator now takes an issue to a merged PR without a human threading it between stages, and the quarter's later weeks were spent closing the gaps that autonomy exposes — untracked artifacts, persistent worktrees, self-approval, and banned-command landmines hiding in the skill templates. The test suite grew past six thousand cases. The system did not just move faster; it learned to finish its own work and clean up after itself.

> Issue creation (459) outran closure (398) this quarter. That is by design: the "one issue per concern" discipline splits work aggressively, so a growing open count reflects finer-grained tracking, not a widening backlog.

---

## Related

- [Metrics Dashboard](Metrics) — full project metrics
- [March 2026 Velocity](March-2026-Velocity) — the prior sprint report
- [For Enterprise Leaders](For-Enterprise-Leaders-Why-AssemblyZero) — business case
