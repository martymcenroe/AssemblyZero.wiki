# State of Activation

The AssemblyZero wiki has 55 pages describing workflows, principles, characters, and systems. A reader landing on the wiki cannot tell from any one page whether the thing it describes is **currently wired into a code path that runs**, **present but not currently invoked**, **superseded and left as a pointer**, **described but never built**, or **a metaphor with no specific code behind it**.

This page is the inventory. Each substantive wiki page is mapped to its actual state in the code, as of 2026-06-06.

The labels:

- **Active** — code is wired into a workflow path that runs in current sessions, recent commits, callers exist.
- **Dormant** — entry point exists and is functional; integration test or skill points at it; no scheduled invocation or current caller activity. Could be revived without rewriting.
- **Historical / consolidated** — built; superseded by a sibling system or merged into another page; the wiki page may exist as a pointer.
- **Aspirational** — described but no specific code module implements it (or only stubs exist).
- **Chronicle** — Discworld-named or narrative page; may reference a real workflow (in which case the workflow's own status applies) or may be pure metaphor.
- **Reference** — documentation page (concept lookup, tool list, architecture); not a code module itself.
- **Framing** — audience-keyed positioning page (Home, audience landing, security overview). No specific code backing; communicates AssemblyZero rather than documenting an implementation.
- **Metrics** — static data snapshot (daily activity log, velocity report). Manually curated; no automated sync pipeline.

---

## Active

Code wired into current workflow paths, recent commits, real callers.

| Page | Underlying code | Last code touch | Note |
|---|---|---|---|
| [[Multi-Agent-Orchestration]] | `assemblyzero/workflows/orchestrator/`, `assemblyzero/workflows/parallel/` | 2026-05-29 | LangGraph state machine, ~96 StateGraph uses across codebase |
| [[The-Pipeline]] | `tools/run_requirements_workflow.py`, `tools/run_implementation_spec_workflow.py`, `tools/run_implement_from_lld.py` | 2026-06-01 | Three-stage pipeline operational |
| [[Implementation-Workflow]] | `tools/run_implement_from_lld.py`, `assemblyzero/workflows/implementation/` | 2026-05-11 | Stage of the Pipeline |
| [[Requirements-Workflow]] | `tools/run_requirements_workflow.py`, `assemblyzero/workflows/lld/` | 2026-05-09 | LLD generation gate |
| [[End-to-End-Orchestration]] | `assemblyzero/workflows/orchestrator/`, `tools/orchestrate.py` | 2026-06-01 | Repo-aware end-to-end wrapper |
| [[Zero-Human-Demo-Pipeline]] | `tools/speedrun_*.py` (reset, overlay, summarize), `assemblyzero/workflows/orchestrator/` | 2026-05-09 | Speedrun instrumentation — laps, classifier, reset (issues #812–#820) |
| [[Worktree-Isolation]] | Per-workflow `git worktree add`/`remove`; `tools/archive_worktree_lineage.py` | 2026-04-18 | Non-optional; used live for every PR in tonight's session |
| [[Cerberus-PR-Governance]] → [[Closing-the-Agent-Self-Authorization-Loop]] | `sentinel/src/`, `tools/deploy_cerberus_secrets.py`, `.github/workflows/auto-reviewer.yml` | 2026-06-02 | Page consolidated into Closing-the-Agent-Self-Authorization-Loop; code is fleet-live |
| [[PR-Approval-Pipeline]] → [[Closing-the-Agent-Self-Authorization-Loop]] | Same as above | 2026-06-02 | Same consolidation |
| [[Closing-the-Agent-Self-Authorization-Loop]] | Same as above | 2026-06-02 | The canonical page; production-live across 60+ repos |
| [[Branch-Protection-at-Scale]] | `tools/new_repo_setup.py`, `tools/audit_fleet_branch_protection.py`, `tools/deploy_auto_reviewer_fleet.py` | 2026-06-04 | Tonight's PR #1544 touched `new_repo_setup.py`'s Cerberus default |
| [[Dependabot-Pipeline]] | `tools/dependabot_review.py`, `.github/workflows/auto-reviewer.yml` | 2026-05-30 | Daily fleet sweep; `.claude/skills/dependabot.md` |
| [[Secret-Guard-Architecture]] | `.claude/hooks/secret-file-guard.sh`, `.claude/hooks/bash-gate.sh` | 2026-03-09 | Hooks wired via `~/.claude/settings.json`; 12 of 17 bypass surfaces blocked |
| [[Safety-and-Guardrails]] | `.claude/hooks/bash-gate.sh`, `assemblyzero/core/llm_provider.py` | 2026-03-07 | Banned-list enforcement; circuit breaker; budget limits |
| [[Permission-Friction]] | `.claude/hooks/bash-gate.sh`, `.claude/skills/friction.md`, `.claude/skills/fewer-permission-prompts.md` | 2026-03-07 | Active skill pair for transcript mining |
| [[Fleet-Security-Audit]] | `tools/audit_fleet_branch_protection.py`, `tools/deploy_auto_reviewer_fleet.py` | 2026-05-12 | Auto-reviewer skips dependabot; fleet audit ongoing |
| [[Governance-Gates]] | `assemblyzero/workflows/lld/`, `assemblyzero/workflows/orchestrator/` | 2026-06-01 | LLD review gate enforced in orchestrator |
| [[Gemini-Verification]] | `assemblyzero/workflows/lld/nodes/`, `assemblyzero/core/gemini_client.py` | 2026-06-01 | Gemini verdict feedback loop active |
| [[LangGraph-Evolution]] | `assemblyzero/workflows/orchestrator/`, `assemblyzero/nodes/` | 2026-06-01 | Production orchestrator; ~96 StateGraph uses |
| [[Workflow-Reliability]] | `assemblyzero/core/llm_provider.py`, `assemblyzero/nodes/`, runbooks `0935-*` | 2026-05-27 | Structured JSON schemas; mergeable-state-behind recovery |
| [[Prompt-Economics]] | `assemblyzero/core/claude_client.py`, `assemblyzero/core/llm_provider.py` | 2026-03-19 | Cache control active; structured output schemas |
| [[Cost-Management]] | `assemblyzero/core/llm_provider.py`, `assemblyzero/telemetry/cost.py` | 2026-06-01 | Cost tracking, circuit breaker present |
| [[The-WinError-206-Hack]] | `assemblyzero/core/llm_provider.py` (`SYSTEM_PROMPT_CLI_LIMIT=20K`) | 2026-06-01 | Workaround live in `ClaudeCLIProvider.invoke()` |
| [[Observability-and-Monitoring]] | `assemblyzero/telemetry/`, `assemblyzero/hooks/` | 2026-05-12 | Cascade events to absolute path; circular-import fix |
| [[Concept-Field-Guide]] | (this wiki — see [[Concept-Field-Guide]]) | 2026-06-05 | Reference page shipped this session, 30 entries |
| [[RAG-and-Beyond]] | `assemblyzero/rag/`, `assemblyzero/workflows/implementation_spec/nodes/analyze_codebase.py`, `assemblyzero/workflows/testing/nodes/implementation/context.py` | 2026-06-05 | ⚠ RETIRED 2026-07-06 (ADR-0223) — the vector-RAG subsystem (`assemblyzero/rag/`) was removed; LLD grounding is now Tiphys (structural interface-map). Page kept for depth |
| Ponder Stibbons (rules) | `assemblyzero/workflows/requirements/nodes/ponder.py`, `ponder_rules.py` | (active in requirements workflow) | Wired into the LLD generation graph; **see Dormant below for the page itself** |

---

## Dormant

Code is present, entry points work, integration tests exist — but nothing currently invokes the code path on a schedule or in a running workflow.

| Page | Underlying code | Last code touch | Note |
|---|---|---|---|
| [[DEATH]] (page) | `assemblyzero/workflows/death/` (`age_meter.py`, `drift_scorer.py`, `hourglass.py`, `reconciler.py`, `skill.py`) | 2026-05-12 | Real workflow with 6 modules + skill; recent touch was path relocation (#1151), not feature work. `data/hourglass/history.json` keeps appearing dirty across handoff logs — something writes to it, but no scheduled DEATH invocation found. |
| [[The-Scout-External-Intelligence-Gathering-Workflow]] | `tools/run_scout_workflow.py`, `assemblyzero/workflows/scout/` | 2026-03-18 | CLI entry exists; workflow dir exists; no recent invocation. `.claude/skills/deep-research.md` provides similar functionality and may have superseded the in-graph Scout. |
| [[Verdict-Analyzer---Template-Improvement-from-Gemini-Verdicts]] | `tools/verdict-analyzer.py`, `tools/verdict_analyzer/`, `tools/mine_verdict_patterns.py` | 2026-03-01 (#308) | Mining tool exists; consumer (Ponder rules) is active — but the analyzer itself hasn't been touched since the original feature commit. Consumer may or may not be receiving fresh mined patterns. |
| [[Ponder-Stibbons]] (page) | `assemblyzero/workflows/requirements/nodes/ponder.py`, `ponder_rules.py` | (workflow active — see Active above) | The CODE behind Ponder is live in the requirements workflow. The PAGE classifies as Dormant for the "auto-fix rules promotion" loop specifically — the verdict mining → rules promotion → gate enforcement chain isn't currently cycling. |
| Spelunking (no separate page; mentioned in [[RAG-and-Beyond]]) | `assemblyzero/spelunking/` | 2026-03-01 | Module + tests intact, no callers in `assemblyzero/` or `tools/` beyond own tests. DEATH workflow's `drift_scorer.py` reimplements similar regex/glob heuristics inline rather than calling spelunking. |
| Janitor + probes (no separate page; mentioned in [[RAG-and-Beyond]]) | `assemblyzero/workflows/janitor/`, `tools/run_janitor_workflow.py` | 2026-03-06 | CLI tool is real and functional (argparse + graph builder); integration test exists; no scheduled invocation or skill/runbook reference. |
| [[Audits-Catalog]] | `docs/audits/` (numbered 08xx, 09xx) | 2026-05-29 (last audit doc) | Audit framework is active per recent banned-commands audit `0900-*`; but the catalog *page* index hasn't been refreshed to match. |

---

## Aspirational

Wiki describes the concept; no specific code module implements it. May exist as a metaphor for a separate active system, or as undelivered scope.

| Page | What it describes | Reality |
|---|---|---|
| [[Hex-Codebase-Intelligence]] | "AST-based code understanding, semantic search, and smart context injection for all workflows" | **⚠ RETIRED 2026-07-06 (ADR-0223)** — was the vector-RAG codebase-retrieval layer (`assemblyzero/rag/` removed). AST-based codebase grounding for the LLD is now **Tiphys** (deterministic, no embeddings). |
| [[History-Monks]] | Git history queries; "adjacent intelligence piece" | No code module under `assemblyzero/` implements this distinctly. Some git history is used in audits (`tools/lint_per_repo_claude_md.py`), but no dedicated "History Monks" component. Reads as aspirational. |

---

## Historical / consolidated

Pages whose content was merged into a sibling page; they remain as pointers.

| Page | Consolidated into | Date |
|---|---|---|
| [[Cerberus-PR-Governance]] | [[Closing-the-Agent-Self-Authorization-Loop]] | 2026-05-23 |
| [[PR-Approval-Pipeline]] | [[Closing-the-Agent-Self-Authorization-Loop]] | 2026-05-23 |

---

## Chronicle (Discworld-named pages)

Narrative pages. Some reference real workflows in storyline form; others are pure metaphor.

| Page | Real code backing? | Notes |
|---|---|---|
| [[DEATH]] | Yes — `assemblyzero/workflows/death/` (see Dormant) | The page narrates the workflow; the workflow itself is dormant |
| [[Binky]] | Yes — DEATH's horse, points at DEATH workflow | Same status as DEATH (Dormant) |
| [[L-Space]] | Yes — Librarian metaphor, points at the RAG codebase | ⚠ RAG RETIRED 2026-07-06 (ADR-0223); the L-Space framing survives as metaphor (→ Tiphys) |
| [[Lessons-from-the-Turtle]] | Yes — LLD workflow + the 2026-02-25 fabricated-verdict incident | LLD workflow Active; the lesson is operative |
| [[Dramatis-Personae]] | Partial — agent persona definitions (Om, Moist, etc.) | Personas are framing; no operational code maps 1:1 |
| [[Claudes-World]] | No specific workflow | Discworld quote chronicle with workflow-event timestamps |
| [[The-Great-God-Om]] | No specific workflow | Defines Om as the human-orchestrator metaphor |
| [[The-Turtle-Moves]] | No specific workflow | Foundational principle — intent → orchestrator → agents |
| [[The-Clacks]] | **No code found** | HTTP-header folklore reference; no `.github/workflows/clacks.yml` or related code. Pure metaphor. |
| [[Hogswatch]] | **No code found** | Annual December 21 freeze protocol described; no automation backing. Aspirational ritual. |

---

## Reference

Documentation pages (concept lookup, tool inventory, architecture summary). Recently authored or recently maintained.

| Page | Shipped / last touched | Notes |
|---|---|---|
| [[Concept-Field-Guide]] | 2026-06-05 | 30 concept entries with definition + read + deep-dive + show-me; this session |
| [[RAG-and-Beyond]] | 2026-06-05 | Four-layer retrieval stack write-up; this session |
| [[State-of-Activation]] | 2026-06-06 | This page |
| [[Tools-Reference]] | 2026-06-05 | Operational reference for the `tools/` directory |
| [[Technical-Architecture]] | 2026-03-20 | LLM invocation patterns, LangGraph workflows, workflow inventory |
| [[Agent-Instruction-Hierarchy]] | 2026-05-27 | The principle of `Projects/CLAUDE.md` → repo CLAUDE.md → per-issue context |

---

## Framing (audience-keyed positioning)

These pages communicate AssemblyZero to a reader, rather than documenting an implementation. No specific code backing — that's by design.

| Page | Audience |
|---|---|
| [[Home]] | Entry point / all roles |
| [[Quick-Start]] | New practitioners |
| [[For-Enterprise-Leaders-Why-AssemblyZero]] | Engineering Leader / VP |
| [[AI-Strategy-and-Operations]] | CTO / AI Strategy Lead |
| [[Security-Compliance]] | Security / Compliance |
| [[Measuring-Productivity]] | Leadership / Product |
| [[How-AssemblyZero-Learns]] | Product / Operations |

---

## Metrics (data snapshots)

Curated data — no automated sync pipeline updates these.

| Page | Last data update | Notes |
|---|---|---|
| [[Metrics]] | 2026-05-30 | Aggregate snapshot (493 closed, 912 commits, 5090+ tests) |
| [[March-2026-Velocity]] | 2026-05-30 | Sprint report (206 issues, 182 commits, 7 themes) |
| [[Daily-Activity-Log]] | 2026-05-30 | 70-day daily tally |

---

## What this page is for

A reader landing on a Discworld-named page should be able to tell whether the workflow it describes is something they can run today, something that lived once and was retired, or something the page is metaphor for. The wiki sidebar groups pages by topic; this page groups them by *whether the thing actually works right now*.

If a classification on this page is wrong, the right fix is usually on the source page — add a status banner there, or move dormant features to a "Future work" / "Ideas previously considered" section per the chronicle-page audit policy in [[Concept-Field-Guide]]'s plan reference. This page should track reality; the source pages should *be* reality.
