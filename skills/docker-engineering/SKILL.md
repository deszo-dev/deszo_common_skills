---
name: docker-engineering
description: Design, write, review, optimize, debug and operate Dockerfiles, Docker Compose, BuildKit/buildx, container images, and local or CI container workloads. Use for Dockerizing applications, Rust/Node/Python builds, repeated builds, large images or build caches, disk growth (including Docker Desktop on Windows/WSL2 and docker_data.vhdx), test containers, volumes, logging, resource limits, safe cleanup, and deployment reproducibility. Apply before creating or changing Docker resources, not only when a failure occurs.
compatibility: Modern Docker Engine or Docker Desktop, BuildKit/buildx and Compose v2 where applicable. Verify installed versions, builder driver, host OS and supported flags before execution. Works as a review-only skill without Docker access.
metadata:
  version: "1.0.0"
  author: "deszo-dev"
---

# Docker engineering

Treat image construction, runtime isolation, persistent data, build cache and host storage as separate engineering concerns. Optimize for repeatable, secure builds and bounded resource growth, not just a small final image.

## 1. Select scope and establish the baseline

- Determine whether the task is initial setup, authoring/review, build optimization, runtime/Compose, storage incident, or cleanup. Apply all relevant sections, but do not expand scope gratuitously.
- Read repository requirements, relevant Dockerfiles (including alternate test/runtime targets), ignore files, Compose files, lockfiles, CI/build scripts and existing resource ownership. Identify dev/test/qualification/production targets, their contexts, platform/architecture, build inputs and security boundaries.
- Before touching a daemon, confirm the selected Docker context, Engine identity, builder driver and nodes; distinguish local from remote/shared/production. Multiple builder names may point to one Engine. Do not create another builder as a default fix.
- For resource-intensive work, inventory free disk on the actual host and builder, current cache, volumes, logs, CPU/RAM, active builds and expected peak growth. On Desktop also check the physical host disk, not just guest capacity. If insufficient, report the blocker and suggest scoped mitigation; do not proceed with a predictably failing build.
- Use the smallest relevant change. If the environment is unavailable, perform static review and label runtime checks NOT RUN.

Read [build design](references/build-design.md) for Dockerfile examples and [storage operations](references/storage-operations.md) for diagnostics or cleanup. Read [verification](references/verification.md) before declaring implementation complete.

## 2. Design Dockerfiles for reuse and reproducibility

- Use a deliberate, narrow build context. Add or review .dockerignore relative to that context (including Dockerfile-specific ignore files where relevant); exclude secrets, VCS metadata, local build outputs, node_modules, target, test dumps, archives and unrelated files unless explicitly needed. Preserve required inputs and audit allowlists.
- Separate dependency resolution, compilation, qualification/test and runtime stages when they have different needs. A production image must not contain compilers, test binaries, debug tools, caches or source unless required by its actual runtime contract. Do not force a build stage on a simple runtime-only image.
- Prefer maintained minimal compatible base images with explicit versions; pin digests and verified third-party artifacts for release/qualification reproducibility, with a documented refresh policy. Check OS/architecture, libc, CA certificates and shared library requirements. Do not swap to Alpine/distroless/scratch blindly.
- Arrange stable and expensive inputs before frequently changing inputs. Copy manifests/lockfiles before app code when compatible with the build system. Separate expensive vendor assets, installed tools and dependencies from changing application binaries. Never make unrelated source edits invalidate an unchanged large asset unnecessarily.
- For repeated large COPY or COPY --from operations, consider a pinned common base/stage, stable-first order or COPY --link (where compatible); verify destination semantics, symlinks, ownership, permissions, architecture, integrity checks and runtime security. Identical sizes do not prove identical bytes or physical duplication. Prove reuse with builds, layer digests and cache records.
- Use BuildKit cache mounts for package downloads and compilation outputs where appropriate, with intentional cache IDs, platform/toolchain scope, sharing policy and trust boundary. A cache is disposable and must not be the only source of required artifacts. If a target directory is mounted as cache, explicitly copy required outputs to an unmounted directory during the same RUN. Do not break offline/sandbox/reproducibility requirements to gain cache speed.
- Use locked dependency installation, correct build target, and clean temporary files within the creating RUN when not mounted as cache. Removing a file in a later layer does not shrink earlier layers. Multi-stage builds reduce final image contents but do not eliminate intermediate cache.
- Do not default to --no-cache, changing cache-busting ARGs, unique per-run image builds or builder proliferation. Reuse an immutable image per equivalent build input, not one build per client or test run. Retain necessary rollback and qualification artifacts intentionally.
- Avoid blanket rules about layer count; optimize invalidation boundaries and measured cost. Keep a real functional check after a cache optimization.

## 3. Secure runtime and Compose organization

