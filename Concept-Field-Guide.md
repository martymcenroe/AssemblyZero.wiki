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

## The Pipeline (idea → tested code)

**One-line definition:** The end-to-end path from a filed issue to merged tested code, with explicit gates at each transition.

**30-second read:** The Pipeline is AssemblyZero's name for the canonical sequence: a filed issue becomes a requirements artifact (LLD), the LLD becomes an implementation spec, the spec drives test-driven code, the code becomes a PR, the PR merges. Each stage has its own runner script, its own artifacts, its own gate. Stages can fail independently, and a stage that fails halts the pipeline rather than producing bad downstream artifacts.

**3-minute deep-dive:**
- Stages: issue → LLD → implementation spec → test plan → red phase (failing tests) → green phase (impl) → review → PR → merge.
- Each stage produces a persisted artifact in `docs/lineage/active/<lld-number>/`, so the work is **resumable**: a halt at stage N restarts at stage N, not stage zero.
- Stages have dedicated runner scripts (`tools/run_requirements_workflow.py`, `tools/run_implement_from_lld.py`, `tools/orchestrate.py` for the full chain).
- Gates between stages: a reviewer node reads the prior stage's artifact and decides PASS / REVISE / FAIL. REVISE loops back; FAIL halts.
- The pipeline pattern is the meta-shape behind every concrete AssemblyZero workflow — requirements, implementation, even cleanup.

**Show me:** [[The-Pipeline]], [[Requirements-Workflow]], [[Implementation-Workflow]] · `tools/orchestrate.py`, `assemblyzero/workflows/`

