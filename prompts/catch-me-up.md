# Catch Me Up

Scope: this repo if launched inside one, otherwise everything under `~/Projects`. Read only: change nothing and don't interrupt running agents.

Find when I last wrote to an agent in this scope before this session (Atuin or `orca search` per host via `--environment`, my own messages only, skipping worker dispatches and automations), and cover everything since then, on both Mercury and the Mac. Use Git, PRs, releases, `orca worktree ps`, `agent read` and the `Loose Ends` issue in `maxexcloo/ops`; check what is live on the deployment itself, not from a merged PR.

Report, one short line each, leaving out empty groups:

1. **Live:** what I can use now that I couldn't before.
2. **Merged, not live:** what each is waiting on.
3. **In progress:** who has it and what is left, with an ETA only where there is a basis for one.
4. **Stuck or broken:** agents that stopped, failed runs and unhealthy services.
5. **Upstream:** my open PRs and issues elsewhere that were merged, answered or need a reply, and how many are still open.
6. **Waiting on me:** every open question across sessions in one numbered list, duplicates merged, with lettered options, your recommendation first and the session each answer belongs to. Leave out anything I have already answered.

When I answer, pass each answer to the session that asked.