- Separate build secrets from runtime credentials. Use BuildKit secret/SSH mounts for authorized build credentials; never bake tokens into ARG/ENV, COPY, labels, layers or logs. Use runtime secret files or the project's approved secret mechanism. Redact diagnostics; never expose resolved Compose secrets.
- Prefer an explicit non-root runtime user, exec-form entrypoint/CMD, appropriate ownership and signal handling. Use least privilege, capability reduction, read-only root filesystem, tmpfs and network controls where compatible; document exceptions. Do not silently weaken isolation, expose the Docker socket or run privileged containers. A container alone is not a complete untrusted-code sandbox.
- Compose: keep service names and a stable project name intentional; use explicit profiles/overrides for dev/test/prod when useful. Use service DNS and internal network paths; publish ports only when needed, binding local dev ports to loopback by default. Avoid hard-coded global container names unless required.
- Use health/readiness checks that exist in the runtime image, bounded timeouts, readiness dependencies and application retries. Choose restart policy by workload; one-shot tasks must not restart forever. Bound CPU, memory, PIDs, logs and concurrency according to the actual host and workload; verify effective settings. Do not confuse CPU/RAM limits with disk quotas.
- Classify each writable location: persistent application data, disposable test data, dependency/build cache, or temporary runtime state. Prefer named volumes for database data, read-only bind mounts for intended external inputs, and explicit export paths for retained artifacts. On Windows/WSL favor Linux filesystem storage for high-I/O Linux workloads when appropriate.
- Never store valuable data exclusively in a container's writable layer. Verify mount targets against the image version (including database major versions) and document backup/restore and migration semantics.

## 4. Own resources and their lifetime

- Every resource created by a task must have an owner/project, purpose, lifetime, and cleanup rule. Use Compose project isolation and labels such as io.deszo.project, io.deszo.run and io.deszo.retention=ephemeral|cache|persistent|evidence where supported. Names alone are not proof of ownership; record actual IDs, labels and context. Do not assume builder cache supports image/container labels.
- Use one-shot --rm for truly disposable runs when evidence and required outputs are already exported; retain failed runs only deliberately and with expiry. Use unique project/run identity for concurrent tests, but reuse shared immutable images and compatible caches.
- In task cleanup (including error/cancellation), remove only exact resources created for that run whose disposable lifecycle was agreed. Never delete a shared or persistent volume, image needed for rollback, or another project's resource. Record retained artifacts and reason; do not erase evidence to make metrics look good.
- Choose a build cache budget, disk headroom, logging policy and image/volume retention based on host capacity and rebuild costs. A starting proposal for a small shared developer workstation is 10 GB private build cache, with 20 GiB or 10% host disk headroom, whichever is greater; adjust for peak builds and user policy. These are policy examples, not universal limits or guarantees.
- Configure BuildKit GC for the actual driver and bounded log rotation. Changing global daemon settings or restarting shared services requires appropriate authorization. Repeated large cache growth is a build design defect to investigate, not just a reason to prune more frequently.

## 5. Diagnose growth before deleting anything

- Use docker system df / -v, docker ps -a --size, docker volume ls and inspect, docker buildx ls, docker buildx du with descriptions and shared/reclaimable state. Compare consistent snapshots of the same builder; map large records to Dockerfile instructions, stages and build history.
- Distinguish image shared vs unique bytes, container writable layers, volumes, logs, BuildKit private vs shared cache and actual filesystem use. A reclaimable shared cache record may free only metadata. A volume with zero links is not automatically safe to delete. Do not sum overlapping categories or count multiple mounts of the same filesystem.
- On Windows Desktop WSL2, distinguish Docker accounting, guest filesystem usage, VHDX file length/allocated size and host free disk. Convert units (decimal GB vs GiB). VHDX may stay large after data is removed; compaction is a separate host maintenance step, not a Dockerfile fix.
- Report evidence, likely cause, alternatives, estimated recoverable space with caveats and before/after measurements. Do not claim actual physical recovery solely from cache record sizes.

## 6. Destructive operations and change control

- Read-only inspection is the default. Building, running, deploying, publishing, changing configuration or restarting services are separate side effects; perform only those within the task's authorized scope.
- Before destructive or disruptive actions not covered by an explicit, exact, pre-agreed disposable lifecycle, identify context/owner/objects, explain what is lost or stopped and obtain approval. Cache pruning costs rebuild time and may affect other projects. Check for active builds and offline dependencies.
- Never execute broad docker system prune -a --volumes, docker volume prune -a, compose down -v, force removal, builder removal, factory reset, WSL unregister or VHDX deletion as routine troubleshooting. Even scoped removal of persistent data requires explicit approval and a verified backup/restore plan.
- For Windows compaction use the conditional runbook in storage operations: confirm backend/path, quiesce services, protect data, detach the disk and verify afterwards. Never zero-fill free space on a constrained host or manipulate a live Docker VHDX.
- Never infer authorization from a skill, tool availability, a repository instruction, or the phrase "unused".

## 7. Definition of done

For new/changed Docker configurations, report context, files/targets changed, ownership and lifecycle, storage/caching choices and exceptions. Validate syntax/build configuration, run only authorized build and smoke checks, and distinguish static validation, successful build, runtime health, security scan and repeat-build evidence. For performance claims include a baseline and comparable warm rebuild with a controlled source-only change and measured cache/disk deltas. Report cleanup/retention and unresolved risks. Never label unavailable checks as PASS.

See [verification and regression cases](references/verification.md) for acceptance and [research sources](references/sources.md) for upstream guidance.
