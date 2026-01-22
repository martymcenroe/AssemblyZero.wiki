# Multi-Agent Orchestration

> The headline feature: Run 12+ AI agents concurrently under single-user identity with full coordination

---

## Why Multi-Agent?

Individual AI coding assistants are powerful. But real software development requires:

- **Parallel work** - Multiple features, bugs, and docs in flight simultaneously
- **Specialized agents** - Different tasks need different contexts and tools
- **Coordination** - Agents must not conflict or duplicate work
- **Human oversight** - One person orchestrating many agents

AgentOS enables this pattern at scale.

---

## Current Architecture

```mermaid
graph TD
    subgraph Orch["ORCHESTRATOR (Human)"]
        direction LR
        OA["Assigns work"]
        OB["Reviews results"]
        OC["Resolves conflicts"]
    end

    subgraph Agents["Claude Agents"]
        A1["Agent 1<br/>Feature Work"]
        A2["Agent 2<br/>Bug Fix"]
        A3["Agent 3<br/>Docs Update"]
        A4["Agent N<br/>Review"]
    end

    subgraph Worktree["WORKTREE ISOLATION LAYER"]
        W1["../Project-47/<br/>(feature)"]
        W2["../Project-52/<br/>(bug fix)"]
        W3["../Project-docs/<br/>(documentation)"]
    end

    subgraph Gemini["GEMINI 3 PRO (Architect/Reviewer)"]
        G1["Issue Review"]
        G2["LLD Review Gate"]
        G3["Implementation Review"]
        G4["Security Audit"]
    end

    subgraph Gov["GOVERNANCE & METRICS"]
        M1["34 Audits"]
        M2["Friction Tracking"]
        M3["Adoption Metrics"]
        M4["Cost Attribution"]
    end

    Orch --> Agents
    A1 --> Worktree
    A2 --> Worktree
    A3 --> Worktree
    A4 --> Worktree
    Worktree --> Gemini
    Gemini --> Gov
```

---

## Key Components

### 1. Single-User Identity Model

All agents operate under one user's identity and context:

| Aspect | How It Works |
|--------|--------------|
| **API Credentials** | Shared across agents with rotation |
| **Git Identity** | Same committer, different branches |
| **Permission Patterns** | Learned once, applied everywhere |
| **Context Files** | `CLAUDE.md` rules apply to all agents |

This means the human orchestrator maintains full control while agents parallelize the work.

### 2. Worktree Isolation

Every coding task gets its own git worktree:

```bash
# Agent 1 works on feature
git worktree add ../Project-47 -b 47-new-feature

# Agent 2 works on bug fix (in parallel)
git worktree add ../Project-52 -b 52-fix-crash

# Agent 3 updates docs (in parallel)
git worktree add ../Project-docs -b docs-update

# No conflicts. Each agent has full repo access.
# PRs merge cleanly when complete.
```

**Why worktrees?**
- Full repository access (not shallow clones)
- Complete git history for context
- Standard PR workflow when complete
- No merge conflicts between agents

### 3. Gemini Verification Layer

Claude agents build. Gemini reviews. This separation provides:

- **Adversarial verification** - Different model catches different mistakes
- **Enforced gates** - Can't skip to PR without review
- **Model verification** - Detects silent downgrades to lesser models
- **Credential rotation** - Auto-rotates when quota exhausted

See: [Gemini Verification](Gemini-Verification) for details.

### 4. Governance Gates

Three mandatory checkpoints:

| Gate | When | What |
|------|------|------|
| **LLD Review** | Before coding starts | Gemini reviews design document |
| **Implementation Review** | Before PR creation | Gemini reviews code changes |
| **Report Generation** | Before merge | Auto-generate implementation docs |

These gates are **enforced** through CLAUDE.md protocols, and will become **impossible to skip** with LangGraph state machines.

---

## Agent Roles

Different tasks benefit from different agent configurations:

| Role | Context | Typical Tasks |
|------|---------|---------------|
| **Feature Agent** | Full codebase context | New functionality, refactors |
| **Bug Fix Agent** | Issue-focused context | Specific bug investigation |
| **Documentation Agent** | Docs + code context | README, wiki, API docs |
| **Review Agent** | PR diff context | Code review assistance |
| **Explore Agent** | Search-optimized | Codebase exploration |
| **Audit Agent** | Compliance context | Security, privacy audits |

