# GitHub Coordination

This is the canonical convention for coordinating NetworkMapper engineering work through GitHub issues and pull requests. It replaces manual copying of routine instructions and status between the architectural chat and the coding assistant. It does not replace the sprint lifecycle, stop conditions, validation workflow or reporting requirements in this handbook; it says where those activities are recorded.

## 1. What Lives Where

| Location | Carries | Authority |
|---|---|---|
| **Issue** | Requirements, scope, authority statement, progress, blockers, permission requests, decisions | Defines one approved task. Cannot override committed documents. |
| **Pull request** | Published changes, exact head SHA, review discussion | A review artifact. Not acceptance. |
| **Repository** (`main`) | Accepted ADRs, approved plans, `ENGINEERING.md`, this handbook, reports | Authoritative. |

An issue cannot silently override an accepted ADR, an approved plan or committed documentation. If an issue conflicts with them, that is a stop condition (see [stop-conditions.md](stop-conditions.md)). Report the conflict on the issue and wait for a decision. Draft investigations under `docs/development/` are not adopted policy. Referencing one from an issue does not adopt it.

## 2. Roles

These map onto [role-definitions.md](role-definitions.md):

| Participant | Role(s) | Responsibilities |
|---|---|---|
| **Myles** | Owner / Human Architect | Final authority for architecture, scope, acceptance and integration into `main`. Approves tasks and grants commit, push and merge authority. |
| **ChatGPT** | Architectural advisor, project manager, requirement author, AI Reviewer | Drafts issues, manages tasks, advises, and independently reviews published changes. Does not approve its own requirements on Myles's behalf. |
| **Claude** | AI Investigator / AI Implementer | Investigates, implements, validates and reports within an approved issue's scope. Does not review or accept its own work. |

Implementation and independent review stay distinct. Claude's self-checks (scope, diff, validation) are part of implementation. They are not the independent review.

## 3. Workflow

```
Approved issue
    │
    ▼
Investigation              (Claude; post findings or contradictions to the issue)
    │
    ▼
Scoped implementation      (Claude; local validation)
    │
    ▼
Task-branch commit/push    (only when the issue explicitly grants it — §6)
    │
    ▼
Pull request               (Claude opens; links issue; states exact head SHA)
    │
    ▼
Independent review         (ChatGPT reviews that exact SHA)
    │
    ▼
Integration decision       (Myles; merge to main is never implied)
```

Branch checkpoints are review artifacts. They are not acceptance and not permission to merge. Any new commit on the branch changes the head SHA, and the new head needs review before it can be considered for integration. A review of an earlier SHA does not carry forward.

Suggested branch name: `task/issue-<N>-<short-slug>`.

## 4. Task Statuses

The issue's summary carries the current status. Each transition is also recorded in a comment, so the history survives.

| Status | Meaning | Who sets it |
|---|---|---|
| **Proposed** | Drafted, not yet approved. No implementation. | Requirement author (ChatGPT or Myles) |
| **Approved** | Myles approved this exact scope and revision (§5). | Myles, or ChatGPT recording Myles's linked or transcribed decision |
| **In Progress** | Claude is investigating or implementing. | Claude |
| **Blocked** | Waiting on a decision, permission or missing capability. The blocking comment names the item. | Whoever hits the block; cleared by whoever resolves it |
| **Ready for Review** | Implementation is pushed, a PR exists, and the completion update names the head SHA. | Claude |
| **Ready for Verification** | Independent review of the exact SHA found no blocking issues. Any applicable verification (for example a `VER-` sprint or replay check) is outstanding. | ChatGPT (reviewer) |
| **Complete** | Applicable verification is done, Myles accepted the work, and delivery was authorized and performed (for example a merge Myles approved). | Myles, or ChatGPT recording Myles's linked decision |

Allowed transitions:

- Proposed → Approved (owner decision only).
- Approved → In Progress.
- In Progress ↔ Blocked, and Approved ↔ Blocked.
- In Progress → Ready for Review.
- Ready for Review → In Progress (changes requested) or → Ready for Verification.
- Ready for Verification → In Progress (verification failed) or → Complete.

When no separate verification applies, the reviewer says so explicitly in the comment that moves the task to Ready for Verification. Complete still requires Myles's acceptance. An implementation claim alone never makes a task Complete. Scope changes send the task back to Proposed until Myles approves the revised scope.

## 5. Approval Records

