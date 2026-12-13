# Build design patterns

Read when creating or reviewing Dockerfiles or investigating expensive repeated builds. These are illustrative patterns, not drop-in project files. Verify actual versions, paths, targets and constraints.

## Stable assets and frequent application changes

A common failure is copying a large unchanged vendor executable after changing application artifacts, so the parent state changes and ordinary COPY cache reuse can be lost. Qualification stages may duplicate the same asset and large test binaries across variants.

Problem pattern (within a runtime stage):

```dockerfile
COPY --from=build /out/app /usr/local/bin/app
COPY --from=vendor /out/tool /usr/local/lib/app/tool
```

Prefer stable-first when semantics permit:

```dockerfile
COPY --from=vendor /out/tool /usr/local/lib/app/tool
COPY --from=build /out/app /usr/local/bin/app
```

Or independent asset layers with a compatible Dockerfile frontend (COPY --link supported from syntax 1.4):

```dockerfile
# syntax=docker/dockerfile:1
# ... actual FROM and stages ...
COPY --link --from=vendor /out/tool /usr/local/lib/app/tool
COPY --from=build /out/app /usr/local/bin/app
```

If many variants share a large verified tool, use a common pinned runtime base or independently built vendor image/stage. Keep the vendor digest, platform, file hash, UID/mode, isolation and expected path unchanged. Avoid gratuitous copies of the same tool into different paths; use one canonical path if the application and tests permit. Do not combine security-sensitive executables or client state just to save space.

COPY --link cannot read previous destination state or follow destination symlinks from earlier layers; verify path/permissions and frontend support. It does not magically deduplicate differing files, builds or snapshots. A subsequent RUN that verifies hashes and creates directories may still invalidate, so consider stable verification separate from volatile steps where the security contract permits. Do not remove hash or version checks.

Inspect the real files: a runtime-only root Dockerfile may be fine while an alternate qualification Dockerfile is expensive. Find all paths, build commands, targets, and repeated versions before changing anything. See [verification](verification.md) for a measured experiment.

## Rust

- Use Cargo.lock with --locked, pinned toolchain and compatible target. For workspaces account for member manifests, build scripts, features, path dependencies, target config and generated inputs. Do not invent a dummy workspace if it changes dependency or build semantics.
- Separate dependency download/cache from volatile code if possible. Use cache mounts for registry/git and target with a scope appropriate to repository, toolchain, target and trust level; use sharing=locked where concurrent writes are unsafe or intentionally isolate writers. Consider cargo-chef only if it fits the actual workspace and tooling; it is not mandatory.
- A target cache mount is not retained in the resulting filesystem layer. Copy required outputs out during the RUN (example assumes default release path and single binary, with all source already present):

```dockerfile
RUN --mount=type=cache,id=example-rust-registry,target=/usr/local/cargo/registry \
    --mount=type=cache,id=example-rust-git,target=/usr/local/cargo/git \
    --mount=type=cache,id=example-rust-release,target=/src/target,sharing=locked \
    cargo build --locked --release --bin example && \
    install -D -m 0755 /src/target/release/example /out/example
```

Copy /out/example to a compatible runtime stage. Adjust IDs, CARGO_HOME and CARGO_TARGET_DIR for the actual project. On an offline builder, explicitly provision dependencies in trusted inputs and prove a clean offline build; do not rely on a populated cache mount surviving GC. Do not persist test binaries in production; preserve only evidence required by the qualification plan.

## Node / TypeScript and Python

- Node: copy package manifests and lockfiles (including required workspace manifests) before npm ci or frozen pnpm install. Cache package downloads instead of host node_modules; keep production dependency artifacts separate from dev tools. Next.js standalone output is an option when supported by the project's config, not a universal requirement.
- Python: install from locked/pinned requirements before app source when possible; use a cache mount for package downloads or deliberately disable package cache if not using a mount. Match wheels, native libraries, platform and Python version.
- For apt cache mounts use suitable locked sharing and confirm distro cache configuration; otherwise combine update/install and list cleanup in the same RUN. Do not reuse package caches across incompatible platforms or untrusted tenants.
- Avoid leaking credentials via package-manager config or dependency logs. Use secrets mounts as appropriate, and ensure output layers contain no secret material.

## Context, tests and distribution

Use .dockerignore in the actual context root; use Dockerfile-specific ignore files when different targets need different input sets. Prefer a small explicit copy set. Avoid excluding lockfiles, required schemas, migration data, test fixtures needed for the chosen target. Check context bytes in build logs.

Use common images for equivalent runs. A stable content-derived tag or digest is preferable to an unbounded per-run tag when inputs are identical. Distinguish local cache, registry/cache exports and build results; do not push or overwrite remote tags without authorization. Keep required provenance and rollback references. A small output image is not sufficient evidence of low build cache usage.