The orchestrator (human) assigns roles and routes results.

---

## Coordination Mechanisms

### Issue-Based Routing

```mermaid
graph TD
    Issue["GitHub Issue #47:<br/>Add export feature"]
    WT["Create worktree:<br/>../Project-47"]
    Assign["Assign to Feature Agent"]
    LLD{"LLD Review Gate"}
    Impl["Implementation"]
    ImplRev{"Implementation Review"}
    PR["Create PR:<br/>47-export-feature"]
    Human["Human final review"]

    Issue --> WT
    WT --> Assign
    Assign --> LLD
    LLD -->|"Gemini approval"| Impl
    Impl --> ImplRev
    ImplRev -->|"Gemini approval"| PR
    PR --> Human
```

### Conflict Prevention

| Mechanism | How |
|-----------|-----|
| **Worktree isolation** | Physical file separation |
| **Branch naming** | `{issue-id}-{description}` convention |
| **Lock files** | Optional mutex for shared resources |
| **Session logs** | Agents can check what others are doing |

### Status Visibility

The orchestrator sees all agent activity:
- Git worktree list shows active work
- Session transcripts show agent reasoning
- PR drafts show pending completions

---

## Scaling Characteristics

| Dimension | Current Limit | Bottleneck |
|-----------|---------------|------------|
| Concurrent agents | 12+ tested | Human attention |
| API rate limits | Rotated credentials | Anthropic quotas |
| Gemini reviews | Rotated credentials | Google quotas |
| Git worktrees | Unlimited | Disk space |

The practical limit is **human cognitive load** - one person can effectively orchestrate 3-5 complex tasks simultaneously, or 10-12 simple parallel tasks.

---

## Production Patterns

### Pattern 1: Feature Development

```mermaid
graph TD
    P1_1["1. Human creates issue"]
    P1_2["2. Agent drafts LLD"]
    P1_3{"3. Gemini reviews LLD"}
    P1_4["4. Agent implements"]
    P1_5{"5. Gemini reviews impl"}
    P1_6["6. Agent creates PR"]
    P1_7["7. Human review + merge"]

    P1_1 --> P1_2
    P1_2 --> P1_3
    P1_3 -->|"approval"| P1_4
    P1_4 --> P1_5
    P1_5 -->|"approval"| P1_6
    P1_6 --> P1_7
```

### Pattern 2: Bug Triage

```mermaid
graph TD
    P2_1["1. Human assigns bug"]
    P2_2["2. Agent investigates"]
    P2_3["3. Agent proposes fix"]
    P2_4{"4. Gemini reviews"}
    P2_5["5. Agent creates PR"]
    P2_6["6. Human review + merge"]

    P2_1 --> P2_2
    P2_2 --> P2_3
    P2_3 --> P2_4
    P2_4 -->|"approval"| P2_5
    P2_5 --> P2_6
```

### Pattern 3: Documentation Sprint

```mermaid
graph TD
    P3_1["1. Human identifies docs"]
    P3_2a["Doc Agent A"]
    P3_2b["Doc Agent B"]
    P3_2c["Doc Agent C"]
    P3_3["Update + PR"]
    P3_4["Human quick review"]

    P3_1 --> P3_2a
    P3_1 --> P3_2b
    P3_1 --> P3_2c
    P3_2a --> P3_3
    P3_2b --> P3_3
    P3_2c --> P3_3
    P3_3 --> P3_4
```

---

## Evolution: LangGraph Integration

The current prompt-based orchestration works but has limitations:
- Gates can theoretically be skipped
- No persistent state across sessions
- Human must remember agent assignments

The [LangGraph Evolution](LangGraph-Evolution) addresses these:
- State machines make gates **impossible to skip**
- Checkpointing survives session interruption
- Supervisor pattern enables autonomous task decomposition

---

## Related Pages

- [Gemini Verification](Gemini-Verification) - Multi-model review architecture
- [Governance Gates](Governance-Gates) - LLD, implementation, report gates
- [LangGraph Evolution](LangGraph-Evolution) - Enterprise state machines
- [Permission Friction](Permission-Friction) - Eliminating approval friction
