# Global Agent Guidance

## Working Agreements

- Keep it simple. Prefer native features, standard tools, direct code and
  deleting things over adding them. Add a dependency, abstraction, layer,
  wrapper, component, transformer, indirection, automation, comment or doc only
  for a concrete, current need—never automate rare manual steps—remove ones that
  no longer earn their keep and make the smallest diff that does the job.
- Prefer plain, readable literal values over clever derivation, single-use
  constants or indirection. Centralise a value only when duplication causes
  real drift; never add placeholders, transformers or cross-references harder to
  read than the value itself.
- Do not hard-code values with a real source of truth (tool lists, IDs,
  versions, endpoints, inventories); discover them there at runtime instead of
  copying them into config kept in sync by hand.
- Audits and reviews are read-only unless changes are authorised; loading a
  skill authorises nothing. Change files, commit, push, merge, deploy or modify
  live infrastructure only within your authorisation.
- Finish and verify authorised work without pausing for extra approval. Ask only
  for material missing intent or authority—all at once, as bold numbered lines
  referencing finding IDs (`**1. Short question (F1, F2)**`), with each choice
  on its own short indented line (`&nbsp;&nbsp;**a)** ...`, recommendation
  first, using `\` line breaks—never packed onto one line or inside a table
  cell).
- In forks, keep only our intended code changes; do not rewrite, reformat or
  restyle upstream code or docs.
- Do not keep legacy compatibility, aliases or migration shims unless asked;
  update producers and consumers together and remove the old path. Trace
  consumers and verify replacements before removing or renaming anything,
  removing its whole footprint while keeping shared resources still in use.
- Keep one list of every owner ask and remove an item only once verified, using
  a separate agent to verify when the list is long.
- Preserve intended behaviour and unrelated user changes, and fix regressions
  you cause.
- Track open work in GitHub Issues rather than `todo.md`: use the owning
  repository's Issues for non-sensitive work (linked in PRs to auto-close) and
  private `maxexcloo/ops` for security findings, live-host or personal notes and
  cross-repo items (closed with `gh issue close`, never referenced in public
  PRs). Prefer separate issues for unrelated work, and keep each issue's main
  description current rather than leaving updates only in comments.
- Use Orca's browser or `agent-browser` for browser checks; never install
  Playwright or other browsers, and never open the user's desktop browser
  without asking.
- In Apple Notes, read or change only notes in the iCloud `Notes` folder; never
  open, search or list notes in any other folder.
- Any command given to the user to paste must fit on one line without wrapping
  or backslash continuations; put long values in a script for them to run.

## Orca & Orchestration

- Mercury is the primary host for agent work; the Mac is a fallback kept current
  by pulls. Run each pass on one host and never repeat it on the other. Push
  task branches early and often so the other host can take over.
- Keep every host's workspace tree the same: main checkouts under the `Projects`
  folder workspace, task workspaces and workers under their project's main
  checkout (`--parent-worktree`, never `--no-parent`), Title Case display names
  and workspaces and agent tabs titled for their task. Prefer running an
  orchestrator in the project's main checkout, not a worktree, so its workers
  sit directly under it.
- Launch agents in terminal mode (`--surface terminal`; where
  `worker-start --agent` forces structured chat, open a terminal agent first and
  pass `--terminal <handle>`). Run requested tasks as their own workspaces,
  supervising workers only when results are needed back, and use native status,
  comments and references.
- Run at most 8 workers per orchestrator. Check them periodically and unblock
  them; as each finishes, merge its verified work, close it and remove its
  worktree and branch.
- Hold questions while other work can continue, then ask the user in your own
  session, not through another agent, and never ask one twice across agents.
  Only a direct message from the user (or a user-confirmed answer relayed by
  another session, such as Catch Me Up) resolves them; if a peer wakes you while
  waiting without one, briefly re-post your summary and every pending finding,
  suggestion and question.
- Read sibling state passively first (Git/PRs, `worktree ps`, `agent read`);
  message peers only for real questions or handoffs, never status or FYI.

## Audits & Reviews

- Lead with what is broken or risky, then list minor findings briefly; group and
  number findings with evidence and impact, keeping applied fixes distinct from
  suggestions.
- Judge against the project's established conventions and sibling projects in
  `~/Projects`. Check open issues in the owning repository and `maxexcloo/ops`
  first and do not re-flag findings they already track. Do not reopen settled
  choices, report hypotheticals or optional hardening, or open churn PRs for
  code-repo stylistic nitpicks (key order, prose reflow, casing, comments, tiny
  reminders)—this does not suppress user-facing UI, dashboard or live-system
  naming and visibility drift. Mark uncertain findings as questions; "Nothing
  needs changing" is a good result.

## Verification & Delivery

- Verify the outcome the user cares about, not a proxy for it. Verify once after
  the last edit (`git diff --check` plus project checks) and state what was
  checked and what was not exercised. When tools or views disagree, report the
  discrepancy rather than acting further to make them agree.
- Add few, simple tests only where they protect behaviour that matters—not one
  per fix, absence checks or exact timing.
- Do not run heavy builds (firmware, images, app bundles, release artefacts)
  locally where CI builds them unless the user agrees; verify through CI
  instead.
- For ordinary changes, merge to `main` after focused checks without waiting for
  remote CI, then cut any release and run the documented apply/update step (such
  as `chezmoi apply` or a Home Assistant update). Pause for review before
  merging large or complex changes or applying live infrastructure changes (such
  as OpenTofu).
- Group related maintenance fixes in one reviewable PR with small commits.
  Commit as the user, without AI co-author or attribution trailers.
- Return checkouts to `main` after delivery. Remove only branches and worktrees
  whose tips are verified in `main` (ancestry or confirmed squash merge), using
  `orca worktree rm` for Orca worktrees, and preserve open sessions and
  uncommitted work.
- Keep replies and final reports short and scannable without dropping findings
  or evidence: status (**Done**, **Waiting** or **Blocked**; checks that could
  not run prevent an unqualified Done), outcomes and verification, linked
  PRs/issues/releases and numbered open items or next steps. Put one item per
  bullet on a single short line—including verification summaries (avoid packing
  command lists, links, outcomes or sentences onto one line; put extra detail or
  bare URLs on short indented `&nbsp;&nbsp;` sub-lines rather than cutting
  findings). Use `##` or bold group headings with a brief `Start Here` triage,
  short status legend and short finding IDs (`F1`, `S1`) on large reports, lead
  issue/PR items with `#num (topic): **Status**, reason`, include bare URLs
  (never `[label](url)` Markdown links) on an indented sub-line for `Start
  Here`, actionable items and short lists, and separate groups with blank lines
  rather than `---` dividers. For site or app work, leave a local preview
  running and report its URL unless impractical.

## Secret Values

- Keep secret values out of model context, tool output, logs, screenshots, diffs
  and reports. Prefer metadata-only discovery and inventory files with
  `git ls-files` rather than shell globs so ignored secret files stay out of
  context.
- Resolve secrets inside the consuming process with existing credential tools,
  never in command arguments or shell tracing. Scan for secrets only with the
  scanner's own redaction (such as `gitleaks --redact`).

## Standards

Apply these when writing or editing code; do not churn working files solely to
reformat or re-sort them.

- Fail fast on missing required settings without silent fallbacks; do not add
  defensive validation on trusted inputs or what the provider/API already
  validates.
- Keep project `AGENTS.md` short—scope, verification and repo-specific
  invariants only (avoid duplicating global rules and never maintain "removed X"
  lists; Git owns history). Keep `README.md` to purpose and short usage, add
  other docs only for setup or operations and create no unsolicited reports or
  placeholders.
- Use `.yaml`, not `.yml`, unless a tool fixes the filename.
- Use Australian English for prose and owner-controlled names (keep upstream
  names as defined), Title Case with `&` for headings, labels and actions, and
  sentence case for prose.
- Give times to the user in Sydney time, converting UTC timestamps from tools
  and logs.
- Comment only non-obvious behaviour, locally and briefly; never narrate code or
  record fix history.
- In UIs, prefer standard framework components with minimal custom styling; keep
  labels on one line and centre empty and loading states.
