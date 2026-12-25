# Maintain Homelab

Use maintain-systems with the homelab repository's inventory, using the current homelab checkout or ~/Projects/homelab. Check live hosts, services, backup results and freshness.

Check every host for pending updates without installing them, including Mars (wake it through Home Assistant), staged host images, Home Assistant's update entities, Talos, Kubernetes, TrueNAS and its apps, UniFi and open Renovate updates. On Mars also check AppImages against their dotfiles pins, Steam, the game launchers and the distrobox. List every one in its own "Updates" section, installed → available, or say there are none and name anything not checked.

Then use maintain-unifi on the connected controller, confirm the site and check repository-managed settings against their owner in the same homelab checkout.
