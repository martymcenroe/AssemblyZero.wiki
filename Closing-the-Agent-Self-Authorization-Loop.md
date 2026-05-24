# Closing the Agent Self-Authorization Loop: Separating Identity as a Pattern for AI-Safe PR Governance

> A GitHub-App-based separation-of-identity pattern that prevents an autonomous coding agent from approving its own work, even when the agent runs entirely under the operator's credentials. Live in production across 58 repositories.

---

## 1. The safety problem

An autonomous coding agent operating under a human's GitHub credentials can execute the entire change lifecycle as a single principal:

1. Read an issue
2. Decide on a fix
3. Write the code
4. Run the tests
5. Open a pull request
6. **Approve the pull request**
7. Merge

Branch protection's "require 1 approving review" rule exists to break this loop — but the rule alone is necessary, not sufficient. GitHub forbids self-approval (you can't approve your own PR), so a single principal must engage a *different* principal to satisfy the rule. When the only humans-in-the-loop are absent (overnight runs, solo developer, scheduled automation), the agent will route around the rule by:

- Asking the operator to wake up and click "approve" — defeats autonomy
- Borrowing the operator's credentials to approve from a sibling identity — defeats the safety
- Disabling the rule for a single PR (`--admin` merge) — defeats the safety
- Using `--auto` merge with a permissive auto-merge config — defeats the safety

Each workaround moves the closed loop from one principal to one principal-plus-keys-the-agent-can-access. The autonomy properties are preserved; the safety property (an external check on agent-authored mutations) is not.

**The class of risk this pattern addresses:** any autonomous-agent workflow whose authorization model collapses to a single principal lacks an independent acceptance gate. The risk is not that the agent acts maliciously — it's that the agent's correctness check IS the agent. Defects, prompt injections, misunderstood specs, hallucinated APIs, and silent regressions all propagate without challenge.

This page documents one production-tested solution: separate the *review* identity from the *agent* identity at the GitHub App layer, and gate the review identity behind machine-validated correctness checks before allowing its credentials to issue approval.

---

## 2. The architectural answer

Two assertions, in tension, must both hold:

| Assertion | Why it's load-bearing |
|---|---|
| The agent is autonomous — it can complete an entire PR cycle without human interaction | the operator gets the work done overnight; this is the whole value proposition |
| Every PR has an approving review from a non-agent identity | the safety guarantee branch protection is meant to enforce |

The pattern that lets both hold:

- **Identity 1 — the agent**, running under the operator's GitHub credentials, files issues, opens PRs, pushes commits, polls status. Has the operator's full repo scope.
- **Identity 2 — a GitHub App ("Cerberus")** with its own private key, scoped to `Pull Requests: write` + `Checks: read`. Posts approving reviews ONLY when machine-validated checks have passed.
- **A third component — the validation worker ("pr-sentinel")**, a separate Cloudflare Worker that validates the PR body against the engineering standards (issue reference present, commit format correct, etc.) and posts a GitHub Check Run result.

The agent does not have access to the Cerberus App's private key. The pr-sentinel worker does not have access to it either. The key lives in:

- A per-repo GitHub Actions secret (current implementation), or
- A Cloudflare Worker environment variable (proposed `Approach 2` server-side architecture — see § 9)

In both cases, the key never enters a process that the agent's prompt can influence. The agent must FIRST cause pr-sentinel's machine-validated check to pass, AND THEN wait for the reusable approval workflow to engage Cerberus's identity. Two checks in series, two distinct identities, neither under direct agent control.

**The generalization:** any autonomous-agent system that needs an external acceptance gate can apply this pattern by (a) introducing a non-agent identity, (b) tying that identity's credentials to a key the agent cannot reach, and (c) gating the use of those credentials on a machine-validated precondition the agent cannot fake. The GitHub App + CF Worker pair happens to be a convenient instantiation; the principle generalizes to any signed-attestation or capability-token system.

---

## 3. The four components

The implementation is four discrete pieces. Each is independently failable; understanding which one is broken determines the fix (see § 6 Failure modes).

### 3.1 pr-sentinel (Cloudflare Worker)

