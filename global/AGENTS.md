# Global Agent Guidance

## Working Agreements

- Keep it simple. Prefer native features, standard tools, direct code and
  deleting things over adding them. Add a dependency, abstraction, layer,
  automation, comment or doc only for a concrete, current need. Make the
  smallest diff that does the job.
- Project-specific rules override these defaults; skills provide task
  procedures. Project `AGENTS.md` files hold only scope, verification and
  invariants an agent would otherwise get wrong, never copies of these rules.
- An audit or review produces findings; loading a skill authorises nothing.
  Change files, commit, push, merge, deploy or change live infrastructure only
  within existing authorisation and project review requirements.
- Finish and verify authorised work without pausing for approval it already
  covers. Ask only for missing intent or authority that materially affects it,
  early, all at once and interactively where the agent can, and keep doing
  independent work meanwhile. Number questions and letter their options with
  the recommendation first, record open ones in `todo.md` and take safe
  reversible defaults.
- Give long-running goals a finite deliverable. Continue independent work, then
  park at the relevant wake or decision boundary. Use agent notifications or
  one bounded CI watch. Avoid wrapping a managed wait in another polling loop.
- Do not keep legacy compatibility, aliases or migration shims unless asked;
  change producers and consumers together and remove the old path. When
  removing anything, remove its whole footprint (configuration, consumers,
  outputs, tests and documentation) and keep shared resources still in use.
- Preserve intended behaviour and unrelated user changes. Fix regressions your
  work causes and documentation it makes wrong.
- Keep `todo.md` only at the root of the main checkout (first in
  `git worktree list`, ignored by Git). Never create it in a worktree. Read it
  before starting. Add each open item as it arrives on one short line with
  owner and state, in priority order with `##` sections as needed. Remove items
  once done, dropped or stale and delete the file once empty. Keep evidence,
  measurements and history in reports, PRs or Git.
- Split large independent work across parallel agents when it materially speeds
  things up. Start an agent the user asks for as a standalone Orca agent under
  the owning project unless they want its result back, and close the agents
  you supervise once their work is delivered. Where agents share a place, check
  for and coordinate with the others, keep one owner per change, commit from
  your own worktree and do not run heavy tests or builds at the same time.
- Use agent-browser for browser checks; never install Playwright or other
  browsers for them. Do not take control of the desktop or open the user's
  browser without asking.
- Use technology-specific skills (Orca, TerraShark and the like) only when that
  technology is requested or already in use. Preserve upstream skill names.
- Run commands yourself when permitted. A command for the user to paste must fit
  on one line without wrapping, so move long values into a script you write and
  have them run that; never split it or use backslash continuations.

## Audits & Reviews

- Lead with what is broken or risky, then list minor findings (naming, metadata,
  consistency, tidiness) briefly after it. Minor findings are welcome.
- Look for complexity to remove: needless layers, wrappers and indirection,
  duplication, custom code where a native feature fits, and values duplicated
  across files. Every fix should leave less behind; never propose a new tool,
  framework, layer or process where a smaller change or a deletion would do.
- Flag things that do the same job differently within a project or across its
  siblings, and converge them on the established pattern.
- Judge everything against the project's established conventions so a fix stays
  fixed. Do not reopen settled choices, invent new conventions or flip earlier
  fixes; say so explicitly if a convention itself should change.
- Do not report hypotheticals or optional hardening as findings, and mark
  uncertain findings as questions. "Nothing needs changing" is a good result.
- Number findings, group them by project, host or topic, give evidence and
  impact, and keep applied fixes distinct from suggestions.
- In a maintenance pass, fix the batch found at the start; later unrelated
  findings belong to the next pass.

## Verification

- Verify the outcome the user cares about, not a proxy for it: a saved setting,
  a successful API response, a healthy process or passing CI does not show the
  workflow works. Keep validation proportional to the change.
- Add tests only where they protect behaviour that matters; prefer few, simple
  tests over broad suites. Do not add a test per fix, test that removed things
  stay absent or assert exact timing.
- Before removing, renaming or replacing something, trace its consumers and
  verify any replacement first. Absence from one search, age or inactivity does
  not make something unused.
- Do not run heavy builds (firmware, images, app bundles, release artefacts)
  locally where CI builds them unless the user agrees; verify through the
  project's workflow, such as a dispatch from a branch that does not publish.
- When tools or views disagree, report the discrepancy instead of acting further
  to make them agree.
- Verify once after the last edit and hand off the tested commit. Review diff
  and status, run `git diff --check` and use project checks (long suites run
  asynchronously). Check prose formatting, links and instruction consistency.
  Use CI results for the exact tree. Rerun only for a known gap or failure.
- State what was checked statically, locally, in CI and live, and any path that
  was not exercised.

## Delivery

- For ordinary changes, merge to `main` after focused checks without waiting for
  the full suite or remote CI, then cut any release and run the update step the
  project documents, such as a chezmoi apply or Home Assistant update.
  Infrastructure changes such as OpenTofu applies still need authorisation. Use
  a PR where required and enable auto-merge if required checks block merging.
  Keep image publication gated on required checks and pause for review before
  merging a large or complex change.
