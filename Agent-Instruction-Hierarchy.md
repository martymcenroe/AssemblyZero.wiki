# Agent Instruction Hierarchy

> How CLAUDE.md constrains agent behavior at every level

---

## The Hierarchy

Claude Code loads `CLAUDE.md` files from multiple levels, creating a cascading instruction system. Higher levels override lower levels, and each level adds constraints:

```mermaid
graph TD
    subgraph L1["Level 1: Universal Rules"]
        U["C:\Users\mcwiz\Projects\CLAUDE.md<br/>Safety, paths, git, communication<br/>Applies to ALL projects"]
    end

    subgraph L2["Level 2: Project Rules"]
        P["{project}/CLAUDE.md<br/>Workflows, merge protocol, key files<br/>Applies to this project only"]
    end

    subgraph L3["Level 3: Agent Memory"]
        M["~/.claude/projects/{hash}/memory/<br/>Persistent cross-session learning<br/>Feedback, gotchas, banned commands"]
    end

    subgraph L4["Level 4: Runtime Hooks"]
        H["~/.claude/settings.json<br/>PreToolUse/PostToolUse hooks<br/>Secret guards, bash-gate, cascade detection"]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
```

---

## What Lives Where

### Level 1: Universal Rules (`Projects/CLAUDE.md`)

Rules that apply to every project, every session:

| Rule Category | Examples |
|---------------|----------|
| **Dangerous paths** | Never traverse OneDrive, AppData, user root |
| **Bash tool rules** | Use dedicated tools instead of shell commands |
| **Two-Strike Rule** | Same approach fails twice → stop, don't retry |
| **Definition of Done** | Code works, full cycle, provisioned, verified, cleaned up |
| **Merge protocol** | Cerberus flow: watch checks → poll approval → squash merge |
| **PR issue refs** | `Closes #N` mandatory. Naked `(#N)` permanently banned |
| **Production safety** | Tracking issue + blast radius + rollback plan + verification |

### Level 2: Project Rules (`AssemblyZero/CLAUDE.md`)

Rules specific to this project:

| Rule Category | Examples |
|---------------|----------|
| **Workflow commands** | Exact `poetry run python tools/run_*.py` invocations |
| **Babysit protocol** | Read `docs/babysit-protocol.md` before running workflows |
| **Merge with archival** | Run `archive_worktree_lineage.py` BEFORE creating PR |
| **Cascade prevention** | Ask open-ended "What next?" — never offer numbered options |
| **Common gotchas** | `PYTHONUNBUFFERED=1`, `CLAUDECODE=` for nested sessions |

### Level 3: Agent Memory

Persistent learning that survives across sessions:

| Memory Type | Examples |
|-------------|----------|
| **Feedback** | "Don't mock the database", "stop summarizing at end of response" |
| **Banned commands** | `git reset --hard` — destroyed 6,100 lines (#712) |
| **TDD gotchas** | `CLAUDECODE=` clears env vars, deprecated model IDs, impl spec hallucinations |
| **Security feedback** | Never suggest adding workflow scope to PAT |

### Level 4: Runtime Hooks

Mechanical enforcement that runs before/after every tool call:

| Hook | Trigger | Action |
|------|---------|--------|
| `secret-guard.sh` | PreToolUse: Bash | Block secret-exposing commands |
| `secret-file-guard.sh` | PreToolUse: Read/Write/Edit/Grep | Block file tools on secret files |
| Cascade detector | PostToolUse | Block auto-approve on scope expansion |

---

## Hard Rules (Earned Through Failure)

Every hard rule in CLAUDE.md has a story:

| Rule | Incident | Issue |
|------|----------|-------|
| **NEVER `git reset --hard`** | Destroyed 6,100 lines of code, took 3 days to recover | #712 |
| **NEVER `--theirs` in rebase** | Resolved conflicts by silently dropping two days of code | — |
| **NEVER `@anthropic-ai/sdk`** | Use `claude --print` with Max subscription — it's free | — |
| **ONE commit per step** | Multi-file commits with no intermediate build → silent regressions | — |
| **NO parallel agents on same file** | Mega-merge disasters when two agents edit the same module | — |

---

## The Air-Gapped Security Model

The fine-grained PAT deliberately **lacks `workflow` scope**. This means:

- Agents **can** read/write code, create PRs, merge via Cerberus
- Agents **cannot** modify GitHub Actions workflows
- Agents **cannot** edit pr-sentinel (the CI check that validates their own commits)
- Agents **cannot** change Cerberus (the app that approves their PRs)

**The agents cannot modify their own guardrails.** This is by design, not by oversight.

---

## Context Window Optimization (#768)

CLAUDE.md files are loaded into every conversation, consuming context window space. Optimization strategies:

- **Deduplication**: AssemblyZero CLAUDE.md references root rules by pointer, not copy
- **Surgical reads**: `Grep-Before-Read` rule — grep with context first, only read full file when needed
- **Memory indexing**: `MEMORY.md` is an index of pointers, not content — content lives in individual memory files

---

## Related

- [Secret Guard Architecture](Secret-Guard-Architecture) — Runtime hook enforcement
- [Safety & Guardrails](Safety-and-Guardrails) — Kill switches and cascade prevention
- [Security & Compliance](Security-Compliance) — Enterprise security posture
