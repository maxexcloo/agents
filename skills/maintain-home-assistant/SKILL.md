---
name: maintain-home-assistant
description: Audit or complete a requested Home Assistant maintenance pass covering configuration correctness, behavioural risk, updates, organisation and cleanup. Exclude individual automation edits, targeted troubleshooting and custom integration development.
---

# Maintain Home Assistant

Read `skill://home-assistant-best-practices/SKILL.md` from the Home Assistant
MCP server first (it covers native triggers/helpers, templates, automation
modes, `device_id`, backups and the generic rename workflow). This skill adds
the audit workflow and local conventions.

## Inventory & Tools

Discover current tool schemas, follow `has_more`/`next_offset` pagination and
treat errors or partial results as gaps. Entity search alone misses stored
helpers, devices and consumers.

- Collect devices, entities, areas, floors, categories, labels, dashboards and
  integrations, including `created_at` and `modified_at` timestamps to spot
  newly added or recently changed items.
- Collect helpers via `ha_config_list_helpers(helper_type="all", limit=200)`
  where supported, otherwise query storage and config-entry helpers separately.
- Check Repairs via `ha_get_system_health(include="repairs")` before and after
  changes; check config via `include="config_check"` after config edits.
- Key tools: `ha_get_device`, `ha_config_get_dashboard(query=...)`,
  `ha_get_automation_traces`, `ha_get_history`, `ha_get_state`,
  `ha_get_entity`, `ha_search` and `ha_set_entity`.

## Audit Focus

Judge against this home's own policy (discovered from the system), never
another home's taxonomy. Name the entity and cite the config field, trace,
state, Repair or log. Run every section in order, including Organisation &
Bloat:

1. **Correctness:** active Repairs (recheck if older than the latest change),
   broken entity/service/field references in callable automations, scripts,
   scenes, helpers or dashboards, missing helpers, runtime trace errors,
   triggers on persistently unavailable entities and failing integrations
   (ignoring deliberately disabled or powered-off ones). Automations that
   recover state at startup need a trigger that works at startup. Just after a
   restart, initialising entities and cleared traces are not faults; judge
   freshness from report timestamps.
2. **Behavioural Risk:** conflicting writers to the same target, overly
   broad area/group targets, commands or data the target does not support, modes
   or overrides with no reliable off-path, routine steps whose intermediate
   state sets off other automations (cleanup usually goes last), misleading
   descriptions, inconsistent sibling automations and wrong notification
   recipients. For buttons, remotes and webhooks, compare recent real events and
   timing with what the automation or blueprint version expects on every
   gesture path (single, double, hold, release).
3. **Updates (when requested):** compare installed versions against official
   release notes for core, apps, integrations, HACS, blueprints and firmware;
   note required reloads and affected automations. ESPHome firmware follows
   `esphome/AGENTS.md`.
4. **Organisation & Bloat:** run a full device and entity registry pass for
   generated-dashboard visibility (`entity_category`, `hidden_by`,
   `disabled_by`, `unavailable`/`unknown` state, device association and
   effective area), newly added or modified entities showing unexpectedly,
   sibling device inconsistencies (entities enabled, hidden or named
   differently across the same integration or model), local friendly-name and
   Title Case conventions, area/floor assignments that dashboards or targeting
   rely on, oversized, near-empty or split categories and labels where the home
   uses them, inconsistent hiding/icons, voice exposure (check directly—registry
   metadata does not show it), unused/duplicate entities or stale disabled
   automations, and orphaned or accumulating devices (deletion candidates, not
   auto-safe). Do not rename entity IDs for looks, though flag entity IDs that
   break sibling prefix conventions; if the home regenerates entity IDs, read
   expected IDs via `config/entity_registry/get_automatic_entity_ids` and fix
   integration-side source names instead.

## Changes & Verification

- Fetch current config and pass `config_hash` where supported; registry edits
  have no hash, so save the inverse and edit narrowly.
- Before deleting or renaming, trace internal consumers (including area sensor
  registry settings, scenes, helpers and dashboards) and consider external
  consumers (voice, manual use, history).
- Treat any display-name change that can regenerate entity IDs as a rename and
  read back the ID. Confirm tools can update every consumer before renaming;
  note that a rename briefly marks the entity unavailable and can fire loose
  state triggers.
- Read back saved changes, search consumers for old entity-bounded references
  and exercise affected scenarios through their real triggers (manual action
  runs and config checks do not test triggers or timing). Metadata-only edits
  need no restart.
- Confirm no new Repairs or unintended voice exposure changes appeared.
