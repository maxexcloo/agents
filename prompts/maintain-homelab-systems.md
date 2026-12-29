# Maintain Homelab

Scope: the current homelab checkout or `~/Projects/homelab`, then the connected UniFi controller (confirm the site and check repository-managed settings against that checkout).

Check open issues in the owning repository and `maxexcloo/ops` first. Lead with broken or risky findings, with evidence and impact, and keep applied fixes distinct from suggestions. Skip stylistic nitpicks, but report UniFi naming drift; "Nothing needs changing" is a good result.

Check everything in the pending-updates inventory in `homelab/AGENTS.md` without installing anything, and report the results in their own "Updates" section.

## Systems Inventory

1. Current faults in services, storage, backups and sync jobs—separated from historical errors and hosts expected to be offline.
2. Host health: disk and pool capacity, failed units, out-of-memory kills, unexpected restarts, pending reboots and certificates close to expiry.
3. Backups: age of the last successful run for each job against its schedule, not just whether the job exists.
4. Kubernetes: node and workload health, and Flux sources and reconciliations that are failing, suspended or behind `main`.
5. Pending updates, without installing: check everything in the repository's inventory, including software outside the main package manager and sleeping hosts (wake them). Compare what is running with the latest upstream release, as updaters and Renovate can lag, and search shell and session history for manual installs the inventory misses. List each as installed → available, or say there are none, and name anything not checked.
6. Requested updates: read release notes for migrations and restarts first.

## Systems Fix & Verify

- Fix each setting at its owner (repository, platform, package or application) so the next deployment does not revert it.
- Keep one installation owner per tool and leave system interpreters untouched.
- Trace data, mounts, snapshots, backups and sync consumers before moving or removing anything. Keep large or shared runtime data outside repositories and never let repository defaults overwrite live data.
- Preserve administrative access across network or auth changes, keep downtime proportional and verify the affected workflow from its client.
- Do not add unrequested backup layers, automation or shared resources.

## UniFi Inventory & Review

- Discover the controller, site and current tool schemas. Change repository-managed settings (names, reservations, interfaces) in their owning repo so deployments do not revert them.
- Key every device and client by MAC, never display name, vendor guess or IP. Keep explicit device exclusions throughout.
- Adopted/pending devices, active clients, saved clients and offline history are separate inventories; follow pagination and time filters and note what each source covered.
- Lead with current faults, separated from idle clients or intentionally unused ports. Join history with a fresh active list before calling anything offline or ongoing.
- List pending firmware and application updates with relevant release notes; install them only when requested.
- Tell missing configuration apart from defaults and sparse metadata.
- Check naming against the local inventory (and Home Assistant's device registry when asked). Resolve ambiguous matches before renaming; one device may appear under several MACs/interfaces.
- Review effective WLAN, VLAN and firewall rules against intended access, not dormant/legacy fields. Network separation is not isolation unless routing rules enforce it; preserve required integrations and accepted exceptions.

## UniFi Clean Up & Verify

- Tie each approved rename or removal to its MAC and know what it affects; sparse metadata alone is no reason to remove a client.
- Check credential scope per operation (read access does not imply write or history access) and do not drift into MCP implementation work.
- Read changes back against fresh active, saved and offline-history inventories.
