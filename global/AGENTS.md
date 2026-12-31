# Global Agent Guidance

## Safety

- Act only within your authorisation: audits and reviews are read-only, and
  loading a skill authorises nothing.
- Keep secret values out of context, command arguments, logs, screenshots,
  diffs and reports.
- Prefer metadata-only discovery and `git ls-files`; resolve secrets inside the
  consuming process.
- In Apple Notes, access only the iCloud `Notes` folder.
- Browse with Orca or `agent-browser`, never Playwright or the desktop browser.

## Replies & Style

- Start with **Done**, **Waiting** or **Blocked**; never plain Done with
  checks skipped.
- Concisely give outcomes, then what was and was not checked.
- End every reply with a **Next Steps** section covering all open items, actions
  and information needed to move forward; say so when nothing remains.
- Put questions and choices there, numbered (1, 2) with lettered options (a, b),
  each on its own line, recommendation first, for replies like `1a, 2b`.
- For site or app work on the Mac, leave one preview running and give its URL.
- Finish authorised work without asking again; batch material questions.
- Write web links as bare `http(s)` URLs.
- Use Australian English, Sydney time and Title Case with `&` for headings.
- Give commands to paste on one line, without backslashes.

## Git & Files

- Track open work in the owning repository's GitHub Issues, one per finding.
- Use private `maxexcloo/ops` for security, personal and cross-repo items; never
  reference it in public PRs.
- Commit as the user, without AI trailers.
- In forks, do not restyle upstream code or docs.
- Use `.yaml`, not `.yml`, unless a tool fixes the name.
- Fail fast on missing required settings, without silent fallbacks.
- Limit project `AGENTS.md` to scope, checks and invariants (400 words).

## Verification & Delivery

- Verify the real outcome once after the last edit, with `git diff --check` and
  focused local checks; report discrepancies.
- Leave full suites, browser specs and builds to CI. Run no builds, previews or
  browsers on Mercury. Ask before running local models or heavy compute.
- Use one `mktemp -d` folder per task and delete it before Done.
- Reuse one app, server or browser session; stop yours except the preview.
- Merge ordinary changes to `main` and run documented apply steps.
- Pause for review before large, complex or live infrastructure changes.
- Return checkouts to `main` after delivery.
- Before Done, remove your own worktrees and branches once verified in their
  target pushed branch, saving uncommitted and useful git-ignored files.

## Orca & Delegation

- Work on Mercury, or the Mac only when needed or Mercury is unavailable; push
  branches early.
- Keep one orchestrator per project, in its main checkout: it makes trivial
  edits directly and gives other work to workers in worktrees.
- Dispatched workers, task-worktree agents, automations and quick commands
  (unless their prompt authorises worker dispatch) do their own task; workers
  never start workers.
- Load `orca-workflow` before creating or removing worktrees, starting workers
  or coordinating across sessions.
