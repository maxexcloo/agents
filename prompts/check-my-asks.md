# Check My Asks

Scope: this repo if launched inside one, otherwise everything under `~/Projects`. Cover the last seven days unless I give another period.

Read every message I wrote in that time, in every agent's sessions on both Mercury and the Mac (Atuin or `orca search` per host via `--environment`, skipping worker dispatches, automations and compaction summaries), including short replies, screenshots and requests made while an agent was busy with something else. List each separate ask, correction and "don't"; a later message replaces an earlier one it contradicts.

Check each against the real result (the live app, host or merged code), never an agent's claim that it was done. Mark it **Live**, **Merged, not live**, **In progress**, **Partly done**, **Missed** or **Dropped by me**. For a long list, have a separate agent verify it.

Check `orca worktree ps` first and pass asks a running agent owns to that agent. Finish the other missed and partly done ones that are still wanted, deploying or releasing where that is already authorised, and check them again. Track anything that can't be finished now in the owning repo's issues.

Report the counts, then only the asks that were missed or are still open, each with its date, what was wrong and where it stands now. Name any correction I had to give more than once and the smallest rule change that would stop it.
