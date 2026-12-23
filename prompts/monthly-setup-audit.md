# Monthly Setup Audit

Check the setup audit issue in `maxexcloo/ops` first: if the last run was under a month ago, say so and stop unless I confirm.

Review the last 30 days of agent sessions (`orca search` and Atuin history, covering both Mercury and the Mac and skipping worker dispatches, automations and compaction summaries) for repeated requests, recurring corrections and missed preferences. Then review the whole setup for unused or overlapping prompts, skills, rules, automations, tools and services, and anything more complex than its use justifies.

Compare findings against `~/Projects/agents` (`global/AGENTS.md`, `skills/`, `prompts/`), project `AGENTS.md` files and open issues. Ignore one-offs and anything already covered unless agents keep missing it.

For each confirmed finding, give the evidence, frequency and the smallest change that closes it, preferring to remove or merge an older rule. Apply instruction and skill fixes under the `agents` repo's review rules; propose quick-command and all other changes for approval. Comment the date and outcome on the audit issue.
