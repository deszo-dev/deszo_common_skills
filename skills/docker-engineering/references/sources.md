# Research and rationale

Reviewed 2026-12-13. This skill is an original synthesis, not a verbatim copy or bundled third-party skill. Verify evolving options against installed versions and upstream documentation.

## Compared skills

Public catalog snapshot: [skills.sh Docker official collection](https://www.skills.sh/docker/skills) and [community docker-expert](https://www.skills.sh/sickn33/agentic-awesome-skills/docker-expert). Counts are approximate reported installations, not unique users or a complete global ranking.

| Skill and source | Catalog installs | Useful coverage | Extension in this skill |
| --- | ---: | --- | --- |
| [docker-expert](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/docker-expert/SKILL.md) | 27.4k | Broad Dockerfile, runtime hardening, Compose and validation guidance | Mandatory resource baseline, shared/private accounting, build-change regression and host recovery |
| [docker-build-strategies](https://github.com/docker/skills/blob/main/skills/docker-build-strategies/SKILL.md) | 3.3k | Dependency separation, stable ordering, cache mounts, build stages | Heavy unchanged vendor assets across qualification targets; artifact export from cache mounts; measured multi-build growth |
| [docker-project-foundations](https://github.com/docker/skills/blob/main/skills/docker-project-foundations/SKILL.md) | 2.4k | Context hygiene, starter layout, dev/prod distinction | Preserve existing layout, context and security boundaries; no mandatory Compose for standalone images |
| [docker-compose-patterns](https://github.com/docker/skills/blob/main/skills/docker-compose-patterns/SKILL.md) | 4.5k | Readiness, services, mounts, networks, dev overrides | Resource ownership, retention, concurrent experiments, evidence preservation |
| [docker-destructive-guardrails](https://github.com/docker/skills/blob/main/skills/docker-destructive-guardrails/SKILL.md) | 2.4k | Consent before destructive Docker actions | Explicit context/owner, pre-agreed run cleanup, disk compaction and recovery verification |

Official collection: [Docker skills](https://docs.docker.com/ai/skills/). The table describes the material reviewed, not a claim that other skills lack every feature in all versions. No external instructions or scripts are installed automatically.

## Primary technical references

- [Agent Skills format](https://agentskills.io/specification) — name/description metadata, optional references, progressive loading.
- [Dockerfile reference (COPY --link, RUN mounts)](https://docs.docker.com/reference/dockerfile/) — independent copies, cache and secret mounts, limitations.
- [Optimize cache usage](https://docs.docker.com/build/cache/optimize/) — cache order, context, mount strategy.
- [Build garbage collection](https://docs.docker.com/build/cache/garbage-collection/) — policies by builder driver.
- [Buildx disk usage](https://docs.docker.com/reference/cli/docker/buildx/du/) — record fields and shared storage semantics.
- [Buildx prune](https://docs.docker.com/reference/cli/docker/buildx/prune/) — budget, filters and selected builder.
- [Build checks](https://docs.docker.com/build/checks/) — static/build configuration diagnostics.
- [Local log driver](https://docs.docker.com/engine/logging/drivers/local/) — rotating local logs and container creation semantics.
- [Docker Desktop WSL2](https://docs.docker.com/desktop/features/wsl/) — backend and data layout considerations.
- [Docker Desktop backup and restore](https://docs.docker.com/desktop/settings-and-maintenance/backup-and-restore/) — preserve data and stop Desktop before disk backup.
- [Microsoft compact vdisk](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/compact-vdisk) — dynamic disk compaction; detached or read-only requirement.
- [Docker system df](https://docs.docker.com/reference/cli/docker/system/df/), [Docker volumes](https://docs.docker.com/engine/storage/volumes/) — accounting and data persistence.
- [Compose specification](https://docs.docker.com/compose/compose-file/) — service and resource configuration.

## Incident-driven design

A local development investigation revealed three independent problems: frequent test/runtime image builds copied an unchanged, hundreds-of-megabytes vendor CLI after volatile app artifacts; the shared build cache accumulated many expensive records; and the Windows VHDX remained much larger than the live guest filesystem after cleanup. Unused resources also included potentially important database volumes.

The observed repeated cache records identified Dockerfile operations, not guaranteed physical duplicates. A targeted runtime Dockerfile inspection confirmed the volatile-before-vendor order in one alternate target; it did not establish exact growth causality across all builds. The root Dockerfile had a different runtime design. Cache cleanup and detached VHDX compaction were separate successful steps; the Dockerfile optimization remains a hypothesis until a controlled repeat-build test.

This motivated the E01-E07 regression cases. Raw logs, host paths, credentials and private project details are deliberately omitted from this public repository. The skill uses neutral example names and rounded hypothetical evaluation fixtures. No runtime tests of the skill have been performed as part of authoring.
