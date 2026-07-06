# Hex: Codebase Intelligence

> **⚠ SUPERSEDED — the RAG codebase-retrieval layer was retired (2026-07-06).** The vector-store / embedding "semantic search" described below was a *similarity* tool aimed at a *ground-truth* problem and was removed. Codebase grounding for the design (LLD) stage is now **Tiphys** — deterministic AST extraction of the real public interface surface (AZ #1688), no embeddings. See **ADR-0223**. The AST-based understanding this page also mentions survives in the spec stage's `analyze_codebase` node; the RAG/semantic-search half is gone. Preserved below for depth.

**The codebase intelligence layer provides AST-based code understanding, semantic search, and smart context injection for all workflows.** It enables agents to follow existing patterns rather than inventing new ones.

> *"+++DIVIDE BY CUCUMBER ERROR. PLEASE REINSTALL UNIVERSE AND REBOOT+++"*

> **Status (as of 2026-06-06):** "Hex" is the Discworld framing for AssemblyZero's **active RAG codebase-retrieval layer**. The capabilities described on this page — AST-based code understanding, semantic search over code chunks, smart context injection — are implemented in `assemblyzero/rag/codebase_retrieval.py` and the wider `assemblyzero/rag/` package, NOT in a module named `hex_*.py`. The implementation is real and live; the *name* is Discworld metaphor. For the actual code, technique details, and integration points, see [[RAG-and-Beyond]]. See [[State-of-Activation]] for the full wiki-wide audit.

---

## The Character

**Source:** *Soul Music*, *Hogfather*, *The Science of Discworld*

Hex is Unseen University's thinking engine—a computer made of ants, beehives, an aquarium, glass tubes, and a teddy bear named Wuffles (for added capacity). It processes queries and returns answers, occasionally experiencing existential errors.

No one is quite sure how Hex works. Parts appear overnight that no one added. The ants seem to know what they're doing. It occasionally makes requests ("ANTHILL INSIDE" became standard equipment after Hex asked for it). When asked whether it's alive, it replied "+++UNSURE. ASK ME AGAIN LATER+++"

---

## The Function: Codebase Intelligence Layer

In AssemblyZero, Hex handles **codebase intelligence**—understanding the structure and semantics of code beyond simple text search.

```mermaid
graph TD
    subgraph Input["CODEBASE"]
        PY["Python Files"]
        TS["TypeScript Files"]
        MD["Documentation"]
    end

    subgraph Hex["HEX PROCESSING"]
        AST["AST Parsing"]
        IDX["Index Building"]
        EMB["Embeddings"]
    end

    subgraph Output["INTELLIGENCE"]
        Q["Semantic Queries"]
        R["Code RAG"]
        A["Smart Context"]
    end

    PY --> AST
    TS --> AST
    MD --> EMB
    AST --> IDX
    IDX --> Q
    EMB --> R
    Q --> A
    R --> A
```

---

## What Hex Provides

### 1. AST-Based Indexing

Unlike text search, Hex understands code structure:

```python
# Text search finds "authenticate" anywhere
grep -r "authenticate" .

# Hex finds the authenticate FUNCTION
hex.find_function("authenticate")
# Returns: src/auth/core.py:45 - def authenticate(user, token) -> bool

# Hex finds callers
hex.find_callers("authenticate")
# Returns: [src/api/login.py:23, src/api/refresh.py:12, ...]
```

### 2. Signature Extraction

```python
hex.get_signature("UserService")
# Returns:
# class UserService:
#     def create(self, email: str, password: str) -> User
#     def delete(self, user_id: int) -> bool
#     def find_by_email(self, email: str) -> Optional[User]
```

### 3. Dependency Mapping

```python
hex.get_dependencies("src/feature.py")
# Returns:
# imports:
#   - src.core.base: BaseClass
#   - src.utils.helpers: format_date, validate_email
# imported_by:
#   - src.api.endpoints: uses Feature
#   - tests.test_feature: tests Feature
```

### 4. Code RAG

When agents need context for implementation:

```python
hex.search("how does authentication work", top_k=5)
# Returns semantically relevant code snippets
# Not just keyword matches
```

---

## The Smart Engineer Pattern

Hex enables the "Smart Engineer" injection—giving agents the context a senior engineer would have:

```mermaid
graph LR
    T["Task: Add caching"]
    H["Hex: Find similar<br/>patterns in codebase"]
    C["Context: Here's how<br/>we do caching elsewhere"]
    A["Agent: Implement<br/>following patterns"]

    T --> H
    H --> C
    C --> A
```

Instead of inventing new patterns, agents follow existing conventions.

---

## Why Not Just Grep?

| Capability | Grep | Hex |
|------------|------|-----|
| Find text "authenticate" | Yes | Yes |
| Find function `authenticate()` | Partial | Yes |
| Find all callers | No | Yes |
| Understand inheritance | No | Yes |
| Semantic similarity | No | Yes |
| Cross-file relationships | Manual | Automatic |

---

## Integration with Workflows

### Requirements Workflow
- Find similar features already implemented
- Identify patterns to follow
- Detect potential conflicts with existing code

### Implementation Workflow
- Inject relevant code context
- Find tests to model new tests on
- Identify files affected by changes

### Code Review
- Check pattern compliance
- Find existing implementations of similar logic
- Detect inconsistencies with codebase style

---

## What's Shipped vs. What's Planned

### Shipped: Structured Retrieval

AssemblyZero uses **structured document retrieval** — not embedding-based RAG — for its code generation pipeline. This is a deliberate architectural choice:

| Mechanism | What It Does | Status |
|-----------|-------------|--------|
| **LLD injection** | Full design document injected into every TDD iteration | **Production** |
| **Artifact passing** | Each pipeline stage receives typed artifacts from previous stages | **Production** |
| **AST completeness analysis** | Anti-stub detection via AST parsing (NotImplementedError, pass, trivial returns) | **Production** |
| **File path validation** | Enforces LLD-declared paths, blocks phantom file references | **Production** |
| **Test output feedback** | Previous iteration's pytest output fed back as context | **Production** |
| **Lineage retrieval** | Sequential numbered files per issue for full reconstructability | **Production** |
| **Verdict pattern analysis** | Scans historical Gemini verdicts for recurring patterns | **Production** |

### Why Structured Retrieval (Not Vector Search)

For a code generation pipeline, you need the *right* context, not the *most similar* context:

| Need | Structured Retrieval | Vector RAG |
|------|---------------------|------------|
| "Give me this issue's LLD" | Direct path lookup — instant, exact | Unnecessary similarity search |
| "What failed last iteration?" | Read test output file — deterministic | Would return "similar" failures, not *this* failure |
| "What files did I already implement?" | Scan worktree — complete | Might miss files with unusual names |
| "Have we solved this before?" | **Gap** — keyword search only | **Would excel** — semantic similarity across 310+ issues |

The pipeline knows *exactly* what it needs because the stage structure defines it. Embeddings add value for cross-issue intelligence — finding similar past solutions when starting new work.

### Planned: Embedding-Based Intelligence

| Component | Status | Value |
|-----------|--------|-------|
| Issue | [#92](https://github.com/martymcenroe/AssemblyZero/issues/92) | |
| Code embeddings | Planned | Find similar code patterns across codebase |
| Semantic issue search | Planned | "Have we solved this before?" with fuzzy matching |
| AST-based indexing | Planned | Function/class/caller relationships |
| Cross-repo RAG | Planned | Intelligence across AssemblyZero, Aletheia, Talos |

When we build this, the evaluation criteria for a vector database will be: operational simplicity (single machine, not a cluster), Python SDK quality, and metadata filtering alongside similarity search. Leading candidates: **pgvector** (familiar PostgreSQL, low ops overhead) or **ChromaDB** (lightweight, good Python SDK).

---

## Technical Architecture

```
hex/
├── parser/
│   ├── python_ast.py     # Python AST parsing
│   └── typescript_ast.py # TypeScript AST parsing
├── index/
│   ├── symbol_index.py   # Function/class index
│   ├── call_graph.py     # Who calls what
│   └── import_graph.py   # Dependency relationships
├── embeddings/
│   ├── code_embedder.py  # Code to vectors
│   └── doc_embedder.py   # Docs to vectors
└── query/
    ├── semantic.py       # Natural language queries
    └── structural.py     # AST-based queries
```

---

## The Wuffles Component

In the books, Hex requested a teddy bear for unexplained reasons. It improved performance.

In AssemblyZero Hex, "Wuffles" is the **comfort component**—small affordances that make the system work better for humans:

| Wuffles Feature | Purpose |
|-----------------|---------|
| Progress indicators | Know Hex is working |
| Readable output | Human-friendly results |
| Gentle error messages | Not just stack traces |
| "Did you mean?" suggestions | Typo recovery |

Sometimes you just need a teddy bear.

---

## Future: The Ants

Hex's ants represent **incremental background processing**:

- Index changes as files are modified
- Rebuild embeddings in spare cycles
- Detect when index is stale
- Self-repair corrupted indexes

The ants are always working, even when you're not looking.

---

## Related

- [Ponder Stibbons](Ponder-Stibbons) - Works with Hex on processing
- [The Librarian](Dramatis-Personae#the-librarian) - Documentation indexing
- [Brutha](Dramatis-Personae#brutha) - RAG memory layer
- [Multi-Agent Orchestration](Multi-Agent-Orchestration) - Where Hex fits

---

*"The University had a computer. It was called Hex.
No one knew how it worked, but it did.
That was the main thing."*
— Terry Pratchett
