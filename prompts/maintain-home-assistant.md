# Maintain Home Assistant

Confirm the configuration owner of the connected Home Assistant instance first. Read `skill://home-assistant-best-practices/SKILL.md` from the Home Assistant MCP server first (it covers native triggers/helpers, templates, automation modes, `device_id`, backups and the generic rename workflow).

Check owning-repo and `maxexcloo/ops` issues first; lead with proven risks, separate fixes from suggestions, report naming and visibility drift, skip nitpicks ("Nothing needs changing" is good).

A local policy choice is not a bug, and an active Repair, missing entity or unusual mode is evidence to investigate, not a severity. Rank safety, security, leaks, locks, alarms, presence, backups and critical notifications above broken room routines, then dashboard or optional-target issues, then cosmetic drift.

## Inventory & Tools

Discover current tool schemas, follow pagination and treat errors or partial results as gaps. Entity search alone misses helpers, devices and consumers.

- Collect devices, entities, areas, floors, categories, labels, dashboards and integrations, including created and modified timestamps to spot newly added or recently changed items.
- Collect both storage and config-entry helpers (groups, min/max, templates, thresholds, time-of-day, switch-as-X and utility meters).
- Check Repairs before and after changes, and run a config check after config edits.

## Audit Focus

Judge against this home's own policy (discovered from the system), never another home's taxonomy. Name the entity and cite the config field, trace, state, Repair or log. Run every section in order, including Organisation & Bloat:

1. **Correctness:** active Repairs (recheck if older than the latest change), broken entity/service/field references in callable automations, scripts, scenes, helpers or dashboards, missing helpers, runtime trace errors, triggers on persistently unavailable entities and failing integrations (ignoring deliberately disabled or powered-off ones). Automations that recover state at startup need a trigger that works at startup. Just after a restart, initialising entities and cleared traces are not faults; judge freshness from report timestamps. Recreate a missing helper only once its intended configuration is known; if it was renamed, update the reference instead. An entity unchanged since boot or brief aggregate/member drift needs a symptom or affected consumer before it is a finding.
2. **Behavioural Risk:** conflicting writers to the same target, overly broad area/group targets, commands or data the target does not support, routine steps whose intermediate state sets off other automations (cleanup usually goes last), misleading descriptions and inconsistent sibling automations. Also check:
   - **Gestures:** for buttons, remotes and webhooks, compare recent real events and timing with what the automation or blueprint version expects on every gesture path (single, double, hold, release). One gesture should not unintentionally reach several domains.
   - **Blueprints:** whether the blueprint overrides top-level settings it does not expose as inputs.
   - **Modes and overrides:** trace who sets, reads, clears and resets each one, including when the expected clearing event never happens; flag any with no reliable off-path.
   - **Options and polling:** check defaults before calling an option redundant (some change startup or restore behaviour); flag `time_pattern` or polling only when an event trigger would do.
   - **Notifications:** missed or wrong recipients are correctness faults; repeated per-automation notifications to one audience are maintenance drift.
3. **Updates (when requested):** compare installed versions against official release notes for core, apps, integrations, HACS, blueprints and firmware; note required reloads and affected automations. ESPHome firmware follows `esphome/AGENTS.md`.
4. **Organisation & Bloat:** run a full device and entity registry pass, covering:
   - **Visibility:** what generated dashboards show, from `entity_category`, `hidden_by`, `disabled_by`, `unavailable`/`unknown` state, device and effective area; new or modified entities showing unexpectedly; inconsistent hiding or icons. Prefer registry organisation to manual dashboard cards, and say whether visibility was checked by registry filter or visually.
   - **Siblings:** entities enabled, hidden or named differently across the same integration or model.
   - **Naming:** local friendly-name and Title Case conventions, without repeating context the UI already shows. Flag mismatched ID/name pairs as possible incomplete renames, and integration titles that are random identifiers. Do not rename entity IDs for looks, but flag those that break sibling prefixes. If the home regenerates entity IDs, read expected IDs via `config/entity_registry/get_automatic_entity_ids` and fix integration-side source names instead.
   - **Grouping:** area and floor assignments that dashboards or targeting rely on, and oversized, near-empty or split categories and labels where the home uses them. Functional areas need no floor, and unused optional features (categories, labels, floors) are not findings.
   - **Voice exposure:** check directly, as registry metadata does not show it; flag stale, duplicate, hidden, sensitive or unexpected exposure.
   - **Leftovers:** unused or duplicate entities, zombie wrappers, recorder or entity bloat, stale disabled automations and orphaned or accumulating devices (deletion candidates, not auto-safe). Compare provider, capabilities and consumers before disabling a duplicate; disabling does not change the physical device.

## Changes & Verification

- Before editing behaviour, record the workflow's trigger, conditions, helper state and expected actions for a before-and-after comparison.
- Fetch current config and use the tool's conflict check where supported; registry edits have none, so save the inverse and edit narrowly.
- Before deleting or renaming, list each item for approval and trace internal consumers (including area sensor registry settings, scenes, helpers and dashboards) and consider external consumers (voice, manual use, history).
- For renames, follow `references/safe-refactoring.md` in the best-practices skill. Treat any display-name change that can regenerate entity IDs as a rename and read back the ID. Confirm tools can update every consumer before renaming; note that a rename briefly marks the entity unavailable and can fire loose state triggers.
- Read back saved changes, search consumers for old entity-bounded references and exercise affected scenarios through their real triggers (manual action runs and config checks do not test triggers or timing). Metadata-only edits need no restart.
- After deletes or renames, confirm consumers still load and removed objects are gone.
- Confirm no new Repairs or unintended voice exposure changes appeared.
