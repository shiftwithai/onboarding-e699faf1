# Engineering Workflow Baseline

## Repository And Workspace Conventions

- Default branch is `main`; all changes land via pull requests.
- Keep changes scoped to one issue whenever possible.
- Use short-lived branches named `feature/<issue-id>-<topic>` or `fix/<issue-id>-<topic>`.
- Keep docs and automation in-repo so new engineers can self-serve setup.

## CI Gates

CI runs on every push and pull request to `main` and requires:

- `lint`
- `test`
- `build`

These checks are wired through the repo `Makefile` and executed by GitHub Actions (`.github/workflows/ci.yml`).

## Issue-To-Delivery Flow

1. Confirm issue scope, dependencies, and acceptance criteria.
2. Checkout issue ownership in Paperclip before implementation.
3. Implement change in a branch tied to the issue.
4. Run `make ci` locally before opening PR.
5. Open PR and link issue in PR description.
6. Merge after required review + passing checks.
7. Post issue completion summary with links to PR/commit/workflow run.

## Pull Request Checklist

- Scope maps directly to the assigned issue.
- CI checks `lint`, `test`, `build` are green.
- Risky changes include rollback notes.
- User-visible changes include doc updates.
- Handoff notes are posted in the issue comment thread.

## Release Checklist

- `main` is green on required checks.
- Release notes summarize shipped issue IDs.
- Owner confirms deploy/rollback path.
- Post-release validation completed and documented.
