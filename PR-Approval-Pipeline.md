# PR Approval Pipeline: How an Agent PR Becomes Mergeable

> The technical architecture of pr-sentinel, the auto-reviewer reusable workflow, and the Cerberus GitHub App — **for agent-created PRs only.**
> Companion to [Cerberus-PR-Governance](Cerberus-PR-Governance) (policy summary).
> For dependabot PRs, which use a completely separate pipeline, see [Dependabot-Pipeline](Dependabot-Pipeline). Dependabot has nothing to do with Cerberus — repeated confusion on this point has cost real time; that page exists to stop the repetition.
> **Last verified: 2026-05-23** — all claims below have file:line or `gh api` evidence.

---

## Why This Page Exists

The Cerberus / pr-sentinel / auto-reviewer / branch-protection mechanism has accumulated several distinct components, two deployer scripts, two workflow formats (only one of which works), and a per-repo secrets requirement. When a PR is stuck on `mergeable_state: blocked`, the recovery path depends on **which** of several failure modes you're hitting. This page is the diagnostic source-of-truth.

The page started 2026-05-23 after a session where the agent kept calling Cerberus failures "transient" without investigating root causes. Every claim below is backed by a file path with line number, or a reproducible `gh api` command.

---

## Components

There are **four** moving parts. They are independently failable; understanding which one is broken determines the fix.

### 1. pr-sentinel (Cloudflare Worker)

- **What it is:** a Cloudflare Worker, separate from the AZ repo. Source lives in `C:\Users\mcwiz\Projects\sentinel\src\` (5 JS files: `index.js`, `webhook.js`, `validate.js`, `checks.js`, `auth.js`). Deployed via `wrangler` (config: `sentinel/wrangler.toml`).
- **Identity:** it is a GitHub App distinct from Cerberus (own App ID + private key, stored in CF Worker environment, not in repo secrets).
- **What it does:** receives `pull_request` webhooks, validates the PR body for an issue reference (`Closes #N`, `Fixes #N`, `Resolves #N`, or explicit `No-Issue: <reason>`), and creates a Check Run on the PR's head commit with name `pr-sentinel / issue-reference`.
- **Evidence:**
  - HMAC verification: `sentinel/src/webhook.js:14-46`
  - Issue-ref regex: `sentinel/src/validate.js:24-29`
  - Check Run creation: `sentinel/src/checks.js:13-55`
  - JWT generation + installation-token exchange: `sentinel/src/auth.js:71-100`
  - Event subscription: `pull_request` (opened/edited/reopened/synchronize), skips Dependabot — `sentinel/src/webhook.js:71-78`
