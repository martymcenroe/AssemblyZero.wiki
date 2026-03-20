# The WinError 206 Hack

> How a temp directory and a fake `.git` folder bypassed Windows' hardest limit

---

## The Problem

Windows' `CreateProcessW` system call has a hard limit of **32,767 characters** for the entire command line when creating a new process. When AssemblyZero assembles large system prompts — an LLD for 14 files with 39 test scenarios, plus test scaffolding and repo structure context — they exceed 20,000 characters.

Result: `WinError 206: The filename or extension is too long` (#787).

**Why this matters:** The TDD workflow couldn't run complex implementations on Windows — the platform most enterprise developers use. The pipeline was broken for any non-trivial issue.

---

## The Insight

`claude -p` (Claude Code's print mode) automatically loads a `CLAUDE.md` file from the current project root as project context. Anthropic's prompt caching still applies to it. The system prompt doesn't need to be a CLI argument.

---

## The Solution

In `llm_provider.py`, `ClaudeCLIProvider.invoke()` (PR #788):

```python
SYSTEM_PROMPT_CLI_LIMIT = 20_000  # Safe margin below 32,767

use_tempdir_prompt = (
    system_prompt
    and len(system_prompt) > self.SYSTEM_PROMPT_CLI_LIMIT
)

if system_prompt and not use_tempdir_prompt:
    cmd.extend(["--system-prompt", system_prompt])  # Normal path

# When using temp dir, wrap in TemporaryDirectory context manager
if use_tempdir_prompt:
    _dir_ctx = tempfile.TemporaryDirectory()
else:
    _dir_ctx = nullcontext(None)

with _dir_ctx as temp_path:
    if temp_path:
        # Write system prompt as CLAUDE.md
        Path(temp_path, "CLAUDE.md").write_text(system_prompt, encoding="utf-8")
        # Fake .git so claude -p recognizes it as project root
        Path(temp_path, ".git").mkdir()
        # Switch setting sources to load the CLAUDE.md
        idx = cmd.index("--setting-sources")
        cmd[idx + 1] = "user,project"

    proc = subprocess.Popen(
        cmd,
        cwd=temp_path,  # None when not using temp dir
        # ... rest of Popen args
    )
```

### Step by Step

1. **Check size**: Is the system prompt > 20,000 chars?
2. **Create temp dir**: `tempfile.TemporaryDirectory()` — auto-cleans on exit
3. **Write CLAUDE.md**: The system prompt becomes the project context file
4. **Create `.git` marker**: So `claude -p` recognizes the temp dir as a project root
5. **Switch settings**: `--setting-sources` from `"user"` to `"user,project"` to load the CLAUDE.md
6. **Set cwd**: Subprocess runs from the temp dir
7. **Automatic cleanup**: Context manager deletes temp dir when done (success or error)

Small prompts (< 20K chars) take the unchanged fast path via `--system-prompt`.

---

## Why It's Elegant

| Property | How |
|----------|-----|
| **Exploits existing behavior** | `claude -p` already loads CLAUDE.md — no new CLI flags |
| **Preserves prompt caching** | Anthropic's optimization still applies to project context |
| **Completely transparent** | Same `invoke()` signature — downstream code sees nothing |
| **Safe cleanup** | Context manager guarantees deletion even on errors |
| **Cross-platform** | Windows unblocked; Unix unaffected (same behavior) |
| **Conservative threshold** | 20K limit leaves generous margin below the 32K hard limit |
| **Zero overhead for small prompts** | `nullcontext(None)` as the no-op path |

---

## Test Coverage

Three unit tests verify both paths:

| Test | What It Verifies |
|------|-----------------|
| `test_small_system_prompt_uses_cli_arg` | Small prompts use `--system-prompt` arg, `cwd` is `None` |
| `test_large_system_prompt_uses_tempdir` | Large prompts: no `--system-prompt`, `user,project` setting, `cwd` set |
| `test_tempdir_cleanup_after_invoke` | Temp dir path no longer exists after `invoke()` returns |

---

## Rejected Alternatives

| Alternative | Why Rejected |
|-------------|-------------|
| Write to a fixed temp file | No cleanup guarantee; stale files accumulate |
| Pipe via stdin | `claude -p` doesn't read system prompt from stdin |
| Truncate the prompt | Loses critical LLD context — degrades code quality |
| Split into multiple calls | Breaks the single-file-generation contract |
| Use API instead of CLI | Loses the free Max subscription benefit |

---

## Related

- #774 — The LLM instrumentation issue that first exposed WinError 206
- #643 — Splitting stable LLD into system prompt (created the large prompt pattern)
- [Prompt Economics](Prompt-Economics) — The optimization stack that produces these large prompts
- [Implementation Workflow](Implementation-Workflow) — The TDD pipeline this unblocked
