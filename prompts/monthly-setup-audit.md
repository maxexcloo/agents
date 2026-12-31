# Monthly Setup Audit

Check `maxexcloo/ops#49` (including if closed) first: if the last run was under a month ago, say so and stop unless I confirm.

Search the last 30 days of session history (see `orca-workflow`) for repeated requests, recurring corrections and missed preferences. Then review the whole setup for unused or overlapping prompts, skills, rules, automations, tools and services, and anything more complex than its use justifies.

Compare findings against `~/Projects/agents`, project `AGENTS.md` files and open issues. Ignore one-offs and anything already covered unless agents keep missing it.

For each confirmed finding, give the evidence, frequency and the smallest change that closes it, preferring to remove or merge an older rule. Stay read-only and propose all changes for approval. Comment the date and outcome on `maxexcloo/ops#49`.

## Quarterly Hygiene

When `maxexcloo/ops#49` shows no quarterly pass in the last three months, also check the following and note the pass in the comment:

- Unused apps, domains and subscriptions.
- Identity, external access and 1Password `Personal`: Pocket ID, Cloudflare Access, DMARC, PATs and SSH keys, and Watchtower.
- One live backup restore drill, proposed for approval: a CNPG database, Restic `state-backup` and a Saturn/Pluto ZFS snapshot.
