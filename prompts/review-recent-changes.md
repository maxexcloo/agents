Run as a standalone task. Leave this Orca session open for inspection.

If launched inside a Git repo, work only on that repo in this session. Otherwise start from ~/Projects and use the Git repos directly inside it, counting each repo once across worktrees. Report the scope and stop if none match.

Review what changed in the last three days: commits on main, merged PRs and open branches. Skip repos without changes. For a ~/Projects pass, use orca-cli to hand each changed repo to its own standalone Orca agent in parallel as capacity permits, with the exact repo path, a self-contained brief and the report format. Tell each agent to do its own review without spawning reviewers, report in its own session and leave that session open for inspection.

Check each change against the project's AGENTS.md and conventions: correctness, KISS, duplication, hard-coding, consistency with sibling repos, removed options that left dead or broken support, and docs or comments added beyond need. Confirm merged changes were applied or deployed where needed. Report only real problems and do not change things for the sake of change. Fix confirmed issues under project review rules.

Summarise what changed per repo, which agent took each and what remains in todo.md.

List completed items as 1., 2., 3., each with its outcome and any verification. Number open findings separately. For decisions, label options a., b., c., with the recommendation first. Include delivery and cleanup status where relevant.
