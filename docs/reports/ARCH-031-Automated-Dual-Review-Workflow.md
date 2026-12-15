# ARCH-031 — Automated Dual-Review GitHub Workflow

# Status

Investigation Complete

Implementation: Not Started. Not authorized by this report.

Production Code Modified: No

ADR Required: No. This investigation concerns engineering process (how changes are reviewed, gated and integrated), not NetworkMapper's product architecture. Every ADR in `docs/ADR.md` (ADR-001 to ADR-013) records a decision about the running system. ARCH-001A established that process guidance belongs in `ENGINEERING.md`, `docs/AI-DEVELOPMENT-GUIDE.md` and `docs/process/`, not in an ADR (`docs/reports/ARCH-001A-Engineering-Workflow-Investigation.md:9`). The recommended design does change committed governance documents. Those changes are proposed in PLAN-031 for owner approval (Section 15).

Recommended Next Sprint:
PLAN-031 – Automated Dual-Review GitHub Workflow, Phase 1 (PR review automation), subject to the owner decisions in Section 12.

Coordination: GitHub issue #7. The investigation was reported and revised as issue comments (Section 11). This report consolidates their final, reviewed state.

Revision 2 (2026-12-09): corrected in response to the independent review of PR #8 at `3f237fe` (PR #8, comment 7556709005).
- **R1:** validation is executed by a `main`-defined workflow, so PR-modified workflow files are never a source of results. The contradictory blob-equality rule is removed.
- **R2:** the gate is invalidated at the start of every context change, and results are bound to a context identity.
- **R3:** a deterministic screen runs before Claude receives PR content. The push and Codex disclosure boundaries are stated.

These corrections change Sections 1, 8.1–8.5, 10, 11, 13 and 14. The detailed design is in PLAN-031 Revision 2.

Baseline: `main` @ `91eb3b01377942fa55e7374b68cdda494e2f5ef4`. All file and line references are to that commit.

Live repository settings were read through the GitHub API on 2026-12-07 with the owner account's credential. External documentation was read on 2026-12-07.

**Labels used throughout:**
- **[Repo]**: read directly from the repository at the baseline.
- **[Live]**: read from live GitHub settings on 2026-12-07. This is Claude-reported; the reviewer could not independently inspect private settings (Section 11).
- **[Official]**: stated by official GitHub, Anthropic or OpenAI documentation, cited in Section 16. Documented, **not verified on this repository**.
- **[Owner]**: a statement or constraint from Myles, with its provenance.
- **[Proposal]**: a recommendation of this report. Not accepted until reviewed and approved.
- **[Q]**: an open question.

**Collection statement.** No production scan, network probe or customer data was involved. One local read of the workstation's real network configuration did occur. On 2026-12-07, before the gap in Section 3.3 was identified, Claude ran `python -m devtools validate --all` (882/882 passed, Claude-reported). That suite includes `tests/test_identity_pipeline.py`, which does not patch `detect_local_subnet`, so the run performed the real UDP route lookup and PowerShell `Get-NetIPAddress` query. This is the same effect ARCH-030 recorded (`docs/reports/ARCH-030-Portable-Network-Evidence-Without-SNMP.md:31`). The detected address went only into the test's discarded in-memory stdout buffer. It was not printed, stored or transmitted. The suite was not run again for this report.

---

## 1. Executive Summary

- **[Live] Nothing is automated today.** The repository has no workflows, no branch protection, no rulesets, no CODEOWNERS, no PR template, no environments and no secrets. `main` is unprotected. The repository is **public**.
- **[Live] One GitHub identity does everything.** Myles, Claude's local `gh`, and ChatGPT's GitHub connector all act as `zebradust311`, the sole collaborator, with admin rights. GitHub therefore cannot tell a ChatGPT comment from a Myles comment. It cannot require an owner review on PRs the owner's account authored. And it cannot enforce any boundary against the implementer, whose credential has admin rights.
- **[Repo] The request conflicts with three committed rules:** Claude must not review its own work (C1); no automation is provided (C2); and owner approval is recorded as a link to Myles's own comment (C3). An issue cannot override committed documents. The conflicts are resolved only by owner-approved amendments, which PLAN-031 proposes (Section 4).
- **[Owner] Two constraints shape the design.**
  - **No additional paid AI APIs.** Myles said "I'm not trying to pay for more APIs" (transcribed by ChatGPT, 2026-12-07).
  - **Supervised VS Code implementation.** Myles said "VS code will be done in my presence" (transcribed by Claude, 2026-12-07).
