# Maintain Homelab

Use maintain-systems with the homelab repository's inventory, using the current homelab checkout or ~/Projects/homelab. Check live hosts, services, backup results and freshness.

Check every host for pending updates without installing them—including Mars (wake it through Home Assistant and include the extra Mars software listed in `homelab/AGENTS.md`), staged host images, Home Assistant's update entities, Talos, Kubernetes, TrueNAS and its apps, UniFi, TRMNL panel firmware and open Renovate updates. For the panels, run `mise run upload --check` in ~/Projects/trmnl-builds, never without `--check` unless I ask for the updates to be installed. Set `KUROSHIRO_URL` to a temporary `kubectl --context syd -n kuroshiro port-forward service/kuroshiro <free port>:3000`, which bypasses the sign-in proxy, and stop it afterwards. List every one in its own "Updates" section, installed → available, or say there are none and name anything not checked.

Then use maintain-unifi on the connected controller, confirm the site and check repository-managed settings against their owner in the same homelab checkout.
