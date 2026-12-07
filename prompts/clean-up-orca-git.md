Run as a standalone task. Leave this Orca session open for inspection.

If launched inside a Git repo, work only on that repo in this session. Otherwise start from ~/Projects and use the Git repos directly inside it, counting each repo once across worktrees. Report the scope and stop if none match. On macOS, run the same pass on Mercury's ~/Projects at the same time, using the Mercury Orca environment for Orca state and ssh mercury for Git, and report each host.

Inspect Git, PRs, issues, todo items and Orca sessions. Use orca-cli for Orca state and removals.

Reconcile Orca with Git through orca-cli. Make every repo in scope an Orca project named after its repo directory, with no duplicate or stale projects, host setups or workspaces. Put every worktree, including agent and subagent worktrees, under its own project and parent it to the workspace that started it, or to the project main checkout when that is unclear. Name each main checkout workspace after its repo and every other workspace after its task or branch, and fix names that do not match.

Remove only inactive, clean leftovers with verified merge evidence, including squash merges. Preserve open sessions, unmerged work and unrelated stashes. If Orca state is unavailable, continue Git checks and preserve checkouts and branches whose ownership is unclear. Leave Renovate PRs to Renovate.

Return safe checkouts to main, pull, push verified local commits on main, prune stale refs and clear verified completed todo items. Close issues and PRs that merged work has resolved and report the rest. Report merged changes whose apply or deploy step has not run, such as chezmoi or OpenTofu. Verify the final state and report removals and anything held.

List completed items as 1., 2., 3., each with its outcome and any verification. Number open findings separately. For decisions, label options a., b., c., with the recommendation first. Include delivery and cleanup status where relevant.