- **[Proposal] Recommended architecture**, Phase 1 = **PR review automation** (Section 8):
  1. **One `main`-defined workflow** (`pull_request_target`, `workflow_dispatch`, `workflow_run`) does all of the following:
     - invalidates `merge-gate` at the start of every context change;
     - screens content before any AI sees it;
     - runs validation on the PR head in a job with no secrets, no OIDC and no cache;
     - runs the AI reviews;
     - computes one final **`merge-gate`** check, bound to the evaluated context.
  2. **Validation is authenticated by the workflow's definition.** PR-modified workflow files never run.
  3. **Check publisher:** a dedicated GitHub App, whose private key is reachable only from `main`, publishes `merge-gate` on the PR head SHA.
  4. **Ruleset:** requires `merge-gate` from that App, plus **code-owner approval** of the latest push on every PR.
  5. **Reviewers:** Claude reviews through `claude-code-action` with Myles's subscription token, posting as the Claude GitHub App bot. Codex reviews through its built-in automatic code review, posting as `chatgpt-codex-connector[bot]`. Both are advisory.
- **[Proposal] Guarantees are stated narrowly.** What is mechanical depends on separating the implementer's GitHub identity from the owner's (Section 8.6). A required approval proves that **the `zebradust311` identity** approved, never that a human pressed the button. ChatGPT's connector also acts as that identity.
- **[Proposal] Remaining gaps without new charges** (Section 10):
  - Reviews are not guaranteed on every PR, because both reviewers draw on capped subscription allowances.
  - No machine-readable AI verdict is available.
  - Codex reports only P0/P1 issues.
  - The architectural chat's issue and PLAN reviews remain manual.

## 2. Duplicate-Work Check

