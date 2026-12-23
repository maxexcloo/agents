# Clean Up Git & Orca

Scope: this repo if launched inside one, otherwise the Git repos directly under `~/Projects` on this host only (counted once across worktrees).

Use `orca-cli` for Orca state and removals. Start with `orca workspace cleanup preview` / `orca workspace cleanup run` where available, then remove remaining inactive, clean worktrees and branches with verified merge evidence (ancestry or confirmed squash merge), clear duplicate or stale Orca projects or host setups, and fix workspace parents, display names and agent tab titles that break the global Orca rules. Preserve open sessions, unmerged work, unrelated stashes and Renovate PRs. If Orca state is unavailable, continue Git checks and keep worktrees or branches whose ownership is unclear.

For unfinished work, recover its scope, decisions and authorised next steps from GitHub Issues (including `maxexcloo/ops`), Git, PRs and Atuin or Orca history (`orca search`, `orca reference`). Check `orca worktree ps` for an active owner first and coordinate with them via `orca orchestration` rather than taking over; resume verified unowned work in this session and verify its delivery.

To pick up another host's work while it is down, run `atuin threads resume <id>` in the project's checkout (`atuin threads list` shows every host's sessions), then recreate its worktree from the pushed task branch. Work it hadn't pushed is unavailable until that host returns.

Return safe checkouts to `main`, pull, push verified local commits on `main` and prune stale refs. Update or close issues and PRs resolved by merged work, and check that merged apply or deploy steps have run—`chezmoi status` and a read-only OpenTofu plan (`mise run plan`) in repos that have one—reporting any drift. Verify the final state and report removals, work finished and anything held, with its owner or blocker.
