---
name: maintain-unifi
description: Audit or complete a requested UniFi Network maintenance pass covering device health, client naming and configuration, network settings and cleanup. Exclude individual network changes, targeted troubleshooting and MCP implementation work.
---

# Maintain UniFi

Check open issues in the owning repository and `maxexcloo/ops` first. Lead with
broken or risky findings, with evidence and impact, and keep applied fixes
distinct from suggestions. Skip stylistic nitpicks, but report naming drift;
"Nothing needs changing" is a good result.

## Inventory

- Discover the controller, site and current tool schemas. Change
  repository-managed settings (names, reservations, interfaces) in their owning
  repo so deployments do not revert them.
- Key every device and client by MAC, never display name, vendor guess or IP.
  Keep explicit device exclusions throughout.
- Adopted/pending devices, active clients, saved clients and offline history
  are separate inventories; follow pagination and time filters and note what
  each source covered.

## Review

- Lead with current faults, separated from idle clients or intentionally unused
  ports. Join history with a fresh active list before calling anything offline
  or ongoing.
- List pending firmware and application updates with relevant release notes;
  install them only when requested.
- Tell missing configuration apart from defaults and sparse metadata.
- Check naming against the local inventory (and Home Assistant's device
  registry when asked). Resolve ambiguous matches before renaming; one device
  may appear under several MACs/interfaces.
- Review effective WLAN, VLAN and firewall rules against intended access, not
  dormant/legacy fields. Network separation is not isolation unless routing
  rules enforce it; preserve required integrations and accepted exceptions.

## Clean Up & Verify

- Tie each approved rename or removal to its MAC and know what it affects;
  sparse metadata alone is no reason to remove a client.
- Check credential scope per operation (read access does not imply write or
  history access) and do not drift into MCP implementation work.
- Read changes back against fresh active, saved and offline-history
  inventories.
