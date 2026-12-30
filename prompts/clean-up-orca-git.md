# Clean Up Git, Orca & System

Scope: this repo if launched inside one, otherwise the Git repos directly under `~/Projects` on this host only (counted once across worktrees).

Use `orca-workflow` for workspace, naming and session-history conventions. Stay within the scope above, finishing verified unowned work as well as removing leftovers:

1. Run `orca workspace cleanup preview`, then `orca workspace cleanup run`, where available. Skip both when scoped to a single repository, as they cover the whole host.
2. Remove remaining inactive, clean worktrees (`orca worktree rm`) and branches whose tips are verified in the pushed branch they were meant to land in, by ancestry or confirmed squash merge. Save git-ignored files worth keeping first, as they go with the worktree. Preserve sessions in use, uncommitted work, unrelated stashes, Renovate PRs and anything whose ownership is unclear. If Orca state is unavailable, continue with Git checks only.
3. Clear duplicate or stale Orca projects and host setups, and fix parents, display names and tab titles that break `orca-workflow` conventions.
4. For unfinished work, recover its scope, decisions and authorised next steps from GitHub Issues (including `maxexcloo/ops`), Git, PRs and session history. Find the workspaces and agents linked to a PR or issue with `orca reference find <url>`. Coordinate with an active owner rather than taking over; resume verified unowned work with an agent opened in its worktree and verify its delivery.
5. Return safe checkouts to `main`, pull, push verified local commits on `main` and prune stale refs.
6. Update or close issues and PRs resolved by merged work. Check that merged apply or deploy steps have run with `chezmoi status` and, in repositories that have one, a read-only OpenTofu plan (`mise run plan`); report drift.
7. Tidy the system, the one step that reaches outside the repos above. Skip it when scoped to a single repository, and skip tools that are not installed:
   - Prune package caches: `mise prune --tools --yes`, `mise cache clear` and `uv cache prune`.
   - Run `docker system prune -a -f`, never with `--volumes`.
   - Delete agent temp folders under `/tmp` that are over three days old, that no process has open (`lsof +D`) and that no live session's brief or handover points to.
   - Delete empty folders under `~/.local/share/orca/workspaces`.
   - On the Mac, erase shut-down iOS simulators' data when `~/Library/Developer/CoreSimulator/Devices` exceeds 1 GB.
   - List `~/Scratch` entries with their size and linked issue; delete only those whose issue is closed.
   - List my GitHub forks and the issue that keeps each; propose retiring those whose upstream work has landed.

Verify the final state and report removals, space reclaimed, work finished, drift and anything held, with its owner or blocker.
