# Prompt Economics

> Systematic cost optimization for LLM-powered code generation

> *"The reason that the rich were so rich, Vimes reasoned, was because they managed to spend less money."*
> — Terry Pratchett, *Men at Arms*

---

## The Cost Problem

Each file in a TDD implementation requires a full LLM call with the design document (LLD), test scaffolding, repo structure context, and accumulated file context. Without optimization, a 14-file implementation costs $15–20 in API calls. Five optimization layers reduce this to $2–3.

```mermaid
graph TD
    subgraph L1["Layer 1: System Prompt Caching"]
        C1["Stable prompt built once<br/>Files 2+ pay 10% instead of 100%<br/>#643, #625"]
    end

    subgraph L2["Layer 2: Model Routing"]
        C2["Haiku for scaffolding<br/>Sonnet for complex logic<br/>#641"]
    end

    subgraph L3["Layer 3: Batch Generation"]
        C3["Group small files (< 30 lines)<br/>Up to 5 per API call<br/>#647"]
    end

    subgraph L4["Layer 4: Tiered Retry Pruning"]
        C4["Retry 1: full context<br/>Retry 2: relevant section only<br/>#642"]
    end

    subgraph L5["Layer 5: Budget Guards"]
        C5["Per-call tracking<br/>$5 session budget<br/>Circuit breaker<br/>#640, #645, #646"]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
```

---

## Layer 1: System Prompt Caching (#643, #625)

The key insight: the LLD, repo structure, test scaffolding, and architecture context are **identical across all files** in an implementation. Only the per-file instructions change.

| Component | Where It Lives | Changes Per File? |
|-----------|---------------|-------------------|
| LLD content | System prompt | No |
| Repo structure | System prompt | No |
| Test scaffolding | System prompt | No |
| Architecture context | System prompt | No |
| File-specific instructions | User message | **Yes** |
| Completed files context | User message | **Yes** |

**`build_stable_system_prompt()`** constructs the stable portion once before the file loop. Anthropic's `cache_control: {"type": "ephemeral"}` header signals that this content should be cached.

| File | Cache Behavior | Cost |
|------|---------------|------|
| File 1 | Cache creation | 125% of input price |
| File 2 | Cache read | **10% of input price** |
| File 3 | Cache read | **10% of input price** |
| ... | Cache read | **10% of input price** |

**Result:** On a 14-file implementation, files 2–14 pay 10% instead of 100% for the shared context. **90% savings on repeated context.**

Log output: `[CACHE] read=N create=N` for cost visibility.

---

## Layer 2: Model Routing (#641)

Not every file needs the most capable model. Scaffolding and boilerplate are predictable — a cheaper model handles them fine.

| File Type | Model | Cost (per M tokens) |
|-----------|-------|---------------------|
| Test scaffold files | Haiku | $1 / $5 |
| `__init__.py`, `conftest.py` | Haiku | $1 / $5 |
| Small files (< 50 lines) | Haiku | $1 / $5 |
| Everything else | Sonnet | $3 / $15 |

Routing logic lives in `implementation/routing.py`. The model decision is made per-file before the API call.

---

## Layer 3: Batch Generation (#647)

Small files (< 30 lines or special names like `__init__.py`) are grouped into a single API call:

```
=== FILE: src/models/__init__.py ===
[generated content]

=== FILE: src/utils/__init__.py ===
[generated content]

=== FILE: tests/conftest.py ===
[generated content]
```

Up to 5 files per batch. Failed batches fall back to individual generation. Saves ~$0.20 per 10-file implementation by eliminating 4 separate API round-trips.

---

## Layer 4: Tiered Retry Pruning (#642)

When a file fails to generate correctly, retries get progressively smaller prompts:

| Retry | Context Included | Prompt Size |
|-------|-----------------|-------------|
| **Attempt 1** | Full LLD + target file spec + error | 100% |
| **Retry 1** | Full LLD + target file spec + error + previous attempt | ~100% |
| **Retry 2** | Only relevant file section + error + snippet | **40–50%** |

**50–60% prompt size reduction** on final retries, saving ~$0.05–0.10 per retry.

---

## Layer 5: Budget Guards (#640, #645, #646)

Every LLM call returns an `LLMCallResult` with full cost observability:

| Field | Purpose |
|-------|---------|
| `input_tokens` | Prompt tokens consumed |
| `output_tokens` | Completion tokens generated |
| `cache_read_tokens` | Cache hits (10% of input price) |
| `cache_creation_tokens` | Cache writes (125% of input price) |
| `cost_usd` | Calculated cost for this call |

**Session budget**: `--budget $5.00` (default). Circuit breaker estimates next iteration cost and trips if it would exceed the budget.

Cumulative logging: `[LLM] provider=claude model=sonnet input=1024 output=512 cost=$0.02 cumulative=$3.45`

---

## The implement_code.py Split (#655)

The optimization layers above were **blocked** by a monolithic 1,814-line `implement_code.py`. The file was too large to fit in TDD prompts (hit the 50% size gate). Split into 7 focused modules:

| Module | Lines | Responsibility |
|--------|-------|----------------|
| `prompts.py` | 293 | `build_stable_system_prompt()`, `build_single_file_prompt()`, `build_retry_prompt()` |
| `context.py` | 188 | Token estimation, `summarize_file_for_context()` |
| `parsers.py` | 289 | Code extraction, validation, diff parsing |
| `claude_client.py` | 234 | CLI/SDK client, timeouts, progress reporting |
| `orchestrator.py` | 562 | Main loop, retry logic, file validation |
| `routing.py` | — | Model routing decisions (Haiku vs Sonnet) |
| `deprecated.py` | 252 | Backward compatibility for batch-mode functions |

---

## Context Compression

`summarize_file_for_context()` reduces per-file accumulated context from ~20KB to ~2–3KB:

| What's Kept | What's Dropped |
|-------------|----------------|
| Imports | Function bodies |
| Class/function signatures | Internal logic |
| Docstrings | Comments |
| Module-level constants | Implementation details |

Most recent completed file gets full content (for continuity). Earlier files get signatures only.

**Prompt size cap**: `CODE_GEN_PROMPT_CAP = 60,000` characters (#644).

---

## Combined Impact

| Optimization | Savings | When |
|-------------|---------|------|
| System prompt caching | 90% on files 2+ | Every multi-file implementation |
| Model routing | 60–70% on routed files | Scaffolding, boilerplate, small files |
| Batch generation | ~$0.20 per 10-file impl | Small file grouping |
| Tiered retry pruning | 50–60% on retries | Failed file generation |
| Budget guards | Prevents runaway | Always active |

---

## Related

- [Cost Management](Cost-Management) — Three-layer cost control (guardrails)
- [The WinError 206 Hack](The-WinError-206-Hack) — What happens when prompts get too large
- [Implementation Workflow](Implementation-Workflow) — The pipeline that uses these optimizations
