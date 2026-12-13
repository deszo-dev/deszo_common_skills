# DESZO Common Skills

A reusable, agent-neutral collection of engineering skills using the [Agent Skills specification](https://agentskills.io/specification).

## Catalog

| Skill | Purpose |
| --- | --- |
| [docker-engineering](skills/docker-engineering/SKILL.md) | Design, implement, review and operate Docker builds and Compose stacks with predictable cache growth, storage ownership, reproducibility and safe lifecycle management. |

## Layout

Each skill lives in `skills/<skill-name>/SKILL.md` with optional `references/`, `assets/` and evaluation cases. Keep core instructions concise, explicit about safety and verification, and independent of any single project or agent.

## Usage

Install one skill in the current project for Codex with the skills CLI (review the repository and the selected revision first):

```sh
npx skills add deszo-dev/deszo_common_skills --skill docker-engineering --agent codex
```

For user-level installation add `-g`. Alternatively copy the complete skill directory, not just SKILL.md, into the discovery path supported by your agent (for example, the project's `.agents/skills/` for Codex). Pin a reviewed revision for reproducible installations. Restart or reload the agent if needed.

A skill provides guidance, not permission to execute destructive operations or access secrets. Repository-specific requirements and explicit user constraints remain authoritative.

## Contributions

Prefer primary sources, record assumptions and verification limits, and include regression scenarios for operational failures. Do not commit credentials, private environment paths, or raw user logs. No third-party skill is vendored here unless its license and attribution requirements are satisfied. No repository license is selected yet.