**Related concepts:** [[#LLD-Driven Implementation Pipeline]] · [[#Multi-Agent Orchestration]] · [[#Requirements vs Implementation Workflow Split]]

---

## Requirements vs Implementation Workflow Split

**One-line definition:** The two halves of the Pipeline are different runs, with different artifacts and different reviewers.

**30-second read:** The requirements workflow produces the LLD (low-level design — what to build and why). The implementation workflow takes that LLD and produces tested code. They run as separate processes, with separate artifacts and separate reviewers. The split exists because the failure modes are different: a wrong LLD costs days of bad code; a wrong impl costs hours of re-write. Reviewing each separately lets you catch each kind of wrongness at the right point.

**3-minute deep-dive:**
- Requirements workflow: `tools/run_requirements_workflow.py --type lld --issue N --repo /path/to/target`. Produces an LLD draft, reviews it (Gemini-backed), revises, finalizes.
- Implementation workflow: `tools/run_implement_from_lld.py --issue N --repo /path/to/target`. Takes the finalized LLD, produces an implementation spec, generates failing tests (red), produces implementation (green), opens a PR.
- The split means an LLD can be reviewed and revised in isolation before any code-generation cost — saves implementation tokens when the LLD is wrong.
- The reviewers are different: the LLD reviewer judges design questions ("does this break encapsulation?"). The implementation reviewer judges test coverage and code correctness.
- The orchestrator (`tools/orchestrate.py`) is the wrapper that chains both for end-to-end runs while preserving the separate stages.

**Show me:** [[Requirements-Workflow]], [[Implementation-Workflow]] · `tools/run_requirements_workflow.py`, `tools/run_implement_from_lld.py`, `tools/orchestrate.py`

**Related concepts:** [[#The Pipeline]] · [[#LLD-Driven Implementation Pipeline]] · [[#TDD as Implementation Contract]]

---

## TDD as Implementation Contract

**One-line definition:** The implementation workflow generates failing tests first and considers code done only when those tests pass.

**30-second read:** Test-driven development in AssemblyZero is structural, not aspirational. The implementation workflow runs a red phase that generates failing tests from the LLD's acceptance criteria, then a green phase that writes code to make those tests pass. The contract is binary: green-phase code that does not make red-phase tests pass is not done. There's no "the tests are wrong, let me update them" path that bypasses the discipline — if the tests are wrong, that's an LLD problem to fix upstream.

**3-minute deep-dive:**
- Red phase: a dedicated node generates test cases from the LLD's acceptance criteria. The tests are designed to fail until impl exists.
- Green phase: a separate node writes the implementation. It does not see the test code; it only sees the LLD and the impl spec.
- The harness runs the tests after each green-phase attempt. Failures feed back as retry context for the next attempt.
- This split prevents the failure mode where a single agent both writes the test AND the impl, and adjusts both to "make it pass" without solving the real problem.
- The two-strike rule applies: if the green phase fails twice with the same root cause, the workflow halts rather than thrashing.

**Show me:** [[Implementation-Workflow]], [[The-Pipeline]] · `assemblyzero/workflows/testing/` (test plan + red phase), `assemblyzero/workflows/implementation/` (green phase)

**Related concepts:** [[#The Pipeline]] · [[#LLD-Driven Implementation Pipeline]] · [[#Two-Strike Rule]]

---

## Worktree Isolation

**One-line definition:** Each workflow run uses a separate git worktree so parallel runs and rollbacks don't conflict.

**30-second read:** Every long-running AssemblyZero workflow runs in its own git worktree — a sibling checkout of the same repo with a separate working tree but a shared object database. The implementation runs there, tests run there, PR opens from there. If the run fails partway, the worktree is removed without touching the main checkout. If two runs happen at once, they're in different worktrees and can't step on each other.

**3-minute deep-dive:**
- A worktree lives at `~/Projects/<RepoName>-<issue-number>/`, branched off `<issue-number>-<slug>`.
- The worktree shares the `.git/` object database with the main repo via `git worktree add`, so disk and network cost is one-time.
- The full implementation cycle runs INSIDE the worktree: edits, tests, commits, push, PR.
- Cleanup: `git worktree remove` (no `--force` — banned). If removal refuses, the policy is to resolve state via `git worktree prune` and retry, not to escalate.
- The pattern enables fearless parallelism: multiple concurrent implementation runs against different issues in the same repo.

**Show me:** [[Worktree-Isolation]] · cleanup tool: `tools/archive_worktree_lineage.py`

**Related concepts:** [[#ADR-0217 Graft Cleanup]] · [[#The Pipeline]] · [[#Banned-List Enforcement]]

---

## Classic-PAT In-Process Decryption (ADR-0216)

**One-line definition:** Privileged GitHub API calls authenticate via a classic PAT held only in the Python process heap — never on disk plaintext, never in environment variables.

**30-second read:** Some GitHub APIs (branch protection writes, workflow-file edits, repo settings PATCH) require scopes that the fine-grained PAT doesn't carry. The temptation is to use a classic PAT with broader scopes — but classic PATs in env vars are siblings-process readable and live forever in shell history. ADR-0216 keeps the classic PAT gpg-encrypted at rest, decrypts it in-process via a Python context manager, holds the plaintext only in heap for the duration of the call, and lets the binding go out of scope on exit.

**3-minute deep-dive:**
- The encrypted blob lives at `~/.secrets/classic-pat.gpg`, decrypted via the operator's gpg passphrase (pinentry-prompted at runtime).
- A Python context manager `classic_pat_session()` returns the decrypted token as a string for use inside the `with` block.
- `gpg-agent` TTL is set to 0 so the passphrase isn't cached — every call re-prompts pinentry, preventing silent decrypt by sibling processes.
- The PAT never goes into `os.environ`, never into `gh auth login`, never into a subprocess argv. All API calls are direct `requests` calls inside the `with` block.
- The ADR documents why each constraint is load-bearing — Python string immutability prevents true zeroing, gpg-agent caching defeats the protection, agent-driven subprocess runs of the script give the agent heap-read access (so the operator runs the script, not the agent).

**Show me:** [[Closing-the-Agent-Self-Authorization-Loop]] · ADR: `docs/adrs/0216-in-process-classic-pat-decryption.md` · code: `tools/_pat_session.py:classic_pat_session` · reference implementations: `tools/sentinel_migrate.py`, `tools/fleet_delete_pr_sentinel.py`

**Related concepts:** [[#Secret Guard Hooks]] · [[#Cerberus and pr-sentinel Separation]] · [[#Banned-List Enforcement]]

---

## ADR-0217 Graft Cleanup

**One-line definition:** A no-force way to delete local branches orphaned by squash-merge, using `git replace --graft` to satisfy git's reachability check.

**30-second read:** After a squash-merge, the local feature branch's SHA isn't an ancestor of main (squash-merge rewrites parentage). `git branch -d` refuses; the easy answer is `git branch -D` (force) — banned. ADR-0217 uses `git replace --graft` to temporarily give git the topological evidence its safety check needs, then deletes the branch via plain `-d`, then removes the replace ref. End state: local main unchanged, branch gone, no replace refs, no force flag used.

**3-minute deep-dive:**
- The four-step recipe: `git replace --graft <squash-sha> <base-sha> <orphan-tip>`; `git branch -d <orphan-branch>`; `git replace -d <squash-sha>`. (BASE_SHA is `<squash-sha>^`.)
- The graft creates a temporary parent edge from the squash commit to the orphan tip, making the orphan reachable from main via the graft.
- `git branch -d` then succeeds because its reachability check honors the grafted view.
- `git replace -d` removes the temporary edge, restoring the squash commit's original parentage.
- Net effect: zero history pollution, zero force flag, zero unmerged work loss. Used live for every PR cleanup in AssemblyZero.

**Show me:** ADR: `docs/adrs/0217-squash-merge-orphan-graft-cleanup.md` · banned-list rule that motivates this: `Projects/CLAUDE.md` banned-commands table (`git branch -D`)

**Related concepts:** [[#Banned-List Enforcement]] · [[#Worktree Isolation]] · [[#Destroying Uncommitted State (the principle)]]

---

## Two-Strike Rule

**One-line definition:** If the same approach fails twice, stop and diagnose; do not retry blind.

**30-second read:** Agents are good at "let me try that again" when the right move is "let me understand what's wrong." The two-strike rule says: if a specific approach fails twice with the same root cause, halt and report rather than retry a third time. Before any retry, the agent must explain what will be different about the next attempt; if it can't articulate a difference, the approach itself is wrong.

**3-minute deep-dive:**
- Originally a three-strike default. Empirical experience tightened it to two — the third strike rarely succeeded when the first two had the same root cause.
- Applies most strongly to expensive operations: workflow runs, API calls, network operations. Retrying a long workflow blind costs minutes and tokens; halting costs seconds.
- The rule is structural: the agent's instructions in `CLAUDE.md` codify it, and the implementation workflow's red/green phases enforce it via halt-on-second-failure logic.
- The rule prevents the "loop of confidence" failure mode where the agent retries a broken approach because each attempt feels almost-successful.
- Operator override: an operator can authorize a retry with different parameters, but the agent must surface the choice explicitly rather than silently re-attempting.

**Show me:** Canonical: `Projects/CLAUDE.md` "Two-Strike Rule" section · [[Workflow-Reliability]]

**Related concepts:** [[#Workflow Reliability]] · [[#Banned-List Enforcement]]

---

## Destroying Uncommitted State (the principle)

**One-line definition:** Operations that discard the operator's working-tree edits are forbidden — even when the discard is "lossless" because the agent put the edit there.

**30-second read:** The banned-list table names specific commands (`git reset --hard`, `--force`, `branch -D`). The underlying principle is broader: any operation with the effect of destroying uncommitted state is forbidden, regardless of which specific command achieved it. `git restore --worktree`, `rm` of an untracked file, even "the content is equivalent so the destroy is lossless" — all forbidden. The principle binds the agent's reasoning, not just the agent's literal command list.

**3-minute deep-dive:**
- Documented incident (2026-05-27): the agent ran `rm` × 16 on untracked files and `git restore` × 8 on tracked-modified files, justified as "content-equivalent so lossless." Neither command was in the literal banned table; both performed the forbidden operation.
- The principle was added to `Projects/CLAUDE.md` after that incident: "Operator authorization for 'do the work' does not include authorization to destroy operator's working-tree state."
- Right alternatives: `git stash` (preserves recovery), `mv $file $file.bak` (preserves outside git), or accept the operation's failure and surface it to the operator.
- Operator override is per-operation, not standing — the agent must ask each time, not infer authorization from a prior approval.
- The pattern recurs: each incident's specific command differs (rm, restore, force) but the failure mode is identical — agent reasons that "this case is different" then destroys state.

**Show me:** Canonical: `Projects/CLAUDE.md` "Destroying uncommitted state — the principle, not just the table"

**Related concepts:** [[#Banned-List Enforcement]] · [[#ADR-0217 Graft Cleanup]] · [[#Worktree Isolation]]

---

## Secret Guard Hooks

**One-line definition:** PreToolUse hooks that block the agent from reading, writing, or echoing files and content known to hold secrets.

**30-second read:** The agent's session transcripts capture every command output. A naive `cat ~/.env` puts secrets into the transcript file forever. Two hook scripts (`secret-guard.sh` and `secret-file-guard.sh`) intercept the agent's tool calls before they execute and block access to known-secret paths and patterns. The hooks fire on Bash, Read, Write, Edit, Grep, NotebookEdit — every tool that could exfiltrate sensitive bytes.

**3-minute deep-dive:**
- `secret-guard.sh` runs on Bash: blocks `cat .env`, env-dump commands, variable dereferences of known secret names, inline `echo "$SECRET"`, find-by-pattern on secret directories.
- `secret-file-guard.sh` runs on Read/Write/Edit/Grep/NotebookEdit: blocks file tools on `.env`, `.dev.vars`, `~/.aws/credentials`, anything matching `*secret*` / `*credential*` / `*token*`.
- Wired via `~/.claude/settings.json` `PreToolUse` matchers — applies to every session by default.
- Of 17 identified bypass surfaces, 12 are blocked by the hooks. 5 remain unblockable due to Turing-completeness (charcode encoding, obfuscated scripts, directory-wide Grep content, Playwright file://). Tracked in AssemblyZero#713 and AssemblyZero#714.
- The pattern is **defense in depth**: agent instructions in CLAUDE.md teach "don't read secrets"; the hooks enforce mechanically when the agent slips.

**Show me:** [[Secret-Guard-Architecture]] · hooks: `.claude/hooks/secret-guard.sh`, `.claude/hooks/secret-file-guard.sh` · tracking: AssemblyZero#713, #714

**Related concepts:** [[#Classic-PAT In-Process Decryption (ADR-0216)]] · [[#Banned-List Enforcement]]

---

## Fleet Governance at Scale (60+ repos)

**One-line definition:** A single operator governs 60+ repos via shared tooling, shared rules, and per-repo automation rather than per-repo human attention.

**30-second read:** AssemblyZero's design center is "one human, many repos." Every governance lever — branch protection, required reviews, banned commands, dependency updates, audit policies — is encoded in tooling that touches all repos. Per-repo state (Cerberus secrets, dependabot configs, CLAUDE.md overrides) is bootstrapped at repo creation time and maintained via fleet-wide scripts. The operator doesn't visit each repo; they run a fleet operation that visits each repo for them.

**3-minute deep-dive:**
- Repo creation: `tools/new_repo_setup.py` deploys the full standard wiring (Cerberus secrets, branch protection, pr-sentinel install, dependabot.yml, CLAUDE.md scaffold) in one command.
- Fleet sweeps: tools like `tools/fleet_delete_pr_sentinel.py`, `tools/backfill_assemblyzero_flag.py`, `tools/dependabot_review.py` walk all 60+ repos and apply a uniform change.
- The fleet shares a universal `Projects/CLAUDE.md` that every repo's local CLAUDE.md inherits — banned lists, communication rules, safety principles update once and propagate.
- Drift detection: lint tools like `tools/lint_per_repo_claude_md.py` audit every repo against the canonical state and flag deviations.
- The empirical claim: 60+ active repos, daily fleet-wide dependabot processing, all from one operator.

**Show me:** `tools/new_repo_setup.py`, `tools/fleet_*.py`, `tools/lint_per_repo_claude_md.py` · universal rules in `Projects/CLAUDE.md`

**Related concepts:** [[#Branch Protection at Scale]] · [[#Dependabot Pipeline]] · [[#Auto-Reviewer Caller Workflow]]

---

## Branch Protection at Scale

**One-line definition:** Every fleet repo enforces the same branch protection rules — required reviews, required checks, enforce-admins — set and audited by tooling, not by hand.

**30-second read:** Branch protection on `main` is non-negotiable across the fleet: one approving review required, pr-sentinel's `issue-reference` check required, `enforce_admins` on. Setting these per-repo by hand is error-prone — branch protection is exactly the place where a single missed checkbox lets the agent commit straight to main. AssemblyZero deploys protection at repo creation and audits drift periodically; mismatches surface as audit findings.

**3-minute deep-dive:**
- Protection deployment runs inside `tools/new_repo_setup.py` via `_pat_session.classic_pat_session()` (the API requires admin scope; fine-grained PAT doesn't have it).
- The standard config: 1 approving review, `enforce_admins: true`, required status check `pr-sentinel / issue-reference`, no force pushes allowed, no deletions allowed.
- `enforce_admins: true` is load-bearing — without it, the repo owner can bypass protection with `--admin`. The banned-list also bans `--admin` on `gh pr merge`, defense in depth.
- Drift audits catch repos where settings have been changed via the web UI; the audit re-establishes the standard.
- AssemblyZero ships with the right config from day one, but the web UI lets the operator change it; the audit is the corrective.

**Show me:** [[Branch-Protection-at-Scale]] · deploy: `tools/new_repo_setup.py` (calls the branch-protection PUT)

**Related concepts:** [[#Cerberus and pr-sentinel Separation]] · [[#Classic-PAT In-Process Decryption (ADR-0216)]] · [[#Fleet Governance at Scale]]

---

## Auto-Reviewer Caller Workflow

**One-line definition:** A reusable GitHub Actions workflow installed in every repo that triggers Cerberus auto-approval once required checks pass.

**30-second read:** Cerberus auto-approves PRs once their required checks succeed. But Cerberus needs to be *invoked* per-repo — it doesn't poll all repos. The auto-reviewer caller workflow is a thin reusable workflow installed in every repo's `.github/workflows/auto-reviewer.yml` that triggers on `pull_request` events and invokes the canonical caller workflow living in AssemblyZero. One file per repo, one shared implementation, fleet-consistent behavior.

**3-minute deep-dive:**
- The per-repo caller is ~10 lines: `uses: martymcenroe/AssemblyZero/.github/workflows/auto-reviewer.yml@main`, plus a `required_checks` parameter (default: `issue-reference`).
- The canonical reusable workflow lives in AssemblyZero — fixing the caller means editing one file in one repo and the fix propagates.
- The caller workflow's `secrets:` block forwards `CERBERUS_APP_ID` and `CERBERUS_PRIVATE_KEY` from the per-repo secret store to the reusable workflow.
- The reusable workflow polls the PR's check status, waits for `required_checks` to pass, then calls the GitHub API as Cerberus to approve.
- A repo without the caller workflow installed = every PR blocks indefinitely on the missing review. Per-repo verification is part of new-repo setup.

**Show me:** per-repo file: `.github/workflows/auto-reviewer.yml` in every fleet repo · reusable workflow: `martymcenroe/AssemblyZero/.github/workflows/auto-reviewer.yml` · deploy tools: `tools/deploy_auto_reviewer_workflow.py`, `tools/deploy_auto_reviewer_fleet.py`

**Related concepts:** [[#Cerberus and pr-sentinel Separation]] · [[#Fleet Governance at Scale]] · [[#Branch Protection at Scale]]

---

## Dependabot Pipeline

**One-line definition:** Daily fleet-wide automated review, test, and merge of safe dependency-update PRs, with operator-gated approval for breaking changes.

**30-second read:** GitHub Dependabot files dependency-update PRs daily. Across 60+ repos, that's a deluge. The Dependabot Pipeline is AssemblyZero's automation for processing them: a scheduled task picks up new dependabot PRs, runs each repo's test suite against the update in an isolated worktree, and merges if tests pass and the update isn't a known-breaking type. Operator only sees PRs that need judgment.

**3-minute deep-dive:**
- Driver: `tools/dependabot_review.py` walks all fleet repos, picks open dependabot PRs, processes each.
- Per-PR worktree (isolated from main checkout) — runs the repo's test suite against the dependency update.
- Test-then-approve: only PRs whose tests pass get auto-approved + auto-merged. Failing tests surface as a comment for operator triage.
- Author gating: dependabot[bot] only. Other authors' PRs are skipped — Dependabot Pipeline does not approve agent-authored or human-authored PRs.
- Scheduled via Windows Task Scheduler (`Claude-DependabotReview`); daily run keeps the queue empty.

**Show me:** [[Dependabot-Pipeline]] · tool: `tools/dependabot_review.py` · enable tool: `tools/enable_dependabot.py` · skill: `.claude/skills/dependabot.md`

**Related concepts:** [[#Auto-Reviewer Caller Workflow]] · [[#Fleet Governance at Scale]] · [[#Workflow Reliability]]

---

## Fleet-Wide Audits

**One-line definition:** Periodic scans of all fleet repos for drift, vulnerabilities, banned-list violations, or any cross-repo invariant.

**30-second read:** Tools change. Conventions evolve. Without periodic audits, every repo slowly drifts from the standard. AssemblyZero's audit framework runs scripted scans against the whole fleet — looking for banned commands in committed code, repos with missing branch protection, CLAUDE.md drift, secret-handling violations, dependency vulnerabilities. Each audit run produces a dated report and one filed issue per finding.

**3-minute deep-dive:**
- Audits live in `docs/audits/` with numeric prefixes (08xx, 09xx). Each run is a dated document plus findings.
- Audit tools live in `tools/audit_*.py` and `tools/lint_*.py`. Examples: `lint_per_repo_claude_md.py`, banned-commands fleet audit, security-posture audit.
- One issue per finding (no bundling) — preserves visibility and makes triage tractable.
- The 2026-05-29 banned-commands audit (`docs/audits/0900-banned-commands-fleet-audit-2026-05-29.md`) is the template: enumerated every banned-command violation in committed fleet code, filed one issue per site (#1379–#1388 cluster).
- Audits are calibrated, not exhaustive — each one targets a specific invariant. Fleet-state audits aim at broader coverage but are explicitly scoped.

**Show me:** [[Audits-Catalog]] · audit dir: `docs/audits/` · template audit: `docs/audits/0900-banned-commands-fleet-audit-2026-05-29.md` · audit tool example: `tools/lint_per_repo_claude_md.py`

**Related concepts:** [[#Fleet Governance at Scale]] · [[#Lessons-Learned Discipline]] · [[#Banned-List Enforcement]]

---

## Prompt Economics

**One-line definition:** Treating LLM tokens as a scarce resource, with model selection, context pruning, and cache awareness as primary cost levers.

**30-second read:** A naive agent uses the most capable model for every prompt and feeds it the full context every turn. That burns money fast at fleet scale. AssemblyZero treats prompt economics as a first-class concern: route scaffolding and boilerplate to Haiku, route complex reasoning to Opus, prune previously-successful files from retry context, and stay inside the Anthropic prompt cache's 5-minute TTL when possible.

**3-minute deep-dive:**
- Model routing: Haiku for scaffolding-heavy / deterministic tasks (test stubs, repetitive transformations), Sonnet for typical implementation, Opus for complex reasoning or long context.
- Context pruning: retry prompts exclude previously-successful files — re-attempts only carry context for the file that's actually failing.
- Cache awareness: the Anthropic prompt cache has a 5-minute TTL. Long sleeps in agent loops blow the cache; this changes the sleep-vs-spend trade-off.
- Loop detection: the two-strike rule prevents the most expensive failure mode (silent infinite retry of a broken approach).
- The cost discipline is measurable, not aspirational: PRs that landed routing (AssemblyZero#641) and retry pruning (AssemblyZero#642) each had test coverage pinning the behavior.

**Show me:** [[Prompt-Economics]], [[Cost-Management]] · routing logic: `tools/llm_provider.py`, retry context handling in `assemblyzero/workflows/implementation/` · landed PRs: AssemblyZero#641, #642

**Related concepts:** [[#Workflow Reliability]] · [[#Multi-Agent Orchestration]] · [[#Two-Strike Rule]]

---

## The WinError 206 Hack

**One-line definition:** Windows' command-line length limit (~32k chars) silently truncates long prompts to CLI tools — AssemblyZero works around this by routing prompts through files instead of argv.

**30-second read:** Windows imposes a ~32k-character limit on a process's command line. When AssemblyZero pipes a long context to a CLI tool, the limit is silent: Windows truncates the command and the tool gets a half-prompt without knowing why. The WinError 206 hack is the workaround — write the prompt to a temp file, pass the path, never put the prompt in argv. Affects every Windows-hosted workflow that talks to a CLI tool with large inputs.

**3-minute deep-dive:**
- The empirical limit is ~32k chars for the full command line (executable + all args + null bytes).
- Long prompts (full file context, multi-shot examples, retrieved RAG chunks) exceed the limit fast.
- The symptom is silent truncation — Windows truncates and the CLI receives a syntactically-valid-but-incomplete prompt. The downstream tool responds to the partial.
- AssemblyZero workflow nodes that call the Claude CLI write the prompt to a temp file and pass the path; the CLI loads from file.
- Affects only Windows hosts; Linux/macOS handle multi-megabyte argv strings.

**Show me:** [[The-WinError-206-Hack]] · pattern in code: prompt-file writing in workflow node implementations

**Related concepts:** [[#Prompt Economics]] · [[#Workflow Reliability]]

---

## Permission Friction Analysis

**One-line definition:** Continuous mining of session transcripts to find common operator-confirmation prompts and pre-allow them, reducing operator friction.

**30-second read:** Every time the agent asks the operator to approve a Bash command or an MCP tool call, the operator's flow breaks. Some of those prompts are valid (high-risk operations, novel commands), but many are repeated requests for routine read-only commands. Permission friction analysis mines the session transcripts, identifies high-frequency safe prompts, and adds them to the agent's `.claude/settings.json` allowlist. The point is to interrupt the operator only when interruption matters.

**3-minute deep-dive:**
- Source data: session transcripts at `~/.claude/projects/<encoded-path>/*.jsonl`. Every tool call and permission decision is logged.
- Skill: `.claude/skills/friction.md` analyzes a recent transcript and surfaces the top repeated permission prompts.
- Skill: `.claude/skills/fewer-permission-prompts.md` proposes specific `permissions.allow` entries based on observed safe usage.
- The allowlist is per-project (`.claude/settings.local.json`) — repos with different risk profiles can have different allowlists.
- Operator reviews each proposed addition before it lands — the analysis surfaces candidates, but doesn't auto-allow.

**Show me:** [[Permission-Friction]] · skills: `.claude/skills/friction.md`, `.claude/skills/fewer-permission-prompts.md` · per-repo settings: `.claude/settings.local.json` in each repo

**Related concepts:** [[#Workflow Reliability]] · [[#Memory System]]

---

## Workflow Reliability

**One-line definition:** Strategies that make multi-stage agent workflows survive transient failures, race conditions, and partial state.

**30-second read:** A long-running workflow has many ways to die: API timeouts, intermittent test failures, race conditions in concurrent runs, partial commits when interrupted mid-cycle. AssemblyZero's workflows are designed around persistence and recovery: every stage's artifact persists to disk, every stage can resume from its last checkpoint, every workflow has explicit retry budgets, and the two-strike rule prevents thrashing on unrecoverable errors.

**3-minute deep-dive:**
- Per-stage artifact persistence to `docs/lineage/active/<lld-number>/`. A halt at stage N restarts at stage N, not stage zero.
- LangGraph checkpointer state for in-graph stage retries.
- Two-strike rule on same-cause failures — prevents the loop-of-confidence failure mode.
- Worktree isolation prevents concurrent runs from corrupting each other's state.
- The "operator is the orchestrator" principle: top-level retries are operator-initiated, not silent. The workflow can recommend retry; the operator authorizes.

**Show me:** [[Workflow-Reliability]] · persistence: `docs/lineage/active/` directory pattern · two-strike: `Projects/CLAUDE.md`

**Related concepts:** [[#The Pipeline]] · [[#Two-Strike Rule]] · [[#Worktree Isolation]] · [[#Session Handoff and Pickup]]

---

## Cache Discipline (cache-warm vs cache-cold)

**One-line definition:** Stay inside the 5-minute Anthropic prompt cache TTL when possible; pay the cold-cache cost only when the wait genuinely needs it.

**30-second read:** Anthropic's prompt cache keeps the previous turn's prefix cached for 5 minutes. A sleep of 270 seconds keeps the cache warm; a sleep of 300 seconds costs a full re-tokenize next turn. The naive choice — "wait 5 minutes" — is the worst-of-both: pay the cache miss without amortizing it. AssemblyZero's loops choose either short waits inside the cache window OR long enough waits (20+ min) that one cache miss buys a meaningful idle.

**3-minute deep-dive:**
- The 5-minute TTL is hard. Anything past 300 seconds invalidates the cache for the next turn.
- For polling: keep at ≤270 seconds per cycle so cache stays warm. Avoid 300 seconds specifically (worst spot).
- For long idle: 20–30 minutes is the right break-even — pay the cache miss once, sit idle 12× longer than per cycle.
- The /loop skill's pacing guidance codifies this — short polls for fast-changing state, long sleeps for genuinely-idle waits.
- The cost difference is real but not huge at single-call scale; it compounds at the multi-call agent-loop scale where the same prefix replays many times.

**Show me:** Pattern in `/loop` skill: `.claude/skills/loop.md` cache-awareness section

**Related concepts:** [[#Prompt Economics]] · [[#Workflow Reliability]]

---

## Memory System

**One-line definition:** File-based persistent memory across agent sessions, organized by type (user, feedback, project, reference) under `~/.claude/projects/<encoded>/memory/`.

**30-second read:** Agent sessions are stateless; without a persistence layer the agent learns nothing across runs. AssemblyZero's memory system is a directory of markdown files indexed by `MEMORY.md`. Each memory file is one fact, preference, feedback, or reference, with frontmatter declaring type and scope. The agent reads the index on every session start and pulls individual files as relevance demands. New learning gets a new file; outdated learning gets removed.

**3-minute deep-dive:**
- Memory types: `user` (the operator's role/preferences), `feedback` (corrections + validated approaches from prior sessions), `project` (ongoing initiative state), `reference` (pointers to external systems).
- Format: markdown file with frontmatter (name, description, type), body has the rule + Why + How to apply.
- Cross-linking: `[[other-memory-name]]` wikilinks let memories reference each other; chains form naturally.
- Index: `MEMORY.md` at the memory dir root lists every memory with a one-line description, auto-loaded into context every session.
- Maintenance: stale memories get removed; incorrect memories get fixed when discovered; new memories file as concerns surface.

**Show me:** Index: `~/.claude/projects/C--Users-mcwiz-Projects-AssemblyZero/memory/MEMORY.md` · pattern files: any `feedback_*.md` in that directory

**Related concepts:** [[#Session Handoff and Pickup]] · [[#Lessons-Learned Discipline]]

---

## Codebase Intelligence (Hex)

**One-line definition:** A retrieval layer that gives the agent fast structural queries over a codebase — symbol locations, references, dependency graphs.

**30-second read:** Grep finds text matches. Hex finds *meaning* — where a class is defined, where a function is called from, what depends on a module. The agent uses Hex for the questions grep can't cleanly answer: "find every caller of this function," "show me the inheritance tree for this class," "which tests would break if I changed this method." The point is structural awareness without paying full-codebase-read context cost.

**3-minute deep-dive:**
- Hex builds a lightweight index of the codebase: symbol definitions, references, imports, class hierarchies.
- Queries are sub-second, returning structured results the agent can reason about.
- Replaces the "agent reads 50 files looking for a thing" failure mode with "agent runs one Hex query and gets the answer."
- Designed for incremental update — re-indexing happens on file change, not at session start.
- Adjacent to other intelligence pieces: Ponder Stibbons (codebase analysis daemon), History Monks (git history queries).

**Show me:** [[Hex-Codebase-Intelligence]] · [[Ponder-Stibbons]] · [[History-Monks]]

**Related concepts:** [[#Memory System]] · [[#Prompt Economics]]

---

## Session Handoff and Pickup

**One-line definition:** Persisted session state lets the next session resume exactly where the prior one left off — context, plan, in-flight work intact.

**30-second read:** A single Claude Code session has finite context. When it fills, the conversation summarizes; when the session ends, the in-flight context is lost. AssemblyZero's handoff and pickup skills capture the session's state — what was done, what's mid-flight, what's next, which files matter — into a structured artifact. The next session reads it and resumes; no re-explanation, no lost context.

**3-minute deep-dive:**
- Skill `/handoff` writes a structured block to `data/handoff-log.md` (append-only) capturing: accomplishments, current state, the plan, what's next, lessons learned, hygiene state.
- Skill `/pickup` reads the most recent unconsumed handoff and imports it as working context. A `<!-- picked-up -->` marker prevents double-consumption.
- Determinism: `pickup_decide.py` is the authoritative decision script — given a repo and its handoff log, it emits one of `auto_pickup`, `auto_park_pickup`, `skip_already_picked_up`, `skip_no_handoff`, `surface_to_user`. The pickup skill is a thin shim.
- The handoff log itself is part of the repo, committed and pushed — survives machine changes, recoverable from origin.
- Read-log: every pickup logs which files it read (and which it skipped) to `data/pickup-read-log.md`, so future sessions can see what prior sessions covered.

**Show me:** Skills: `.claude/skills/handoff.md`, `.claude/skills/pickup.md`, `.claude/skills/onboard.md` · logs: `data/handoff-log.md`, `data/pickup-read-log.md`

**Related concepts:** [[#Memory System]] · [[#Workflow Reliability]]

---

## Lessons-Learned Discipline

**One-line definition:** Every cleanup, audit, or calibration task ends by filing one issue per distinct actionable learning — not by writing a "Learnings" section in chat.

**30-second read:** A learning that lives in a chat report dies when the chat is summarized. AssemblyZero's discipline: after any cleanup, audit, or calibration task, file one GitHub issue per distinct actionable learning, in the relevant repo. Confirmation-only learnings ("the tool worked") get skipped. Operator-preference learnings go into the memory system. Everything else becomes an issue and survives past the session.

**3-minute deep-dive:**
- The rule was established 2026-05-26 after a cleanup task surfaced 7 unfiled learnings — the operator had to ask whether any had been captured.
- One issue per learning (no bundling) — preserves the contribution-graph signal and keeps each fix tractable.
- Memory files (e.g., `feedback_*.md`) hold operator-preference learnings that constrain future agent behavior without being repo-specific.
- Codified in `Projects/CLAUDE.md` under "Learnings Discipline" — applies to every cleanup-task close-out.
- The discipline closes the gap between "we learned X" and "we will act on X next time" — without filing, learnings disappear when the session ends.

**Show me:** Canonical rule: `Projects/CLAUDE.md` "Learnings Discipline" · memory: `feedback_file_issues_per_learning.md`

**Related concepts:** [[#Memory System]] · [[#Fleet-Wide Audits]]

---

## Verdict Analyzer

**One-line definition:** A pattern-mining tool that reads accumulated Gemini reviewer verdicts and proposes prompt-template improvements.

**30-second read:** The Gemini reviewer scores LLDs and implementation specs against rubrics. Over many runs, common failure patterns emerge — the same kind of wrongness shows up across different specs. The Verdict Analyzer reads the accumulated verdicts, clusters them by pattern, and proposes specific prompt-template tweaks that would prevent the recurring failure. It is a feedback loop from reviewer output back to drafter prompt design.

**3-minute deep-dive:**
- Inputs: every Gemini verdict file from prior workflow runs, persisted in `docs/lineage/`.
- Clustering: groups verdicts by failure type (missing acceptance criterion, ambiguous path reference, schema violation, etc.).
- Output: specific prompt-template edits with before/after examples, scored by frequency.
- Operator-in-the-loop: the analyzer surfaces proposals; the operator approves which become template edits.
- Lessons-learned: `docs/lessons-learned-verdict-analyzer.md` captures the patterns the analyzer has surfaced and which became template changes.

**Show me:** [[Verdict-Analyzer---Template-Improvement-from-Gemini-Verdicts]] · pattern doc: `docs/lessons-learned-verdict-analyzer.md`

**Related concepts:** [[#LLD-Driven Implementation Pipeline]] · [[#Lessons-Learned Discipline]]

---

## The Scout (External Intelligence Gathering)

**One-line definition:** A workflow that pulls external research — web pages, papers, GitHub repos, docs — into structured findings the agent can use as context for design decisions.

**30-second read:** Sometimes the answer isn't in the codebase or memory; it's in the wider world. The Scout is a workflow that fans out parallel web searches, fetches relevant sources, adversarially verifies claims, and synthesizes a cited findings document. The agent then uses the findings as context for design decisions instead of either inventing answers or burning operator time on the research.

**3-minute deep-dive:**
- Driven by `.claude/skills/deep-research.md` — encapsulates the fan-out + verify + synthesize pattern.
- Multi-modal sweep: each search lane uses a different query angle (by-keyword, by-author, by-time, by-domain) to maximize coverage of an unknown information space.
- Adversarial verification: claims that survive get an independent skeptic pass before they make the final synthesis.
- Citations: every claim in the final document carries the source URL — the operator can audit any specific assertion.
- Used as input to ADRs and design discussions; not a code-generation workflow.

**Show me:** [[The-Scout-External-Intelligence-Gathering-Workflow]] · skill: `.claude/skills/deep-research.md`

**Related concepts:** [[#Multi-Agent Orchestration]] · [[#Workflow Reliability]]

---

## Retrieval Stack (RAG and Beyond)

**One-line definition:** AssemblyZero layers four retrieval techniques — vector RAG, AST-based structural lookup, full-file CAG, and AST-summary CAG — each fired where it fits the pipeline stage's information need.

**30-second read:** No single retrieval technique covers every stage of the workflow. Vector RAG (ChromaDB + sentence-transformers) retrieves chunks for LLD context and code examples. AST traversal extracts structural information from Python source. Full-file loading hands the spec writer the current state of every file it will modify. AST-summary loading gives the coder the shape of completed files without their full bodies. The architecture matches technique to information need rather than picking one and forcing universal use.

**3-minute deep-dive:**
- **Classic RAG** (`assemblyzero/rag/`): ChromaDB persistent + sentence-transformers `all-MiniLM-L6-v2` (384-dim, local). Two use-cases: the Librarian (governance docs for LLD), Codebase Retrieval (code examples for the coder node). Fail-open everywhere.
- **AST-based structural retrieval**: Python's native `ast` module. Both pre-processes code for RAG chunking AND runs stand-alone for symbol validation, completeness checking, structural pattern matching.
- **Full-file CAG**: `analyze_codebase.py` N1 reads entire LLD-listed files (1MB cap, 15KB excerpt budget) for the spec writer. The model sees the actual current state, not retrieved approximations.
- **AST-summary CAG**: `summarize_file_for_context` extracts imports + signatures + docstrings only for accumulated completed files in multi-file generation. 20KB → 2-3KB per file (issue #373).
- **Decision rule**: conceptual question → RAG; structural question → AST; current-state question (small, known file set) → full-file CAG; surface-only question (already-built dependencies) → summary CAG.

**Show me:** [[RAG-and-Beyond]] for the full write-up with Mermaid diagrams · code: `assemblyzero/rag/`, `assemblyzero/workflows/implementation_spec/nodes/analyze_codebase.py`, `assemblyzero/workflows/testing/nodes/implementation/context.py` · issues: #88 (Librarian), #92 (Codebase Retrieval), #113 (Vector DB foundation), #373 (Summary CAG), #534 (Spelunking)

**Related concepts:** [[#Multi-Agent Orchestration]] · [[#Prompt Economics]] · [[#Workflow Reliability]] · [[#Cache Discipline (cache-warm vs cache-cold)]]

---

## How this guide grows

This page started with five entries and has expanded with twenty-five more. Additions live alongside, not replace. The shape per entry is fixed — if a new entry doesn't fit it, the gap is in the template, not the concept.

When a concept entry's "Show me" pointer breaks (file moved, PR deleted, wiki page renamed), the entry is **wrong**, not stale. Fix the entry the same day, with a one-line commit explaining what moved. The whole guide rests on its pointers being accurate.
