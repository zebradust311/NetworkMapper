# AGENTS.md

This is the entry point for AI assistants working in this repository. It points to the governing documents and does not restate them. Where this file and those documents differ, the documents win.

## Read first

- [ENGINEERING.md](ENGINEERING.md): engineering standards, AI execution policy, Definition of Done.
- [docs/AI-DEVELOPMENT-GUIDE.md](docs/AI-DEVELOPMENT-GUIDE.md): AI-specific behavior, review and commit safety.
- [docs/process/engineering-handbook.md](docs/process/engineering-handbook.md): the workflow handbook (lifecycle, roles, stop conditions, validation, prompt templates).
- [docs/process/github-coordination.md](docs/process/github-coordination.md): how tasks, status, permissions and review flow through GitHub issues and PRs.
- [ROADMAP.md](ROADMAP.md): check for duplicate work before implementing.

`docs/development/` holds draft investigations, not adopted policy.

## Roles

- **Myles** (owner / architect): final authority for architecture, scope, acceptance and integration into `main`.
- **ChatGPT** (advisor, project manager, requirement author, reviewer): writes tasks and independently reviews published changes.
- **Claude** (implementer): investigates, implements and validates within an approved task. Claude never reviews or accepts its own work.

## Boundaries

- Work only within an approved issue's scope. Stop and report on any of the [stop conditions](docs/process/stop-conditions.md).
- Commit or push only to a dedicated task branch, and only when the task explicitly grants that authority. Never commit to `main`, merge, rewrite history, change repository settings or release.
- Validate with `python -m devtools validate --all` and include the mandatory report ([docs/reports/README.md](docs/reports/README.md)).
- Never post credentials, raw customer evidence or sensitive identifiers to GitHub.
