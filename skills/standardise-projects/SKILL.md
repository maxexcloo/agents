---
name: standardise-projects
description: Audit or align software repositories with the owner's standards for structure, tooling, instruction layers and GitHub settings when a standards review or alignment pass is requested. Exclude ordinary project setup, feature development, targeted fixes, routine maintenance and issue, PR or CI work.
---

# Standardise Projects

Align repositories with the standards in the global `AGENTS.md`,
[Tooling Standards](references/tooling.md) and their sibling projects in
`~/Projects`. Deviations are alignment items, not defects: list them briefly,
grouped by repository, and leave a deviation alone when it has a reason or
changing it would only churn.

## Repository

- Inventory with `git ls-files`, including manifests, CI, generated inputs and
  documented operations. Inspect specific untracked paths only when relevant and
  in scope. For repositories without tooling, check content and links and stop.
- Keep a tool when its use is uncertain. Check the current tree before
  dismissing an alert about a deleted manifest as stale.
- Patches and overrides must fail when upstream assumptions stop matching; a
  native failure, such as `git apply`'s, is enough.
- Delete project `AGENTS.md` and README text that repeats global rules or
  another file.
- Do not vendor third-party code; consume it as a package or a pinned
  dependency. Replace vendored copies with their package; where upstream
  publishes none, report the copy as a question.
- Preserve licences and legal text. New projects without an overriding
  requirement use canonical AGPL-3.0.
- Remove explicit defaults only after checking effective behaviour; keep values
  that state policy or platform differences.
- Read only the tooling sections relevant to the project.

## GitHub Settings

- Cover descriptions and topics, merge and branch policy, security controls and
  hosting within the requested scope.
- When discovering repositories, paginate the listing. Skip archives and forks
  unless asked, and read each in-scope repository's detail endpoint. Null
  fields, plan limits and missing permissions are evidence gaps, not disabled
  features.
- Check consumers, such as integration manifests, before disabling Issues,
  Discussions, Pages, Projects or Wiki.
- Keep Dependabot alerts on for own repositories, where Renovate reads them to
  raise security PRs, and off for forks, where Renovate does not run; leave an
  upstream `dependabot.yml` in place. Keep Dependabot security update PRs off
  everywhere, since Renovate owns dependency PRs. Read and set them with
  `gh api` `GET`, `PUT` or `DELETE` on
  `repos/<owner>/<repo>/vulnerability-alerts` (`GET` returns 204 when on and
  404 when off) and `repos/<owner>/<repo>/automated-security-fixes`.
- Treat visibility, access and hosting changes as explicit decisions. Reread
  settings before patching; topic updates replace the whole set. Read settings
  back after changing them.