| Prior work | What it settled | Bearing on this task |
|---|---|---|
| DOC-GITHUB-COORDINATION (issue #1) | GitHub issues and PRs as the coordination record; manual activation "by design" (`docs/reports/DOC-GITHUB-COORDINATION-GitHub-Engineering-Coordination.md:62`) | This task reverses the activation decision for review only (C2) |
| ARCH-001A | Process guidance is not ADR material | Applied: no ADR (Status) |
| ADR-007 | `python -m devtools` is the canonical automation entry point (`docs/ADR.md:154`) | CI validation calls `python -m devtools validate --all`, not a parallel runner |
| `ENGINEERING.md:442-453` | A future `devtools` "Review Package" for architecture review | Not built here. It is a natural later context source for reviewers (Section 8.4) |
| ARCH-030 §7.5 | `tests/test_identity_pipeline.py` reads real machine configuration | A prerequisite for CI (Section 3.3) |

No existing report or plan covers CI, branch protection or automated review.

## 3. Current State

### 3.1 Repository [Repo]

| Area | Finding |
|---|---|
| `.github/` | `ISSUE_TEMPLATE/engineering-task.md` (authority fields, permission gates, "no self-approval or merge") and `copilot-instructions.md`. No workflows, no PR template, no CODEOWNERS |
| Validation | `python -m devtools validate --all` returns non-zero on failure (`devtools/__main__.py:27`, `:65`). Dependencies: `python-nmap` and `pysnmp`, unpinned (`requirements.txt`) |
| Generated artifacts | `test_results.txt`, `review.diff` and `review.patch` are tracked, although `.gitignore:46-47` lists test output. Their contents were not audited here [Q] |

### 3.2 Live settings [Live]

| Setting | Value |
|---|---|
| Visibility | Public |
| Collaborators | `zebradust311` only (admin) |
| Branch protection / rulesets | None / 0 |
| Actions | Enabled. All actions allowed. SHA pinning not required. Default token read-only. Actions may not approve PRs |
| Environments / secrets | 0 / 0 |
| Security | Secret scanning and push protection enabled. Dependabot security updates disabled |
| Local credential used by Claude | `zebradust311`, scopes `repo`, `workflow`, `gist` and `read:org`, admin on this repository |
| Practice | PRs #2, #4 and #6 were authored by `zebradust311`. PR #6 has 0 formal reviews; ChatGPT's reviews are issue comments posted as `zebradust311` |

### 3.3 Test isolation prerequisite [Repo]

`tests/test_identity_pipeline.py:134-153` runs `Application().run()` with `sys.argv` set to `["networkmapper"]`. There is no `--subnet`, and `detect_local_subnet` is not patched. `networkmapper/application.py:94-110` therefore calls the real detector: a UDP socket `connect` (`networkmapper/discovery/local_subnet.py:20-21`, `:68`) and a `powershell.exe` subprocess (`:105`).

What follows is inferred from the code, **not run**:
- **Linux runner:** `powershell.exe` is absent. The resulting `OSError` makes detection return `None`, and the application raises `SystemExit(2)`. That escapes the test's `except Exception`, so the test errors.
- **Windows runner:** the result depends on the runner's interfaces.

**CI validation must not start until this test is isolated.** That is a separate, narrowly scoped task (PLAN-031 §2).

## 4. Conflicts With Committed Documents [Repo]

| # | Committed rule | Request | Resolution proposed |
|---|---|---|---|
| C1 | "Claude never reviews or accepts its own work" (`AGENTS.md:19`). "Claude's self-checks … are not the independent review" (`docs/process/github-coordination.md:25`) | Claude as "Implementation Reviewer" | The CI Claude review is an **advisory automated implementation check**. It is not the independent review. ChatGPT remains the independent reviewer of record. Amend AGENTS.md and §2 |
| C2 | "No monitoring, watcher, bot or automation is provided. Each session starts by hand" (`github-coordination.md:137`) | Event-triggered review | Rewrite §10: PR events trigger checks and reviews. Implementation and architectural-chat sessions still start by hand, with the GitHub sync preflight |
| C3 | An owner approval carries "a permalink to Myles's own GitHub comment or review" (`github-coordination.md:84`) | Automated gating and approval | Comment-based approval stays procedural, because the connector also posts as the owner. Code-owner approval and environment approval are owner-identity records, never proof of human action (Section 8.6) |

**Consistent with the request:** a bot comment, label or checkbox confers no authority (`github-coordination.md:87`). The separate authorities (§6), the never-merge rule and the public-information hygiene rules (§11) all fit an advisory-AI design.

## 5. Requirements and Constraints

From issue #7 and its clarifications:
- PR checks run on `opened`, `synchronize`, `reopened` and `ready_for_review`, against the current head commit.
- Findings go to the PR and carry severity, location or requirement, evidence and recommended action, with blocking findings separated from advisory ones.
- New commits invalidate stale results.
- Deterministic checks block the merge. AI is never the sole authority.
- Owner gates cover scope expansion, ADR conflicts, new dependencies or services, network or production access, credentials, destructive or repository actions, protected-branch or release actions, and weakened evidence, replay, provenance or security guarantees.
- Claude remains the VS Code implementer and checks GitHub before working (clarification, 2026-12-07).

**[Owner] constraints:**
- No additional paid AI APIs, billing accounts, purchased credits or subscriptions (`issue #7`, comment 7498019895).
- VS Code implementation is always supervised (`issue #7`, comment 7498478453).

## 6. What GitHub Can and Cannot Enforce

### 6.1 Mechanical controls [Official]

- **Rulesets** can require a pull request, require named checks from a **specific source app** (the `integration_id` of a required-check rule), require code-owner review, dismiss stale approvals, require approval of the most recent push, block force-push and deletion, and list bypass actors.
- **PR authors cannot approve their own PRs.**
- **Fork PRs:** `pull_request` runs from forks receive no secrets.
- **Environment secrets** are released only to jobs whose ref passes the environment's deployment-branch policy. **Required reviewers** pause a job until a listed reviewer approves that run.
- **Check runs** can be created only by GitHub Apps. A user token cannot create one.
- A **job skipped by `if:`** reports success, and a required check does not distinguish workflows or events. Both are pitfalls, not controls (Section 11, R1 and R2b).

### 6.2 Trust boundary findings

- **Same-repository branches.** A `pull_request` run from a branch in this repository uses that branch's workflow files **and receives repository secrets**. Loading prompts from `main` does not protect a secret that a PR-modified workflow can read (R2).
- **Forgeable check names.** A PR-modified workflow can publish a job or check with any name, under the GitHub Actions app. A required check named `validate` or `merge-gate` from "GitHub Actions" is therefore forgeable (R2b).
- **Label triggers.** A label applied with `GITHUB_TOKEN` starts no workflow, so a label cannot reliably trigger enforcement (R1).
- **Merge rights.** On a personal-account repository a collaborator has push-level access and can merge whenever the rules pass. A separate account alone removes no merge right (R3b).

### 6.3 Policy-only controls

These remain policy-only while their condition holds:
- Any boundary against an agent holding the owner's admin credential, or able to use it. That includes a token left in the same OS keyring as Claude's shell.
- Any approval or comment by an identity an agent can also act as. ChatGPT's connector acts as `zebradust311`.
- The rule that the implementer does not press merge after an owner approval (Section 8.7).

## 7. Reviewer Activation Options

### 7.1 Excluded by the no-paid-API constraint

| Option | Reason |
|---|---|
| Actions job with an `ANTHROPIC_API_KEY` | API billing |
| `openai/codex-action` or any OpenAI API job | [Official] documented only with `openai-api-key`. No ChatGPT sign-in path is documented |
| Anthropic's managed Code Review product | Plan and billing terms not documented in the pages read. Excluded unless confirmed included |
| Subscription overage (Anthropic usage credits, OpenAI purchased credits) | Incremental charges. They stay off, and a reviewer at its limit is **unavailable** |

### 7.2 Claude (implementation review)

| Option | Facts [Official] | Assessment |
|---|---|---|
| **CL1. `claude-code-action` with `CLAUDE_CODE_OAUTH_TOKEN`** | "runs use your Claude subscription instead of API billing". Pro, Max, Ultra, Team and Enterprise plans. Generated by `claude setup-token`, and "tied to the subscription of the person who ran" it. Without a `github_token` input it "authenticates as the Claude GitHub App". It documents a review workflow on `opened`, `synchronize`, `ready_for_review` and `reopened`. On public repositories, fork PRs get no secrets | **Recommended.** It posts under its own bot identity and needs no API billing |
| CL2. Claude Code cloud scheduled tasks with GitHub triggers | They "draw down subscription usage". Pull-request and issue triggers exist, but no issue-comment trigger. Runs unattended in the cloud. Actions taken "appear as you". Full sessions that run shell commands, start in auto mode and push `claude/` branches. GitHub event caps are unpublished, and events beyond them are dropped. Research preview | **Not recommended.** It posts as the owner (worsening C3) and has far more capability than a reviewer needs |

### 7.3 ChatGPT (architectural review)

| Option | Facts [Official] | Assessment |
|---|---|---|
| **OA1. Codex automatic code review** | Listed as included with Plus ("automatic code review"). Reviews every PR when enabled, or on request by mention. Follows `AGENTS.md` sections titled `## Code Review Rules`. Posts "a standard GitHub code review" as `chatgpt-codex-connector`. "Flags only P0 and P1 issues". Has its own code-review usage allowance; more credits can be purchased | **Recommended**, once the existing repository integration works. It is currently blocked: three replies on issue #7 asked for an environment to be created, although the owner had configured one. Do not create a duplicate environment as a presumed fix |
| OA2. ChatGPT event-triggered scheduled tasks | Triggers on pull-request activity (reviews, comments, commit updates, merges). "Eligible plans" are not named. Posting ability, identity and limits are not documented in the pages read | **Candidate.** Must be verified in the product before it is relied on |
| OA3. ChatGPT connector, manual | Works today. Posts as `zebradust311` | Fallback, and the channel for issue and PLAN reviews |

**[Proposal] Coverage note.** Native Codex PR review does not replace the architectural chat's reviews of issues and PLANs. Those remain manual (OA3), or depend on OA2 if it is verified. Phase 1 must not be described as complete automated coordination.

## 8. Recommended Architecture [Proposal]

### 8.1 Event flow

```text
PR opened / synchronize / reopened / ready_for_review / converted_to_draft / edited
Issue edited, comment created/edited/deleted  ──(freshness.yml → workflow_dispatch)──┐
Review submitted  ──(review-relay → workflow_run, Phase 1c)──────────────────────────┤
        │                                                                            │
        ▼                                                                            ▼
review-gate.yml   (pull_request_target / workflow_dispatch / workflow_run: ALL main-defined)
   1. invalidate ── compute context identity; publish merge-gate PENDING (publisher App)
   2. screen ────── deterministic content and eligibility checks (no PR code, API data)
   3. validate ──── checkout PR head; python -m devtools validate --all
                    (no environment, no secrets, no OIDC, read-only token, no cache)
   4. CL1 ───────── only if screen passed; review comment (Claude App bot)
   5. codex-state ─ read OA1 review (Codex bot, triggered by its own integration)
   6. owner-disposition (owner-gate environment, when required; bound to context)
   7. merge-gate ── final context recheck + ordering guard; publish result (publisher App)
        │
        ▼
Ruleset: merge-gate from publisher App  +  code-owner approval of latest push
        │
        ▼
Myles: approval, explicit dispositions, merge
```

### 8.2 Trust boundary

- **One workflow defined on `main`.** All trusted evaluation, including validation, runs in `review-gate.yml`, triggered only by events that execute the **default-branch definition**. A PR therefore cannot change what runs, remove a trigger, or forge a job result.
- **PR code runs in exactly one job, `validate`.** That job names no environment, so no environment secret is released to it. It has a read-only token and no OIDC, and it uses no Actions cache.
- **Secrets:** the repository holds no repository-level secrets. The Claude subscription token and the publisher App key are environment secrets restricted to `main`, released only to the jobs that name those environments.
- **No cache restores:** no workflow restores an Actions cache, so cache entries written from the base-branch context cannot poison later runs.
- **Forks:** every job after `invalidate` is skipped for fork PRs, because `pull_request_target` would otherwise run base-context jobs for them.

Revision 1 kept validation in a PR-defined `pull_request` stage to avoid base-context caches. The PR #8 review showed that this makes the validation result unauthenticated (R1), and that PR-defined triggers can be removed by the PR itself (R2). Revision 2 accepts the `pull_request_target` hazard **only** under the boundary rules above, each of which is a PLAN-031 verification item (V2, V17).

### 8.3 `merge-gate`

`merge-gate` is published only by the publisher App, on the PR head SHA. It is set pending at the start of every run and finalized at the end. It fails unless all of the following hold:

- **Validation:** the same run's `validate` job concluded `success`. An owner disposition never substitutes for this.
- **Screen:** the same run's `screen` job passed. When it fails, CL1 is withheld.
- **Owner disposition:** obtained through the `owner-gate` environment, bound to the run's context identity, whenever one is required. That is the case when trust-root paths change (workflows, review configuration, gate logic, `CODEOWNERS`), which approves the enforcement change rather than authenticating validation; when other gated paths change (`AGENTS.md`, `ENGINEERING.md`, `docs/process/**`, `docs/ADR.md`, `ROADMAP.md`, `requirements.txt`); when CL1 raises an owner-decision flag; or when a reviewer is unavailable or stale.
- **Context:** live context identity equals the run's at the final recheck, and no newer run exists.

Bootstrap of the first installation, and later changes to the trust root, follow owner-approved procedures (PLAN-031 §6.1–6.2).

### 8.4 Reviewer context

- **Rules come from the base.** CL1 reads governing documents from a checkout of the **default branch**, through a versioned context manifest that never includes the unaudited tracked artifacts. It also reads the linked issue, any ADR, ARCH or PLAN the issue names, and the **screened** PR diff. PR and issue text are untrusted data.
- **CL1 output format.** One schema: severity (blocking or advisory), category, location or requirement, evidence, recommended action, and an owner-decision flag.
- **Codex.** OA1 follows `## Code Review Rules` in `AGENTS.md` and uses its native format, which is not bound by the CL1 schema. It is triggered by its own integration, not by this workflow, and **receives content this workflow has not screened**.

### 8.5 Freshness and context binding

- **Context identity.** A hash of the PR's number, head SHA, base ref, title, body and draft state; the single linked issue and its fingerprint; and the `main` revision that supplied definitions and governing documents.
  - The fingerprint covers the issue body and the current text of every comment **except** those authored by identified automated publishers (the publisher App, the Claude App bot, the Codex bot).
  - Cached CL1 reviews and owner dispositions are valid only for the context they were produced in.
- **Invalidation at the start.** Every context change starts a run whose first job sets `merge-gate` pending for the new context. That includes a new commit, a PR edit such as relinking a different issue, an issue change, and a submitted review.
- **Ordering.** Before publishing, `merge-gate` recomputes the context and aborts if it changed or if a newer run exists. An older run therefore cannot restore success.
- **Residual windows:** between a context change and its invalidation job starting, and between the final recheck and the write (seconds). Accepting or rejecting them is **Myles's decision** (Section 12).

### 8.6 Identities

| Actor | Today | Proposed | Must not be able to | Status |
|---|---|---|---|---|
| Myles | `zebradust311` (admin) | Unchanged | n/a | n/a |
| Claude, VS Code implementer | `zebradust311` (admin token in local `gh`) | Separate push-level account; the owner's token removed from Claude's reach | Approve as code owner, approve `owner-gate`, edit rulesets, environments or secrets | Mechanical **only** once both conditions hold |
| Claude review (CL1) | n/a | Claude GitHub App bot | Push, merge, approve | Mechanical (scoped installation and job token) |
| Codex review (OA1) | `chatgpt-codex-connector[bot]` | Unchanged | Same as CL1 | Mechanical, within the app's grant |
| Publisher App | n/a | Dedicated App, this repository only | Approve PRs or environments | Mechanical (environment approval requires a listed human reviewer) |
| ChatGPT connector | Acts as `zebradust311` | Unchanged | Anything owner-only | **Policy only.** Whether it can submit reviews, approve deployments or merge is unverified [Q] |

### 8.7 Merge authority

- **The approval.** Code-owner approval of the latest push (`CODEOWNERS`: `* @zebradust311`) is required on every PR. A PR authored by the separate implementer account cannot merge without it. This matches the existing rule that every integration is a Myles decision (`github-coordination.md` §6).
- **The merge click.** After the approval, the merge button remains available to any push-level account. "Myles performs the merge" is procedural.
- **Owner-authored PRs.** These cannot be self-approved. Whether to allow an admin bypass for them is an owner decision, and it would extend to any agent acting as the owner.

### 8.8 Loop prevention

- Comments made with `GITHUB_TOKEN` do not trigger workflows. Comments from the ChatGPT connector do, because they are posted as the owner.
- Mention-triggered bots also react to their name inside code formatting. On issue #7, Codex replied to two Claude comments that named it inside backticks.
- Phase 1 therefore omits comment-triggered AI entirely. `freshness.yml` is deterministic and only dispatches `main`-defined runs. `review-gate.yml` publishes check runs, and only the CL1 job comments. Agents write bot mentions in words, never in `@` form.

## 9. Owner Permission Gates

| Gate | Detection | Enforcement |
|---|---|---|
| Scope expansion | AI reviewers (diff vs. issue scope) | Owner-decision flag → `owner-gate` disposition |
| ADR or architecture conflict | AI reviewers; `docs/ADR.md` path | `owner-gate` |
| New dependency or service | `requirements.txt`, `.github/**`; AI flag | `owner-gate` |
| Network access or production collection | AI flag | `owner-gate`. CI never runs discovery |
| Credentials or secrets | Push protection; policy checks; AI flag | Fail or `owner-gate` |
| Destructive or repository actions | Ruleset (no force-push or deletion) | Mechanical |
| Protected branch, release or deploy | Ruleset; no release workflow exists | Mechanical for branch rules. Merge stays an owner decision |
| Weakened evidence, replay, provenance or security | AI flag; gated paths | `owner-gate` |

Every merge also requires code-owner approval (Section 8.7).

## 10. Gaps Without New Charges

1. **No guaranteed review.** Both reviewers draw on capped subscription allowances with overage off. A missing review is reported as **unavailable** (never as "no findings") and requires an explicit owner disposition.
2. **No machine-readable AI verdict.** Neither subscription path documents publishing a check or status. AI output is review comments. Only `merge-gate` is required.
3. **Architectural coverage.** OA1 reports P0/P1 only and does not read issues. Issue and PLAN reviews remain manual (OA3) unless OA2 is verified.
4. **Owner's usage allowance.** CL1 uses the owner's interactive Claude allowance, the same one VS Code sessions use.
5. **No pre-screening for Codex.** The native integration receives content outside this workflow. Only CL1's input is screened.

**Not a gap:** unattended local implementation. VS Code work is supervised [Owner].

## 11. Review History

| Revision (issue #7 comment) | Reviewer findings addressed |
|---|---|
| Report, 7489401339; addendum, 7489557606 | Initial findings. The addendum covers the bidirectional clarification (7489366357), which was posted before the report but missed by Claude because Claude did not re-read the issue |
| Revision 1, 7492291118 | ChatGPT 7491727461. **R1:** the label-driven gate could be skipped → always-running gate. **R2:** same-repository secret exposure → stage separation. **R3:** identity alone does not establish provenance. **R4:** test-isolation claim retracted |
| Revision 2, 7496676345 | ChatGPT 7492499606. **R2b:** forgeable gate source → publisher App. **R3b:** push access can merge → code-owner approval |
| Revision 3, 7498276323 | Owner constraint 7498019895 (no paid APIs) → CL1 and OA1 |
| Owner statement, 7498478453 | Supervised VS Code. Comment-triggered automation removed from Phase 1 |
| ChatGPT 7497076635 and 7498734049 | No blocking objection to a docs-only report and PLAN. Conditions carried into PLAN-031 |
| ARCH-031 / PLAN-031 Revision 2 (PR #8) | ChatGPT, PR #8 comment 7556709005, at `3f237fe`. **R1:** contradictory trust rule for workflow changes → `main`-defined validation, plus bootstrap and trust-root procedures. **R2:** stale same-SHA success → start-of-run invalidation, context binding and an ordering guard. **R3:** screening came after AI disclosure → screen before CL1, with the push and Codex boundaries stated |

## 12. Open Decisions

These are carried into PLAN-031 as owner proposals:
- **Reviewer activation:** CL1 and OA1 provisionally; OA2 to be evaluated; OA3 as fallback.
- **Identity:** a separate implementer account, and removal of the owner's token from Claude's reach.
- **Credentials and usage:** existing subscriptions only, overage off.
- **Bypass:** whether owner-authored PRs get an admin bypass.
- **Merge click:** who performs the merge after approval.
- **Missing reviews:** the owner's disposition when a review is missing.
- **Residual windows:** acceptance or rejection of the asynchronous invalidation and publication windows (Section 8.5).
- **Bootstrap and trust-root changes:** the procedures for first installation and for changes to enforcement itself.
- **Governance amendments:** C1, C2 and C3, and the GitHub sync preflight.
- **Codex rules:** an `AGENTS.md` `## Code Review Rules` section.

Confirming plan eligibility and documented restrictions for CL1 and OA1 is a **verification item** for PLAN-031, not a separate owner gate.

## 13. Risks

- **Prompt injection.** PR diffs and issue text reach models that can comment. Mitigations: minimal tokens, no merge or approval capability, rules from `main`, and a structured output schema.
- **Public disclosure.** Pushed content is public before any check runs. Reviews are public. CL1 receives only screened diffs. Codex receives PR and repository content through its own integration, **unscreened**. Push protection's secret scanning runs before content reaches GitHub. The tracked generated artifacts are unaudited [Q], so their audit precedes enabling Codex (PLAN-031 T2). The merge gate prevents integration, not disclosure.
- **`pull_request_target` hazard.** PR code runs in a base-branch context. This is acceptable only under the Section 8.2 boundary rules (no secrets, OIDC or cache in the PR-code job; no cache restores anywhere; forks excluded), each to be verified.
- **Personal token.** The subscription token is a credential to the owner's personal account and could be misused if exposed. Mitigation: a `main`-only environment.
- **Usage and reliability.** Allowances, research-preview features, unpublished caps, and a reported OAuth failure after a plan change (`anthropics/claude-code-action#1281`).
- **Unpinned dependencies.** CI installs current releases of `python-nmap` and `pysnmp`, which can change results between runs.
- **False authority.** Bot comments or labels could be read as approval. `github-coordination.md` §5 already denies them authority.

## 14. Assumptions

- **[Official], unverified here:** that rulesets enforce an `integration_id` on required checks for this user-owned repository; that an App-created check on the head SHA satisfies the rule; that environment secrets are released only to jobs naming the environment from a permitted ref; that a `workflow_dispatch` sent with `GITHUB_TOKEN` creates a run; and that `claude-code-action` operates with an explicit PR number under `pull_request_target` or `workflow_dispatch`. Each is a PLAN-031 verification item.
- **Ruleset "required workflows"** is believed to be available to organization rulesets only, and so to this user-owned repository not at all [Q].
- **GitHub-hosted runner minutes** for public repositories are assumed free of charge [Q].

## 15. ADR Considerations

No ADR is required (Status). The design changes process documents (`AGENTS.md`, `docs/process/github-coordination.md`, `docs/AI-DEVELOPMENT-GUIDE.md`). Under the repository's documentation rules, those changes are governed by owner approval of PLAN-031 and a later docs PR, not by an ADR.

## 16. Sources

- GitHub: [rules API](https://docs.github.com/en/rest/repos/rules); [available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets); [troubleshooting rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/troubleshooting-rules); [troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks); [approving a PR with required reviews](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews); [triggering a workflow](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow); [status checks](https://docs.github.com/en/pull-requests/reference/status-checks); [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use); [repository roles](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization).
- Anthropic: [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions); [Claude Code scheduled tasks](https://code.claude.com/docs/en/routines); [claude-code-action#1281](https://github.com/anthropics/claude-code-action/issues/1281).
- OpenAI: [Codex pricing](https://learn.chatgpt.com/docs/pricing); [Codex GitHub code reviews](https://learn.chatgpt.com/use-cases/github-code-reviews); [Codex GitHub integration](https://learn.chatgpt.com/docs/third-party/github); [Codex GitHub Action](https://learn.chatgpt.com/codex/github-action); [ChatGPT scheduled tasks](https://learn.chatgpt.com/docs/automations) (GitHub-trigger section read only partially).

## 17. Sanitization

This report contains no credentials, token values, customer names, hostnames, addresses or other real identifiers. Account names are the repository's public GitHub identities and the documented bot names. No secret values were read.
