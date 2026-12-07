Run as a standalone task. Leave this Orca session open for inspection.

If launched inside a Git repo, work only on that repo in this session. Otherwise start from ~/Projects and use the Git repos directly inside it, counting each repo once across worktrees. Report the scope and stop if none match.

For a single-repo launch, do the review and delivery yourself. For a ~/Projects pass, use orca-cli and orchestration to start one standalone Orca worker per repo in parallel as capacity permits. Use the selected agent with its configured defaults and worker-start --keep-open. Give each worker its exact repo path, a self-contained brief and the report format. Tell each worker to do its own review without spawning reviewers. Reuse a clean, unowned main checkout or use a separate top-level Orca worktree when isolation is needed.

For each repo, run standardise-projects, then maintain-projects. Look for simplification, duplication, dead code and convention drift. Check Git and relevant Atuin or Orca history for recurring corrections. Trace consumers and fix confirmed recurring issues under project review rules. Apply other findings only where authorised.

For a ~/Projects pass, collect every worker's result and report per repo. List any repos Orca could not dispatch as uncovered. Keep the workers and the checkouts they still need open for inspection. Clean up other merged task leftovers.

List completed items as 1., 2., 3., each with its outcome and any verification. Number open findings separately. For decisions, label options a., b., c., with the recommendation first. Include delivery and cleanup status where relevant.
