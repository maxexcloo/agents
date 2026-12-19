---
name: standardise-projects
description: Audit or align software repositories with the owner's standards for structure, tooling, instruction layers and GitHub settings when a standards review or alignment pass is requested. Exclude ordinary project setup, feature development, targeted fixes, routine maintenance and issue, PR or CI work.
---

# Standardise Projects

Align repositories with global `AGENTS.md`,
[Tooling Standards](references/tooling.md) and sibling projects in
`~/Projects`. Deviations are alignment items, not defects: leave them alone
when they have a reason or changing them would only churn.

For tiny or static repositories without tooling, check content and links
quickly and stop; do not add boilerplate README sections or churn working files
for cosmetic tweaks.

## Repository

- Read only the tooling sections relevant to the project; keep a tool when its
  use is uncertain.
- Patches and overrides must fail natively when upstream assumptions drift
  (such as `git apply`).
- Do not vendor third-party code; consume it as a package or pinned dependency.
  Where upstream publishes none, report the vendored copy as a question.
- Preserve licences and legal text; new projects without an overriding
  requirement use canonical AGPL-3.0.
- Remove explicit defaults only after checking effective behaviour; keep values
  that document policy or platform differences.

## GitHub Settings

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
