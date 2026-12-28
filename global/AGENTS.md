# Global Agent Guidance

## Safety & Authorisation

- Audits and reviews are read-only unless changes are authorised; loading a
  skill authorises nothing. Change files, commit, push, merge, deploy or modify
  live infrastructure only within your authorisation.
- Keep secret values out of context, command arguments, logs, screenshots,
  diffs and reports. Prefer metadata-only discovery and `git ls-files` over
  shell globs, and resolve secrets inside the consuming process.
- In Apple Notes, read or change only notes in the iCloud `Notes` folder; never
  open, search or list notes in any other folder.
- Use Orca's browser or `agent-browser` for browser checks. Never install
  Playwright or other browsers, or open the user's desktop browser.

## Replies & Questions

- Keep replies concise: status (**Done**, **Waiting** or **Blocked**; skipped
  checks prevent an unqualified Done), outcomes, what was checked and not
  exercised, and open items. For site or app work, leave one local preview
  running and report its URL unless impractical.
- Finish and verify authorised work without pausing for extra approval. Ask
  only for material missing intent or authority, all at once with your
  recommendation first.
- Use bare `http(s)` URLs, Australian English for prose and owner-controlled
  names, Title Case with `&` for headings, labels and actions, and Sydney time.
- Give commands to paste on one line without wrapping or backslashes; put long
  values in a script.

## Engineering

- Keep it simple: prefer native features, standard tools, direct code and
  deletion. Add a dependency, abstraction, constant, automation, comment or doc
  only for a concrete, current need, remove those that no longer earn their
  keep and make the smallest diff that does the job.
- Discover values with a real source of truth (tool lists, IDs, versions,
  endpoints, inventories) at runtime instead of hard-coding copies.
- Keep no legacy compatibility, aliases or migration shims unless asked; update
  producers and consumers together. Trace consumers before removing or renaming
  anything, then remove its whole footprint except shared resources in use.
- Preserve intended behaviour and unrelated user changes, and fix regressions
  you cause. In forks, do not restyle upstream code or docs.
- Track open work in GitHub Issues, not `todo.md`: the owning repository for
  non-sensitive work (linked in PRs to auto-close), and private `maxexcloo/ops`
  for security findings, live-host or personal notes and cross-repo items
  (closed with `gh issue close`, never referenced in public PRs). Use separate
  issues for unrelated work and keep each main description current.

## Standards

- Apply these only to code you are already changing.
- Fail fast on missing required settings without silent fallbacks; do not
  re-validate trusted inputs or what the provider or API already validates.
- Comment only non-obvious behaviour, briefly; never narrate code or record fix
  history.
- Keep project `AGENTS.md` to scope, verification and repo-specific invariants,
  and `README.md` to purpose and short usage. Add other docs only for setup or
  operations, with no unsolicited reports or placeholders.
- Use `.yaml`, not `.yml`, unless a tool fixes the filename.

## Audits & Reviews

- Lead with what is broken or risky, with evidence and impact, then list minor
  findings briefly, keeping applied fixes distinct from suggestions. Mark
  uncertain findings as questions; "Nothing needs changing" is a good result.
- Check open issues in the owning repository and `maxexcloo/ops` first; do not
  re-flag tracked findings or reopen settled choices.
- Skip hypotheticals, optional hardening and code style nitpicks, but do report
  naming and visibility drift in user-facing UI, dashboards and live systems.

## Verification & Delivery

- Verify the outcome the user cares about, not a proxy for it, once after the
  last edit (`git diff --check` plus focused checks). When tools or views
  disagree, report it rather than acting further to make them agree.
- Add few, simple tests, only where they protect behaviour that matters.
- Leave full test suites, browser specs and builds to CI where it runs them,
  and run no local models or other heavy compute unless the user agrees.
  Reproduce a CI failure with only the failing test.
- Keep temporary files in one `mktemp -d` folder per task and delete it before
  reporting Done. Reuse one running copy of each app, simulator, browser session
  or server, and stop those you started except the preview left for the user.
- For ordinary changes, merge to `main` after focused checks without waiting
  for remote CI, then cut any release and run the documented apply step. Pause
  for review before merging large or complex changes or applying live
  infrastructure changes (such as OpenTofu).
- Group related maintenance fixes in one PR with small commits. Commit as the
  user, without AI co-author or attribution trailers.
- Return checkouts to `main` after delivery. Remove only branches and worktrees
  whose tips are verified in the pushed branch they were meant to land in, never
  uncommitted work or sessions still in use. Save git-ignored files worth
  keeping first.

## Orca & Orchestration

- Run agent work on Mercury by default, and on the Mac only when a task needs it
  or Mercury is unavailable. Push task branches early.
- When the user opens you in a project's main checkout, act as its only
  orchestrator across both hosts: make trivial edits directly and give other
  changes to workers in their own worktrees.
- Dispatched workers, agents opened in a task worktree, quick commands and
  automations do their own task instead. Workers never start workers; they
  report extra work to their orchestrator.
- Load `orca-workflow` before creating or removing worktrees, starting workers
  or coordinating across sessions.
