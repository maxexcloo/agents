# Maintain & Standardise Repos

Scope: this repo if launched inside one, otherwise every Git repo directly under `~/Projects` on this host only (counted once across worktrees).

For a single repo—or tiny/static repos with no open issues, PRs or CI failures—do the pass directly. For larger repos in a `~/Projects` pass, use `orchestration` to dispatch supervised Orca workers, at most 8 at a time, with the exact repo path and a self-contained brief (no sub-reviewers).

Run `maintain-projects`. Include commits on `main`, merged PRs and open branches from the last seven days, checking each change against the project's `AGENTS.md` and global standards for real bugs, needless complexity, dead support from removed options and unapplied deploys or releases. Focus on broken things, real complexity, duplication and recurring issues from Git/Atuin history; skip cosmetic churn and favour "nothing needs changing" on clean repos. Fix confirmed issues under project review rules and apply other findings only where authorised.

For a `~/Projects` pass, report what changed per repo, which agent took each, any uncovered repos, open issues that remain and any merged leftovers cleaned up.
