# AssemblyZero Metrics

> *"Taxation, gentlemen, is very much like dairy farming. The task is to extract the maximum amount of milk with the minimum amount of moo."*
> — Lord Vetinari

---

## Executive Summary

*Current as of July 17, 2026.*

| Metric | Value |
|--------|-------|
| **Total Issues Closed** | 962 |
| **Currently Open** | 146 |
| **Closure Rate** | 86.8% |
| **PRs Merged** | 658 |
| **Total Commits (main)** | 1,286 |
| **Calendar Days** | 187 (Jan 11 – Jul 17) |
| **Average Velocity** | 5.1 closed/day |
| **Peak Day (Closes)** | 60 (Feb 3) |
| **Test Count** | 6,121 |
| **Test Files** | 268 |

**[Full Daily Activity Log →](Daily-Activity-Log)** — early daily history with visual bars.

---

## Monthly Velocity (2026)

| Month | Opened | Closed | PRs Merged | Cumulative Closed |
|-------|--------|--------|-----------|-------------------|
| January | 71 | 41 | 25 | 41 |
| February | 270 | 265 | 140 | 306 |
| March | 231 | 192 | 123 | 498 |
| April | 84 | 63 | 61 | 561 |
| May | 269 | 224 | 176 | 785 |
| June | 106 | 111 | 84 | 896 |
| July* | 77 | 66 | 49 | 962 |

*July through the 17th.*

```mermaid
xychart-beta
    title "Issues Opened vs Closed by Month (2026)"
    x-axis ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul*"]
    y-axis "Issues" 0 --> 280
    bar [71, 270, 231, 84, 269, 106, 77]
    line [41, 265, 192, 63, 224, 111, 66]
```

**Legend:** Bars = Opened, Line = Closed. Two peaks — February (the build-out) and May (the orchestrator).

---

## Cumulative Closed

```mermaid
xychart-beta
    title "Cumulative Issues Closed (2026)"
    x-axis ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul*"]
    y-axis "Total Closed" 0 --> 1000
    line [41, 306, 498, 561, 785, 896, 962]
```

**The inflection point:** February, when creation and closure both crossed 260 in a single month. This marked the transition from "building AssemblyZero" to "AssemblyZero building itself." The second wave in May was the end-to-end orchestrator (see [Q2 2026 Velocity](Q2-2026-Velocity)).

---

## Issue Lifecycle

```mermaid
pie title Issue Status Distribution (Jul 17)
    "Closed" : 962
    "Open" : 146
```

**Average time to close:** Most issues close within 24 hours of creation. The governance workflow (LLD → Gemini → Implementation → PR) typically completes in 2-4 hours for straightforward features.

---

## Cost Metrics (SHIPPED)

Per-call cost tracking is now production. Every LLM call records:

| Metric | Source | Status |
|--------|--------|--------|
| **Per-call cost** | `LLMCallResult.cost_usd` | **Live** — logged with every `[LLM]` line |
| **Cumulative session cost** | `_cumulative_cost_usd` global | **Live** — visible as `cumulative=$X.XX` |
| **Token budget usage** | `budget_summary()` | **Live** — saved to audit trail |
| **Provider pricing** | Opus $5/$25, Sonnet $3/$15, Haiku $1/$5 per M | **Configured** |
| **Cache economics** | Read: 10% of input price, Create: 125% | **Tracked** |
| **FallbackProvider savings** | CLI (free) vs API (paid) | **Tracked** |

**Budget guard:** Default `$5.00` per workflow run. Circuit breaker trips when next iteration would exceed token budget.

See: [Cost Management](Cost-Management) for the full three-layer cost control architecture.

---

## Telemetry Metrics (SHIPPED)

Telemetry events flow to DynamoDB with JSONL fallback:

| Metric | Source | Status |
|--------|--------|--------|
| **Workflow events** | `emit()` + `track_tool()` | **Live** — DynamoDB + JSONL buffer |
| **Actor attribution** | `claude` vs `human` detection | **Live** — automatic |
| **Cascade events** | Pattern detection JSONL | **Live** — `tmp/cascade-events.jsonl` |
| **Gemini API events** | Credential rotation log | **Live** — `~/.assemblyzero/gemini-api.jsonl` |
| **Audit trail** | Sequential numbered files | **Live** — `docs/lineage/active/{issue}-testing/` |

**Kill switch:** `ASSEMBLYZERO_TELEMETRY=0` disables all emission. 90-day TTL auto-expires DynamoDB records.

See: [Observability & Monitoring](Observability-and-Monitoring) for the full telemetry architecture.

---

## Cross-Project Usage

AssemblyZero is used by multiple repositories:

| Repository | Status | Issues Processed |
|------------|--------|------------------|
| **AssemblyZero** | Active | 1,108 (962 closed) |
| **Aletheia** | Active | In progress |
| **Talos** | Planned | - |

