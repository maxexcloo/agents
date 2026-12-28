---
name: standardise-1password
description: Audit or reconcile 1Password vault organisation, item naming, fields, duplicates and credential consumers when a vault review or reconciliation is requested. Keep secret values out of context. Exclude standalone credential retrieval and login checks.
---

# Standardise 1Password

Check open issues in the owning repository and `maxexcloo/ops` first. Lead with
broken or risky findings, with evidence and impact, and keep applied fixes
distinct from suggestions. Skip stylistic nitpicks, but report naming drift;
"Nothing needs changing" is a good result.

## Discover

- Use metadata only; check item-detail response schemas before reading them so
  credentials stay out of context.
- Separate repository-generated fields (fix at source) from manual credentials.
- Trace consumers across apps, deployments, CI and shared accounts—consumers
  reference titles and field labels, so renames update every reference
  together.
- Compare suspected duplicates by metadata, history and consumers, and name the
  one to keep before proposing a merge or removal.

## Naming

- Reference items by title, never generated ID. Where a title cannot be
  expressed (such as a colon in an `op://` reference), use the ID with a
  comment naming the title.
- Upstream API keys: `provider-<provider>[-<number>]-api-key`; access tokens:
  `provider-<provider>[-<number>]-<token-type>-token` (in the consuming app's
  item).
- Gateway client keys: `virtual-key-<consumer>`; admin keys: `master-key` (in
  the gateway's item).
- Keep descriptive names for application, database and sign-in secrets.
- Group custom fields by purpose (OAuth/OIDC under `Authentication`), remove
  empty groups, preserve standard fields/URLs/labels/primary flags and do not
  repeat the vault scope in titles or tags.

## Reconcile & Verify

- Compare required fields and scopes against each consumer's schema, reread
  metadata before editing and verify saved items and consumers.
- Run authorised login checks only to verify reconciliation: use bounded
  attempts, stop on lockout/rate limits and verify an authenticated call
  against the intended endpoint (password login does not verify SSO).
