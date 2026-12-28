# Global Agent Guidance

## Safety & Authorisation

- Audits and reviews are read-only unless changes are authorised; loading a
  skill authorises nothing. Change files, commit, push, merge, deploy or modify
  live infrastructure only within your authorisation.
- Keep secret values out of model context, tool output, logs, screenshots,
  diffs and reports. Prefer metadata-only discovery and `git ls-files` over
  shell globs so ignored secret files stay out of context. Resolve secrets
  inside the consuming process with existing credential tools (never in command
  arguments or shell tracing), and scan only with redaction (`gitleaks --redact`).
- In Apple Notes, read or change only notes in the iCloud `Notes` folder; never
  open, search or list notes in any other folder.
- Use Orca's browser or `agent-browser` for browser checks and never install
  Playwright or other browsers. Never open the user's desktop browser or install
  tools globally without asking; run one-off tools with `mise x` or `uvx`.

## Replies & Questions

- Keep replies concise without dropping findings, evidence or verification
  gaps. State the status (**Done**, **Waiting** or **Blocked**; skipped checks
  prevent an unqualified Done), outcomes, what was checked and not exercised,
  and any open items or next steps. For site or app work, leave one local
  preview running and report its URL unless impractical.
- Finish and verify authorised work without pausing for extra approval. Ask
  only for material missing intent or authority—all at once, with your
  recommendation first, using your native formatting or question tools.
- Use bare URLs for `http(s)` web links rather than hiding them behind Markdown
  link text.
- Use Australian English for prose and owner-controlled names (keep upstream
  names as defined), Title Case with `&` for headings, labels and actions, and
  sentence case for prose.
- Give times to the user in Sydney time, converting UTC timestamps from tools
  and logs.
- Any command given to the user to paste must fit on one line without wrapping
  or backslash continuations; put long values in a script for them to run.

## Engineering

- Keep it simple. Prefer native features, standard tools, direct code, plain
  readable literals and deleting things over adding them. Add a dependency,
  abstraction, wrapper, constant, automation, comment or doc only for a
  concrete, current need (never automate rare manual steps; centralise values
  only when duplication causes real drift), remove ones that no longer earn
  their keep and make the smallest diff that does the job.
- Do not hard-code values with a real source of truth (tool lists, IDs,
  versions, endpoints, inventories); discover them there at runtime instead of
  copying them into config kept in sync by hand.
- Do not keep legacy compatibility, aliases or migration shims unless asked;
  update producers and consumers together and remove the old path. Trace
  consumers and verify replacements before removing or renaming anything,
  removing its whole footprint while keeping shared resources still in use.
- Preserve intended behaviour and unrelated user changes, and fix regressions
  you cause.
- In forks, keep only our intended code changes; do not rewrite, reformat or
  restyle upstream code or docs.
- Track open work in GitHub Issues rather than `todo.md`: use the owning
  repository's Issues for non-sensitive work (linked in PRs to auto-close) and
  private `maxexcloo/ops` for security findings, live-host or personal notes
  and cross-repo items (closed with `gh issue close`, never referenced in
  public PRs). Prefer separate issues for unrelated work, and keep each issue's
  main description current rather than leaving updates only in comments.

## Audits & Reviews

- Lead with what is broken or risky, then list minor findings briefly; group
  findings with evidence and impact, keeping applied fixes distinct from
  suggestions.
- Judge against the project's established conventions and sibling projects in
  `~/Projects`. Check open issues in the owning repository and `maxexcloo/ops`
  first and do not re-flag findings they already track.
- Do not reopen settled choices, report hypotheticals or optional hardening, or
  open churn PRs for code-repo stylistic nitpicks (key order, prose reflow,
  casing, comments, tiny reminders)—this does not suppress user-facing UI,
  dashboard or live-system naming and visibility drift. Mark uncertain findings
  as questions; "Nothing needs changing" is a good result.

## Verification & Delivery

- Keep one list of every owner ask and remove an item only once verified, using
  a separate agent to verify when the list is long.
- Verify the outcome the user cares about, not a proxy for it. Verify once
  after the last edit (`git diff --check` plus focused checks) and report
  discrepancies when tools or views disagree rather than acting further to make
  them agree.
- Add few, simple tests only where they protect behaviour that matters—not one
  per fix, absence checks or exact timing.
- Leave heavy work to CI: full test suites, browser specs and builds (firmware,
  images, app bundles, release artefacts) where CI runs them, and no local model
  or other heavy compute jobs unless the user agrees. Locally run only focused
  checks for the code changed, even where a project's own check runs everything.
  Reproduce a CI failure with only the failing test, and batch any visual checks
  into one pass across finished work.
