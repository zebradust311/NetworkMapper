---
name: Engineering task
about: A scoped NetworkMapper engineering task for GitHub-coordinated work (see docs/process/github-coordination.md)
title: "<TASK-ID>: <short title>"
---

<!--
Convention: docs/process/github-coordination.md
Never post credentials, raw customer evidence or sensitive identifiers here.
An issue cannot override accepted ADRs, approved plans or committed documentation.
-->

# Engineering Task

## Task identity

- Task ID: <!-- existing prefix convention, e.g. FEAT-010 -->
- Title:
- Requested by:
- Project owner: Myles
- Status: Proposed <!-- Proposed | Approved | In Progress | Blocked | Ready for Review | Ready for Verification | Complete -->
- Related ARCH: <!-- ID, or "Not applicable — <reason>" -->
- Related ADR: <!-- ID, or "Not applicable — <reason>" -->
- Related PLAN: <!-- ID, or "Not applicable — <reason>" -->
- Related issue/PR:

## Authority

- Approval status: <!-- Proposed until Myles approves this exact scope/revision -->
- Approval provenance: <!-- permalink to Myles's GitHub comment, OR an explicitly labelled transcription: who transcribed, when, and the decision's wording -->
- Baseline inspected: <!-- branch @ full SHA -->
- Implementation authority: <!-- granted / not granted -->
- Task-branch commit authority: <!-- granted for branch <name> / not granted (default: stop after validation and report a diff) -->
- Push authority: <!-- granted for branch <name>, including opening/updating the PR / not granted -->
- Merge/integration authority: Not granted (separate Myles decision)

## Objective

## Required reading

## Scope

### In scope

### Explicitly out of scope

## Required behavior

## Evidence and determinism requirements

- Preserve evidence, provenance and uncertainty.
- Do not promote Lab proposals to requirements or inferred results to confirmed conclusions.
- Preserve deterministic ordering, serialization and replay guarantees.
- Never expose credentials in comments, logs, reports or tests.

## Acceptance criteria

- [ ]
- [ ] Mandatory implementation report included (docs/reports/README.md).
- [ ] `python -m devtools validate --all` passes, or failures are reported accurately.
- [ ] PR linked here with exact head SHA.
- [ ] Independent review pending; no self-approval or merge.

## Permission gates

<!-- Decisions that require Myles: scope expansion, architectural conflicts, new dependencies/services, production network access, live credentials, destructive actions, history rewrites, releases, main integration, weakened evidence/replay/security guarantees. -->

## Verification plan

## Status updates

<!-- Claude posts here when investigation is complete, implementation begins, contradictions or missing requirements arise, validation fails, permission is needed, and work is ready for review. See docs/process/github-coordination.md §7. -->

## Final disposition

- Implementation commit: Pending
- PR: Pending
- Verification report/status: Pending
- Owner integration approval: Not granted
- Remaining risks:
- Follow-up issue:
