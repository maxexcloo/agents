# Clean Up Git & Orca

Scope: this repo if launched inside one, otherwise the Git repos directly under `~/Projects` on this host only (counted once across worktrees).

Use `orca-workflow` for workspace, naming and session-history conventions. Stay within the scope above, finishing verified unowned work as well as removing leftovers:

1. Run `orca workspace cleanup preview`, then `orca workspace cleanup run`, where available. Skip both when scoped to a single repository, as they cover the whole host.
2. Remove remaining inactive, clean worktrees (`orca worktree rm`) and branches whose tips are verified in the pushed branch they were meant to land in, by ancestry or confirmed squash merge. Save git-ignored files worth keeping first, as they go with the worktree. Preserve sessions in use, uncommitted work, unrelated stashes, Renovate PRs and anything whose ownership is unclear. If Orca state is unavailable, continue with Git checks only.
3. Clear duplicate or stale Orca projects and host setups, and fix parents, display names and tab titles that break `orca-workflow` conventions.
4. For unfinished work, recover its scope, decisions and authorised next steps from GitHub Issues (including `maxexcloo/ops`), Git, PRs and session history. Find the workspaces and agents linked to a PR or issue with `orca reference find <url>`. Coordinate with an active owner rather than taking over; resume verified unowned work with an agent opened in its worktree and verify its delivery.
5. Return safe checkouts to `main`, pull, push verified local commits on `main` and prune stale refs.
6. Update or close issues and PRs resolved by merged work. Check that merged apply or deploy steps have run with `chezmoi status` and, in repositories that have one, a read-only OpenTofu plan (`mise run plan`); report drift.

Verify the final state and report removals, work finished, drift and anything held, with its owner or blocker.