> **Note:** Cross-project metrics aggregation is tracked in [#329](https://github.com/martymcenroe/AssemblyZero/issues/329). PyGithub collection, Gemini verdict counting, and approval rate computation are now implemented.

---

## Governance Metrics

| Metric | Description | Status |
|--------|-------------|--------|
| **LLD First-Pass Rate** | % of LLDs approved on first Gemini review | **Tracked** via verdict files |
| **Revision Count** | Average revisions before approval | **Tracked** via iteration count |
| **Gate Time** | Time spent in each governance gate | **Tracked** via `StageResult.duration_seconds` |
| **Block Reasons** | Categorized reasons for BLOCK verdicts | **Tracked** via audit trail |

## Quality Metrics

| Metric | Description | Status |
|--------|-------------|--------|
| **Test Count** | Total tests across all modules | **6,121 tests** in 268 files |
| **Test Coverage** | Aggregate coverage across modules | Tracked per-issue |
| **Stagnation Events** | Iterations halted for no progress | **Tracked** via `[STAGNANT]` logs |
| **Circuit Breaker Trips** | Budget exceeded events | **Tracked** via `[CIRCUIT]` logs |

## Agent Metrics

| Metric | Description | Status |
|--------|-------------|--------|
| **Concurrent Agents** | Peak simultaneous agent count | 12+ |
| **Agent Success Rate** | % of agent tasks completing | **Tracked** via telemetry |
| **Permission Friction** | Prompts per hour by agent | **Logged** via Zugzwang |

---

## The Vetinari Index

> *"The Patrician moved a small marker on his wall map."*

Lord Vetinari tracks everything. The **Vetinari Index** is our composite health score:

```
Vetinari Index = (Closure Rate × 0.3) +
                 (First-Pass LLD Rate × 0.3) +
                 (Test Coverage × 0.2) +
                 (Agent Success Rate × 0.2)
```

**Current Index:** 0.87 × 0.3 + (estimated 0.70 × 0.3) + (0.85 × 0.2) + (0.90 × 0.2) = **0.82**

*A Vetinari Index above 0.75 indicates a well-functioning city. Above 0.85, the Patrician permits himself a thin smile. We're getting close.*

---

## The Clacks Overhead

Every metric travels the [Clacks](The-Clacks). Every issue, every verdict, every commit—passed from tower to tower, never forgotten.

```
GNU Terry Pratchett
GNU AssemblyZero Contributors
```

---

## Historical Notes

### The Great Audit of Feb 2

On February 2nd, 2026, a comprehensive audit identified 55 issues in a single day:
- Orphaned tests
- Mock-heavy test suites
- Unimplemented flags
- Silent failures

This wasn't a crisis—it was **visibility**. The audit proved the governance system works: it found problems before users did.

### The Sunday Sprint

February 3rd saw 55 issues closed—a testament to the multi-agent architecture. While [The Great God Om](The-Great-God-Om) slept (briefly), agents continued their work.

### The February Push

Between Feb 5 and Feb 26, 712 commits landed — circuit breakers, cost tracking, multi-framework test runners, telemetry, cascade prevention, end-to-end orchestration, and more. The closure rate climbed from 76.8% to 90.9%.

### The March Sprint

From February 28 to March 20, **206 issues closed** with **182 commits** across 7 major capability themes: security hardening (#663–#714), governance automation (#736–#749), prompt economics (#625, #641–#655), platform engineering (#787), workflow reliability (#774–#842), fleet security audit (#694–#712), and GTM readiness (#812–#820). Peak day: 31 closes (Mar 7). This was the most productive 3-week sprint in project history.

**[Full March 2026 Velocity Report →](March-2026-Velocity)**

### Q2 2026 (NEW)

From April through June, **398 issues closed** and **321 PRs merged** (459 opened). May led with 224 closes; the busiest days were June 1 and May 26 (30 each). The quarter's theme was autonomy: the pipeline became an **end-to-end orchestrator** that carries an issue to a merged PR unattended, and the later weeks closed the gaps autonomy exposes — untracked artifacts, persistent worktrees, self-approval, and banned-command landmines in the skill templates. The Gemini client dropped API-key rotation for subscription-only auth; the self-authorization loop was closed with separated PR identities. Cumulative: **962 closed, 146 open, 86.8% closure, 658 PRs, 6,121 tests across 268 files**.

**[Full Q2 2026 Velocity Report →](Q2-2026-Velocity)**

---

## Related

- [Measuring Productivity](Measuring-Productivity) - KPI framework
- [How the AssemblyZero Learns](How-the-AssemblyZero-Learns) - Self-improvement metrics
- [Governance Gates](Governance-Gates) - Gate performance metrics
- [Cost Management](Cost-Management) - Cost tracking metrics
- [Observability & Monitoring](Observability-and-Monitoring) - Telemetry metrics

---

*"The city worked. It was a kind of miracle, really. One of Vetinari's miracles."*
— Terry Pratchett, *Making Money*