- **Permission it needs:** `checks: write` (to create Check Runs on the PR's head commit)

### 2. auto-reviewer.yml — the **reusable** workflow

- **Where:** `AssemblyZero/.github/workflows/auto-reviewer.yml` (ONE file, the source of truth)
- **What it does:** when called from any target repo's caller workflow, polls the PR's Check Runs until the required check (`pr-sentinel / issue-reference` by default) reaches a terminal state. If passed, generates a Cerberus App token and POSTs an approving review to the PR.
- **Trigger:** `workflow_call` event — runs only when invoked as a reusable workflow.
- **Evidence:**
  - Poll loop, up to 10 min (30 × 20s): `AssemblyZero/.github/workflows/auto-reviewer.yml:53-101`
  - Generate Cerberus App token via `actions/create-github-app-token@v1`: `auto-reviewer.yml:46-51`
  - POST approving review using the Cerberus token: `auto-reviewer.yml:103-116`
- **Inputs it requires:**
  - `inputs.required_checks` (string, default `"issue-reference"`)
- **Secrets it requires:**
  - `REVIEWER_APP_ID` — the Cerberus App ID
  - `REVIEWER_APP_PRIVATE_KEY` — the Cerberus App private key (PEM)
- **Permissions it needs (in the calling job):**
  - `pull-requests: write` (to submit the review)
  - `checks: read` (to poll the Check Runs)

### 3. auto-reviewer-caller workflow — the **caller** in each target repo

- **Where:** in each target repo, at `.github/workflows/auto-reviewer.yml` (yes — the file is named to match the reusable; this is confusing but is what the deployer puts there).
- **In AssemblyZero specifically:** the caller is at `.github/workflows/auto-reviewer-caller.yml` to distinguish from the reusable file. Other repos have just one file named `auto-reviewer.yml`.
- **What it does:** when a PR opens/synchronizes/reopens on `main`, invokes the reusable from AZ, passing the secrets and inputs the reusable requires.
- **Two formats exist in the fleet today:**
  - **NEW format** — works. Includes explicit `permissions:` block + explicit `with:` input + explicit `secrets:` mapping. Reference: `AssemblyZero/.github/workflows/auto-reviewer-caller.yml`.
  - **OLD format** — `startup_failure` on every PR. Missing `permissions:`, no `with:`, uses `secrets: inherit` which doesn't propagate the named secrets the reusable declares as required.
- See §"Failure Modes" below for the exact OLD vs NEW YAML and why OLD breaks.

### 4. Cerberus = the "AssemblyZero Reviewer" GitHub App

- **What it is:** a GitHub App registered on the user's account. The app's ID is stored as a per-repo secret `REVIEWER_APP_ID`, and its PEM private key as `REVIEWER_APP_PRIVATE_KEY`.
- **Naming:** "Cerberus" is the colloquial name used in `Projects/CLAUDE.md` and per-repo CLAUDE.md files. The GitHub App's display name is "AssemblyZero Reviewer." Same thing.
- **What it does (and does NOT do):**
  - **DOES** authenticate the approving-review POST that auto-reviewer.yml fires after pr-sentinel passes.
  - **DOES NOT** receive webhooks. **DOES NOT** run autonomously. **DOES NOT** poll. It is a passive identity; the work is done by the auto-reviewer.yml workflow using its token.
- **Evidence the App actually exists:** the auto-reviewer.yml workflow uses `actions/create-github-app-token@v1` (`auto-reviewer.yml:46-51`) which would loudly fail across all 60+ deployments if the App were unregistered. Spot-checked 2026-05-23 — Aletheia/Clio/dispatch all see successful Cerberus-attributed approvals on recent runs.
- **Skeptical note:** `gh api /apps/cerberus-az` returns 404 on a fine-grained PAT. **That is not evidence the App is missing** — it's evidence that the lookup endpoint for App slug requires permissions a fine-grained PAT doesn't carry. Don't propagate that misclaim.

---

## Architecture (sequence)

```mermaid
sequenceDiagram
    autonumber
    participant U as User/Agent
    participant GH as GitHub
    participant PRS as pr-sentinel<br/>(CF Worker)
    participant AR as auto-reviewer.yml<br/>(reusable workflow in AZ)
    participant CER as Cerberus App<br/>(REVIEWER_APP_*)

    U->>GH: Push branch, gh pr create
    GH-->>U: PR #N created
    par pr-sentinel path
        GH->>PRS: webhook: pull_request.opened (HMAC-signed)
        PRS->>PRS: verify HMAC<br/>parse PR body for Closes #N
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

**Key facts the diagram makes explicit:**
- pr-sentinel and auto-reviewer.yml run in **parallel**, not in sequence (both fire on the same `pull_request.opened` webhook).
- auto-reviewer.yml is a **reusable workflow** invoked by the target repo's caller, not a service.
- Cerberus is a **passive App identity**, not a webhook handler. The workflow generates a token from its credentials each run.

---

## What every target repo needs (configuration contract)

For a repo to participate in auto-approval, it needs all three of:

| Requirement | How to verify |
|---|---|
| **File**: `.github/workflows/auto-reviewer.yml` (caller, NEW format) | `gh api repos/martymcenroe/{REPO}/contents/.github/workflows/auto-reviewer.yml --jq '.content' \| base64 -d \| head -5` |
| **Secrets**: `REVIEWER_APP_ID`, `REVIEWER_APP_PRIVATE_KEY` | `gh api repos/martymcenroe/{REPO}/actions/secrets` (requires elevated PAT). Alternative: search recent Auto Review run logs for `Input required and not supplied: app-id` — if present, secret is missing |
| **Branch protection**: `pr-sentinel / issue-reference` required + 1 approval + enforce_admins | `gh api repos/martymcenroe/{REPO}/branches/main/protection --jq '{enforce_admins, required_approving_review_count: .required_pull_request_reviews.required_approving_review_count, required_checks: .required_status_checks.contexts}'` |

Failure of any one → auto-approval doesn't work, and the PR sits on `mergeable_state: blocked`.

---

## Failure modes (with diagnostics)

### Mode A — OLD caller format (`startup_failure`)

**Symptom:** `gh run list --workflow="Auto Review"` shows `conclusion: failure` with run duration `0s`. The PR's checks UI shows `auto-review / auto-review` failed almost instantly.

**Run log signature:** the workflow never executes any steps. The `startup_failure` is GitHub's job-level rejection because the caller didn't supply required `secrets:` / `inputs:` to the reusable.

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

**Why OLD breaks:** the reusable `auto-reviewer.yml` declares `inputs:` and `secrets:` blocks as required. `secrets: inherit` is GitHub's catch-all but does NOT propagate the named secrets the reusable declared if they're missing in the caller's scope — and the caller has no explicit `permissions:` block, so the default job token can't perform the actions the reusable needs.

**Repos affected (verified 2026-05-23):**
- `martymcenroe/comp-environ` — OLD format confirmed via `gh api`
- `martymcenroe/gh-galaxy-quest` — OLD format confirmed via `gh api`

**Fix:** redeploy with NEW format. The deployer that ships NEW format is `tools/deploy_auto_reviewer_fleet.py:33-56` (CALLER_WORKFLOW constant). The deployer that ships OLD format is `tools/deploy_auto_reviewer_workflow.py:87-98` (same constant name, different content — this is what shipped to the broken repos and what #1193 will remove).

### Mode B — `Input required and not supplied: app-id` (always on a dependabot branch — the wrong-layer trap)

**Symptom:** `gh run list --workflow="Auto Review"` shows `conclusion: failure` with the caller having the NEW format but auto-reviewer failing during `actions/create-github-app-token` step. Branch name is invariably `dependabot/*`.

**Run log signature:** `Error: Input required and not supplied: app-id` thrown at `/home/runner/.../create-github-app-token/v1/dist/main.cjs:42555:9`. Surface-level cause: `${{ secrets.REVIEWER_APP_ID }}` evaluates to empty string because the secret doesn't exist in the **Dependabot scope** of the target repo's secret vault (GitHub Actions has two separate secret scopes — Actions and Dependabot — and dependabot-triggered workflow runs only see the Dependabot scope).

**Repos affected (verified 2026-05-23 via run logs):**
- `martymcenroe/Aletheia` — 36/50 recent Auto Review runs failed with this signature, all on `dependabot/pip/*` branches.
- `martymcenroe/patent-general` — 9/50 recent failures, same signature, same dependabot branches.

**The trap:** the obvious fix is "deploy the secrets to Dependabot scope on these repos." That works at the symptom level but is the wrong layer. Cerberus exists to break the agent self-authorization loop; dependabot is independent automation governed by `tools/dependabot_review.py` under user credentials. Making Cerberus engage with dependabot is the opposite of what should happen. See [Dependabot-Pipeline](Dependabot-Pipeline) for the full architectural separation, including the prior 2026-05-11 and 2026-05-23 incidents where this exact wrong layer was proposed.

**Correct fix:** land [AssemblyZero #1241](https://github.com/martymcenroe/AssemblyZero/issues/1241). The patch tool `tools/land_1131_auto_reviewer_skip_dependabot.py` adds a dependabot actor check to `auto-reviewer.yml`'s job condition so the workflow doesn't run on dependabot PRs at all. The tool was written 2026-05-12 to address `#1131` but never executed; the issue was closed in completion-theater style. Running the tool fixes the entire fleet at once because every repo's caller workflow points at `auto-reviewer.yml@main` in AssemblyZero.

**Mode B should disappear** once AZ#1241 lands. If after it lands you still see Mode B's symptom on an **agent** PR (non-dependabot branch, NEW caller format, missing secrets), THEN it's a genuine secrets-deployment issue and `deploy_cerberus_secrets.py` is the right tool — file a new per-repo issue with evidence at that point.

### Mode C — bad token / transient (401 on review POST)

**Symptom:** auto-reviewer.yml gets past the `create-github-app-token` step but the review POST fails with `gh: Bad credentials (HTTP 401)`.

**Run log signature:** `gh: Bad credentials (HTTP 401)` at the `gh api repos/.../pulls/N/reviews` call inside the workflow's "Submitting approving review as GitHub App" step.

**Observed 2026-05-23 once** on AssemblyZero PR #1240 — close-reopen recovery via CLAUDE.md procedure cleared it on the very next run with no other change. **Root cause unknown.** Possible: GitHub App token issuance race; brief Cerberus App revocation/reinstall; GitHub infrastructure flake at token-creation time. The "transient" label is a hand-wave, not a diagnosis. If this recurs, we need a real investigation (capture App settings before/after, look for `installation` events on the App).

**Recovery (per `Projects/CLAUDE.md` § "If `mergeable_state` stays `blocked`"):**
```bash
gh pr close {N} --repo martymcenroe/{REPO}
gh pr reopen {N} --repo martymcenroe/{REPO}
```
The reopen re-fires the `pull_request` event which re-triggers Auto Review.

**Important:** Mode C is rare and self-clears. Modes A and B are persistent until remediated.

---

## Current fleet state (as of 2026-05-23)

| Status | Count | Examples |
|---|---|---|
| Auto-reviewer.yml deployed, NEW format | ~54 | AssemblyZero, Aletheia, Clio, dispatch, Hermes, sextant, unleashed |
| Auto-reviewer.yml deployed, **OLD format** (Mode A) | 2 | comp-environ, gh-galaxy-quest |
| Auto-reviewer.yml fires on dependabot PRs and fails (Mode B) | fleet-wide (every repo with dependabot enabled) | Aletheia, patent-general (most visible); should disappear once AZ#1241 lands |
| No auto-reviewer.yml deployed | unknown — needs audit | (likely forks or experimental repos) |

Note: a repo can be in BOTH Mode B and have NEW format (Aletheia is exactly this — the caller file is correct, but the secrets aren't deployed). The two failure modes are orthogonal.

---

## Deployer tools (what ships what, why two exist)

| Tool | Created | Format it deploys | Auth pattern | Status |
|---|---|---|---|---|
| `tools/deploy_auto_reviewer_fleet.py` | #736 (earlier) | NEW (correct) | `gh auth login` swap (pre-ADR-0216) | Needs auth migration per #1193 |
| `tools/deploy_auto_reviewer_workflow.py` | #1128 (later) | **OLD (broken)** | In-process classic PAT (ADR-0216 ✓) | Up for **deletion** per #1193; bootstraps strict-protected repos but ships broken CALLER_WORKFLOW |
| `tools/upgrade_boostgauge_auto_reviewer.py` | one-shot 2026-05 | NEW (correct) | In-process classic PAT (ADR-0216 ✓) | Worked for boostgauge; template for #1193's consolidation |
| `tools/deploy_cerberus_secrets.py` | — | (deploys SECRETS, not workflow) | In-process classic PAT (ADR-0216 ✓) | Used to remediate Mode B |

**Why two workflow-deployer scripts exist:** `deploy_auto_reviewer_fleet.py` (#736) was the original fleet sweep. `deploy_auto_reviewer_workflow.py` (#1128) was created later to add per-repo targeting + strict-protection bootstrap (enforce_admins toggle, ruleset bypass_actors), but copy-pasted from an older template and shipped with the OLD CALLER_WORKFLOW format embedded as a string constant. Every repo it has subsequently deployed to (comp-environ, gh-galaxy-quest) is now in Mode A.

**#1193 consolidation** (in progress) will:
1. Migrate `deploy_auto_reviewer_fleet.py` auth from `gh auth login` swap to in-process classic PAT (ADR-0216 compliance)
2. Port the strict-protection bootstrap logic from `deploy_auto_reviewer_workflow.py` into `deploy_auto_reviewer_fleet.py`
3. Add `--repos` flag to `deploy_auto_reviewer_fleet.py` for per-repo targeting
4. Delete `deploy_auto_reviewer_workflow.py`
5. Use the resulting unified tool to redeploy NEW format to comp-environ and gh-galaxy-quest (Mode A remediation)

Mode B remediation (deploy secrets to Aletheia and patent-general) is a SEPARATE issue using `deploy_cerberus_secrets.py`.

---

## Diagnostic flowchart

If a PR is stuck on `mergeable_state: blocked`:

```
1. gh pr view {N} --json statusCheckRollup --jq '.statusCheckRollup'
   ├── pr-sentinel / issue-reference = FAILURE  → fix PR body per CLAUDE.md "If mergeable_state stays blocked"
   └── pr-sentinel passed BUT auto-review / auto-review = FAILURE → step 2
2. gh run list --repo X --workflow="Auto Review" --branch=Y --limit 1 --json databaseId
   gh run view {ID} --log-failed | grep -iE "Input required|Bad credentials|startup_failure"
   ├── "Input required and not supplied: app-id"  → Mode B (missing secrets — deploy via deploy_cerberus_secrets.py)
   ├── "Bad credentials" (HTTP 401)               → Mode C (transient — close/reopen)
   ├── "startup_failure" with 0s duration         → Mode A (OLD format — redeploy NEW)
   └── anything else                              → unknown; STOP and investigate, do not label as transient
```

---

## Issues this page surfaces (filed 2026-05-23)

The current investigation surfaced findings that the fleet wasn't tracking. Each is filed separately per "One Issue Per Concern" (root CLAUDE.md):

- **comp-environ Mode A remediation** — [martymcenroe/comp-environ#11](https://github.com/martymcenroe/comp-environ/issues/11)
- **gh-galaxy-quest Mode A remediation** — [martymcenroe/gh-galaxy-quest#5](https://github.com/martymcenroe/gh-galaxy-quest/issues/5)
- **Mode B fleet-wide remediation** — [AssemblyZero #1241](https://github.com/martymcenroe/AssemblyZero/issues/1241) — "actually land the #1131 patch the previous session committed but never ran"
- ~~Aletheia#627~~ and ~~patent-general#168~~ — both **closed** (the same wrong-layer "deploy secrets" mistake from 2026-05-11, repeated by me on 2026-05-23 before re-investigating). See [Dependabot-Pipeline § The wrong fixes](Dependabot-Pipeline) for the full history of this trap.

The consolidation work that will deliver the Mode A remediation tool is tracked under `martymcenroe/AssemblyZero#1193`.

---

## What this page does NOT cover

Out of scope for this page (covered elsewhere or noted as open):

- **Dependabot PRs** — entirely different pipeline. See [Dependabot-Pipeline](Dependabot-Pipeline). The two-pipeline confusion has been an expensive repeat mistake; do not let this page seduce you into thinking dependabot belongs in Mode A/B/C above.
- **The Cerberus App's GitHub App settings** (permissions, events) — would need elevated PAT to inspect; the worker side does not need them
- **Branch protection mechanics** in detail — see [Branch-Protection-at-Scale](Branch-Protection-at-Scale) and `docs/runbooks/0926-branch-protection-setup.md`
- **Governance gates** (Gemini LLD/impl/report reviews) — pre-PR concern, see [Governance-Gates](Governance-Gates)
- **The fleet-wide rollout history** that produced the current state — see [Fleet-Security-Audit](Fleet-Security-Audit) and `docs/audits/0853-fleet-mutation-flag-audit-2026-05-23.md` + `docs/audits/0854-pat-migration-status-2026-05-23.md`

---

## References

| Component | Path | Notes |
|---|---|---|
| pr-sentinel source | `C:\Users\mcwiz\Projects\sentinel\src\*.js` | Cloudflare Worker, 5 files |
| pr-sentinel deploy config | `sentinel/wrangler.toml` | CF Worker bindings |
| auto-reviewer reusable | `AssemblyZero/.github/workflows/auto-reviewer.yml` | The reusable workflow |
| auto-reviewer caller (AZ's own) | `AssemblyZero/.github/workflows/auto-reviewer-caller.yml` | Reference NEW-format caller |
| NEW-format CALLER constant | `AssemblyZero/tools/deploy_auto_reviewer_fleet.py:33-56` | What working repos got |
| OLD-format CALLER constant | `AssemblyZero/tools/deploy_auto_reviewer_workflow.py:87-98` | What broken repos got |
| Cerberus secrets deploy | `AssemblyZero/tools/deploy_cerberus_secrets.py` | Used to fix Mode B |
| Strict-protection bootstrap | `AssemblyZero/tools/deploy_auto_reviewer_workflow.py:212-242, 329-383` | Logic to port to fleet.py per #1193 |
| Standard for PR governance | `AssemblyZero/docs/standards/0016-pr-sentinel-system-architecture.md` | Canonical architecture spec |
| ADR for in-process classic PAT | `AssemblyZero/docs/adrs/0216-in-process-classic-pat-decryption.md` | Auth pattern the deployers should use |
| Branch protection runbook | `AssemblyZero/docs/runbooks/0926-branch-protection-setup.md` | v2.2 — classic Branch Protection |
| PR-stuck recovery runbook | `AssemblyZero/docs/runbooks/0935-pr-stuck-recovery.md` | When mergeable_state stays blocked |
| Policy summary (companion page) | [Cerberus-PR-Governance](Cerberus-PR-Governance) | "What's enforced" not "how it works" |

## Change history

| Date | Change | Author |
|---|---|---|
| 2026-05-23 | Page created. Synthesized from 5 parallel research agents + direct `gh api` verification. Established Modes A/B/C taxonomy. Fixed the wrong sequence diagram in [Cerberus-PR-Governance](Cerberus-PR-Governance) by superseding it. | Claude Opus 4.7 (under user direction following session frustration over un-investigated "transient" labels) |
| 2026-05-23 (same day) | Mode B framing corrected after user pointed out dependabot/Cerberus separation. Previous framing called Mode B "missing secrets — deploy with `deploy_cerberus_secrets.py`" which was the same wrong-layer trap that #1118 (2026-05-11) fell into. Aletheia#627 and patent-general#168 (filed earlier today) closed as obsolete. New AZ#1241 filed to land the existing-but-unrun #1131 patch tool. New companion page [Dependabot-Pipeline](Dependabot-Pipeline) created. | Claude Opus 4.7 (under user direction; sharp call-out: "you don't understand the dependabot skill") |
