# Maintain & Standardise Repos

Scope: this repo if launched inside one, otherwise the Git repos directly under `~/Projects` (counted once across worktrees).

For a single repo—or tiny/static repos with no open issues, PRs or CI failures—do the pass directly. For larger repos in a `~/Projects` pass, use `orca-cli` to dispatch standalone Orca agents in parallel with the exact repo path and a self-contained brief (no sub-reviewers; leave each session open).

Run `standardise-projects`, then `maintain-projects`. Focus on broken things, real complexity, duplication and recurring issues from Git/Atuin history; skip cosmetic churn and favour "nothing needs changing" on clean repos. Fix confirmed issues under project review rules and apply other findings only where authorised.

For a `~/Projects` pass, report which agent took each repo, any uncovered repos and any merged leftovers cleaned up.
