---
name: orca-workflow
description: Apply the owner's Orca conventions when orchestrating a project, creating or cleaning up worktrees, starting workers, managing Orca workspaces, coordinating across sessions or hosts, or searching past agent sessions. Exclude Orca command syntax (use orca-cli), worker messaging mechanics (use orchestration) and dispatched workers doing their own task.
---

# Orca Workflow

Use `orca-cli` and `orchestration` for commands; where their defaults differ,
these conventions win.

## Roles

- As orchestrator, plan, investigate, answer questions, review, merge, release
  and run apply steps yourself.
- Check `orca worktree ps` on both hosts before starting workers. If another
  session already orchestrates the project, pass it the request and tell the
  user.
- From `~/Projects` or `~/Scratch`, pass a project's work to its running
  orchestrator or, without one, to a new workspace.

## Workspaces & Worktrees

- Keep every host's tree the same: main checkouts at the top level, with task
  workspaces and workers under their project's main checkout.
- Use Title Case display names, set on each host when adding a project, with
  `(Fork)` for forks. Title workspaces and agent tabs for their task.
- Except for trivial edits, give each task its own worktree, named for it and
  never reused. Create it with `orca worktree create --parent-worktree
  path:<main checkout>`, even where Orca's guides default to `--no-parent` or
  `new-top-level`; never use raw `git worktree add`.
- Run the agent that does the work inside that worktree; never edit it from
  elsewhere.
- Launch agents with `--surface terminal`. For supervised workers:
  - **Local:** where `worker-start --agent` forces chat, create a terminal agent
    without `--prompt`, setting `--model` and `--effort` at launch, and pass
    `--terminal <handle>`.
  - **Remote (`worker-start --on <server>`):** create the worktree without
    `--agent`, then pass `--worktree <selector> --agent <id>`. `--on` rejects
    `--terminal` and follows that host's terminal preference.

## Workers

- Give each worker one outcome and a self-contained brief. Batch related small
  asks, run tasks that touch the same files or migrations one after another and
  send follow-ups to the worker that did the task.
- Run at most 4 workers per orchestrator, counting each until its work is merged
  or parked in an issue and its worktree is gone. Merge, close and clean up each
  finished worker before starting another.
- Keep waiting asks and unfinished state in GitHub Issues so a fresh session can
  take over.

## Peers & Questions

- Read sibling state passively first (Git, PRs, `orca worktree ps`,
  `orca agent read`); message peers only for real questions or handoffs, never
  status or FYI.
- Hold questions while other work can continue, then ask the user in your own
  session, never twice across agents. Only a direct message from the user, or a
  user-confirmed answer relayed by another session, resolves them.
- If a peer wakes you while you wait on the user, briefly re-post your summary
  and every pending finding, suggestion and question, keeping their numbers and
  letters.

## Session History

- Search every agent's sessions on both Mercury and the Mac with Atuin, which
  covers both hosts, or `orca search` (per host via `--environment`). Mercury
  has no saved environment for the Mac, so use Atuin from there and report the
  Mac's Orca state as a gap when unreachable.
- For what the user asked, count only their own messages, skipping worker
  dispatches, automations and compaction summaries.

## Host Failover

- Run each pass on one host and never repeat it on the other.
- To pick up work from a host that is down, recreate its worktree from the
  pushed task branch, find the session with `atuin threads list` (it covers
  every host) and run `atuin threads resume <id>` inside that worktree. Unpushed
  work is unavailable until that host returns.

## Clean Up

After normal task delivery, remove only your own task's worktree and branch. Run
the steps below only for an explicitly requested clean-up pass, and only within
its scope.

1. Run `orca workspace cleanup preview`, then `orca workspace cleanup run`,
   where available. Skip both when scoped to a single repository, as they cover
   the whole host.
2. Remove remaining inactive, clean worktrees (`orca worktree rm`) and branches
   whose tips are verified in the pushed branch they were meant to land in, by
   ancestry or confirmed squash merge. Save git-ignored files worth keeping
   first, as they go with the worktree. Preserve sessions in use, uncommitted
   work, unrelated stashes, Renovate PRs and anything whose ownership is
   unclear. If Orca state is unavailable, continue with Git checks only.
3. Clear duplicate or stale Orca projects and host setups, and fix parents,
   display names and tab titles that break the conventions above.
4. For unfinished work, recover its scope, decisions and authorised next steps
   from GitHub Issues (including `maxexcloo/ops`), Git, PRs and session history.
   Find the workspaces and agents linked to a PR or issue with
   `orca reference find <url>`. Coordinate with an active owner rather than
   taking over; resume verified unowned work with an agent opened in its
   worktree and verify its delivery.
5. Return safe checkouts to `main`, pull, push verified local commits on `main`
   and prune stale refs.
6. Update or close issues and PRs resolved by merged work. Check that merged
   apply or deploy steps have run with `chezmoi status` and, in repositories
   that have one, a read-only OpenTofu plan (`mise run plan`); report drift.