An owner approval must name the exact task, its scope and the revision approved (for example the issue body as of a specific edit or date). It must carry one of:

- a permalink to Myles's own GitHub comment or review, or
- an explicitly labelled transcription of a chat decision, stating who transcribed it, when the decision was made, and its wording where available (for example: *"Transcribed by ChatGPT from the architectural chat on 2026-11-30: Myles said 'lets do that.'"*).

None of these confers authority on its own: a mutable label, a ticked checkbox, a bot comment, or an issue body that simply says `Status: Approved`. GitHub access or tool permissions do not establish project approval either. If the approval record is missing or ambiguous, treat the task as Proposed and ask.

## 6. Separate Authorities

Four authorities are granted separately. Each issue states which ones apply:

| Authority | Permits | Default when not stated |
|---|---|---|
| **Implementation** | Changing files in the working tree within scope, and running approved local validation | Granted by an approved task |
| **Task-branch commit** | Focused commits on a dedicated task branch | **Not granted.** Stop after validation and report a diff, as in [sprint-lifecycle.md](sprint-lifecycle.md) |
| **Push** | Pushing that task branch and opening or updating its PR | **Not granted** |
| **Merge / integration** | Merging to `main`, releases, tags | **Never** granted by an implementation task. Always a separate Myles decision |

An approved task may grant task-branch commit and push authority for all of its checkpoints at once, so each checkpoint does not need a separate permission request. That grant covers only the named task branch. It never covers committing or pushing to `main`, merging, rewriting published history, changing branch protection or repository settings, releases, or unrelated actions.

## 7. Status Comments

Issue comments form an append-only history of decisions and progress. Do not edit or delete earlier decisions. Keep the issue summary current (status, PR link, head SHA) without erasing what was decided.

Each status comment identifies:

- **Author role** (for example "Claude — AI Implementer").
- **Branch and head SHA** (full SHA once anything is pushed).
- **Changes** made since the last update, and the **files** touched.
- **Validation**: the exact commands run in this update and their results. These are always *Claude-reported*.
- **Limitations, blockers and open questions.**
- **Next action**, and whether the work is **ready for verification or review**.

Claude posts at these points: investigation complete, implementation started, a contradiction or missing requirement found, validation failed, permission needed, and ready for review.

## 8. Permission Requests

A permission request on an issue states:

1. The decision needed.
2. Why it is needed.
3. The affected scope.
4. Options, with a recommendation.
5. What independent work can continue while waiting.

Only decisions that belong to Myles go to Myles: scope changes, architectural conflicts, new dependencies or services, production network access, live credentials, destructive actions, history rewrites, releases, `main` integration, or anything that weakens evidence, replay or security guarantees. Routine inspection, approved local testing and in-scope implementation proceed without being relayed.

## 9. Validation and Reports

The mandatory implementation report ([docs/reports/README.md](../reports/README.md)) and the validation requirements in [validation-workflow.md](validation-workflow.md) still apply in full. The PR does not replace either.

Results Claude reports are labelled *Claude-reported*. A result counts as *independently verified* only when the reviewer or a verification sprint re-ran or re-checked it against the stated SHA, and says so.

## 10. Activation

GitHub activity does not wake the architectural chat or Claude. No monitoring, watcher, bot or automation is provided. Each session starts by hand:

- Implementation: tell Claude "Work issue #N".
- Review: tell ChatGPT "review #N".

## 11. Public Information Hygiene

Issues and PRs are visible to anyone with repository access, and may be public. Never post:

- credentials, tokens or secret values (do not ask for them in an issue either),
- raw customer evidence, or sensitive identifiers such as customer names, hostnames, addresses or serial numbers from real sites.

Summarize instead, and keep raw evidence in its approved local location. Routine authorized GitHub operations (reading issues, commenting, pushing a task branch, opening a PR) are distinct from discovery probes or production collection. GitHub access never authorizes network activity against customer environments.

If the GitHub access a task needs (for example a CLI or integration for commenting or opening PRs) is unavailable, report exactly which capability is missing. Do not install tools or improvise a substitute transport unless the task approves it.

## Provenance

Created by DOC-GITHUB-COORDINATION (GitHub issue #1). The approval was transcribed by ChatGPT from the architectural chat on 2026-11-30. See [docs/reports/DOC-GITHUB-COORDINATION-GitHub-Engineering-Coordination.md](../reports/DOC-GITHUB-COORDINATION-GitHub-Engineering-Coordination.md).
