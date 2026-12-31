# Maintain 1Password

Scope: the vaults the signed-in account can reach. Audit first, then propose renames, merges and removals with their consumers and wait for approval before changing items. Keep secret values out of context.

Check owning-repo and `maxexcloo/ops` issues first; lead with proven risks, separate fixes from suggestions, report naming drift, skip nitpicks ("Nothing needs changing" is good).

## Discover

- Use metadata only; check item-detail response schemas before reading them so credentials stay out of context.
- Separate repository-generated items (`Homelab`, `Kubelab SYD`) from non-interactive machine access (`Automation`) and manual credentials or service-account and API-key owner records (`Ops`). Fix repository-generated fields at source and do not overwrite one ownership class to repair the other.
- The `homelab` repository (OpenTofu) generates `Homelab` items, `Platform:` items in cluster vaults and some `Automation` items; the `kubelab` item reconciler (`platform/secrets/onepassword-items`) creates `App:` and `Platform:` items, fields and route URLs in cluster vaults. Change their titles, fields, URLs and tags in that repository, never in 1Password.
- Trace consumers across apps, deployments, CI and shared accounts—absence from one repository does not prove an item is unused, and consumers reference titles and field labels, so renames update every reference together.
- Compare suspected duplicates by metadata, history and consumers, and name the one to keep before proposing a merge or removal.

## Naming

- Title items `<Kind>: <Subject>` (such as `App: <name>`, `Platform: <name>`, `GitHub: <name>`) without repeating the vault or cluster scope in titles or tags.
- Reference items by title where supported; use the item ID with a comment naming the title where `op://` rejects `:` or where titles may change (such as Fnox).
- Upstream API keys: `provider-<provider>[-<number>]-api-key`; access tokens: `provider-<provider>[-<number>]-<token-type>-token` (in the consuming app's item).
- Gateway client keys: `virtual-key-<consumer>`; admin keys: `master-key` (in the gateway's item).
- Keep descriptive names for application, database and sign-in secrets.
- Use Login items so standard fields (username, password, website) sit above alphabetically sorted custom sections and peer fields. Group custom fields by purpose (OAuth/OIDC under `Authentication`), remove empty groups and preserve standard fields/URLs/labels/primary flags.
- Populate and correct service URLs on manual items from the owning inventory, following the `tooling-standards` address rules; report wrong URLs on generated items against `homelab` or `kubelab`.
- Review unnecessary custom fields without removing required generated metadata.

## Reconcile & Verify

- Compare required fields and scopes against each consumer's schema, reread metadata before editing, verify saved items and consumers, and verify a replacement and its consumers before deleting an authorised legacy item.
- Run authorised login checks only to verify reconciliation: use bounded attempts, stop on lockout/rate limits and verify an authenticated call against the intended endpoint (password login does not verify SSO).
