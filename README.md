# DESZO Common Skills

A reusable, agent-neutral collection of engineering skills using the [Agent Skills specification](https://agentskills.io/specification).

## Layout

Each skill lives in `skills/<skill-name>/SKILL.md` with optional `references/`, `assets/` and evaluation cases. Keep the main instructions concise, explicit about safety and verification, and independent of any single project or agent.

## Usage

Install or copy a complete skill directory to the discovery path supported by your agent. For Codex, use the project's `.agents/skills/` or an appropriate user-level skills directory; consult the agent's current documentation. With the skills CLI, select the skill and target agent explicitly.

Review skill changes before installing updates. A skill provides guidance, not authorization to execute destructive operations or to access secrets.

## Contributions

Prefer primary sources, record assumptions and verification limits, and include regression scenarios for operational failures. Do not commit credentials, private environment paths, or raw user logs. No third-party skill is vendored here unless its license and attribution requirements are satisfied.
