# Audit Setup (Monthly)

Check the setup audit issue in `maxexcloo/ops` first: if the last run was under a month ago, say so and stop unless I confirm.

Review the last 30 days of agent sessions (`orca search` and Atuin history, skipping worker dispatches, automations and compaction summaries) for repeated requests, recurring corrections and missed preferences. Then review the whole setup for unused or overlapping prompts, skills, rules, automations, tools and services, and anything more complex than its use justifies.

Compare findings against `~/Projects/agents`, project `AGENTS.md` files and open issues. Ignore one-offs and anything already covered unless agents keep missing it.

This is a read-only audit. For each finding, give the evidence, frequency and smallest fix, preferring removals and merges. Comment the date and outcome on the audit issue, then ask which fixes to apply.
