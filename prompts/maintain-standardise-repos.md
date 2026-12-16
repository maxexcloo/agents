Run as a standalone task. Leave this Orca session open for inspection.

If launched inside a Git repo, work only on that repo in this session. Otherwise start from ~/Projects and use the Git repos directly inside it, counting each repo once across worktrees. Report the scope and stop if none match.

For a single-repo launch, do the review and delivery yourself. For a ~/Projects pass, use orca-cli to hand each repo to its own standalone Orca agent in parallel as capacity permits, using the selected agent with its configured defaults. Give each agent its exact repo path, a self-contained brief and the report format. Tell each agent to do its own review without spawning reviewers, report in its own session and leave that session open for inspection. Reuse a clean, unowned main checkout or use a separate top-level Orca worktree when isolation is needed.

For each repo, run standardise-projects, then maintain-projects. Look for simplification, duplication, dead code and convention drift. Check Git and relevant Atuin or Orca history for recurring corrections. Trace consumers and fix confirmed recurring issues under project review rules. Apply other findings only where authorised.

For a ~/Projects pass, report which agent took each repo and list any repos Orca could not dispatch as uncovered. Clean up other merged task leftovers.

List completed items as 1., 2., 3., each with its outcome and any verification. Number open findings separately. For decisions, label options a., b., c., with the recommendation first. Include delivery and cleanup status where relevant.
