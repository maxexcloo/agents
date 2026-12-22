# Clean Up Git & Orca

Scope: this repo if launched inside one, otherwise the Git repos directly under `~/Projects` (counted once across worktrees). On macOS, run the same pass on Mercury's `~/Projects` via the Mercury Orca environment and `ssh mercury`, and report each host.

Use `orca-cli` for Orca state and removals. Start with `orca workspace cleanup preview` / `orca workspace cleanup run` where available, then remove remaining inactive, clean worktrees and branches with verified merge evidence (ancestry or confirmed squash merge), clear duplicate or stale Orca projects or host setups, and fix workspace parents, display names and agent tab titles that break the global Orca rule. Preserve open sessions, unmerged work, unrelated stashes and Renovate PRs. If Orca state is unavailable, continue Git checks and keep worktrees or branches whose ownership is unclear.

Return safe checkouts to `main`, pull, push verified local commits on `main` and prune stale refs. Close issues and PRs resolved by merged work, and check that merged apply or deploy steps have run—`chezmoi status` on each host and a read-only OpenTofu plan (`mise run plan`) in repos that have one—reporting any drift. Verify the final state and report removals and anything held.
