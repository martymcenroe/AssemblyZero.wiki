# Zero-Human Demo Pipeline

> BoostGauge speed run — demonstrating end-to-end automation on camera

---

## The Goal

Produce a video recording of AssemblyZero processing issues from a blueprint file to deployed, tested code — with **zero human intervention** during the run. This is the GTM proof point: "Watch the pipeline work."

---

## Nine Speedrun Issues (#812–#820)

| Issue | Title | Purpose |
|-------|-------|---------|
| **#812** | Blueprint Input Abstraction | Read issues from local `blueprint/issues.json` instead of GitHub API — offline, deterministic |
| **#813** | Presentation-Grade TUI | Rich/textual-based terminal UI separating Planning, Coding, Testing phases — not raw debug logs |
| **#814** | Deterministic Seeding | Static seeds for UUIDs, timestamps, branch names — byte-for-byte reproducibility |
| **#815** | Playwright Artifact Capture | Record video of final working UI via Playwright E2E tests — splice into GTM video |
| **#816** | Asciinema/VHS Integration | Native terminal session recording — `--record demo.cast` flag |
| **#817** | Factory Floor Sandboxing | `assemblyzero reset --hard` to obliterate all caches, temp files, worktrees before runs |
| **#818** | Speed Run Config Profiles | `assemblyzero.toml` config profiles: `assemblyzero run --profile demo-speedrun` |
| **#819** | Ephemeral GitHub Provisioning | Script wraps `gh repo create`, seeds blueprint issues, triggers pipeline, then `gh repo delete` |
| **#820** | Hollywood Tricks | Post-production: 10x speed during LLM waits, real-time during code generation — authentic but engaging |

---

## Architecture

```mermaid
graph TD
    subgraph Input["INPUT ABSTRACTION"]
        BP["blueprint/issues.json"]
        BP --> IP["IssueProvider Interface"]
        IP --> LP["LocalBlueprintProvider<br/>(offline, deterministic)"]
        IP --> GP["GitHubProvider<br/>(live, production)"]
    end

    subgraph Pipeline["ASSEMBLYZERO PIPELINE"]
        T["Triage"] --> L["LLD"]
        L --> S["Spec"]
        S --> I["TDD Impl"]
        I --> P["PR"]
    end

    subgraph Capture["RECORDING STACK"]
        AC["Asciinema<br/>Terminal capture"]
        PW["Playwright<br/>Browser capture"]
        HW["Hollywood Tricks<br/>Post-production"]
    end

    LP --> Pipeline
    GP --> Pipeline
    Pipeline --> Capture
```

---

## The Two Paths

### Disposable Repository (Cloud)

1. `gh repo create` — ephemeral GitHub repo
2. Seed with blueprint issues
3. Run AssemblyZero pipeline
4. Record everything
5. `gh repo delete` — clean disposal

Full cloud integration proof. The video shows GitHub PRs being created and merged in real time.

### Local Forge (Offline)

1. Read `blueprint/issues.json`
2. Run pipeline against local repo
3. No GitHub dependency
4. Fastest path for iteration

---

## Recording Stack

| Layer | Tool | What It Captures |
|-------|------|-----------------|
| **Terminal** | Asciinema / VHS | Full terminal session with timing data |
| **Browser** | Playwright | Final working UI — screenshots and video |
| **Post-production** | Hollywood Tricks | 10x speed during LLM waits, real-time during code generation |

The key insight from #820: **no cache trickery**. The LLM calls are real. The wait times are real. Post-production compresses the idle time honestly — the viewer sees "thinking..." at 10x speed, then real-time code appearing on screen.

---

## Factory Floor (#817)

Before every speed run, the Factory Floor obliterates all state:

- Cached LLDs and specs
- Temp files and worktrees
- Lingering process locks
- Previous run artifacts

This ensures every run starts from identical conditions — critical for reproducibility and honest demo recordings.

---

## Config Profiles (#818)

Replace multiple CLI flags with declarative profiles:

```toml
[profiles.demo-speedrun]
budget = 10.00
model = "claude-sonnet-4-6"
record = true
deterministic = true
tui = "presentation"
```

Execute: `assemblyzero run --profile demo-speedrun`

---

## Why This Matters

The video answers "but does it actually work?" in a way documentation cannot. A prospect can watch the pipeline process 5 issues from blueprint to merged PRs. No editing tricks. No staged demos. Real LLM calls, real tests, real PRs.

---

## Status

**In progress** — pipeline reliability work (#774–#842) was prerequisite. With structured output, worktree isolation, and WorkspaceContext now shipped, the speedrun infrastructure is next.

---

## Related

- [End-to-End Orchestration](End-to-End-Orchestration) — The pipeline being demonstrated
- [Prompt Economics](Prompt-Economics) — Cost optimization that makes demo runs affordable
- [Workflow Reliability](Workflow-Reliability) — The prerequisite reliability work
- [March 2026 Velocity](March-2026-Velocity) — The sprint that unblocked this
