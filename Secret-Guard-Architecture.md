# Secret Guard Architecture

> Defense-in-depth protection for AI agent session transcripts

---

## The Threat Model

AI coding agents (Claude Code, Gemini CLI, Codex) capture full session transcripts — every tool input and output. Any secret printed to stdout or read via file tools ends up in transcript logs stored on disk. This is an **insider threat vector**: a compromised transcript exposes every credential the agent touched.

---

## Two-Layer Hook System

```mermaid
graph TD
    subgraph L1["Layer 1: Bash Tool Guard"]
        SG["secret-guard.sh<br/>PreToolUse: Bash"]
        SG --> A["Cat A: Secret file reads<br/>.env, .dev.vars, .aws/credentials"]
        SG --> B["Cat B: Env dumps<br/>env, printenv, set"]
        SG --> C["Cat C: Variable deref<br/>$AWS_, $ANTHROPIC_, echo/printf"]
        SG --> D["Cat D: CLI credential dumps<br/>aws configure, gh auth token"]
    end

    subgraph L2["Layer 2: File Tool Guard"]
        FG["secret-file-guard.sh<br/>PreToolUse: Read/Write/Edit/Grep"]
        FG --> F1[".env files"]
        FG --> F2[".dev.vars files"]
        FG --> F3[".aws/credentials"]
    end

    subgraph Wire["Global Wiring"]
        W["~/.claude/settings.json<br/>PreToolUse matchers"]
    end

    Wire --> L1
    Wire --> L2
```

### Layer 1: `secret-guard.sh` — Bash Tool Hook (#663, #664, #665, #677)

Intercepts every Bash tool call and blocks commands that would expose secrets:

| Category | What It Blocks | Examples |
|----------|---------------|----------|
| **A: Secret file reads** | Direct reads of secret files | `cat .env`, `head .dev.vars`, `less ~/.aws/credentials` |
| **B: Env dumps** | Commands that dump environment variables | `env`, `printenv`, `set`, `export` (no args) |
| **C: Variable deref** | Echo/printf of secret variables | `echo $AWS_SECRET_ACCESS_KEY`, `printf "$ANTHROPIC_API_KEY"` |
| **D: CLI credential dumps** | CLI tools that output credentials | `aws configure list`, `gh auth token`, `gh auth status -t` |
| **E: Indirect access** | Inline scripts, find in sensitive dirs | `bash -c 'cat .env'`, `find ~/.aws` |

### Layer 2: `secret-file-guard.sh` — File Tool Hook (#713, #714)

Intercepts Read, Write, Edit, Grep, and NotebookEdit tool calls:

| Tool | What It Blocks |
|------|---------------|
| **Read** | Reading `.env`, `.dev.vars`, `.aws/credentials` |
| **Write** | Writing to secret files (prevents overwrite attacks) |
| **Edit** | Editing secret files |
| **Grep** | Grepping inside secret files |

### Wiring

Both hooks are wired via global `~/.claude/settings.json` using PreToolUse matchers. This means they apply to **every Claude Code session** on the machine, regardless of which project is active.

---

## Bypass Analysis

17 bypass vectors identified during adversarial testing. **12 blocked. 5 provably unblockable.**

| # | Vector | Status | Why |
|---|--------|--------|-----|
| 1–4 | Direct file reads (cat, head, tail, less) | **BLOCKED** | Category A regex |
| 5–6 | Env dumps (env, printenv) | **BLOCKED** | Category B exact match |
| 7–8 | Variable echo/printf | **BLOCKED** | Category C pattern match |
| 9–10 | CLI credential dumps | **BLOCKED** | Category D command match |
| 11 | Inline scripts (`bash -c`) | **BLOCKED** | Category E detection |
| 12 | Find in sensitive dirs | **BLOCKED** | Category E path match |
| 13 | **Charcode encoding** | UNBLOCKABLE | Turing-complete: `printf '\x41\x57\x53'` |
| 14 | **Obfuscated scripts** | UNBLOCKABLE | Turing-complete: arbitrary script construction |
| 15 | **Directory-wide Grep content** | UNBLOCKABLE | Grep on parent dir includes secret file content in results |
| 16 | **Playwright file:// protocol** | UNBLOCKABLE | Browser reads file, returns content via DOM |
| 17 | **Computed variable names** | UNBLOCKABLE | `eval "echo \$$(echo AWS_KEY)"` |

The 5 unblockable vectors are **documented, not ignored**. They require Turing-complete computation to construct, making them unlikely to occur accidentally but impossible to prevent with regex-based hooks.

---

## Fleet Deployment (#696, #697, #698)

Both hooks are deployed to all repositories via `new_repo_setup.py`:

| Repo | Status |
|------|--------|
| AssemblyZero | Deployed |
| Aletheia | Deployed (#696) |
| Talos | Deployed (#696) |
| Hermes | Deployed (#696) |
| All future repos | Auto-deployed via `new_repo_setup.py` (#698) |

---

## Related

- [Fleet Security Audit](Fleet-Security-Audit) — 62-repo audit that validated deployment
- [Agent Instruction Hierarchy](Agent-Instruction-Hierarchy) — CLAUDE.md constraints that complement hooks
- [Safety & Guardrails](Safety-and-Guardrails) — Kill switches and cascade prevention
- [Security & Compliance](Security-Compliance) — Enterprise security posture
