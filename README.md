# Agents

Shared agent guidance, task prompts and skills.

## Layers

- **Content (this repo):** [global/AGENTS.md](global/AGENTS.md) for shared
  rules, [prompts/](prompts/) for Orca quick commands (`orca-ask`) and
  [skills/](skills/) for task procedures (also exposed as the `agents` Claude
  Code plugin via `.claude-plugin/`).
- **Workstation wiring ([Dotfiles](https://github.com/maxexcloo/dotfiles#setup)):**
  links this checkout into `~/.agents/` and fans it out to Antigravity, Claude
  Code, OpenCode and Crush, installs upstream skills, wires `agent-guard` hooks
  and syncs prompts to Orca via `mise run orca:sync`.
- **Project rules (`<repo>/AGENTS.md`):** short, repo-specific scope,
  invariants and verification in each project.

## Licence

AGPL-3.0 — see [LICENSE](LICENSE).
