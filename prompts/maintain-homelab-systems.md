# Maintain Homelab

Use maintain-systems with the homelab repository's inventory, using the current homelab checkout or ~/Projects/homelab. Check live hosts, services, backup results and freshness.

Check for pending updates without installing them: staged host images, TrueNAS and its apps, Home Assistant and its apps, Talos, Kubernetes, UniFi and open Renovate updates. Compare running versions with the latest upstream releases, as Renovate can lag. List every one in its own "Updates" section, installed → available, or say there are none and name anything not checked.

Then use maintain-unifi on the connected controller, confirm the site and check repository-managed settings against their owner in the same homelab checkout.
