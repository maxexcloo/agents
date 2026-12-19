# Review Recent Changes

Scope: this repo if launched inside one, otherwise the Git repos directly under `~/Projects` (counted once across worktrees).

Review commits on `main`, merged PRs and open branches from the last three days; skip repos with no changes. Handle small changes directly; for larger changed repos in a `~/Projects` pass, use `orca-cli` to dispatch standalone Orca agents in parallel with the repo path and a self-contained brief (no sub-reviewers; leave each session open).

Check each change against the project's `AGENTS.md` and global standards for real bugs, needless complexity, dead support from removed options and unapplied deploys/releases. Report only real problems and fix confirmed issues under project review rules.

Summarise what changed per repo, which agent took each and any open issues that remain.
