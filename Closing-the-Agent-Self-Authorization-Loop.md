# Closing the Agent Self-Authorization Loop: Separating Identity as a Pattern for AI-Safe PR Governance

> A GitHub-App-based separation-of-identity pattern that prevents an autonomous coding agent from approving its own work, even when the agent runs entirely under the operator's credentials. Live in production across the fleet (~60 repositories).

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

**The class of risk this pattern addresses:** any autonomous-agent workflow whose authorization model collapses to a single principal lacks an independent *acceptance gate*. The agent's correctness check is the agent itself. Defects, prompt injections, misunderstood specs, hallucinated APIs, and silent regressions all propagate without challenge.

This is a sharper instance of a broader enterprise-agent-governance concern: how to maintain external acceptance gates on autonomous-agent workflows when the only humans in the loop are intermittent or absent. Human-in-the-loop controls are the canonical answer when a human is present; the question this page addresses is what to do when one isn't — specifically, when the operating model requires that the agent complete the change cycle overnight, on weekends, or during scheduled automation runs, with no human reviewer available to provide the gate.

This page documents one production-tested solution: separate the *review* identity from the *agent* identity at the GitHub App layer, and gate the review identity behind machine-validated correctness checks before allowing its credentials to issue approval. The pattern is GitHub-specific in implementation; the principle (separation of identity + capability-gated credentials + machine-validated preconditions) generalizes to any agent-action surface where an external acceptance gate is needed but a human is not always present (see § 10).

---

## 2. The architectural answer

Two assertions, in tension, must both hold:

| Assertion | Why it's load-bearing |
|---|---|
| The agent is autonomous — it can complete an entire PR cycle without human interaction | the operator gets the work done overnight; this is the whole value proposition |
| Every PR has an approving review from a non-agent identity | the safety guarantee branch protection is meant to enforce |

The pattern that lets both hold:

- **Identity 1 — the agent**, running under the operator's GitHub credentials, files issues, opens PRs, pushes commits, polls status. Has the operator's full repo scope.
- **Identity 2 — a GitHub App ("Cerberus")** with its own private key, scoped to `Pull Requests: write` + `Checks: read`. Posts approving reviews only when machine-validated checks have passed.
- **A third component — the validation worker ("pr-sentinel")**, a separate Cloudflare Worker that validates the PR body against the engineering standards (issue reference present, commit format correct, etc.) and posts a GitHub Check Run result.

The agent does not have access to the Cerberus App's private key. The pr-sentinel worker does not have access to it either. The key lives in:

- A per-repo GitHub Actions secret — the current, deliberately-retained implementation (a personal GitHub account has no org-level secret store).
- A Cloudflare Worker environment variable — the `Approach 2` server-side design, which was **analyzed and rejected on security grounds** (see § 9).

In either design, the key never enters a process that the agent's prompt can influence. The agent must first cause pr-sentinel's machine-validated check to pass, and then wait for the reusable approval workflow to engage Cerberus's identity. Two checks in series, two distinct identities, neither under direct agent control.

**The generalization:** any autonomous-agent system that needs an external acceptance gate can apply this pattern by (a) introducing a non-agent identity, (b) tying that identity's credentials to a key the agent cannot reach, and (c) gating the use of those credentials on a machine-validated precondition the agent cannot fake. The GitHub App + CF Worker pair happens to be a convenient instantiation; the principle generalizes to any signed-attestation or capability-token system.

### How this maps to the NIST AI RMF functions

The pattern operationally instantiates each of the four NIST AI Risk Management Framework functions in a way an audit can verify:

| RMF function | What this architecture provides | Where it lives |
|---|---|---|
| **GOVERN** — accountability structures, role separation | The Cerberus App identity is registered, owned by the operator, and revocable independently of the agent's credentials. Operator can disable the App on any repo at any time without disabling the agent. | GitHub App settings; per-repo App installation toggle |
| **MAP** — context, known failure modes, scope boundaries | Three named failure modes (Mode A / B / C, § 6) with explicit signatures. Adjacent threat-models (dependabot) are explicitly carved into a separate pipeline (§ 8) rather than absorbed into this one. | This wiki page + sibling [Dependabot-Pipeline](Dependabot-Pipeline) |
| **MEASURE** — machine-checkable signals before action | pr-sentinel produces a `pr-sentinel / issue-reference` Check Run on every PR. Auto-reviewer.yml polls that signal before requesting App credentials. The check's pass/fail is a measurable, persistent, queryable artifact. | `sentinel/src/checks.js`; visible in GitHub's checks UI and via `gh api /repos/.../check-runs` |
| **MANAGE** — diagnostic procedures, recovery paths, drift detection | Failure-mode diagnostic flowchart (§ 6) with named log signatures. Recovery procedures documented per mode. Fleet-state audit (§ 7) tracks drift. Audit reports committed under `docs/audits/` by an 08xx convention. | This page + `docs/runbooks/0935-pr-stuck-recovery.md` + `docs/audits/0853-*.md` and `0854-*.md` |

