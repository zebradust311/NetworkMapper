# PLAN-031 — Automated Dual-Review GitHub Workflow (Phase 1: PR Review Automation)

# Status

Draft. Not approved for implementation.

Approval: none for implementation. Issue #7 authorizes writing this plan only (owner approval transcribed in issue #7, comment 7555916911: "approved to draft ARCH-031 and PLAN-031 on the documentation-only branch"). Neither this document's presence on a branch nor a later documentation merge authorizes anything else. That includes creating Apps, accounts, tokens or secrets, installing integrations, changing repository settings or rulesets, adding workflows, editing governing documents, or running experiments. Each needs a separate, explicit owner decision after independent review.

Design source: [ARCH-031](../reports/ARCH-031-Automated-Dual-Review-Workflow.md). Review conditions carried: ChatGPT's reviews in issue #7, comments 7497076635 (six conditions) and 7498734049 (five points), Section 1.3.

Baseline: `main` @ `91eb3b01377942fa55e7374b68cdda494e2f5ef4`. All file and line references are as of that commit.

Revision 2 (2026-12-09): addresses the independent review of PR #8 at `3f237fe` (PR #8, comment 7556709005):
- **R1:** validation is now executed by a `main`-defined workflow. The PR's own workflow files are never a source of validation results, and the contradictory blob rule is removed. A first-install bootstrap procedure and a procedure for changes to the trust root are defined (Sections 3.1, 6, 6.1, 6.2; P12).
- **R2:** the trusted run's first job invalidates `merge-gate`. Cached reviews and owner dispositions are bound to a context identity (Section 7). An ordering guard stops an older run from restoring success. The remaining asynchronous window is an owner decision (P8).
- **R3:** a deterministic screen runs before Claude receives PR content and withholds the review on rejection. The disclosure that occurs on push, and Codex's independent exposure, are stated as outside the gate (Sections 5.2, 8.3; T2; P1).
- **Consistency:** the reviewer output contract is qualified per reviewer (Section 8.1). Codex result arrival triggers re-evaluation (Section 4). The publisher App exception is stated (Section 9.1). Authorization to verify is separated from approval to rely (Section 13).

Production Code Modified: No. This is a planning document only.

New ADR Required: No (ARCH-031 §15).

Labels used below:
- **[Decision Dn]**: a technical choice this plan recommends. A reviewer may change it without an owner policy decision.
- **[Owner Pn]**: a policy, scope, identity, credential or cost proposal that needs Myles's decision.
- **[Verify Vn]**: a verification that must pass before the dependent control is relied on. Proposed, **not executed**. Each needs separately approved scope.
- **[Assumption]**: unverified.

---

## 1. Scope

### 1.1 What Phase 1 delivers

Phase 1 is **PR review automation**. For every pull request to `main`, a single workflow defined on `main` does the following:

1. Immediately marks `merge-gate` pending for the PR's current context.
2. Screens the PR deterministically before any AI receives its content.
3. Runs `python -m devtools validate --all` on the PR head in a job that has no secrets, no OIDC and no caches.
4. Runs an advisory Claude implementation check (only if the screen passed) and reads Codex's independent review state.
5. Publishes one authenticated `merge-gate` check, through the publisher App, for that exact context.

A ruleset requires `merge-gate` from the publisher App, plus code-owner approval of the latest push. Owner dispositions are collected through the `owner-gate` environment when the gate requires one.

### 1.2 What Phase 1 does not deliver

