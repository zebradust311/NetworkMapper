# PLAN-031 — Automated Dual-Review GitHub Workflow (Phase 1: PR Review Automation)

# Status

Draft. Not approved for implementation.

Approval: none for implementation. Issue #7 authorizes writing this plan only (owner approval transcribed in issue #7, comment 7555916911: "approved to draft ARCH-031 and PLAN-031 on the documentation-only branch"). Neither this document's presence on a branch nor a later documentation merge authorizes anything else. That includes creating Apps, accounts, tokens or secrets, installing integrations, changing repository settings or rulesets, adding workflows, editing governing documents, or running experiments. Each needs a separate, explicit owner decision after independent review.

Design source: [ARCH-031](../reports/ARCH-031-Automated-Dual-Review-Workflow.md). Review conditions carried: ChatGPT's reviews in issue #7, comments 7497076635 (six conditions) and 7498734049 (five points), Section 1.3.

Baseline: `main` @ `91eb3b01377942fa55e7374b68cdda494e2f5ef4`. All file and line references are as of that commit.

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

Phase 1 is **PR review automation**. For every pull request to `main`:

1. Deterministic validation (`python -m devtools validate --all`) runs on the PR head, with no secrets reachable.
2. A trusted stage runs an advisory Claude implementation check. It reads Codex's independent review state and publishes one authenticated `merge-gate` check on the PR head SHA.
3. A ruleset requires `merge-gate` from the publisher App, plus code-owner approval of the latest push.
4. Owner dispositions are collected through the `owner-gate` environment when the gate requires one.

### 1.2 What Phase 1 does not deliver