---

## 3. The four components

The implementation is four discrete pieces. Each is independently failable; understanding which one is broken determines the fix (see § 6 Failure modes).

### 3.1 pr-sentinel (Cloudflare Worker)

- **What it is:** a Cloudflare Worker. Source: **`sentinel/src/` in the AssemblyZero repo** (6 JS files: `index.js`, `webhook.js`, `validate.js`, `verify-issues.js`, `checks.js`, `auth.js`). Deployed via `wrangler` (`sentinel/wrangler.toml`). *Corrected 2026-07-30 (AZ #1972): this previously named the standalone `martymcenroe/sentinel` tree and listed 5 files. The deployed source was proven by direct inspection of the running Worker — it contains `verify-issues.js`, which exists only in the AssemblyZero copy. The standalone repo is a dead fork whose last source change was 2026-03-08.*
- **Identity:** a GitHub App distinct from Cerberus, with its own App ID and private key (stored in the CF Worker environment, not in repo secrets).
- **What it does:** receives `pull_request` webhooks, validates the PR body for an issue reference (`Closes #N`, `Fixes #N`, `Resolves #N`, or explicit `No-Issue: <reason>`), and creates a Check Run on the PR's head commit named `pr-sentinel / issue-reference`.
- **Evidence:** HMAC verification at `sentinel/src/webhook.js:14-46`; issue-ref regex definitions at `sentinel/src/validate.js:6-9` (tested at `:16-37`); Check Run creation at `sentinel/src/checks.js:13-55`; JWT generation at `sentinel/src/auth.js:41-62`; installation-token exchange at `sentinel/src/auth.js:71-100`; event subscription (`pull_request`: opened/edited/reopened/synchronize) at `sentinel/src/webhook.js:71-78`; issue-liveness verification (each referenced issue must exist, be open, and not be a PR) at `sentinel/src/verify-issues.js`.

  *Corrected 2026-07-30 (AZ #1972): this previously said the webhook "skips Dependabot," which is pre-#749 behavior. The deployed Worker **auto-passes** dependabot PRs and posts a check run — skipping without posting left check suites incomplete. It also runs the issue-liveness verification above, which the earlier description omitted entirely.*
- **Permission required:** `Checks: write` (to create Check Runs on the PR's head commit).

### 3.2 auto-reviewer.yml — the reusable workflow

- **Where:** `AssemblyZero/.github/workflows/auto-reviewer.yml`. One file; the canonical source.
- **What it does:** when invoked from any target repo's caller workflow, polls the PR's Check Runs until the required check reaches a terminal state, then POSTs an approving review. The default `required_checks` input is the literal substring `"issue-reference"`, matched via `select(.name | contains(...))` against the worker-registered check name `pr-sentinel / issue-reference`.
- **Trigger:** `workflow_call` — runs only when invoked as a reusable workflow.
- **Evidence:** poll loop (up to 10 min, 30 × 20s) at `auto-reviewer.yml:53-101`; App token generation via `actions/create-github-app-token@v1` at `auto-reviewer.yml:46-51`; POST approving review at `auto-reviewer.yml:103-116`.
- **Inputs:** `inputs.required_checks` (string, default `"issue-reference"`).
- **Secrets required:** `REVIEWER_APP_ID` (App ID, `3079970`) and `REVIEWER_APP_PRIVATE_KEY` (App private key, PEM contents).
- **Permissions required in the calling job:** `pull-requests: write` (to submit the review); `checks: read` (to poll the Check Runs).

### 3.3 auto-reviewer-caller workflow — the per-repo invoker

- **Where:** in each target repo, at `.github/workflows/auto-reviewer.yml`. (The file is named to match the reusable; in AssemblyZero itself the caller is at `auto-reviewer-caller.yml` to distinguish from the reusable that lives there.)
- **What it does:** on PR open/synchronize/reopen against `main`, invokes the reusable from AssemblyZero, passing the secrets and inputs the reusable declares as required.
- **Two formats exist in the fleet today (only one works):**
  - **New format** — works. Explicit `permissions:` block + explicit `with:` input + explicit `secrets:` mapping.
  - **Old format** — produces `startup_failure` on every PR. Missing `permissions:`, no `with:`, uses `secrets: inherit` which doesn't cleanly propagate named secrets the reusable declared.
- The old- vs new-format distinction is the source of § 6's "Mode A" failure mode.

### 3.4 Cerberus — the "AssemblyZero Reviewer" GitHub App

- **What it is:** a GitHub App registered on the operator's account. App ID `3079970`. Private key (PEM file) generated once when the App was created.
- **Naming:** "Cerberus" is the colloquial name used in `Projects/CLAUDE.md` and per-repo CLAUDE.md files. The GitHub App's slug is `cerberus-az` (settings URL: `https://github.com/settings/apps/cerberus-az`; bot login: `cerberus-az[bot]`). Same App. (The string "AssemblyZero Reviewer" appears in some stale workflow comments — predates the current slug.)
- **What it does:** authenticates the approving-review POST that `auto-reviewer.yml` fires after pr-sentinel passes. It is a passive identity — the App receives no webhooks, runs no code, and holds no state. The work is done by the `auto-reviewer.yml` workflow, which generates a fresh installation token from the App's credentials each run and uses that token to POST the approving review.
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
        AR->>CER: actions/create-github-app-token<br/>(APP_ID + PRIVATE_KEY)
        CER-->>AR: installation token
        AR->>GH: GET /check-runs (poll up to 10 min)<br/>looking for required_checks
        GH-->>AR: check-runs list
        AR->>AR: required check passed?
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
| **File**: `.github/workflows/auto-reviewer.yml` (caller, new format) | `gh api repos/martymcenroe/{REPO}/contents/.github/workflows/auto-reviewer.yml --jq '.content' \| base64 -d \| head -5` — first line should be `name: Auto Review` (the literal value, capitalized with a space). **Skip AssemblyZero itself** — its file at this path is the reusable workflow source (returns `name: auto-reviewer`); AZ's caller lives at `auto-reviewer-caller.yml`. |
| **Secrets**: `REVIEWER_APP_ID` and `REVIEWER_APP_PRIVATE_KEY` | `gh api repos/martymcenroe/{REPO}/actions/secrets` (requires elevated PAT). Alternative: search recent Auto Review run logs for `Input required and not supplied: app-id` — if present, secret is missing |
| **Branch protection**: `pr-sentinel / issue-reference` required check + 1 approving review + `enforce_admins: true` | `gh api repos/martymcenroe/{REPO}/branches/main/protection --jq '{enforce_admins: .enforce_admins.enabled, required_approving_review_count: .required_pull_request_reviews.required_approving_review_count, required_checks: .required_status_checks.contexts}'` (also requires elevated PAT — fine-grained returns 403) |

Failure of any one → auto-approval doesn't work, the PR sits on `mergeable_state: blocked`, and the operator (or agent) must diagnose per § 6 below.

---

## 6. Three failure modes (with diagnostics)

An architecture without explicit failure modes is an architecture that cannot be operated. The three named modes below have observed run-log signatures, diagnostic procedures, and documented recovery paths — designed for incident-response use, not post-hoc forensics. A new failure mode encountered in production should be added to this taxonomy with the same shape (symptom + signature + cause + recovery + repos-affected) so the next operator (or agent) hits a documented surface, not a blank wall.

### Mode A — old caller format (`startup_failure`)

**Symptom:** `gh run list --workflow="Auto Review"` shows `conclusion: failure` with run duration `0s`. The PR's checks UI shows `auto-review / auto-review` failed almost instantly.

**Run-log signature:** the workflow never executes any steps. `startup_failure` is GitHub's job-level rejection because the caller didn't supply required `secrets:` / `inputs:` to the reusable.

**Old format (broken):**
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

**New format (working):**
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

**Why the old format breaks:** the reusable `auto-reviewer.yml` declares required `inputs:`, `secrets:`, and a `permissions:` block. The old format is missing the explicit `permissions:` block (default `GITHUB_TOKEN` lacks `pull-requests: write` + `checks: read`) AND uses `secrets: inherit` without an explicit named-secret mapping. The dispositive cause of `startup_failure` is most likely the missing `permissions:` block; `secrets: inherit` does propagate within the same owner per GitHub docs but isn't guaranteed against a reusable's strict named-secrets contract. Both factors co-occur in every observed Mode A failure. `AssemblyZero#1193` hedges similarly.

**Repos affected (verified 2026-05-23):** `martymcenroe/comp-environ`, `martymcenroe/gh-galaxy-quest` — both in the old format, confirmed via `gh api`. Tracked in `comp-environ#11` and `gh-galaxy-quest#5`.

**Fix:** redeploy with the new format. The deployer that ships the new format is `AssemblyZero/tools/deploy_auto_reviewer_fleet.py` (`CALLER_WORKFLOW` constant at lines 33-56). The deployer that ships the old format is `AssemblyZero/tools/deploy_auto_reviewer_workflow.py` (same constant name, different content — this is the source of every Mode A repo today; `CALLER_WORKFLOW` constant update tracked under `AssemblyZero#1193`).

### Mode B — workflow fires on dependabot PRs, fails for the wrong reason

**Symptom:** `gh run list --workflow="Auto Review"` shows `conclusion: failure` with the caller in the new format but auto-reviewer failing during the `actions/create-github-app-token` step. Branch name is invariably `dependabot/*`.

**Run-log signature:** `Error: Input required and not supplied: app-id` thrown at `actions/create-github-app-token/v1/dist/main.cjs`. The surface cause: `${{ secrets.REVIEWER_APP_ID }}` evaluates to empty string in the dependabot-scope secret context.

**The trap (named explicitly to prevent re-occurrence):** the obvious fix is "deploy the secrets to Dependabot scope on these repos." That works at the symptom level — but it's the wrong layer. Cerberus exists to break the agent self-authorization loop; dependabot is independent external automation with its own governance pipeline (see § 8). Making Cerberus engage with dependabot PRs is the opposite of what the architecture intends.

This wrong-layer fix was proposed and partially executed in `AssemblyZero#1118` (2026-05-11). The architectural correction was filed in `AssemblyZero#1131` (2026-05-12), and the patch tool `AssemblyZero/tools/land_1131_auto_reviewer_skip_dependabot.py` was written — but never executed. The patch sat on disk while the original wrong-layer mistake was repeated by a follow-up session on 2026-05-23. Filed as `AssemblyZero#1241`.

**Correct fix:** the patch tool adds an actor check to the auto-reviewer.yml job condition so the workflow doesn't run on dependabot PRs at all. Once landed, Mode B disappears across the fleet (every caller workflow inherits the change via `@main` reference).

**Operational lesson:** an issue closed with `Closes #N` in the commit message that ships only the landing tool, not the landed change, is completion theater. The tool's existence is not the fix; its execution is.

### Mode C — bad token / transient (401 on review POST)

**Symptom:** auto-reviewer.yml gets past `create-github-app-token` but the review POST fails with `gh: Bad credentials (HTTP 401)`.

**Run-log signature:** `gh: Bad credentials (HTTP 401)` at the `gh api repos/.../pulls/N/reviews` call inside the workflow's "Submitting approving review as GitHub App" step.

**Observed 2026-05-23 once** on AssemblyZero PR #1240 — close-reopen recovery via the documented procedure cleared it on the very next run with no other change. **Root cause unknown.** The `Generate App token` step succeeded (step 2 conclusion: success); failure occurred at REST API call time using the already-issued token. Better hypothesis space: token-acceptance race / App-installation propagation delay between the token-issuance host and the review-API host; transient API auth-server flake; brief App revocation/reinstall during the few-second window between token generation and use.

The label "transient" is a hypothesis, not a diagnosis. If Mode C recurs, capture the App's installation events around the failure and the workflow-run logs from both the failing run and the recovery run. Do not relabel a recurring unknown as "intermittent."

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
| Auto-reviewer.yml deployed, new format | ~53 callers | Aletheia, Clio, dispatch, Hermes, sextant, unleashed, Talos (AssemblyZero hosts the reusable at this path, not a caller — its caller is at `auto-reviewer-caller.yml`) |
| Auto-reviewer.yml deployed, old format (Mode A) | 2 | comp-environ, gh-galaxy-quest |
| Auto-reviewer.yml fires on dependabot PRs and fails (Mode B) | fleet-wide on dependabot-enabled repos | Aletheia + patent-general both observed with dependabot-PR failure rates in the tens of percent range (snapshot 2026-05-23 in `AssemblyZero#1241`: Aletheia 72%, patent-general 18%). `AssemblyZero#1241` was closed NOT_PLANNED 2026-05-24; the patch is now tracked as an owner-only web-UI procedure under `AssemblyZero#1251` (catastrophic blast radius — 53 fleet repos consume the reusable via `@main` — so no scripted path is sanctioned). |
| Auto-reviewer.yml absent | unknown — needs audit | likely forks or experimental repos |

A repo can be in BOTH Mode B and have NEW format simultaneously (Aletheia is exactly this — the caller file is correct, but `auto-reviewer.yml` should not have been firing on its dependabot PRs in the first place).

---

## 8. Adjacent pipeline: dependabot

A separate governance pipeline exists for dependabot-authored PRs. It does not use Cerberus and intentionally does not engage the agent-self-authorization fence — because the threat model is different.

**Why different:** Cerberus exists because an agent under operator credentials closes the authorship + approval loop. Dependabot is external automation under its own identity, not under operator credentials; there is no loop to close. Dependabot PRs are governed by a separate test-then-approve pipeline (`AssemblyZero/tools/dependabot_review.py`, invoked via the `/dependabot` skill) that runs the test suite locally in an audit worktree and approves only on green exit code, under the operator's credentials (so the review accrues to the operator's profile per a separate decision).

For full architecture of the dependabot pipeline — including the explicit `webhook.js:78` skip in pr-sentinel, the operator-user-credentials approval path, the test gate, and the historical wrong-layer fixes that motivated separating the two pipelines — see [Dependabot-Pipeline](Dependabot-Pipeline).

**The scope-discipline observation worth making explicit:** the agent self-authorization fence (this page) and dependabot governance (the sibling page) look similar from the outside — both end up posting an approving review on a PR before merge. They share zero implementation. They serve different threat models. Conflating them costs real time, repeatedly (Mode B above is the operational cost).

---

## 9. Known limitations and open work

| Area | Status | Tracking |
|---|---|---|
| **Per-repo secret deployment** — `REVIEWER_APP_ID` + `REVIEWER_APP_PRIVATE_KEY` are deployed to every repo via `tools/deploy_cerberus_secrets.py` (a personal account has no org-level secrets). O(N) key rotation is the residual cost. | Resolved by design (#764, 2026-06-10) — centralizing the key into a CF Worker was analyzed and **rejected**: it relocates the same fleet-wide key onto a new internet-facing surface without reducing the real blast radius (the caller runs on `pull_request`, so forked PRs receive no secret). Deployment friction was separately eliminated via encrypted-at-rest key + in-process decryption (ADR-0216 `--cerberus-pem-gpg`). | `AssemblyZero#764` |
| **Mode B remediation** — auto-reviewer.yml skip-dependabot patch | Owner-only web-UI procedure documented; not yet executed | `AssemblyZero#1251` (procedure; `AssemblyZero#1241` closed NOT_PLANNED 2026-05-24 — patch tool stays unused, web-UI path replaces it) |
| **Mode A remediation** — comp-environ + gh-galaxy-quest redeploy with new format | Tracked per-repo | `comp-environ#11`, `gh-galaxy-quest#5` |
| **Deployer consolidation** — delete the broken `deploy_auto_reviewer_workflow.py`, extend `deploy_auto_reviewer_fleet.py` with `--repos`, migrate auth to ADR-0216 in-process classic PAT | Scoped, partially executed | `AssemblyZero#1193` |
| **Worker reliability** — if the pr-sentinel CF Worker goes down, no PRs validate; approval itself is unaffected because it stays in the per-repo workflow (Approach 2, which would have moved approval into the worker, was rejected) | Acceptable risk for solo-operator scale; would need redundancy at team scale | (not currently filed) |
| **App permission widening for Approach 2** — extending pr-sentinel to also approve would require `Pull Requests: write`, triggering re-consent on every installed repo | Moot — Approach 2 rejected (#764); pr-sentinel stays validation-only | comment thread on `AssemblyZero#764` |
| **Content-correctness validation is a separate concern** — this architecture validates the authorization model around a change, not the semantic correctness of the change itself. An agent that produces a working PR with a fabricated citation in the description, or one that resolves an issue without actually fixing the underlying defect, passes every gate documented here. Content-grounding, citation validity, hallucination detection, and semantic correctness require their own evaluation pipelines, layered on top of this one. The CLAUDE.md rules and pr-sentinel's PR-body validation provide partial coverage (e.g., "every PR must reference an open issue"); deeper content evaluation is a sibling architectural concern. | Acknowledged design boundary | (not currently filed) |

---

## 10. The pattern, generalized

The implementation on this page is GitHub-specific. The architectural pattern is not. The same shape applies wherever an autonomous-agent system needs an external acceptance gate on a mutation and a human is not always available to provide one. The pattern decomposes into three load-bearing elements (the first two restate §2's identity-separation + capability-gating; the third surfaces the persistent-artifact form of §2's machine-validated precondition):

| Element | What it requires | Example beyond GitHub PRs |
|---|---|---|
| **Identity separation** | A second identity, distinct from the agent's, whose credentials live outside any process the agent can influence | Agent drafts an outbound email → a separate signing identity (held in a dedicated service) signs only after content validation passes |
| **Capability gating** | The non-agent identity acts only when a machine-validated precondition is satisfied — no other path engages its credentials | The signing identity refuses to sign if the email body fails a classifier for `confidential_data` or `unverified_claims` |
| **Auditable signal** | The validation step produces a persistent, queryable artifact — a later auditor can answer "what passed, what failed, when, why" without replaying anything | The classifier writes its decision to an audit log with the message ID, classifier version, score, and reason — analogous to GitHub's Check Runs |

Other instances where this shape applies cleanly:

- **Agent-issued database writes** → a separate writer role, scoped to specific tables, that accepts requests only when accompanied by a signed schema-validation token from a non-agent validator
- **Agent-published documents** (technical briefs, member-facing reports) → a separate publishing identity that requires passing a content-evaluation gate (citation-validity, hallucination-rate threshold, source-attribution completeness) before signing the publish action
- **Agent-initiated financial actions** → a separate transaction-signing identity gated on policy-rule evaluation (amount thresholds, counterparty allowlists, regulatory classification)
- **Agent-modified configuration** (Kubernetes manifests, Terraform plans) → a separate apply identity gated on `terraform plan` review and policy-as-code validation

In each case the architectural choices are the same: who holds the second identity's credentials, what the machine-validated precondition is, where the audit artifact lives, what the failure modes are. The GitHub PR architecture documented above is one well-understood instance; the framework-independent shape is what's worth extracting for the next agent-action surface that needs it.

The reason this generalization matters: an enterprise that builds N agent-action surfaces (PRs, emails, DB writes, document publishes, config applies, financial actions, …) does not want N bespoke governance pipelines. It wants ONE pattern instantiated N times, with consistent failure-mode taxonomy, consistent audit artifacts, consistent recovery procedures, and consistent reasoning about what's in scope vs out of scope. The pattern above is one example of what that singular shape looks like when applied to one surface.

---

## 11. Cross-references

- [Dependabot-Pipeline](Dependabot-Pipeline) — the sibling pipeline that intentionally does not use Cerberus, and why
- `AssemblyZero/docs/standards/0016-pr-sentinel-system-architecture.md` — canonical architecture spec
- `AssemblyZero/docs/adrs/0216-in-process-classic-pat-decryption.md` — the auth pattern used by the deployer tools
- `AssemblyZero/docs/runbooks/0926-branch-protection-setup.md` — classic Branch Protection manual procedure (v2.2, 2026-05-23)
- `AssemblyZero/docs/runbooks/0935-pr-stuck-recovery.md` — diagnostic procedure when `mergeable_state` stays `blocked`
- `sentinel/src/*.js` — pr-sentinel Cloudflare Worker source
- `AssemblyZero/.github/workflows/auto-reviewer.yml` — the reusable approval workflow
- `AssemblyZero/.github/workflows/auto-reviewer-caller.yml` — reference new-format caller (AssemblyZero's own)