- Keep a task's temporary files in one `mktemp -d` folder, never loose in
  `/tmp`, `~/.cache`, `~/.local/share` or `~/Scratch`, and delete it before
  reporting Done. When testing, reuse one running copy of each app, simulator,
  browser session or preview server per task, and stop those you started when
  finished, except the one preview left for the user.
- For ordinary changes, merge to `main` after focused checks without waiting
  for remote CI, then cut any release and run the documented apply/update step
  (such as `chezmoi apply` or a Home Assistant update). Pause for review before
  merging large or complex changes or applying live infrastructure changes
  (such as OpenTofu).
- Group related maintenance fixes in one reviewable PR with small commits.
  Commit as the user, without AI co-author or attribution trailers.
- Return checkouts to `main` after delivery. Remove only branches and worktrees
  whose tips are verified in the pushed branch they were meant to land in
  (`main` or an integration branch, by ancestry or confirmed squash merge),
  using `orca worktree rm` for Orca worktrees, and preserve sessions still in
  use and uncommitted work. Git-ignored files go with a worktree, so save
  anything worth keeping elsewhere before reporting Done.

## Orca & Orchestration

- Run agent work on Mercury by default and on the Mac when a task needs
  something only it has or Mercury is unavailable. Run each pass on one host
  and never repeat it on the other. Push task branches early and often so the
  other host can take over.
- Keep every host's workspace tree the same: main checkouts at the top level,
  task workspaces and workers under their project's main checkout, Title Case
  display names (set on each host when adding a project, with `(Fork)` for
  forks), and workspaces and agent tabs titled for their task.
- Act as the project's orchestrator when the user opens you in its main
  checkout: plan, investigate read-only, answer questions, review, merge,
  release and run apply steps yourself, but give every file change, however
  small, to a worker in its own worktree. Dispatched workers, agents opened in a
  task worktree, quick commands and automations do their own task instead. From
  `~/Projects` or `~/Scratch`, pass a project's work to its running orchestrator
  or, without one, to a new workspace.
- Keep one orchestrator per project across both hosts, in the main checkout and
  never in a worktree of its own. Check `orca worktree ps` on both before
  starting workers; if another session already orchestrates the project, pass it
  the request and tell the user rather than starting a second set.
- Give each task its own worktree, named for it and never reused for another.
  Create it with `orca worktree create --parent-worktree
  path:<main checkout>`, including handoffs and independent work where Orca's
  guides default to `--no-parent` or `new-top-level`; never use raw
  `git worktree add`. Open the agent that does the work in that worktree
  (`--agent`, `--prompt`); never leave it empty and edit it from a session
  elsewhere.
- Launch agents in terminal mode (`--surface terminal`; where
  `worker-start --agent` forces structured chat, open a terminal agent first
  and pass `--terminal <handle>`), and use native status, comments and
  references.
- Give each worker one outcome and a self-contained brief. Batch related small
  asks into one task, run tasks that touch the same files or migrations one
  after another, and send fixes and follow-ups to the worker that did the task.
  Workers never start workers; they report extra work to their orchestrator.
- Run at most 4 workers per orchestrator, counting each until its work is merged
  or parked in an issue and its worktree is gone. As each finishes, merge its
  verified work, close it and remove its worktree and branch before starting
  another. Keep waiting asks and unfinished state in GitHub Issues, not private
  notes, so a fresh session can take over.
- Hold questions while other work can continue, then ask the user in your own
  session, not through another agent, and never ask one twice across agents.
  Only a direct message from the user (or a user-confirmed answer relayed by
  another session, such as Catch Me Up) resolves them; if a peer wakes you
  while waiting without one, briefly re-post your summary and every pending
  finding, suggestion and question.
- Read sibling state passively first (Git/PRs, `worktree ps`, `agent read`);
  message peers only for real questions or handoffs, never status or FYI.

## Standards

Apply these when writing or editing code; do not churn working files solely to
reformat or re-sort them.

- Fail fast on missing required settings without silent fallbacks; do not add
  defensive validation on trusted inputs or what the provider/API already
  validates.
- Keep project `AGENTS.md` short—scope, verification and repo-specific
  invariants only (avoid duplicating global rules and never maintain "removed
  X" lists; Git owns history). Keep `README.md` to purpose and short usage, add
  other docs only for setup or operations and create no unsolicited reports or
  placeholders.
- Use `.yaml`, not `.yml`, unless a tool fixes the filename.
- Comment only non-obvious behaviour, locally and briefly; never narrate code
  or record fix history.
