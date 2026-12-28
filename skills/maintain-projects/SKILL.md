---
name: maintain-projects
description: Audit or complete a requested software repository maintenance or standards pass covering issues, PRs, CI, updates, structure, tooling, instruction layers and GitHub settings. Exclude individual bug fixes, targeted CI repairs, ordinary project setup and feature development.
---

# Maintain Projects

Find what is broken, pending or needlessly complex, then align the repository
with global `AGENTS.md`, [Tooling Standards](references/tooling.md) and sibling
projects in `~/Projects`. Deviations are alignment items, not defects: leave
them alone when they have a reason or changing them would only churn. Skip steps
whose tooling is absent.

For tiny or static repos with no open issues, PRs or recent CI failures, check
content and links quickly and stop; do not add boilerplate README sections or
churn working files for cosmetic tweaks.

Check open issues in the owning repository and `maxexcloo/ops` first. Lead with
broken or risky findings, with evidence and impact, and keep applied fixes
distinct from suggestions. Skip stylistic nitpicks; "Nothing needs changing" is
a good result.

## Inventory

1. Open issues and PRs (check existing PRs before duplicating a fix). Pass
   `-R owner/repo` to `gh` in forks, which otherwise target the parent.
2. Recent CI failures on the default branch.
3. Pending updates: Renovate PRs, the Dependency Dashboard issue and embedded
   versions Renovate misses. Confirm the dashboard detects each dependency.
   Review failed automerges and major upgrades; keep version declarations, CI
   matrices and runtime setup consistent when updating.
4. Merged work not yet released or deployed, where the project ships releases.
5. Fix the batch found at the start; leave unrelated discoveries for the next
   pass.

## Standards

- Read only the tooling sections relevant to the project; keep a tool when its
  use is uncertain.
- Flag needless complexity: legacy shims, hard-coded copies of values with a
  real source of truth, and docs or comments that only narrate.
- Patches and overrides must fail natively when upstream assumptions drift
  (such as `git apply`).
- Do not vendor third-party code; consume it as a package or pinned dependency.
  Where upstream publishes none, report the vendored copy as a question.
- Remove duplicated text between `AGENTS.md`, `README.md` and global rules.
- Preserve licences and legal text; new projects without an overriding
  requirement use canonical AGPL-3.0.
- Remove explicit defaults only after checking effective behaviour; keep values
  that document policy or platform differences.

## GitHub Settings

- Check descriptions, topics, and merge and branch settings against sibling
  projects.
- Paginate repository listings, skip archives and forks unless asked and read
  each repository's detail endpoint. Null fields, plan limits and missing
  permissions are evidence gaps, not disabled features.
- Check consumers (such as integration manifests) before disabling Issues,
  Discussions, Pages, Projects or Wiki.
- Keep Dependabot alerts on for own repos (Renovate reads them) and off for
  forks (leave an upstream `dependabot.yml` in place). Keep Dependabot security
  update PRs off everywhere (Renovate owns dependency PRs). Manage via `gh api`
  (`GET`/`PUT`/`DELETE`) on `repos/<owner>/<repo>/vulnerability-alerts` (204
  on, 404 off) and `repos/<owner>/<repo>/automated-security-fixes`.
- Treat visibility, access and hosting changes as explicit decisions. Reread
  settings before patching (topic updates replace the full set) and read them
  back afterwards.

## Fix & Verify

- Reproduce failures with the real producer payload and consumer path; use a
  clean build when caches could hide missing dependencies.
- When checks use shared configuration or Actions, verify against the revision
  CI uses, not only a local copy.
- In forks, align with upstream only when the project's `AGENTS.md` says it
  tracks one, keep portable fixes separate from local config and verify no local
  behaviour was lost. History rewrites need authorisation: note original commit
  IDs first and push with `--force-with-lease=<ref>:<expected-commit>`.
