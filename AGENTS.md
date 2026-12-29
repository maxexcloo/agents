# Agents

- `global/AGENTS.md` is every agent's global instructions, `prompts/` holds Orca
  quick-command prompts and `skills/` holds shared skills (consumed via
  `~/.agents/skills/personal` and symlinked into `~/.claude/skills/`); agents
  read all three in place.
- Each `prompts/*.md` file's leading `# Title` is parsed by `dotfiles`
  (`scripts/orca-sync.mjs`, run via `mise run orca:sync`, and `orca-ask`) as
  the Orca quick-command label; keep a `# Title` first line on every prompt.
- Keep an even number of prompts to fill Orca's two-column quick-command grid;
  `mise run check` fails on an odd count.
- Keep reusable conventions for ongoing work in `skills/` and repeatable
  whole-pass playbooks in `prompts/`; do not wrap a single-use playbook in a
  skill or a skill-only build workflow in a quick command.
- Keep global rules few: `mise run check` fails when `global/AGENTS.md` exceeds
  500 words. Fix a one-off mistake where it happened; add a global rule only
  when the same mistake recurs, written as a general principle, and remove or
  merge an older rule when adding one.
- Validate with `mise run check`.