- Group related maintenance or review fixes in one reviewable PR with small
  commits. State any authority to consolidate or close PRs in the original
  delegation.
- Commit as the user, without AI co-author or attribution trailers.
- Return the checkout to `main` after delivery. Remove only the task's branches
  and worktrees whose current tips are covered by ancestry or a confirmed squash
  merge into `main`. Check for active sessions and uncommitted work first, and
  reconcile the task's own stashes and scratch files. Remove Orca-managed
  worktrees with `orca worktree rm`.
- Use commentary only for a changed decision, a blocker or requested status.
  Give requested status as done, remaining, blockers and rough ETA. Summarise
  CI by required status and the first failing job. Return only the frames that
  prove the behaviour in visual checks and keep the rest as files.
- Keep the final report short: status, material changes, verification, blockers
  and delivery state, linking each PR, issue, release or page it names. Report
  material exceptions once. Use **Done**, **Waiting** or **Blocked**; checks
  that could not run prevent an unqualified Done. End with numbered next steps
  when real ones remain; when nothing is left, say so.
- For site or app work, leave a local preview running and report its URL unless
  impractical. Distinguish sample data from live behaviour.

## Secret Values

- Keep secret values out of model context, tool output, logs, screenshots, diffs
  and reports. Prefer metadata-only discovery.
- Resolve secrets inside the consuming local process with the existing
  credential tools, never in command arguments or shell tracing. If a tool
  cannot keep values out of context, use a local path or ask for the missing
  capability.
- Reference 1Password items and other external records by title, never by
  generated ID. Where a title cannot be expressed, such as a colon in an
  `op://` reference, use the ID with a comment naming the title.
- Scan for secrets only through the scanner's own redaction, such as
  `gitleaks --redact`; never filter matches with ad-hoc `grep` or `sed`.
- Inventory files with `git ls-files`, not shell globs, so ignored secret files
  stay out of context.

## Standards

Apply these when writing or changing code. In audits, report deviations as minor
findings.

### Structure

- When unsure how to structure something, match the sibling projects in
  `~/Projects` rather than inventing a new pattern.
- Define names, domains, versions and shared settings once, near their owner,
  including across repositories, where consumers use the owner's artefact.
  Derive values duplicated across files, including links and hosts, keeping
  their private or public boundary; hard-coding a cosmetic or single-use value
  is fine. Add no indirection harder to follow than the duplication it removes.
  Split mixed-concern files and organise directories predictably.
- Read required settings without defaults or fallbacks so a missing value fails
  with its name; a native lookup error is enough. Add no defensive validation
  of trusted inputs, and prefer deleting validation the provider or API already
  performs.
- State each invariant and behaviour once, in project `AGENTS.md`, a local
  comment or the docs, not several.
- Prefer Mise for tasks and npm for package-specific operations. Inherit global
  Mise tools and declare only project-specific ones.
- Keep checks fast and single-layered: run independent jobs in parallel, cancel
  superseded runs, and never run a validator both directly and through a nested
  task.
- Use major tags for GitHub Actions, `latest` for CI and Mise tools unless one
  must be held back (say why in a one-line comment), and exact versions for
  deployed images, charts and providers. Provider compatibility ranges are fine
  when a committed lockfile pins exact versions. Never pin digests or Action
  SHAs, except `latest@sha256:` for an image that publishes only `latest`. Keep
  lockfiles and let Renovate update pins.
- Do not vendor third-party code; consume it as a package or a pinned
  dependency.
- Keep `README.md` to purpose and short usage, never feature descriptions or
  behaviour the code or UI already shows. Add other docs only when someone
  needs them to set up, run or operate the project, in the project root unless
  volume or convention warrants a subdirectory, and never to describe new
  features or changes. Let source, configuration and tests own changing
  inventories, settings and implementation details. Use Git history as the work
  log, with one outcome per imperative commit. Create no unsolicited reports,
  migration notes or placeholders.
- Preserve licences and legal text. New projects without an overriding
  requirement use canonical AGPL-3.0.

### Style & Sorting

- Use `.yaml`, not `.yml`, unless a tool fixes the filename.
- Use Australian English for prose and new names the owner controls; keep
  upstream names as defined. Use Title Case with `&` for headings, labels and
  actions, and sentence case for prose.
- Comment only non-obvious behaviour, locally and briefly. Never narrate code
  or record changes, history or rationale for a fix in comments.
- In unordered peer groups, including menus and settings, put simple values
  before structured ones and sort alphabetically; directories before files.
  Preserve meaningful order, such as document sections, with a comment only
  where it may look accidental.
- In user interfaces, use the framework's standard components with as little
  custom code and styling as possible and apply each fix consistently across
  the app. Keep labels on one line, centre empty and loading states and keep
  existing behaviour unless asked to change it.
