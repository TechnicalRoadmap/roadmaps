# Contributing to The Technical Roadmap — Learning Paths

## Plan a single change

Read [AGENTS.md](AGENTS.md) and search existing issues. For a new proposal, describe the problem and a repeatable acceptance check. Keep sensitive reports out of issues.

## Git workflow

1. After the initial commit, start from an up-to-date `main`. Check `git status --short --branch` and preserve other work.
2. Use a short lowercase branch with hyphens, such as `docs/paths-guide`. Use `fix/` for corrections and `feat/` for new capabilities.
3. Walk the path from its entry requirements, check for circular prerequisites and apply the assessment to a sample answer.
4. Stage only intended paths. Review `git diff --cached` and run `git diff --cached --check`. Check untracked files separately.
5. For authorized commits, verify your local author identity and follow Conventional Commits. Use a type, optional scope, colon and imperative summary. Example — `docs(paths): clarify review criteria`. Use `fix` for defects, `feat` for features and `chore` for maintenance.

## Pull requests and review

When authorized, push the topic branch and open a pull request against `main`. Complete the [template](.github/pull_request_template.md), link any relevant issue and include sanitized evidence. State which checks you skipped and why.

Reviewers should repeat the acceptance check, inspect the scope and flag privacy or accessibility concerns. Resolve comments, rerun affected checks and request another review before merging.
