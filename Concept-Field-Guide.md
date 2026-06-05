# Concept Field Guide

A reader's map to the concepts AssemblyZero rests on.

The rest of this wiki is organized by topic and reader role. This page is organized by **concept** — useful when you've heard a term, want a clean explanation, and want to know where to read deeper.

Each entry is the same shape:

- **One-line definition** — the simplest possible answer
- **30-second read** — what it is, why it exists, what it buys you
- **3-minute deep-dive** — the design choice, the constraint that forced it, how it composes with other concepts
- **Show me** — files, wiki pages, and PRs that prove the concept is real
- **Related concepts** — where to read next

This guide starts with the load-bearing five concepts and grows from there. If a term in another wiki page sent you here and isn't covered yet, that gap is a bug — file it on `martymcenroe/AssemblyZero`.

---

## AssemblyZero (the whole)

**One-line definition:** A framework that lets one human direct a fleet of AI coding agents safely at scale.

**30-second read:** AssemblyZero turns "I have one person and many AI coding agents" into "I have one operator who runs a fleet." It encodes the rules — who authors what, who reviews what, what's banned, how state moves between sessions — as code and configuration, rather than relying on human discipline at every commit. The point is that 60+ repos become governable by one human without that human having to be present for every change.

**3-minute deep-dive:**
- The unit of work is a **workflow**: an LLD (low-level design) becomes an implementation spec, becomes test-driven code, becomes a PR, becomes a merge. Each stage has explicit gates.
- **Identity is separated by role.** The operator's account owns the repo. A GitHub App (`Cerberus-AZ`) approves PRs. A different App (`pr-sentinel`) gates them. No agent can authorize its own work.
- **Safety lives in a banned-commands table** that is enforceable at multiple layers — agent instructions in `CLAUDE.md`, `PreToolUse` hooks, classifier-level rules. Force-push, `--admin`, `branch -D` are blocked by convention *and* by mechanism.
- **Cost discipline is structural**, not aspirational: Haiku routing for boilerplate, prompt-cache awareness, retry context pruning, fail-fast loop detection (the two-strike rule).
- Empirically: 60+ repos governed by a single operator, with daily fleet-wide automation across them.

**Show me:**
- Wiki: [[Home]], [[The-Pipeline]], [[Multi-Agent-Orchestration]]
- Code: `tools/`, `assemblyzero/workflows/`, `.claude/skills/`
- The universal rule set: `Projects/CLAUDE.md` (the canonical CLAUDE.md every repo inherits)

