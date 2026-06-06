# The History Monks

**The historical intelligence layer prevents duplicate work and injects context from past issues, solutions, and lessons learned.** Agents consult history before designing or implementing, avoiding solved-problem rework.

> *"Remember: the future is another country; they do things the same there."*

> **Status (as of 2026-06-06):** The "Historical Intelligence Layer" architecture below was sketched in this page but **never implemented as a distinct module**. There is no `monks.py` module; the code examples below illustrate the envisioned API, not actual calls. The *spirit* of this idea — learn from the past before designing the future — lives elsewhere in the active code: the [[Concept-Field-Guide#Lessons-Learned Discipline]] (file an issue per learning), the [[Memory System]] (`feedback_*.md` files), and the orchestrator's triage stage which synthesizes a brief from prior issue context. The "Ideas Previously Considered" section below preserves the sketch for reference. See [[State-of-Activation]] for the full wiki-wide audit.

---

## The Characters

**Source:** *Thief of Time*, *Small Gods*

The History Monks of Oi Dong monastery manage the flow of time itself. They store it in glass jars, move it between locations, repair it when it breaks, and ensure cause precedes effect.

Their greatest challenge was the Crash—when the Glass Clock of Bad Schüschein shattered time itself. The monks spent years picking up the pieces and putting history back together, mostly in the right order.

Lu-Tze, the sweeper, is their most accomplished member. He appears to be a simple janitor, but he's actually one of the most powerful beings on the Disc. Rule One: "Do not act incautiously when confronting little bald wrinkly smiling men."

---

## Ideas Previously Considered: The Historical Intelligence Layer

*The architecture and Python API sketches below describe what was envisioned for a dedicated History Monks layer. None of it shipped as a distinct module — see the status banner at the top of the page for what plays the role today.*

In AssemblyZero, The History Monks ensure we learn from the past before creating the future.

```mermaid
graph TD
    subgraph Present["NEW REQUEST"]
        N["New Issue Created"]
    end

    subgraph History["HISTORY SEARCH"]
        D["Duplicate Detection"]
        S["Similar Past Issues"]
        L["Lessons Learned"]
    end

    subgraph Decision["INFORMED DECISION"]
        Q{"Already solved?"}
        A["Link to existing"]
        C["Context from past"]
        P["Proceed with history"]
    end

    N --> D
    D --> Q
    Q -->|"Yes"| A
    Q -->|"No"| S
    S --> L
    L --> C
    C --> P
```

---

## What The History Monks Provide

### 1. Duplicate Issue Detection

Before creating a new issue:

```python
monks.find_duplicates("Add caching to API responses")
# Returns:
# - #45: "Cache API calls" (CLOSED - duplicate of #12)
# - #12: "Implement API caching layer" (CLOSED - merged)
# - #89: "Cache invalidation for API" (OPEN - related)
```

**Prevent:** Solving the same problem twice

### 2. Similar Past Solutions

When starting work:

```python
monks.find_similar("rate limiting middleware")
# Returns:
# - #67: Rate limiter implementation
#   - Solution: Token bucket algorithm
#   - Files: src/middleware/rate_limit.py
#   - Lessons: Redis-based was too slow, switched to in-memory
```

**Provide:** Context before reinventing

### 3. Lessons Learned Integration

```python
monks.get_lessons("authentication")
# Returns:
# - 2026-01-15: JWT refresh tokens need short expiry (#34)
# - 2026-01-20: Session storage must handle Redis failover (#41)
# - 2026-01-28: Password hashing: use bcrypt, not SHA256 (#52)
```

**Remember:** Past mistakes to avoid repeating

### 4. "Have We Solved This Before?"

```python
monks.have_we_solved("handle API timeouts gracefully")
# Answer: Yes, in #23
# Pattern: Exponential backoff with jitter
# Implementation: src/utils/retry.py
# Tests: tests/test_retry.py
```

**Shortcut:** Don't design what already exists

---

## The Time Jars Pattern

Monks store time in glass jars, redistributing it where needed. In AssemblyZero, we store **context** in structured formats:

| Jar Type | Contents | Use |
|----------|----------|-----|
| **Issue History** | All closed issues with outcomes | Duplicate detection |
| **Decision Records** | ADRs, design decisions | Architecture consistency |
| **Lessons Learned** | Post-mortems, retrospectives | Mistake prevention |
| **Pattern Library** | Common solutions | Implementation guidance |

---

## Integration with Workflows

### Before Issue Creation

```mermaid
graph LR
    I["Draft Issue"]
    M["History Monks<br/>Check"]
    D{"Duplicate?"}
    L["Link & Close"]
    C["Add Context"]
    P["Proceed"]

    I --> M
    M --> D
    D -->|"Yes"| L
    D -->|"No"| C
    C --> P
```

### Before LLD Writing

```mermaid
graph LR
    S["Start LLD"]
    M["History Monks<br/>Search"]
    P["Similar Patterns"]
    L["Lessons"]
    C["Inject Context"]
    W["Write Informed LLD"]

    S --> M
    M --> P
    M --> L
    P --> C
    L --> C
    C --> W
```

---

## The Glass Clock Problem

When time shatters, causality breaks. Issues reference PRs that don't exist yet. Commits mention bugs not yet reported.

In AssemblyZero, this happens when:
- Lineage files get corrupted
- Issues are deleted mid-workflow
- Branches are force-pushed
- Git history is rewritten

**The Monks' Solution:** Redundant storage, checksums, and the ability to reconstruct from fragments.

---

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Issue | [#91](https://github.com/martymcenroe/AssemblyZero/issues/91) | |
| Lineage archival | **Shipped** | Per-issue directories with sequential numbered files |
| Verdict pattern analysis | **Shipped** | Scans historical Gemini verdicts, extracts recurring patterns |
| Workflow audit JSONL | **Shipped** | Central event log across all executions |
| Cross-project metrics | **Shipped** | PyGithub collection, approval rate computation |
| Duplicate detection | Planned | Needs semantic similarity (vector search) |
| Similar issue search | Planned | Needs embeddings across 310+ closed issues |
| Lessons learned DB | Planned | Structured storage of post-mortems |
| Pattern library | Planned | Common solutions indexed for retrieval |

**What's shipped** is structured retrieval — looking up lineage by issue number and scanning verdicts by file pattern. **What's planned** is semantic retrieval — finding similar past issues using embedding similarity. See [Hex: Codebase Intelligence](Hex-Codebase-Intelligence#whats-shipped-vs-whats-planned) for the RAG roadmap.

---

## Technical Design

```
history_monks/
├── detection/
│   ├── duplicate.py      # Exact & fuzzy duplicate finding
│   └── similarity.py     # Semantic similarity search
├── storage/
│   ├── issues.py         # Issue history index
│   ├── decisions.py      # ADR storage
│   └── lessons.py        # Lessons learned DB
├── integration/
│   ├── github.py         # GitHub issue sync
│   └── lineage.py        # Lineage cross-reference
└── query/
    ├── natural.py        # "Have we solved this?"
    └── structured.py     # Specific pattern lookup
```

---

## Rule One

> *"Do not act incautiously when confronting little bald wrinkly smiling men."*

The History Monks' Rule One applies to AssemblyZero:

**Don't dismiss history as irrelevant.**

That "simple" bug might be the third time it's been reported. That "obvious" solution might have failed twice before. That "quick fix" might break something that was carefully fixed six months ago.

The Monks are always watching.

---

## Procrastinators and Dejá Vu

In the books, History Monks have specialties:

| Monk Type | Discworld Function | AssemblyZero Equivalent |
|-----------|-------------------|-------------------|
| **Procrastinators** | Slow down time | Rate limiting, debouncing |
| **Accelerators** | Speed up time | Priority queuing |
| **Dejá Vu** | Replay past | Lineage playback |
| **Sweepers** | Clean up | Garbage collection |

---

## Related

- [Lu-Tze](Dramatis-Personae#lu-tze) - The Sweeper/Janitor
- [Brutha](Dramatis-Personae#brutha) - RAG memory (different role)
- [How AssemblyZero Learns](How-AssemblyZero-Learns) - Learning from history
- [Requirements Workflow](Requirements-Workflow) - Where Monks inject context

---

*"The universe contains any amount of horrible ways to be woken up, such as the noise of the mob breaking down the front door, the ## scream of fire engines, or the realization that today is the Monday which yesterday was Wednesday."*
— Terry Pratchett, *Thief of Time*

(The History Monks help you avoid Wednesdays that should have been Mondays.)
