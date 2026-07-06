# RAG and Beyond

> **⚠ SUPERSEDED — RAG was retired (2026-07-06).** AssemblyZero no longer uses vector-store RAG. It was a *similarity* engine aimed at a *ground-truth* problem — grounding the design (LLD) in the real interface surface of the code — and "most similar" is exactly how you retrieve a plausible-but-wrong function name and make interface-hallucination worse. The LLD is now grounded by **Tiphys**, a deterministic structural interface-map (AZ #1688), and the whole RAG subsystem (chromadb + embeddings + the Librarian) was removed. See **ADR-0223** in the repo. This page is preserved below for depth — what was tried, and why it was the wrong tool.

A reader who has heard of RAG (Retrieval-Augmented Generation) and CAG (Cache-Augmented Generation) might expect AssemblyZero to be "a RAG system" or "a CAG system." It is neither, and both. The real shape is a **layered retrieval stack** — four distinct techniques, each fired at the workflow stage where it fits the information need.

This page maps what each technique is, where it lives in code, when it fires, and why it was chosen for that stage.

---

## At a glance

| Technique | What it retrieves | Where the code lives | Where it fires |
|---|---|---|---|
| 1. Classic RAG (vector similarity) | Chunks of governance docs / code entities, ranked by embedding similarity | `assemblyzero/rag/` | LLD generation (the Librarian); coder node prompt prefix |
| 2. AST-based structural retrieval | Function / class / import structure from Python source | `assemblyzero/utils/ast_sentinel.py`, `assemblyzero/workflows/testing/completeness/ast_analyzer.py`, `assemblyzero/workflows/implementation_spec/nodes/analyze_codebase.py`, `assemblyzero/rag/codebase_retrieval.py:parse_python_file` | Pre-processing to feed RAG; stand-alone pattern search in spec writer; symbol validation |
| 3. Full-file loading (CAG-style, capped) | The *entire current content* of files the LLD targets, up to 1MB per file, excerpted to 15KB | `assemblyzero/workflows/implementation_spec/nodes/analyze_codebase.py` (N1 stage) | Spec writer's "what does the file say today?" question |
| 4. Compact AST-summary context | Imports + class / function signatures + docstrings only, no bodies | `assemblyzero/workflows/testing/nodes/implementation/context.py:summarize_file_for_context` | Multi-file generation accumulation — keeps shape of completed files without paying full-body context cost |

Adjacent active infrastructure:

| System | What it does | Where |
|---|---|---|
| Anthropic prompt caching | Keeps the previous turn's prefix warm for 5 minutes — the infrastructure CAG depends on | `assemblyzero/core/llm_provider.py`, `assemblyzero/core/config.py` |

Historical retrieval-adjacent modules (built; no current callers wired into active workflow paths):

| Module | What it was for | Where | Current status |
|---|---|---|---|
| Spelunking | Regex-extracts factual claims from Markdown documents and verifies them against the codebase (issue #534) | `assemblyzero/spelunking/` | Module + tests present. No call sites in `assemblyzero/` or `tools/` beyond the module's own tests. The DEATH workflow's `drift_scorer.py` reimplements similar regex/glob heuristics inline rather than calling spelunking — functionally superseded inside DEATH. Last code touch: 2026-03-01. |
| Janitor + probes | Automated repo hygiene — specialized scanners (`adr_collision`, `dead_references`, `drift`, `harvest`, `inventory_drift`, `links`, `persona_status`, `readme_claims`, `stale_timestamps`, `todo`, `worktrees`) plus fixers and a reporter (issue #94, Lu-Tze) | `assemblyzero/workflows/janitor/` | CLI entry point at `tools/run_janitor_workflow.py` is real and functional (argparse + graph builder), and an integration test exists. No scheduled invocation found; last code touch on the janitor module: 2026-03-06. |

---

## The pipeline view

Where each technique fires across the LLD → implementation spec → code path:

```mermaid
flowchart LR
    Issue[Filed Issue] --> LLDWorkflow[LLD Workflow]
    LLDWorkflow -->|optional| Librarian[(RAG: Librarian<br/>governance docs)]
    Librarian --> LLD[Finalized LLD]
    LLDWorkflow --> LLD

    LLD --> SpecN1[Spec Workflow N1<br/>analyze_codebase]
    SpecN1 -->|each file in LLD| FullFile[Full-File CAG<br/>1MB cap, 15KB excerpt]
    SpecN1 -->|scan for similar| ASTScan[AST Pattern Scan<br/>structural similarity]
    FullFile --> Spec[Implementation Spec]
    ASTScan --> Spec

    Spec --> Coder[Coder Node]
    Coder -->|prepend context| RAGCode[(RAG: Codebase Retrieval<br/>chromaDB query)]
    Coder -->|completed files| SumCAG[Summary CAG<br/>signatures + docstrings only]
    RAGCode --> Output[Generated Code]
    SumCAG --> Output

    classDef rag fill:#e8d5ff,stroke:#7a3eb1
    classDef cag fill:#d5e8ff,stroke:#3e6cb1
    classDef ast fill:#d5ffd5,stroke:#3e9c3e
    class Librarian,RAGCode rag
    class FullFile,SumCAG cag
    class ASTScan ast
```

---

## Technique 1 — Classic RAG (vector similarity)

**Stack:**
- **Vector store:** ChromaDB persistent client, HNSW index, cosine distance — `rag/vector_store.py`
- **Embeddings:** local `sentence-transformers` model `all-MiniLM-L6-v2` (384-dimensional, ~80MB on disk, lazy-loaded) — `rag/embeddings.py`
- **Chunker:** sliding window, 512-token chunks, 50-token overlap — `rag/config.py:30-31`
- **No external embedding API.** OpenAI and Gemini providers are stubbed as `NotImplementedError`. Everything runs locally.

**Two RAG use-cases live behind the same store:**

- **The Librarian (issue #88)** — given an issue brief, retrieves relevant governance documents (ADRs, runbooks, standards) for the LLD generator's context. Wired as an optional sub-workflow at `assemblyzero/workflows/lld/graph.py` — if RAG is up, the librarian fires before the LLD generator; if RAG is down, it skips gracefully.
- **Codebase Retrieval (issue #92)** — given the LLD content, retrieves similar code entities (functions, classes) from the AST-pre-parsed codebase. Wired into the coder node at `assemblyzero/workflows/implementation_spec/nodes/coder_node.py` as a prompt-prefix step.

**Sequence (Librarian flow):**

```mermaid
sequenceDiagram
    participant Workflow as Workflow Node
    participant Librarian as LibrarianNode
    participant Embedder as LocalEmbeddingProvider
    participant Store as VectorStoreManager
    participant Chroma as ChromaDB
    Workflow->>Librarian: retrieve(issue_brief, threshold)
    Librarian->>Embedder: embed_query(brief)
    Embedder->>Embedder: SentenceTransformer.encode()
    Embedder-->>Librarian: 384-dim vector
    Librarian->>Store: query(vector, n=top_k)
    Store->>Chroma: collection.query(...)
    Chroma-->>Store: ids + distances + docs + metadatas
    Store-->>Librarian: list[RetrievedDocument]
    Librarian->>Librarian: filter where score ≥ threshold (default 0.75)
    Librarian-->>Workflow: filtered docs
```

**Cost discipline:** `DEFAULT_TOKEN_BUDGET = 4096`, `DEFAULT_SIMILARITY_THRESHOLD = 0.75`, `DEFAULT_MAX_RESULTS = 10` — `rag/codebase_retrieval.py:71-74`. Retrieval is **fail-open** everywhere: if RAG is down (vector store missing, dependencies not installed, embedding model load failure), the workflow continues without retrieved context rather than crashing.

---

## Technique 2 — AST-based structural retrieval

Uses Python's native `ast` module. No tree-sitter — which means non-Python files don't get structural parsing. The reason this isn't a limitation: AssemblyZero's own code is Python, and the workflows that need structural awareness are operating on Python source.

AST traversal appears in two roles:

**As pre-processing for RAG.** `rag/codebase_retrieval.py:parse_python_file` and `scan_codebase` extract function and class entities from Python files into `CodeChunk` records before they're embedded and stored. The vector store ends up indexed by code entity, not by raw text — so a query for "how do I structure a workflow node" can return whole function bodies, not arbitrary text windows.

**Stand-alone, with no RAG involvement:**

- `assemblyzero/utils/ast_sentinel.py` — a `SymbolSentinel` `NodeVisitor` that tracks scopes and detects undefined names. Used for static validation before generated code is committed.
- `assemblyzero/workflows/testing/completeness/ast_analyzer.py` — analyzes the completeness of generated test suites against the spec.
- `assemblyzero/workflows/testing/nodes/implementation/parsers.py` + `import_validator.py` — validate the structure of the generated implementation.
- `assemblyzero/workflows/implementation_spec/nodes/analyze_codebase.py:N1` — scans the codebase for *structurally similar* implementation patterns (same shape of class hierarchy, same signature pattern) to guide spec generation. This is structural similarity, not text similarity — RAG would miss it.

---

## Technique 3 — Full-file loading (CAG-style, capped)

This is the technique most often missed when people see "AssemblyZero uses RAG." A whole class of context needs is served by handing the LLM the **entire current contents of specific files**, not retrieved chunks.

**Where:** `assemblyzero/workflows/implementation_spec/nodes/analyze_codebase.py` — the implementation-spec N1 stage.

**What it does:** Reads ENTIRE files (up to **1MB per file** — `MAX_FILE_SIZE_BYTES = 1_000_000`) listed in the LLD as Modify or Delete targets. Extracts up to **15KB excerpts** (`MAX_EXCERPT_CHARS = 15_000`) per file and stuffs them into the spec state's `current_state_snapshots` field, keyed by file path. The spec writer sees the actual file content, not embedding-retrieved chunks.

**Why this isn't RAG:** the spec writer needs the *current* state of every file it's going to modify. Chunk-level retrieval would miss structural context (a class definition split across chunks, imports not retrieved because they don't match the query keywords). Token budget is large but bounded, and the file set is small (the LLD lists what to touch — typically 1-10 files).

This is "CAG-style" in shape — the model gets the actual content, not a retrieved approximation — but capped to a token budget the spec stage can afford.

---

## Technique 4 — Compact AST-summary context

A variant of CAG where you give the model the **shape** of files without their full **bodies**.

**Where:** `assemblyzero/workflows/testing/nodes/implementation/context.py:summarize_file_for_context` — issue #373.

**What it does:** For files that have already been generated in a multi-file run, instead of including the full file body in the next file's context, the function extracts only imports, class signatures, function signatures, and docstrings via AST. Issue #373's measurement: **20KB → 2-3KB per file.**

**Why:** generating file N+1 needs to know what file N exports (so it can call into it correctly), but doesn't need to know HOW file N implements its exports. Structural summary preserves the callable surface while compressing context to ~10–15% of the original.

This is the cleanest example of "match the technique to the information need": the same file contributes a full body when it's a target-to-modify (Technique 3) and a structural summary when it's a completed-dependency (Technique 4).

---

## Decision: which technique fires when

```mermaid
flowchart TD
    Start[Need information from the codebase or docs] --> Q1{What kind of information?}
    Q1 -->|"Conceptual / relational<br/>(how do we do X?)"| RAG[Classic RAG<br/>vector similarity]
    Q1 -->|"Structural<br/>(what's the shape of X?)"| AST[AST extraction]
    Q1 -->|"Current state of a known file"| Q2{File size?}
    Q1 -->|"Surface of an already-built file"| Summary[AST-summary CAG]
    Q2 -->|"≤ 1MB AND ≤ 15KB excerpt budget"| Full[Full-file CAG]
    Q2 -->|"Larger / unbounded"| RAG
```

In practice:

| Stage | Technique used | Why |
|---|---|---|
| LLD generation | RAG (Librarian over governance docs) | Corpus is large and topic-relevant; chunk-level retrieval is the right grain |
| Spec writer N1 — analyze_codebase | Full-file CAG (1MB cap, 15KB excerpts) | Writer needs CURRENT state of files-to-modify; chunks would miss structure |
| Spec writer N1 — pattern search | AST scan + heuristic match | Looking for *structural* similarity, not text similarity |
| Coder node | RAG (codebase_retrieval) | Pulling small examples of "how is X done elsewhere" |
| Multi-file accumulation | Summary CAG (signatures only) | Need shape of completed files without paying for bodies |

---

## Adjacent active infrastructure

**Anthropic prompt caching** (`assemblyzero/core/llm_provider.py`, `assemblyzero/core/config.py`) is the infrastructure layer that makes CAG affordable. Without it, every CAG turn would re-tokenize the prefix; with it, the prefix stays warm for 5 minutes and successive calls amortize the cost. AssemblyZero's loop pacing is calibrated against this 5-minute TTL (see [[#Cache Discipline (cache-warm vs cache-cold)]] in [[Concept-Field-Guide]]).

---

## Historical retrieval-adjacent modules

The two modules below were built as part of the retrieval-adjacent surface. Both are present in the codebase with their tests intact, but neither is currently wired into an active workflow path. They are documented here for accurate code-surface coverage; a reader exploring the repo will encounter them.

**Spelunking** (`assemblyzero/spelunking/`, issue #534) was built to regex-extract factual claims from Markdown documents (file counts, "last updated" timestamps, named files, negations) and verify them against the codebase. Pattern: extract → verify → drift report.

*Status:* module + tests present. No call sites in `assemblyzero/` or `tools/` beyond the module's own tests. The DEATH workflow's `drift_scorer.py` reimplements similar regex/glob heuristics inline rather than calling spelunking — functionally superseded inside DEATH. Last code touch: 2026-03-01.

**Janitor and probes** (`assemblyzero/workflows/janitor/`, issue #94 — *Lu-Tze*) was built as an automated repo-hygiene workflow. Twelve specialized probes (`adr_collision`, `dead_references`, `drift`, `harvest`, `inventory_drift`, `links`, `persona_status`, `readme_claims`, `stale_timestamps`, `todo`, `worktrees`) plus a fixers layer and a reporter, exposed via the CLI tool `tools/run_janitor_workflow.py` (argparse for `--scope`, `--auto-fix`, `--dry-run`, `--create-pr`, `--reporter`).

*Status:* CLI entry point is real and functional, and an integration test exists at `tests/integration/test_janitor_workflow.py`. No scheduled invocation, no skill or runbook reference to running it, no mention in recent handoff logs. Last code touch on the janitor module: 2026-03-06. Dormant, not deleted — could be revived without rewriting.

---

## What's intentionally NOT in the code

| Technique | Why not |
|---|---|
| BM25 / lexical full-text search | Vector RAG + AST extraction cover the conceptual + structural cases; lexical would be a third index to maintain for marginal lift |
| Tree-sitter | Python's native `ast` is sufficient for the Python-only target surface; tree-sitter would matter if the workflows operated on non-Python source |
| External embedding APIs (OpenAI, Voyage, Cohere) | Local `all-MiniLM-L6-v2` keeps the system offline-capable and removes a per-query cost; the providers are stubbed for future opt-in |
| Reranker (cross-encoder, Cohere rerank) | Empirically the threshold-filter at 0.75 has worked; reranking would add latency for marginal precision lift |
| Knowledge graph (Neo4j, networkx) | AST + RAG cover the structural and semantic cases; a graph layer would duplicate both |
| Hybrid sparse + dense (SPLADE, BM25 + vector) | Same reasoning as plain BM25 |

These absences are **design choices**, not gaps. Adding any of them moves the cost-benefit balance for a small recall lift; the threshold for adoption is "RAG fails in a measurable way on a specific corpus." That hasn't happened yet.

---

## Related concepts

- [[Concept-Field-Guide]] — the load-bearing concept lookup; this page is referenced from the *Retrieval Stack* entry there
- [[Multi-Agent-Orchestration]] — retrieval techniques are wired as nodes in the orchestration graph
- [[Workflow-Reliability]] — the fail-open discipline for RAG retrieval
- [[Prompt-Economics]] — cache discipline and token-budget management
