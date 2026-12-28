---
name: maintain-systems
description: Audit or complete a requested maintenance pass for live hosts, services, storage, backups and synchronisation. Exclude individual operational commands, targeted troubleshooting and repository or Home Assistant configuration maintenance.
---

# Maintain Systems

Check open issues in the owning repository and `maxexcloo/ops` first. Lead with
broken or risky findings, with evidence and impact, and keep applied fixes
distinct from suggestions. Skip stylistic nitpicks; "Nothing needs changing" is
a good result.

## Inventory

1. Current faults in services, storage, backups and sync jobs—separated from
   historical errors and hosts expected to be offline.
2. Host health: disk and pool capacity, failed units, out-of-memory kills,
   unexpected restarts, pending reboots and certificates close to expiry.
3. Backups: age of the last successful run for each job against its schedule,
   not just whether the job exists.
4. Kubernetes: node and workload health, and Flux sources and reconciliations
   that are failing, suspended or behind `main`.
5. Pending updates, without installing: check everything in the repository's
   inventory, including software outside the main package manager and sleeping
   hosts (wake them). Compare what is running with the latest upstream release,
   as updaters and Renovate can lag, and search shell and session history for
   manual installs the inventory misses. List each as installed → available, or
   say there are none, and name anything not checked.
6. Requested updates: read release notes for migrations and restarts first.

## Fix & Verify

- Fix each setting at its owner (repository, platform, package or application)
  so the next deployment does not revert it.
- Keep one installation owner per tool and leave system interpreters untouched.
- Trace data, mounts, snapshots, backups and sync consumers before moving or
  removing anything. Keep large or shared runtime data outside repositories and
  never let repository defaults overwrite live data.
- Preserve administrative access across network or auth changes, keep downtime
  proportional and verify the affected workflow from its client.
- Do not add unrequested backup layers, automation or shared resources.
