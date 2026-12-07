# Agents

- `global/AGENTS.md` is every agent's global instructions, `prompts/` holds
  Orca quick-command prompts and `skills/` is the `agents` Claude Code plugin;
  agents read all three in place.
- Keep the global rules few. Fix a one-off mistake where it happened; add a rule
  only when the same mistake recurs, written as the general principle, and
  remove or merge an older rule when adding one. Rules that only matter in some
  repositories belong there or in a skill.
- Validate with `claude plugin validate .`.
