---
name: maintain-projects
description: Audit or complete a requested software repository maintenance pass covering issues, PRs, CI and updates. Exclude individual bug fixes, targeted CI repairs and feature development.
---

# Maintain Projects

Find what is broken, pending or needlessly complex. Deliberate standards
alignment is `standardise-projects`. Skip steps whose tooling is absent.

For tiny or static repos with no open issues, PRs or recent CI failures, do a
quick check and stop rather than deep-auditing.

## Inventory

1. Open issues and PRs (check existing PRs before duplicating a fix). Pass
   `-R owner/repo` to `gh` in forks, which otherwise target the parent.
2. Recent CI failures on the default branch.
3. Pending updates: Renovate PRs, the Dependency Dashboard issue and embedded
   versions Renovate misses. Review failed automerges and major upgrades; keep
   version declarations, CI matrices and runtime setup consistent when updating.
4. Fix the batch found at the start; leave unrelated discoveries for the next
   pass.

## Fix & Verify

- Reproduce failures with the real producer payload and consumer path; use a
  clean build when caches could hide missing dependencies.
- When checks use shared configuration or Actions, verify against the revision
  CI uses, not only a local copy.
- In forks, keep only our intended code changes—align with upstream only when
  the project's `AGENTS.md` says it tracks one, keep portable fixes separate
  from local config and verify no local behaviour was lost. History rewrites
  need authorisation: note original commit IDs first and push with
  `--force-with-lease=<ref>:<expected-commit>`.
