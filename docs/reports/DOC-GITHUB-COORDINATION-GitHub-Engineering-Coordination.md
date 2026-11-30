# DOC-GITHUB-COORDINATION – GitHub Engineering Coordination

# Status

Investigation Complete

Implementation: Completed (pending independent review; not accepted, not integrated)

Production Code Modified: No

ADR Required: No. This is a process-only change, the same category ARCH-001A placed process guidance in. The task explicitly says not to adopt a workflow ADR.

Recommended Next Sprint:
None required by this task. Independent ChatGPT review of the PR head SHA, then Myles's integration decision.

## Summary

This task establishes GitHub issues and pull requests as the coordination channel between Myles (owner/architect), ChatGPT (advisor, PM, requirement author, reviewer) and Claude (implementer). It is GitHub issue #1, approved per a ChatGPT transcription of Myles's 2026-11-30 chat decision ("lets do that"), with baseline `main` at `e7781ba30003357b3cbe24a4c74ffae1604f0eb0`.

- New canonical convention: `docs/process/github-coordination.md`. It covers what lives in issues, PRs and the repository; the role mapping; the workflow; the seven statuses with owners and transitions; approval records; four separately granted authorities (implementation, task-branch commit, push, merge); status comment contents; permission requests; Claude-reported versus independently verified results; manual activation; and public information hygiene.
- New issue template with GitHub Markdown-template front matter. It allows ARCH/ADR/PLAN to be "Not applicable — <reason>" and makes every authority explicit, with "not granted" as the default for commit and push.
- New root `AGENTS.md`: a short entry point that links to the governing documents rather than restating them.
- Narrow alignment edits that remove the conflict between the existing "AI never commits before human review" rule and the approved task-branch exception. The default stop behavior is unchanged for tasks that do not grant branch authority.

No Architecture Review stage was needed, because no product-architecture question arose.

## Files Changed

Added:

- `docs/process/github-coordination.md`
- `.github/ISSUE_TEMPLATE/engineering-task.md`
- `AGENTS.md`
- `docs/reports/DOC-GITHUB-COORDINATION-GitHub-Engineering-Coordination.md` (this report)

Modified (link or exception paragraph only):

- `ENGINEERING.md`: Sprint Workflow link; Git Workflow note that a task branch may carry several checkpoint commits.
- `docs/AI-DEVELOPMENT-GUIDE.md`: Sprint Workflow link; Review Process exception.
- `docs/process/engineering-handbook.md`: handbook index entry.
- `docs/process/sprint-lifecycle.md`: approved task-branch exception paragraph.
- `docs/process/role-definitions.md`: AI Implementer exception; link to the role mapping.
- `docs/process/prompt-templates.md`: pointer to the issue template and authority fields.
- `docs/process/engineering-principles.md`: exception clause on "Human approval before commit". This file is not named in the task's list of alignment targets. It was edited because it states the same rule the exception contradicts, and the acceptance criteria require that existing process documents not contradict the exception. It is flagged here so the reviewer can confirm.

Not modified: `ROADMAP.md`, `docs/development/*` (drafts, neither adopted nor cited as authority), application code, tests, `.github/copilot-instructions.md`, repository settings, labels and branch protection.

## Validation Performed

All results are Claude-reported. None has been independently verified.

- `python -m devtools validate --all`: exit 0. 882 tests executed, 882 passed, 0 failed, 0 errors. Benchmarks Enterprise, Homelab and Small Office: PASS. Overall: PASS. No code changed, so this confirms only that the documentation change did not disturb the suite.
- Local Markdown links in every added or modified document, including `#2-roles`: checked with a throwaway script outside the repository (no link checker exists in `devtools`). All resolve.
- Issue template front matter: delimited by `---` and contains non-empty `name`, `about` and `title`. No `labels` key, because label changes are out of scope. Checked by the same script; PyYAML is not installed, and none was added.
- Full diff reviewed for scope. Pre-existing local changes (`review.diff`, `diff.md`) were left unstaged and uncommitted.

No tests were added, since tests that mirror documentation are explicitly unwanted.

## Known Issues

- **GitHub access is incomplete.** `git push` over HTTPS through the existing Git Credential Manager works. No GitHub CLI (`gh`) is installed, and no GitHub integration is available to the assistant in this environment. Claude therefore cannot post issue comments or open the PR itself. As the task requires, no tool was installed and no substitute transport was built. Myles or ChatGPT must post the status update and open the PR from the pushed branch until an approved access path exists.
- Activation is manual by design. No monitoring or automation exists.
- The sprint ID `DOC-GITHUB-COORDINATION` is a coordination identifier, not a numbered sprint. The report is named after it so that it does not collide with the existing `DOC-001` series.

## Next Recommended Sprint

None from this task. A follow-up, if Myles wants one: decide whether to approve installing `gh` (or another integration) so that Claude can comment on issues and open PRs directly. That would be a separate task.
