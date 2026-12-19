---
name: maintain-systems
description: Audit or complete a requested maintenance pass for live hosts, services, storage, backups and synchronisation. Exclude individual operational commands, targeted troubleshooting and repository or Home Assistant configuration maintenance.
---

# Maintain Systems

## Inventory

1. Current faults in services, storage, backups and sync jobs—separated from
   historical errors and hosts expected to be offline.
2. Requested updates: compare installed versions against release notes for
   migrations and restarts.

## Fix & Verify

- Fix each setting at its owner (repository, platform, package or application)
  so the next deployment does not revert it.
- Keep one installation owner per tool and leave system interpreters untouched.
- Trace data, mounts, snapshots, backups and sync consumers before moving or
  removing anything. Keep large or shared runtime data outside repositories and
  never let repository defaults overwrite live data.
- Preserve administrative access across network or auth changes, keep downtime
  proportional and verify the affected workflow from its client.