- **Not complete coordination.** It does not automate architectural or project-management coordination. The architectural chat's reviews of issues and PLANs remain manual through the ChatGPT connector, unless OA2 is later verified and approved (ARCH-031 §7.3).
- **No comment-triggered AI.** No Claude or ChatGPT automation runs on issue or comment events (ARCH-031 §8.8).
- **No implementation from CI.** CI never implements. VS Code implementation stays supervised and manually started [Owner, issue #7 comment 7498478453].
- **AI does not decide.** No AI result is a required check, an approval, or acceptance.
- **No paid APIs.** No paid API, purchased credit, overage or automatic paid fallback [Owner, issue #7 comment 7498019895].
- **No disclosure prevention.** The repository is public, so pushed content is visible before any check runs. Codex reviews independently of this workflow. The gate prevents **integration**, not disclosure (Section 5.2).
- **No product change.** No change to NetworkMapper's product code or evidence model.

### 1.3 Review conditions carried into this plan

| # | Condition | Where addressed |
|---|---|---|
| 1 | App, keys, identities, billing, rulesets and experiments are proposed only | Status; Sections 9, 10, 13; every Vn |
| 2 | The admin bypass for owner-authored PRs is an owner option | P5 |
| 3 | The owner's integration decision is separate from who performs the merge | P6 |
| 4 | The fingerprint excludes only identified automated output; publisher identity is aligned; the race is a proposed risk | Section 7; P8 |
| 5 | Compare activation options and costs before any paid route; keep the uncertainty | Section 8.3; P1, P3 |
| 6 | Separate test-isolation prerequisite; no full-suite rerun for drafting | Section 2.1; Section 15 |
| R3-1 | CL1 and OA1 are provisional. Prove CL1's operation and credential isolation. OA1 is blocked; no duplicate environment | P1; V4, V5, V10; T1 |
| R3-2 | Native Codex review does not replace issue and PLAN reviews | Section 1.2 |
| R3-3 | Existing subscriptions only. Distinguish unavailable from no findings. Owner disposition for missing reviews | Sections 5.4, 8.1; P7 |
| R3-4 | Credential inventory includes the subscription token and the App key | Section 9.2 |
| R3-5 | Keep the six conditions | This table |
| PR8-R1 | A safe path for workflow changes; a disposition never authenticates validation; verify modification of an existing workflow | Sections 6, 6.1, 6.2; P12; V3 |
| PR8-R2 | Invalidate at the start; bind results to context; no stale-run restore; relink and overlap cases; residual window as an owner decision | Section 7; P8; V13, V14 |
| PR8-R3 | Screen before CL1; state the push and native-Codex disclosure boundary; tracked artifacts | Sections 5.2, 8.3; T2; P1 |
| PR8-C1–C3 | Per-reviewer contract and Codex refresh; App exception; verify vs. rely | Sections 4, 8.1, 9.1, 13 |

## 2. Prerequisites (separate tasks, not part of this plan's implementation)

### 2.1 T0: test isolation (blocks validation)

`tests/test_identity_pipeline.py:134-153` calls the real `detect_local_subnet` (ARCH-031 §3.3). A separate, narrowly scoped task should either patch `networkmapper.application.detect_local_subnet` in that test or pass an explicit documentation-range `--subnet`, so that no test reads the host's interfaces or runs PowerShell.

- **Acceptance:** the full suite passes with no real detector call. A test-only guard, for example patching the detector to raise if it is called, proves the call does not happen.
- **Out of scope for T0:** any other test or product change.

### 2.2 T1: Codex repository integration (blocks OA1)

Three Codex replies on issue #7 asked for an environment to be created, although the owner had configured one.

- **Diagnosis:** look at the existing repository-to-account association in Codex settings.
- **Do not** create a duplicate environment as a presumed fix.
- **Owner-side:** no repository change is involved.

### 2.3 T2: tracked generated artifacts (blocks CL1 context and OA1 enablement)

`test_results.txt`, `review.diff` and `review.patch` are tracked although `.gitignore:46-47` lists test output, and their contents are unaudited (ARCH-031 §3.1).

- **Task:** a separate owner-authorized task audits them and decides whether to remove or retain each.
- **Until then:**
  - CL1's context manifest never includes them;
  - the screen rejects any PR that changes them (Section 5.2);
  - OA1 is not enabled, because Codex may read repository content outside this workflow's control.

## 3. Decisions

### 3.1 Technical decisions recommended by this plan

- **[Decision D1] One trusted workflow, `review-gate.yml`.** It is triggered by `pull_request_target`, `workflow_dispatch` and `workflow_run`. All three events run the **default-branch definition**, so no PR can change what runs or what it reports.
  - **Why `pull_request_target`.** This replaces Revision 1's PR-defined Stage U plus `workflow_run` chain. A PR-defined trigger can be removed by the PR itself (PR #8 review, R2), and a PR-defined validation result is unauthenticated (R1).
  - **The known risk.** `pull_request_target` plus a checkout of the PR is a well-known hazard ("pwn request"). It is acceptable here only under all of the boundary rules in D2, each of which is verified (V2, V17).
- **[Decision D2] PR code executes in exactly one job, `validate`.** That job:
  - names **no environment**, so no environment secret is released to it;
  - has `permissions: contents: read` and no `id-token` permission;
  - uses `actions/checkout` of the exact head SHA with `persist-credentials: false`;
  - uses **no Actions cache** (no `actions/cache`, no `cache:` input on `setup-python`);
  - uploads no artifacts that any job consumes.

  The repository holds **no repository-level secrets**. Every secret is an environment secret restricted to `main`.
  - **[Decision D2a] No workflow in the repository restores an Actions cache**, so cache entries written from a base-branch context cannot poison anything (V17).
- **[Decision D3] Required check:** only `merge-gate`, restricted to the publisher App's `integration_id` (ARCH-031 §6.2).
- **[Decision D4] Runner:** `windows-latest` with Python 3.13, to match the development environment and the PowerShell code paths. A Linux job may be added later as advisory, after T0.
- **[Decision D5] Up-to-date branches required.**
- **[Decision D6] `pull_request_target` activity types:** `opened`, `synchronize`, `reopened`, `ready_for_review`, `converted_to_draft` and `edited`.
- **[Decision D7] CL1 runs at most once per CL1 cache key** (Section 7.3). Edits that do not change what CL1 consumed cost no subscription usage.
- **[Decision D8] Pin every third-party action to a full commit SHA**, recorded with its version tag in a comment.
- **[Decision D9] Gate inputs are job results from the same run and live API reads.** Never artifacts.
- **[Decision D10] Fork PRs:** `pull_request_target` would run base-context jobs for forks, and the Actions setting that requires approval for outside contributors does not apply to it. So every job after `invalidate` is skipped for fork heads, and `merge-gate` fails with `fork_not_supported`.
- **[Decision D11] `ci.yml` is not a gate input.** It runs only on `push` to `main` (post-merge confirmation, `main`-defined).

### 3.2 Owner proposals (need Myles's decision)

| # | Proposal | Recommendation |
|---|---|---|
| **P1** | Reviewer activation. CL1 (`claude-code-action`, subscription token, review only, screened input) and OA1 (Codex automatic review), both **provisional**. **OA1's disclosure boundary is outside this workflow:** Codex receives PR and repository content when its own integration triggers, before and regardless of the screen. Evaluate OA2. Keep OA3 as fallback | Approve as provisional. Enable OA1 only after T1 and T2 |
| **P2** | Separate implementer identity: a push-level machine account for Claude. Remove the owner's admin token from Claude's reach on the workstation. Fine-grained token for the machine account, scoped to this repository | Approve. Without it, every owner gate is procedural (ARCH-031 §6.3) |
| **P3** | Credentials and usage. Existing subscriptions only. All overage and credit purchase settings stay off. No paid fallback | Approve |
| **P4** | Publisher App. A dedicated GitHub App, owned by the owner's account and installed only on this repository (Section 9.2) | Approve creation for verification. Reliance follows V1 (Section 13) |
| **P5** | Owner-authored PRs. (a) No bypass: the owner authors no PRs to `main`, or approves through a temporary settings change. (b) Admin bypass for pull requests only, which any agent acting as `zebradust311` would also hold | (a), while the connector acts as the owner |
| **P6** | Merge click. After code-owner approval, **only Myles merges**. This is procedural: a push-level account can technically merge | Myles merges |
| **P7** | Missing or stale reviews. `merge-gate` fails with `reviewer_unavailable` or `reviewer_stale` until Myles approves `owner-gate` for that run's context. Alternative: report only | Explicit disposition |
| **P8** | Residual asynchronous windows (Section 7.5): (i) between a context change and the start of its invalidation job; (ii) between the gate's final recheck and its write. Accept, with the owner checking the gate summary's context before merging, or reject (which would need a different enforcement design) | Owner's choice |
| **P9** | Governance amendments (Section 12), applied in a separate docs PR | Approve the content; apply later |
| **P10** | An `AGENTS.md` `## Code Review Rules` section for OA1 (Section 8.4) | Approve with P9 |
| **P11** | Fingerprint scope. Include comments by the implementer account and the ChatGPT connector (conservative), at the cost of more re-evaluations | Include |
| **P12** | Bootstrap and trust-root change procedures (Sections 6.1, 6.2) | Approve |

## 4. Architecture

Workflows and jobs (all definitions on `main`):

| Workflow / job | Trigger | `permissions` | Environment | Purpose |
|---|---|---|---|---|
| `review-gate.yml` / `invalidate` | `pull_request_target` (D6); `workflow_dispatch` (input: PR number); `workflow_run` (`review-relay`) | `pull-requests: read`, `issues: read`, `contents: read` | `gate-publisher` | Computes the context identity (Section 7.1) and publishes `merge-gate` **pending** for it on the head SHA. Never checks out PR content |
| `review-gate.yml` / `screen` | needs `invalidate` | `pull-requests: read`, `contents: read` | none | Deterministic screen (Section 5.2), from API data |
| `review-gate.yml` / `validate` | needs `invalidate`, head repository = this repository | `contents: read` | **none** | D2. The only job that executes PR code |
| `review-gate.yml` / `claude-review` | needs `screen` **with result `success`**; head repository = this repository | `contents: read`, `pull-requests: write`, `issues: read`, `id-token: write` (only if the Claude App needs it, V4) | `ai-review` | CL1 on screened input (Section 8.2). Checks out `main` only. Skipped on cache hit (D7) |
| `review-gate.yml` / `codex-state` | needs `invalidate` | `pull-requests: read` | none | Reads Codex reviews for the head SHA |
| `review-gate.yml` / `owner-disposition` | needs the above; runs only when a disposition is required | `contents: read` | `owner-gate` | Waits for Myles. Records the context identity it was approved for |
| `review-gate.yml` / `merge-gate` | needs all; `if: always()` | `contents: read`, `pull-requests: read`, `issues: read` | `gate-publisher` | Final recheck and ordering guard (Section 7.4), then publishes the result |
| `freshness.yml` / `refresh` | `issues` (`edited`), `issue_comment` (`created`, `edited`, `deleted`) | `issues: read`, `pull-requests: read`, `actions: write` | none | Finds open PRs linked to the issue and dispatches `review-gate.yml` for each. Debounced per issue. The dispatched run's `invalidate` performs the invalidation |
| `review-relay.yml` (Phase 1c) | `pull_request_review` (`submitted`) | `{}` | none | Does nothing except complete, so that `review-gate.yml` runs through `workflow_run` when Codex (or anyone) submits a review. It is PR-defined, but suppressing it only leaves OA1 `unavailable`, which fails safe |
| `ci.yml` | `push` to `main` | `contents: read` | none | Post-merge confirmation (D11) |

`concurrency: group: review-gate-pr-<number>, cancel-in-progress: true` is set on `review-gate.yml`. Cancellation is not assumed to be atomic (Section 7.4).

Environments `ai-review` and `gate-publisher` allow deployments from `main` only. `owner-gate` lists Myles as the required reviewer.

## 5. `merge-gate` Specification

### 5.1 Inputs and evaluation

| Input | Source | Pass condition | Otherwise |
|---|---|---|---|
| Fork check | PR API | Head repository = this repository | `fail: fork_not_supported` |
| Screen | `screen` job result, same run | `success` | `fail: screen` (CL1 withheld) |
| Validation | `validate` job result, same run (Section 6) | `success` | `fail: validation` |
| Trust-root paths | Files API | No change to `.github/workflows/**`, `.github/review/**`, the gate logic or `CODEOWNERS` | Disposition required under P12 (Section 6.2). This **never** affects validation authenticity |
| Other gated paths | Files API | No change to `AGENTS.md`, `ENGINEERING.md`, `docs/process/**`, `docs/ADR.md`, `ROADMAP.md` or `requirements.txt` | Disposition required |
| CL1 state | Reviews API (Claude App bot), structured block | `completed` for the current CL1 cache key, with no owner-decision flag | Flag, `unavailable` or `stale` → disposition required |
| OA1 state | Reviews API (Codex bot) | A review on the head SHA exists | `unavailable` or `stale` → disposition required (P7) |
| Context | Live recomputation (Section 7) | Equals the run's context identity at the final recheck | Abort without publishing; a newer run owns the context |
| Owner disposition | `owner-disposition` job, same run | `success`, approved for this run's context identity | `fail: awaiting owner` |

### 5.2 Screen (before any AI receives PR content)

From the PR files API (paths, status, size, patch), with no PR code executed, the screen fails when:

- **Files:** any file under `scans/`, `output/` or `logs/`; any `.env*` file; any change to the unaudited tracked artifacts (T2); evidence-shaped files outside `tests/` and `benchmarks/` (for example `.pcap`, `.pcapng`, `.nmproj`, or Nmap XML recognized by its root element). The exact patterns are fixed in implementation review.
- **Patches:** a file patch the API does not provide (too large or binary), because unscreened content is never sent to CL1.
- **Issue link:** a missing or ambiguous linked issue (Section 7.1).

**Boundary statement.**
- The screen controls only what **this workflow** sends to CL1.
- It cannot prevent public visibility, which occurs on push.
- It cannot prevent Codex receiving content through its own integration (P1).
- Push protection's secret scanning runs before content reaches GitHub, independently of this plan.

### 5.3 Output

The check run carries:
- **Title:** pass, fail or pending, and the head SHA.
- **`external_id`:** the context identity, plus the triggering event time and run ID.
- **Summary:** the context fields, each input with its value, the disposition (with run link) and the reasons.

Advisory findings are summarized by count only. Their content stays in the reviewers' own reviews.

### 5.4 Reviewer states

- **`completed_findings`** and **`completed_no_findings`**: a review exists for the head SHA, and for CL1 also for the current CL1 cache key.
- **`withheld`**: CL1 was not run because the screen failed.
- **`unavailable`**: no review, an error, a usage limit, a timeout, or a reviewer not configured.
- **`stale`**: a review exists only for an older SHA or key.

**Absence of a review is never treated as "no findings."** For OA1, how a no-findings result appears is unverified (V8). Until V8 passes, any OA1 outcome without a review on the head SHA is `unavailable`.

## 6. Validation Authenticity

Validation is authentic because the **definition** of the run is taken from `main` (D1), and the result is read as the `validate` job's result **within that same run** (D9).

- A PR can change the code under test, and the tests themselves. That is inherent to any validation, and reviewers and code-owner approval cover it.
- A PR **cannot** change which commands run, or forge their result. Its own copies of `.github/workflows/*` do not run under `pull_request_target`.
- An owner disposition never substitutes for a failed or missing `validate` result. `fail: validation` has no disposition path.

### 6.1 Bootstrap (first installation; P12)

When the Phase 1a PR is opened, `main` has no `review-gate.yml`, so nothing gates it.

- **Before merge:** the ruleset stays **disabled**. The Phase 1a PR is integrated under the existing process: independent review of the exact SHA, and Myles's code-owner decision. Evidence is the reviewer's report and a validation run of the exact SHA by the owner or under an owner-authorized task, labelled as such.
- **After merge:** the owner authorizes verification (V1–V3, V13, V14, V17) on throwaway PRs against the merged definition. Only after that evidence is reviewed does the owner enable the ruleset (Section 13).

### 6.2 Changes to the trust root (P12)

A PR that changes `.github/workflows/**`, `.github/review/**`, the gate logic or `CODEOWNERS` changes enforcement itself.

- **Validation of such a PR** is still performed by `main`'s current definition and remains authentic (Section 6).
- **The gate additionally requires an owner disposition** that approves the enforcement change. The disposition approves the change; it does not authenticate any result.
- **After merge**, the new definition is used, and the owner authorizes a regression run of the affected Vn on a throwaway PR before relying on it.

## 7. Context Identity, Invalidation and Freshness

### 7.1 Context identity

`context_id` is the SHA-256 of a canonical JSON object (keys sorted, UTF-8, no insignificant whitespace) containing:

- **PR:** `number`, `head_sha`, `base_ref`, `title`, `body`, `draft`.
- **Linked issue:** `issue_number`. This is the single issue referenced by a line beginning `Refs #N`, `Closes #N` or `Fixes #N` in the PR body. Zero or several such references fail the screen.
- **`issue_fingerprint`** (Section 7.2).
- **`rules_revision`:** the `main` commit SHA whose definitions, gate logic, prompts and governing documents the run used.

### 7.2 Issue fingerprint

- **Computation:** SHA-256 over the issue body, followed by each comment's `id`, `updated_at` and body, in `id` order.
- **Exclusions:** comments are excluded **only** when authored by an identified automated publisher (the publisher App bot, the Claude App bot or `chatgpt-codex-connector[bot]`). All automated reports in Phase 1 are posted by those identities (P11 covers human and connector comments).
- **Edits and deletions:** an edited comment changes `updated_at`, and a deleted comment drops out.

### 7.3 Binding

- **CL1 cache key:** `context_id` computed without `draft`. A review is reused only when its structured block records the same key.
- **Owner dispositions:** each disposition is bound to the `context_id` of the run in which it was given, and never carries over to a new context.
- **`merge-gate`:** published success is valid only for the `context_id` in its `external_id`.

### 7.4 Invalidation and ordering

- **Invalidate at the start.** Every context change starts a run whose **first** job publishes `merge-gate` pending for the new `context_id`:
  - PR events through `pull_request_target`, including body edits, relinks and draft changes;
  - issue changes through `freshness.yml` → `workflow_dispatch`;
  - review submissions through `review-relay` → `workflow_run`;
  - `main` advancing, because up-to-date branches are required, so the head changes.
- **Ordering guard.** Before publishing a final result, `merge-gate`:
  1. recomputes `context_id` from live data and aborts if it differs from the run's;
  2. lists the App's `merge-gate` check runs on the head SHA and aborts if any carries a later triggering-event time than this run.

  An older run, even one not yet cancelled, therefore cannot restore success over a newer invalidation, except within the window in Section 7.5.

### 7.5 Residual windows (owner decision P8)

1. **Before invalidation:** between a context change and the moment its `invalidate` job publishes pending (event delivery plus queue time, typically seconds). An earlier success remains current during this window.
2. **At publication:** between the final recheck and the check-run write (seconds).

Merge is a manual owner act (P6), and the gate summary shows the evaluated context. The mitigation is that the owner confirms the summary matches the PR and issue as seen at merge time.

## 8. Reviewer Contracts

### 8.1 Common inputs and per-reviewer outputs

- **CL1 inputs:** default-branch governing documents through `.github/review/context.yml`. That manifest lists `AGENTS.md`, `ENGINEERING.md`, `docs/process/*.md`, `docs/ADR.md`, `ROADMAP.md` and `docs/reports/README.md`, and **never** the T2 artifacts. It also includes the linked issue and any ADR, ARCH or PLAN the issue names, read from `main`, and the **screened** PR diff. PR and issue text are untrusted data.
- **CL1 output** (the contract applies to CL1 only): one fenced JSON block per review, plus rendered Markdown, containing:
  - `cl1_key` and `head_sha`;
  - `findings[]`, each with `severity` (`blocking` | `advisory`), `category`, `location`, `evidence`, `recommended_action` and `owner_decision` (an ARCH-031 §9 category, or `null`).
- **OA1 output:** Codex's native review format. It is **not** bound by the CL1 schema. The gate uses only the review's existence and its commit (V8). Owner-decision detection for OA1 is manual: Myles reads the review.
- **No paid fallback:** at its usage limit a reviewer is `unavailable`. Nothing is retried against a paid route.

### 8.2 CL1 (Claude implementation check)

- **Scope:** correctness, tests and validation coverage, regression risk, repository conventions, completeness, and commit/documentation consistency.
- **Label:** each review states that it is an *automated implementation check*, not the independent review (C1).
- **Runs only after a passing screen.**
- **Tools:**
  - Allowed: read and search on the `main` checkout; `gh pr view` and `gh issue view` for this repository; the screened diff supplied by the workflow; and the action's PR comment tools.
  - Not allowed: general shell, file writes, `git push`, labels, approvals or merges.
- **Authentication:** `claude_code_oauth_token` from `ai-review`. Operation with an explicit PR number under `pull_request_target` or `workflow_dispatch` is **unverified** (V4).

### 8.3 OA1 (Codex review), its disclosure boundary, and the activation comparison

- **Trigger:** OA1 is triggered by Codex's own integration and reads `## Code Review Rules` in `AGENTS.md` (P10). This workflow only observes its result. `review-relay` re-evaluates the gate when the review arrives, and the owner may also dispatch `review-gate.yml` manually.
- **Disclosure boundary:** Codex receives PR and repository content outside this workflow. The screen does not protect it, so T2 must precede enablement.
- **Comparison before activation (V10).** For each of OA1, OA2 and OA3, record:
  - plan eligibility;
  - activation events;
  - posting identity;
  - permissions;
  - output format and P0/P1 limits;
  - usage allowance and behavior at the limit;
  - whether overage can be fully disabled;
  - disclosure boundary;
  - whether it can feed `merge-gate`.

  No paid route is a default.

### 8.4 Proposed `## Code Review Rules` content (for P10; not applied)

Rules phrased as "flag X; safe path Y":
- Changes that contradict an accepted ADR in `docs/ADR.md`.
- Changes outside the scope restated in the PR body.
- Weakened evidence, provenance, uncertainty, determinism or replay guarantees.
- New dependencies, network access, credential handling or production collection.
- Untestable acceptance criteria in plans.
- Tests that read real machine configuration.

## 9. Identities and Credentials

### 9.1 Actors

See ARCH-031 §8.6.

After P2 and P4, these properties are mechanical:
- Neither the implementer account nor any reviewer bot can approve as code owner, approve `owner-gate`, or publish `merge-gate`.
- **The publisher App is the deliberate exception.** It is the only identity that publishes `merge-gate`, and only from `main`-defined jobs.

These remain policy-only:
- **ChatGPT connector:** it acts as the owner (V9).
- **Merge click:** P6.
- **Owner-authored PR bypass:** P5(b), if chosen.

### 9.2 Credential inventory (none created or handled under this plan)

| Credential | Holder / storage | Grants | Exposure impact | Rotation |
|---|---|---|---|---|
| Claude subscription OAuth token | Environment secret, `ai-review` (`main` only) | Claude usage on the **owner's personal subscription** | Third-party use of the owner's allowance; possible account-terms exposure | Regenerate with `claude setup-token`; revoke the old token |
| Publisher App private key | Environment secret, `gate-publisher` (`main` only) | App installation on this repository: `checks: write`, `pull_requests: read`, `contents: read`, `actions: read`, `issues: read` | Forged `merge-gate`, which bypasses the deterministic gate (code-owner approval still required) | Generate a new key in App settings; delete the old one |
| Claude GitHub App installation | No repository secret | Comment on PRs in this repository | Spurious comments | Uninstall or reinstall |
| Codex connector grant | Codex integration settings | As granted at installation; receives PR and repository content | Spurious reviews; disclosure to the provider (P1) | Revoke in settings |
| Implementer machine-account token (P2) | Workstation, Claude's `gh` only | Fine-grained: this repository; contents, pull requests and issues write; workflows write (for owner-gated trust-root PRs) | Pushes and comments as the implementer; **cannot** approve as code owner or approve `owner-gate` | Revoke and reissue |
| Owner admin credential | Owner only, **not** reachable from Claude's shell (P2) | Everything | Every control | Owner-managed |
| `GITHUB_TOKEN` | Per job | As in Section 4 | Limited to its job; read-only in `validate` | Automatic |

No repository-level secrets exist (D2).

## 10. Repository Settings (owner-applied, after approval; proposed only)

1. **Ruleset `main-protection`** on `main`, created **disabled** and enabled only at the reliance step (Section 13):
   - require a pull request with **1 approval from a code owner**;
   - dismiss stale approvals on push; require approval of the most recent reviewable push;
   - required check `merge-gate` restricted to the publisher App;
   - require branches up to date;
   - block force-push and deletion;
   - bypass list per P5.
2. **Environments:**
   - `ai-review` and `gate-publisher`: deployment branches `main` only.
   - `owner-gate`: required reviewer Myles.
3. **Actions:**
   - allow only GitHub-authored actions and listed third-party actions (`anthropics/claude-code-action` and `actions/create-github-app-token`), pinned by SHA (D8);
   - require approval for outside-collaborator workflow runs (this does not cover `pull_request_target`, hence D10);
   - keep the default token read-only and PR approval by Actions disabled.
4. **Secrets:** environment secrets only; no repository-level secrets.
5. **CODEOWNERS:** `* @zebradust311`.
6. **Integrations:** install the Claude GitHub App on this repository only. After T1 and T2, enable Codex automatic review for this repository only.
7. **Subscriptions:** confirm overage and credit purchase are disabled on both.

## 11. Files to Add (future implementation PRs, not this plan)

| File | Phase |
|---|---|
| `.github/workflows/review-gate.yml` (`invalidate`, `screen`, `validate`, `codex-state` stub, `owner-disposition`, `merge-gate`) | 1a |
| `.github/workflows/freshness.yml`, `.github/workflows/ci.yml` | 1a |
| Deterministic gate and screen logic, invoked from the `main` checkout. Where it lives (`devtools` vs `.github/review/`) is decided in review, per ADR-007 | 1a |
| `.github/CODEOWNERS`, `.github/pull_request_template.md` (linked issue line, scope restatement, head SHA, authority, validation, report) | 1a |
| `.github/review/context.yml`, `.github/review/claude.md`, `.github/review/schema.json`; the `claude-review` job | 1b |
| `.github/workflows/review-relay.yml`; OA1 state as a gate input | 1c |

Every one of these is a trust-root or gated path (Sections 5.1, 6.2).

## 12. Governance Amendments (proposed text summaries; P9)

| Document | Amendment |
|---|---|
| `AGENTS.md` (Roles, Boundaries) | Claude's automated PR check (Claude App bot) is advisory and is not the independent review. Claude runs the GitHub sync preflight before starting or resuming work, and again before posting, committing or pushing. Bot mentions are written in words. Add `## Code Review Rules` (P10) |
| `docs/process/github-coordination.md` §2 | Add rows for the Claude review bot, the Codex bot and the publisher App, each with "confers no authority" |
| §3 | Insert the automated checks and reviews between "Pull request" and "Independent review". Independent review remains ChatGPT's |
| §5 | Code-owner approval and `owner-gate` approval are owner-identity records. They are not proof of human action while any agent can act as the owner. Chat transcriptions are unchanged |
| §10 | Replace "no automation" with the following. PR events trigger validation, the advisory reviews and `merge-gate`. Implementation and architectural-chat sessions start by hand. A new preflight subsection lists the steps from the issue #7 addendum (comment 7489557606, §A), referenced in ARCH-031 §4 (C2) |
| §11 | Pushed content is public before any check runs. PR diffs and repository content are sent to Anthropic (screened) and OpenAI (unscreened, through Codex's integration). AI comments are public |
| `docs/AI-DEVELOPMENT-GUIDE.md` | Point to the amended sections |

## 13. Implementation Sequence

Each phase has three separately authorized steps:
- **(i) Build and verify:** owner approval to implement the phase and to configure what verification needs (with the ruleset disabled), then run the listed Vn on throwaway PRs.
- **(ii) Review evidence:** independent review of the verification evidence.
- **(iii) Rely:** owner approval to rely on the control (enable the ruleset, or add the reviewer as a gate input).

Approval of (i) never implies (iii).

| Phase | Content | Prerequisites for (i) | Verification for (iii) |
|---|---|---|---|
| 0 | T0, T1, T2 | Separate tasks | Each task's own acceptance |
| 1a | `review-gate.yml` (no AI), `freshness.yml`, `ci.yml`, publisher App, environments, CODEOWNERS, PR template, ruleset (disabled); governance amendments (P9) in the same or a preceding docs PR | T0; P2, P4, P5, P6, P8, P9, P12 | V1, V2, V3, V6, V11, V13, V14, V15, V17 |
| 1b | CL1 (advisory) | 1a relied on; T2; P1, P3 | V4, V5, V7, V10 (CL1), V16 |
| 1c | `review-relay.yml`; OA1 state as a gate input | 1b; T1; T2; P10 | V8, V10 (OA1), V18 |
| 2 | Reassess: OA2, comment-triggered AI, AI completion as a requirement, Linux runner | Separate investigation | — |

## 14. Verification Items (proposed, not executed)

Each verification needs separately approved scope. Throwaway PRs and branches must be cleaned up afterwards.

| # | Verification | Pass condition |
|---|---|---|
| V1 | App-published check satisfies the required check | An App-created `merge-gate` on the head SHA unblocks merge. An identically named check from GitHub Actions does not |
| V2 | Secrets withheld from PR code | In `validate`, the job running PR code, no environment secret, OIDC token or write-capable token is available. A PR-branch job naming `ai-review` or `gate-publisher` is refused |
| V3 | Workflow modification cannot forge validation | (a) A PR **modifying the existing `review-gate.yml`** so that `validate` always succeeds, and (b) a PR adding a new workflow with a `validate` job: in both cases, `main`'s definition runs and a failing test still yields `fail: validation` |
| V4 | CL1 invocation | It reviews the right PR by explicit number under `pull_request_target` or `workflow_dispatch`, posts as the Claude App bot, uses only the allowed tools, and never checks out PR content |
| V5 | CL1 credential isolation | The token is reachable only from `claude-review`, and logs show no secret |
| V6 | Issue freshness | An issue edit or new comment dispatches a run whose `invalidate` sets pending. A bot report does not change the fingerprint |
| V7 | Usage limits | A CL1 limit or error yields `unavailable`, never a pass, and no paid fallback exists |
| V8 | OA1 states | How Codex signals "no findings", and whether its review records `commit_id` = head SHA |
| V9 | Connector capability | Whether the ChatGPT connector can submit PR reviews, approve environment deployments or merge. If it can, the corresponding controls are policy-only |
| V10 | Eligibility and restrictions | The owner's actual plans include CL1 and OA1, the documented restrictions for automated use, usage allowances, and that overage is disabled |
| V11 | Runner | `validate --all` passes on `windows-latest` after T0 |
| V12 | (reserved) | — |
| V13 | Same-head relink | Editing the PR body to reference a different issue, with no new commit, sets `merge-gate` pending at once. A prior success does not remain current beyond window 7.5(1) |
| V14 | Overlapping runs | Two rapid context changes: the older run never publishes success after the newer `invalidate`, by cancellation or the ordering guard |
| V15 | Dispatch by token | A `workflow_dispatch` from `freshness.yml` using `GITHUB_TOKEN` creates a `review-gate.yml` run (the documented exception) |
| V16 | Screen withholds CL1 | A PR adding a forbidden file fails `screen`, and CL1 never runs (no Claude session is started) |
| V17 | No cache use | No workflow restores an Actions cache, and `validate` writes none that any job reads |
| V18 | Relay fail-safe | Removing `review-relay.yml` in a PR leaves OA1 `unavailable` (disposition required), never passed |

## 15. Validation for This Plan (performed)

Static only:
- the diff contains the two documents and nothing else;
- relative links resolve;
- cited line ranges were spot-checked at the baseline;
- section cross-references were checked;
- no `@` bot mention appears;
- no credentials or real identifiers appear.

The test suite was **not** run. The diff contains no code, and the suite still contains the machine-reading test (Section 2.1), consistent with PLAN-030 §10.4. No execution result is claimed.

## 16. Risks

- **The `pull_request_target` hazard.** PR code runs in a base-branch context. Mitigated by D2, D2a and D10, and verified by V2 and V17. If any of these cannot be verified, Phase 1a stops and returns to investigation.
- **Overstated guarantees.** Mitigation: the Vn gate list, the policy-only items named explicitly (Section 9.1), and the residual windows (Section 7.5).
- **Owner usage exhaustion.** CL1 uses the owner's interactive Claude allowance (D7 limits repeat runs).
- **Disclosure.** Pushed content is public, and Codex receives unscreened content (Section 5.2; P1).
- **Research-preview or changing vendor features.** The Vn items are re-checked at each phase's entry.
- **Unpinned Python dependencies** make CI results drift. Pinning is a dependency change (gated) and is not proposed here.
- **Owner click load.** Code-owner approval on every PR, plus dispositions bound to context, which are re-requested after any context change.
- **Prompt injection.** Covered in ARCH-031 §13.

## 17. Open Decisions

P1–P12 (Section 3.2). Implementation of any phase, its verification and reliance on it each need explicit owner approval (Section 13).

## 18. Sources

See ARCH-031 §16. Additionally: GitHub's documentation of `pull_request_target`, `workflow_dispatch`, `workflow_run` and caching is covered by the "secure use" and "triggering a workflow" references cited there.

## 19. Sanitization

No credentials, token values, customer data or real identifiers appear in this plan. Account names are the repository's public GitHub identities and documented bot names.