**Related concepts:** [[#Multi-Agent Orchestration]] · [[#Cerberus and pr-sentinel Separation]] · [[#Banned-List Enforcement]] · [[#LLD-Driven Implementation Pipeline]]

---

## Multi-Agent Orchestration

**One-line definition:** Independent agents fan out work in parallel under a deterministic graph, then synthesize back to one operator.

**30-second read:** Multi-agent orchestration in AssemblyZero means the operator never deals with a single monolithic agent. Work is decomposed into a graph of specialized roles — drafter, reviewer, synthesizer, judge — each independent, often running in parallel. The graph is deterministic in shape; the agents are stochastic in their output. The composition gets you parallel coverage and adversarial cross-check without the operator managing a thread per agent.

**3-minute deep-dive:**
- Built on **LangGraph**: each stage is a node, edges are deterministic, state flows through reducers.
- The critical pattern: SAME-stage parallel agents for **coverage** (one drafter generates options, several judges score in parallel); DIFFERENT-stage sequential when a real dependency exists. Avoid synchronization barriers when items can flow through stages independently.
- Subagents are **blind to each other within a stage**. This is a feature: it preserves independent verification, which is what you want from a panel of judges.
- **Failure isolation**: a subagent that errors returns null; the harness keeps going. The orchestrator decides what to do with partial results — wait, retry, or proceed with what arrived.
- At the top level, the **operator is the orchestrator**. They don't write code per turn; they read fan-out reports and decide.

**Show me:**
- Wiki: [[Multi-Agent-Orchestration]], [[Gemini-Verification]], [[The-Pipeline]]
- Code: `assemblyzero/workflows/orchestrator/graph.py`, `tools/orchestrate.py`
- Pattern in practice: the `Workflow` tool's `pipeline()` / `parallel()` / `agent()` primitives

**Related concepts:** [[#AssemblyZero (the whole)]] · [[#LLD-Driven Implementation Pipeline]]

---

## Cerberus and pr-sentinel Separation

**One-line definition:** PR approval and PR gating are two GitHub Apps with different installs, not one agent that grades its own work.

**30-second read:** GitHub will let you self-approve your own PR if you don't structurally prevent it. Cerberus and pr-sentinel are two separate GitHub Apps, each installed independently per repo. `Cerberus-AZ` auto-approves PRs once required checks pass. `pr-sentinel` IS one of those required checks — it verifies the PR body references an open issue and refuses to post a `success` if not. Neither App is the operator. Neither can authorize its own work. This is how a fleet of 60+ repos can have auto-merge enabled without any agent grading itself.

**3-minute deep-dive:**
- **Cerberus-AZ** runs as `cerberus-az[bot]`. It auto-approves PRs once the configured required checks come back green.
- **pr-sentinel** is a check, not an approver. It parses the PR body for a `Closes #N` directive against an open issue. If missing, it posts `action_required`; the PR sits until fixed.
- They are **deployed per repo** via a one-time secret install (`CERBERUS_APP_ID`, `CERBERUS_PRIVATE_KEY`). The PEM private key is gpg-encrypted at rest and decrypted in-process per [ADR-0216](https://github.com/martymcenroe/AssemblyZero/blob/main/docs/adrs/0216-in-process-classic-pat-decryption.md) — no plaintext on disk, no env block leakage.
- The reusable `auto-reviewer.yml` caller workflow declares `required_checks: "issue-reference"` — pr-sentinel's check name. If pr-sentinel doesn't post, the PR sits indefinitely; nothing else can move it forward.
- The architectural point is the **closing of the agent self-authorization loop**: an agent (running under the operator's `gh auth`) can OPEN a PR, but cannot APPROVE it, because the App's identity is not the agent's identity.

**Show me:**
- Wiki: [[Cerberus-PR-Governance]], [[Closing-the-Agent-Self-Authorization-Loop]], [[PR-Approval-Pipeline]]
- Code: `tools/deploy_cerberus_secrets.py`, `tools/_pat_session.py:cerberus_pem_session`
- Pattern in every repo: `.github/workflows/auto-reviewer.yml`

**Related concepts:** [[#Banned-List Enforcement]] · [[#AssemblyZero (the whole)]]

---

## Banned-List Enforcement

**One-line definition:** A fleet-wide list of commands and flags the agent must never execute — force-push, `branch -D`, `--admin`, `--no-verify`, and more.

**30-second read:** Agents are good at rationalizing their way past safety rules in the moment ("this case is different"). The banned list closes that loop by making the prohibition unconditional: the agent does not have authority to weigh the rule against situational convenience. The list lives in the universal `CLAUDE.md` that every repo inherits, is duplicated in each repo's local `CLAUDE.md` so context-eviction can't erase it, and is increasingly enforceable at the tool layer via `PreToolUse` hooks and command-shim `PATH` overrides.

**3-minute deep-dive:**
- The **canonical list** lives in `Projects/CLAUDE.md` under "Banned commands (ALWAYS, no exceptions, no per-invocation approval)."
- Each entry pairs the banned form with **its alternative**. The agent isn't told "don't do X"; it's told "do Y instead" — so refusal doesn't leave the agent stuck.
- The list was **earned through failure**: every entry traces to at least one prior incident. It grew organically from real damage, not from policy aspiration.
- The **operational rule** for the agent: any candidate command containing a banned-list token (`--force`, `-D`, `--admin`, `--no-verify`, `--skip-*`, `--theirs`, `-fd`) is a STOP. The agent must run the plain form first and investigate any refusal — never escalate to the bypass flag.
- **Enforcement layers**: agent instruction (CLAUDE.md), `PreToolUse` hooks (`secret-guard.sh`, `bash-gate.sh`), and structurally — the fine-grained PAT the agent uses doesn't carry the scope needed for the dangerous APIs.

**Show me:**
- Wiki: [[Safety-and-Guardrails]], [[Closing-the-Agent-Self-Authorization-Loop]]
- Canonical list: `Projects/CLAUDE.md` "Banned commands" section
- Recent enforcement work: `martymcenroe/AssemblyZero` PR #1545, PR #1546 (replacing banned-list violations in tool code)

**Related concepts:** [[#Cerberus and pr-sentinel Separation]] · [[#AssemblyZero (the whole)]]

---

## LLD-Driven Implementation Pipeline

**One-line definition:** A low-level design (LLD) becomes an implementation spec, becomes test-driven code, becomes a PR — each stage with its own gate.

**30-second read:** The implementation pipeline doesn't let an agent jump from "issue filed" to "code committed." It stages the work: an LLD describes what to build, the LLD generates a structured implementation spec, the spec drives test-driven development (red → green → refactor), the result becomes a PR. Each stage has its own gate that can fail independently. The gates are also where multi-agent fan-out happens — different agents draft, review, and synthesize.

**3-minute deep-dive:**
- **Stages**: LLD → impl spec → test plan → red phase (failing tests) → green phase (implementation) → review → PR.
- Each stage's artifact is persisted to `docs/lineage/active/<lld-number>/` so the work is **auditable AND resumable**. A halt at stage N can restart at stage N, not stage zero.
- **TDD is the contract, not a preference**: green-phase code has to make the red-phase tests pass. No retro-justified tests.
- The **reviewer is independent**: a Gemini-backed reviewer reads the LLD and spec, scores them against a rubric, blocks if either is wrong. The reviewer doesn't write code; it judges.
- **Stage-specific defects** (spec writer hallucinates APIs, reviewer grounds in the wrong working directory, test plan parser misses structured output) are tracked per-stage as AssemblyZero issues. Pipeline maturity is measurable in defect counts, not vibes.

**Show me:**
- Wiki: [[The-Pipeline]], [[Implementation-Workflow]], [[Requirements-Workflow]]
- Code: `tools/run_requirements_workflow.py`, `tools/run_implement_from_lld.py`, `assemblyzero/workflows/`
- A representative run thread: `martymcenroe/AssemblyZero` #1521 + PR #1522 (spec-revision prompt fix discovered during a Chiron implementation run)

**Related concepts:** [[#Multi-Agent Orchestration]] · [[#AssemblyZero (the whole)]] · [[#Cerberus and pr-sentinel Separation]]

---

## How this guide grows

This page starts with five entries. Additions live alongside, not replace. The shape per entry is fixed — if a new entry doesn't fit it, the gap is in the template, not the concept.

When a concept entry's "Show me" pointer breaks (file moved, PR deleted, wiki page renamed), the entry is **wrong**, not stale. Fix the entry the same day, with a one-line commit explaining what moved. The whole guide rests on its pointers being accurate.