- **Not complete coordination.** It does not automate architectural or project-management coordination. The architectural chat's reviews of issues and PLANs remain manual through the ChatGPT connector, unless OA2 is later verified and approved (ARCH-031 §7.3).
- **No comment-triggered AI.** No Claude or ChatGPT automation runs on issue or comment events (ARCH-031 §8.8).
- **No implementation from CI.** CI never implements. VS Code implementation stays supervised and manually started [Owner, issue #7 comment 7498478453].
- **AI does not decide.** No AI result is a required check, an approval, or acceptance.
- **No paid APIs.** No paid API, purchased credit, overage or automatic paid fallback [Owner, issue #7 comment 7498019895].
- **No product change.** No change to NetworkMapper's product code or evidence model.

### 1.3 Review conditions carried into this plan

| # | Condition (ChatGPT) | Where addressed |
|---|---|---|
| 1 | App, keys, identities, billing, rulesets and experiments are proposed only | Status; Sections 9, 10, 13; every Vn |
| 2 | The admin bypass for owner-authored PRs is an owner option | P5 |
| 3 | The owner's integration decision is separate from who performs the merge | P6 |
| 4 | The fingerprint excludes only identified automated output; publisher identity is aligned; the race is a proposed risk | Section 7; P8 |
| 5 | Compare activation options and costs before any paid route; keep the uncertainty | Section 8.3; P1, P3 |
| 6 | Separate test-isolation prerequisite; no full-suite rerun for drafting | Section 2.1; Section 15 |
| R3-1 | CL1 and OA1 are provisional. Prove CL1's `workflow_run` operation and credential isolation. OA1 is blocked; no duplicate environment | P1; V4, V5, V10 |
| R3-2 | Native Codex review does not replace issue and PLAN reviews | Section 1.2 |
| R3-3 | Existing subscriptions only. Distinguish unavailable from no findings. Owner disposition for missing reviews | Section 8.1; P7 |
| R3-4 | Credential inventory includes the subscription token and the App key | Section 9.2 |
| R3-5 | Keep the six conditions | This table |

## 2. Prerequisites (separate tasks, not part of this plan's implementation)

### 2.1 T0: test isolation (blocks Stage U)

`tests/test_identity_pipeline.py:134-153` calls the real `detect_local_subnet` (ARCH-031 §3.3). A separate, narrowly scoped task should either patch `networkmapper.application.detect_local_subnet` in that test or pass an explicit documentation-range `--subnet`, so that no test reads the host's interfaces or runs PowerShell.

- **Acceptance:** the full suite passes with no real detector call. A test-only guard, for example patching the detector to raise if it is called, proves the call does not happen.
- **Out of scope for T0:** any other test or product change.

### 2.2 T1: Codex repository integration (blocks OA1)

Three Codex replies on issue #7 asked for an environment to be created, although the owner had configured one.

- **Diagnosis:** look at the existing repository-to-account association in Codex settings.
- **Do not** create a duplicate environment as a presumed fix.
- **Owner-side:** no repository change is involved.

## 3. Decisions

### 3.1 Technical decisions recommended by this plan

- **[Decision D1] Stage separation** as in ARCH-031 §8.2: Stage U (`pull_request`, untrusted, no secrets), Stage T (`workflow_run`, trusted, never executes PR content) and Stage F (`issues` / `issue_comment`, deterministic). `pull_request_target` is not used. Both run default-branch definitions, but `workflow_run` orders the trusted stage after validation, and nothing in Phase 1 needs label-event latency.
- **[Decision D2] Required check:** only `merge-gate`, restricted to the publisher App's `integration_id`. `validate` is visible but not required by name, because a name-only requirement is forgeable. `merge-gate` authenticates it instead (Section 6).
- **[Decision D3] Runner:** `windows-latest` with Python 3.13, to match the development environment and the PowerShell code paths. A Linux job may be added later as advisory, after T0.
- **[Decision D4] Up-to-date branches required**, so the validated merge result reflects current `main`.
- **[Decision D5] Stage U triggers:** `opened`, `synchronize`, `reopened`, `ready_for_review` and `edited`. `edited` re-runs validation (about 12 s locally) so that PR-body changes, such as the issue link, re-enter the chain.
- **[Decision D6] CL1 is idempotent.** It runs at most once per (head SHA, issue fingerprint). Stage T skips it when a matching review exists, so edit-only re-evaluations cost no subscription usage.
- **[Decision D7] Pin every third-party action to a full commit SHA**, recorded with its version tag in a comment.
- **[Decision D8] Gate state comes from the APIs**, never from artifacts produced by Stage U.

### 3.2 Owner proposals (need Myles's decision)

| # | Proposal | Recommendation |
|---|---|---|
| **P1** | Reviewer activation. CL1 (`claude-code-action`, subscription token, Stage T, review only) and OA1 (Codex automatic review), both **provisional**. Evaluate OA2. Keep OA3 as fallback | Approve as provisional. Activation of each waits for its Vn |
| **P2** | Separate implementer identity: a push-level machine account for Claude. Remove the owner's admin token from Claude's reach on the workstation, by not leaving it in the same `gh` keyring Claude's shell uses. Fine-grained token for the machine account, scoped to this repository | Approve. Without it, every owner gate is procedural (ARCH-031 §6.3) |
| **P3** | Credentials and usage. Existing subscriptions only: the Claude subscription token (owner's account) and the Codex plan allowance. All overage and credit purchase settings stay off. No paid fallback | Approve |
| **P4** | Publisher App. Create a dedicated GitHub App, owned by the owner's account and installed only on this repository (Section 9.2) | Approve for Phase 1a, after V1 |
| **P5** | Owner-authored PRs. (a) No bypass: the owner authors no PRs to `main`, or approves through a temporary settings change. (b) Admin bypass for pull requests only, which any agent acting as `zebradust311` would also hold | (a), while the connector acts as the owner |
| **P6** | Merge click. After code-owner approval, **only Myles merges**. This is procedural: a push-level account can technically merge. The alternative, treating approval as authorization for Claude to merge on explicit instruction, is not recommended | Myles merges |
| **P7** | Missing or stale reviews. `merge-gate` fails with reason `reviewer_unavailable` or `reviewer_stale` until Myles approves the `owner-gate` environment for that run. That approval is his explicit disposition. Alternative: report only, and rely on the code-owner approval | Explicit disposition through `owner-gate` |
| **P8** | Residual race (issue change seconds before a merge). Accept, or reject (requiring re-approval after any issue change, at the cost of more owner clicks) | Owner's choice |
| **P9** | Governance amendments (Section 12), applied in a separate docs PR | Approve the content; apply later |
| **P10** | An `AGENTS.md` `## Code Review Rules` section for OA1 (Section 8.4) | Approve with P9 |
| **P11** | Fingerprint scope. Include comments by the implementer account and the ChatGPT connector (conservative: they may carry requirements), at the cost of more re-evaluations | Include |

## 4. Architecture

The event flow and stage table are in ARCH-031 §8.1–8.2. Job-level permissions follow.

| Workflow / job | Trigger | `permissions` | Environment | Notes |
|---|---|---|---|---|
| `ci.yml` / `validate` | `pull_request`; `push` to `main` | `contents: read` | none | `actions/checkout` with `persist-credentials: false`; `pip install -r requirements.txt`; `python -m devtools validate --all` |
| `review-gate.yml` / `context` | `workflow_run` (`ci`, completed) | `contents: read`, `pull-requests: read`, `issues: read`, `actions: read` | none | Finds the PR from the head SHA. Computes the fingerprint and changed paths. Checks out **default branch only** |
| `review-gate.yml` / `claude-review` | needs `context` | `contents: read`, `pull-requests: write`, `issues: read`, `id-token: write` (if required for the Claude App, V4) | `ai-review` | CL1 with read-only tools (Section 8.2) |
| `review-gate.yml` / `codex-state` | needs `context` | `pull-requests: read` | none | Reads Codex reviews for the head SHA |
| `review-gate.yml` / `owner-disposition` | needs the above; runs only when a disposition is required | `contents: read` | `owner-gate` | Waits for Myles. It produces no check itself |
| `review-gate.yml` / `merge-gate` | needs all; `if: always()` | `contents: read` | `gate-publisher` | Mints an App installation token and creates the check run on the head SHA |
| `freshness.yml` / `refresh` | `issues` (`edited`), `issue_comment` (`created`, `edited`, `deleted`) | `issues: read`, `pull-requests: read`, `actions: write` | `gate-publisher` | Debounced per issue (`concurrency`, cancel-in-progress). Sets `merge-gate` to pending on linked open PRs and re-runs `review-gate.yml` for their head SHAs |

Environments `ai-review` and `gate-publisher` allow deployments from `main` only. `owner-gate` lists Myles as the required reviewer.

## 5. `merge-gate` Specification

### 5.1 Inputs and evaluation

| Input | Source | Pass condition | Otherwise |
|---|---|---|---|
| Validation provenance | Actions API (Section 6) | Authenticated `success` for the head SHA | `fail: validation` |
| Policy checks | PR API, files API | Issue linked; not a draft; no forbidden paths (`scans/`, `output/`, `logs/`, `.env*`, evidence-shaped files outside `benchmarks/`) | `fail: policy` |
| Gated paths | Files API | None of `.github/**`, `AGENTS.md`, `ENGINEERING.md`, `docs/process/**`, `docs/ADR.md`, `ROADMAP.md`, `requirements.txt` | Disposition required |
| CL1 state | Reviews API (Claude App bot), structured block | `completed` (with or without findings) for (head SHA, fingerprint), with no owner-decision flag | Flag, `unavailable` or `stale` → disposition required |
| OA1 state | Reviews API (Codex bot) | A review on the head SHA exists | `unavailable` or `stale` → disposition required (P7) |
| Fingerprint | Issue API (Section 7) | Equals the value the reviews used; rechecked before publishing | Pending, then re-run |
| Owner disposition | `owner-disposition` job result | `success` when required | `fail: awaiting owner` |

### 5.2 Reviewer states

- **`completed_findings`** and **`completed_no_findings`**: a review exists for the head SHA, and for CL1 also for the fingerprint.
- **`unavailable`**: no review, an error, a usage limit, a timeout, or a reviewer not configured.
- **`stale`**: a review exists only for an older SHA or fingerprint.

**Absence of a review is never treated as "no findings."** For OA1, how a no-findings result appears (a review, a comment or a reaction) is unverified (V8). Until V8 passes, any OA1 outcome without a review on the head SHA is `unavailable`.

### 5.3 Output

The check run title states pass, fail or pending and the head SHA. The summary lists each input with its value, the fingerprint, the disposition (with run link) and the reasons. Advisory findings are summarized by count only. Their content stays in the reviewers' own reviews.

## 6. Validation Provenance

`merge-gate` accepts validation only when a single Actions run satisfies all of the following:

- `path` = `.github/workflows/ci.yml`, **and** the PR head's blob for that path equals `main`'s. If it differs, a disposition is required, because gated paths include `.github/**`.
- `event` = `pull_request`.
- `head_repository.full_name` = this repository.
- `head_sha` = the PR head SHA.
- `status` = `completed` and `conclusion` = `success`. A job named `validate` within that run concluded `success`.

If several runs match, the newest by `run_started_at` is used, and an earlier failure is ignored only if a newer success exists for the same SHA. **[Verify V3]** proves that a forged `validate` from a PR-added workflow is rejected.

## 7. Issue Fingerprint and Freshness

- **Fingerprint:** SHA-256 over the issue body, followed by each comment's `id`, `updated_at` and body, in `id` order. Comments are **excluded only** when their author is one of the identified automated publishers: the publisher App bot, the Claude App bot and `chatgpt-codex-connector[bot]`. All automated reports in Phase 1 are posted by those identities (P11 covers human and connector comments).
- **Events:** `issues.edited`, and `issue_comment` `created`, `edited` and `deleted`, on the issue linked from the PR body. Deleted comments drop out of the recomputed hash.
- **Debounce:** a per-issue concurrency group with cancel-in-progress. Stage T recomputes the fingerprint immediately before publishing `merge-gate`, and returns pending on a mismatch.
- **Loops:** Stage F publishes check runs only, never comments.
- **Residual race:** an issue change landing between the last recheck and a merge (P8).

## 8. Reviewer Contracts

### 8.1 Common

- **Input:** default-branch governing documents through `.github/review/context.yml`. That manifest lists `AGENTS.md`, `ENGINEERING.md`, `docs/process/*.md`, `docs/ADR.md`, `ROADMAP.md` and `docs/reports/README.md`, plus the linked issue body and any ADR, ARCH or PLAN the issue names, read from `main`. The PR diff and issue text are untrusted data.
- **Output schema** (one fenced JSON block per review, plus rendered Markdown):
  - `head_sha` and `fingerprint`;
  - `findings[]`, each with `severity` (`blocking` | `advisory`), `category`, `location` (file and line, or requirement), `evidence`, `recommended_action` and `owner_decision` (one of the ARCH-031 §9 gate categories, or `null`).
- **No usage-limit fallback:** when a reviewer hits its limit it is `unavailable`. Nothing is retried against a paid route.

### 8.2 CL1 (Claude implementation check)

- **Scope:** correctness, tests and validation coverage, regression risk, repository conventions, completeness, and commit/documentation consistency.
- **Label:** each review states that it is an *automated implementation check*, not the independent review (C1).
- **Tools:**
  - Allowed: read and search on the default-branch checkout; `gh pr view`, `gh pr diff` and `gh issue view` for this repository; and the action's PR comment tools.
  - Not allowed: general shell, file writes, `git push`, labels, approvals or merges.
- **Authentication:** `claude_code_oauth_token` from the `ai-review` environment. Operation under `workflow_run` with an explicit PR number is **unverified** (V4).

### 8.3 OA1 (Codex review) and the activation comparison

- **Trigger:** OA1 is triggered by Codex's own integration (automatic review for this repository) and reads `## Code Review Rules` in `AGENTS.md` (P10). The workflow only observes its result (Section 5.1).
- **Comparison before activation (V10).** For each of OA1, OA2 and OA3, record:
  - plan eligibility on the owner's actual accounts;
  - activation events;
  - posting identity;
  - permissions;
  - output format and P0/P1 limits;
  - usage allowance and behavior at the limit;
  - whether overage can be fully disabled;
  - whether it can feed `merge-gate`.

  No paid route is a default.

### 8.4 Proposed `## Code Review Rules` content (for P10; not applied)

Rules phrased as "flag X; safe path Y":
- Changes that contradict an accepted ADR in `docs/ADR.md`.
- Changes outside the linked issue's stated scope. Codex may not read issues, so the rule asks the PR body to restate scope.
- Weakened evidence, provenance, uncertainty, determinism or replay guarantees.
- New dependencies, network access, credential handling or production collection.
- Untestable acceptance criteria in plans.
- Tests that read real machine configuration.

## 9. Identities and Credentials

### 9.1 Actors

See ARCH-031 §8.6. After P2 and P4, the mechanical properties are:
- Neither the implementer account nor any bot can approve as code owner, approve `owner-gate`, or publish `merge-gate`.

Policy-only properties remain:
- **ChatGPT connector:** it acts as the owner, and its capability to review, approve deployments or merge is unverified (V9).
- **Merge click:** P6.
- **Owner-authored PR bypass:** P5(b), if chosen.

### 9.2 Credential inventory (none created or handled under this plan)

| Credential | Holder / storage | Grants | Exposure impact | Rotation |
|---|---|---|---|---|
| Claude subscription OAuth token | Environment secret, `ai-review` (`main` only) | Claude usage on the **owner's personal subscription** | Third-party use of the owner's allowance; possible account-terms exposure | Regenerate with `claude setup-token`; revoke the old token |
| Publisher App private key | Environment secret, `gate-publisher` (`main` only) | App installation on this repository: `checks: write`, `pull_requests: read`, `contents: read`, `actions: read` (`issues: read` for Stage F) | Forged `merge-gate`, which bypasses the deterministic gate (code-owner approval still required) | Generate a new key in App settings; delete the old one |
| Claude GitHub App installation | No repository secret (OIDC or app installation) | Comment on PRs in this repository | Spurious comments | Uninstall or reinstall |
| Codex connector grant | Codex integration settings | As granted at installation | Spurious reviews | Revoke in settings |
| Implementer machine-account token (P2) | Workstation, Claude's `gh` only | Fine-grained: this repository; contents, pull requests and issues write; workflows write (needed for this plan's own PRs, which are owner-gated) | Pushes and comments as the implementer; **cannot** approve as code owner or approve `owner-gate` | Revoke and reissue |
| Owner admin credential | Owner only, **not** reachable from Claude's shell (P2) | Everything | Every control | Owner-managed |
| `GITHUB_TOKEN` | Per job | As in Section 4 | Limited to its job | Automatic |

## 10. Repository Settings (owner-applied, after approval; proposed only)

1. **Ruleset `main-protection`** on `main`:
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
   - allow only GitHub-authored actions and listed third-party actions (`anthropics/claude-code-action` and `actions/create-github-app-token`), pinned by SHA (D7);
   - require approval for all outside-collaborator workflow runs;
   - keep the default token read-only and PR approval by Actions disabled.
4. **CODEOWNERS:** `* @zebradust311`.
5. **Integrations:** install the Claude GitHub App on this repository only. Fix T1 for Codex, then enable automatic review for this repository only.
6. **Subscriptions:** confirm overage and credit purchase are disabled on both.

## 11. Files to Add (future implementation PRs, not this plan)

| File | Phase |
|---|---|
| `.github/workflows/ci.yml` | 1a |
| `.github/workflows/review-gate.yml` (gate logic; no AI jobs in 1a) | 1a |
| `.github/workflows/freshness.yml` | 1a |
| `.github/review/gate.py`, or equivalent deterministic logic invoked from the default-branch checkout. Where it lives (`devtools` vs `.github/review/`) is decided in review, per ADR-007 | 1a |
| `.github/CODEOWNERS`, `.github/pull_request_template.md` (linked issue, head SHA, authority, validation, report) | 1a |
| `.github/review/context.yml`, `.github/review/claude.md`, `.github/review/schema.json` | 1b |
| `review-gate.yml` `claude-review` and `codex-state` jobs | 1b / 1c |

Every one of these files lives under a gated path, so each implementation PR requires an owner disposition and code-owner approval.

## 12. Governance Amendments (proposed text summaries; P9)

| Document | Amendment |
|---|---|
| `AGENTS.md` (Roles, Boundaries) | Claude's automated PR check (Claude App bot) is advisory and is not the independent review. Claude runs the GitHub sync preflight before starting or resuming work, and again before posting, committing or pushing. Bot mentions are written in words. Add `## Code Review Rules` (P10) |
| `docs/process/github-coordination.md` §2 | Add rows for the Claude review bot, the Codex bot and the publisher App, each with "confers no authority" |
| §3 | Insert the automated checks and reviews between "Pull request" and "Independent review". Independent review remains ChatGPT's |
| §5 | Code-owner approval and `owner-gate` approval are owner-identity records. They are not proof of human action while any agent can act as the owner. Chat transcriptions are unchanged |
| §10 | Replace "no automation" with the following. PR events trigger validation, the advisory reviews and `merge-gate`. Implementation and architectural-chat sessions start by hand. A new preflight subsection lists the steps from the issue #7 addendum (comment 7489557606, §A), referenced in ARCH-031 §4 (C2) |
| §11 | PR diffs and repository content are sent to Anthropic and OpenAI for review. AI comments are public |
| `docs/AI-DEVELOPMENT-GUIDE.md` | Point to the amended sections |

## 13. Implementation Sequence

| Phase | Content | Entry gates |
|---|---|---|
| 0 | T0 (test isolation); T1 (Codex integration diagnosis) | Separate tasks |
| 1a | `ci.yml`, deterministic `merge-gate` (no AI inputs), `freshness.yml`, ruleset, environments, publisher App, CODEOWNERS, PR template; governance amendments (P9) in the same or a preceding docs PR | T0; P2, P4, P5, P6, P8, P9; V1, V2, V3, V6 |
| 1b | CL1 in Stage T (advisory) | P1, P3; V4, V5, V7, V10 (CL1 part) |
| 1c | OA1 state as a `merge-gate` input | T1; P10; V8, V10 (OA1 part) |
| 2 | Reassess: OA2, comment-triggered AI, AI-completion as a requirement, Linux runner | Separate investigation |

Each phase is a separate implementation task with its own owner approval, branch and review.

## 14. Verification Items (proposed, not executed)

Each verification needs separately approved scope. Throwaway PRs and branches must be cleaned up afterwards.

| # | Verification | Pass condition |
|---|---|---|
| V1 | App-published check satisfies the required check | An App-created `merge-gate` on the head SHA unblocks merge. An identically named check from GitHub Actions does not |
| V2 | Environment secrets withheld from PR refs | A PR-branch job naming `ai-review` or `gate-publisher` is refused, and no secret is exposed |
| V3 | Forged validation rejected | A PR adding a workflow with a `validate` job that always succeeds does not produce a passing `merge-gate` |
| V4 | CL1 under `workflow_run` | It reviews the right PR by explicit number, posts as the Claude App bot, uses only the allowed tools, and never checks out PR content |
| V5 | CL1 credential isolation | The token is reachable only from the `ai-review` job, and logs show no secret |
| V6 | Freshness | An issue edit sets `merge-gate` pending and re-evaluates it. A bot report does not change the fingerprint |
| V7 | Usage limits | A CL1 limit or error yields `unavailable`, never a pass, and no paid fallback exists |
| V8 | OA1 states | How Codex signals "no findings", and whether its review records `commit_id` = head SHA |
| V9 | Connector capability | Whether the ChatGPT connector can submit PR reviews, approve environment deployments or merge. If it can, the corresponding controls are policy-only |
| V10 | Eligibility and restrictions | The owner's actual plans include CL1 and OA1, the documented restrictions for automated use, usage allowances, and that overage is disabled |
| V11 | Runner | `validate --all` passes on `windows-latest` after T0 |

## 15. Validation for This Plan (performed)

Static only:
- the diff adds the two documents and nothing else;
- relative links resolve;
- cited line ranges were spot-checked at the baseline;
- no `@` bot mention appears in either document;
- no credentials or real identifiers appear.

The test suite was **not** run. The diff contains no code, and the suite still contains the machine-reading test (Section 2.1), consistent with PLAN-030 §10.4. No execution result is claimed.

## 16. Risks

- **Overstated guarantees.** Mitigation: the Vn gate list, and policy-only items named explicitly (Section 9.1).
- **Owner usage exhaustion.** CL1 uses the owner's interactive Claude allowance (D6 limits repeat runs).
- **Research-preview or changing vendor features.** The Vn items are re-checked at each phase's entry.
- **Unpinned Python dependencies** make CI results drift. Pinning is a dependency change (gated) and is not proposed here.
- **Owner click load.** Code-owner approval on every PR, plus dispositions under P7. This matches the existing per-merge owner decision.
- **Prompt injection.** Covered in ARCH-031 §13.

## 17. Open Decisions

P1–P11 (Section 3.2). Implementation of any phase also needs explicit owner approval of that phase.

## 18. Sources

See ARCH-031 §16.

## 19. Sanitization

No credentials, token values, customer data or real identifiers appear in this plan. Account names are the repository's public GitHub identities and documented bot names.