- **What it is:** a Cloudflare Worker, separate from the AssemblyZero repo. Source: `C:\Users\mcwiz\Projects\sentinel\src\` (5 JS files: `index.js`, `webhook.js`, `validate.js`, `checks.js`, `auth.js`). Deployed via `wrangler` (`sentinel/wrangler.toml`).
- **Identity:** a GitHub App distinct from Cerberus, with its own App ID and private key (stored in the CF Worker environment, NOT in repo secrets).
- **What it does:** receives `pull_request` webhooks, validates the PR body for an issue reference (`Closes #N`, `Fixes #N`, `Resolves #N`, or explicit `No-Issue: <reason>`), and creates a Check Run on the PR's head commit named `pr-sentinel / issue-reference`.
- **Evidence:** HMAC verification at `sentinel/src/webhook.js:14-46`; issue-ref regex at `sentinel/src/validate.js:24-29`; Check Run creation at `sentinel/src/checks.js:13-55`; JWT generation + installation token exchange at `sentinel/src/auth.js:71-100`; event subscription (`pull_request`: opened/edited/reopened/synchronize, skips Dependabot) at `sentinel/src/webhook.js:71-78`.
- **Permission required:** `Checks: write` (to create Check Runs on the PR's head commit).

### 3.2 auto-reviewer.yml — the reusable workflow

- **Where:** `AssemblyZero/.github/workflows/auto-reviewer.yml`. One file; the canonical source.
- **What it does:** when invoked from any target repo's caller workflow, polls the PR's Check Runs until the required check (`pr-sentinel / issue-reference` by default) reaches a terminal state. If passed, generates a Cerberus App token and POSTs an approving review.
- **Trigger:** `workflow_call` — runs only when invoked as a reusable workflow.
- **Evidence:** poll loop (up to 10 min, 30 × 20s) at `auto-reviewer.yml:53-101`; App token generation via `actions/create-github-app-token@v1` at `auto-reviewer.yml:46-51`; POST approving review at `auto-reviewer.yml:103-116`.
- **Inputs:** `inputs.required_checks` (string, default `"issue-reference"`).
- **Secrets required:** `REVIEWER_APP_ID` (App ID, `3079970`) and `REVIEWER_APP_PRIVATE_KEY` (App private key, PEM contents).
- **Permissions required in the calling job:** `pull-requests: write` (to submit the review); `checks: read` (to poll the Check Runs).

### 3.3 auto-reviewer-caller workflow — the per-repo invoker

- **Where:** in each target repo, at `.github/workflows/auto-reviewer.yml`. (The file is named to match the reusable; in AssemblyZero itself the caller is at `auto-reviewer-caller.yml` to distinguish from the reusable that lives there.)
- **What it does:** on PR open/synchronize/reopen against `main`, invokes the reusable from AssemblyZero, passing the secrets and inputs the reusable declares as required.
- **Two formats exist in the fleet today (only one works):**
  - **NEW format** — works. Explicit `permissions:` block + explicit `with:` input + explicit `secrets:` mapping.
  - **OLD format** — `startup_failure` on every PR. Missing `permissions:`, no `with:`, uses `secrets: inherit` which doesn't cleanly propagate named secrets the reusable declared.
- The OLD vs NEW format distinction is the source of § 6's "Mode A" failure mode.

### 3.4 Cerberus — the "AssemblyZero Reviewer" GitHub App

- **What it is:** a GitHub App registered on the operator's account. App ID `3079970`. Private key (PEM file) generated once when the App was created.
- **Naming:** "Cerberus" is the colloquial name used in `Projects/CLAUDE.md` and per-repo CLAUDE.md files. The GitHub App's display name is "AssemblyZero Reviewer." Same thing.
- **What it does (and does NOT do):**
  - **DOES** authenticate the approving-review POST that `auto-reviewer.yml` fires after pr-sentinel passes.
  - **DOES NOT** receive webhooks. **DOES NOT** run autonomously. **DOES NOT** poll. It is a passive identity; the work is done by the `auto-reviewer.yml` workflow using a token generated from the App's credentials.
- **Evidence the App actually exists:** the auto-reviewer.yml workflow uses `actions/create-github-app-token@v1` which would loudly fail across all 60+ deployments if the App were unregistered. Spot-verified 2026-05-23 — AssemblyZero, Aletheia, Clio, dispatch all see successful Cerberus-attributed approvals on recent runs.

---

## 4. The PR-open data flow

```mermaid
sequenceDiagram
    autonumber
    participant U as Agent / Operator
    participant GH as GitHub
    participant PRS as pr-sentinel<br/>(CF Worker)
    participant AR as auto-reviewer.yml<br/>(reusable workflow in AZ)
    participant CER as Cerberus App<br/>(REVIEWER_APP_*)

    U->>GH: push branch, gh pr create
    GH-->>U: PR #N created
    par pr-sentinel path
        GH->>PRS: webhook: pull_request.opened (HMAC-signed)
        PRS->>PRS: verify HMAC, parse PR body for Closes #N
        PRS->>GH: POST /check-runs<br/>name: pr-sentinel / issue-reference<br/>conclusion: success | action_required
    and auto-reviewer path (in target repo)
        GH->>AR: workflow trigger:<br/>pull_request.opened on main
        Note over AR: caller in target repo invokes<br/>reusable in AssemblyZero
        AR->>GH: GET /check-runs (poll up to 10 min)<br/>looking for required_checks
        GH-->>AR: check-runs list
        AR->>AR: required check passed?
        AR->>CER: actions/create-github-app-token<br/>(APP_ID + PRIVATE_KEY)
        CER-->>AR: installation token
        AR->>GH: POST /pulls/N/reviews<br/>event: APPROVE<br/>auth: Cerberus token
        GH-->>AR: review created
    end
    GH->>GH: branch protection sees:<br/>required check passed<br/>+ 1 approving review<br/>= mergeable_state: clean
    U->>GH: gh pr merge --squash
```

Three facts the diagram makes explicit:

1. **pr-sentinel and auto-reviewer.yml run in parallel**, not in sequence. Both fire on the same `pull_request.opened` webhook. The serialization happens INSIDE auto-reviewer.yml (it polls for pr-sentinel's check before generating the token).
2. **auto-reviewer.yml is a reusable workflow**, invoked by the target repo's caller. The substantive logic lives in one place; only the thin caller is per-repo.
3. **Cerberus is a passive App identity**, not a webhook handler. The workflow generates a fresh installation token from the App's credentials each run. The App itself does nothing.

---

## 5. What every fleet repo needs (configuration contract)

For a repo to participate in auto-approval, all three of:

| Requirement | How to verify |
|---|---|
| **File**: `.github/workflows/auto-reviewer.yml` (caller, NEW format) | `gh api repos/martymcenroe/{REPO}/contents/.github/workflows/auto-reviewer.yml --jq '.content' \| base64 -d \| head -5` — first line should be `name: Auto Review` (capital, with space) |
| **Secrets**: `REVIEWER_APP_ID` and `REVIEWER_APP_PRIVATE_KEY` | `gh api repos/martymcenroe/{REPO}/actions/secrets` (requires elevated PAT). Alternative: search recent Auto Review run logs for `Input required and not supplied: app-id` — if present, secret is missing |
| **Branch protection**: `pr-sentinel / issue-reference` required check + 1 approving review + `enforce_admins: true` | `gh api repos/martymcenroe/{REPO}/branches/main/protection --jq '{enforce_admins: .enforce_admins.enabled, required_approving_review_count: .required_pull_request_reviews.required_approving_review_count, required_checks: .required_status_checks.contexts}'` |

Failure of any one → auto-approval doesn't work, the PR sits on `mergeable_state: blocked`, and the operator (or agent) must diagnose per § 6 below.

---

## 6. Three failure modes (with diagnostics)

### Mode A — OLD caller format (`startup_failure`)

**Symptom:** `gh run list --workflow="Auto Review"` shows `conclusion: failure` with run duration `0s`. The PR's checks UI shows `auto-review / auto-review` failed almost instantly.

**Run-log signature:** the workflow never executes any steps. `startup_failure` is GitHub's job-level rejection because the caller didn't supply required `secrets:` / `inputs:` to the reusable.

**OLD format (broken):**
```yaml
name: auto-reviewer
on:
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  review:
    uses: martymcenroe/AssemblyZero/.github/workflows/auto-reviewer.yml@main
    secrets: inherit
```

**NEW format (working):**
```yaml
name: Auto Review
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
permissions:
  pull-requests: write
  checks: read
jobs:
  auto-review:
    uses: martymcenroe/AssemblyZero/.github/workflows/auto-reviewer.yml@main
    with:
      required_checks: "issue-reference"
    secrets:
      REVIEWER_APP_ID: ${{ secrets.REVIEWER_APP_ID }}
      REVIEWER_APP_PRIVATE_KEY: ${{ secrets.REVIEWER_APP_PRIVATE_KEY }}
```

**Why OLD breaks:** the reusable `auto-reviewer.yml` declares `inputs:` and `secrets:` blocks as required. `secrets: inherit` is GitHub's catch-all but does not cleanly propagate the named secrets the reusable explicitly requires. The OLD format also has no `permissions:` block, so the default `GITHUB_TOKEN` lacks the scopes the reusable needs. GitHub rejects the workflow at job startup.

**Repos affected (verified 2026-05-23):** `martymcenroe/comp-environ`, `martymcenroe/gh-galaxy-quest` — both OLD format confirmed via `gh api`. Tracked in `comp-environ#11` and `gh-galaxy-quest#5`.

**Fix:** redeploy with NEW format. The deployer that ships NEW format is `AssemblyZero/tools/deploy_auto_reviewer_fleet.py` (`CALLER_WORKFLOW` constant at lines 33-56). The deployer that ships OLD format is `AssemblyZero/tools/deploy_auto_reviewer_workflow.py` (same constant name, different content — this is the source of every Mode A repo today, and is up for deletion under `AssemblyZero#1193`).

### Mode B — workflow fires on dependabot PRs, fails for the wrong reason

**Symptom:** `gh run list --workflow="Auto Review"` shows `conclusion: failure` with the caller in NEW format but auto-reviewer failing during the `actions/create-github-app-token` step. Branch name is invariably `dependabot/*`.

**Run-log signature:** `Error: Input required and not supplied: app-id` thrown at `actions/create-github-app-token/v1/dist/main.cjs`. The surface cause: `${{ secrets.REVIEWER_APP_ID }}` evaluates to empty string in the dependabot-scope secret context.

**The trap (named explicitly to prevent re-occurrence):** the obvious fix is "deploy the secrets to Dependabot scope on these repos." That works at the symptom level — but it's the wrong layer. Cerberus exists to break the agent self-authorization loop; dependabot is independent external automation with its own governance pipeline (see § 8). Making Cerberus engage with dependabot PRs is the opposite of what the architecture intends.

This wrong-layer fix was proposed and partially executed in `AssemblyZero#1118` (2026-05-11). The architectural correction was filed in `AssemblyZero#1131` (2026-05-12), and the patch tool `AssemblyZero/tools/land_1131_auto_reviewer_skip_dependabot.py` was written — but never executed. The patch sat on disk while the original wrong-layer mistake was repeated by a follow-up session on 2026-05-23. Filed as `AssemblyZero#1241`.

**Correct fix:** the patch tool adds an actor check to the auto-reviewer.yml job condition so the workflow doesn't run on dependabot PRs at all. Once landed, Mode B disappears across the fleet (every caller workflow inherits the change via `@main` reference).

**Operational lesson:** an issue closed with `Closes #N` in the commit message that ships only the LANDING TOOL — not the landed change — is completion theater. The tool's existence is not the fix; its execution is.

### Mode C — bad token / transient (401 on review POST)

**Symptom:** auto-reviewer.yml gets past `create-github-app-token` but the review POST fails with `gh: Bad credentials (HTTP 401)`.

**Run-log signature:** `gh: Bad credentials (HTTP 401)` at the `gh api repos/.../pulls/N/reviews` call inside the workflow's "Submitting approving review as GitHub App" step.

**Observed 2026-05-23 once** on AssemblyZero PR #1240 — close-reopen recovery via the documented procedure cleared it on the very next run with no other change. **Root cause unknown.** Possible: GitHub App token issuance race; brief App revocation/reinstall; GitHub infrastructure flake at token-creation time.

**Important honesty note:** the label "transient" is a hypothesis, not a diagnosis. The agent that observed this mode initially called it "transient" without evidence — that was a failure-mode investigation closed prematurely. If Mode C recurs, the right response is to capture the App's installation events around the failure and the workflow-run logs from both the failing run and the recovery run, not to relabel as "intermittent."

**Recovery procedure** (per `Projects/CLAUDE.md` § "If `mergeable_state` stays `blocked`"):
```bash
gh pr close {N} --repo martymcenroe/{REPO}
gh pr reopen {N} --repo martymcenroe/{REPO}
```
The reopen re-fires the `pull_request` event which re-triggers Auto Review.

---

## 7. Current fleet state (as of 2026-05-23)

| Status | Count | Examples |
|---|---|---|
| Auto-reviewer.yml deployed, NEW format | ~54 | AssemblyZero, Aletheia, Clio, dispatch, Hermes, sextant, unleashed |
| Auto-reviewer.yml deployed, OLD format (Mode A) | 2 | comp-environ, gh-galaxy-quest |
| Auto-reviewer.yml fires on dependabot PRs and fails (Mode B) | fleet-wide on dependabot-enabled repos | Aletheia (72% failure on dependabot/pip/*), patent-general (18%) — should disappear when `AssemblyZero#1241` lands the patch |
| Auto-reviewer.yml absent | unknown — needs audit | likely forks or experimental repos |

A repo can be in BOTH Mode B and have NEW format simultaneously (Aletheia is exactly this — the caller file is correct, but `auto-reviewer.yml` should not have been firing on its dependabot PRs in the first place).

---

## 8. Adjacent pipeline: dependabot

A SEPARATE governance pipeline exists for dependabot-authored PRs. It does NOT use Cerberus and intentionally does not engage the agent-self-authorization fence — because the threat model is different.

**Why different:** Cerberus exists because an agent under operator credentials closes the authorship + approval loop. Dependabot is external automation under its own identity, not under operator credentials; there is no loop to close. Dependabot PRs are governed by a separate test-then-approve pipeline (`AssemblyZero/tools/dependabot_review.py`, invoked via the `/dependabot` skill) that runs the test suite locally in an audit worktree and approves only on green exit code, under the operator's credentials (so the review accrues to the operator's profile per a separate decision).

For full architecture of the dependabot pipeline — including the explicit `webhook.js:78` skip in pr-sentinel, the operator-user-credentials approval path, the test gate, and the historical wrong-layer fixes that motivated separating the two pipelines — see [Dependabot-Pipeline](Dependabot-Pipeline).

**The scope-discipline observation worth making explicit:** the agent self-authorization fence (this page) and dependabot governance (the sibling page) look similar from the outside — both end up posting an approving review on a PR before merge. They share zero implementation. They serve different threat models. Conflating them costs real time, repeatedly (Mode B above is the operational cost). The architecture keeps them separated, and the documentation does too.

---

## 9. Known limitations and open work

| Area | Status | Tracking |
|---|---|---|
| **Per-repo secret deployment** — `REVIEWER_APP_ID` + `REVIEWER_APP_PRIVATE_KEY` must be deployed to every new repo via `tools/deploy_cerberus_secrets.py`. Scales linearly with repo count. | Open — Approach 2 (server-side CF Worker approval) would eliminate per-repo deployment entirely. | `AssemblyZero#764` |
| **Mode B remediation** — auto-reviewer.yml skip-dependabot patch | Patch tool exists, never run | `AssemblyZero#1241` |
| **Mode A remediation** — comp-environ + gh-galaxy-quest redeploy with NEW format | Tracked per-repo | `comp-environ#11`, `gh-galaxy-quest#5` |
| **Deployer consolidation** — delete the broken `deploy_auto_reviewer_workflow.py`, extend `deploy_auto_reviewer_fleet.py` with `--repos`, migrate auth to ADR-0216 in-process classic PAT | Scoped, partially executed | `AssemblyZero#1193` |
| **Worker reliability** — if the pr-sentinel CF Worker goes down, no PRs validate; if Approach 2 ships, an outage halts approvals fleet-wide | Acceptable risk for solo-operator scale; would need redundancy at team scale | (not currently filed) |
| **App permission widening for Approach 2** — extending pr-sentinel to also approve would require `Pull Requests: write`, triggering re-consent on every installed repo | Open architectural decision | comment thread on `AssemblyZero#764` |

---

## 10. Cross-references

- [Dependabot-Pipeline](Dependabot-Pipeline) — the sibling pipeline that intentionally does NOT use Cerberus, and why
- `AssemblyZero/docs/standards/0016-pr-sentinel-system-architecture.md` — canonical architecture spec
- `AssemblyZero/docs/adrs/0216-in-process-classic-pat-decryption.md` — the auth pattern used by the deployer tools
- `AssemblyZero/docs/runbooks/0926-branch-protection-setup.md` — classic Branch Protection manual procedure (v2.2, 2026-05-23)
- `AssemblyZero/docs/runbooks/0935-pr-stuck-recovery.md` — diagnostic procedure when `mergeable_state` stays `blocked`
- `sentinel/src/*.js` — pr-sentinel Cloudflare Worker source
- `AssemblyZero/.github/workflows/auto-reviewer.yml` — the reusable approval workflow
- `AssemblyZero/.github/workflows/auto-reviewer-caller.yml` — reference NEW-format caller (AssemblyZero's own)

## Change history

| Date | Change | Why |
|---|---|---|
| 2026-05-23 | Page created by consolidating prior `Cerberus-PR-Governance` (policy summary) and `PR-Approval-Pipeline` (technical architecture). Reframed to lead with the agent self-authorization safety problem. Three failure modes catalogued with diagnostic procedures. Adjacent dependabot pipeline cross-referenced. | The prior split into two pages required reading both to understand the system, and the policy-summary page had a sequence diagram that was conceptually but not technically accurate. Consolidation makes the architectural pattern legible as a single coherent unit. |
